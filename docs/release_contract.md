# Release Contract

Canonical release manifest, Cloudflare R2 storage layout, and onboarding checklist shared across apps versioned with `stampver`.

## 1. Canonical `latest.json` Schema

Every published app writes a UTF-8 `latest.json` alongside its release artifact:

| Field | Type | Description |
| :--- | :--- | :--- |
| `version` | string | Semantic version (e.g. `"1.2.3"`). |
| `build_id` | string | Unique build identifier (e.g. `"20261219-143022-abc1234"`). |
| `build_timestamp` | string | UTC ISO-8601 timestamp (`"YYYY-MM-DDTHH:MM:SSZ"`). |
| `build_timestamp_ms` | integer | UTC Unix epoch timestamp in milliseconds. |
| `commit` | string | Short Git commit SHA (7–12 chars). |
| `filename` | string | Exact archive/binary filename uploaded under `<r2_prefix>/`. |
| `sha256` | string | Lowercase hex SHA-256 checksum of `filename`. |
| `size_bytes` | integer | File size of `filename` in bytes. |
| `url` | string | Download URL for `filename` (empty string if no base URL is configured). |

## 2. Cloudflare R2 Layout

All apps share a single R2 bucket (`release-manager`) with one prefix per app:

```text
release-manager/
└── <app>/
    ├── latest.json        # Public (Access Bypass), Cache-Control: no-cache, no-store, must-revalidate
    ├── SHA256SUMS.txt     # Public (Access Bypass)
    └── <artifact>         # Protected (Access Allow Me), pruned to keep latest N builds
```

## 3. Cloudflare Access Rules

Configure two policies on the R2 custom domain for `release-manager`:

1. **Bypass** (public metadata): allow unauthenticated `GET` to `*/latest.json` and `*/SHA256SUMS.txt`.
2. **Allow** (protected artifacts): restrict all other paths (`/*`) to your authorized identity (Allow Me).

## 4. Onboarding Checklist for a New App

1. **Choose prefix**: pick a lowercase slug `<app>` matching the repository or binary name.
2. **Emit metadata**: in CI, compute build metadata once and generate `latest.json` (matching the schema above) and `SHA256SUMS.txt`.
3. **Add repository secrets**: configure `CLOUDFLARE_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, and `R2_BUCKET_NAME`.
4. **Call reusable workflow**: invoke `reusable-r2-publish.yml` via `workflow_call` with `app_name`, `r2_prefix`, `artifact_path`, `manifest_path`, `checksums_path`, `asset_glob`, and optional `retain_count` (default `3`).
5. **Verify Access & pruning**: confirm `latest.json` and `SHA256SUMS.txt` are publicly reachable while the binary requires Access auth, and old builds matching `asset_glob` are pruned beyond `retain_count`.
