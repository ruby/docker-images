# rubylang/ruby

Official Ruby Docker images maintained by the Ruby core team.

* Docker Hub: https://hub.docker.com/r/rubylang/ruby/
* GitHub Container Registry: https://github.com/ruby/docker-images/pkgs/container/ruby
* Source: https://github.com/ruby/docker-images

## Quick start

Pull the latest stable Ruby image and run it:

```
docker pull rubylang/ruby:4.1
docker run --rm rubylang/ruby:4.1 ruby -v
```

The `latest` tag points to the most recent stable release of the current latest series (4.1).

## What is this?

This repository provides two flavors of Ruby images for each supported version:

- **Production** (e.g. `rubylang/ruby:4.1-resolute`): minimal image with Ruby and bundler installed.
- **Development** (e.g. `rubylang/ruby:4.1-dev-resolute`): based on the production image, with `build-essential`, `gdb`, and other development tools added. The `-dev` suffix follows the version number.

The images listed below are based on Ubuntu resolute, noble, or jammy, and are built by running `make install` on the official Ruby source tarball. Unsuffixed tags such as `rubylang/ruby:4.1` and `rubylang/ruby:latest` currently track the resolute images.

Images may be rebuilt under the same tag, including full version tags such as `4.1.0-resolute`, and environment variables or other details may change without notice. To keep using the same image, pin it by digest:

```
FROM rubylang/ruby:4.1.0-resolute@sha256:<digest>
```

## Images

### Ubuntu 26.04 (resolute)

- master
  - `rubylang/ruby:master-resolute`
  - `rubylang/ruby:master-dev-resolute`
  - `rubylang/ruby:master-debug-resolute`
  - `rubylang/ruby:master-debug-dev-resolute`
  - `rubylang/ruby:master-modular-gc-resolute`
  - `rubylang/ruby:master-modular-gc-dev-resolute`
- 4.1
  - **`rubylang/ruby:latest`**
  - `rubylang/ruby:4.1-resolute`
  - `rubylang/ruby:4.1.0-resolute`
- 4.0
  - `rubylang/ruby:4.0-resolute`
  - `rubylang/ruby:4.0.9-resolute`
- 3.4
  - `rubylang/ruby:3.4-resolute`
  - `rubylang/ruby:3.4.12-resolute`
- 3.3
  - `rubylang/ruby:3.3-resolute`
  - `rubylang/ruby:3.3.13-resolute`

### Ubuntu 24.04 (noble)

- master
  - `rubylang/ruby:master-noble`
  - `rubylang/ruby:master-dev-noble`
  - `rubylang/ruby:master-debug-noble`
  - `rubylang/ruby:master-debug-dev-noble`
  - `rubylang/ruby:master-modular-gc-noble`
  - `rubylang/ruby:master-modular-gc-dev-noble`
- 4.1
  - `rubylang/ruby:4.1-noble`
  - `rubylang/ruby:4.1.0-noble`
- 4.0
  - `rubylang/ruby:4.0-noble`
  - `rubylang/ruby:4.0.9-noble`
- 3.4
  - `rubylang/ruby:3.4-noble`
  - `rubylang/ruby:3.4.12-noble`
- 3.3
  - `rubylang/ruby:3.3-noble`
  - `rubylang/ruby:3.3.13-noble`

### Ubuntu 22.04 (jammy)

- master
  - `rubylang/ruby:master-jammy`
  - `rubylang/ruby:master-dev-jammy`
  - `rubylang/ruby:master-debug-jammy`
  - `rubylang/ruby:master-debug-dev-jammy`
  - `rubylang/ruby:master-modular-gc-jammy`
  - `rubylang/ruby:master-modular-gc-dev-jammy`
- 4.1
  - `rubylang/ruby:4.1-jammy`
  - `rubylang/ruby:4.1.0-jammy`
- 4.0
  - `rubylang/ruby:4.0-jammy`
  - `rubylang/ruby:4.0.9-jammy`
- 3.4
  - `rubylang/ruby:3.4-jammy`
  - `rubylang/ruby:3.4.12-jammy`
- 3.3
  - `rubylang/ruby:3.3-jammy`
  - `rubylang/ruby:3.3.13-jammy`

### Misc

Additional images are published for special purposes:

- Preview or release-candidate versions (e.g. `rubylang/ruby:4.1.0-preview1-resolute`)
- Nightly builds of master (e.g. `rubylang/ruby:master-nightly-noble`)
- Nightly debug builds of master (e.g. `rubylang/ruby:master-debug-nightly-noble`)
- EOL versions, for compatibility use only (e.g. `rubylang/ruby:3.2.11-noble`)

## Modular GC

The `master-modular-gc` images contain Ruby master built with `--with-modular-gc=/usr/local/lib/ruby/gc` and the [MMTk](https://www.mmtk.io/) GC library. Ruby uses the built-in GC when `RUBY_GC_LIBRARY` is not set. Set `RUBY_GC_LIBRARY` to a library name to load that library:

```
docker run --rm -e RUBY_GC_LIBRARY=mmtk rubylang/ruby:master-modular-gc-resolute ruby -v
```

To use a custom GC, copy `librubygc.<name>.so` into `/usr/local/lib/ruby/gc/` and set `RUBY_GC_LIBRARY=<name>`:

```
FROM rubylang/ruby:master-modular-gc-resolute
COPY librubygc.mygc.so /usr/local/lib/ruby/gc/
ENV RUBY_GC_LIBRARY=mygc
```

The modular GC interface is internal to Ruby. Build the library from the same Ruby commit as the image. The `master-modular-gc-<commit>-resolute` tag names that commit. Configure the Ruby source with `--with-modular-gc`, then run `make modular-gc MODULAR_GC=<name>` in the build directory. This command writes `gc/<name>/librubygc.<name>.so` in the build directory.

## Contributing

The Dockerfile and build scripts live in the [ruby/docker-images](https://github.com/ruby/docker-images) repository.

### Building locally

```
rake docker:build ruby_version=<Ruby version you want to build>
```

You can also specify a specific revision on the master branch:

```
rake docker:build ruby_version=master:ce798d08de
```

To build an image with modular GC enabled, list the GC libraries from Ruby's `gc/` directory in `modular_gc`:

```
rake docker:build ruby_version=master image_version_suffix=-modular-gc modular_gc=mmtk
```

### Triggering a build

Builds can be triggered via GitHub Actions `workflow_dispatch`. Open the Actions tab, select the "Build Docker image with multi-arch" workflow, and run it with a `ruby_version` parameter (e.g. `4.1.0` or `master`).

### Scheduled builds

Scheduled builds run every 8 hours on GitHub Actions, at 00:15, 08:15, and 16:15 UTC (09:15, 17:15, and 01:15 JST).

## Author

Kenta Murata

## License

MIT
