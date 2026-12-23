# bopenapi

Generates typed Blood API clients from OpenAPI 3.0 and 3.1 documents, in YAML or JSON. It is written
in Blood and needs no JVM.

## Install

You need [Blood](https://github.com/anomalyco/blood) 0.0.19 and Clang 16 or newer. Clone this repository,
then build the command in it and put it on your `PATH`:

    blood build bopenapi.main -o bopenapi

## Usage

    bopenapi generate --out DIR [--namespace NAME] [--skip-unsupported] SPEC
    bopenapi check    --out DIR [--namespace NAME] [--skip-unsupported] SPEC

`generate` writes `DIR/<namespace>.api.blood` and `DIR/bopenapi.manifest`. `check` writes nothing and
reports files that are missing, outdated or stale; pass it the same options. Use one directory per
document. Files that bopenapi did not generate are never overwritten.

| Exit code | Meaning |
|---|---|
| 0 | Generated, or `check` found everything current |
| 1 | `check` found a difference |
| 2 | Bad arguments, a file problem, or a document that can't be expressed |

## Using the result

The generated file declares one `@derive(http.Api)` service per tag, which gives you a typed client
(and a server router). The package that holds it needs the `http` dependency (`blood pkg add http`).

```blood
provide { http.Client.Host, http.Call.FromClient } {
    let api = petstore.PetsApi.Client { base: petstore.BASE_URL }
    let pet = api.get_pet("7")?
}
```

For a bearer token, add the layer `http.Client.Bearer(token)`. Security schemes are not generated.
`examples/petstore` has a document, its output and tests that call it.

Operations with a server of their own get a separate service and constant, because a client has one base
URL. For GitHub's `https://uploads.github.com` that is
`ReposUploadsApi.Client { base: UPLOADS_BASE_URL }`.

## How schemas map

| OpenAPI | Blood |
|---|---|
| Optional or nullable property | `Option<T>`; an optional one defaults to `.None`, so you can leave it out |
| Optional *and* nullable, in a request | `Option<Option<T>>`: `.None` omits it, `.Some(.None)` sends `null` |
| String `enum` | An enum with an `Unrecognized` variant, so new values don't break decoding |
| `oneOf`/`anyOf` with a discriminator, a property whose `enum`/`const` values differ, or distinct JSON kinds | An enum, also with `Unrecognized` |
| A union of plain values in a path, query, header or cookie | An enum: `.Number(7)` or `.Text("ci.yml")` |
| A text or a list of texts in a query | `Vec<str>` |
| Any other union | `std.json.Value`, with a warning |
| `allOf` | One struct with all properties. One defined several times gets the type that fits every definition |
| A union inside `allOf`, or next to `properties` | An enum whose members all have the shared properties |
| `allOf` parts that contradict each other | `std.json.Value`, with a warning |
| Recursive or very large nested types | A `Boxed*` wrapper around `Box<T>` |
| Successful responses that differ | `http.Response`, undecoded, with a warning |

### Forms and bracketed parameters

Forms are sent through `@http.form`. Each property is written the way its `encoding` asks:

| Property | Sent as |
|---|---|
| `style: deepObject` | `home[city]=Bonn`, `visits[0][day]=mon`, at any depth |
| A list without `encoding` | `tags=a&tags=b` |
| An object without `encoding` | Its JSON text |
| `null` | An empty value |

OpenAPI doesn't define how `deepObject` writes lists or nested objects. bopenapi numbers lists, as Stripe does.

Query parameters with `style: deepObject` are collected in one struct per operation, such as
`ListChargesQuery`. The generated types can write forms but not read them, so a server built on the
generated router can't accept them.

### Text, binary and large bodies

Request bodies that are neither JSON nor a form are passed as `Vec<u8>`. Unless the only format is
`application/octet-stream`, the operation also takes a content type:

```blood
let stored = photos.upload_photo("mia", .ImageJpeg, bytes)?
```

The whole body is held in memory, because `http.ClientBody` can't stream.

Responses stop at 8 MiB: a larger one fails with `ResponseError.BodyTooLarge`, and a generated operation
has no setting to raise that ([anomalyco/blood#2503](https://github.com/anomalyco/blood/issues/2503)). For large downloads, build the URL with the generated `Url` and read the
response in pieces:

```blood
fn download(url: str) needs { http.Client } fails { http.ClientError } {
    let request = http.ClientRequest.get(url).with_timeout(.streaming())
    let opened = http.Client.open(request)?
    let (status, _headers, body) = http.OpenedResponse.into_parts(move opened)
    defer { http.Client.close_body(move body) ?? () }
    // Check `status` here: `open` also returns redirects and errors.
    loop {
        let chunk = http.Client.read_body(mut body, 65536)?
        // Use `chunk.data`.
        if chunk.done { break }
    }
}

download("${BASE_URL}${QuotesApi.Url {}.get_quote_pdf(id)}")?
```

A request may take 60 seconds in total, which a large upload can exceed. To change that, provide this layer
instead of `http.Call.FromClient`:

```blood
layer SlowCalls: http.Call needs { http.Client } {
    fn open(req: http.ClientRequest) -> http.OpenedResponse fails { http.ClientError } {
        http.Client.open(req.clone().with_timeout(.streaming()))?
    }
    fn read_body(mut handle: http.BodyHandle, max_bytes: u64) -> http.ClientBodyChunk fails { http.ClientError } {
        http.Client.read_body(mut handle, max_bytes)?
    }
    fn close_body(move handle: http.BodyHandle) fails { http.ClientError } { http.Client.close_body(move handle)? }
}
```

### Multipart bodies

`multipart/form-data` bodies are sent by a method on the client, which builds the body from a struct:

```blood
let logo = FilePart { name: "logo.png", data: bytes, content_type: "image/png" }
files.create_file(CreateFileRequest { purpose: .BusinessLogo, file: logo })?
```

| Property | Sent as |
|---|---|
| `format: binary`, or a schema without a type | A file |
| A list of files or values | One part per item |
| An object | A JSON part |
| `style: deepObject` | `home[city]`, `visits[0][day]`, as in forms |
| `null` | An empty part. A file can only be left out |

The API derive can't build such a body. So the service has an operation that takes the finished bytes,
here `create_file_multipart`, and that is what a server built on the generated router receives. The files
are in memory twice while sending: in your struct, and in the finished body.

### Errors

Error bodies are listed in each operation's doc comment. Decode them from
`http.ClientError.Response { body, .. }`.

## Limits

An operation is refused if it needs one of these. `--skip-unsupported` leaves it out with a warning.

- Multipart bodies other than `multipart/form-data`, or without known properties
- Form fields whose `encoding` is neither the default nor `deepObject`
- Two parameters in one path segment, such as `{base}...{head}`
- Required parameters that are objects or comma-separated lists. Optional ones are dropped with a warning.

Also good to know:

- References to other files are refused. Bundle the document first.
- Constraints such as `minLength` or `pattern` are not checked.
- When decoding, an optional nullable property that is `null` looks the same as a missing one.
- `readOnly` and `writeOnly` are ignored.
- The body of a GET or HEAD request is ignored with a warning in OpenAPI 3.0, as the specification asks.
- An optional request body is always sent. If all its fields are optional, pass an empty struct.
- Type names over 100 characters lose their middle, because Blood allows 128.
- A tag with many operations is split into `PetsApi`, `PetsApi2` and so on, because the derive can nest
  at most 512 levels. Adding an operation can move later ones to the next service.
- Blood 0.0.19 rejects a chain of 22 or more types nested through `Vec` with a misleading
  `linear_not_consumed` error ([anomalyco/blood#2264](https://github.com/anomalyco/blood/issues/2264)).
  Stripe's output does not compile, and this appears to be why.

## Development

`gen/` is the library (no capabilities), `cli/` the command. Run `blood check && blood test`. After
changing the output, regenerate the example:

    bopenapi generate --out examples/petstore/generated examples/petstore/petstore.yaml

## License

[BSD-2-Clause-Patent](LICENSE)

The code that bopenapi generates is not covered by this license: use it however you like.
