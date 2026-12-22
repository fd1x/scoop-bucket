# scoop-bucket

> Scoop bucket for FD1x command-line tools.

## Table of Contents

<!-- TOC -->
- [scoop-bucket](#scoop-bucket)
  - [Table of Contents](#table-of-contents)
  - [Requirements](#requirements)
    - [Development requirements](#development-requirements)
  - [Usage](#usage)
  - [Notes](#notes)
    - [Maintenance](#maintenance)
  - [Author Information](#author-information)
  - [License](#license)
<!-- TOC -->

## Requirements

- [Scoop](https://scoop.sh) on Windows.

### Development requirements

Nothing here is edited by hand (see [Maintenance](#maintenance)); these are for `task lint` only.

- Task `v3.55.0` or [newer](https://taskfile.dev/docs/installation), with `tooling` checked out beside this repository, for `task lint`.
- markdownlint-cli `v0.50.1` or [newer](https://github.com/igorshubovych/markdownlint-cli), for `task lint`.
- yamllint `v1.38.0` or [newer](https://github.com/adrienverge/yamllint), for `task lint`.
- shellcheck `v0.12.0` or [newer](https://github.com/koalaman/shellcheck#installing), for `task lint`.
- Vale `v3.32.0` or [newer](https://vale.sh/docs/install), for `task lint`.

## Usage

```powershell
scoop bucket add fd1x https://github.com/fd1x/scoop-bucket
scoop install sightline
```

## Notes

### Maintenance

Every manifest in this repository is written by the release workflow of the tool it installs. Nothing here is edited by hand: a change to how a tool installs belongs in that tool's repository, and the next release rewrites the entry here.

## Author Information

This repository is maintained by the contributors listed on [GitHub](https://github.com/fd1x/scoop-bucket/graphs/contributors).

## License

Licensed under the Apache License, Version 2.0 (the "License").

You may obtain a copy of the License at [apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an _"AS IS"_ basis, without WARRANTIES or conditions of any kind, either express or implied.

See the [License](LICENSE) for the specific language governing permissions and limitations under the License.

<!-- fd1x README format v1.6 -->
