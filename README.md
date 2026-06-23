# llml-config

Configuration specs for `llml`.

Spec files live in `specs/*.yaml`. Each file defines provider or inference-engine command trees whose leaves contain an `arguments` list.

`llama-server/models.ini` is rendered by `llml` before launch. It may use `${LLML_MODEL_BASE_DIR}` so checked-in config can point at stable symlink paths while each machine chooses where those symlinks live.

Example:

```yaml
hf:
  download:
    example-model:
      arguments:
        - org/model-repo
        - --local-dir ${LLML_MODEL_BASE_DIR}/org/model-repo
```
