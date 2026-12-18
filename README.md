### Vulnerability Description

During my security assessment, I identified that the target website does not implement the Content-Security-Policy (CSP) HTTP response header.

CSP is a browser security mechanism that helps mitigate several types of attacks, including certain Cross-Site Scripting (XSS) attacks and unauthorized resource loading.

The absence of this header reduces the website's defense-in-depth security.

However, the absence of CSP alone does not prove that the website is vulnerable to session theft or Clickjacking. Further testing is required to determine the actual security impact.

### Proof of Concept

I used an HTML iframe to perform an initial framing test:

```html
<iframe
    src="https://TARGET-DOMAIN/"
    width="800"
    height="600">
</iframe>
```

### Security Impact

The missing CSP header represents a security hardening weakness.

If the website also lacks appropriate anti-framing protections, such as `X-Frame-Options` or CSP `frame-ancestors`, it may be possible to embed the website in an external page.

Actual Clickjacking impact depends on whether sensitive user actions can be triggered through this framing behavior.

### Recommendation

Implement a suitable Content-Security-Policy header based on the application's requirements.

For clickjacking protection, configure:

- CSP `frame-ancestors`.
- `X-Frame-Options` as a legacy compatibility measure.

