# github-discord-relay

組織の GitHub Webhook を受け取り、非公開リポジトリのイベントを除いて、Discord の Webhook に転送する Worker です。組織の Webhook には、リポジトリの公開範囲で絞る設定がないため、間に挟んでいます。

## 動き

1. `X-Hub-Signature-256` を検証する。合わなければ 401
2. 本文の `repository.private` が `true` なら、転送せずに 204 を返す。リポジトリを持たないイベント(組織のメンバーの変更など)は転送する
3. それ以外を、`<DISCORD_WEBHOOK_URL>/github` に、本文とイベントのヘッダーをそのまま転送する

## 設定

Worker の設定は `cloudflare.config.ts` に書き、[cf CLI](https://developers.cloudflare.com/cf/) でビルドとデプロイをします。cf はビルドを Cloudflare の Vite プラグインに任せていて、その設定が `vite.config.ts` です。`Env` などの型は `cf workers types` が `.cloudflare/types` に生成します(`pnpm typecheck` が先に実行します)。

秘密はリポジトリに入れず、Worker に直接入れます。cf には秘密を 1 つだけ入れるコマンドがまだないため、`npx wrangler secret put <名前> --name github-discord-relay` を使います。`cloudflare.config.ts` では、次の 2 つを `bindings.secret()` で宣言しています。

- `GITHUB_WEBHOOK_SECRET`: 組織の Webhook に設定する秘密
- `DISCORD_WEBHOOK_URL`: Discord の Webhook の URL(末尾に `/github` は付けない)

組織の Webhook は、URL をこの Worker の URL にし、Secret に `GITHUB_WEBHOOK_SECRET` と同じ値を入れ、Content type を `application/json` にします。

デプロイ先の Cloudflare のアカウントは、設定ファイルに書かず、環境変数 `CLOUDFLARE_ACCOUNT_ID` で渡します。

## コマンド

- `pnpm test`: 単体テスト
- `pnpm typecheck`: 型の検査
- `pnpm dev`: ローカルで動かす(秘密は `.dev.vars` から読む)
- `pnpm run build`: ビルドする
- `pnpm run deploy`: 手元から Cloudflare Workers にデプロイする(`CLOUDFLARE_ACCOUNT_ID` が要る)。`pnpm deploy` は pnpm 自身のコマンドが動くので、`run` を付けます

## デプロイ

`main` に push すると、Workers Builds が `npx cf build` と `npx cf deploy --prebuilt` を実行してデプロイします。

## ライセンス

次の 2 つのライセンスのどちらかを選んで使えます(SPDX の式では `BSD-3-Clause OR Apache-2.0`)。Funmary と同じです。

- BSD 3-Clause License ([LICENSE-BSD-3-CLAUSE](LICENSE-BSD-3-CLAUSE))
- Apache License, Version 2.0 ([LICENSE-APACHE-2.0](LICENSE-APACHE-2.0))
