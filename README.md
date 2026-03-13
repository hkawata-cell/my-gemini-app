# 🎙️ Gemini Voice Summarizer (v3 Flash)

最新の **Gemini 3 Flash Preview** モデルを活用した、ブラウザ完結型の音声議事録・要約ツールです。
複雑なサーバー設定なしで、音声ファイルから「文字起こし」「要約」「要点抽出」を高速に行います。

## 🌟 特徴
- **最新AI搭載**: `gemini-3-flash-preview` による高精度な音声解析。
- **プライバシー配慮**: APIキーはブラウザの `localStorage` にのみ保存。サーバーには送信されません。
- **レスポンシブ対応**: PCだけでなく、スマホのブラウザからも利用可能。
- **構造化出力**: 全文書き起こしに加え、自動的に内容を要約し、重要なポイントを箇条書きで抽出します。

## 🚀 使い方
1. [Google AI Studio](https://aistudio.google.com/) で APIキーを取得します。
2. 本アプリを開き、プロンプトにAPIキーを入力します。
3. 講義名や会議名を入力し、音声ファイル（mp3, m4a, wav等）を選択します。
4. 「解析を開始する」をクリックし、1分ほど待機すると結果が表示されます。

## 📁 フォルダ構成
- `index.html`: アプリ本体（HTML/JavaScript/Tailwind CSS）
- `docs/`: 仕様書・技術ノートなどのドキュメント一式
- `screenshots/`: 動作確認用のスクリーンショット

## 🛠️ 技術スタック
- **Frontend**: HTML5, JavaScript (ES6+), Tailwind CSS
- **AI API**: Google Gemini API (gemini-3-flash-preview)

## 📄 ライセンス
このプロジェクトは個人学習およびポートフォリオ用として作成されました。
