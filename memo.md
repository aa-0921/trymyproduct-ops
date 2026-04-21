# trymyproduct-ops

[trymyproduct](https://trymyproduct.vercel.app) の CI/CD & スケジュールワークフロー。

## Workflows

| Workflow | Schedule | Description |
|----------|----------|-------------|
| `sns-cron.yml` | 15分毎 | SNS自動投稿処理トリガー |
| `ci.yml` | 手動 / repository_dispatch | Private リポの lint/typecheck/build |

## Required Secrets

| Secret | Description |
|--------|-------------|
| `CRON_SECRET` | SNS Cron API 認証トークン |
| `SITE_URL` | デプロイ先 URL（`https://trymyproduct.vercel.app`） |
| `PAT_PRIVATE_REPO` | Private リポアクセス用 PAT (classic) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Anon Key |
