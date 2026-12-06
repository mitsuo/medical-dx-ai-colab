# 大腸ポリープ検出SaMD ― 大腸内視鏡画像（Kvasir-SEG）のポリープ・セグメンテーション Colab 実習ノートブック

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mitsuo/medical-dx-ai-colab/blob/main/03-colonoscopy-polyp-samd/colonoscopy-polyp-demo-pytorch.ipynb)

大腸内視鏡の静止画から大腸ポリープの領域を深層学習（U-Net）で推定し、Dice／IoU による評価、予測マスクからバウンディングボックスを抽出して「検出」として評価するところまでを行う、Google Colab 用の実習ノートブックです。大学院講義「医療DX・AI特論」（大腸ポリープ検出SaMDの回）の演習用に作成しました。PyTorch版が本命で、同じ内容の TensorFlow（Keras）版も用意しています。

## Colab で開く

上のバッジから Colab で開けます（別タブで開きます）。

1. Colab で「ランタイム」→「ランタイムのタイプを変更」→ GPU（T4 など）を選択
2. 「ランタイム」→「すべてのセルを実行」

## 実行モード

ノートブック冒頭の設定セルで切り替えます。既定は **QUICK** です。

- **QUICK**（既定）：データを 300 枚に絞り、U-Net を 6 エポック学習。全体で約10分。授業ではこちらで一周します
- **FULL**：全 1,000 枚で 25 エポック学習。GPU でも30分前後かかります

## 内容

- データ：Kvasir-SEG（Jha et al., *Proc. MMM 2020*、Simula Research Laboratory）。大腸内視鏡の静止画 1,000 枚（JPEG、解像度 332×487〜1920×1072）と、ポリープ領域の画素単位マスク（医師が描画し、熟練の消化器内視鏡医が検証）。ノートブックは公式配布（Simula）の zip を第一候補にダウンロードし、失敗した場合は Hugging Face のファイルミラーに自動で切り替えます。どちらも登録・トークン不要です
- モデル：U-Net（自作、base=32）。損失は BCE＋Dice損失
- 評価：画像ごとの Dice／IoU と分布、しきい値 0.3／0.5／0.7 での変化、予測マスクの最大連結成分→バウンディングボックス化と、枠の IoU ≥ 0.5 による検出率、失敗例（Dice の低い画像）の観察
- 考察の焦点：全画像にポリープが写っているため偽陽性率が測れないこと、患者IDがないため画像単位の分割にならざるを得ないこと、静止画評価と実製品（動画・リアルタイム処理）の評価の違い

## 注意

- 教育用の演習コードです。実在の承認済み医療機器（SaMD）の性能とは別物であり、得られる数値は同一データセット内での検証結果に過ぎません。実際の内視鏡検査での最終判断と責任は医師にあります
- Kvasir-SEG の利用条件は、公式の定めにより **研究・教育目的に限られます**（商用利用には事前の書面許可が必要）。利用時は出典論文（Jha et al., MMM 2020）の引用が必要です

## ローカル検証の実測値

講師側のローカル環境（CPU のみ）で、ノートブックと同一ロジックのスクリプトを縮小条件（データ300枚＝学習210／検証45／テスト45、入力160×160、U-Net base=16、30エポック）で実行した検証値です。Colab（GPU）の QUICK 条件（300枚・入力256×256・base=32・6エポック）とは条件が異なるため、学生が Colab で実行した場合の値とは一致しません。

- PyTorch版：Dice 平均 0.612（中央値 0.682）、IoU 平均 0.481、検出率（bbox IoU ≥ 0.5）57.8%、Dice < 0.1 は 3/45 枚
- TensorFlow版：Dice 平均 0.530（中央値 0.573）、IoU 平均 0.413、検出率（bbox IoU ≥ 0.5）46.7%、Dice < 0.1 は 7/45 枚

## TensorFlow 版

同じ内容を TensorFlow（Keras）で実装した版です。モデル構築と学習は Keras の流儀（`fit`）で書かれており、PyTorch版と読み比べることで、フレームワークによる書き方の違いと、共通する評価の考え方を確認できます。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mitsuo/medical-dx-ai-colab/blob/main/03-colonoscopy-polyp-samd/colonoscopy-polyp-demo.ipynb)

## ファイル

- `colonoscopy-polyp-demo-pytorch.ipynb` ― ノートブック本体（PyTorch 版）
- `colonoscopy-polyp-demo.ipynb` ― TensorFlow 版ノートブック
