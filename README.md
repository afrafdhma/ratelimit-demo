# ratelimit-demo

Middleware pembatas request HTTP berbasis algoritma **Token Bucket** dengan contoh server dan **benchmark** Go.

## Fitur
- Implementasi thread-safe **Token Bucket** per alamat IP.
- Contoh server HTTP dengan flag `-burst` dan `-rate`.
- Mengembalikan status `429 Too Many Requests` beserta header `Retry-After`.
- Dilengkapi unit test dan `BenchmarkTokenBucketAllow`.

## Cara Instal
Pastikan Go 1.21+ sudah terpasang.

```bash
cd 20-ratelimit-demo
go build -o ratelimit-demo .
```

## Contoh Pakai
```bash
./ratelimit-demo -addr :8080 -burst 5 -rate 2
```

Menjalankan unit test dan benchmark:
```bash
go test -v -bench=. ./...
```
