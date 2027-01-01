This is a Blood workspace (`workspace.blood`) with two packages: `bucket` (in `bucket/`), an S3 client on top of Blood's
`s3.sigv4` (objects, POST forms, presigned URLs, multipart uploads, in-memory buckets), and `bucket.floci` (in `floci/`), a
bucket in Floci for the tests of programs that use it. It came out of `jamesward/partykidsonly` and `MindviewLLC/riverofblood`.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the
Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They
come from the MCP servers in `.mcp.json` and `.kiro/settings/mcp.json`. Read the relevant ones before working.

## MCP

`skills`, and `blood-skill`, which serves the `blood` Skill at the version of the `toolchain:` pin, in `.mcp.json` (enabled in
`.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code their tools may be deferred: load them with ToolSearch.

## Build and test

```bash
blood pkg fetch && blood check && blood lint
TESTCONTAINERS_REQUIRED=1 blood test   # needs Docker: floci/floci_tests.blood runs Floci
```

## Layout

- `bucket/bucket.blood`: `bucket.Bucket`, `bucket.from_env`, `Bucket.presign`, `get_url`, `put_url`, `origin`, `path`.
- `bucket/post.blood`: POST policy forms (`bucket.Policy`, `Bucket.upload_form`) and their signature.
- `bucket/objects.blood`: `bucket.Error`, `bucket.Objects` and its `Live` and `None` layers, and the HTTP exchange.
- `bucket/uploads.blood`: multipart uploads, `bucket.Uploads` and its `Live` and `None` layers.
- `bucket/memory.blood`: `Objects.Memory` with `ObjectsCtrl`, `Uploads.Memory` with `UploadsCtrl`.
- `bucket/admin.blood`: `Bucket.create` and `Bucket.put_cors`, for emulators.
- `bucket/answers.blood`: reading S3's XML and headers (RFC 2047 metadata).
- `bucket/*_tests.blood`: AWS's and botocore's vectors, the Memory layers and the `Live` layers over `http.Client.Stub`;
  `readme_tests.blood` holds the README's examples.
- `floci/floci.blood`: `bucket.floci.spec`, `with_bucket`, `bucket_in` and `submit`. `floci/floci_tests.blood` runs the `Live`
  layers, forms and set-up against Floci with `FLOCI_AUTH_VALIDATE_SIGNATURES=true`. Each test returns early when
  `testcontainers.should_run()` is `false`, and fails instead when `TESTCONTAINERS_REQUIRED=1`, which CI sets.

## Rules

- Every code example in README.md has a matching test in `bucket/readme_tests.blood`.
- Every URL is signed by `s3.sigv4.presign_url`, the server's own requests too: one way of signing.
- Keep `blood lint` free of findings.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Exceptions

- The packages are in subdirectories, with no root `package.blood`: `bucket.floci` depends on `bucket` as a workspace member,
  and a fetched workspace member must be a subdirectory of its repository (`workspace dependency 'bucket' must resolve to a
  subdirectory inside the fetched repository`). Users add `path: "bucket"` or `path: "floci"` to the `.Git` source. The name
  `bucket` is because `s3` can't depend on `s3.sigv4` (`names under s3. is claimed by both`).
- Blood 0.0.30 has no S3 client (`pkg/s3` holds only `sigv4`; there's no `pkg/aws`), so all of `bucket` stays ours but for
  signing. Of SigV4, `bucket/post.blood` keeps what a POST policy needs and `s3.sigv4` doesn't expose: the signing key's
  derivation (`kDate` to `kSigning`, `priv` in `s3.sigv4`) with `crypto.hmac.sha256`, and the checks `s3.sigv4` makes on
  credentials, region and time before it signs. Delete them once Blood has a public `s3.sigv4.signing_key` or a
  `presign_post`, which is worth asking for.
- `header_text` decodes RFC 2047 encoded words in S3's metadata headers: Blood 0.0.30 has no decoder (`std`, `pkg`).
- Floci's image is pinned (`floci/floci:2.8.0`) as a stand-in for S3, which has no version to track. Floci takes form fields
  that a policy doesn't name (AWS refuses them; `Objects.Memory` does too) and gives metadata back as Latin-1 where AWS writes
  encoded words, so `floci/floci_tests.blood` uses ASCII metadata and `bucket/objects_tests.blood` reads encoded words.
- `Objects.Live` and `Uploads.Live` take their `http.ClientTimeout` as a parameter, `bucket.TIMEOUT` unless the caller knows
  better: Blood 0.0.30 has no default values for a layer's parameters.
