# llml-config

Configuration specs for `llml`.

Spec files live in `specs/*.toml`. The filename supplies the provider or inference-engine command name, and each file defines the command tree below that name.

`llama-server/models.toml` is converted to `models.ini` by `llml` before launch. It may use `${LLML_MODEL_BASE_DIR}` so checked-in config can point at stable symlink paths while each machine chooses where those symlinks live. `llama-server` is given the generated `models.ini`; it is not expected to expand the placeholders itself.

Example:

```toml
[download.example-model]
arguments = [
  "org/model-repo",
  "--local-dir ${LLML_MODEL_BASE_DIR}/org/model-repo",
]
```

`specs/hf.toml` provides the `hf` command because the file is named `hf.toml`.
