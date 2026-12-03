# When an image upload became an executable document

**Mohammad Amin Asadi** · Anonymized web security finding

An image uploader assigned a PNG filename to an asset that contained SVG content. When I opened the published file directly, its embedded script ran in my browser and displayed the origin of the asset host. That last detail defined the scope of the finding: I had evidence of stored script execution on the host that delivered the file. Access to the main application or another user’s data remained an open question.

## The comparison that established the finding

A file ending in `.png` contained SVG markup. That observation alone could only tell me what the uploader would store. To understand what a reader of the file would experience, I compared two direct browser visits recorded in my test notes.

| Evidence | First observation | Second observation |
| --- | --- | --- |
| Stored content | SVG document with an embedded script | Same bytes |
| Filename suffix | `.png` | `.png` |
| Delivery response | HTTP 200, reported as PNG | HTTP 200, reported as SVG |
| Browser result on direct navigation | No script execution observed | Script ran and displayed the asset host’s origin |

Both responses succeeded. The filename and content were the same across the comparison. The observable difference that explained the browser result was how the delivery service described the content. Displaying the origin gave the second observation a concrete meaning: it identified the browser security context in which the stored content executed.

## Where the upload policy lost effect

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

These criteria are proposed verification work. No post-fix retest is recorded. The evidence table summarizes the original observations in anonymized form. The organization, infrastructure identifiers, and raw requests are omitted from this public edition.

[OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
