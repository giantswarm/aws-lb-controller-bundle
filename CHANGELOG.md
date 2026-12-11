# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is rendered when the cluster serves the `policies.kyverno.io/v1` PolicyException API; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.
- Add `kyvernoPolicyExceptions.enabled` to turn off both PolicyExceptions.
- Forward `kyvernoPolicyExceptions` from the bundle to the workload chart, so `enabled` and `legacy.enabled` can be set on the bundle.

### Changed

- Move the `kyverno.io/v2` PolicyException from the `policy-exceptions` namespace to `kube-system`.

## [6.3.0] - 2026-12-07

### Added

- Label the member `OCIRepository` with `bundle.giantswarm.io/member-chart: aws-load-balancer-controller`, so a reservation can find it.

### Changed

- Replace `ociRepositoryUrl` with `apps.awsLoadBalancerController` (`chartName`, `version`), like the other bundles. The OCI URL is now derived from `chartName` (`oci://gsoci.azurecr.io/charts/giantswarm/<chartName>`), so a value that pointed to another registry or path needs another way to be set.
- The tag comes from `apps.awsLoadBalancerController.version`, which falls back to the chart `appVersion` when empty (the default), so releases keep moving the tag as before. The rendered `OCIRepository` is otherwise unchanged.

## [6.2.0] - 2026-11-19

### Added

- Read `region` and `vpcId` from the `<cluster>-crossplane-config` ConfigMap unless they are set explicitly, so the controller no longer needs the instance metadata service (IMDS) to find them.
- Make `PolicyException` CRs conditional on `kyverno.enabled` (default `true`) for use in adopted clusters that don't use Kyverno

## [6.1.0] - 2026-11-03

### Fixed

- Fix the broken CircleCI badge in the README: it pointed to the old repository name `aws-load-balancer-controller-app`.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- The VPA policy names the controller container again. Since the upstream chart became an aliased dependency the container is `upstream`, so the policy for `aws-load-balancer-controller` matched nothing and the VPA scaled the controller with no CPU floor. On a cluster with 6,600 Services it set a 230m CPU limit, the v3.6.0 cold start timed out on the Service informer sync, and the controller crash-looped.

### Added

- `verticalPodAutoscaler.minAllowed` (default `cpu: 200m`) sets the floor of the VPA recommendation for the controller container, in the workload chart and forwarded from the bundle chart.

## [6.0.0] - 2026-10-07

**BREAKING CHANGE**: this release introduces a new dependency on `alloy-podlogs-crds` `HelmRelease`. This is only available on Giant Swarm release v35.0.0 onward. Either use the latest v5 release of the `aws-lb-controller-bundle` App on v34 clusters, or set `podLogs.enabled: false`.

### Changed

- Update the pull request template to the current chart structure.
- Set `crds: CreateReplace` on install and upgrade of the bundle's `HelmRelease`, so Flux creates and updates the controller CRDs.

### Added

- Add a `PodLogs` resource to ship the controller logs to Loki, enabled by default through the `podLogs.enabled` value. When enabled, the bundle's `HelmRelease` depends on the cluster's `alloy-podlogs-crds` `HelmRelease`, available from cluster release v35. On older releases, set `podLogs.enabled: false`, or the controller is never installed or upgraded.

## [5.2.1] - 2026-09-30

### Changed

- Bump OCIRepository version to v1.
- Upgrade e2e tests to `apptest-framework` v5 and `clustertest` v5.
- Always create the Kyverno `PolicyException` for the controller. The controller now installs on clusters that enforce the restricted Pod Security Standards, where admission denied its Deployment before.

### Removed

- Removed the `global.podSecurityStandards.enforced` Helm value from both charts. It no longer has any effect.

## [5.2.0] - 2026-05-27

### Added

- Add `valuesFromSecret` value to optionally inject a Secret as an additional `valuesFrom` source in the HelmRelease.

## [5.1.0] - 2026-03-25

### Changed

- Update chart icon URL to use Giant Swarm hosted SVG icon.

## [5.0.3] - 2026-02-27

### Changed

- Update ABS config to replace `.appVersion` in Chart.yaml with version detected by ABS.

### Fixed

- Use `.Chart.AppVersion` instead of `.Chart.Version` for OCIRepository tag.

## [5.0.2] - 2026-02-26

### Changed

- Update IAM Policy in bundle to match the requirements for v3.0.0.

## [5.0.1] - 2026-01-29

### Fixed

- Fix JSON Schema `values.schema.json` fields that were incorrectly defined as `"type": "null"` to allow actual configuration values (strings, integers, booleans, arrays, objects) in addition to null.

## [5.0.0] - 2026-01-29

### Changed

- Upgrade aws-load-balancer-controller from v2.8.3 to v3.0.0.
- Remove PSPs
- Move PolicyException to policy-exceptions namespace.
- Migrate from ClusterID to ClusterName
- Add additional permissions elasticloadbalancing:DescribeListenerAttributes

## [4.0.0] - 2026-01-20

### Changed

- Move Giant Swarm specific values to the bundle chart. Clean up the aws-load-balancer-controller chart from any GS specific stuff.
- Shorten bundle chart name to `aws-lb-controller-bundle`

## [3.0.0] - 2025-12-03

### Changed

- Merge both the bundle and app chart into the same repository. Now the AWS Load Balancer Controller app and the bundle containing the necessary IAM resources (managed by Crossplane) will live in this repository.
- The bundle chart now deploys the workload cluster chart using Flux HelmRelease instead of App CR.
- Make sure both the bundle and app charts have been pushed to the catalogs before pushing to the capa app collection

## [2.2.1] - 2025-10-30

### Changed

- Updated E2E tests to use apptest-framework v2.0.1
- Add unhealthyPodEvictionPolicy to PodDisruptionPolicy
- Declare status port on deployment

## [2.2.0] - 2025-04-22

### Removed

- Get rid of legacy in-house slo framework.

### Changed

- Set home URL in chart metadata.

## [2.1.0] - 2024-09-23

### Changed

- Update to upstream version 2.8.3.

## [2.0.0] - 2024-09-11

### Changed

- Change versioning system to our own app version.

## [1.6.1-gs.3] - 2024-09-11

### Changed

- Update Kyverno PolicyExceptions to v2 and fallback to v2beta1.

### Removed

- Remove dependabot configuration, as we want to use Renovate.

## [1.6.1-gs2.1] - 2024-08-01

## Fixed

- Add missing tag for ALB cleanup

## [1.6.1-gs2] - 2024-07-31

### Changed

- Add default tag to enable loadbalancer cleanup

## [1.6.1-gs.1] - 2024-05-30

## [1.6.1] - 2024-03-12

### Fixed

- Add `Ingress` network policy to make the app work in `kube-system` namespace.

## [1.6.0] - 2024-02-01

### Changed

- Bump upstream chart version to v2.6.1.

## [1.5.1] - 2024-02-01

### Fixed

- Use correct role name for CAPA provider.

## [1.5.0] - 2023-10-30

### Added

- Add PSS exceptions.

## [1.4.3] - 2023-10-12

## [1.4.2] - 2023-10-12

### Fixed

- Fix usage of PSP

## [1.4.1] - 2023-09-26

## [1.4.0] - 2023-09-14

### Changed

- Set minimum CPU to `50m` in the VPA.

## [1.3.4] - 2023-08-28

### Fixed

- PSP name

### Changed

- Migration from monitoring labels to ServiceMonitor.

### Added

- Added a new psp for CAPA support.

## [1.3.3] - 2023-07-13

### Added

- `Values.image.registry`

### Changed

- Template for image reference in deployment.yaml
- `application.giantswarm.io/team` annotation to Phoenix

## [1.3.2] - 2023-06-30

### Changed

- Add VPA

### Fixed

- Detect China region to fix IRSA role

## [1.3.1] - 2023-04-24

### Changed

- Metadata: use SVG icon.

## [1.3.0] - 2023-04-12

### Added

- Add IRSA annotation automatically based on Account ID and Cluster ID.

## [1.2.1] - 2023-01-31

### Changed

- Add helpers for setting values `region`, `vpcId` and IAM role annotations automatically from Giant Swarm provided default cluster values.

## [1.2.0] - 2022-04-12

### Changed

- Enable PodDisruptionBudget to prevent unavailability of the admission webhook during cluster maintenances.

## [1.1.0] - 2022-03-17

### Changed

- Synchronize with upstream helm chart version 1.4.1 containing AWS Load Balancer Controller [v2.4.1](https://github.com/kubernetes-sigs/aws-load-balancer-controller/releases/tag/v2.4.1)

## [1.0.3] - 2021-12-17

### Changed

- Change README link to absolute path to avoid problems when it is shown in Happa.

## [1.0.2] - 2021-12-14

### Added

- Adds annotation `giantswarm.io/monitoring-app-label` to metrics (status) service as a persistent identifier for monitoring

## [1.0.1] - 2021-12-02

- Metrics service
- Giant Swarm monitoring labels to deployment template

## [1.0.0] - 2021-11-19

### Added

- Implement network policy to allow egress traffic

### Updated

- values.yaml with resource limits/requests
- values.yaml validation schema

## [0.1.0] - 2021-11-19

### Added

- Upstream helm chart
- Automatic clusterName
- App description in README.md

[Unreleased]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v6.3.0...HEAD
[6.3.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v6.2.0...v6.3.0
[6.2.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v6.1.0...v6.2.0
[6.1.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v6.0.0...v6.1.0
[6.0.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.2.1...v6.0.0
[5.2.1]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.2.0...v5.2.1
[5.2.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.1.0...v5.2.0
[5.1.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.0.3...v5.1.0
[5.0.3]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.0.2...v5.0.3
[5.0.2]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.0.1...v5.0.2
[5.0.1]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v5.0.0...v5.0.1
[5.0.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v4.0.0...v5.0.0
[4.0.0]: https://github.com/giantswarm/aws-lb-controller-bundle/compare/v3.0.0...v4.0.0
[3.0.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v2.2.1...v3.0.0
[2.2.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.6.1-gs.3...v2.0.0
[1.6.1-gs.3]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.6.1-gs2.1...v1.6.1-gs.3
[1.6.1-gs2.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.6.1-gs2...v1.6.1-gs2.1
[1.6.1-gs2]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.6.1-gs.1...v1.6.1-gs2
[1.6.1-gs.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.6.1...v1.6.1-gs.1
[1.6.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.5.1...v1.6.0
[1.5.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.4.3...v1.5.0
[1.4.3]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.3.4...v1.4.0
[1.3.4]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/giantswarm/aws-load-balancer-controller-app/releases/tag/v0.1.0
