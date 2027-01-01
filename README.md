# viinovi workflow schema

This repository hosts the [Pkl packages](https://github.com/viinovi/workflow/releases)
that describe a [viinovi](https://github.com/viinovi/viinovi) workflow.
The schema defines the steps, the programs they run, the files they consume
and produce, and the connections between them.

## Use the package

Start your workflow file with this line to use
[version 0.1.0](https://github.com/viinovi/workflow/releases/tag/workflow-v0.1.0)
from any directory.

```pkl
amends "package://github.com/viinovi/workflow/releases/download/workflow-v0.1.0/workflow@0.1.0::sha256:397377a2faec9d24979d742f3501361d3c57e3d213ecb29eeebe85b8053b016b#/Workflow.pkl"
```

The [workflow guide](https://viinovi.github.io/viinovi/workflows/#write-your-own-workflow)
shows a complete example that counts records across FASTA files. Save it as
`count.pkl` with the `amends` line above.

With [Pkl](https://pkl-lang.org/main/current/pkl-cli/index.html#installation)
installed, run `pkl eval -f json count.pkl` to inspect the expanded workflow.
Pkl downloads the package on first use and caches it locally. The SHA-256
pin identifies the release metadata, which contains the ZIP checksum.

The [viinovi project](https://github.com/viinovi/viinovi) maintains the
schema source and builds the release assets. Use this repository’s releases
to choose the package version for your workflow.
