# Host the status page on S3

The page is a static site. GitHub Actions already builds it from `status.json` into `public/` and GitHub Pages serves it. The intern playbook uses the same kind of build, then syncs the files to an S3 bucket. This page can do that too. The checker on `mgmt0001` does not change. A push of `status.json` to `main` is still what rebuilds the site.

The playbook workflow is `intern-playbook/.github/workflows/deploy-to-s3.yml`. This repo's workflow is `.github/workflows/deploy.yml`.

The bucket stays off the cluster, in `us-east-1`, so the page is still up when login, storage, or the scheduler is down.

## 1. Make the bucket

In AWS, create one S3 bucket in `us-east-1` for this site. Turn on static website hosting. The bucket, who can read it, and the URL in front of it are set up in AWS. They are not in this repo.

A second bucket is only needed for a dev copy. The playbook has one. This page does not need one.

## 2. Add the GitHub secrets

On this GitHub repo, add the same secrets the playbook uses:

- `AWS_S3_BUCKET_MAIN` is the status page bucket
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

The key needs to write objects in that bucket.

## 3. Sync `public/` from the existing workflow

Keep the build in `.github/workflows/deploy.yml`. It checks out the repo, installs Jinja2, and runs `python generate.py`.

After that step, sync `public/` to the bucket with `jakejarvis/s3-sync-action`, the same action as the playbook, with `--delete`. Region is `us-east-1`. `SOURCE_DIR` is `public`. The bucket and keys come from the secrets above.

Leave the GitHub Pages job in the workflow while you check the bucket. A push to `main` will update both.

## 4. Confirm, then drop GitHub Pages

Open the S3 site and the GitHub Pages site after a push. They should show the same page.

When people use the S3 URL, remove the Pages pieces from `.github/workflows/deploy.yml`:

- `permissions` for `pages` and `id-token`
- the `concurrency` group named `pages`
- the `deploy` job that uses `actions/deploy-pages`
- the `github-pages` environment

Also remove `actions/upload-pages-artifact`. The sync step replaces it.

## What does not change

`update_status.py` still edits `status.json`. Commit that file and push to `main`. The workflow rebuilds `public/` and the sync copies it to the bucket. The public page still shows only the four states. The note, the maintenance window, and a pinned state stay staff actions.
