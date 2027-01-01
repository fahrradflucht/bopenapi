# bopenapi

Generate typed [Blood](https://github.com/anomalyco/blood) HTTP clients from OpenAPI 3.0
and 3.1 documents in YAML or JSON.

![An OpenAPI document is wrung out like a towel until Blood drips from it](docs/bopenapi.webp)

## Install

Download the binary for `macos-arm64`, `linux-x86_64` or `linux-arm64` and put it on your
`PATH`.

```sh
curl -fsSL https://github.com/fahrradflucht/bopenapi/releases/latest/download/bopenapi-linux-x86_64.tar.gz | tar -xz bopenapi
```

The binaries need macOS 15, or Linux with glibc 2.34 (Ubuntu 22.04, Debian 12) and, on
x86-64, a CPU with AVX2.

Or build it from the repository root with Blood 0.0.30 and Clang 16 or newer. On arm64, Blood needs
Clang 18 or newer, or Apple Clang 17 or newer.

```sh
blood pkg fetch
blood build bopenapi.main -o bopenapi
```

## Generate a client

From your Blood package, add the HTTP and TLS dependencies and generate a client for
[`petstore.yaml`](examples/petstore/petstore.yaml).

```sh
blood pkg add http
blood pkg add tls
bopenapi generate --out generated petstore.yaml
```

Each OpenAPI tag becomes a client with one method per operation. For example, the `pets` tag
gives you `PetsApi`.

```blood
provide { tls.Unaudited, http.Client.Host, http.Call.FromClient } {
    let api = petstore.PetsApi { base: petstore.BASE_URL }
    let pet = api.get_pet("7")?
}
```

`tls.Unaudited` is Blood's own TLS implementation, which hasn't been audited yet.

See the [generated client](examples/petstore/generated/petstore.api.blood) and
[tests](examples/petstore/petstore_tests.blood) for calls against a stubbed HTTP client.

## Authenticate

If operations have `security` in the document, the client asks for their credentials through the
service `Auth`, which has one function per security scheme. Provide the ones you have:

```blood
let auth = petstore.Auth.Credentials { badge: .Some(token) }
provide { tls.Unaudited, http.Client.Host, http.Call.FromClient, petstore.Auth.Fixed(auth) } {
    let names = petstore.StaffApi { base: petstore.BASE_URL }.list_staff(.None)?
}
```

If the document has no `security`, there is no `Auth`: add a layer such as `http.Client.Bearer(token)` to
the `provide` block. The [generated code guide](docs/generated-code.md#authentication) also shows how to
override what the document says, and how to renew tokens.

## Keep generated code in sync

`generate` writes `<namespace>.api.blood` and `bopenapi.manifest`. Use a separate output
directory for each document. The namespace defaults to the spec filename without its
extension. Override it with `--namespace NAME`.

In CI, run `check` with the same arguments as `generate`.

```sh
bopenapi check --out generated petstore.yaml
```

`check` leaves files untouched and exits with `0` if the output is current or `1` if files
are missing, outdated, or stale. Both commands exit with `2` on errors.

## Limits

- Bundle external references into one document before generating.
- The generator ignores `readOnly` and `writeOnly`. Generated types don't enforce
  constraints such as `minLength` or `pattern`.
- Parameters can't use the styles `matrix`, `label`, `spaceDelimited` or `pipeDelimited`, and
  `allowReserved` is ignored. Objects work as query parameters with `style: deepObject`.
- Clients always send a request body when the operation defines one, even if it's optional.
- Clients send bearer tokens, basic authentication and API keys. They don't run OAuth flows or support
  other HTTP schemes, such as `digest`, or `mutualTLS`.
- Clients buffer uploads in memory. They refuse responses over 8 MiB unless you raise
  `max_response_bytes`.
- Blood 0.0.30 refuses very deeply nested types ([#2264](https://github.com/anomalyco/blood/issues/2264)).
  [Lazy objects](docs/generated-code.md#lazy-objects) avoid that in the common case, where fields hold
  either an ID or the full object. Large APIs with loops through other fields can still hit it.

By default, generation fails if an operation requires an unsupported feature, such as
a multipart body without known properties.
Pass `--skip-unsupported` to either command to omit those operations with a warning.
Unsupported optional parameters can be omitted with a warning even without this flag.

See the [generated code guide](docs/generated-code.md) for schema mappings, forms,
multipart uploads, large downloads, and error handling.

## Development

Run these from the repository root. `lint` needs the names, or it also covers the
dependencies, which have findings of their own.

```sh
blood check && blood test && blood lint gen cli examples/petstore
```

After changing the generator's output, regenerate the example.

```sh
bopenapi generate --out examples/petstore/generated examples/petstore/petstore.yaml
```

## License

[BSD-2-Clause-Patent](LICENSE). You can use the generated code however you like.
