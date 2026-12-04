# proto

Kontrak gRPC, sumber kebenaran API. Layout: proto/<domain>/v1/<domain>.proto, package pos.<domain>.v1, opsi go_package = <repo>/gen/go/<domain>;<domain>v1`.

Konvensi: 1 untuk versioning, snake_case untuk field, PascalCase untuk message/service, semua request/response punya message sendiri (tidak reuse).
