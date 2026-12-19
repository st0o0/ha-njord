---
paths:
  - "protos/**"
  - "custom_components/njord/proto/**"
  - ".github/workflows/sync-protos.yml"
---

# Proto management

```bash
# Generate proto stubs (Docker)
docker run --rm -v "$PWD:/work" -w /work python:3.12-slim \
  sh -c "pip install --quiet 'grpcio-tools==1.83.1' && \
  python -m grpc_tools.protoc \
    -Iprotos \
    --python_out=custom_components/njord/proto \
    --grpc_python_out=custom_components/njord/proto \
    protos/njord/njord.proto"
```

## Proto Management

Proto source files live in `protos/` and are synced from the
[njord](https://github.com/st0o0/njord) repo. When njord's protos change, copy
the files and regenerate stubs (see the proto command above). A GitHub Actions
workflow (`sync-protos.yml`) automates this on njord releases.
