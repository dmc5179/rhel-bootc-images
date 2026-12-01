# Design: building the AWS AMIs with an OpenShift pipeline (connected and air-gapped)

Status: plan only, nothing built. Researched 2026-12-01 from Red Hat documentation as indexed by the
Red Hat knowledge portal. Out of scope: oc-mirror (only what each product says it supports
disconnected was checked).

**Pages to read on the live portal before finalizing** (they exist and are relevant, but the index
returned only their navigation): RHEL 10 "Build bootc images in offline and air-gapped
environments", "Deploy bootc images to air-gapped and custom disk structures", and "Prepare and
upload AMI images to AWS".

## Today vs. target

Today `build-image.sh` runs on a Fedora workstation or RHEL host: podman build of
`targets/<name>/Containerfile` (RHEL packages through in-build RHSM registration), flatten with
`bootc-base-imagectl rechunk`, bootc-image-builder `--type ami`, then `targets/aws/upload.sh`
(S3 → import-snapshot → register-image → wait until available → tag).

Target: the same steps as an OpenShift Pipelines (Tekton) pipeline, with Red Hat Satellite as the
content source and registry, working both connected and air-gapped (for example a private AWS
region with no internet access).

## What the docs say each piece supports

| Step | Product | Supported | Not supported or not documented |
|---|---|---|---|
| Build the bootc image | OpenShift (buildah in Pipelines, or Builds for Red Hat OpenShift) | Container support policy: "Podman, Buildah and OpenShift are the only supported tools" for extending Red Hat base images. RHEL 10 image mode guide 1.1: OpenShift is a build tool; CI/CD automates it. | — |
| RHEL packages in the build | Builds for Red Hat OpenShift, Shared Resources | The Insights Operator imports Simple Content Access certificates into `etc-pki-entitlement` (`openshift-config-managed`); a `SharedSecret` mounts it into buildah builds. | Insights fetches the certificates from OpenShift Cluster Manager over the internet. No disconnected path for that secret is documented. |
| Base image and RPM content | Satellite 6.17+ | Image mode guide 1.3: Satellite "can mirror the base rhel10/rhel-bootc image ... and publish derived images through Content Views". Satellite 6.18 *Managing content* ch. 14: import container repositories, registry per lifecycle environment, push and pull. | — |
| Moving content to an air-gapped Satellite | Satellite export/import | Exports can include "Ansible collections, Docker content, Custom file type content, Kickstart repositories, Yum content"; content view versions export upstream and import downstream. | "You cannot export Ansible collections or Docker content in the syncable format." Containers need the regular importable export. |
| Pipelines in a disconnected cluster | OpenShift Pipelines 1.20 | "Red Hat OpenShift Pipelines Operator in a restricted environment" (mirror the Pipelines images). Resolvers (git, cluster, bundle, hub) can each be enabled, disabled and configured. | The hub resolver targets an external catalog by default; in an air gap use the cluster or bundle resolver and an internal Git server. |
| Flatten and create the AMI disk image | `rechunk`, bootc-image-builder | Documented as privileged podman runs on a RHEL host with `/var/lib/containers` mounted. Image mode guide 6.1: "Create a CI/CD pipeline that uses a RHEL-based system to build images". | No RHEL or OpenShift doc covers running bootc-image-builder or rechunk inside an OpenShift pod. The only documented in-cluster case is Red Hat Edge Manager's image builder worker: privileged pod (SYS_ADMIN, MKNOD, SYS_CHROOT, SETFCAP) under its own SCC (see `docs/rhem-image-builder-evaluation.md`). |
| Upload the AMI | bootc-image-builder upload or AWS CLI | Needs an S3 bucket, the `vmimport` role and AWS credentials. RHEL 10 upload doc: image-builder uses the AWS Go SDK v2, which "does not natively support dynamic credentials" (SSO). | Nothing in Red Hat docs about custom AWS CA bundles or endpoints for image-builder's uploader. VM Import/Export availability in private regions is an AWS question. |
| An OpenShift cluster inside a private AWS region | OpenShift 4.22 on AWS | "Installing a cluster on AWS into a government or secret region": needs a custom RHCOS AMI and a custom CA in `additionalTrustBundle`, because "the AWS API requires a custom CA trust bundle". | "Installing a cluster on AWS into a secret or top-secret region by using the Cluster API implementation has not been tested as of the release of OpenShift Container Platform 4.22", plus a known Network Load Balancer security-group issue that "causes installations in these regions to fail". |

## Design A: connected, or through Satellite

```
Git (Containerfiles)
 └─ OpenShift Pipelines PipelineRun (trigger: commit, schedule, or new errata in Satellite)
    1. clone       internal Git
    2. build       buildah: FROM <satellite>/rhel10-bootc:10.2, RPMs from Satellite repos
    3. flatten     bootc-base-imagectl rechunk                      (privileged)
    4. scan/sign   optional: CycloneDX SBOM, cosign signature
    5. push        Satellite registry (or Quay) -> content view -> lifecycle "dev"
    6. disk image  bootc-image-builder --type ami                   (privileged; raw image on a PVC)
    7. import      targets/aws/upload.sh logic: S3 -> import-snapshot -> register-image
                   -> wait until "available" -> tag; AWS credentials from OpenShift (STS/IRSA)
    8. promote     Satellite lifecycle dev -> prod; hosts follow it with `bootc upgrade`
```

What maps directly from this repo:

| Pipeline step | Repo source |
|---|---|
| 2. build | `targets/*/Containerfile`, `lib/rhsm-dnf-install.sh` (cleanup, release lock) |
| 3. flatten | `lib/rechunk.sh` |
| 6. disk image | the bootc-image-builder call in `build-image.sh` |
| 7. import | `targets/aws/upload.sh` (AWS CLI, waits for `available`, `AWS_TAGS`; avoids the SDK's credential limit) |

What changes:

- **Entitlements come from Satellite**, not the tmpfs RHSM credentials. Mount the Satellite repo
  configuration and a Satellite-issued client certificate into the build as Secrets. Edge Manager's
  docs describe the same pattern (entitlement certificate, `redhat.repo`, `rhsm` config and CA as
  Secrets, including an offline `.repo`); it's the closest documented template, but Red Hat doesn't
  document it for plain Tekton.
- **Steps 3 and 6 need a privileged SCC** scoped to one pipeline service account, on nodes that
  allow loop devices.
- **Pin the base image** (`:10.2`, not `latest`) and keep the shared installer's release lock;
  Satellite content views carry newer minor-release content unless the view itself is pinned.

## Design B: air-gapped (for example a private AWS region)

The pipeline steps stay the same; where things run and where content comes from changes.

1. **The connected (low) side does all content intake.** An upstream Satellite syncs RHEL 10
   BaseOS and AppStream (yum), plus `rhel10/rhel-bootc` and `rhel10/bootc-image-builder` (container).
2. **Cross the gap with Satellite export/import**, using the regular importable format for the
   container repositories (syncable exports exclude containers). Yum content can use either format.
   That covers the base image, the builder image and the RPMs.
3. **The disconnected (high) side:**
   - Satellite serves the registry and repositories to the cluster and to deployed hosts.
   - OpenShift Pipelines runs from mirrored images; hub resolver off; tasks from the cluster or
     bundle resolver; internal Git.
   - Entitlements must come from Satellite: the Insights-based `etc-pki-entitlement` secret can't
     refresh without internet access.
4. **Where the cluster runs** is the biggest decision:
   - **Option 1 (recommended): cluster on the high side outside the private region** (on-premises
     or another network on the same side of the gap). Documented and supported. The pipeline needs
     a path to the private region's S3, EC2 and STS endpoints, with the region's custom CA bundle
     (`AWS_CA_BUNDLE`, as the OpenShift docs require for those regions).
   - **Option 2: cluster inside the private region.** Flagged untested on 4.22 with a known
     install-blocking load balancer issue, and needs a custom RHCOS AMI. Avoid until documented as
     tested.
5. **Import the AMI in the region** with the AWS CLI flow from `targets/aws/upload.sh`, plus
   `AWS_CA_BUNDLE` and the region's endpoints, rather than bootc-image-builder's built-in upload
   (custom CA and endpoint behaviour undocumented). Confirm in the region's AWS docs that VM
   Import/Export (`import-snapshot`) is available.
6. **Updates:**
   - Running hosts track the high-side Satellite registry, so `bootc upgrade` works without internet
     access once the rebuilt image is promoted.
   - New AMIs need the pipeline to run again.
   - Hosts that can't reach any registry: see the RHEL 10.3 air-gapped pages listed above and the
     image mode guide's offline update section (`bootc switch` to local storage).

## Open questions

1. **Support for bootc-image-builder and rechunk in OpenShift pods.** Not documented outside Edge
   Manager. Ask Red Hat, or keep a RHEL VM (for example under OpenShift Virtualization, or
   standalone) as the disk-image builder the pipeline calls.
2. **Satellite client certificates for builds:** how the pipeline obtains and rotates one (for
   example a build identity registered with an activation key, certificate stored as a Secret).
   This is an inference; the pattern isn't documented for Tekton.
3. **The three RHEL 10.3 air-gapped and AMI pages** listed at the top: check for constraints not
   covered here.
4. **AWS side:** VM Import/Export, S3 and STS endpoints, and the `vmimport` role in the target
   private region.
5. **OpenShift in the private region:** whether a later release is tested there, if Option 2 is
   wanted.

## Sources

- RHEL 10 *Using image mode for RHEL to build, deploy, and manage operating systems* (sections 1.1,
  1.3, 6.1, 6.7, 8.11, 9.5, 11): https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/10/html-single/using_image_mode_for_rhel_to_build_deploy_and_manage_operating_systems/index
- RHEL 10 "Build bootc images in offline and air-gapped environments": https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/10/install-creating_an_image_mode_in_offline_and_air_gapped_environments
- RHEL 10 "Deploy bootc images to air-gapped and custom disk structures": https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/10/install-deploy_bootc_images_to_air_gapped_and_custom_disk_structures
- RHEL 10 "Prepare to manually upload AWS AMI images": https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/10/deploy-preparing_to_manually_upload_aws_ami_images
- Builds for Red Hat OpenShift 1.9, *Work with Shared Resources* (1.3 Building images using RHEL entitlements): https://access.redhat.com/documentation/en-us/builds_for_red_hat_openshift/1.9/html-single/work_with_shared_resources/index
- Red Hat OpenShift Pipelines 1.20, *Installing and configuring* (1.3 restricted environment, 3.8 resolvers): https://access.redhat.com/documentation/en-us/red_hat_openshift_pipelines/1.20/html-single/installing_and_configuring/index
- Red Hat Satellite 6.18, *Managing content* (ch. 11 export/import, ch. 14 container images): https://access.redhat.com/documentation/en-us/red_hat_satellite/6.18/html-single/managing_content/index
- Red Hat Satellite 6.17 release notes (image mode host management): https://access.redhat.com/documentation/en-us/red_hat_satellite/6.17/html-single/release_notes/index
- OpenShift Container Platform 4.22, *Installing on AWS* (3.4 disconnected, 3.7 specialized regions): https://access.redhat.com/documentation/en-us/openshift_container_platform/4.22/html-single/installing_on_aws/index
- Red Hat Container Support Policy: https://access.redhat.com/articles/2726611
- Red Hat Edge Manager 1.2, *Installing on OpenShift Container Platform* (image builder worker SCC, entitlement secrets): https://access.redhat.com/documentation/en-us/red_hat_edge_manager/1.2/html-single/installing_red_hat_edge_manager_on_red_hat_openshift_container_platform/index
