## Dockerfileを作成する
- 実際に構築する際に自分が実行したコマンドを順番に書き出す。
- それを順番に命令を付加してDockerfileに記述していくのが簡単かも
## どのように自分のimageを作成するか
### Python Flaskフレームワークを使用した簡単なWebAppをコンテナ化するには？
1. まず`OS`から始める
2. `apt`でソースリポジトリをアップデート
3. `apt`で依存関係をインストール
4. `pip`コマンドでpython依存関係をインストール
5. アプリケーションのソースコードを`/opt`にコピー
6. 最後に`flask`コマンドでwebサーバーを実行する

### Dockerfileの作成
```
FROM Ubuntu

RUN apt-get update && apt-get -y install python

RUN pip install flask flask-mysql

COPY .  /opt/souirce-code

ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run
```
- `FROM`、`RUN`、`COPY`、`ENTRYPOINT`は命令
#### レイヤーアーキテクチャ
- dockerがimageを構築する際は、レイヤーアーキテクチャで構築する
- それぞれの命令は前のレイヤーからの変更点だけで新しいレイヤーを作成する

### Docker build
```
docker build . -f Dockerfile -t <image-name>/<app-name>
```
- 実行後様々なステップと各タスクの結果を確認できる
- 構築されたすべてのレイヤーはキャストされる
- レイヤーアーキテクチャはビルドに失敗すると。その特定のステップから再開できる
- ビルドプロセスに新しいステップを追加する場合も最初からやり直す必要なし
- 結果、imageの再構築が高速になり、dockerがimage全体を再構築するのを毎回待つ必要がない
- 特にアプリケーションのソースコードを更新する場合は、変更頻度が高いため便利
- ビルド時にタグをつけ忘れても、もう一度タグをつけてビルドすればタグだけ付与する（ほかのステップは完了済み）
### Docker push
```
 docker push <image-name>/<app-name>
```

