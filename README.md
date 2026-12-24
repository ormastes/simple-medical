# simple-medical

Medical administration and imaging research applications for the [Simple](https://github.com/ormastes/simple) language.

**Status: planned.** This repository holds no application code yet and nothing here can be installed. It is not a medical device and is not for clinical use.

## Scope

- Administration workflow: booking, resources, audit and restore
- Offline viewer for generated CT-like and MR-like volumes
- Labels, measurements and derived research objects
- FHIR and DICOM exchange adapters, tested against controlled endpoints

Use synthetic data only. Do not commit patient data to this repository.

Shared interfaces (`WorkflowPortV1`, `DocumentPortV1`, `VolumePortV1`, `GeometryPortV1`) belong to the SDK in [ormastes/simple](https://github.com/ormastes/simple).

## Plan

The first stage is M0: contract and synthetic corpus. See the [medical application development plan](https://github.com/ormastes/simply/blob/main/doc/plan/medical_application_development_plan.md).

A `package.sdn` and CI are added with the first application code.

## License

Apache-2.0, the same as ormastes/simple. See [LICENSE](LICENSE).
