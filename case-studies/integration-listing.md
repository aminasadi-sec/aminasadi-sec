# Two fields, two outcomes: Stored script execution in an integration listing

*An anonymized case study in how a saved value was rendered in a developer’s browser.*

The first clue was a formatting tag in an API response. We had entered markup into an integration’s setup instructions, and the application returned it intact. At that point, a secure implementation could have produced exactly the same response: a page can safely display text that contains markup.

The finding came when we opened the integration listing. The saved instructions were rendered as active content, and script executed in our authenticated browser session. On the same listing, a partner-information link handled the tested input differently. That comparison narrowed the report to a specific field and view.

## From saved text to browser execution

| Observation from the session | What it established |
| --- | --- |
| The create response returned formatting markup inside a text value. | The API preserved markup on the observed round trip. The browser behavior was still unknown. |
| The listing displayed the saved instructions, and script ran in our session. | The stored value reached a rendering context that permitted execution. |
| The submission screen indicated that integrations undergo review before publication. | A review workflow existed. Its rendering behavior remained unverified. |

These observations point to a concrete acceptance test. Changing the API response could make the formatting tag disappear from a traffic capture while leaving a previously saved entry dangerous to open. Verification needs to include the page where someone reads the instructions.

## The neighboring link

The partner-information link did not execute script with the tested value. In a separate observation, its rendered output represented a quotation mark as `&quot;`, and the value remained inside the link attribute.

That negative result helped define the fix. The evidence implicated the instructions renderer. It did not establish a form-wide failure or prove that the link was safe for every possible input.

## Who was exposed?

We observed execution in the submitting account. The outstanding question was whether another reader received the same rendering. A reviewer could see the same component, a separately escaped view, or plain text. The submission notice alone could not distinguish those possibilities.

The record establishes stored script execution in the author's session. It contains no observation of execution in a reviewer’s browser, another tenant’s session, or a public visitor’s browser. No account takeover or severity rating is claimed.

## Related research and limits

The class also investigated cross-origin trust between the asset and authentication services. A related chain was reproduced in a separately controlled laboratory environment. This is not evidence of production account takeover or of execution in a reviewer session.

## Remediation and acceptance criteria

If setup instructions are plain text, insert the value as text. If formatting is required, define the allowed markup and apply a maintained HTML sanitizer before rendering. Include previously saved entries in verification.

| Acceptance check | Expected result |
| --- | --- |
| Open a previously affected entry after the fix. | The instructions remain readable and scripted content does not execute. |
| Open a controlled test entry in each supported author, review, and published view. | Each view enforces the intended policy. Record the result separately for each view. |
| Save ordinary instructions with punctuation, line breaks, and supported formatting. | Legitimate content remains usable. |
| Check the neighboring partner link. | Allowed links still work and the value remains confined to its intended attribute. |

*Evidence basis: session notes. The checks above are proposed verification work. No post-fix retest was recorded.*
