Harbour Protobufs
=================

This project holds the [Protocol Buffers](https://protobuf.dev/) definitions used for [Harbour](https://github.com/anchoranger/harbour) and [Crane](https://github.com/anchoranger/crane).

<small>This project is part of a final year project prototype for a port management and information system (PMIS).</small>

Developing
==========

### Prerequisite

Install
- [Buf CLI](https://buf.build/docs/cli/installation/)

Configure the environment variables into a `.env` file. See [`.env.example`](.env.example) as the template for the variables.

### Before pushing

1. Run linters to check for errors and code smells
    ```shell
    buf format
    buf lint
    ```

License
=======

This project is licensed under the [New BSD License](https://opensource.org/license/BSD-3-clause). See [LICENSE](LICENSE).
