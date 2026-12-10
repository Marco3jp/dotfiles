---
name: headless-gpu
description: Playwright・Puppeteer・headless Chrome で動作確認やスクリーンショットを撮るとき、Chromium を GPU で描かせる。既定のままだと SwiftShader（CPU）で描き、WebGL や canvas のページは 1fps 前後、スクリーンショット 1 枚に 10 秒かかる。ヘッドレスで画面を確かめる検証スクリプトを書く・動かす前、fps が出ない・スクリーンショットが遅い・renderer が SwiftShader や llvmpipe と出たとき、Remotion で書き出すときに使う。
---

# headless-gpu

Playwright で起動した Chromium は、何も指定しないと WebGL を SwiftShader（CPU）で描く。3D のゲームや重い canvas だと動作確認にならないほど遅い。このスキルのひな形 `headless.ts` を使い、EGL 経由で GPU に描かせる。

WSL2（RTX 3080）で 1280×720 の 3D ゲームを測った値：

| 起動のしかた | renderer | fps | スクリーンショット 1 枚 |
|---|---|---|---|
| 既定（`--use-angle=swiftshader`） | SwiftShader | 0.9 | 11.6 秒 |
| `--use-angle=gl-egl --ignore-gpu-blocklist` | llvmpipe | 3.9〜4.4 | 2.9 秒 |
| 上に `GALLIUM_DRIVER=d3d12` を足す | D3D12 (RTX 3080) | 60（上限を外すと 150） | 0.12 秒 |

## 手順

1. リポジトリに同じ役目のファイル（`headless.ts`・`launchHeadless` など）が無いか探す。あればそれを使い、無いときだけ次へ進む
2. `<このスキルのディレクトリ>/headless.ts` を、リポジトリの検証用スクリプトの置き場（`scripts/`・`tools/` など）にコピーする。`package.json` に `"type": "module"` が無いなら `headless.mts` という名前で置く（`.ts` のままだと tsx が CJS として変換し、トップレベルの await で落ちる）
3. コピーしたファイルの import をリポジトリの書き方（引用符・セミコロン）に合わせる
4. `playwright-core` が無ければ devDependencies に足す（`npm i -D playwright-core`）
5. `~/.cache/ms-playwright/chromium_headless_shell-*` が無ければ `npx playwright install chromium-headless-shell` を実行する
6. dev サーバーを立てて `npx tsx <置いた場所>/headless.ts <URL> 保存先.png` を実行する
7. 出力の `renderer:` が GPU の名前になっていることを確かめる。`SwiftShader` か `llvmpipe` なら下の「CPU で描いていたら」へ
8. リポジトリの開発ドキュメント（CLAUDE.md・開発ノートなど）に、検証スクリプトは `launchHeadless()` で起動して最初に `rendererOf(page)` を出力する、と書く

`<このスキルのディレクトリ>` はスキルを読み込んだときに示されるパス（`~/.claude/skills/headless-gpu`）。

検証スクリプトからは次のように使う。

```ts
import { launchHeadless, rendererOf, measureFps } from './headless.ts'
const browser = await launchHeadless()
const page = await browser.newPage({ viewport: { width: 1280, height: 720 } })
await page.goto(url)
console.log(await rendererOf(page))
```

`@playwright/test` の設定で使うなら、`use.launchOptions` に `executablePath`・`args`・`env` を同じ値で渡す（過去のリポジトリでは `playwright-core` を直接使っていて、`@playwright/test` では試していない）。

## headless.ts がしていること

- Linux では `--use-gl=angle --use-angle=gl-egl --ignore-gpu-blocklist` を付け、EGL 経由で Mesa などの GL ドライバに描かせる。GPU が無くても llvmpipe（CPU）で描け、SwiftShader の 4 倍ほど速い
- `--ignore-gpu-blocklist` が無いと llvmpipe はブロックリストで弾かれ、WebGL を作れずに落ちる。`--enable-gpu` では足りない。d3d12 には付けても影響が無いので常に付ける
- `/dev/dxg` があれば WSL とみなし、`GALLIUM_DRIVER=d3d12` を足して Windows 側の GPU に描かせる。WSL には `/dev/dri` が無く、指定しないと Mesa は llvmpipe を選ぶ
- ブラウザは headless shell（`chromium_headless_shell-*`）を使う。フル版の `chromium-*/chrome-linux64/chrome` は WSL の d3d12 だとシェーダーのリンクに失敗する。別の場所のブラウザは `CHROME_PATH` で指定する
- `HEADLESS_ANGLE=swiftshader` で既定の SwiftShader に戻せる。ほかの値は `--use-angle=<値>` になる
- Linux 以外では引数を足さず、Chromium の既定で起動する

WSL では `DISPLAY` / `WAYLAND_DISPLAY` が無くても GPU で描けた。`--disable-gpu-sandbox` や `LD_LIBRARY_PATH=/usr/lib/wsl/lib` は要らなかった。

## CPU で描いていたら

- **WSL2**：`ls /dev/dxg` で出るか見る。出るのに llvmpipe なら、`GALLIUM_DRIVER=d3d12` が渡っているかと、headless shell で起動しているかを見る。`--use-angle=vulkan` は d3d12 を指定しても llvmpipe になる（Vulkan 側の d3d12 ドライバが入っていない）
- **GPU のある Linux**（未確認）：Mesa のドライバ（Intel / AMD）なら `/dev/dri/renderD*` を通って GPU で描くはず。llvmpipe なら、ユーザーが `render` グループに入っているかと、NVIDIA ならプロプライエタリドライバの EGL（`libEGL_nvidia`）が入っているかを見る
- **Mac**（未確認）：Chromium の既定（Metal）で起動する。SwiftShader になったら `HEADLESS_ANGLE=metal` を試す

未確認の環境で GPU で描けたら、GPU で描けた指定とハマったことをこのファイルに書き足し、`headless.ts` も直す。確かめた環境は「（未確認）」を外す。

## ほかにハマったこと

- tsx で動かすスクリプトから `page.evaluate` に関数を渡すとき、関数の中で名前付きの関数（`const tick = () => …`）を作ると `__name is not defined` で落ちる。tsx が差し込む `__name()` がブラウザ側に無いため。中身を文字列で渡す（`measureFps` がその形）
- CPU で描いているとフレーム間隔が長く、ゲームが `dt` を頭打ちにしているとゲーム内時間が実時間より遅く進む。待ち時間で状態を作らず、ページ側の状態を書き換えて作る
- Playwright を通さず headless shell を `spawn` で直接起動すると、親を止めても GPU や描画の子プロセスが残る。`detached: true` で起動し、`process.kill(-pid, 'SIGKILL')` でプロセスグループごと止める
- Remotion で書き出すときは `remotion.config.ts` で `Config.setBrowserExecutable(<headless shell のパス>)` と `Config.setChromiumOpenGlRenderer("angle-egl")` を指定し、WSL では npm scripts で `GALLIUM_DRIVER=d3d12` を渡す

## 同じ仕組みを入れたリポジトリ

`~/dev/snow-campus/scripts/headless.ts`（元になったもの。経緯は `開発ログ/2026-11-03-issue-111-headless-gpu.md`）、`~/dev/sandbox/sensor-extraction/tools/headless.ts`、`~/dev/sandbox/pocket-arcade*/tools/headless.ts`、`~/dev/sandbox/vanishment-this-wall/promo/`（Remotion）、`~/dev/sandbox/apex-map-viewer/tools/shot.mjs`（spawn で直接起動）。
