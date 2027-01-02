# blood-s3

An S3 client for [Blood](https://github.com/anomalyco/blood): a bucket's objects, browser uploads
(POST forms and presigned URLs) and multipart uploads, with in-memory buckets for tests. Package
and namespace `bucket` (a package named `s3` couldn't depend on Blood's `s3.sigv4`).

It adds to Blood's `s3.sigv4`, which signs requests and has no client: it takes and returns
`s3.sigv4.Credentials` and `s3.sigv4.Error`, and every URL it makes is signed by
`s3.sigv4.presign_url`. What it adds:

- `bucket.Bucket`: an endpoint, a region, a bucket name and the credentials, with the bucket in the
  host (AWS) or in the path (emulators), its `origin()` for a Content-Security-Policy, and
  `bucket.from_env()`.
- Presigned URLs for any request, and for a GET with the type and the `Content-Disposition` to
  answer with (`inline` or `attachment`, with any file name as RFC 5987 writes it).
- POST policy forms, which `s3.sigv4` doesn't sign, with conditions on the key, the size, the type,
  `x-amz-meta-*` and the redirect.
- `bucket.Objects` (head with size, type and metadata, ranges, put with metadata, delete, URLs, forms) and
  `bucket.Uploads` (multipart: start, part URLs, the parts that arrived, finish, abort), each with
  a `Live` layer over any `http.Client`, a `Memory` layer and a `None` layer.
- S3's XML: its errors' `<Code>`, multipart's answers and bodies, CORS rules.
- `bucket.floci`: a bucket in [Floci](https://github.com/floci-io/floci), an AWS emulator that checks
  signatures, for tests.

> Blood is pre-alpha, and so is this library.

## Adding it

```blood
deps: [
    Dep {
        name: "bucket",
        source: .Git { url: "https://github.com/jamesward/blood-s3", branch: "main", path: "bucket" },
        caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler],
    }
    Dep { name: "crypto", source: .Blood, caps: [] }
    Dep { name: "s3.sigv4", source: .Blood, caps: [] }
]
test_deps: [
    Dep {
        name: "bucket.floci",
        source: .Git { url: "https://github.com/jamesward/blood-s3", branch: "main", path: "floci" },
        caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler],
    }
]
```

`blood pkg lock` then prints the `Grant`s to add for `http`, which `bucket` uses, and for
`testcontainers`, which `bucket.floci` uses. `s3.sigv4` is needed only to name
`s3.sigv4.Credentials` or `s3.sigv4.Error`.

## The bucket

`bucket.from_env()` reads the bucket from the environment, or gives `None` when `S3_BUCKET` isn't
set, so that a server can start without one:

| Variable | |
|---|---|
| `S3_BUCKET` | the bucket's name |
| `AWS_REGION` | its region, `us-east-1` when it's not set |
| `S3_ENDPOINT` | another server than AWS's, such as `http://127.0.0.1:4566`; the bucket is then in the path |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | the keys |
| `AWS_SESSION_TOKEN` | a role's session token, when there's one |

A `bucket.Bucket` can also be written out: `endpoint`, `location` (the region: `region` is a
keyword), `name`, `credentials` and `in_path`.

```blood
pub fn readme.serve(move settings: Option<bucket.Bucket>) -> str needs { crypto.Crypto, http.Client, std.sys.Clock } fails { bucket.Error } {
    if settings is .Some(b) {
        provide { bucket.Objects.Live(b.clone(), bucket.TIMEOUT) } { readme.pages()? }
    } else {
        provide { bucket.Objects.None } { readme.pages()? }
    }
}
```

`Objects.Live` and `Uploads.Live` need an `http.Client` (any: `http.ClientFetch`,
`http.Client.Reactor`, ...), `std.sys.Clock` and `crypto.Crypto`: provide them once, at `main`
(`crypto.awslc.Live` in production). Each request the server makes goes to a URL presigned for a
minute and may take the `http.ClientTimeout` given (`bucket.TIMEOUT`: 5 s to connect, 15 s to the
headers, 30 s in all). For an emulator on this machine, the client must allow `http` and private
addresses. `Objects.None` is for a server without a bucket: nothing is there, deleting does
nothing, and the rest fails with `bucket.Error.NoBucket`.

## Uploads from a browser

A form lets a page POST a file straight to the bucket. The policy says what it may send; the page
adds the fields it lets start with anything:

```blood
pub fn readme.video_form(id: str) -> bucket.Form needs { bucket.Objects } fails { bucket.Error } {
    bucket.Objects.upload_form(bucket.Policy {
        key: .Is("media/${id}"),
        conditions: [
            bucket.Condition { field: .Redirect, value: .Is("https://example.com/uploaded?id=${id}") },
            bucket.Condition { field: .Meta { name: "title" }, value: .StartsWith("") },
        ],
        sizes: .Some(bucket.Sizes { least: 1, most: 100 * 1024 * 1024 }),
    })?
}
```

The page writes `form.url` as the form's `action`, a hidden `<input>` for each of `form.fields`,
in order, then the `x-amz-meta-title` input, and the `file` input last. A form is good for 15
minutes unless `expires` says otherwise. Afterwards, the server looks at what came:

```blood
pub fn readme.uploaded(id: str) -> Option<(str, str)> needs { bucket.Objects } fails { bucket.Error } {
    let .Some(head) = bucket.Objects.head("media/${id}")? else { return .None }
    let title = head.meta_value("title") ?? "My video"
    let play = bucket.Objects.get_url("media/${id}", bucket.Overrides { content_type: .Some("video/mp4") }, 3600)?
    .Some((title, play))
}
```

`head` decodes the metadata that S3 gives back as encoded words (RFC 2047), in as many words as
it takes; S3 drops the spaces at the ends of a value. `Objects.put` takes metadata too. `Objects.put_url`
is a URL a browser can `PUT` a file to; a bucket needs a CORS rule for that (`Bucket.put_cors`).

## Multipart uploads

A file sent in numbered parts, in any order, by whoever has the parts' URLs (at least
`bucket.MIN_PART` bytes each but the last, up to `bucket.MAX_PARTS`):

```blood
pub fn readme.record(key: str) -> (bucket.Upload, str) needs { bucket.Uploads } fails { bucket.Error } {
    let upload = bucket.Uploads.start(key, "video/webm")?
    let first = bucket.Uploads.part_url(upload, 1, 3600)?
    (upload, first)
}
```

`bucket.Uploads.parts` lists what has arrived, `finish` makes the file and `abort` drops the
parts. `bucket.finish_with_what_arrived` finishes with whatever came, and fails with
`bucket.Error.NoParts` when nothing did.

## Errors

`bucket.Error` is `Refused { status, code }` (S3's answer and the `<Code>` in it, also when it
comes with a 200, as finishing an upload can), `Unreachable`, `Strange` (an answer S3 doesn't
send), `Signing(s3.sigv4.Error)` (what `s3.sigv4` refused to sign, such as an empty key, or one with `?`,
`#`, CR, LF or NUL), `NoParts` and `NoBucket`. A `HEAD` that finds nothing is `None`, a range past the end
is empty, and deleting what isn't there succeeds.

The functions on `bucket.Bucket` (`presign`, `get_url`, `put_url`, `upload_form`, `origin`) take
the time and fail with `bucket.BadEndpoint` or `s3.sigv4.Error`.

## Tests

`Objects.Memory` and `Uploads.Memory` keep a bucket in memory. Their control services play the
browser: `bucket.ObjectsCtrl.submit` sends a form as S3 would take it (with the same statuses,
and refusing what the policy doesn't allow), `upload` and `fetch` use the URLs, and
`bucket.UploadsCtrl.put` sends a part:

```blood
provide { bucket.Objects.Memory } {
    let form = readme.video_form("v1")?
    assert bucket.ObjectsCtrl.submit(form, [("x-amz-meta-title", "Jump!")], std.bytes.of_str("a video").view_of()) == 303
    assert readme.uploaded("v1")? == .Some(("Jump!", "memory:get/media%2Fv1"))
}
```

`bucket.floci.with_bucket(name, cors) { b => ... }` runs Floci 2.8.0 with signature checking, makes
the bucket with those CORS rules and gives it to the block. Floci checks presigned URLs and POST
forms (their signatures, conditions, sizes and expiry) as AWS does, but takes form fields that the
policy doesn't name, and gives metadata from a form back as Latin-1 rather than as encoded words.
`Form.submit` POSTs a form as a browser does, to any server (`bucket.floci.submit` is the same).
`Bucket.create` (in the bucket's region; one that's there already and the keys' own is made),
`Bucket.put_cors` and `Bucket.drop` (the bucket and all that's in it) are for emulators in
development too, and for a test's own bucket.

`bucket/live_tests.blood` runs all of this against AWS S3 itself, in buckets it makes and deletes,
when `S3_LIVE=1` is set with keys in the environment (`AGENTS.md`).
