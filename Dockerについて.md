# Dockerについての学習内容まとめ
## Docker OverView
### コンテナーとは？
- 完全に独立した環境
  - 仮想マシン同様、独自のプロセス、サービス、ネットワークインターフェイス、マウントを持つことができる。
  -  OSのカーネルはすべて同じ物を共有する。
- コンテナの種類
  - LXC
    - Linux Container
    - システム全体をコンテナ化でき、仮想マシンに近い環境を軽量に提供。
    - LXC自体はAPIや多機能なマネジメント機能は持たず、主に上級者向けのツール
  - LXD
    - Linux Container Daemon 
    - LXCの全機能に加え、ネットワーク・ストレージの統合管理、スナップショット、ライブマイグレーション、仮想マシン（LXD 4.0以降）の管理機能も提供。
    - 複数ホストや大規模運用、API制御など現代的な運用に適し、運用効率・管理性が大幅に向上する。
    - LXDは内部的にLXCを利用しており、ユーザーフレンドリーなインターフェースと機能のスーパーセットを提供する。
  - LXCFS
    - LXC File System 
    - コンテナ内部で見えるシステムリソース情報を分離し、リソースの割り当てや制限をわかりやすくする。
    - コンテナ化環境でリソース分離の透明性を向上させ、快適な運用を支援。
---
## Docker Basic Command
- run
  - ホスト上で指定したイメージのインスタンスを実行(コンテナの起動)
  - イメージが存在しない場合はDocker hubからイメージを取り込む(最初の１回)
  ``` 
   docker run nginx
  ```
- コンテナ上でホストされているアプリケーションの実行
  - 実行結果が返ってくる、出力以外何もできない
  - Ctrl + cで止めれる
  - `-d`を使用するとバックグラウンドでコンテナが実行されすぐにプロンプトに戻る
  ```
   docker run ubuntu/sample-app
  ```
> [!NOTE]
IDは最初の何文字かでもコンテナを特定できるようになっている(全部入力する必要なし)

- ベースコンテナに直接ログインしてbashを実行する方法
  ```
   docker run -it centos bash
  ```
- name指定でコンテナ起動
  - webappって名前のコンテナを起動したい
  ```
  user01@docker-test:~$ docker run -d --name webapp ubuntu:latest
  eaf52535ed8d1d8e732c357bfeb0ed302b3dbc8ab12b52927b3371e672a4c6b8
  user01@docker-test:~$ docker ps -a
  CONTAINER ID   IMAGE           COMMAND       CREATED          STATUS                      PORTS     NAMES
  eaf52535ed8d   ubuntu:latest   "/bin/bash"   11 seconds ago   Exited (0) 10 seconds ago             webapp
  ```
- `--name`で名前を付けれる
- 入力
  - デフォルトではdockerコンテナはコンソールにアタッチされていても標準入力を待ち受けしない
  - `-i`を使用して実行するとインタラクティブモードで起動できるため標準入力を待ち受けることができる
  - プロンプトの出力をアタッチするためには`-t`オプションもつければいい
- ps
  - 実行中のすべてのコンテナのIDとかステータスを表示
  - 起動時に未指定だと勝手にnamesもつけられている
  - `-a`オプションで実行中じゃないコンテナもすべて表示
  ```
   docker ps
  ```
- docker ps のステータス
  - 正常終了の場合はすべて`Exited(0)`になる
  - `Exited(137)`は`docker stop`したコンテナ
  ```
  user01@docker-test:~$ docker ps -a
  CONTAINER ID   IMAGE     COMMAND        CREATED          STATUS                        PORTS     NAMES
  d1c6582e0c92   ubuntu    "sleep 2000"   33 seconds ago   Exited (137) 10 seconds ago             trusting_williamson
  66a6fa19adca   ubuntu    "sleep 20"     3 minutes ago    Exited (0) 2 minutes ago                dreamy_murdock
  6fd8398f7f52   ubuntu    "bash"         5 minutes ago    Exited (0) 5 minutes ago                boring_tesla
  ```
- stop
  - コンテナIDかnamesを指定する必要がある
  ```
   docker stop <container-id>/<container-name>
  ```
- rm
  - 永久に削除したいとき
  ```
   docker rm <container-id>/<container-name>
  ```
- 不要なコンテナの削除
  ```
   docker rm <id>/<names>
  ```
- 削除するコンテナのid(先頭から3文字とかで大丈夫)を複数指定も可能
  ```
  user01@docker-test:~$ docker ps -a
  CONTAINER ID   IMAGE     COMMAND        CREATED          STATUS                        PORTS     NAMES
  d1c6582e0c92   ubuntu    "sleep 2000"   33 seconds ago   Exited (137) 10 seconds ago             trusting_williamson
  66a6fa19adca   ubuntu    "sleep 20"     3 minutes ago    Exited (0) 2 minutes ago                dreamy_murdock
  6fd8398f7f52   ubuntu    "bash"         5 minutes ago    Exited (0) 5 minutes ago                boring_tesla 
  user01@docker-test:~$ docker rm 66a d1c
  66a
  d1c
  user01@docker-test:~$ docker ps -a
  CONTAINER ID   IMAGE     COMMAND   CREATED          STATUS                      PORTS     NAMES
  6fd8398f7f52   ubuntu    "bash"    10 minutes ago   Exited (0) 10 minutes ago             boring_tesla
  ```
- images
  - ホスト上にある利用可能なイメージ一覧とサイズをリスト表示
  ```
   docker images
  ```
- rmi
  - イメージの削除
  - 削除前にそのイメージから実行されているコンテナがないことを確認する必要がある
  ```
   docker rmi nginx
  ```
- pull
  - ただイメージをダウンロードするだけ(起動しない)
  ```
   docker pull nginx
  ```
- exec
  - コンテナ上でコマンドを実行することができる
  ```
   docker exec <container-name> <実行するlinuxコマンド>
  ```
- attach
  - バックグラウンド実行中のコンテナにアタッチバックしたいとき
  ```
   docker attach <container-id>/<container-name>
  ```
- コンテナの詳細情報
  - すべての詳細情報をjsonで表示する
  - jqだと当然見やすい
  ```
   docker inspect <container-name>/<container-id>
  ```
- バックグラウンドのコンテナのログ表示
  ```
    docker log <container-name>/<container-id>
  ```
- 高度オプション
  - アタッチモードとデタッチモード
    - デタッチモードは`-d`のこと
    - アタッチモードは`docker attach <container-id/name>`
    - `Ctl+c`とかでは抜けられない
- docker コンテナの内部IPの確認
  ```
  user01@docker-test:~$ docker inspect ee | jq '.[].NetworkSettings.IPAddress'
  "172.17.0.2"
  ```
- docker imageの全消し
  ``` bash
    docker image prune -a
  ```

>dockerコマンドの「docker image prune -a」の意味は以下の通りです。
　docker image prune は「使われていない（dangling）イメージ」を削除するコマンドです。danglingイメージとはタグがついていない中間イメージなどで、実際にどのコンテナからも参照されていないものを指します。
　-a オプションをつけることで、「現在使われていない全てのイメージ」を削除対象にします。タグが付いたイメージも含まれるため、より多くのイメージを削除します。ただし、動作中のコンテナで使われているイメージは削除されません。

- システム情報の表示
  - docker info
  ``` bash
    docker info | more
  ```
- イメージのレイヤーヒストリー
  ```
   docker history <image-id>
  ```
- 実際のイメージのディスク使用量
  ```
   docker system df
   #イメージ別
   docker system df -v
  ```
## Tagについて
- image名のあとに`:`で区切ってバージョンをしてする
- 例えば `ubuntu:latest`　←　これをタグという
- タグを指定しない場合、デフォルトのタグを最新とみなす
- latestは最新タグで作成者によって管理される
- docker hubで確認できる
  - <img width="1200" height="685" alt="Image" src="https://github.com/user-attachments/assets/0dbc5697-7843-4840-aa9a-e48680f08fc3" />
  - `24.04`に`latest`がついている
## Port Mapping & Port Publishing
- 例えばコンテナでWebアプリを起動した場合
```
docker run <webapp>
* Running on http://0.0.0.0:5000/(Press CTRL + C to quit)
```
- port 5000でアプリが起動する
- コンテナにはデフォルトでIPが割り当てられる `172.17.0.2`
- これはDockerホスト内のインターナルIPなのでホスト内からは`http://172.17.0.2:5000`でアクセスできる
- それ以外からはDockerホストのIPを使用すればいいのだが、コンテナのポートをDockerホストのポートにマッピングする必要がある
```
 docker run -p 80:5000 <webapp>
```
- `-p`を使用してコンテナのport5000をホストの80にマッピング
- ユーザーからはホストのIP、例えば`http://192.168.1.5:80`でアクセスできるようになる
- マルチコンテナで実行できるため、複数のコンテナを別々のポートにマッピングして実行できる

## コンテナデータの永続化について
- コンテナではどのようにデータの永続化するのか？
  - 例えばデータベース(Mysql)のコンテナを起動すると、そのデータファイルはコンテナ内の`/var/lib/mysql`の場所に格納される
  - コンテナは独立したファイルシステムを持つため、すべてのファイルの変更はコンテナ内で行われる
  - コンテナを消すともちろんデータも消える
  - 永続化したい場合はコンテナ外のディレクトリをコンテナ内のディレクトリにマッピングすることになる
```
 docker run -v /opt/datadir:/var/lib/mysql mysql
```
  - ホスト上のディレクトリ`/opt/datadir`をコンテナ内にマウントしている
- ディスクマッピングするとデータを永続化できた。
  - Jenkinsのコンテナ起動時にポートマッピングとディスクマッピング
```
docker run -p 8080:8080 -v /root/my-jenkins-data:/var/jenkins_home -u root jenkins/jenkins
```
## 環境変数
- 実行するpythonスクリプトの中で環境変数を使用する場合
- pythonの中では
``` python
 color = os.environ,get('APP_COLOR')
```
- shellで
``` bash
 export APP_COLOR=blue; python app.py
```
- docker コンテナ実行時は`-e`で環境変数を設定できる
``` bash
 docker run -e APP_COLOR=blue <app-name>
```
- すでに実行中のコンテナの環境変数を確認するには？
- `config`セクションの下に`Env`があり、ここに環境変数がリストされている。
``` bash
  docker inspect <container-id> | jq '.[].Config.Env'
```
### オプションの順番が決まっているかも・・・？

- これで動いた
``` bash
docker run -p 38282:8080 --name blue-app -e APP_COLOR=blue -d kodekloud/simple-webapp
```
- これはだめ
``` bash
 docker run -e APP_COLOR=blue -p 38282:8080 -d kodekloud/simple-webapp --name blue-app
```

### envの確認
``` bash
 docker exec -it <container-name> env
```
## コマンドとエントリポイント
### 通常のOSコンテナの実行
- 通常Ubuntuコンテナを動かしてもインスタンス実行されすぐに終了する。
- 実行中コンテナをリストアップしてもコンテナが実行されている状態は確認できない
- すべてのコンテナ表示で実行した新しいコンテナが終了状態であることがわかる
### なぜそうなのか？
- 仮想マシンとは違い、コンテナはOSをホストするための物ではない
- コンテナは通常、Webサーバ、アプリケーションサーバ、ＤＢサーバなどをホストしたり、 計算や分析などの特定のタスクやプロセスを実行するためのもの
- タスクが終了するとコンテナも終了する。コンテナは中のプロセスが生きている限り動くだけ
### コンテナ内の処理は誰が定義するの？
- `nginx`などの`Dockerfile`の中を見てみると、`CMD`があり、これはコマンドの略でコンテナ内で実行するプログラムを定義している。

### 常に起動時に同じコマンドを実行させるためには
- `Dockerfile`に`CMD`のあとに定義する。
  - シェルのように単純にコマンドを指定する方法
    - `CMD command param1`
  - JSON配列のように定義する方法
    - `CMD ["command","param1"]`  
    - JSON配列で定義する場合は、常に最初の要素が実行ファイルである
- 起動時にparamだけ渡す方法
  - `CMD`の定義と関係なく、実行時に通常通りコマンドラインでコマンドと引数を渡す方法
  - `ENTRYPOINT`命令を使用する方法
    - エントリポイント命令はコンテナ起動時に実行されるプログラムを指定できる
    - コマンド命令のようなもので、コマンドラインで何を指定しても。それがエントリポイントに付加される
    - エントリポイントの後に`CMD`でデフォルトの引数を定義することができる。この場合はエントリポイント命令もコマンド命令も必ずJSON形式で定義しなければならない。
    ``` bash
      #例えば
      ENTRYPOINT ["sleep"]
      CMD ["5"]
    ```
- 実行中にどうしても上書きしたい場合は`--entrypoint`オプションで書き換えられる
  ``` bash
    docker run --entrypoint sleep2.0 <container-name> 10
  ```
## Docker File
- [Docker Fileについて](https://github.com/callaway-g/Knowledgebase/wiki/Docker-File%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
## Docker Compose
- [Docker Composeについて](https://github.com/callaway-g/Knowledgebase/wiki/Docker-Compose%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
## Docker Registry
- レジストリとは?Dockerイメージが保存されている場所
- デフォルトはDocker hub(DNS: `docker.io`)
- registryもそもそもアプリケーション
- イメージ名は`registry` ポートは`5000`で動く
``` bash
 docker run -d -p 5000:5000 --name registry registry:2
```
- tagを使用してイメージにプライべートレジストリのURLをタグ付け
``` bash
 docker image tag my-image localhost:5000/mu-image
```
- push
``` bash
 docker push localhost:5000/my-image
```
- pull
``` bash
 docker pull localhost:5000/my-image
```
### プライベートレジストリのイメージ一覧

|操作内容 | コマンド例|
|-- | --|
|イメージ一覧の取得 | curl http://localhost:5000/v2/_catalog|
|タグの一覧取得 | curl http://localhost:5000/v2/<イメージ名>/tags/list|
|認証付きアクセス（HTTPS） | curl -u user:pass https://myregistry:5000/v2/_catalog|

## Docker Engine
- dockerをlinuxにインストールする場合、実際には３つの異なる機能をインストールしている。
  - Docker CLI
    - コンテナの起動、停止、イメージの破棄など、これまで使用してきたコマンドラインインターフェース
  - REST APIサーバー
    - プログラムがデーモンと対話し、支持を与えるために使用できるAPI
    - Rest APIを使用して独自ツールを作成できる
  - Docker Daemon
    - ネットワークやDockerオブジェクトを管理するバックグラウンドプロセス
  - Daemonとの対話はREST APIを使用する。
  - Docker CLIは必ずしも同じホストにいる必要はない。リモートのDockerエンジンと連携できる。
    - `-H`でリモートのDockerエンジンのアドレスとポートを指定するだけ 
  
  ``` bash
     docker -H=remote-docker-engine:2375
     # 例えばリモートでnginxを起動する場合
     docker -H=10.123.2.1:2375 run niginx
   ```

### containerization

- Dockerはワークスペースを分離するために名前空間を使用する
- Dockerのnamespaceは、Linuxカーネルの機能で、コンテナごとにプロセスやネットワーク、ファイルシステムなどのシステムリソースを分離して独立した環境を作る仕組みです。これにより、コンテナはあたかも独自の専用のシステムを持っているかのように動作し、別のコンテナやホストのリソースとは干渉しません。
- 具体的には、Dockerは以下の名前空間（namespace）を使い分けてリソース分離を実現しています。
  -  PID namespace（プロセスIDの分離）
  - Network namespace（ネットワーク分離）
  - Mount namespace（ファイルシステム分離）
  - IPC namespace（プロセス間通信の分離）
  - User namespace（ユーザーIDの分離）
  - UTS namespace（ホスト名の分離）
    - 主に「ホスト名」と「NISドメイン名」を分離・管理する機能です。  

####  PID namespace（プロセスIDの分離）
- Linuシステムは起動時に必ずプロセス１から起動
- これはルートプロセスで完全にシステムが起動するまでに他のすべてのプロセスをキックする
- PIDはユニークであり、２つのプロセスが同じPIDを持つことはできない。
- コンテナで子システムを作成する場合、それを独立したシステムであると考える必要がある
  -  PID1を持つルートプロセスを起点とした独自プロセス群を持つことになる
- すべてのプロセスが実際に同じホスト上で実行されているが、名前空間を使用して独自ののコンテナに分離されていることを示すもので、基盤となるDockerホストとコンテナがCPUうやメモリなどの同じリソースを共有してることがわかる。
- コンテナが使用できるCPUやメモリの量を制限する方法
  - cgroupsを使用して割り当てるハードウェアリソースを制限
  ``` bash
    # 50%以上ホストのリソースを占有しないようにする
    docker run --cpus=.5 ubuntu
    # 100MBにメモリを制限
    docker run --memory=100m ubuntu
  ```

## Docker Storage
### Docker file system
- Dockerをインストールすると、/var/lib/dockerにフォルダ構造が作成される。
- コンテナに関連するファイルはすべてここに保存される
- 具体的にどのよう保存されているかを理解したい
### Docker Layered Architecture
> [!IMPORTANT]
Dockerイメージは、Dockerfile内の各命令（例: FROM、RUN、COPYなど）によって形成される複数のレイヤーで構成されている。
これらのレイヤーは読み取り専用（Read-Only）として保存されるが、コンテナ実行時にはその上に書き込み可能なコンテナレイヤーが追加される。この構造により、複数コンテナで同じイメージレイヤーを共有でき、ディスク使用量を大幅に削減できる。
### Union File System
- Dockerは **Union File System（UnionFS）** を利用して、複数のレイヤーを一つのファイルシステムとして統合する。下位レイヤーが基礎（ベースイメージ）を形成し、上位レイヤーがそれを上書きまたは変更する。この合成結果がコンテナのファイルシステムとしてマウントされる。
### キャッシュと差分管理
Dockerのレイヤーは差分単位で構成され、変更があった部分のみ新たなレイヤーとして保存される。これにより、再ビルド時に変更のないレイヤーを再利用し、高速なビルドとストレージの節約が可能となる。また、同じベースレイヤーを用いる複数のイメージやコンテナ間でキャッシュを共有できるため、効率的なデプロイが実現される。
### 書き込み可能レイヤーの役割
コンテナが起動すると、イメージレイヤー（読み取り専用）の上に書き込み可能レイヤーが追加される。このレイヤーには、実行中に追加・変更・削除されたファイルのみ格納される。既存ファイルを変更する場合は、対象ファイルを上位レイヤーにコピーして変更を反映する。この方式により、他のコンテナには影響を与えず、それぞれが独立した状態で動作できる。
- メリット
  - ディスク効率の向上：共有レイヤーと差分保存により、重複を削減。
  - ビルド時間の短縮：キャッシュを利用した再利用が可能。
  - 安全性：コンテナ間でのファイル干渉を防止。

このように、Dockerレイヤーアーキテクチャは、効率性、再利用性、安全性を兼ねそろえた軽量仮想化の中核的仕組みである。

- イメージレイヤー
  -  docker fileのビルドが完了するとRead Onlyのレイヤーになる
  - このイメージをベースにしたコンテナの実行時に新しいビルドを開始することによってのみ、内容を変更することができる。
- コンテナレイヤー
  - docker runコマンドを実行すると、イメージレイヤーを基にコンテナを作成する。
  - イメージレイヤーの上に新しい書き込み可能なレイヤーを作成することができる。 
  - 書き込み可能なレイヤーは、アプリケーションによるログファイルなど、コンテナで作成されたデータを保存するために使用される。
  - このレイヤーはコンテナが稼働している間だけであり、コンテナがなくなると、このレイヤーとそこに保存されているすべての変更も破棄される。
  - コピーオンライトの仕組みにより、イメージレイヤーの元ファイルのコピーが書き込み可能レイヤーに作成され、元のイメージは変更されず、複数のコンテナでイメージレイヤーを共有でき、ディスク使用量を抑えつつ起動時間も短縮できる。
### ストレージのマウント
#### volume mount
- コンテナデータの永続化のため`/var/lib/volumes`ディレクトリ内に任意のファイルを作成する。
 ``` bash
    docker volume create <マウントするvolume名>
 ```
- コンテナ起動時に作成したファイルをマウント
``` bash
  #mysqlのコンテナ起動時
  docker run -v <作成したvolume名>:/var/lib/mysql mysql
```
#### bind mout
- dockerホスト上の任意の場所でディレクトリマウントすること
#### コマンドのオプションの違い
- `-v`は古い
- `--mount`を使用する方がいいみたい
   ``` bash
      docker run --mount type=bind,source=/data/mysql,target=/var/lib/mysql mysql
   ```
> [!IMPORTANT]
Dockerではストレージドライバ（例えばoverlay2, aufs, devicemapperなど）がコピーオンライトの実装を担っており、環境によって細かい挙動は異なります。一般に、読み込みは共有データから行い、書き込み初回時に該当部分だけコピーが発生する点は、OSや一般的なメモリ管理のコピーオンライトと同様です。
## Docker Network
- dockerはインストールすると自動的に３つのネットワークが構成される。
  - bridge
    - defaultでコンテナが接続されるネットワーク 
    - dockerがhost上に作成する内部ネットワーク
    - `172.17.0.0`系コンテナはこの内部IPを使用して相互にアクセスする
    - 外部からのアクセスには、コンテナポートをホストのポートにマッピングする。これによりDockerホストとDockerコンテナ間のネットワークが分離が除去される。
  - none
    - 外部や他のコンテナへのアクセスはなし
    - 隔離されたネットワークでコンテナが実行される
  - host
    - コンテナがホストのネットワークを使用するため、マッピングの必要がない
    - 同じホスト上で複数のコンテナが同一ポート使用することはできなくなる
- コンテナを他のネットワークと関連付けたい場合は、networkコマンドラインパラメータでネットワーク情報を指定する
``` bash
    docker run ubuntu --network=none
    docker run ubuntu --network=host
```
### ブリッジのカスタム
``` bash
   docker network create --driver brigde --subnet 182.18.0.0/16 <network-name>
```
### ネットワーク一覧
``` bash
   docker network ls
```
### ネットワーク情報の表示
``` bash
   docker inspect <container-name>
```
- Networksに設定が表示される
### webサーバーからdbコンテナ上のデータベースにアクセスする方法
- `mysql.connect()`を使用して直接内部IPを指定する方法
  - 非推奨
  - 再起動時に同じIPを使用することが保証されていない
- `mysql.connect()`を使用してコンテナ名で指定する方法
  - 推奨
  - 同一ホスト内のすべてのコンテナはコンテナ名で相互解決できる。
  - Dockerには内部DNSが内蔵されていて、 コンテナ名で解決できるらしい
### 内部DNS
- 常に`127.0.0.11`で稼働している。
### Network namspaces
- ホストのネットワーク内でコンテナネットワークを隔離している

> [!IMPORTANT]
コンテナごとに独立したネットワーク空間を作成し、ネットワークインターフェースやIPアドレス、ルーティングテーブルなどのネットワーク設定を分離するLinuxの機能です。これにより、ホストや他のコンテナとは別のネットワーク環境を持ち、同じポート番号を別々のコンテナで使うことが可能になります。また、コンテナ間はDockerの仮想ネットワークを通じて通信し、外部と通信するときはNATファイアウォールを経由します。
ネットワークの分離はセキュリティ面でも有効で、コンテナ同士が直接干渉できない隔離境界を提供します。Dockerはコンテナ作成時に専用のnetwork namespaceを作り、vethペアという仮想NICでホストのネットワークブリッジ（通常はdocker0）に接続します。これによりコンテナは独自のネットワークスタックで動作しつつ、ホストや他のコンテナとネットワーク通信できる状態になります。network namespaceはLinuxの名前空間の一種で、他にもマウント(namespace)、プロセスID(namespace)などと並んでリソースの分離に使われています。コンテナのnetwork namespaceはプロセスIDからも確認でき、ホストのネットワークスタックとは別個のものです.
## Docker on Windows
1. Docker on Windows using Docker ToolBox
- ToolBoxのインストールexeを実行するだけ
  - Oracle Virtualbox
  - Docker Engine
  - Docker Machine
  - Docker Compose
  - Kitematic GUI
- システム要件
  - OS : 64bit Windows7以上、システム上で仮想化が有効であること
- レガシーオプションです
2. Docker Desktop for Windows
- Hyper V上にlinuxとdockerをインストールする方法
- Windows server2016からWindows Containerを使用できるようになった
- コンテナタイプ 
  - Windows server
    - セキュリティ境界を向上し、バージョンや構成のことなるカーネルを共存されることを可能にした。
  - Hyper V isolation
    - 高度に最適化された仮想マシン内で実行され、コンテナと基盤となるホストの完全なカーネル分離が保証されている
- Base Image
  - Windows Server Core
  - Nano Server
  - サポート
    - Windows Server2016
    - Nano Server
    - Windows10 Professional and Enterprise(Hyper V isolated Containers) 
#### 同一ホスト上では共存できないので注意
## Docker on Mac
1. Docker on Mac using Docker Toolbox
- Windowsと同じ
2. Docker Desktop for Mac
- Hyper Kitを使用し仮想化する。
## Container Orchestration
- 利用者の増加などで負荷が増加した場合、コンテナの状態性能、健全性を監視し、必要に応じ状況を改善する必要がある。
- 大規模アプリケーションを何万ものコンテナでデプロイする場合、直接監視・操作するのは現実的なアプローチではない。
### コンテナオーケストレーションはソリューションです。
- 本番環境でコンテナのホスティングを支援すr宇ツールやスクリプトのセットで構成されるソリューションです。
- 通常複数のDockerホストで構成され、１つのホストに障害が発生しても、コンテナをホストすることができるようになっている。
- １つのコマンドで何百、何千ものインスタンスを簡単にデプロイできます。
``` bash
   docker service create --replicas=100 node.js
```
### Docker Swarm
- 複数のDockerホストをクラスタ化し、まるで1つの仮想的なDockerホストのように扱う仕組み。
- ユーザー増加でインスタンスを自動でスケールアウトできたり、逆にスケールダウンさせることもできる。
- 異なるホスト間のコンテナ間で高度なネットワークやユーザーリクエストのロードバランシングもサポートしている。
- ホスト間のストレージ共有や、クラスタ内の構成管理、セキュリティサポートも提供
### コンテナオーケストレーションのサービス
- Docker Swarm
  - 起動が簡単ですぐ使える 
- kubernetes from Google
  - 間違いなく一番人気
  - セットアップと起動が少し困難
  - デプロイメントをカスタマイズするための多くのオプションを提供
  - 多くの異なるベンダーをサポートしている
- MESOS from Apache
  - セットアップと起動が困難
  - 高度な機能をサポートしている

### 比較してみた(perprexity)

|項目 | Docker Swarm | Kubernetes | Mesos|
|-- | -- | -- | --|
開発元 | Docker Inc. | Google（現在はCloud Native Computing Foundation） | Apache Software Foundation
コンテナオーケストレーション | あり | あり | はい（ただしMesosはより汎用的な分散システム）
クラスタ管理 | シンプルで統合されたDockerエンジン | 複雑だが強力、多機能 | 汎用分散システム管理、コンテナ含む
学習コスト | 低め | 高め | 高め
ネットワークモデル | Dockerネットワークで比較的簡単 | 複雑で高度なCNIプラグイン対応 | 独自のネットワークポリシー設定が必要
ロードバランシング | 内蔵バランサー有り | Ingressコントローラやサービスで対応 | Mesos自体はロードバランス機能は限定的
自動スケーリング | サービス単位のスケール | 高度なオートスケーリング対応 | サードパーティツールと連携が必要
フォルトトレランス | マルチマネージャーによるフェイルオーバー | 高度なリカバリ機能を持つ | 強力な分散設計による高可用性
モジュール性 | シンプルな構成 | プラグインや拡張性が豊富 | モジュール式で多様なフレームワーク対応
サポートするコンテナ以外のワークロード | コンテナ中心 | コンテナ中心だがワークロードも拡張可 | コンテナ以外の一般的ワークロードも管理
操作・管理ツール | Docker CLI | kubectl、Dashboard等 | Marathonなどのフレームワークを利用
エコシステム | Docker中心のエコシステム | 非常に大きく活発 | 限定的、特定用途向け
導入のしやすさ | 簡単 | 複雑 | 複雑