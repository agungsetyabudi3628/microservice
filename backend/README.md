# POS Backend

Backend POS berbasis microservice (Go + gRPC + gateway HTTP).

> Status: **scaffold / kerangka folder**. Belum ada kode implementasi.

## Struktur

```
backend/
├── services/            # 10 service domain (satu folder per service)
│   ├── identity-service/
│   ├── tenant-service/
│   ├── catalog-service/
│   ├── inventory-service/
│   ├── sales-service/
│   ├── payment-service/
│   ├── customer-service/
│   ├── purchasing-service/
│   ├── reporting-service/
│   └── notification-service/
│
├── proto/               # kontrak gRPC (source of truth)
│   ├── common/v1/common.proto
│   ├── identity/v1/identity.proto
│   ├── tenant/v1/tenant.proto
│   ├── catalog/v1/catalog.proto
│   ├── inventory/v1/inventory.proto
│   ├── sales/v1/sales.proto
│   └── payment/v1/payment.proto
│
├── gen/go/              # hasil generate protoc (jangan diedit manual)
│   ├── identity/ tenant/ catalog/ inventory/ sales/ payment/
│
├── shared/              # library lintas service
│   ├── config/          # loader konfigurasi (env/yaml)
│   ├── logger/          # structured logging
│   ├── middleware/      # auth, request-id, recovery, rate limit
│   ├── grpc/            # helper server/client gRPC, interceptor
│   ├── messaging/       # publisher/consumer RabbitMQ
│   ├── errors/          # error mapping ke gRPC status
│   └── observability/   # tracing (OTel), metrics, health
│
├── gateway/             # API gateway HTTP -> gRPC
│   ├── cmd/             # entrypoint gateway
│   └── internal/        # handler, router, client ke service
│
├── infrastructure/      # konfigurasi infra
│   ├── docker/          # Dockerfile bersama / base image
│   ├── rabbitmq/        # definisi exchange, queue, policy
│   ├── redis/           # redis.conf
│   └── nginx/           # nginx.conf (reverse proxy)
│
├── deployments/
│   └── docker-compose.yml
│
├── scripts/             # generate proto, migrate, seed, dll
├── docs/                # arsitektur, ADR, API contract
└── README.md
```

## Pembagian domain

| Service | Tanggung jawab |
| --- | --- |
| identity-service | Auth, user, role, permission, session/token |
| tenant-service | Tenant/outlet, subscription, konfigurasi tenant |
| catalog-service | Produk, kategori, varian, harga, modifier |
| inventory-service | Stok, gudang, mutasi stok, opname |
| sales-service | Order/POS, transaksi penjualan, diskon, pajak |
| payment-service | Metode bayar, pembayaran, refund, settlement |
| customer-service | Data pelanggan, membership, poin/loyalty |
| purchasing-service | Supplier, purchase order, penerimaan barang |
| reporting-service | Laporan penjualan, stok, keuangan |
| notification-service | Email/SMS/push, template notifikasi |

## Catatan

- `proto/` adalah sumber kontrak; kode di `gen/go/` dihasilkan ulang lewat `scripts/`.
- Folder tanpa kode hanya berisi `.gitkeep` agar tetap ter-track git.
