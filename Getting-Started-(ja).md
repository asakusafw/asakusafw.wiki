# Getting Started (ja)

 * Asakusa Frameworの開発環境を準備します。
 * Asakusa Frameworkを使って最初のバッチアプリケーションを作成し、実行してみます。

## 開発環境の準備
### Linuxデスクトップ環境の準備
Asakusa Framwworkを開発するためのLinuxデスクトップ環境（以下開発環境）を用意します。  
開発環境にsshが入っていない場合はインストールしておいてください。  

Asakusa Framwworkが動作検証を行っているLinuxのディストリビューション/バージョンは以下の通りです。  

 * CentOS: 5.5

なお、仮想環境を使用してLinuxデスクトップ環境を準備することもできます。  
Asakusa Framwworkが動作検証を行っている仮想環境は以下の通りです。

 * VMWare Player 3.1.3 (Windows)
 * VMWare Fusion 3.1.2 (MacOS)
 * VMWare Server 2.0.2 (Linux)

### OSユーザの環境変数設定
Asakusa Frameworkによる開発を行うためのOSユーザを作成します。  
以下の説明ではOSユーザ「asakusa」を使用することを想定し、「Asakusaユーザ」と記します。

Asakusaユーザ作成後、sshをパスフレーズ無しで実行出来るよう設定します。以下設定例です。 
```sh 
$ ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa 
$ cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys
```
### Java/Hadoopのインストール
開発環境にJDKとHadoopをインストールします。  
Asakusa Framwworkが動作検証を行っているバージョンは以下の通りです。

 * Java: JDK 1.6.0.22
 * Hadoop: Cloudera CDH3 Beta4

CDH3のインストールについてはClouderaの次のサイト等を参考にしてください。  

 * [https://wiki.cloudera.com/display/DOC/CDH3+Installation](https://wiki.cloudera.com/display/DOC/CDH3+Installation)

AsakusaユーザからスタンドアロンモードでHadoopのサンプルジョブが正常に実行出来ることを確認してください。  
以降の作業ではスタンドアロンモードを使用するため、分散モードになっている場合はスタンドアロンモードに切り替えて下さい。

### MySQLのインストールとユーザ作成
開発環境にMySQLをインストールします。また、MySQLのサイトからMySQL用のJDBCドライバを取得します。  
Asakusa Framwworkが動作検証を行っているバージョンは以下の通りです。  

 * MySQL: MySQL Server 5.1.53
 * JDBC: 5.1.13 (pom.xmlでバージョン指定しています）

MySQLのインストールとJDBCドライバの取得についてはMySQLの次のサイト等を参考にして下さい。

 * [http://dev.mysql.com/doc/refman/5.1/ja/linux-rpm.html](http://dev.mysql.com/doc/refman/5.1/ja/linux-rpm.html)
 * [http://downloads.mysql.com/archives.php?p=mysql-connector-java-5.1&v=5.1.13](http://downloads.mysql.com/archives.php?p=mysql-connector-java-5.1&v=5.1.13)

MySQLのインストールが完了したら、Asakusa Frameworkの開発に使用するMySQLユーザとデータベースを作成します。  
後述するMavenアーキタイプから生成するアプリケーション開発用プロジェクトでは、  
デフォルトのデータベース名とユーザ名、パスワードはそれぞれ「asakusa」を使用します。
```sh
$ mysql -u root
> GRANT ALL PRIVILEGES ON *.* TO 'asakusa'@'localhost' IDENTIFIED BY 'asakusa' WITH GRANT OPTION;
> GRANT ALL PRIVILEGES ON *.* TO 'asakusa'@'%'IDENTIFIED BY 'asakusa' WITH GRANT OPTION;
> CREATE DATABASE asakusa;
```

このデータベースは、モデルジェネレータによるモデルクラス生成、およびテストドライバを使ったテスト時に使用します。

**注意：このデータベースはモデルジェネレータの実行毎に再作成(DROP DATABASE/CREATE DATABASE）が行われるので、開発以外の目的では使用しないでください**。

### Mavenのインストール
開発環境にMavenをインストールします。  
Asakusa Framwworkが動作検証を行っているバージョンは以下の通りです。
 
 * Maven: 3.0.3

MavenのインストールについてはMySQLの次のサイト等を参考にして下さい。

 * [http://maven.apache.org/users/index.html](http://maven.apache.org/users/index.html)

### Asakusaユーザの環境変数設定
Asakusaユーザに必須の環境変数を設定します。

 * JAVA_HOME: JDKインストールディレクトリパス
 * HADOOP_HOME: Hadoopのインストールディレクトリパス
 * ASAKUSA_HOME: Asakusa Frameworkランタイムモジュールのインストールディレクトリパス
   * 「$HOME/asakusa」を推奨。$HOME/asakusa 以外にした場合、以下の設定ファイルも合わせて変更が必要です。
     * $ASAKUSA_HOME/bulkloader/conf/bulkloader-conf-db.properties
       * import.extractor-shell-name=($HOMEからの相対パス)
       * export.extractor-shell-name=($HOMEからの相対パス)
 * NS_MODELGEN_JDBC: モデルジェネレータが使用するDB設定ファイル
   * 「$ASAKUSA_HOME/bulkloader/conf/asakusa-jdbc.properties」 を指定します
 * NS_TESTTOOLS_CONF: テストツールが使用するDB設定ファイル
   * 「$ASAKUSA_HOME/bulkloader/conf/asakusa-jdbc.properties」 を指定します

また、Mavenのインストールディレクトリ/bin にPATHを通しておきます。  

Asakusaユーザの$HOME/.bash_profileの設定例は以下の通りです。
```sh
JAVA_HOME=/usr/java/default
export JAVA_HOME
HADOOP_HOME=/usr/lib/hadoop
export HADOOP_HOME
ASAKUSA_HOME=$HOME/asakusa
export ASAKUSA_HOME
NS_MODELGEN_JDBC=$ASAKUSA_HOME/bulkloader/conf/asakusa-jdbc.properties
export NS_MODELGEN_JDBC
NS_TESTTOOLS_CONF=$ASAKUSA_HOME/bulkloader/conf/asakusa-jdbc.properties
export NS_TESTTOOLS_CONF

PATH=$JAVA_HOME/bin:$PATH:$HADOOP_HOME/bin:/opt/apache-maven-3.0.3/bin
export PATH
```

設定した環境変数を適用します。
```sh
$ source ~/.bash_profile
```

開発環境にEclipse等のIDE環境を使う場合は、上記の環境変数が適用されたシェルから起動してください。  
IDEをデスクトップから起動する場合は一旦ログアウトし、再ログインしてからIDEを起動してください。

### MavenローカルリポジトリにJDBCドライバを追加
MavenローカルリポジトリにJDBCドライバを追加します。  
ダウンロードしたMySQLのJDBCドライバのファイルをカレントディレクトリに置いて以下のコマンドを実行します。
```sh
$ mvn install:install-file -DgroupId=mysql -DartifactId=mysql-connector-java \
   -Dversion=5.1.13 -Dpackaging=jar -Dfile=mysql-connector-java-5.1.13-bin.jar
```

## Asakusa Frameworkのセットアップと実行
### アプリケーション開発用プロジェクト作成
MavenのアーキタイプからAsakusa Frameworkアプリケーション開発用のプロジェクトを作成します。
```sh
$ mvn archetype:generate -DarchetypeCatalog=http://asakusafw.s3.amazonaws.com/maven/archetype-catalog.xml
...
Choose archetype:
1: http://asakusafw.s3.amazonaws.com/maven/archetype-catalog.xml -> asakusa-archetype-batchapp (-)
Choose a number: : ※1を入力
...
Choose version: 
1: 0.1.0
2: 0.1.1-SNAPSHOT
Choose a number: 2: ※1を入力
...
Define value for property 'groupId': : example ※任意の値を入力
Define value for property 'artifactId': : batchapp ※任意の値を入力
Define value for property 'version':  1.0-SNAPSHOT ※任意の値を入力
Define value for property 'package':  example ※任意の値を入力
...
Y: : Yを入力
```

以下ではプロジェクト「batchapp」を作成したものとします。

### 開発環境用のAsakusa Frameworkをインストール
アーキタイプから作成したプロジェクトに含まれるAsakusa Frameworkをインストールします。  
正常にインストールされると、Antの「BUILD SUCCESS」のログが出力されます。
```sh
$ cd batchapp
$ mvn assembly:single antrun:run
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
...
```

### サンプルアプリケーションのテストと実行
アーキタイプから作成したプロジェクトに含まれるサンプルアプリケーションを実行します。  
正常にサンプルアプリケーションが実行されると、Junitのテストが3件成功し、  
Antの「BUILD SUCCESS」のログが出力されます。
```sh
$ mvn clean test
...
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

### Eclipse用のプロジェクト定義ファイル作成
IDEにEclipseを使う場合は、Mavenからeclipse用の  
定義ファイルを生成した上で、EclipseからプロジェクトをImportします。
```sh
$ mvn eclipse:eclipse
```

Eclipseを新規に用意する場合は、Eclipseにクラスパス変数M2_REPOを設定してください。  
Eclipseのワークスペースが $HOME/workspace にある場合は以下のように実行します。
```sh
$ mvn -Declipse.workspace=$HOME/workspace eclipse:add-maven-repo
```

## プロジェクト構成
アーキタイプ「asakusa-archetype-batchapp」から生成された  
Asakusaのプロジェクト構成は以下の通りです。
    project
    |-- pom.xml
    |-- build.properties
    `-- src
    |   |-- main
    |   |   `-- java
    |   |       `-- example
    |   |           `-- batch      : バッチDSL用のパッケージ
    |   |           `-- flowpart   : フローDSL(フロー部品)用のパッケージ
    |   |           `-- jobflow    : フローDSL(ジョブフロー)用のパッケージ
    |   |           `-- operator   : 演算子用のパッケージ
    |   `-- test
    |       `-- java
    |       |   `-- example
    |       |       `-- batch      : バッチDSL用のテストパッケージ
    |       |       `-- flowpart   : フローDSL(フロー部品)用のテストパッケージ
    |       |       `-- jobflow    : フローDSL(ジョブフロー)用のテストパッケージ
    |       |       `-- operator   : 演算子用のテストパッケージ
    |       `-- resources
    |           `-- asakusa-resources.xml      : Asakusa Framework Core Runtime用の定義ファイル
    |           `-- logback-test.xml           : 開発環境上でのテスト時に使用するログ設定ファイル
    |           `-- testtools.properties       : Asakusa Frameworkのテストツール用DB設定ファイル
    |
    `-- target (Asakusa Framework固有のファイルのみ説明を記述)
       |-- ${artifactid}-batchapps-${version}.jar 
       |      : Ashigel Compilerによりバッチコンパイルされたバッチアプリケーションのアーカイブ。
       |        Mavenのpacageフェーズにて生成。
       |-- ${artifactid}-XX.jar         : Mavenにより生成されるjarファイルですが、Asakusa Frameworkでは使用しません。
       |-- ${artifactid}-XX-sources.jar : Mavenにより生成されるjarファイルですが、Asakusa Frameworkでは使用しません。
       |
       |-- batchc       : Ashigel Compilerによるバッチコンパイル結果の出力ディレクトリ。Mavenのpacageフェーズにて生成。
       |-- batchcwork   : Ashigel Compilerによるバッチコンパイルのワークディレクトリ。
       |-- excel        : テストデータ定義シート生成用のディレクトリ。Mavenのprocess-resourcesフェーズにて生成。
       |-- sql          : Thndergate用のDDL作成用ディレクトリ。Mavenのprocess-resourcesフェーズにて生成。
       |-- testdriver   : Asakusa Frameworkのテストドライバが使用するワークディレクトリ。
       |
       |-- generated-sources
           `-- annotations
           |    `-- example
           |        `-- flowpart   : 注釈プロセッサによって生成される演算子ファクトリクラスのパッケージ
           |        `-- operator   : 注釈プロセッサによって生成される演算子ファクトリと実装クラスのパッケージ
           `-- modelgen
                `-- example
                    `-- modelgen
                       `-- table
                       |  `-- model   : テーブル構造を元に作成したデータモデルクラスのパッケージ
                       |  `-- io      : テーブル構造を元に作成したデータモデルの入出力ドライバのパッケージ
                       `-- view
                          `-- model   : ビュー情報を元に作成したデータモデルクラスのパッケージ
                          `-- io      : ビュー情報を元に作成したデータモデルの入出力ドライバのパッケージ
