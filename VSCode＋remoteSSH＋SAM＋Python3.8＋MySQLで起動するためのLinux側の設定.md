## 概要

AmazonLinux2のEC2に対して、VSCodeでRemote-SSHし、EC2上でSAMを起動（local start-api）する。
※MySQL接続もする。

## リモート先

EC2（必ずAmazonLinux2を選ぶこと）

## VSCode

拡張機能として、`Remote-SSH` を入れる。

`~/.ssh/config` を作成し下記を追加する。

```
Host AmazonLinux2
    HostName EC2のIPアドレス
    User ec2-user
    IdentityFile "~/.ssh/aws_keypair.pem"
    Port 22
    TCPKeepAlive yes
```

`Ctrl+Shfit+P` で `Remote-SSH: Connecto to Host...` > ↑で追加した設定を選択する。

VSCodeがEC2に接続される。

サイドのエクスプローラーから、`フォルダを開く`でとりあえず`/home/ec2-user`で良い。

## リモート内での作業

```bash
# カレントは /home/ec2-user

# ライブラリ群
sudo yum update -y
sudo amazon-linux-extras install -y python3.8 
sudo yum install -y python38-devel
sudo yum install -y gcc mysql-libs mysql-devel

# git入れてソースDLする
sudo yum install -y git
git clone https://github.com/KosigayaSuguru/lambda-with-AWS_SAMv2.git
```

一旦、ここでVSCodeで `メニュー > ファイル > フォルダーを開く > /home/ec2-user/lambda-with-AWS_SAMv2` で開き直す。

```bash
# カレントは /home/ec2-user/lambda-with-AWS_SAMv2

# venv
python3.8 -m venv venv
```

ここで、プロジェクト内の適当なpythonファイルを開くと、VSCodeにPythonのプラグインをインストールするかと
聞かれるので、インストールする（で、VSCodeの再読み込みを実行（Ctrl+Shift+P > reload Window））。

再読み込み後、プロジェクト内の適当なpythonファイルを開くとインタープリターを選択しろと言われるので、
`venv`が付いているものを選択する。

```bash
# カレントは /home/ec2-user/lambda-with-AWS_SAMv2
MYPATH=/home/ec2-user/lambda-with-AWS_SAMv2

# 以降、venvに切り替えて実行すること
# 下記実行後、コンソールの先頭に (venv) が表示されるようになること
cd ${MYPATH}
source venv/bin/activate

# Pythonで使用するライブラリのインストール
pip install -r requirements.txt
pip install -r requirements_dev.txt

# libmysqlclient.so.18をSAMを起動した時（SAMのコンテナ内で）、LD_LIBRARY_PATHが通る位置へコピーする
mkdir ${MYPATH}/venv/lib/python3.8/site-packages/lib
cp /usr/lib64/mysql/libmysqlclient.so.18.0.0 ${MYPATH}/venv/lib/python3.8/site-packages/lib/libmysqlclient.so.18
```

この時点でアプリ側の設定としては終了。
以降は、MySQLの立ち上げ～SAMでローカルAPIが起動するところまで。

```bash
# SAMのインストール（公式だとbrewを使えと言われるがうまく動かなかったので、pipで入れる）
pip install pip install aws-sam-cli 

# MySQL起動準備（Dockerで起動するのでDocker入れる）
sudo yum install -y docker
# rootにならなくてもdockerを使えるようにする
sudo chown root:docker /usr/bin/docker
sudo usermod -a -G docker ec2-user
sudo systemctl start docker

# ここまでやってrootじゃないとDockerが動かないようだったら最後の手段
sudo chmod 777 /usr/bin/docker
sudo chmod 777 /var/run/docker.sock 

# docker-composeのinstall
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod 774 /usr/local/bin/docker-compose
sudo chown root:docker /usr/local/bin/docker-compose

# MySQL起動
docker run -it -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password mysql:5.7
sudo yum install -y mysql # mysqlクライアントを入れる
mysql -u root -ppassword -h 127.0.0.1 # 必要なデータを入れる（ゼロ発進の場合、create databaseから）

# 一応、すぐに使えるようにするSQL
# create database hoge;
# use hoge
# create table test1 (id integer);
# insert into test1 values(1),(2),(3),(4),(5);

# Pythonの実装側のDBアクセス先を 172.17.0.1 へ変える ※繋げなかったらifconfigして当たりを見つける

# tempplate.yaml の LibraryLayer の ContentUri を venv/lib/python3.8/site-packages 変える

# SAMのローカル起動（表示されるURLに対して、VSCodeを起動しているPCからでもアクセスできる）
sam local start-api -p 8080

# 表示されるURLにローカルPC（VSCodeを起動しているPC）からアクセスする
# この時、VSCode内に表示されるリンクを押すとSSHポートフォワードの設定が自動でされるっぽい
# なので、↓をVSCodeに表示されるリンクを押すより先にブラウザでアクセスすると失敗する
# http://127.0.0.1:8080/hello1
# http://127.0.0.1:8080/db_dataset
# ※
# ・ブラウザでアクセスして、hello world が帰ってくれば成功
# ・db_datasetの方はコンソールにDBアクセスした値が出ていればDBアクセスも成功

# VSCodeのポートフォワードに頼りたくない時は手動↓で設定する（ローカルPCから↓を実行）
# ssh -i "aws_keypair.pem" <EC2-public-ip> -L 8888:localhost:8080 # localhostはEC2の中から見た自分自身のこと
# この場合、ブラウザからは http://127.0.0.1:8888/hello1
```
