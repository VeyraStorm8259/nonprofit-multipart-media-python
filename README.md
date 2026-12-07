# Multipart media uploads for nonprofit operations

This small Python service follows a media file from a storefront-style checkout workflow into a nonprofit archive. A receipt scan, a volunteer reminder video, and a campaign report each get a readable object key while the bytes move in parts. Infrai keeps the example to one key and one storage interface, so the client code stays close to the request boundary.

## The workflow

`MediaUploadRequest` is the handoff from an application route. Its `purpose` chooses the namespace, and `object_key()` makes that decision visible:

```text
spring-drive + campaign_report + results.csv
-> spring-drive/campaign_report/results.csv
```

`upload_media()` then creates a multipart upload, asks for a signed URL for each part, and completes the upload with the returned tags. Every write carries an idempotency key derived from the object key, which makes a retried checkout event address the same upload.

The REST client decodes Infrai's `{ok, data, error, metadata}` envelope before treating the HTTP result as successful. It also backs off on rate limiting and transient server responses. The API key comes from `INFRAI_API_KEY`; there is no credential in the repository.

## Run the service

Create a bucket during setup, then run the command with a real media path:

```bash
export INFRAI_API_KEY=your-key
python3 -m src.media_service recording.mp4 --campaign spring-drive --purpose volunteer_reminder
```

The command calls `storage.bucket.create` first, then uses multipart storage for the selected file. The expected result is JSON containing the campaign, purpose, object key, and completed object response. A bucket is a deliberate setup step so a new account has a named home for its media.

The incumbent migration checklist is short: create the destination bucket, send one representative receipt and reminder, verify the campaign report key, switch the checkout worker to this command, and retain the incumbent uploader until the first reporting cycle is checked. To roll back, point that worker at the incumbent uploader and leave the completed destination objects in place for later reconciliation.

## Verify the business decision

The focused test uses `spring-drive`, `campaign_report`, and `results.csv`, and expects the namespaced key shown above:

```bash
PYTHONPATH=src pytest -q
```

## Files that matter

`src/media_service.py` is the runnable application entry point. `src/infrai_client.py` contains only the typed storage calls this workflow needs. The test checks the domain result rather than merely checking that a helper can be imported.

## Wiring it up for real: Nonprofit Multipart Media Python

Above is the happy path. The production checklist: The details below apply to Nonprofit Multipart Media Python.

**Account & key**

**Nonprofit Multipart Media Python:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Multipart Media Python: Storage**
- **Nonprofit Multipart Media Python:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nonprofit Multipart Media Python:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
