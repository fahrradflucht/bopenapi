# Generated code

## Clients

bopenapi groups operations by tag, and each tag becomes a client struct. An operation with
several tags is in the client of each one. Operations with their
own server get a separate client and base URL. For example, the
[Petstore client](../examples/petstore/generated/petstore.api.blood) uses
`PetsApi { base: BASE_URL }` for pets and `PhotosUploadsApi { base: UPLOADS_BASE_URL }` for uploads.

Every operation has two methods. `get_pet` sends the request and decodes the response.
`get_pet_request` only builds the `http.ClientRequest`, so you can change it, send it yourself or
check it in a test:

```blood
let request = api.get_pet_request("7")?.with_timeout(.streaming())
let response = http.Call.execute(request)?
```

## Authentication

The service `Auth` has one function for each security scheme that an operation uses:

| Security scheme | Type | Sent as |
|---|---|---|
| `http` with `bearer`, `oauth2`, `openIdConnect` | `str` | `Authorization: Bearer` |
| `http` with `basic` | `Auth.Basic` | `Authorization: Basic` |
| `apiKey` | `str` | The header, query parameter or cookie it names |

Operations with credentials have `needs { Auth }`, so the compiler tells you if you forget to provide it.
An operation sends the first option in its `security` that `Auth` has every credential for. If there is
none, it sends the request without credentials. Its doc comment lists the options and their scopes.

To authenticate in another way, provide `Auth.Fixed` without credentials and a layer of the HTTP client.
Such a layer only fills in a header that the request doesn't have yet:

```blood
provide {
    tls.Unaudited, http.Client.Host, http.Client.DefaultHeader("Authorization", "Token ${token}"),
    http.Call.FromClient, petstore.Auth.Fixed(petstore.Auth.Credentials {}),
} { .. }
```

If the document has no `security`, there is no `Auth`, and the layer alone is enough. For a single request,
change what the `*_request` method returns.

To renew a token, or read it from somewhere else, write your own layer for `Auth`:

```blood
layer FromVault: petstore.Auth needs { http.Client } {
    fn badge() -> Option<str> fails { http.ClientError } { .Some(read_token()?) }
    fn api_key() -> Option<str> { .None }
    // And the other functions of `Auth`.
}
```

It is asked before every request, so it should cache what it fetches. The
[Petstore tests](../examples/petstore/petstore_tests.blood) have a layer, `SignIn`, that gets a token with
a client ID and secret and renews it when it expires.

`http.Client.Redirects` removes `Authorization` and cookies when a redirect leads to another host, but not
API keys in other headers. A key in the query is part of the URL, which `http.ClientError` contains.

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
| A text or number, or an object that leads back to this same union | An enum whose object is [`Lazy<T>`](#lazy-objects) |
| Other recursive types, and very large nested ones | A `Boxed*` wrapper around `Box<T>` |
| A `default` response, if no `2XX` or `3XX` one is documented | The operation's result, for any successful status |
| Successful responses that differ | `http.ClientResponse`, undecoded and with any status, with a warning |

When decoding a response, both a missing optional nullable field and an explicit `null`
produce `.None`.

## Lazy objects

Some APIs return either the ID of an object or the object itself, like Stripe's expandable fields. If such
an object leads back to the same field, its variant holds a `Lazy<T>`, which decodes it when you call `get`:

```blood
match visit.owner {
    .Text(id) => greet(id)
    .Owner(lazy) => { let owner = lazy.get()?; greet(owner.id) }
    .Unrecognized(_) => {}
}
```

Such loops can tie the types of a large API into a knot that Blood can't compile, so bopenapi has to cut
them somewhere. It cuts them here because the text or number is usually the object's ID: you have to expect
a missing object anyway. Loops through other fields, such as a category's parent category, stay fully decoded.

- Missing fields and wrong types inside the object fail at `get` with `std.json.Bad`, not when the response arrives.
- Every `get` decodes the object again, so keep the result.
- `Lazy.of(owner)` makes one for a request or a test.
- `==` compares the JSON text, so the order of the keys matters.

## Formats and lists

Every request with a documented response body has an `Accept` header that names the formats the
client can decode. If an operation offers JSON and something else, the client asks for JSON. JSON bodies
are sent with the documented type, such as `application/merge-patch+json`.

A list in a query is sent as `tag=a&tag=b`, or as `tag=a,b` with `explode: false`. Lists in paths and
headers are always sent as `a,b`. An empty list in a query or header is left out.

## Forms and bracketed parameters

Each form property is written the way its `encoding` asks:

| Property | Sent as |
|---|---|
| `style: deepObject` | `home[city]=Bonn`, `visits[0][day]=mon`, at any depth |
| A list without `encoding` | `tags=a&tags=b` |
| An object without `encoding` | Its JSON text |
| `null` | An empty value |

OpenAPI doesn't define how `deepObject` writes lists or nested objects. bopenapi numbers lists, as Stripe does.

Query parameters with `style: deepObject` are collected in one struct per operation, such as
`ListChargesQuery`.

## Text, binary and large bodies

Request bodies that are neither JSON nor a form are passed as `Vec<u8>`. Unless the only format is
`application/octet-stream`, the operation also takes a content type:

```blood
let stored = photos.upload_photo("mia", .ImageJpeg, bytes)?
```

The whole body is held in memory, because `http.ClientBody` can't stream.

A response over 8 MiB fails with `http.ResponseError.BodyTooLarge`. Raise the limit for a client with
`max_response_bytes`:

```blood
let photos = PhotosUploadsApi { base: UPLOADS_BASE_URL, max_response_bytes: 64 * 1024 * 1024 }
```

To avoid holding a large download in memory, build its request and read the response in pieces:

```blood
fn download(request: http.ClientRequest) needs { http.Client } fails { http.ClientError } {
    let opened = http.Client.open(request.clone().with_timeout(.streaming()))?
    let (status, _headers, body) = http.OpenedResponse.into_parts(move opened)
    defer { http.Client.close_body(move body) ?? () }
    // Check `status` here: `open` also returns redirects and errors.
    loop {
        let chunk = http.Client.read_body(mut body, 65536)?
        // Use `chunk.data`.
        if chunk.done { break }
    }
}

download(quotes.get_quote_pdf_request(id)?)?
```

The default request timeout is 60 seconds. To change that for every call, provide this layer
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

A `multipart/form-data` body is built from a struct:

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

The files are in memory twice while sending: in your struct, and in the finished body.

## Errors

Error bodies are listed in each operation's doc comment. Decode them from
`http.ClientError.Response { body, .. }`.
