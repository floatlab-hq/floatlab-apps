# FloatLab Apps

Docker Compose templates for the FloatLab app catalog.

This import processed 227 manifests from two sources. FloatLab accepted 69
templates and skipped 158.

- 57 accepted from the [official CasaOS AppStore](https://github.com/IceWhaleTech/CasaOS-AppStore/tree/07178f6d2c2797bd93e4260ba72f3ee972b1041e).
- 12 accepted from the [community ZimaOS apps](https://github.com/junkerderprovinz/zimaos-apps/tree/9199982682a0fee9c14746eae7204dbb256300b6).

- [index.json](index.json) lists the accepted templates, their upstream paths,
  and app metadata for the management UI.
- [skipped.json](skipped.json) records the rejected templates and their diagnostics.
- [apps](apps) contains the sanitized manifests.

The [FloatLab Compose sanitizer](https://github.com/floatlab-hq/floatlab-core) checks the
Compose structure, removes fixed container names and dashboard-only labels,
and converts storage to project-relative mounts such as `./hugo-project:/project`.
It removes `network_mode: bridge` so workloads use their default project network.
Published templates retain `x-casaos` metadata. Where both sources offer an
installable template for the same app ID, the official template takes precedence.
Templates that mount the Docker socket are skipped.

These templates passed static validation.
Deployment and application setup still need to be checked per app. The installer
adds the target appliance and FloatLab storage settings when creating a workload.

The imported manifests are adaptations of the upstream templates. See the
[official Apache 2.0 license](licenses/IceWhaleTech-CasaOS-AppStore.txt) and the
[community MIT license](licenses/junkerderprovinz-zimaos-apps.txt).
