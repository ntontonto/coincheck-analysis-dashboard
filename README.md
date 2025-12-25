# Coincheck Analysis Dashboard

Coincheck の取引履歴 CSV/Zip をブラウザだけで読み込み、ポートフォリオの推移・損益の内訳・通貨別の投資効率を可視化し、AI による戦略コメントや価格予測シミュレーションを生成するシングルページアプリです。インストール不要で `index.html` を開くだけで動作します（外部 CDN を利用します）。

## 主な機能
- 複数 CSV/Zip の一括読込（Shift_JIS/UTF-8 自動判別）とデータ結合
- 通貨・日付でのフィルタリングと 1/2 列レイアウト切替
- 資産成長・損益内訳・ROI バブルなどの複数チャート表示（Chart.js + Zoom）
- モンテカルロ法による価格予測シミュレーターと主要通貨のバッチ予測スキャン（CryptoCompare API 使用）
- 投資スタイル診断 & 戦略レポート生成（Gemini API 使用、Markdown 表示）
- PDF/JSON エクスポート（ダッシュボード/AI レポートをキャプチャ）

## 使い方
1. ブラウザで `index.html` を開く（もしくは `python3 -m http.server` などの簡易サーバー上で表示）。
2. スプラッシュ画面の「データ分析を開始する」で Coincheck からダウンロードした CSV または Zip（複数可）を選択。
3. 読み込み後、ヘッダーから追加ファイルの投入、通貨・期間フィルタ、レイアウト切替が可能。
4. 「市場価格予測シミュレーター」で通貨を選択し予測を実行。バッチスキャンで主要通貨を一括評価。
5. AI セクションで戦略コメントを確認。必要に応じて PDF/JSON で保存。

## 入力データ
- Coincheck 取引履歴の CSV（単体または Zip）を想定。
- 以下のいずれかのカラム名を自動認識します（日本語/英語両対応）:
  - 取引日時/Date, 取引種別/Action, 通貨ペア/Pair
  - 増加通貨名/BuyCurrency, 増加数量/BuyAmount
  - 減少通貨名/SellCurrency, 減少数量/SellAmount
  - 約定代金/Price/AmountJPY, 約定価格/Rate, 手数料数量/Fee, 手数料通貨/FeeCurrency, 備考/Memo

## API キーとネットワーク
- **CryptoCompare API**: 価格取得に利用します。無償枠のレート制限を受ける場合があります。
- **Gemini API**: AI レポート生成で利用します。`index.html` 内の `apiKey` にキーを設定するか、外部からインジェクトしてください。未設定の場合は AI セクションがエラー表示になります。
- CDN（Tailwind, Chart.js, PapaParse, JSZip, html2canvas, jsPDF, Lucide, marked）にネットワーク接続します。

## ファイル構成
- `index.html` … UI・スタイル・ロジックすべてを含む単一ファイル。

## 開発メモ
- 主要ライブラリは CDN 参照のためビルド不要です。オフライン運用する場合は依存ファイルをローカルにホストしてください。
- AI/予測機能で外部 API が必要になるため、社内ネットワーク等で制限がある場合は事前に確認してください。
