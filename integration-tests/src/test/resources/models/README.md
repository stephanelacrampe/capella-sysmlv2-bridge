# Reference Capella models

Real Capella models, migrated to Capella 7.1, used as a smoke test of the migration: it must succeed, report what it cannot translate, and produce a model valid for the SysML v2 pilot implementation. They have no expected file.

Each model is an archive in the form expected by the bridge command line: `<model>/input/<model>.zip` holds the project with its `.project`, `.capella` and `.aird`.

| Folder | Capella project | Origin | License |
| --- | --- | --- | --- |
| `ife` | In-Flight Entertainment System | Capella sample model | that of the Capella samples |
| `level-crossing` | Level Crossing Traffic Control | Capella sample model | that of the Capella samples |
| `arcadia-jlv` | ARCADIA | Arcadia method model | as provided by its owner |
| `aida-control-desk` | AIDA_control_desk | AIDA study case of the MOISE project, IRT Saint Exupéry ([AIDAArchitecture](https://sahara.irt-saintexupery.com/AIDA/AIDAArchitecture)) | Creative Commons BY-SA |
| `hubble` | HUBBLE Space Telescope | Capella sample by Rémy Drouin, presented at Capella Days 2021 ([Capella wiki](https://wiki.eclipse.org/Capella/Samples/Hubble)) | as provided by its owner |
| `coffee-machine` | coffee-machine-demo | DB Netz AG and contributors ([DSD-DBS/coffee-machine](https://github.com/DSD-DBS/coffee-machine)) | Apache-2.0 |

These models are distributed with the authorization of their owners. Their license is not changed by this repository.
