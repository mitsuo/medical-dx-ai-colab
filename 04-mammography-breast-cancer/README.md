# 第12回：乳癌マンモグラフィ ― 腫瘤クロップ画像の良性／悪性分類

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mitsuo/medical-dx-ai-colab/blob/main/04-mammography-breast-cancer/mammography-breast-cancer-demo-pytorch.ipynb)

公開データセット **CBIS-DDSM** の腫瘤（mass）症例クロップ画像を使い、所見あり症例の
良性／悪性を二値分類する CNN（ResNet18 転移学習、PyTorch）の実習ノートブックです。

- `mammography-breast-cancer-demo-pytorch.ipynb` ― 実習本体（27セル）。
  医学ミニ解説（乳癌・マンモグラフィ）→ TCIA API からのデータ取得 → 患者単位分割 →
  学習（ベスト重み保存・復元）→ 評価（AUC・感度・特異度・混同行列・ROC・しきい値 sweep）→
  成功例／失敗例の Grad-CAM 可視化 → 考察 → 演習4問。
- 実行モード：QUICK（既定、約400行・8エポック、Colab GPU で約10分）／
  FULL（train 全1214行＋公式 test、15エポック）。

## 注意

教育用の演習コードです。実在の承認済み医療機器（SaMD）の性能とは別物であり、
得られる数値は同一データセット内での検証結果に過ぎません。
正常症例がないため癌検出ではなく所見あり症例の良悪性鑑別（CADx）であり、
フィルムスキャン由来のため現代の FFDM とはドメインが異なります。

## 出典・ライセンス

- CBIS-DDSM, The Cancer Imaging Archive (TCIA). Lee RS, et al.
  "A curated mammography data set for use in computer-aided detection and diagnosis research."
  *Scientific Data* 2017. DOI: 10.1038/sdata.2017.177
- データ DOI: 10.7937/K9/TCIA.2016.7O02S9CY
- ライセンス：Creative Commons Attribution 3.0 Unported License (CC BY 3.0).
  "This collection is freely available to browse, download, and use for commercial, scientific and
  educational purposes as outlined in the Creative Commons Attribution 3.0 Unported License."
