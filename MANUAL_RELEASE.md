# PICRYL Fork Release Process

This fork publishes private GHCR images, private OCI Helm charts, and release bundles from GitHub Actions.

## Release Tags

- Controller release tag: `controller-v1.15.1-picryl.1`
- Controller image tag: `v1.15.1-picryl.1`
- NGINX base image tag: `v2.3.0-picryl.1`
- Admission webhook certgen image tag: `v1.6.9-picryl.1`
- Helm chart version: `4.15.1-picryl.1`

## Required Version Consistency

Before publishing, ensure these committed files agree with the release tag:

- `TAG` contains the controller image tag without the `controller-` prefix.
- `charts/ingress-nginx/Chart.yaml` has `appVersion` matching `TAG` without the leading `v`.
- `charts/ingress-nginx/Chart.yaml` has the intended chart `version`.
- `charts/ingress-nginx/values.yaml` points at the PICRYL controller image tag.
- `deploy/static/**` controller image references match the same controller image tag.
- `images/nginx/TAG` contains the NGINX base image tag that the workflow will publish.
- `images/kube-webhook-certgen/TAG` contains the upstream webhook certgen tag; the workflow publishes it with the `-picryl.1` suffix.

The release workflow rejects a release when the pushed `controller-v*-picryl.*` tag does not match committed `TAG`, when chart `appVersion` or chart values do not match the controller tag, or when static manifests contain stale controller image references.

## Checklist

1. Start from a clean branch based on the latest accepted upstream release tag.
2. Make the release changes and verify the version consistency above in the committed tree.
3. Run `make test`.
4. Run `make lua-test`.
5. Run `make helm-test`.
6. Run `helm lint charts/ingress-nginx`.
7. Build the NGINX base image locally:

```bash
PLATFORMS=linux/amd64 IMAGE=ghcr.io/picryl/ingress-nginx/nginx TAG=$(cat images/nginx/TAG) make -C images/nginx build
```

8. Push the release branch to `picryl/ingress-nginx`.
9. Run the `Release` workflow with `controller_tag=v1.15.1-picryl.1`. The normal private release publishes `linux/amd64` artifacts using the committed `NGINX_BASE`. Leave `build_nginx_base=false` unless `images/nginx/TAG`, `NGINX_BASE`, or the NGINX rootfs build inputs changed and the NGINX base image must be rebuilt.
10. To publish by tag instead of manual dispatch, create and push the controller release tag:

```bash
git tag controller-v1.15.1-picryl.1
git push origin controller-v1.15.1-picryl.1
```

11. Watch the `Release` workflow complete.
12. Verify authenticated artifacts after logging in with a GitHub token that has package read access:

```bash
export GHCR_USER=your-github-user
export GHCR_TOKEN=your-token-with-package-read-access
echo "${GHCR_TOKEN}" | docker login ghcr.io --username "${GHCR_USER}" --password-stdin
echo "${GHCR_TOKEN}" | helm registry login ghcr.io --username "${GHCR_USER}" --password-stdin
docker buildx imagetools inspect ghcr.io/picryl/ingress-nginx/controller:v1.15.1-picryl.1
docker buildx imagetools inspect ghcr.io/picryl/ingress-nginx/controller-chroot:v1.15.1-picryl.1
docker buildx imagetools inspect ghcr.io/picryl/ingress-nginx/nginx:v2.3.0-picryl.1
docker buildx imagetools inspect ghcr.io/picryl/ingress-nginx/kube-webhook-certgen:v1.6.9-picryl.1
helm show chart oci://ghcr.io/picryl/ingress-nginx/charts/ingress-nginx --version 4.15.1-picryl.1
```
