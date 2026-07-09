# ts7-1

[Announcing TypeScript 7.0 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
ということで ts7 を使ったコードを書いてみるテスト。

```sh
pnpm ci

# 開発
pnpm run watch &
node dist/main.js
## src/以下を修正すると,dist/以下にトランスパイルされる
node dist/main.js
## pnpm run watch をとめる

# ビルド
pnpm run build
node dist/main.js

# パッケージング
pnpm run build
pnpm pack
```
