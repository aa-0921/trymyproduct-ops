# trymyproduct-ops

[trymyproduct](https://trymyproduct.vercel.app) の CI/CD & スケジュールワークフロー。

## Workflows

| Workflow | Schedule | Description |
|----------|----------|-------------|
| `daily-post.yml` | 毎日12:00 JST | 承認済みプロダクト5件の動画生成+YouTube/SNS投稿 |
| `sns-cron.yml` | 15分毎 | SNS自動投稿処理トリガー |
| `ci.yml` | 手動 / repository_dispatch | Private リポの lint/typecheck/build |

## Required Secrets

| Secret | Description |
|--------|-------------|
| `CRON_SECRET` | SNS Cron API 認証トークン |
| `SITE_URL` | デプロイ先 URL（`https://trymyproduct.vercel.app`） |
| `CALLBACK_URL` | パイプライン結果通知先 URL |
| `PAT_PRIVATE_REPO` | Private リポアクセス用 PAT (classic) |
| `SUPABASE_URL` | Supabase URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Service Role Key |
| `OPENROUTER_API_KEY` | OpenRouter API Key（無料モデル用） |
| `YT_CLIENT_ID` | YouTube OAuth Client ID |
| `YT_CLIENT_SECRET` | YouTube OAuth Client Secret |
| `YT_REFRESH_TOKEN` | YouTube OAuth Refresh Token |
| `TWITTER_API_KEY` | Twitter API Key |
| `TWITTER_API_SECRET` | Twitter API Secret |
| `TWITTER_ACCESS_TOKEN` | Twitter Access Token |
| `TWITTER_ACCESS_TOKEN_SECRET` | Twitter Access Token Secret |
| `BLUESKY_IDENTIFIER` | Bluesky Identifier |
| `BLUESKY_PASSWORD` | Bluesky Password |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase URL（sns-cron用） |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Anon Key（sns-cron用） |
