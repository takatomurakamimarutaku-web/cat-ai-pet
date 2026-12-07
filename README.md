# cat-ai-pet

私専用の「猫のAIペット」Webアプリ。AIはWebLLMでブラウザ内(端末のGPU)で動かし、会話やデータは外部に送らない。

## 現在の状態:M1 動作確認版
`index.html` 1ファイルで、各端末でWebLLMが動くか、どの大きさのモデルが使えるかを測る。

- 公開URL:https://takatomurakamimarutaku-web.github.io/cat-ai-pet/
- 使い方:URLを開く → モデルを選んで「読み込む」→ 定型文のまま「送信」→「記録をコピー」
- ローカルで試す場合:`python -m http.server 8000` で起動し、http://localhost:8000 を開く

### 通信先(これ以外には通信しない)
- WebLLM本体:cdn.jsdelivr.net(esm.run経由、v0.2.89に固定)
- モデルの重み:huggingface.co
- モデルの実行ファイル(wasm):raw.githubusercontent.com

### 注意
- データは端末のブラウザ内に平文で保存される。共用PCでは使わない。
- 初回はモデルのダウンロード(0.5〜3GB程度)がある。モバイル回線では注意。
