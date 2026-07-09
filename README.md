# ts7-1

[Announcing TypeScript 7.0 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
ということで ts7 を使ったコードを書いてみるテスト。

...って別に 7 専用ということはなかったなこれ。たぶん ts5 以上で動きます。

```sh
pnpm ci

# 開発
pnpm run watch &
node dist/main.js
## src/以下を修正すると,dist/以下にトランスパイルされる
node dist/main.js
## このあと pnpm run watch を手動でとめる

# ビルドして実行
pnpm build
node dist/main.js

# パッケージング
pnpm run build:no_map
pnpm pack
```

パッケージすると `src/lib/greet.ts` の `greet()` が index 経由でエクスポートされるはず。
