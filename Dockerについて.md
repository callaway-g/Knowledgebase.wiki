# Dockerについての学習内容まとめ
## Docker Over View
## Docker Basic Command
## docker imageの全消し

``` bash
  docker image prune -a
```

>dockerコマンドの「docker image prune -a」の意味は以下の通りです。
　docker image prune は「使われていない（dangling）イメージ」を削除するコマンドです。danglingイメージとはタグがついていない中間イメージなどで、実際にどのコンテナからも参照されていないものを指します。
　-a オプションをつけることで、「現在使われていない全てのイメージ」を削除対象にします。タグが付いたイメージも含まれるため、より多くのイメージを削除します。ただし、動作中のコンテナで使われているイメージは削除されません。

### システム情報の表示
- docker info
``` bash
  docker info | more
```
### イメージのレイヤーヒストリー
```
 docker history <image-id>
```
### 実際のイメージのディスク使用量
```
 docker system df
 #イメージ別
 docker system df -v
```

## Tagについて
## Port Mapping & Port Publishing
## コンテナデータの永続化について
## Docker Compose
## 上のアプリをDocker Composeで書いてみる
### 最初にDocker composeをインストール
``` bash
  sudo apt update -y
  sudo apt install docker-compose
  user01@docker-test:~$ docker-compose version
  docker-compose version 1.29.2, build unknown
  docker-py version: 5.0.3
  CPython version: 3.10.12
  OpenSSL version: OpenSSL 3.0.2 15 Mar 2022
```

### composeファイルの作成
``` bash
redis:
  image: redis
db:
  image: postgres:15-alpine
  environment:
    - POSTGRES_HOST_AUTH_METHOD=trust
vote:
  image: voting-app
  ports:
    - 5000:80
  links:
    - redis
worker:
  image: worker-app
  links:
    - redis
    - db
result:
  image: result-app
  ports:
    - 5001:80
  links:
    - db
```

### 実行

``` bash
user01@docker-test:~$ docker-compose up
Starting user01_redis_1 ... done
Starting user01_db_1    ... done
Starting user01_vote_1   ... done
Starting user01_worker_1 ... done
Starting user01_result_1 ... done
Attaching to user01_redis_1, user01_db_1, user01_vote_1, user01_worker_1, user01_result_1
db_1      | 
db_1      | PostgreSQL Database directory appears to contain a database; Skipping initialization
db_1      | 
redis_1   | Starting Redis Server
db_1      | 2025-10-14 06:31:46.229 UTC [1] LOG:  starting PostgreSQL 15.14 on x86_64-pc-linux-musl, compiled by gcc (Alpine 14.2.0) 14.2.0, 64-bit
db_1      | 2025-10-14 06:31:46.229 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
db_1      | 2025-10-14 06:31:46.229 UTC [1] LOG:  listening on IPv6 address "::", port 5432
redis_1   | 1:C 14 Oct 2025 06:31:46.203 # WARNING Memory overcommit must be enabled! Without it, a background save or replication may fail under low memory condition. Being disabled, it can also cause failures without low memory condition, see https://github.com/jemalloc/jemalloc/issues/1328. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
db_1      | 2025-10-14 06:31:46.230 UTC [1] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
vote_1    | [2025-10-14 06:31:46 +0000] [1] [INFO] Starting gunicorn 23.0.0
db_1      | 2025-10-14 06:31:46.232 UTC [28] LOG:  database system was shut down at 2025-10-14 06:30:39 UTC
redis_1   | 1:C 14 Oct 2025 06:31:46.205 * oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
redis_1   | 1:C 14 Oct 2025 06:31:46.205 * Redis version=8.2.2, bits=64, commit=00000000, modified=1, pid=1, just started
redis_1   | 1:C 14 Oct 2025 06:31:46.205 * Configuration loaded
redis_1   | 1:M 14 Oct 2025 06:31:46.205 * monotonic clock: POSIX clock_gettime
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * Running mode=standalone, port=6379.
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> RedisBloom version 8.2.3 (Git=unknown)
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> Registering configuration options: [
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ bf-error-rate       :      0.01 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ bf-initial-size     :       100 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ bf-expansion-factor :         2 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ cf-bucket-size      :         2 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ cf-initial-size     :      1024 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ cf-max-iterations   :        20 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ cf-expansion-factor :         1 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> 	{ cf-max-expansions   :        32 }
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * <bf> ]
redis_1   | 1:M 14 Oct 2025 06:31:46.206 * Module 'bf' loaded from /usr/local/lib/redis/modules//redisbloom.so
redis_1   | 1:M 14 Oct 2025 06:31:46.212 * <search> Redis version found by RedisSearch : 8.2.2 - oss
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> RediSearch version 8.2.5 (Git=222ad3b)
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Low level api version 1 initialized successfully
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> gc: ON, prefix min length: 2, min word length to stem: 4, prefix max expansions: 200, query timeout (ms): 500, timeout policy: return, cursor read size: 1000, cursor max idle (ms): 300000, max doctable size: 1000000, max number of search results:  1000000, 
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Initialized thread pools!
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Disabled workers threadpool of size 0
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Subscribe to config changes
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Enabled role change notification
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Cluster configuration: AUTO partitions, type: 0, coordinator timeout: 0ms
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * <search> Register write commands
redis_1   | 1:M 14 Oct 2025 06:31:46.213 * Module 'search' loaded from /usr/local/lib/redis/modules//redisearch.so
db_1      | 2025-10-14 06:31:46.247 UTC [1] LOG:  database system is ready to accept connections
vote_1    | [2025-10-14 06:31:46 +0000] [1] [INFO] Listening at: http://0.0.0.0:80 (1)
vote_1    | [2025-10-14 06:31:46 +0000] [1] [INFO] Using worker: sync
vote_1    | [2025-10-14 06:31:46 +0000] [7] [INFO] Booting worker with pid: 7
vote_1    | [2025-10-14 06:31:46 +0000] [8] [INFO] Booting worker with pid: 8
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> RedisTimeSeries version 80200, git_sha=1439d4a439ca9c063e6ef124a510abff09a5d493
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> Redis version found by RedisTimeSeries : 8.2.2 - oss
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> Registering configuration options: [
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-compaction-policy   :              }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-num-threads         :            3 }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-retention-policy    :            0 }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-duplicate-policy    :        block }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-chunk-size-bytes    :         4096 }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-encoding            :   compressed }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-ignore-max-time-diff:            0 }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> 	{ ts-ignore-max-val-diff :     0.000000 }
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> ]
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> Detected redis oss
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <timeseries> Enabled diskless replication
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * Module 'timeseries' loaded from /usr/local/lib/redis/modules//redistimeseries.so
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Created new data type 'ReJSON-RL'
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> version: 80201 git sha: unknown branch: unknown
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Exported RedisJSON_V1 API
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Exported RedisJSON_V2 API
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Exported RedisJSON_V3 API
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Exported RedisJSON_V4 API
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Exported RedisJSON_V5 API
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Enabled diskless replication
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <ReJSON> Initialized shared string cache, thread safe: false.
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * Module 'ReJSON' loaded from /usr/local/lib/redis/modules//rejson.so
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <search> Acquired RedisJSON_V5 API
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * Server initialized
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <search> Loading event starts
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <search> Enabled workers threadpool of size 4
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * Loading RDB produced by version 8.2.2
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * RDB age 67 seconds
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * RDB memory usage when created 1.16 Mb
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * Done loading RDB, keys loaded: 0, keys expired: 0.
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <search> Disabled workers threadpool of size 4
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * <search> Loading event ends
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * DB loaded from disk: 0.000 seconds
redis_1   | 1:M 14 Oct 2025 06:31:46.216 * Ready to accept connections tcp
vote_1    | [2025-10-14 06:31:46 +0000] [9] [INFO] Booting worker with pid: 9
vote_1    | [2025-10-14 06:31:46 +0000] [10] [INFO] Booting worker with pid: 10
result_1  | Tue, 14 Oct 2025 06:31:46 GMT body-parser deprecated undefined extended: provide extended option at server.js:67:17
result_1  | App running on port 80
result_1  | Connected to db
worker_1  | Connected to db
worker_1  | Found redis at 172.17.0.2
worker_1  | Connecting to redis
```

### 簡単
## composeファイルのバージョンを変更
### 最新のバージョン３にする
- versionの定義
- servicesの記述
- イメージ名を自動で認識できるのでlinksを削除できる
``` bash
version: "3"
services:
  redis:
    image: redis
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_HOST_AUTH_METHOD=trust
  vote:
    image: voting-app
    ports:
      - 5000:80
  worker:
    image: worker-app
  result:
    image: result-app
    ports:
      - 5001:80
```
#### 簡単になる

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