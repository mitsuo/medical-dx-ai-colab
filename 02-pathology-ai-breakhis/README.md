# 病理AI診断 ― 乳癌病理画像（BreakHis）の良性／悪性分類 Colab 実習ノートブック

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mitsuo/medical-dx-ai-colab/blob/main/02-pathology-ai-breakhis/breakhis-colab-demo.ipynb)

乳癌の病理組織画像（H&E染色）を深層学習で良性／悪性に自動分類し、医療AIとしての性能評価（混同行列・感度／特異度・ROC/AUC・しきい値の考え方・Grad-CAM）までを行う、Google Colab 用の実習ノートブックです。大学院講義「医療DX・AI特論」（病理AI診断の回）の演習用に作成しました。

## Colab で開く

上のバッジから Colab で開けます（別タブで開きます）。

1. Colab で「ランタイム」→「ランタイムのタイプを変更」→ GPU（T4 など）を選択
2. 「ランタイム」→「すべてのセルを実行」

## 実行モード

ノートブック冒頭の設定セルで切り替えます。既定は **QUICK** です。

- **QUICK**（既定）：層化サンプリングで 2,400 枚に絞り、土台モデルは凍結したまま 3 エポック学習。授業時間内に一周できます
- **FULL**：全 7,909 枚で 8 エポック学習＋ファインチューニング 4 エポック。時間に余裕があるとき用です

## 内容

- データ：BreakHis（Spanhol et al., IEEE Trans. Biomed. Eng. 2016、CC BY 4.0）。H&E染色の顕微鏡画像 7,909 枚（82 患者、倍率 40〜400 倍）。良性 4 種（腺症・線維腺腫・葉状腫瘍・管状腺腫）／悪性 4 種（浸潤性乳管癌・浸潤性小葉癌・粘液癌・乳頭癌）を良性／悪性の 2 値にまとめて分類します。認証不要でダウンロード可能
- モデル：EfficientNetV2B0 の転移学習（土台凍結＋分類ヘッド、FULL では上位層のファインチューニング）
- 評価：混同行列、感度・特異度、ROC/AUC、しきい値 0.3／0.5／0.7 での感度・特異度の変化、誤分類画像の観察、Grad-CAM による判定根拠の可視化
- 考察の焦点：画像単位で分割しているため患者単位の分割より数字が上限側に出ること（データリークと分割の単位）、正解率だけでは性能を語れないこと

## 注意

- 教育用の演習コードです。実在の承認済み医療機器（SaMD）の性能とは別物であり、得られる数値は同一データセット内での検証結果に過ぎません。実際の病理診断の最終責任は病理医にあります
- データセットの出典とライセンスは配布元（BreakHis 公式／Hugging Face ミラー）の条件に従います

## PyTorch 版

同じ内容を PyTorch（torchvision）で実装した版も用意しています。モデルは EfficientNet_V2_S で、学習ループを手書きしているため、TensorFlow 版より「学習の内側」が見える構成です。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mitsuo/medical-dx-ai-colab/blob/main/02-pathology-ai-breakhis/breakhis-colab-demo-pytorch.ipynb)

## ファイル

- `breakhis-colab-demo.ipynb` ― ノートブック本体（TensorFlow 版）
- `breakhis-colab-demo-pytorch.ipynb` ― PyTorch 版ノートブック
