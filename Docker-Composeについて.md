## Docker compose
- YAMLファイルを書いていくのでなれることが大事
- 複数のイメージを使用する複雑なコンテナを準備する場合はDocker Composeを使用するべき
- Docker composeのyamlに定義して`docker-compose up`をするだけでアプリケーションスタック全体を呼び出せる
- すべての変更がDecker composeのconfigファイルに保存される。すべてのコンテナが１つのDockerホストで実行される場合のみ適用

### sample
- こっちがdocker composeバージョン１
``` yaml
redis:
  image: redis
db:
  image: postgres:9.4
vote:
  image: voting-app
  ports:
     - 5000:80
  links:
    - redis
```
- こっちはバージョン２
``` yaml
version: 2
services:
  redis:
    image: redis
  db:
    image: postgres:9.4
  vote:
    image: voting-app
    ports:
      - 5000:80
  depends on:
     - redis
```
#### バージョン１はネットワークでアタッチメントをポストできる
- すべてのコンテナはデフォルトでブリッジネットワーク
- コンテナ間の通信を可能にするために`links`を使用する
#### バージョン２ではDecker composeが自動的にアプリケーション専用のブリッジネットワークを作成
- すべてのコンテナを新しいブリッジネットワークにアタッチする。
- すべてのコンテナは互いのサービス名を使用して通信できる
- 基本的にバージョン２では`links`を使用する必要がない
#### バージョン２にはdepends on 機能がある
- すべてのアプリケーションが特定のイメージに依存する場合
- その特定のイメージを先に起動する必要がある
- その場合に`depends on:`で特定のイメージを指定して、そのイメージに依存していることをわかるようにできる

### 最新はバージョン３
``` yaml
version: 3
services:
  redis:
    image: redis
  db:
    image: postgres:9.4
  vote:
    image: voting-app
    ports:
      - 5000:80
```

### ネットワーク
- ユーザ生成トラフィックと内部トラフィックの分離
- ユーザートラフィック専用のフロントエンドネットワークとアプリトラフィック専用のバックエンドネットワークを構築
``` yaml
version: 3
services:
  redis:
    image: redis
    networks:
      - back-end
  db:
    image: postgres:9.4
    networks:
      - back-end
  vote:
    image: voting-app
    networks:
      - front-end
      -  back-end
  result:
    image: result
    networks:
      - front-end
      -  back-end
networks:
  front-end:
  back-end:
```
## 投票アプリを作成してみる

- <img width="860" height="800" alt="Image" src="https://github.com/user-attachments/assets/463415d3-17ae-4230-b852-977f832c368c" />

- redisとpostgresはdocker hubにある
- voteとworkerとresultはimageを作らなければならない

### sampleがgithubにあるのでgitから使用するソースコードをclone
- https://github.com/dockersamples/example-voting-app
``` bash
git clone https://github.com/dockersamples/example-voting-app
```
### voteのimageファイルの作成
- voteディレクトリに移動し、Dockerfileを見てみる
``` bash
user01@docker-test:~$ cd example-voting-app/
user01@docker-test:~/example-voting-app$ cd vote/
user01@docker-test:~/example-voting-app/vote$ cat Dockerfile 
# base defines a base stage that uses the official python runtime base image
FROM python:3.11-slim AS base

# Add curl for healthcheck
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

# Set the application directory
WORKDIR /usr/local/app

# Install our requirements.txt
COPY requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# dev defines a stage for development, where it'll watch for filesystem changes
FROM base AS dev
RUN pip install watchdog
ENV FLASK_ENV=development
CMD ["python", "app.py"]

# final defines the stage that will bundle the application for production
FROM base AS final

# Copy our code from the current folder to the working directory inside the container
COPY . .

# Make port 80 available for links and/or publish
EXPOSE 80

# Define our command to be run when launching the container
CMD ["gunicorn", "app:app", "-b", "0.0.0.0:80", "--log-file", "-", "--access-logfile", "-", "--workers", "4", "--keep-alive", "0"]
```
### voting-appという名前でbuildする
``` bash
user01@docker-test:~/example-voting-app/vote$ docker build . -t voting-app
[+] Building 17.5s (11/11) FINISHED                                                                                                                                                         docker:default
 => [internal] load build definition from Dockerfile                                                                                                                                                  0.0s
 => => transferring dockerfile: 1.08kB                                                                                                                                                                0.0s
 => [internal] load metadata for docker.io/library/python:3.11-slim                                                                                                                                   3.6s
 => [internal] load .dockerignore                                                                                                                                                                     0.0s
 => => transferring context: 2B                                                                                                                                                                       0.0s
 => [base 1/5] FROM docker.io/library/python:3.11-slim@sha256:9bffe4353b925a1656688797ebc68f9c525e79b1d377a764d232182a519eeec4                                                                        5.7s
 => => resolve docker.io/library/python:3.11-slim@sha256:9bffe4353b925a1656688797ebc68f9c525e79b1d377a764d232182a519eeec4                                                                             0.0s
 => => sha256:44350d10c02e7ab437e3fe5a05e3405115ece5972b2b9f7cd0d68d23c72d5833 1.29MB / 1.29MB                                                                                                        1.1s
 => => sha256:4dc2c3222cdbf7b5e9d5c68653d42c7289ddf2bfaa17b12c961014755b7d04dd 14.64MB / 14.64MB                                                                                                      1.6s
 => => sha256:9bffe4353b925a1656688797ebc68f9c525e79b1d377a764d232182a519eeec4 10.37kB / 10.37kB                                                                                                      0.0s
 => => sha256:70f7abeaf1577b30229dd1d7784d6c053a29104a56bb353fe23217ad6f0fabc3 1.75kB / 1.75kB                                                                                                        0.0s
 => => sha256:bf02a2b853727373d9065ccd2cc7d40df56d6f1b8256ae5f3612a34caae3c5be 5.38kB / 5.38kB                                                                                                        0.0s
 => => sha256:8c7716127147648c1751940b9709b6325f2256290d3201662eca2701cadb2cdf 29.78MB / 29.78MB                                                                                                      1.2s
 => => sha256:b25238518c0cca0928b2117b90cee455c3fbdb7d605f92131e5cc92fbfb5b468 249B / 249B                                                                                                            1.5s
 => => extracting sha256:8c7716127147648c1751940b9709b6325f2256290d3201662eca2701cadb2cdf                                                                                                             2.4s
 => => extracting sha256:44350d10c02e7ab437e3fe5a05e3405115ece5972b2b9f7cd0d68d23c72d5833                                                                                                             0.2s
 => => extracting sha256:4dc2c3222cdbf7b5e9d5c68653d42c7289ddf2bfaa17b12c961014755b7d04dd                                                                                                             1.5s
 => => extracting sha256:b25238518c0cca0928b2117b90cee455c3fbdb7d605f92131e5cc92fbfb5b468                                                                                                             0.0s
 => [internal] load build context                                                                                                                                                                     0.0s
 => => transferring context: 6.45kB                                                                                                                                                                   0.0s
 => [base 2/5] RUN apt-get update &&     apt-get install -y --no-install-recommends curl &&     rm -rf /var/lib/apt/lists/*                                                                           5.0s
 => [base 3/5] WORKDIR /usr/local/app                                                                                                                                                                 0.0s 
 => [base 4/5] COPY requirements.txt ./requirements.txt                                                                                                                                               0.0s 
 => [base 5/5] RUN pip install --no-cache-dir -r requirements.txt                                                                                                                                     2.7s 
 => [final 1/1] COPY . .                                                                                                                                                                              0.1s 
 => exporting to image                                                                                                                                                                                0.3s 
 => => exporting layers                                                                                                                                                                               0.3s 
 => => writing image sha256:b98b6edd50011a0ac78b26bc07643dfdafd1a8df1d84105ecd5eaabad581a9fe                                                                                                          0.0s 
 => => naming to docker.io/library/voting-app  

user01@docker-test:~/example-voting-app/vote$ docker images
REPOSITORY    TAG       IMAGE ID       CREATED              SIZE
voting-app    latest    b98b6edd5001   About a minute ago   158MB
```
### 動かして確認
``` bash
docker run -p 5000:80 voting-app
[2025-10-09 12:44:20 +0000] [1] [INFO] Starting gunicorn 23.0.0
[2025-10-09 12:44:20 +0000] [1] [INFO] Listening at: http://0.0.0.0:80 (1)
[2025-10-09 12:44:20 +0000] [1] [INFO] Using worker: sync
[2025-10-09 12:44:20 +0000] [7] [INFO] Booting worker with pid: 7
[2025-10-09 12:44:20 +0000] [8] [INFO] Booting worker with pid: 8
[2025-10-09 12:44:20 +0000] [9] [INFO] Booting worker with pid: 9
[2025-10-09 12:44:20 +0000] [10] [INFO] Booting worker with pid: 10

192.168.87.132 - - [09/Oct/2025:12:46:37 +0000] "GET / HTTP/1.1" 200 1285 "-" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:143.0) Gecko/20100101 Firefox/143.0"
192.168.87.132 - - [09/Oct/2025:12:46:37 +0000] "GET /static/stylesheets/style.css HTTP/1.1" 200 0 "http://192.168.87.132:5000/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:143.0) Gecko/20100101 Firefox/143.0"
192.168.87.132 - - [09/Oct/2025:12:46:37 +0000] "GET /favicon.ico HTTP/1.1" 404 207 "http://192.168.87.132:5000/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:143.0) Gecko/20100101 Firefox/143.0"
[2025-10-09 12:47:08 +0000] [1] [INFO] Handling signal: winch
```
- <img width="1142" height="747" alt="Image" src="https://github.com/user-attachments/assets/14e29f26-9b9e-4c66-801e-19bce34d7c6c" />

- このままでは動かないので１回止める

### redisを動かす(-dをつける)
``` bash
user01@docker-test:~/example-voting-app/vote$ docker run -d --name=redis redis
058571237c3965a13619410ac0355af728fd2cbb7b57af34eb7eaaf7f9d12c7f
user01@docker-test:~/example-voting-app/vote$ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS      NAMES
058571237c39   redis     "docker-entrypoint.s…"   7 seconds ago   Up 6 seconds   6379/tcp   redis
```
### 再度voting-appを起動(redisをリンクさせる)
``` bash
docker run -p 5000:80 --link redis:redis voting-app
[2025-10-09 12:56:28 +0000] [1] [INFO] Starting gunicorn 23.0.0
[2025-10-09 12:56:28 +0000] [1] [INFO] Listening at: http://0.0.0.0:80 (1)
[2025-10-09 12:56:28 +0000] [1] [INFO] Using worker: sync
[2025-10-09 12:56:28 +0000] [8] [INFO] Booting worker with pid: 8
[2025-10-09 12:56:28 +0000] [9] [INFO] Booting worker with pid: 9
[2025-10-09 12:56:29 +0000] [10] [INFO] Booting worker with pid: 10
[2025-10-09 12:56:29 +0000] [11] [INFO] Booting worker with pid: 11
```
### 次はworkerに行きたいけど、workerはpostgresが存在しないと動かない
- postgresを実行する。必要なバージョンはcomposeファイルを確認
``` bash
user01@docker-test:~/example-voting-app/vote$ docker run --name=db postgres:15-alpine
Unable to find image 'postgres:15-alpine' locally
15-alpine: Pulling from library/postgres
2d35ebdb57d9: Pull complete 
cad436dd248c: Pull complete 
2ea3ebf7d306: Pull complete 
84a991b0a3f7: Pull complete 
3945a9548b2f: Pull complete 
a623f40cda43: Pull complete 
c60bbb65edfc: Pull complete 
76774548c03c: Pull complete 
b1b6b375f3c3: Pull complete 
6cd0b72d8da2: Pull complete 
6986ebe18735: Pull complete 
Digest: sha256:a7adf8c3e57aa26b15941497eaf98065f5930e2db6df8f7dc7dd61aee44347cb
Status: Downloaded newer image for postgres:15-alpine
Error: Database is uninitialized and superuser password is not specified.
       You must specify POSTGRES_PASSWORD to a non-empty value for the
       superuser. For example, "-e POSTGRES_PASSWORD=password" on "docker run".

       You may also use "POSTGRES_HOST_AUTH_METHOD=trust" to allow all
       connections without a password. This is *not* recommended.

       See PostgreSQL documentation about "trust":
       https://www.postgresql.org/docs/current/auth-trust.html
```
- passwordつけろって言われたので、一度作成されたコンテナを消して再度実行
``` bash
user01@docker-test:~/example-voting-app/vote$ docker rm d1324bdf1523
d1324bdf1523
user01@docker-test:~/example-voting-app/vote$ docker run -d -e POSTGRES_PASSWORD=password --name=db postgres:15-alpine
1724692ed9de2188e292aebade374a554525eae84a432f9d7cdd1081aad57bc0
user01@docker-test:~/example-voting-app/vote$ docker ps -a
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS                      PORTS                                     NAMES
1724692ed9de   postgres:15-alpine   "docker-entrypoint.s…"   9 seconds ago    Up 9 seconds                5432/tcp                                  db
a7e20adeedc3   voting-app           "gunicorn app:app -b…"   9 minutes ago    Up 9 minutes                0.0.0.0:5000->80/tcp, [::]:5000->80/tcp   fervent_sinoussi
058571237c39   redis                "docker-entrypoint.s…"   14 minutes ago   Up 14 minutes               6379/tcp                                  redis
```
### workerが動かせるようになったのでディレクトリ移動してworkerをbuild
``` bash
user01@docker-test:~/example-voting-app/worker$ docker build . -t worker-app
[+] Building 30.4s (16/16) FINISHED                                                                                                                                                         docker:default
 => [internal] load build definition from Dockerfile                                                                                                                                                  0.0s
 => => transferring dockerfile: 1.10kB                                                                                                                                                                0.0s
 => [internal] load metadata for mcr.microsoft.com/dotnet/runtime:7.0                                                                                                                                 0.8s
 => [internal] load metadata for mcr.microsoft.com/dotnet/sdk:7.0                                                                                                                                     0.5s
 => [internal] load .dockerignore                                                                                                                                                                     0.0s
 => => transferring context: 2B                                                                                                                                                                       0.0s
 => [build 1/7] FROM mcr.microsoft.com/dotnet/sdk:7.0@sha256:d32bd65cf5843f413e81f5d917057c82da99737cb1637e905a1a4bc2e7ec6c8d                                                                        19.1s
 => => resolve mcr.microsoft.com/dotnet/sdk:7.0@sha256:d32bd65cf5843f413e81f5d917057c82da99737cb1637e905a1a4bc2e7ec6c8d                                                                               0.0s
 => => sha256:d32bd65cf5843f413e81f5d917057c82da99737cb1637e905a1a4bc2e7ec6c8d 1.79kB / 1.79kB                                                                                                        0.0s
 => => sha256:ea4f5eec20952a885a89566fc35cf3295b3228375b715a0f1af9e5a3c0c2eebf 5.29kB / 5.29kB                                                                                                        0.0s
 => => sha256:728328ac3bde9b85225b1f0d60f5c149f5635a191f5d8eaeeb00e095d36ef9fd 31.43MB / 31.43MB                                                                                                      1.6s
 => => sha256:82bb7a80de578404d92b5ae5e67f3de90eab30027694d2609be35ad25b09e3bc 14.97MB / 14.97MB                                                                                                      1.1s
 => => sha256:534ba947de6ac79fd6168f4a93847954b23bab2782700bbfff7f31e61a03e8d4 32.46MB / 32.46MB                                                                                                      1.4s
 => => sha256:a291948a5e5ceb50e3eaa75cb1e6377660146b385e475938d6855e220afaaeed 2.01kB / 2.01kB                                                                                                        0.0s
 => => sha256:f1b39e168c1c776458e172f157167607b9fd3cc550af8e6ff0a7dd363c1e64ea 153B / 153B                                                                                                            1.3s
 => => sha256:f194078e85f8008c084163778aaf266434f7182e0d4f783646f41b388c88a13a 10.12MB / 10.12MB                                                                                                      1.8s
 => => sha256:22689bb63f95af71c8c0079742ff0afa570fa6cfc30ecfa7873976890829a24d 25.37MB / 25.37MB                                                                                                      2.9s
 => => extracting sha256:728328ac3bde9b85225b1f0d60f5c149f5635a191f5d8eaeeb00e095d36ef9fd                                                                                                             4.1s
 => => sha256:5e263829ce76bc29ff631384bd5e93356d28625461ca507fadc46ec4ac549fb4 180.57MB / 180.57MB                                                                                                   29.5s
 => => sha256:c549dbd140e5a09bcc7e4b1da89ed4b96a0340a730303fbe2e903d46cf06456e 13.99MB / 13.99MB                                                                                                      2.4s
 => => extracting sha256:82bb7a80de578404d92b5ae5e67f3de90eab30027694d2609be35ad25b09e3bc                                                                                                             0.8s
 => => extracting sha256:534ba947de6ac79fd6168f4a93847954b23bab2782700bbfff7f31e61a03e8d4                                                                                                             1.3s
 => => extracting sha256:f1b39e168c1c776458e172f157167607b9fd3cc550af8e6ff0a7dd363c1e64ea                                                                                                             0.0s
 => => extracting sha256:f194078e85f8008c084163778aaf266434f7182e0d4f783646f41b388c88a13a                                                                                                             0.4s
 => => extracting sha256:22689bb63f95af71c8c0079742ff0afa570fa6cfc30ecfa7873976890829a24d                                                                                                             1.8s
 => => extracting sha256:5e263829ce76bc29ff631384bd5e93356d28625461ca507fadc46ec4ac549fb4                                                                                                             7.8s
 => => extracting sha256:c549dbd140e5a09bcc7e4b1da89ed4b96a0340a730303fbe2e903d46cf06456e                                                                                                             0.8s
 => [stage-1 1/3] FROM mcr.microsoft.com/dotnet/runtime:7.0@sha256:8cd26108e7a329458e5b84342816ae39b2b38bd041cfdc0b79b8cf1c0e0d376f                                                                   8.1s
 => => resolve mcr.microsoft.com/dotnet/runtime:7.0@sha256:8cd26108e7a329458e5b84342816ae39b2b38bd041cfdc0b79b8cf1c0e0d376f                                                                           0.0s
 => => sha256:8cd26108e7a329458e5b84342816ae39b2b38bd041cfdc0b79b8cf1c0e0d376f 1.79kB / 1.79kB                                                                                                        0.0s
 => => sha256:0908582d94f04fc7923e388bc582aa6fa1040f3b4df9674a73f842000db5ebeb 1.16kB / 1.16kB                                                                                                        0.0s
 => => sha256:c95462acfb2e5a40ed2ae787ab293a230d7fdc362cfc87ce89c7a9a2440d11d5 1.91kB / 1.91kB                                                                                                        0.0s
 => => sha256:728328ac3bde9b85225b1f0d60f5c149f5635a191f5d8eaeeb00e095d36ef9fd 31.43MB / 31.43MB                                                                                                      1.5s
 => => sha256:82bb7a80de578404d92b5ae5e67f3de90eab30027694d2609be35ad25b09e3bc 14.97MB / 14.97MB                                                                                                      1.1s
 => => sha256:534ba947de6ac79fd6168f4a93847954b23bab2782700bbfff7f31e61a03e8d4 32.46MB / 32.46MB                                                                                                      1.3s
 => => sha256:f1b39e168c1c776458e172f157167607b9fd3cc550af8e6ff0a7dd363c1e64ea 153B / 153B                                                                                                            1.2s
 => => extracting sha256:728328ac3bde9b85225b1f0d60f5c149f5635a191f5d8eaeeb00e095d36ef9fd                                                                                                            28.0s
 => => extracting sha256:82bb7a80de578404d92b5ae5e67f3de90eab30027694d2609be35ad25b09e3bc                                                                                                            23.8s
 => => extracting sha256:534ba947de6ac79fd6168f4a93847954b23bab2782700bbfff7f31e61a03e8d4                                                                                                            22.9s
 => [internal] load build context                                                                                                                                                                     0.0s
 => => transferring context: 7.13kB                                                                                                                                                                   0.0s
 => [stage-1 2/3] WORKDIR /app                                                                                                                                                                        0.1s
 => [build 2/7] RUN echo "I am running on linux/amd64, building for linux/amd64"                                                                                                                      0.7s
 => [build 3/7] WORKDIR /source                                                                                                                                                                       0.0s
 => [build 4/7] COPY *.csproj .                                                                                                                                                                       0.0s
 => [build 5/7] RUN dotnet restore -a amd64                                                                                                                                                           5.4s
 => [build 6/7] COPY . .                                                                                                                                                                              0.1s
 => [build 7/7] RUN dotnet publish -c release -o /app -a amd64 --self-contained false --no-restore                                                                                                    3.7s
 => [stage-1 3/3] COPY --from=build /app .                                                                                                                                                            0.0s
 => exporting to image                                                                                                                                                                                0.0s
 => => exporting layers                                                                                                                                                                               0.0s
 => => writing image sha256:19cfdf842b44d62059c7feeca71955de17a036c8e3e9f6b7cdf2fc0b157e6428                                                                                                          0.0s
 => => naming to docker.io/library/worker-app 
```
### 動かしてみる
``` bash
user01@docker-test:~/example-voting-app/worker$ docker run --link redis:redis --link db:db worker-app
Waiting for db
Waiting for db
Waiting for db
Waiting for db
Waiting for db
Waiting for db
Waiting for db
Waiting for db
Waiting for db
Waiting for db
```
- ダメっぽい、多分postgresのパスワード認証が問題
- 非推奨だけどtrust認証でpostgres起動
``` bash
user01@docker-test:~/example-voting-app/worker$ docker run -d -e POSTGRES_HOST_AUTH_METHOD=trust --name=db postgres:15-alpine
a8c0c5b82e8c40f3c37dc3327f3b05a3d4046886e2a592a1824e4c3e506d43b6
user01@docker-test:~/example-voting-app/worker$ docker run --link redis:redis --link db:db worker-app
Connected to db
Connecting to redis
Found redis at 172.17.0.2
Processing vote for 'a' by '919519e4013ffa7'
Processing vote for 'a' by '919519e4013ffa7'
Processing vote for 'b' by '919519e4013ffa7'
Processing vote for 'a' by '919519e4013ffa7'
Processing vote for 'b' by '919519e4013ffa7'
POSTGRES_HOST_AUTH_METHOD=trust
```
- 動いた。正解
- コンテナが４つ動いてる
``` bash
user01@docker-test:~/example-voting-app/worker$ docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS          PORTS                                     NAMES
7de85344949e   worker-app           "dotnet Worker.dll"      4 minutes ago    Up 4 minutes                                              gifted_herschel
a8c0c5b82e8c   postgres:15-alpine   "docker-entrypoint.s…"   4 minutes ago    Up 4 minutes    5432/tcp                                  db
a7e20adeedc3   voting-app           "gunicorn app:app -b…"   22 minutes ago   Up 22 minutes   0.0.0.0:5000->80/tcp, [::]:5000->80/tcp   fervent_sinoussi
058571237c39   redis                "docker-entrypoint.s…"   26 minutes ago   Up 26 minutes   6379/tcp                                  redis
```
### 結果確認用のnodejsのアプリをbuild
- postgresを連携させる必要がある
``` bash
user01@docker-test:~/example-voting-app/worker$ cd ../result/
user01@docker-test:~/example-voting-app/result$ ls
docker-compose.test.yml  Dockerfile  package.json  package-lock.json  server.js  tests  views
user01@docker-test:~/example-voting-app/result$ cat Dockerfile 
FROM node:18-slim

# add curl for healthcheck
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl tini && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /usr/local/app

# have nodemon available for local dev use (file watching)
RUN npm install -g nodemon

COPY package*.json ./

RUN npm ci && \
 npm cache clean --force && \
 mv /usr/local/app/node_modules /node_modules

COPY . .

ENV PORT=80
EXPOSE 80

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "server.js"]

user01@docker-test:~/example-voting-app/result$ docker build . -t result-app
[+] Building 26.8s (12/12) FINISHED                                                                                                                                                         docker:default
 => [internal] load build definition from Dockerfile                                                                                                                                                  0.0s
 => => transferring dockerfile: 525B                                                                                                                                                                  0.0s
 => [internal] load metadata for docker.io/library/node:18-slim                                                                                                                                       4.2s
 => [internal] load .dockerignore                                                                                                                                                                     0.0s
 => => transferring context: 54B                                                                                                                                                                      0.0s
 => [1/7] FROM docker.io/library/node:18-slim@sha256:f9ab18e354e6855ae56ef2b290dd225c1e51a564f87584b9bd21dd651838830e                                                                                 9.5s
 => => resolve docker.io/library/node:18-slim@sha256:f9ab18e354e6855ae56ef2b290dd225c1e51a564f87584b9bd21dd651838830e                                                                                 0.0s
 => => sha256:101e0128c8ea90af6e5eba2abbae8486503c6383c35cb30e2c60842a5a288479 6.54kB / 6.54kB                                                                                                        0.0s
 => => sha256:61320b01ae5e0798393ef25f2dc72faf43703e60ba089b07d7170acbabbf8f62 28.23MB / 28.23MB                                                                                                      3.5s
 => => sha256:b98d3ae1ab80d768fc7be41c07c4757d205cc33d2d26261b8273defb45455315 3.31kB / 3.31kB                                                                                                        1.0s
 => => sha256:b1831021e35a69864dfc4c89eab9ab1232cf3508c787b082c55ee386c5c8527d 38.25MB / 38.25MB                                                                                                      4.2s
 => => sha256:f9ab18e354e6855ae56ef2b290dd225c1e51a564f87584b9bd21dd651838830e 6.49kB / 6.49kB                                                                                                        0.0s
 => => sha256:fc3faf127a182135fd956e68d570b1932a758f8008866d8dd6e131cf89de9605 1.93kB / 1.93kB                                                                                                        0.0s
 => => sha256:c768ab8cba73bb84835e67ed974c93e3e0e3ce1f67a73802422d66021fc9a07a 1.71MB / 1.71MB                                                                                                        1.7s
 => => sha256:8c994cf49dd19aec88c96926e1a13b36a8f3e159942a5a2d0a9e2dc3e9e6c3dc 448B / 448B                                                                                                            2.2s
 => => extracting sha256:61320b01ae5e0798393ef25f2dc72faf43703e60ba089b07d7170acbabbf8f62                                                                                                             2.8s
 => => extracting sha256:b98d3ae1ab80d768fc7be41c07c4757d205cc33d2d26261b8273defb45455315                                                                                                             0.0s
 => => extracting sha256:b1831021e35a69864dfc4c89eab9ab1232cf3508c787b082c55ee386c5c8527d                                                                                                             2.7s
 => => extracting sha256:c768ab8cba73bb84835e67ed974c93e3e0e3ce1f67a73802422d66021fc9a07a                                                                                                             0.1s
 => => extracting sha256:8c994cf49dd19aec88c96926e1a13b36a8f3e159942a5a2d0a9e2dc3e9e6c3dc                                                                                                             0.0s
 => [internal] load build context                                                                                                                                                                     0.1s
 => => transferring context: 278.98kB                                                                                                                                                                 0.0s
 => [2/7] RUN apt-get update &&     apt-get install -y --no-install-recommends curl tini &&     rm -rf /var/lib/apt/lists/*                                                                           4.1s
 => [3/7] WORKDIR /usr/local/app                                                                                                                                                                      0.0s 
 => [4/7] RUN npm install -g nodemon                                                                                                                                                                  5.0s 
 => [5/7] COPY package*.json ./                                                                                                                                                                       0.1s 
 => [6/7] RUN npm ci &&  npm cache clean --force &&  mv /usr/local/app/node_modules /node_modules                                                                                                     3.4s 
 => [7/7] COPY . .                                                                                                                                                                                    0.1s 
 => exporting to image                                                                                                                                                                                0.4s 
 => => exporting layers                                                                                                                                                                               0.4s 
 => => writing image sha256:4d4edbd50ec29f0c9c9117aca2841ba51a04a35e7d2cb8890e73a1d5ffb1aa53                                                                                                          0.0s 
 => => naming to docker.io/library/result-app                                                                                                                                                         0.0s 
```
### 確認
``` bash
user01@docker-test:~/example-voting-app/result$ docker images
REPOSITORY    TAG         IMAGE ID       CREATED          SIZE
result-app    latest      4d4edbd50ec2   45 seconds ago   219MB
worker-app    latest      19cfdf842b44   12 minutes ago   194MB
voting-app    latest      b98b6edd5001   42 minutes ago   158MB
```
### コンテナ起動
- dbとlink、portは5001にマッピング
``` bash
user01@docker-test:~/example-voting-app/result$ docker run -p 5001:80 --link db:db result-app
Thu, 09 Oct 2025 13:24:38 GMT body-parser deprecated undefined extended: provide extended option at server.js:67:17
App running on port 80
Connected to db
```
### ブラウザで確認
- <img width="1130" height="746" alt="Image" src="https://github.com/user-attachments/assets/07221d65-4a10-40ab-969d-de15e04416ca" />

### 完成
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