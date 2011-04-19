# Asakusa-SDK AMI (ja)
Asakusa Frameworkの開発環境用にAmazon EC2用のAMI(Asakusa-SDK AMI)を提供しています。**現在Asakusa-SDK AMIはβ版です。**

Asakusa-SDK-Version|Region|AMI ID|Root Device|OS|Asakusa-Version|BookMark
-|-|-|-|-|-|-
0.0.6 **(Beta-Version)**|Asia Pacific(Tokyo)|ami-d0a903d1|ebs|CentOS 5.5|0.1.0|[Launch](https://console.aws.amazon.com/ec2/home?region=ap-northeast-1#launchAmi=ami-d0a903d1)

## EC2インスタンスの立ち上げ
上記のAMI IDを指定してEC2インスタンスを起動します。

* インスタンスタイプはスモールインスタンス以上のスペックをもつタイプを推奨します。
* セキュリティグループにはSSHのみ許可するグループ作成し、これを指定してください。
* AWSから提供されるキーペアファイル（X.509証明書）を使いSSH経由で起動したインスタンスにアクセスするので、キーペアファイルを取得していない場合はこの時点で取得してください。

## EC2インスタンスへのSSHアクセス
起動したインスタンスにSSHで接続します。
またデスクトップ環境をVNC経由で使用するため、VNCに対するSSHポートフォワーディングの設定を行います。

以下ではPuTTY（[PuTTY ごった煮版](http://yebisuya.dip.jp/Software/PuTTY/)）を使ったSSHアクセス手順について説明します。

1. AWSから取得したキーペアファイル(.pemファイル)から、PuTTYgenを使って秘密鍵をputty秘密鍵形式(.ppk)に変換して保存します。
2. PuTTYを起動し、以下のセッション設定を行います。
    * カテゴリ[セッション]
        * [ホスト名]: 起動したEC2インスタンスのPublic DNSの値 （インスタンス起動毎に変わるので注意してください）
    * カテゴリ[ウィンドウ] -> [変換]
        * [文字コードの設定]: UTF-8
    * カテゴリ[接続] -> [SSH] -> [認証]
        * [認証のためのプライベートキーファイル]: 1で生成したppkファイルのパス
    * カテゴリ[接続] -> [SSH] -> [トンネル]
        * [源ポート]: 任意のポート
        * [送り先]: localhost:5901
        * 上記２つを入力した状態で源ポート右の「追加」ボタンを押す
3. (オプション) 2の設定を保存します。
    * カテゴリ[セッション]
        * [セッション一覧]: 任意のセッション名を入力し、「保存」を押す
4. ウィンドウ下の「開く」を選択して接続します。rootユーザで接続します。
    * login as: root

## VNC Serverの起動
VNC Serverのサービスを起動します。
```sh
$ service vncserver start
```

## EC2インスタンスへのVNCアクセス
VNCクライアントからEC2上のデスクトップ環境へアクセスします。

以下では[TightVNC](http://www.tightvnc.com/)を使ったVNCアクセス手順について説明します。

1. TightVNCを起動
2. サーバ名にlocalhost:[PuTTY設定の"源ポート"で指定した値] を指定
3. VNCのPasswordに「asakusa」を指定
4. OSのログインパスワードに「asakusa」を指定

## Asakusa-SDK AMI上のEclipseプロジェクト
Asakusa-SDK AMIには以下３つのEclipseプロジェクトが含まれます。

プロジェクト名|説明
-|-
batchapp-sandbox|Mavenアーキタイプ「asakusa-batchapp-archetype」で作成した直後の状態と同じプロジェクトです。
example-business|GitHub上のリポジトリ「asakusafw-examples」に含まれるサンプルプロジェクトです。
example-tutorial|GitHub上のリポジトリ「asakusafw-examples」に含まれるサンプルプロジェクトです。
