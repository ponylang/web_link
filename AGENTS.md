# web_link

An RFC 8288 Web Linking (`Link` header) parser for Pony.

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make                     # build + run tests, build examples (release; test is default)
make test                # same as make
make test-one t=TestName # run a single test by name
make examples            # examples only
make config=debug        # debug build
make clean               # clean build artifacts + corral cache
```

## Conventions

- Register new tests in `web_link/_test.pony` — an unregistered test silently never runs.
