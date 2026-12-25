# Generated code

## Services

bopenapi groups operations by tag. Operations with their own server get a separate service
and base URL. For example, the [Petstore client](../examples/petstore/generated/petstore.api.blood)
uses `PetsApi.Http.Client { base: BASE_URL }` for pets and
`PhotosUploadsApi.Http.Client { base: UPLOADS_BASE_URL }` for uploads.

Large tags can span several services (`PetsApi`, `PetsApi2`, …). Adding operations can
change which service a method belongs to.

## Schema types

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

When decoding a response, both a missing optional nullable field and an explicit `null`
produce `.None`.

## Forms and bracketed parameters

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

## Text, binary and large bodies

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

download("${BASE_URL}${QuotesApi.Http.Url {}.get_quote_pdf(id)}")?
```

The default request timeout is 60 seconds. To change that, provide this layer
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

## Multipart bodies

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

The generated router receives the encoded bytes through `create_file_multipart`. The files
are in memory twice while sending: in your struct, and in the finished body.

## Errors

Error bodies are listed in each operation's doc comment. Decode them from
`http.ClientError.Response { body, .. }`.
