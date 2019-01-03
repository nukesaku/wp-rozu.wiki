### npmアップデート
`npm install -g npm`

### npmのインストール先の確認
`npm root # ローカル環境のnode_modules`  
`npm root -g # グローバル環境のnode_modules`
### 実行コマンドの格納先
`npm bin # ローカル環境の実行コマンド格納先 ※npxを使って実行する or 相対パスで実行`  
`npm bin -g #グローバル環境の実行コマンド格納先 ※PATHに追加されている為、そのまま実行可`
### dependenciesのパッケージのみインストールする ※主にデプロイ時
`npm install --production`