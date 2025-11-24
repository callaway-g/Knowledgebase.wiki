# Dockerについての学習内容まとめ
## Docker Over View
## Docker Basic Command
## Tagについて
## Port Mapping & Port Publishing
## コンテナデータの永続化について
## Docker Registry
## Docker Engine
## Docker Storage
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