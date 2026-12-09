# cloudflare-cli-ex1

[cf 1.0 リリース](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/)
ということで、記念に作ってみる。

## 作った手順

おおむね
[Deploy your first Worker · Cloudflare CLI docs](https://developers.cloudflare.com/cf/get-started/first-worker/)
に従って作ったもの。

```sh
cf init cloudflare-cli-ex1
## bun を選択

vp check --fix  # まちがってない
## README.md などを追加
```

なんか vp(vite+) 1.4 が node_modules/ に入るのがイヤ。

## 実行

```sh
vp dev  # http://localhost:5173/ で "Hello World!"
vp test

# デプロイ
cf auth login
cf deploy
```

## メンテ

```sh
vp update
bun audit
bun update
bun update --latest
```
