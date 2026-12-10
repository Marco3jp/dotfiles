# headless-gpu

Playwright で起動するヘッドレス Chromium を、SwiftShader（CPU）ではなく GPU で描かせるスキル。WebGL や canvas のページを動作確認するとき、既定のままだと 1fps 前後しか出ず、スクリーンショット 1 枚に 10 秒かかる。

## 中身

- `SKILL.md`：リポジトリへの入れ方、Chromium の引数と環境変数の意味、CPU で描いていたときに見るところ
- `headless.ts`：`launchHeadless()`・`rendererOf()`・`measureFps()` と、1 枚撮って renderer 名と fps を出す CLI。リポジトリにコピーして使う

## 使い方

自然文で動く:

```
ヘッドレスで動作確認したいけど fps が出ないから GPU で描けるようにして
```

`headless.ts` は import を解決するためにリポジトリの中に置く必要がある。スキルの置き場からは直接動かさない。
