# Identical SVG content, different delivery types and browser behavior

**Mohammad Amin Asadi** · Anonymized web security finding

The most informative line in my notes came from the browser: the script displayed the origin of the host serving the uploaded file. The address still ended in `.png`. I compared that visit with an earlier one in which I had opened a separate asset URL with the same filename extension and seen no script execution. Both responses succeeded. Both contained the same SVG bytes. What changed was the media type on the response.

## Two deliveries of the same file

The following are edited excerpts from my session notes. The host and path are placeholders. The notes preserve the status and media type for each response, but only an abbreviated body. I have omitted the body from both excerpts. They are not full packet captures.

**Representative request shape (different object identifiers in each run)**

```http
GET /[redacted]/[asset-id].png
Host: [asset host redacted]
```

**A · Baseline response**

```http
HTTP/2 200 OK
Content-Type: image/png
```

I observed no script execution on direct navigation. That gave me a baseline for the second visit. It did not establish that the browser had successfully decoded the bytes as a PNG image.

**B · Response associated with execution**

```http
HTTP/2 200 OK
Content-Type: image/svg+xml
```

On direct navigation, the embedded script ran and displayed the asset host’s origin. The HTTP excerpt documents what the service returned. The origin display was a separate observation in the browser. Together they show that the stored file could be delivered as an executable document on that host.

## Evidence limitations

The session notes contain distinct object identifiers for the two runs. They also flag a discrepancy between the recorded upload header and the narrative for the executing run. The delivery responses and browser observations support the reported outcome, but the original upload header requires independent capture verification.

## Where the upload policy lost effect

The architecture comprised an application GraphQL authorization request, a presigned object-storage upload, and CDN delivery. The recorded signature metadata did not bind the media-type header; this is a policy boundary, not evidence of signature forgery.

The application made an image-type decision when it authorized the upload. A storage component subsequently accepted the object and its media-type metadata, and a delivery component used that metadata when serving the published file. The recorded responses were consistent with the storage metadata determining the delivered type. The PNG filename survived the entire process, even when the delivery response described an SVG document.

The design issue was a gap between two decisions: **permission to upload an image** and **permission to publish these particular bytes as a browser document**. The first decision did not establish that the final asset satisfied the image policy. This interpretation is based on externally observed behavior. The notes do not include a review of the service implementation or its configuration.

## Security impact

The content persisted beyond the upload request. Opening the resulting asset directly was enough to reach the recorded execution context. For triage, the next question is what authority the asset origin carries in a visitor’s browser. The notes establish execution in my browser on that origin. They provide no observation of another user opening the asset, script execution in the application’s embedded preview, access to an authenticated session, or exposure of application data. Severity and remediation status remain unverified.

## Remediation and acceptance criteria

For an uploader intended to publish raster images, keep incoming files private while processing them. Decode each accepted image, generate a fresh raster output, and let the publishing service set the response type from the generated format. Publish only after conversion succeeds. This makes the bytes that passed processing the same bytes that visitors receive.

| Engineering check | Acceptance criterion |
| --- | --- |
| A supported raster image completes processing | The public response contains the generated image, can be decoded in the expected format, and declares that format. |
| The input cannot be processed under the image policy | Processing fails and no public copy of the input becomes available. |
| Client metadata conflicts with the generated format | The public response still describes the generated output. |
| Assets published before the fix remain accessible | Existing objects are reviewed and affected cached copies are removed or replaced. |

No post-fix retest is recorded. The criteria above describe how the service owner could verify a fix.

[OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
