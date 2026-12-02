# My resume as a static website on AWS (S3 + CloudFront)

My resume, hosted on infrastructure I built myself: an Amazon S3 bucket served through Amazon CloudFront over HTTPS.

Live: https://droxpx02hkmc8.cloudfront.net

## Architecture

```
Visitor ──HTTPS──> CloudFront (edge cache, default certificate)
                        │  Origin Access Control (signed requests)
                        ▼
                 S3 bucket (private) ── index.html, style.css, error.html, headshot.jpg
```

## How I built it, and why each step

1. **S3 bucket + static website hosting.** S3 stores the files and can serve them as a website with no server to run or patch. Trade-off: the S3 website endpoint is HTTP only, and the bucket has to be public for it to work.
2. **Bucket policy for public read** (`bucket-policy-version1.json`). Version 1 opened `s3:GetObject` to everyone so the S3 website endpoint could serve the page. That works, but it means anyone can read the bucket directly.
3. **CloudFront in front of S3.** CloudFront gives HTTPS with its default certificate (no domain needed) and caches the site at edge locations close to visitors, so it loads faster and S3 gets fewer requests.
4. **Origin Access Control (OAC).** CloudFront signs its requests to S3, and the bucket policy allows only this distribution. The bucket no longer needs to be public, so CloudFront becomes the only way in.
5. **Default root object = `index.html`.** Without it, the bare CloudFront URL returns an error instead of the page.

## What I learned

- The browser warning on the S3 website endpoint is the reason CloudFront exists here: S3 website hosting doesn't do HTTPS.
- Public bucket vs OAC is the real security decision. Public is simpler; OAC keeps the bucket private and puts one controlled door in front of it.
- Updating the site means uploading the new file to S3. CloudFront may keep serving the cached copy until it expires, unless you invalidate it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The resume page |
| `style.css` | Styling |
| `error.html` | Error page for missing paths |
| `headshot.jpg` | Photo |
| `bucket-policy-version1.json` | Version 1 public-read policy (replace `YOUR-BUCKET-NAME`) |

## Cost

S3 storage for a few hundred KB, plus CloudFront requests, which AWS's free allowance covers for a site like this. Close to $0 a month.

Part of Raj Saha's Become An AWS SA bootcamp.
