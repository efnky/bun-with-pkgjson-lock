# bun-with-pkgjson-lock 🔴

Bölüm 1 — Tespit senaryoları. **Dockerfile YOK.**

Kökte **`bun.lock` (yeni text lockfile) + `package.json`**. Aynı şekilde **Node misdetect**
bekleniyor; `bun.lock` da Paketo Node buildpack'inin desteklemediği listede → **DZNODE002**.
bun.lockb (binary) yerine text lockfile ile aynı sonuç mu, doğrula.

- Dil/Framework: Bun (Bun.serve) — komuta "Node" sanacak
- Bağımlılık: yok (Bun runtime); lockfile: **bun.lock (text)**
- Mimari: Monolit · Build: Dockerfile yok · Port: 3000 (PORT env)
