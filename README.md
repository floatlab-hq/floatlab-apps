# FloatLab Apps

Docker Compose templates for the FloatLab app catalog.

This import processed 183 manifests from the [ZimaOS app store](https://github.com/IceWhaleTech/CasaOS-AppStore/tree/07178f6d2c2797bd93e4260ba72f3ee972b1041e).
The FloatLab sanitizer accepted 21 and skipped 162.

- [index.json](index.json) lists the accepted templates and their upstream paths.
- [skipped.json](skipped.json) records the rejected templates and their diagnostics.
- [apps](apps) contains the sanitized manifests.

The [FloatLab Compose sanitizer](https://github.com/floatlab-hq/floatlab-core) checks the
Compose structure, removes fixed container names, and converts declared storage
to project-relative directory mounts. These templates passed static validation.
Deployment and application setup still need to be checked per app. The installer
adds the target appliance and FloatLab storage settings when creating a workload.

The imported manifests are adaptations of the upstream templates. The
[Apache 2.0 license](LICENSE) is included.
