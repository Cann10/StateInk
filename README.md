# StateInk

> **描いた設計を、動かして確かめる。**<br>
> 紙の状態遷移図を、実行・検証できる設計図へ。

## ブラウザで試す：自動販売機の行き止まり

**[公開デモを開く](https://state-ink.vercel.app)**。画像を用意せずに試せます。

1. ホームの **「サンプルを試す」** を開く。
2. 「設計チェック」で **「問題を再現」** を押す。`coin → select → sold_out` が再生され、最短経路が図で強調される。「売り切れ」で先へ進めないことを確認する。
3. **「この候補を追加」** を押すと、「売り切れ」から「待機」へ戻る `return` 遷移が追加され、「問題は見つかりませんでした」と表示される。
4. 「動作を試す」で `coin → select → sold_out → return` と押し、現在の状態が **「待機」** に戻ることを確認する。

同じ操作を[ブラウザの自動テスト](tests/e2e/editor.spec.ts)に収録しています。[CIの実行例](https://github.com/Cann10/StateInk/actions/runs/50237174994)ではこのテストに加え、単体テストと日本語・英語OCRのバックエンド検証を実行しています。

![StateInk の編集画面](docs/images/stateink-editor.jpg)

## StateInkとは

StateInkは、紙や画面上の状態遷移図を操作可能な設計へ変え、設計上の問題とそこへ至る最短操作列を示すWebアプリです。画像認識をゴールにせず、**問題を見つける → 自分で直す → 警告が消える → 実際に動かす**体験を中心にしています。

- Recognition API: https://stateink.onrender.com

## 制作背景と問題

大学の授業で自動販売機の状態遷移図を書いた際、図は描けても「本当に正しく動くか」は紙の上で状態を一つずつ追う必要がありました。状態や矢印が増えるほど、到達不能、行き止まり、同じ操作の競合を人間だけで見つけるのは難しくなります。

## 操作と仕組み

1. 図を写真から下書き化する、空から作る、またはサンプルを開く
2. イベントボタンで状態を動かす
3. Analyzerが問題を初心者向けの日本語で説明し、BFSで最短の再現操作を示す
4. 図を編集すると解析が即座に更新され、修正後の動作を再確認できる

修正候補を使わず手で直す場合は、最初のサンプルで「遷移を追加」の移動元を「売り切れ」、移動先を「待機」にして、イベント名を `refund` と入力します。追加後は `coin → select → sold_out → refund` で待機へ戻れます。`refund` はこの手入力例の名前です。

## Architecture

```text
画像 → FastAPI / OpenCV → RecognitionResult → 人によるReview
                                              ↓ Confirm
Samples / Editor ────────────────→ StateMachine IR
                                      ├ Simulator
                                      ├ Analyzer
                                      └ Counterexample (BFS)
```

`src/core`はReact・XYFlow・OpenCVに依存しません。Simulatorは曖昧な遷移を実行せず、Analyzerは初期状態不備、到達不能、Dead End、孤立、Transition Conflictを検出します。Tarjan法で循環SCCを求め、正常終了状態が存在する場合だけ、そこへ到達できない循環をNon-terminating Cycleとして報告します。BFSは問題状態までの最短イベント列を生成します。詳しくは[architecture](docs/architecture.md)を参照してください。

## Recognition pipelineとHuman-in-the-loop

OpenCVの輪郭解析で円・楕円・長方形の状態候補、Hough線分とarrowhead候補から遷移候補を作ります。OCRはTesseractの`jpn+eng`で日本語・英語を読み、文字領域と図形の距離から、状態内／近傍の文字を状態名、矢印近傍の文字をイベント名へ割り当てます。複数語や短い文は空白を正規化して保持します。認識結果は**自動完成ではなく下書き**です。低confidenceの文字は自動命名せず、`State N` / `event_N`の仮名と警告を表示します。人がReviewで状態名、イベント、source、target、方向、initial/finalを確認・修正してからIRへ確定します。

この判断は弱点を隠すためではありません。FA Database 1.1の24図による外部評価のSupported subset実測値は次のとおりです。

| 指標 | 実測値 |
|---|---:|
| State detection | 94.9% |
| Transition detection | 95.2% |
| Connection | 50.0% |
| Direction | 29.4% |

自動認識だけで完成させる品質ではないため、StateInkでは認識結果を下書きとして扱い、人間が確認するHuman-in-the-loop方式を採用しました。評価条件・overall値・出典は[外部評価記録](docs/external-evaluation.md)に記載しています。

別の[手描き自動販売機の固定例（PR #22）](https://github.com/Cann10/StateInk/pull/22)では状態名・イベント名・接続を検証していますが、矢印の向きには既知の誤りがあり、方向のテストは期待失敗（`xfail`）です。読み取り後の確認画面で「向きを反転」して直せます。

## 対応範囲・制限

- 対応: 白紙＋濃い線、円・楕円・長方形、明確な直線矢印、日本語・英語・混在ラベル
- 苦手: 崩した手書き文字、小さい文字、薄い文字、曲線・self-loop・交差線・密な図・影や強い遠近歪み
- 保存、アカウント、共同編集、コード生成、完全UMLには対応しません

## AI利用

設計・実装・テスト・文書化にCodexおよびChatGPTを利用しました。外部Vision/LLM APIや独自ML学習は使用していません。作業単位の記録は[AI_USAGE.md](AI_USAGE.md)にあります。

## 起動方法

Node.js 20+とPython 3.11+を想定しています。

```bash
npm install
npm run dev
```

画像読み取りを使う場合は別ターミナルで起動します。

```bash
python -m pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload --port 8000
```

Docker backendにはTesseractと日本語・英語language dataが含まれます。Dockerを使わず起動する場合は、Tesseract本体に加えて`jpn`と`eng`のtrained dataを導入してください。未導入でも仮名を持つ構造候補を返します。

```bash
npm run check
PYTHONPATH=backend pytest backend/tests
npm run test:e2e
```

## 公開構成

Frontend（Vite）は Vercel、画像認識 API（FastAPI）は Render に分けて公開しています。環境変数、Docker での起動、公開前後の確認手順は [Production deployment runbook](docs/deployment.md) にまとめています。
