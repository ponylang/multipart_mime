# multipart_mime

RFC 2046 / RFC 7578 streaming `multipart/form-data` parser for Pony.

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make          # build + run tests
make test     # same as make
make examples # build all examples
make clean    # clean build artifacts and corral deps
```

Run a single test by name: `make test-one t="parser/single part"`.

## Architecture

`MultipartParser` is a thin public wrapper over the state machine in `_MultipartParserImpl`. The impl exposes its state fields publicly on purpose, so the state classes can reach them — don't privatize them to tidy up, or the state machine breaks; the wrapper is what keeps them off the library's public surface.

`_failed` means "stop all processing," and on the error path it also guards against delivering the error twice. The subtlety: an invalid boundary sets the state to `_Failed` but leaves `_failed = false`, so the error is delivered on the first `parse()` or `finish()` call rather than at construction — don't move that delivery into the constructor.

## Conventions

- `PartHeaders.create` expects already-lowercased header *names* (values are stored verbatim). The parser lowercases names for you, but a hand-built test fixture must.
- `_Unreachable()` for impossible code paths.
