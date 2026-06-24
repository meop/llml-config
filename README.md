# llml-config

Configuration instances for `llml`.

Instances live in `instances/*.toml`. Each instance is a cohesive machine/profile config organized by model. Provider choices are stored under each model's action-specific sections.

`llml serve <instance>` generates a `models.ini` for `llama-server` from models in that instance that actually exist on disk. `llama-server` is given the generated `models.ini`; it is not expected to expand placeholders itself.

Example:

```toml
[serve.llama-server]
arguments = ["--models-preset ${LLML_LLAMA_SERVER_MODELS_INI}"]

[models.example-model]
repo = "org/model-repo"
local-dir = "${LLML_MODEL_BASE_DIR}/org/model-repo"
model-file = "model.gguf"
mmproj-file = "mmproj.gguf"

[models.example-model.fetch.hf]
arguments = [
  "${repo}",
  "${model-file}",
  "${mmproj-file}",
  "--local-dir ${local-dir}",
]

[models.example-model.serve.llama-server]
model = "${local-dir}/${model-file}"
mmproj = "${local-dir}/${mmproj-file}"
temperature = 1.0
```

`instances/desktop.toml` provides the `desktop` instance.
