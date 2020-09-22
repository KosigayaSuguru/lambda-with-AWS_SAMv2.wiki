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
sudo yum install -y python3.8-devel
sudo yum install -y gcc mysql-libs mysql-devel

# git入れてソースDLする
sudo yum install -y git
git clone https://github.com/KosigayaSuguru/lambda-with-AWS_SAMv2.git
```

一旦、ここでVSCodeで `メニュー > ファイル > フォルダーを開く > /home/ec2-user/lambda-with-AWS_SAMv2` で開き直す。

```bsah
# カレントは /home/ec2-user/lambda-with-AWS_SAMv2

# venv
python3.8 -m venv venv

# Pythonで使用するライブラリのインストール
pip install -r requirements.txt
pip install -r requirements_dev.txt

# libmysqlclient.so.18をSAMを起動した時（SAMのコンテナ内で）、LD_LIBRARY_PATHが通る位置へコピーする
mkdir /path_to/venv/lib/python3.8/site-packages/lib
cp /usr/lib64/mysql/libmysqlclient.so.18.0.0 /path_to/venv/lib/python3.8/site-packages/lib/libmysqlclient.so.18

# SAMのインストール（公式だとbrewを使えと言われるがうまく動かなかったので、pipで入れる）
pip install pip install aws-sam-cli 

# MySQL起動準備（Dockerで起動するのでDocker入れる）
sudo yum install -y docker
sudo systemctl start docker
sudo service docker start
sudo usermod -a -G docker ec2-user

# MySQL起動
docker run -it -d -e MYSQL_ROOT_PASSWORD=password mysql:5.7
mysql -u root -ppassword -h 127.0.0.1 # 必要なデータを入れる（ゼロ発進の場合、create databaseから）

# Pythonの実装側のDBアクセス先を 172.17.0.1 へ変える ※繋げなかったらifconfigして当たりを見つける

# SAMのローカル起動（表示されるURLに対して、VSCodeを起動しているPCからでもアクセスできる）
sam local start-api -p 8080
```
