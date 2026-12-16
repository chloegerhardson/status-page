# Host the status page on S3, CloudFront, and HTTPS

The page is a static site. A push of `status.json` to `main` runs `.github/workflows/deploy.yml`, which runs `python generate.py` and writes `public/index.html`. GitHub Pages serves that folder today. This runbook puts the same `public/` files in a private S3 bucket and serves them through CloudFront over HTTPS.

The bucket and CloudFront stay off the cluster, in `us-east-1`, so the page is still up when login, storage, or the scheduler is down.

The intern site is the pattern: `intern.techsquare.com` on the `techsquare.com` zone, distribution `d3h198rls94vr1.cloudfront.net`, certificate in `us-east-1`. The status page hostname, hosted zone, bucket name, and distribution are not chosen yet. Fill those in before requesting the certificate.

```text
Browser → https://<status hostname>
       → Route 53 A/AAAA alias → CloudFront distribution
       → CloudFront origin access control → private S3 bucket
```

Two DNS records are involved. An ACM validation CNAME uses an underscore-prefixed name that ACM generates. The website record is an alias A (and optionally AAAA) from the status hostname to CloudFront. The names differ, so they do not conflict.

## Before you begin

- Access to the AWS account, the S3 bucket, CloudFront, ACM, and the Route 53 hosted zone.
- The custom hostname, and a hosted zone that is authoritative for it.
- This repo's deploy workflow still building `public/` from `status.json`.

## 1. Prepare the bucket and the GitHub sync

Create one S3 bucket in `us-east-1`. Do not turn on S3 static website hosting. Origin access control does not work with the website endpoint. CloudFront uses the bucket's REST endpoint.

This page does not need a second dev bucket.

On this GitHub repo, add:

- `AWS_S3_BUCKET_MAIN`, the status page bucket
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

The key needs to write and delete objects in that bucket. It is the publisher. Visitors do not use it.

Keep the build in `.github/workflows/deploy.yml`. After `python generate.py`, sync `public/` to the bucket with `jakejarvis/s3-sync-action`, the same action as the intern playbook, with `--delete`. Region is `us-east-1`. `SOURCE_DIR` is `public`.

Leave the GitHub Pages job in place until the CloudFront URL serves the same page. A push to `main` then updates Pages and the bucket.

## 2. CloudFront and origin access control

Create a distribution, or edit the one for this site.

- Origin: the bucket's S3 REST endpoint.
- Origin access control: sign requests, protocol SigV4.
- Default root object: `index.html`.
- Viewer protocol policy: redirect HTTP to HTTPS.

Save and wait until the distribution is deployed. Record the distribution ID and the `*.cloudfront.net` name.

The bucket policy must allow `s3:GetObject` for `cloudfront.amazonaws.com`, limited by `AWS:SourceArn` to this distribution. If CloudFront offers a bucket policy, review it and apply it.

If the bucket is still public from an earlier test, leave that access until this distribution works. Remove it in the last step.

## 3. Request the certificate

Open AWS Certificate Manager in **US East (N. Virginia)**, `us-east-1`. CloudFront only uses a viewer certificate from that Region.

Request a public certificate for the exact status hostname. Choose DNS validation. Copy the CNAME name and value ACM shows. Those values are unique to this certificate.

## 4. Add the validation CNAME

In the status page's Route 53 hosted zone, create that CNAME. ACM's **Create records in Route 53** shortcut does this when the zone is in the same account.

The form may want the name without the zone suffix. The finished name must match ACM exactly, including the underscore prefix.

Wait until the certificate status is **Issued**. Leave the validation CNAME in place so ACM can renew the certificate. That record does not send visitors to the site.

## 5. Attach the hostname and certificate

On the distribution, under alternate domain names, add the status hostname. Select the issued certificate. It must be in `us-east-1` and it must cover that exact name.

Wait until the distribution status is **Deployed**.

## 6. Point DNS at CloudFront

In the same hosted zone, create an A record for the status hostname. Set alias to yes, and choose this CloudFront distribution as the target. Do not put `https://` in the target.

Add an AAAA alias to the same distribution if IPv6 is wanted.

Do not also create a CNAME for that same hostname. The ACM validation CNAME is a different name, so it stays.

## 7. Check the site

After the distribution is deployed and DNS has propagated:

| Test | Expected |
| --- | --- |
| `https://<status hostname>` | The status page loads, and the certificate is valid |
| `http://<status hostname>` | Redirects to HTTPS |
| `https://<distribution>.cloudfront.net` | Loads while that hostname is still enabled |
| Direct S3 object URL | Access denied once the bucket is private |

```bash
dig <status hostname>
curl -I https://<status hostname>
```

A failure is one of: certificate Region or status, the alternate domain name, the distribution still deploying, the alias target, or the bucket policy. A 403 from CloudFront is a missing `index.html`, a wrong root object, or a bucket policy that does not allow this distribution.

Open the CloudFront site and the GitHub Pages site after a push. They should show the same page.

## 8. Block direct S3 access

Do this only after the CloudFront site works.

Turn on all four S3 Block Public Access settings. Remove public bucket-policy statements and public ACLs. Keep the statement that allows `s3:GetObject` for `cloudfront.amazonaws.com` with `AWS:SourceArn` set to this distribution.

The GitHub key still publishes through IAM. Block Public Access does not stop that sync.

Check again: the custom domain still loads, and an anonymous request straight to S3 is denied.

A private bucket stops people from reading objects by the S3 URL. It does not hide the CloudFront URL. Anyone who has the status hostname can still open the public page.

## 9. Remove GitHub Pages

When people use the CloudFront URL, remove these from `.github/workflows/deploy.yml`:

- `permissions` for `pages` and `id-token`
- the `concurrency` group named `pages`
- the `deploy` job that uses `actions/deploy-pages`
- the `github-pages` environment
- `actions/upload-pages-artifact`

The S3 sync stays. It is what updates the origin.

## What does not change

`update_status.py` still edits `status.json`. Commit that file and push to `main`. The workflow rebuilds `public/` and the sync copies it to the bucket. CloudFront serves that bucket. The page still shows only the four states. The note, the maintenance window, and a pinned state stay staff actions.

## Values still open

| Item | Value |
| --- | --- |
| Custom hostname | |
| Route 53 hosted zone | |
| S3 bucket name | |
| CloudFront distribution ID | |
| CloudFront domain | |
| ACM certificate ARN | |

## Checklist

- [ ] Bucket in `us-east-1`, website hosting left off, `public/` syncing from this repo
- [ ] CloudFront origin is the S3 REST endpoint, with origin access control signing SigV4
- [ ] Default root object `index.html`, HTTP redirected to HTTPS
- [ ] Public certificate requested in `us-east-1` for the exact hostname
- [ ] Validation CNAME added, certificate **Issued**, validation record kept
- [ ] Hostname and certificate attached, distribution **Deployed**
- [ ] Alias A record (and AAAA if wanted) points at that distribution
- [ ] HTTPS, the HTTP redirect, and a direct S3 denial all checked
- [ ] Block Public Access on, public policies removed, origin access control statement kept
- [ ] GitHub Pages removed from the workflow after the CloudFront site is the one in use
