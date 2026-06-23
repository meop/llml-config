# llml-config

Configuration specs for `llml`.

Spec files live in `specs/*.yaml`. Each file defines provider or inference-engine command trees whose leaves contain an `arguments` list.

Example:

```yaml
hf:
  download:
    example-model:
      arguments:
        - org/model-repo
        - --local-dir v:/model/llama/org/model-repo
```
