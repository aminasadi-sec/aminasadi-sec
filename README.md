# Mohammad Amin Asadi

**Web & API Security Researcher** · Open to penetration testing and application security roles

[معرفی فارسی](https://github.com/aminasadi-sec/aminasadi-sec/blob/main/README.fa.md) · [Email](mailto:mohammadamin.asadi.sec@gmail.com) · [HackerOne](https://hackerone.com/mohammadamin-asadi-sec)

I test web applications and APIs manually, with a focus on access control, session handling and how services interpret HTTP requests. Since 2024, I have practiced through security labs, authorized bug bounty programs and vulnerability disclosure programs.

## Featured work

### [SVG upload — stored script execution on an asset host](https://github.com/aminasadi-sec/aminasadi-sec/blob/main/case-studies/svg-upload.md)

I compared two browser observations of identical uploaded content, traced the difference to the published media type, and documented the limits of the observed impact and the checks a fix should pass.

### [Stored XSS in an integration listing](https://github.com/aminasadi-sec/aminasadi-sec/blob/main/case-studies/integration-listing.md)

Two fields on the same page produced different browser behavior. The report follows saved setup instructions into the author’s session and explains what the review workflow leaves unverified.

### [When a Profile Photo Has Two Representations](https://github.com/aminasadi-sec/aminasadi-sec/blob/main/case-studies/profile-photo-delivery.md)

An anonymized case study of original and processed image delivery, the scope of browser execution, and the program’s duplicate disposition.

### [Reflected XSS — Real-World Security Research](https://github.com/aminasadi-sec/aminasadi-sec/blob/main/security-research/reflected-xss-case-study.md)

An anonymized report documenting reflected input, browser execution, HTTP evidence and vendor disclosure correspondence. Vendor validation remains unverified.

### [Terraria PwnBox — Web Security CTF](https://github.com/aminasadi-sec/terraria-pwnbox-writeup)

I completed all 31 levels of this educational web security CTF. The portfolio contains 17 case studies from existing notes, 14 expanded analyses reconstructed with credited public sources, and a local Python archive utility. Original captures are not available for every level. The case studies emphasize HTTP analysis, access control, parser behavior, security impact, and defensive engineering.

- [Technical case studies](https://github.com/aminasadi-sec/terraria-pwnbox-writeup/blob/main/terraria-pwnbox.md)
- [Complete challenge reference and source comparison](https://github.com/aminasadi-sec/terraria-pwnbox-writeup/blob/main/challenge-reference.md)
- [Python archive helper](https://github.com/aminasadi-sec/terraria-pwnbox-writeup/blob/main/extract_nested_archives.py) and [regression tests](https://github.com/aminasadi-sec/terraria-pwnbox-writeup/blob/main/test_extract_nested_archives.py)

## Technical focus

| Area | Topics |
| --- | --- |
| Access control | Authentication, session management, authorization, IDOR/BOLA |
| Web security | XSS, insecure file uploads, business logic |
| API security | HTTP request/response analysis, API endpoints, GraphQL |
| Additional practice | SQLi, NoSQLi, SSRF, XXE, SSTI and other OWASP vulnerability classes |

## Tools & environment

- **Testing:** Burp Suite Professional, browser DevTools, Postman, curl
- **Supporting tools:** ffuf, nuclei, sqlmap
- **Scripting & environment:** Python, Bash, Ubuntu Linux, Git

## Research approach

- Understand application behavior and define a testable hypothesis.
- Validate observations within the authorized scope and document reproducible evidence.
- Explain the security impact, limitations, and potential remediation.

I distinguish lab exercises and research observations from confirmed production vulnerabilities. Private or undisclosed findings are not published here.
