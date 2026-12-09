# deepseek-web

Web search and page fetching for Morph, powered by DeepSeek's Search / Fetch API.
Registers the native tool `deepseek_web` through `ext_run_v2`.

## Install

In Morph:

```text
/ext install github:oxUnd/deepseek-web@main --yes
```

Restart Morph to load the plugin. Use a Morph host with native v2 typed plugin
settings and `[ext.plugins.<name>.config]` support.

## Build

Requires a C11 compiler, make, curl, tar, CMake >= 3.20, and libcurl >= 7.85
with asynchronous DNS support.

```sh
make
make test
make install
```

Installs to `~/.morph/exts/deepseek_web`. Override with
`make install EXT_INSTALL_DIR=/absolute/path`.

The build uses the bundled Morph SDK 1.2.0 and fetches `nothing` commit
`fe8cd34e7bf0b401f553eb908794dbb5f2c6c7a3`, verified by SHA-256. Its public
`<nb/xxx.h>` headers and static library come from the same source. Dependencies
are cached in `.deps/`; no Morph source checkout is needed.

`make clean` removes build outputs; `make distclean` also removes dependencies.

## Configuration

Configure this plugin in Morph's `config.toml`:

```toml
[ext.plugins.deepseek_web.config]
api_base = "https://api.deepseek.com/v1"
api_key_env = "DEEPSEEK_API_KEY"
```

Export the referenced environment variable before starting Morph. Alternatively,
set `api_key` in this same private config section; a nonempty `api_key` takes
precedence over `api_key_env`. An empty `api_key_env` disables environment lookup.
`api_base` must be a nonempty string; all three fields require string values.
Both an origin URL and a base ending in `/v1` are supported; a trailing slash is
accepted. The version prefix is included once in search/fetch request URLs.

The plugin reads only its own merged `context->settings`. Manifest `[config]`
provides the endpoint and key-environment defaults above. Restart Morph after
changes. The active conversation model can use any provider or adapter.

When migrating, move plugin credentials into this section. Host `model.text` /
`model.vision` values and the former `DEEPSEEK_API_BASE` override are no longer
used. No separate plugin config file is required.

## Tests

`make test` runs local mock tests for search/fetch, configuration, errors,
redirects, response limits, cancellation, and deadlines.

To test the live API with a valid key:

```sh
python3 test_deepseek_web.py --lib ./deepseek_test.so --real
```
