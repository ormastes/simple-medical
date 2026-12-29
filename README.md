# simple-medical

Medical administration and imaging research applications for the [Simple](https://github.com/ormastes/simple) language.

**Status: early source, command line only.** One program keeps fictional subjects and appointments in a file and exports a roster. There is no installable package, no graphical screen and no network service.

**Fictional data only.** This is not a medical device and is not for clinical use. It must not hold real patient data: there is no encryption, no login and no record of who read or changed what. Do not commit patient data to this repository.

**Evidence level: unit and command tests only.** The specs were run with the bootstrap seed on Windows x86-64, interpreted. CI builds the program and the specs natively with the released compiler on Linux x86-64 and runs them. No other platform has been tried natively.

## What works

| Area | What it does | Limits |
|---|---|---|
| Records | Creates subjects and appointments; finds a subject and its appointments by part of the code or name after the file is opened again | No editing, cancelling or deleting. Two appointments may overlap |
| Synthetic marker | A subject code must start with `SYN-`; every saved record, listed line and exported row says `synthetic`; a file with a record marked otherwise is refused | The program cannot tell whether a name is fictional. That is up to the person typing it |
| Roster | Lists or exports appointments in date and time order, for one day or all; an export never overwrites a file | CSV only |
| CSV safety | A name, code or place that starts with `=`, `+`, `-` or `@` gets a leading apostrophe, so a spreadsheet shows it as text | The apostrophe stays in the exported file |
| Roles | Every command states a role. A role without access is refused before any file is opened | A rule check, not authentication; see below |
| Storage | One SDN text file with a revision and a SHA-256 seal, replaced by one rename. A change needs the current revision. A stale revision or a damaged file is refused and the saved bytes stay as they were | The seal finds damage; it does not prove who wrote the file. The largest usable file has not been measured; a change that would exceed the limits of the SDN reader is refused |
| Import | Adds all records of another file in the same format, or none; appointments get new numbers | A subject code that both files hold refuses the import |

### Roles

| Command | viewer | scheduler | administrator |
|---|---|---|---|
| `status`, `find`, `roster` | yes | yes | yes |
| `add-subject`, `book`, `export-roster` | | yes | yes |
| `init`, `import` | | | yes |

**The role is a rule check, not authentication.** Whoever runs the command chooses the role, and anyone who can open the file can read or replace it without this program.

### One writer at a time

The revision catches a change made from an old view of the store. It is not a lock: if two programs write at the same moment, both can pass the check and the later one wins. Run one writer at a time.

## Run it

`use std.X` resolves only under a `src/lib` next to the source, so link the library of an [ormastes/simple](https://github.com/ormastes/simple) checkout first. Never commit `src/lib`; CI refuses it. It is not in `.gitignore` because the released compiler skips ignored files and would then find no `std` module.

```sh
ln -s /path/to/simple/src/lib src/lib        # Windows: cmd /c mklink /J src\lib C:\path\to\simple\src\lib
export SIMPLE_HOME=/path/to/simple           # lets `simple test` find its runner

simple run src/main.spl init store=build/demo.sdn role=administrator
simple run src/main.spl add-subject store=build/demo.sdn role=scheduler revision=1 code=SYN-001 "name=Ada Example"
simple run src/main.spl book store=build/demo.sdn role=scheduler revision=2 subject=SYN-001 date=2027-01-15 time=09:30 "place=Room 1"
simple run src/main.spl find store=build/demo.sdn role=viewer text=ada
simple run src/main.spl roster store=build/demo.sdn role=viewer date=2027-01-15
simple run src/main.spl export-roster store=build/demo.sdn role=scheduler out=build/roster.csv
simple test test/02_integration/admin/commands_spec.spl    # one spec file at a time
```

Each change prints the new revision; `status` prints the current one. Exit code 0 means done, 1 refused or failed, 2 no such command. On Windows remove the link with `rmdir src\lib`, never with a recursive delete, which would empty the SDK.

## Layout

| Path | Holds |
|---|---|
| `src/main.spl` | The one command-line entry |
| `src/medical/admin` | Records, storage, roles, roster and commands |
| `test/01_unit`, `test/02_integration` | Records, file, roster and command specs |
| `test/03_system` | Starts the real program once per command |
| `scripts/native_specs.shs` | Converts the specs so CI can build them natively; from [simple-engineering](https://github.com/ormastes/simple-engineering) |

## Not here yet

- Resources, an audit trail and restore
- An offline viewer for generated CT-like and MR-like volumes
- Labels, measurements and derived research objects
- FHIR and DICOM exchange, tested against controlled endpoints

Shared interfaces (`WorkflowPortV1`, `DocumentPortV1`, `VolumePortV1`, `GeometryPortV1`) belong to the SDK in [ormastes/simple](https://github.com/ormastes/simple). See the [medical application development plan](https://github.com/ormastes/simply/blob/main/doc/plan/medical_application_development_plan.md).

## License

Apache-2.0, the same as ormastes/simple. See [LICENSE](LICENSE).
