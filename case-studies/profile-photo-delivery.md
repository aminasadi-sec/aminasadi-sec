# When a Profile Photo Has Two Representations

**Finding:** Stored SVG script execution on an image-serving origin  
**Program outcome:** Duplicate

The profile-photo service returned a resized JPEG during my first test. In a separate test, opening an original SVG directly caused the browser to execute its embedded script and display the image host’s origin. The resized image was a valid observation about one response. It could not tell me what a browser would receive when it opened an original file.

## What I observed

| Test | Evidence recorded in my notes | What it establishes |
| --- | --- | --- |
| Processed image | The upload accepted PNG data under a declared JPEG type. The processed response was recorded as a resized JPEG. | The declared input type and the recorded input bytes differed. The image service produced a raster response for this input. |
| Original document | Direct navigation to the stored SVG resulted in script execution. The browser displayed the origin of the image host. | The original was accessible as an active document. The execution context was the asset origin. |

These observations came from different inputs and delivery paths. They do not form a controlled comparison of the same SVG before and after processing. The record also does not show execution during an ordinary visit to a profile.

## What the signature established

The application selected a media type and included it in the upload signature. The SVG result was consistent with storage accepting the type the application had authorized. The session notes indicate that the application's accepted file-type enumeration included SVG. The original and transformed delivery paths therefore need distinct security policies, even when the upload signature is enforced correctly. There was no evidence in these observations of a forged signature or a change to the signed type.

For the engineering team, that distinction changes the fix. Tighter enforcement of an already signed media type would still leave a policy question: which representations of a profile photo should visitors be able to retrieve? If the product intends to publish raster images, the processed output and the retained original need separate publication decisions.

## Impact and triage

I observed execution in my browser on the image-serving origin. The test did not establish execution on the main application origin, access to a user session, or account takeover. I submitted the finding and the program marked it as a **duplicate**. I have no post-fix retest in these notes.

## Acceptance criteria for a fix

| Product requirement | Evidence that would verify it |
| --- | --- |
| Visitors receive a processed photo. | The publicly delivered bytes decode as the intended raster format, and the declared media type matches those bytes. |
| An original retained for processing stays private. | A public reader can retrieve the approved derivative while the original remains inaccessible, including for previously published assets. |
| Failed processing does not publish a fallback. | An unsupported or invalid image leaves no public original, and existing profile photos continue to render. |

*Evidence basis: anonymized research notes. The table summarizes the recorded observations. No raw HTTP transcript or vendor severity rating is supplied in this edition.*
