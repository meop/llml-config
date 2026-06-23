# llml-config

Configuration instances for `llml`.

Instances live in `instances/*.toml`. Each instance is a cohesive machine/profile config containing provider choices, action settings, and model definitions.

`llml serve <instance>` generates a `models.ini` for `llama-server` from models in that instance that actually exist on disk. `llama-server` is given the generated `models.ini`; it is not expected to expand placeholders itself.

Example:

```toml
[download]
provider = "hf"

[serve]
provider = "llama-server"
arguments = ["--models-preset ${LLML_LLAMA_SERVER_MODELS_INI}"]

[models.example-model]
repository = "org/model-repo"
download-dir = "${LLML_MODEL_BASE_DIR}/org/model-repo"
model = "${LLML_MODEL_BASE_DIR}/org/model-repo/model.gguf"
```

`instances/desktop.toml` provides the `desktop` instance.
