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

`bucket/live_tests.blood` runs against AWS S3 itself, and is gated: each test returns early unless `S3_LIVE=1`, which CI
doesn't set. It needs the keys of an AWS account in `.env` (gitignored; `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`), and
uses `AWS_REGION`, `us-east-1` when it's not set:

```bash
(set -a; . ./.env; set +a; S3_LIVE=1 BLOOD_NO_VERDICT_CACHE=1 blood test)
```

Each test makes a bucket of its own (`blood-s3-live-<random hex>`) and deletes it with all that's in it (`Bucket.drop`), also
when a check fails: the checks fail with `Error.Strange` rather than `assert`, whose failure ends the process without cleaning
up, and print statuses, S3's codes, keys and bucket names, never a URL (it holds the access key's id). A run takes about four
minutes (1001 parts, to list more than one page of them) and costs a few cents at most. A test that times out or crashes
leaves its bucket: `aws s3api list-buckets --query "Buckets[?starts_with(Name, 'blood-s3-live-')].Name"`, then
`aws s3 rb --force`.

## Layout

- `bucket/bucket.blood`: `bucket.Bucket`, `bucket.from_env`, `Bucket.presign`, `get_url`, `put_url`, `origin`, `path`.
- `bucket/post.blood`: POST policy forms (`bucket.Policy`, `Bucket.upload_form`) and their signature.
- `bucket/objects.blood`: `bucket.Error`, `bucket.Objects` and its `Live` and `None` layers, and the HTTP exchange.
- `bucket/uploads.blood`: multipart uploads, `bucket.Uploads` and its `Live` and `None` layers.
- `bucket/memory.blood`: `Objects.Memory` with `ObjectsCtrl`, `Uploads.Memory` with `UploadsCtrl`.
- `bucket/admin.blood`: `Bucket.create`, `Bucket.put_cors` and `Bucket.drop`, for emulators and the live test.
- `bucket/answers.blood`: reading S3's XML and headers (RFC 2047 metadata).
- `bucket/*_tests.blood`: AWS's and botocore's vectors, the Memory layers and the `Live` layers over `http.Client.Stub`;
  `readme_tests.blood` holds the README's examples, and `live_tests.blood` runs against AWS (above).
- `floci/floci.blood`: `bucket.floci.spec`, `with_bucket`, `bucket_in` and `submit` (`bucket.Form.submit`).
  `floci/floci_tests.blood` runs the `Live` layers, forms and set-up against Floci with `FLOCI_AUTH_VALIDATE_SIGNATURES=true`.
  Each test returns early when `testcontainers.should_run()` is `false`, and fails instead when `TESTCONTAINERS_REQUIRED=1`,
  which CI sets.

## Rules

- Every code example in README.md has a matching test in `bucket/readme_tests.blood`.
- Every URL is signed by `s3.sigv4.presign_url`, the server's own requests too: one way of signing.
- Keep `blood lint` free of findings.

## Hostile input

Who can send what: a server's users choose keys, metadata, file names and types; whoever holds a URL or form sends what S3
takes of it; and the server answering may be broken. Keep these:

- No URL of an object or upload is signed for an empty key (`check_key`): it would be the bucket's own, which lists it and
  deletes it. Only `admin.blood` signs the bucket's.
- `upload_form` refuses an exact key with `${filename}`, which S3 replaces with the file's name.
- `Form.submit` escapes names and picks a boundary that nothing it sends holds.
- `Uploads.finish` wants an `ETag` and `parts` an `IsTruncated` before it believes a 200.
- `Objects.read` takes a 200 only from byte 0, and always has room for S3's error.
- Responses are capped by `http.Client` (8 MiB by default, less for `read`); `parts` stops after 11 pages.

What the library leaves to its users, and what's still open:

- `Head.meta` is user content, decoded: it can hold CR, LF and NUL. Don't put it in a header or HTML unchecked.
- `put_url` and part URLs don't limit size, and `put_url` not the content type (serve uploads from another origin, or set the
  type with `Overrides`). A `Policy` without `sizes` doesn't limit size.
- Some keys that a form with `.StartsWith` lets its holder pick can't be read or deleted through this library, since
  `s3.sigv4` refuses to sign them.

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
- Floci's image is pinned (`floci/floci:2.8.0`) as a stand-in for S3, which has no version to track. How it differs from AWS,
  as `bucket/live_tests.blood` found:
  - Floci takes form fields that a policy doesn't name. AWS refuses them (403 `AccessDenied`, `Extra input fields: ...`), and
    so does `Objects.Memory`; `floci/floci_tests.blood` checks that Floci still takes them.
  - Floci gives metadata from a form back as Latin-1, so `floci/floci_tests.blood` sends ASCII there. AWS gives back what isn't
    ASCII as encoded words in Q (`=?UTF-8?Q?Zo=C3=AB?=`), a long value as several words with spaces between them, and drops
    the spaces at a value's ends. It decodes an encoded word it's sent (what `Objects.put` sends for what isn't ASCII) and
    writes its own; from Floci too, `head` gives back what was put. `bucket/objects_tests.blood` reads what AWS wrote.
  - Floci took `Bucket.put_cors` with a `Content-MD5` that the URL didn't sign. AWS refuses headers that a presigned URL
    doesn't sign (403 `AccessDenied`), `Content-MD5` and `x-amz-meta-*` among them, so `Bucket.put_cors` signs `Content-MD5`
    and `Objects.put` sends metadata in the query.
  - Making a bucket that's there already and the keys' own: Floci and AWS in `us-east-1` say 200, AWS elsewhere 409
    `BucketAlreadyOwnedByYou`; someone else's is 409 `BucketAlreadyExists`. AWS needs a `LocationConstraint` outside
    `us-east-1`.
  - Otherwise what both tests check is the same on both: signatures, policy conditions, sizes and expiry, ranges (nothing
    past the end), deletes of what isn't there, `NoSuchUpload` and CORS preflights (403 for another origin). AWS still serves
    a new bucket in the path (`in_path`) in `us-east-1` and `us-west-2`.
- `Objects.Live` and `Uploads.Live` take their `http.ClientTimeout` as a parameter, `bucket.TIMEOUT` unless the caller knows
  better: Blood 0.0.30 has no default values for a layer's parameters.
