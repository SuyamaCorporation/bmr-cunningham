# bmr-cunningham (Cunningham BMR（除脂肪体重式）)

## 概要
体脂肪率から除脂肪体重(LBM)を算出し、Cunningham 式（370 + 21.6×LBM）で基礎代謝量を計算。Mifflin-St.Jeor 式と並列比較し、活動レベルから TDEE も推定する。

## 機能
- 入力: 性別・体重・体脂肪率・年齢・身長
- LBM 自動計算 + 体脂肪量表示
- Cunningham BMR 算出
- Mifflin-St.Jeor BMR 並列計算 + 差分表示
- 活動レベル 5 段階で TDEE 推定
- localStorage で入力保持

## 技術
- 静的SPA / Tailwind CDN / localStorage 永続化 (key: app-factory-bmr-cunningham-v1)
- 依存ゼロ・ローカル動作・外部 API 不要

## 使い方
1. index.html をブラウザで開く
2. 性別・体重・体脂肪率・年齢・身長・活動レベルを入力
3. 「計算する」で BMR / TDEE を比較表示

## 制約・倫理
- 入力データはローカル処理のみ、外部送信なし
- 商標非依存・著作権侵害なし
- 注記: 医学的助言ではありません。減量・増量・栄養指導は専門医・管理栄養士にご相談ください

## 通番
rank 328 / アプリ工場 2026-06-06 サイクル
