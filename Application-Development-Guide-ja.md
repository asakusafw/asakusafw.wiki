#Application Development Guide (ja)

#目次
* [1. この文書について](#chapter_1)
* [2. 開発手法の概要](#chapter_2)
* [3. データモデルクラスの作成](#chapter_3)
* [4. 演算子の作成](#chapter_4)
* [5. フロー部品の作成](#chapter_5)
* [6. ジョブフローの作成](#chapter_6)
* [7. バッチの作成](#chapter_7)
* [8. フレームワークAPIの利用](#chapter_8)
* [9. Tips](#chapter_9)
* [10. 未実装の機能について](#chapter_10)
* [脚注](#chapter_footnotes)

#<a name="chapter_1"></a>1. この文書について
本文書は、Asakusa Frameworkを利用したバッチアプリケーションの開発方法について解説します。

#<a name="chapter_2"></a>2. 開発手法の概要
この章では、Asakusa Frameworkを利用したバッチアプリケーション開発の概要を紹介します。現在のところ、外部のMySQLデータベースとHadoopのMapReduceフレームワークを連携して、バッチ処理をJavaのプログラムとして記述できるようになっています。

###2.1. アトミック処理単位の設計
開発するバッチ処理を分析して、いくつかのアトミック処理単位に分割します。Asakusa Frameworkではバッチ処理の内部を複数のアトミック処理単位に分けてそれぞれ実行することができ、アプリケーションのどこかでエラーが発生した場合、アトミック処理の先頭まで自動的にロールバックします。

アトミック処理は、実装時に「ジョブフロー(6章)」という単位で実現します。これは、データベースからHadoop上にデータをロードし、Hadoopでデータを処理し、データベースに書き戻すという一連の処理を記述できます。

###2.2. データベースのテーブル設計とモデルの生成
バッチの中で利用するデータベースのテーブル設計を行います。Asakusa Frameworkと連携して処理を行うテーブルは、データモデルクラスの作成(3章)に示すような構造を持つ必要があります。この構造を満たしたテーブルに、Asakusa Frameworkに付属の「モデルジェネレータ(3.4章)」を利用すると、対応するJavaのモデルクラスを自動的に生成できます。

###2.3. データフローの設計
Asakusa Frameworkでは、バッチの処理をデータフローの形式で記述して行くことになります。そのため、バッチ処理の流れを設計する際にも、あらかじめデータフローに近い形式で記述しておくのが良いでしょう。それぞれのデータフローでは、入力された複数のデータをどのように加工して、最終的にどこに出力するかということを記述します。

データを加工する部分は「演算子(4章)」というものを組み合わせて流れを記述します。それぞれの演算子には、データの内容を書きかえるような単純なものや、複数のデータの流れを特定のプロパティでグループ化し、さらにそれらのグループを結合するような複雑なものまであります。

###2.4. 演算子の実装
データフローを設計したら、それぞれの演算子をJavaのメソッドとして作成します。これらは演算子の種類(4.1章)ごとにどのようなメソッドを書けばよいのかが決まっており、そのルールに従って必要な演算子を用意します。

###2.5. データフローの実装
演算子が揃ったら、作成した演算子を組み合わせてアトミック処理単位ごとにジョブフローを記述します(6章)。また、大きなデータフローの一部を切り出して、フロー部品と呼ばれるカスタムの演算子を作成することもできます(5章)。

###2.6. バッチの実装
最後に、アトミック処理単位を組み合わせてバッチ全体を記述します(7章)。Asakusa Frameworkに付属のコンパイラを利用すると、バッチに含まれるデータフローからHadoopで実行可能なプログラムを生成します。

#<a name="chapter_3"></a>3. データモデルクラスの作成
Asakusa Frameworkは、MySQLに登録したテーブルやビューの情報を元に、対応するJavaでのデータモデルクラスを自動的に作成します。ここでは、これらのデータモデルクラスを作成するための手順を紹介します。

##3.1. テーブルの登録
テーブルの構造を表現するデータモデルクラス(テーブルモデルクラス)を生成するには、MySQLにテーブルを登録します。このテーブルには、次のようなデータ型のカラムを作成することができます (表 利用可能なデータ型)。なお、「NULLを許すJavaでのデータ型」はそれぞれのJavaでの型[^1](#ft_1)で、データベース上のNULLを表現するための型です。詳しくは3.5を参照して下さい。

**表 利用可能なデータ型**

<table>
<thead>
<tr><th>MySQLでのデータ型</th><th>Javaでのデータ型</th><th>NULLを許すJavaでのデータ型</th><th>備考</th></tr>
</thead>
<tbody>
<tr><td>TINYINT</td><td>byte</td><td>ByteOption</td><td></td></tr>
<tr><td>SMALLINT</td><td>short</td><td>ShortOption</td><td></td></tr>
<tr><td>INT</td><td>int</td><td>IntOption</td><td></td></tr>
<tr><td>BIGINT</td><td>long</td><td>LongOption</td><td></td></tr>
<tr><td>DECIMAL</td><td>BigDecimal</td><td>DecimalOption</td><td>java.math.BigDecimal</td></tr>
<tr><td>DATE</td><td>Date<a href=#ft_2>[^2]</a></td><td>DateOption</td><td>フレームワーク独自の日付型</td></tr>
<tr><td>DATETIME</td><td>DateTime<a href=#ft_3>[^3]</a></td><td>DateTimeOption</td><td>フレームワーク独自の日付時刻型</td></tr>
<tr><td>TIMESTAMP</td><td>DateTime</td><td>DateTimeOption</td><td>〃</td></tr>
<tr><td>CHAR</td><td>Text</td><td>StringOption</td><td>Hadoop組み込みの型 (org.apache.hadoop.io.Text)</td></tr>
<tr><td>VARCHAR</td><td>Text</td><td>StringOption</td><td>〃</td></tr>
</tbody>
</table>

それぞれのテーブルには、以下の管理用カラム[^4](#ft_4)を含める必要[^5](#ft_5)があります。テーブルの主キーは、必ずカラム「SID」である必要があります (表 必須システムカラムの一覧)。

**表 必須システムカラムの一覧**

<table>
<thead>
<tr><th>カラム名</th><th>型</th><th>制約</th><th>備考</th></tr>
</thead>
<tbody>
<tr><td>SID</td><td>BIGINT</td><td>PRIMARY KEY AUTO_INCREMENT</td><td>レコードを一意に識別するための値。</td></tr>
<tr><td>VERSION_NO</td><td>BIGINT</td><td></td><td>楽観的排他制御に利用するレコードのバージョン</td></tr>
<tr><td>RGST_DATETIME</td><td>DATETIME</td><td></td><td>レコードの登録日時</td></tr>
<tr><td>UPDT_DATETIME</td><td>DATETIME</td><td></td><td>レコードの更新日時</td></tr>
</tbody>
</table>

また、それぞれのテーブルには、以下のカラム名を使用することは出来ません[^6](#ft_6) (表 使用禁止カラム名一覧)。

**表 使用禁止カラム名一覧**

<table>
<thead>
<tr><th>カラム名</th><th>備考</th></tr>
</thead>
<tbody>
<tr><td>__TEMP_SID</td><td>テンポラリSID</td></tr>
<tr><td>__DUPLICATE_FLG</td><td>重複チェックフラグ</td></tr>
</tbody>
</table>

たとえば、以下のような文で作成されたテーブルから、テーブルモデルクラスを作成できます (リスト テーブルの例)。

**リスト テーブルの例**
```mysql
CREATE TABLE TABLE_EXAMPLE (
    SID              BIGINT        PRIMARY KEY AUTO_INCREMENT,
    VERSION_NO       BIGINT        NULL,
    RGST_DATETIME    DATETIME      NULL,
    UPDT_DATETIME    DATETIME      NULL,
    NAME             VARCHAR(255)  NULL,
    VALUE            INT           NULL
) ENGINE=InnoDB;
```

##3.2. 結合ビューの登録
2つのテーブルを結合したデータモデルクラス(結合モデルクラス)を生成するには、MySQLにテーブルやビューの結合を行うようなビューを登録します。

このビューは、次のような文で生成されたものである必要があります。

* 2つのテーブルやビューとで、等価内部結合を行っている
* SELECT句で結合元のカラムをそのまま[^7](#ft_7)指定しており、それぞれにはテーブル名またはエイリアスが付与されている[^8](#ft_8) (t1.SIDなど)
* 等価結合条件以外のWHERE句が存在しない

たとえば、以下のような文で作成されたビューから、結合モデルクラスを作成できます (リスト 結合ビューの例)。

**リスト 結合ビューの例**
```mysql
CREATE VIEW JOIN_EXAMPLE AS
SELECT
    t1.SID AS SID1,
    t2.SID AS SID2,
    t1.VALUE AS VALUE
FROM TABLE_EXAMPLE1 AS t1, TABLE_EXAMPLE2 AS t2
WHERE
    t1.VALUE = t2.VALUE;
```

##3.3. 集計ビューの登録
テーブルをグループ化して集計した結果のデータモデルクラス(集計モデルクラス)を生成するには、MySQLにテーブルやビューの集計を行うようなビューを登録します。

このビューは、次のような文で生成されたものである必要があります。

* あらゆる結合を行っていない
* GROUP BY句でグループ化カラムを指定している
* GROUP BY句で指定した全てのカラムは、演算を行わずにSELECT句に指定している
* SELECT句に指定する式は、演算を行わないカラムか、集計のみを行ったカラムのみ[^9](#ft_9)
* WHERE句が存在しない

たとえば、以下のような文で作成されたビューから、集計モデルクラスを作成できます (リスト 集計ビューの例)。

**リスト 集計ビューの例**
```mysql
CREATE VIEW SUMMARIZE_EXAMPLE AS
SELECT
    NAME AS NAME,
    SUM(VALUE) AS VALUE,
    COUNT(SID) AS SIZE
FROM TABLE_EXAMPLE
GROUP BY NAME;
```

##3.4. モデルジェネレータの実行
これまでに作成したDDLを使って、以下に示す手順でモデルクラスを作成します。

###3.4.1. モデルジェネレータ用DDLの配置
これまでに作成したテーブル、およびビュー登録用のDDLが記述されたSQLファイルを、以下のディレクトリに配置します。

* <プロジェクトのルート>/src/main/sql/modelgen/<任意のファイル名>.sql

なお、SQLファイルは複数配置することが出来ます。上記ディレクトリ配下にサブディレクトリを作成し、そこにSQLファイルを配置することも可能です。SQLファイルを複数配置した場合、ディレクトリ名・ファイル名の昇順にSQLが実行されます。

###3.4.2. モデルジェネレータの実行
Asakusa Frameworkが提供するアプリケーション開発用アーキタイプから生成したプロジェクトでは、Mavenの「process-resourcs」フェーズを実行するとモデルジェネレータが実行されます。

モデルジェネレータを単体で実行する場合は以下のようにMavenを実行してください。
```sh
$ mvn process-resources
```

###3.4.3. モデルジェネレータ生成物の確認
モデルジェネレータを実行すると、以下のディレクトリにファイルが生成されます。

* データモデルクラス用Javaソース： <プロジェクトのルート>/target/generated-sources/modelgen
  * 次項で上記ディレクトリを、<モデルクラスルートパッケージ>と表記します。
* テストデータ定義シート：<プロジェクトのルート>/target/excel
  *  テストデータ定義シートについては、『5.6 フロー部品のテスト』 にて説明します。

##3.5. 作成されたモデルについて
作成されたJavaのデータモデルクラスは、次のようなJavaパッケージ構成に配置されます。

* <ルートパッケージ[^10](#ft_10)>.table.model
  * テーブル構造を元に作成したデータモデルクラス
* <ルートパッケージ>.table.io
  * テーブル構造を元に作成したデータモデルの入出力ドライバ
* <ルートパッケージ>.view.model
  * ビュー情報を元に作成したデータモデルクラス
* <ルートパッケージ>.view.io
  * ビュー情報を元に作成したデータモデルの入出力ドライバ
    
また、それぞれのデータモデルクラスには、次のようなフィールドとアクセサメソッドが作成されます (表 作成されたデータモデルクラスのメンバ)。

**表 作成されたデータモデルクラスのメンバ**

<table>
<thead>
<tr><th>種類</th><th>名前</th><th>備考</th></tr>
</thead>
<tbody>
<tr><td>フィールド</td><td>[カラム名]<a href=#ft_11>[^11]</a></td><td>NULLを考慮したデータ型(3.1)を利用する</td></tr>
<tr><td>ゲッターメソッド</td><td>get[カラム名]<a href=#ft_12>[^12]</a></td><td>値がNULLの場合、NullPointerExceptionをスローする</td></tr>
<tr><td>セッターメソッド</td><td>set[カラム名]</td><td>プリミティブ型の場合、NULLを設定できない</td></tr>
<tr><td>NULLを考慮したゲッターメソッド</td><td>get[カラム名]Option</td><td>NULLを考慮したデータ型を返す</td></tr>
<tr><td>NULLを考慮したセッターメソッド</td><td>set[カラム名]Option</td><td>NULLを考慮したデータ型を指定し、コピーを作成して保持する</td></tr>
</tbody>
</table>

上記のメンバの他に、いくつかの特殊なメソッドが自動的に作成されます (表 作成されたデータモデルクラスの特殊なメソッド)。これらはいずれもフレームワークが内部的に使用します。

**表 作成されたデータモデルクラスの特殊なメソッド**

<table>
<thead>
<tr><th>種類</th><th>名前</th><th>備考</th></tr>
</thead>
<tbody>
<tr><td>コピー</td><td>copyFrom</td><td>他のデータモデルオブジェクトの内容を、現在のオブジェクトにコピーする<br>(全てのデータモデルに共通のメソッド)</td></tr>
<tr><td>直列化</td><td>writeTo</td><td>データモデルオブジェクトの内容を、DataOutputに書き出す<br>(全てのデータモデルに共通のメソッド)</td></tr>
<tr><td>非直列化</td><td>readFields</td><td>データモデルオブジェクトの内容をDataInputから読み出し、反映する<br>(全てのデータモデルに共通のメソッド)</td></tr>
<tr><td>結合</td><td>joinFrom</td><td>2つのデータモデルオブジェクトの内容を結合し、結合モデルオブジェクトに書き出す<br>(結合モデルクラスのみ)</td></tr>
<tr><td>非結合</td><td>splitInto</td><td>結合モデルの内容を、2つのデータモデルオブジェクトに書き出す<br>(結合モデルクラスのみ)</td></tr>
<tr><td>集計開始</td><td>startSummarization</td><td>データモデルオブジェクトの内容を、集計モデルオブジェクトに書き出す<br>(集計モデルクラスのみ)</td></tr>
<tr><td>集計合成</td><td>combineSummarization</td><td>集計モデルオブジェクトの内容を、現在の集計モデルオブジェクトに合成する<br>(集計モデルクラスのみ)</td></tr>
</tbody>
</table>

#<a name="chapter_4"></a>4. 演算子の作成
Asakusa Frameworkでは、HadoopのMapReduceフレームワークを直接使う代わりに、「演算子」と呼ばれる処理の単位をデータフローの形式で組み合わせて処理を記述します。ここでは、その演算子を作成する方法を紹介します。

##4.1. 利用可能な演算子の一覧
Asakusa Frameworkで利用可能な演算子は「表 利用可能な演算子」の通りです。それぞれの「注釈」は、演算子を定義するメソッドに付与する注釈(演算子注釈)の名前を表しています。ただし、「基本」となっている演算子についてはフレームワークに組み込みの演算子が用意されており、個別にそれ用のメソッドを作成する必要はありません。

**表 利用可能な演算子**

<table>
<thead>
<tr><th>注釈</th><th>名前</th><th>基本</th><th>概要</th></tr>
</thead>
<tbody>
<tr><td>Branch</td><td>分岐演算子</td><td></td><td>入力をデータの内容を元に分類し、それぞれの出力に振り分ける</td></tr>
<tr><td>Checkpoint</td><td>チェックポイント演算子</td><td>○</td><td>入力されたデータをそのまま出力するが、その際にデータを永続化し、以降に失敗した場合にそこから計算を再試行できるようにする</td></tr>
<tr><td>CoGroup</td><td>グループ結合演算子</td><td></td><td>2種類以上のデータをそれぞれ条件に応じてグループ化し、さらにそれらのグループ同士を等価結合する</td></tr>
<tr><td>Confluent</td><td>合流演算子</td><td>○</td><td>複数の入力をまとめて、単一の出力とする</td></tr>
<tr><td>Convert</td><td>変換演算子</td><td></td><td>入力されたデータを他の種類のデータに変換し、出力に流す</td></tr>
<tr><td>Duplicate</td><td>複製演算子</td><td>○</td><td>単一の入力を複製して、複数の出力に流す</td></tr>
<tr><td>Empty</td><td>空演算子</td><td>○</td><td>出力先に何もデータを流さない疑似演算子</td></tr>
<tr><td>GroupSort</td><td>グループ整列演算子</td><td></td><td>単一の入力をグループ化し、グループ内で整列したリストとして処理した結果を出力する</td></tr>
<tr><td>Identity</td><td>恒等演算子</td><td>○</td><td>入力されたデータをそのまま出力する</td></tr>
<tr><td>Logging</td><td>ロギング演算子</td><td></td><td>入力されたデータをそのまま出力するが、その際にロギングを行う</td></tr>
<tr><td>MasterBranch</td><td>マスタ分岐演算子</td><td></td><td>トランザクションデータに対して対応するマスタデータを引き当て、それらの情報を利用して出力を振り分ける</td></tr>
<tr><td>MasterCheck</td><td>マスタ確認演算子</td><td></td><td>トランザクションデータに対して対応するマスタデータの存在を確認し、発見できたものと発見できなかったものに分けて出力に流す</td></tr>
<tr><td>MasterJoin</td><td>マスタ結合演算子</td><td></td><td>トランザクションデータに対して対応するマスタデータを結合し、出力に流す</td></tr>
<tr><td>MasterJoinUpdate</td><td>マスタつき更新演算子</td><td></td><td>トランザクションデータに対して対応するマスタデータ引き当て、それらの情報を利用してトランザクションデータを変更し、出力に流す</td></tr>
<tr><td>Split</td><td>分割演算子</td><td></td><td>結合済みのデータを入力に取り、結合前のデータに分割してそれぞれ出力する</td></tr>
<tr><td>Stop</td><td>停止演算子</td><td>○</td><td>入力に対して何も行わない疑似演算子</td></tr>
<tr><td>Summarize</td><td>単純集計演算子</td><td></td><td>単一の入力を特定の項目でグループ化し、グループ内で集計した結果を出力する</td></tr>
<tr><td>Update</td><td>更新演算子</td><td></td><td>単一の入力に流れるデータの項目を変更し、出力に流す</td></tr>
</tbody>
</table>

##4.2. 演算子クラスの作成
それぞれの演算子は、演算子注釈を指定したJavaのメソッドとして宣言します。ここではまず、演算子を作成するためのクラスを宣言します。このクラスは、「リスト 演算子クラスの作成例 (空)」のようにJavaの抽象 (abstract) クラスとして宣言します[^13](#ft_13)。

**リスト 演算子クラスの作成例 (空)**
```java
package com.example.operator;

public abstract class ExampleOperator {
    ...
}
```

なお、それぞれの演算子クラスは、末尾の名前が"operator"であるようなパッケージ[^14](#ft_14)に配置することを推奨しています。

##4.3. 演算子メソッドの作成
演算子クラスには、演算子注釈を指定したJavaのメソッドを宣言します。フレームワークが提供する全ての演算子注釈は、パッケージ「com.asakusafw.vocabulary.operator」以下に配置されています。

演算子の種類によって演算子メソッドの構成は変わります。たとえば、メソッドを抽象メソッドとして宣言して、コンパイラが実装コードを自動的に生成するものなどもあります。全ての演算子メソッドで共通のルールは、以下の通りです。

* 全ての演算子メソッドはpublicで宣言する
* メソッド1つに付き、演算子注釈は1つまで
* 同じ名前の演算子メソッド[^15](#ft_15)は同じクラスに宣言できない

それぞれの演算子について詳しくは、演算子注釈のAPIリファレンスを参照するか、IDEを通して演算子注釈のドキュメンテーションコメントを参照して下さい。

##4.4. 演算子メソッドの制限
ここで作成した演算子メソッドは、最終的にHadoopのMapReduceプログラムの一部として利用されます。そのため、以下のようなプログラムを演算子メソッドの本体に書いた場合、期待した通りに動作しない場合があります。

* フィールドの値を演算子間で共有する
* ローカルシステムのファイルなどのリソースを利用する
* スレッドを生成する

基本的には、演算子メソッドのフィールドに渡されたリソースや、その演算子メソッドのみから利用するフィールドを利用してプログラムを作成して下さい。

##4.5. フレームワークAPI
Asakusa Frameworkは、演算子メソッドを記述する際にいくつか便利なAPIを用意しています。演算子の中では前項のようにできることに制限がありますが、フレームワークAPIを併用することでその制限のいくつかを緩和できる可能性があります。フレームワークAPIにはレポートとバッチ設定情報の2種類がコアとして用意されており、利用方法については8章を参照して下さい。

##4.6. 演算子の実装例
いくつかの演算子について、実装例を示します。ここでの実装例は1クラス1演算子メソッドとなっていますが、実際には1つのクラスに複数の演算子メソッドを宣言することも可能です。

###4.6.1. 更新演算子の実装例
更新演算子は、「Update[^16](#ft_16)」注釈を付与したメソッドを宣言します。「リスト 更新演算子の例」は、Hogeクラスのモデルオブジェクトのプロパティvalueを100に変更するような、更新演算子の例です。

**リスト 更新演算子の例**
```java
public abstract class ExampleOperator {

    /**
     * レコードの値に100を設定する。
     * @param hoge 更新するレコード
     */
    @Update
    public void edit(Hoge hoge) {
        hoge.setValue(100);
    }
    ...
}
```

###4.6.2. マスタ結合演算子の実装例
マスタ結合演算子は、「MasterJoin[^17](#ft_17)」注釈を付与したメソッドを宣言します。「リスト マスタ結合演算子の例」は、HogeTrnのモデルオブジェクトに、マスタであるHogeMstを結合するような、マスタ結合演算子の例です。

**リスト マスタ結合演算子の例**
```java
public abstract class ExampleOperator {

    /**
     * レコードHogeMstとHogeTrnを結合し、結合結果のHogeを返す。
     * @param master マスタデータ
     * @param tx トランザクションデータ
     * @return 結合結果
     */
    @MasterJoin
    public abstract Hoge join(HogeMst master, HogeTrn tx);
        ...
    }
```

マスタ結合演算子は、結合条件や結合方法をデータモデルクラスから自動的に推定して、適切なコードを自動生成します。そのため、抽象(abstract)メソッドとして宣言しています。

###4.6.3. 非等価結合を用いるマスタつき更新演算子の実装例
マスタつき更新演算子は、「MasterJoinUpdate[^18](#ft_18)」注釈を付与したメソッドを宣言します。また、非等価結合を含む場合には、さらに補助演算子として「MasterSelection[^19](#ft_19)」注釈を付与したメソッドを宣言し、「MasterJoinUpdate」注釈からそのメソッドを指定して下さい。「リスト マスタつき更新演算子の例 (非等価結合)」は、HogeTrnのモデルオブジェクトに、マスタであるItemMstの項目を一部追記するような、マスタつき更新演算子の例です。

**リスト マスタつき更新演算子の例 (非等価結合)**
```java
public abstract class ExampleOperator {
    /**
     * 有効なマスタを選択する。
     * @param masters 選択対象のマスタデータ一覧
     * @param tx トランザクションデータ
     * @return 実際に利用するマスタデータ、利用可能なものがない場合はnull
     */
    @MasterSelection
    public ItemMst selectItemMst(List<ItemMst> masters, HogeTrn tx) {
        for (ItemMst mst : masters) {
            if (mst.getStart() <= tx.getDate() &&
                    tx.getDate() <= mst.getEnd()) {
                return mst;
            }
        }
        return null;
    }

    /**
     * マスタの価格をトランザクションデータに設定する。
     * @param master マスタデータ
     * @param tx 変更するトランザクションデータ
     */
    @MasterJoinUpdate(selection = "selectItemMst")
    public void updateWithMaster(
            @Key(group = "id") ItemMst master,
            @Key(group = "itemId") HogeTrn tx) {
        tx.setPrice(master.getPrice());
    }
}
```

マスタつき更新演算子は、結合条件をメソッドの引数に対する「Key[^20](#ft_20)」注釈で記述します。このとき、要素「group」に指定する値は、等価結合に用いるプロパティの名前です。同時に、非等価結合の部分をselectItemMstメソッドに記述して、「MasterJoinUpdate」注釈の要素「selection」から指定しています。

###4.6.4. 単純集計演算子の実装例
単純集計演算子は、「Summarize[^21](#ft_21)」注釈を付与した抽象メソッドを宣言します。「リスト 単純集計演算子の例」は、Hogeクラスのモデルオブジェクトを集計し、HogeTotalクラスのモデルオブジェクトに格納する例です。

**リスト 単純集計演算子の例**
```java
public abstract class ExampleOperator {

    /**
     * レコードHogeをHogeTotalに集計する。
     * @param hoge 集計対象
     * @return 集計結果
     */
    @Summarize
    public abstract HogeTotal summarize(Hoge hoge);
    ...
    }
```

なお、この演算子は集計モデルであるHogeTotalを作成した際の情報を元に、自動的にHogeを集計するプログラムを生成します。そのため、抽象(abstract)メソッドとして宣言し、戻り値は必ず集計モデルでなければなりません。

###4.6.5. グループ整列演算子の実装例
グループ整列演算子は、「GroupSort[^22](#ft_22)」注釈を付与したメソッドを宣言します。「リスト グループ整列演算子の例」は、Hogeクラスのモデルオブジェクトをプロパティnameでグループ化し、さらにプロパティageの昇順で並べたリストを引数に受け取ったのちに、そのリストの先頭と末尾の要素をそれぞれ別の出力 (first, last) に渡すような例です。

**リスト グループ整列演算子の例**
```java
public abstract class ExampleOperator {

    /**
     * レコードHogeを名前ごとに年齢の若い順に並べ、先頭と末尾だけをそれぞれ結果に流す。
     * @param joined グループごとのリスト
     * @param first グループごとの先頭要素
     * @param last グループごとの末尾要素
     */
    @GroupSort
    public void firstLast(
            @Key(group = "name", order = "age ASC") List<Hoge> hogeList,
            Result<Hoge> first,
            Result<Hoge> last) {
        first.add(hogeList.get(0));
        last.add(hogeList.get(hogeList.size() - 1));
    }
    ...
}
```

メソッドの引数に指定している「Result[^23](#ft_23)」は、この演算子の出力を表しています[^24](#ft_24)。また、注釈「Key」の要素「order」は、要素の整列順序を表しています。

###4.7. 演算子のテスト
演算子のテストは、通常のJavaメソッドをテストする方法でテストして下さい。なお、フレームワークAPIを利用したメソッドをテストする場合、フレームワークAPIをモックに差し替えてテストすることも可能です。

###4.8. 演算子のビルド
Asakusa Frameworkが提供するアーキタイプから生成したEclipseプロジェクト上では、通常のJavaを使った開発と同様、ソースを記述するとインクリメンタルビルドによって演算子のコンパイルが自動的に行われるほか、注釈プロセッサによって演算子用のJavaソースが以下のディレクトリに自動生成されます。

* <プロジェクトのルート>/target/generated-sources/annotations

注釈プロセッサによって、演算子を組み合わせてフローを構築するためのファクトリークラス(演算子ファクトリクラス)と、演算子クラスの実装を提供する実装クラスの2つが自動的に生成されます。そのとき、演算子ファクトリクラスは、元の演算子クラスの末尾に"Factory"を付与した名前のクラスで、実装クラスは同様に"Impl"を付与した名前のクラスとなります。

#<a name="chapter_5"></a>5. フロー部品の作成
フロー部品は、前章(4)の演算子を組み合わせて、より複雑な演算子として機能します。また、論理的に意味のある単位でフロー部品を構築することで、再利用性やテスト性の高いシステム構築を行えるようにすることを狙いとしています。

##5.1. フロー部品クラスの作成
それぞれのフロー部品は、FlowDescription[^25](#ft_25)を継承したJavaのクラス(フロー部品クラス)として宣言します[^26](#ft_26)。また、フロー部品であることを表すために、クラスの注釈として「FlowPart[^27](#ft_27)」を指定します。

**リスト フロー部品クラスの作成例**
```java
package com.example.flowpart;

import com.asakusafw.vocabulary.flow.*;

@FlowPart
public class ExampleFlowPart extends FlowDescription {
    ...
}
```

なお、それぞれのフロー部品クラスは、末尾の名前が"flowpart"であるようなパッケージ[^28](#ft_28)に配置することを推奨しています。

##5.2. コンストラクタの作成
フロー部品の入出力は、フロー部品クラスのコンストラクタで宣言します。このコンストラクタはpublicコンストラクタとして宣言し、次のような型の仮引数を宣言します。

* フロー部品への入力を表す`In<T>`[^29](#ft_29)
  * 型引数には入力されるデータモデルクラスの型を指定する
* フロー部品からの出力を表す`Out<T>`[^30](#ft_30)
  * 型引数には出力するデータモデルクラスの型を指定する
* その他、フロー部品のパラメータを表す以下のいずれかの型
  * プリミティブ型
  * int型
    
ここで入出力を表す引数を宣言した場合、それらはこのフロー部品を表す演算子の入出力になります。それぞれの入出力の名前には仮引数の名前が利用され、入出力の型は仮引数の型と同じものになります。

なお、「リスト フロー部品のコンストラクタの作成例」のように、コンストラクタの引数と同名のインスタンスフィールドをフロー部品クラスに作成し、コンストラクタの引数をフィールドに代入するとよいでしょう。

**リスト フロー部品のコンストラクタの作成例**
```java
package com.example.flowpart;

import com.asakusafw.vocabulary.flow.*;

@FlowPart
public class ExampleFlowPart extends FlowDescription {
    private In<Hoge> in;
    private Out<Hoge> out;
    private int param;
    public ExampleFlowPart(In<Hoge> in, Out<Hoge> out, int param) {
        this.in = in;
        this.out = out;
        this.param = param;
    }
    ...
}
```

##5.3. フロー部品メソッドの作成
フロー部品の内容は、FlowDescriptionクラスのdescribeメソッドをオーバーライドして記述します。このメソッドの中には、フロー部品のコンストラクタに指定された入出力と作成した演算子を接続して、フロー部品内部のデータフローを構築するようなプログラムを書きます。

**リスト フロー部品メソッドのテンプレート**
```java
...
@FlowPart
public class ExampleFlowPart extends FlowDescription {
    ...
    @Override
    public void describe() {
        // ここにデータフローを記述する
    }
}
```

###5.3.1. 演算子をインポートする
EclipseなどのIDEを利用している場合は特に不要かもしれませんが、利用する演算子クラスがあらかじめ分かっている場合には、それらのクラスをインポート宣言で指定しておくと作業が進めやすくなります。インポートしておくべき演算子の情報は、以下の通りです。

* 利用する演算子ファクトリ (...Factory)
* 利用する演算子ファクトリの内部クラス (...Factory.*)

つまり、"com.example.operator.ExampleOperator"というクラスを利用している場合には、「リスト フロー部品に必要な演算子のインポート」のようなインポート宣言を書いておくとよいでしょう。

**リスト フロー部品に必要な演算子のインポート**
```java
import (データモデルクラスなど);
import com.example.operator.ExampleOperatorFactory;
import com.example.operator.ExampleOperatorFactory.*;
import com.asakusafw.vocabulary.flow.*;
```

###5.3.2. 演算子ファクトリを用意する
まずは、演算子のビルド結果として生成された演算子ファクトリをインスタンス化します。

演算子ファクトリは、元となった演算子メソッドと同じ名前のメソッドをそれぞれ持っていて、それらにフロー部品への入力や、他の演算子からの出力を引数として渡します。するとそれらは演算子への入力としてみなされ、演算子を表すオブジェクトがメソッドの戻り値として返されます。この時の型は演算子ファクトリクラスの内部クラスで、名前はメソッド名をクラス名の形式に変換したもの[^31](#ft_31)になります。

また、Asakusa FrameworkはCoreOperatorFactory[^32](#ft_32)という組み込みの演算子ファクトリも提供しています。これは、4.1で「基本」として紹介している演算子オブジェクトを生成します。

**リスト 演算子ファクトリの生成例**
```java
@Override
public void describe() {
    CoreOperatorFactory core = new CoreOperatorFactory();
    ExampleOperatorFactory example = new ExampleOperatorFactory();
}
```

###5.3.3. 入力と演算子を接続する
フロー部品のコンストラクタに指定されたInオブジェクトを、演算子ファクトリのメソッドの引数として渡すと、フロー部品に入力されたデータを、その演算子で処理することができます。このとき、入力されるデータの種類と、演算子に入力できるデータの種類は一致していなければなりません。

**リスト 入力と演算子を接続する例**
```java
private In<Hoge> in;

@Override
public void describe() {
    ExampleOperatorFactory example = new ExampleOperatorFactory();
    Update update = example.update(in);
}
```

###5.3.4. 演算子と演算子を接続する
演算子ファクトリの各メソッドが返すオブジェクトは、それぞれ対応する演算子を表しています。このオブジェクトは演算子の出力に対応する公開フィールドを持っていて、これらを他の演算子の入力[^33](#ft_33)に接続することで演算子を組み合わせて複雑な処理を表現します。なお、接続した入出力はそれぞれ同じデータの種類でなければなりません。

**リスト 演算子同士を接続する例**
```java

private In<Hoge> in;

@Override
public void describe() {
    ExampleOperatorFactory example = new ExampleOperatorFactory();
    Update update = example.update(in);
    Branch branch = example.branch(update.out);
}
```

###5.3.5. 演算子と出力を接続する
フロー部品の結果を出力する際には、コンストラクタに指定されたOutオブジェクトのadd()メソッドの引数に、それぞれの演算子の出力を渡します。こうすることで、その演算子の出力結果がそのままフロー部品の出力結果となります。このとき、両者の出力は同じデータの種類でなければなりません。

なお、それぞれの演算子の出力は、いずれかの演算子への入力、またはフロー部品からの出力と接続されている必要があります。不要な演算子の出力がある場合、CoreOperatorFactory.stop()メソッド[^34](#ft_34)を利用して明示的にその出力を利用しないことをコンパイラに指示する必要があります。

**リスト 演算子と出力を接続する例**
```java
private In<Hoge> in;
private In<Hoge> out;

@Override
public void describe() {
    CoreOperatorFactory core = new CoreOperatorFactory();
    ExampleOperatorFactory example = new ExampleOperatorFactory();
    Update update = example.update(in);
    Branch branch = example.branch(update.out);
    out.add(branch.ok);
    core.stop(branch.ng);
}
```

###5.4. フロー部品の実装例
フロー部品の単純な例を示します。これは、マスタ分岐演算子で不正なデータを取り除いたのちに、単純集計演算子でマスタごとの合計を計算しています。また、合計を計算した結果は変換演算子で別のテーブルモデルに変換しています。

このフロー部品の完全なコードは、サンプルプロジェクト「example-tutorial」にあります。「リスト フロー部品の例」はそのうち、フロー部品のみを掲載しています。

**リスト フロー部品の例**
```java
package com.example.tutorial.flowpart;

import com.example.tutorial.operator.TutorialOpFactory;
import com.example.tutorial.operator.TutorialOpFactory.*;

import com.asakusafw.vocabulary.flow.*;
import com.asakusafw.vocabulary.flow.util.*;
import com.example.tutorial.model.table.model.*;

@FlowPart
public class TutorialFlow extends FlowDescription {

    private In<OrderDetail> orderIn;

    private In<ItemInfo> itemIn;

    private Out<OrderDetail> orderOut;

    private Out<OrderAmount> resultOut;
    
    // チュートリアル用の演算子ファクトリと組込みのファクトリを作成
    private TutorialOpFactory op = new TutorialOpFactory();
    private CoreOperatorFactory core = new CoreOperatorFactory();
    
    /**
     * コンストラクタ。
     * @param orderIn 処理対象の注文明細
     * @param itemIn 商品マスタ
     * @param orderOut 処理結果の注文明細
     * @param resultOut 集計結果
     */
    public TutorialFlow(
            In<OrderDetail> orderIn, In<ItemInfo> itemIn,
            Out<OrderDetail> orderOut, Out<OrderAmount> resultOut) {
        this.orderIn = orderIn;
        this.itemIn = itemIn;
        this.orderOut = orderOut;
        this.resultOut = resultOut;
    }

    @Override
    protected void describe() {
        // まずは明細と商品マスタを結合
        Join join = op.join(itemIn, orderIn);
        
        // 結合に失敗したものはエラーフラグを立てて終了させておく
        SetStatus missing = op.setStatus(join.missed, "商品不明");
        orderOut.add(missing.out);
        
        // 結合に成功したものは注文ごとに集計
        Sum sum = op.sum(join.joined);
        
        // そのままでは使えないので、テーブルモデルに変換して出力
        ToAmount result = op.toAmount(sum.out);
        resultOut.add(result.out);
        
        // 不要な出力を除去
        core.stop(result.original);
    }
}
```

##5.5. フロー部品のビルド
演算子と同様に、フロー部品もEclipse上でソースを記述すると通常のJavaクラスのコンパイルが行われるほか、注釈プロセッサによって演算子用のJavaソースが以下のディレクトリに自動生成されます。

* <プロジェクトのルート>/target/generated-sources/annotations

注釈プロセッサによって、演算子と同様に演算子ファクトリクラスが生成されます[^35](#ft_35)。この演算子ファクトリは「create」という名前のメソッドが一つだけ宣言されていて、他の演算子ファクトリのメソッドと同様に利用できます。

##5.6. フロー部品のテスト
フロー部品のテスト作成は、以下2つの作業を行います。

* フロー部品のテストデータ（入力データ、および期待される出力データ）作成
* フロー部品のテストクラス（テストメソッド）作成

###5.6.1. フロー部品のテストデータ作成
フロー部品の入力データと、入力データに対してフロー部品が処理した結果の期待値を、Asakusa Frameworkが提供するテストデータ定義シート（Excel形式）に定義します。これは、DBUnitによるExcelを使ったテストと似ていますが、テストデータ定義シートは1つのテーブルに対して1つのExcelファイルが対応しており、テスト条件が細かく設定可能となっています。

###5.6.1.1. テストデータ定義シートの生成と配置
テストデータ定義シートは、『3.4 モデルジェネレータの実行』に示す方法でモデルクラスを作成した際に、以下の場所に作成されています。

* <プロジェクトのルート>/target/excel/<テーブル名>.xls

上記のファイルを、任意の場所にコピーして、テストデータを編集します。なお、テストデータ定義シートを以下の規約に従って配置すると、後述するテストクラス作成時にフレームワークが自動的にこのテストデータ定義シートを参照するため便利です。

* <プロジェクトのルート>/src/test/data/excel/ <テストクラス名（パッケージ部分除く）>/<テストメソッド名>

###5.6.1.2. 既存のレコードデータからテストデータ定義シートを生成
データベースに格納されているレコードデータを反映した状態で、テストデータ定義シートを作成することもできます。

これには、以下のようにMavenコマンドを使用します。
```sh
$ mvn exec:java -Dexec.mainClass=com.asakusafw.testtools.templategen.Main -Dexec.classpathScope=test \
   -DASAKUSA_TESTTOOLS_CONF=src/test/resources/testtools.properties \
   -DASAKUSA_MODELGEN_PACKAGE=example.modelgen \
   -Dexec.arguments=EX1
```

ASAKUSA_MODELGEN_PACKAGEにはモデルクラスのパッケージ名、exec.argumentsには生成対象のテーブル名を指定します。上記の例ではモデルクラスのパッケージ名に「example.modelgen」、生成対象テーブル名に「EX1」を指定しています。

本コマンド実行時に指定したテーブルにレコードデータが存在した場合、テーブルのレコードデータがテストデータ定義シートに入力データ、および期待値データに反映された状態で生成されます。なお本コマンドはモデルジェネレータの実行時とは異なりモデル生成用のDDLをデータベースに反映しないため、古いDDLに対してテストデータ定義シートを作成しないよう注意して下さい。

###5.6.1.3. テストデータ定義シートの編集
テストデータ定義シートはExcelブック形式です。テストデータ定義シートの編集にはExcelを使用します。

テストデータ定義シートには、以下の3つのシートが含まれます。

* 「入力データ」シート ： フロー部品（およびジョブフロー、バッチ）の入力データを定義します。
* 「出力データ」シート ： フロー部品（およびジョブフロー、バッチ）が入力データに基づいて処理を行った結果、期待される状態の値を定義します。
* 「テスト条件」シート ： 出力データに対して、テスト結果の比較条件を詳細に定義します。

###5.6.1.4 入力データシート/出力データシート
入力データシートと出力データシートは、１行目に指定したテーブルの各カラムの名称が入り、2行目以降に入力データと出力データ（テスト結果の期待値）を記述します。

前述の「5.6.1.2. 既存のレコードデータからテストデータ定義シートを生成」び手順に従ってテストデータ定義シートを生成した場合には、入力データと出力データシートには生成対象テーブルの値が反映された状態となります。このため、出力データシートにはフロー部品（およびジョブフロー、バッチ）が処理した結果の差分のみを編集することでテストデータを作成することができます。

* **入力データシート/出力データシートを編集する際の注意点**
    * テストデータを定義したセルには、必ず罫線を合わせて付けて下さい。罫線が存在しない場合、条件によっては正しくテストデータを取り扱うことができません。
    * Excelシート上数値のみの値を入力し、これを文字列として扱い場合はExcel上で値に「'」（シングルクォート）を先頭に追加して下さい。

###5.6.1.5 テスト条件シート
テスト条件シートでは、テスト結果の検証条件を細かく指定します。  
テスト条件シートで編集可能な項目（白色のセル部分）について、以下に説明します。

* 比較条件（テーブル単位）： テーブル全体に対するデータ比較条件を、以下の項目から選択します。
  * 検査なし ： 入力データの定義を使用するが出力データの検査は行わない、あるいは検査ロジックを独自に実装する場合に指定します。
  * 部分一致 ： 出力データのシートのレコードがテスト結果データに存在すればテスト結果OKとなります。出力データのシートに定義したレコード以外のデータがテスト結果データに存在しても構いません。
  * 完全一致 ： 出力データのシートのレコードと、テスト結果データのレコード数が一致しているときにテスト結果OKとなり、出力データのシートに定義したレコード以外のデータがテスト結果データに存在した場合、テスト結果NGとなります。

* KEY（キーカラム） ： 出力データのシートとテスト結果データの突合に使用するカラムです。テストデータ定義シートを生成した時点ではテーブルのPKが指定されていますが、PKにSIDを使用するようなテーブルの場合、期待値と実際値を紐付けることができないため、PKの代わりレコードを識別可能なキーカラムを指定します。
  * キーカラムは複数指定可能です。
  * キーカラムに指定したカラムにNULL値が入っていた場合、テスト結果検証時にエラーとなります。

* 比較条件（カラム単位）： カラム単位のデータ比較条件を、以下の項目から選択します。
  * 検査対象外 ： 指定されたカラムは、比較の対象外となります。
  * 完全一致 ： 出力データシートの値と、テスト結果データの値が完全に一致したときにテスト結果OKとなります。
  * 部分一致 ： 出力データシートの値に対して、テスト結果データの値の一部が一致したときにテスト結果OKとなります。文字列型以外のカラムに指定することはできません。
  * 現在時刻 ： テスト結果データの値がテスト開始時刻からテスト終了時刻の間であればテスト結果OKとなります。時刻型以外のカラムに指定することはできません。
  * 現在日 ： テスト結果データの値がテスト開始日の0:00以上、かつテスト終了日の翌日0:00未満の間であればテスト結果OKとなります。日時型以外のカラムに指定することはできません。

* NULL値 ： テスト結果データの値がNULLであった場合の比較条件を、以下の項目から選択します。
  * 通常比較 ： 出力データシートで定義した値通りの比較になります。
  * 常にOK ： テスト結果は常にOKとなります。
  * 常にNG ： テスト結果は常にNGとなります。
  * NULLでなければ常にOK ： テスト結果データがNULL以外の場合、テスト結果がOKとなります。
  * NULLでなければ常にNG ： テスト結果データがNULL以外の場合、テスト結果がNGとなります。
    
###5.6.2. フロー部品のテストクラス作成
フロー部品のテストは、基本的にはJUnitを使った通常のJavaメソッドをテストする方法と同様にテストを作成しますが、フロー部品の実行部分は、フレームワークが提供するAPI（テストドライバ）を使用します。

###5.6.2.1. フロー部品用テストドライバ
フロー部品をテストクラスから実行するためには、フロー部品用のテストドライバクラス「FlowPartTestDriver[^36](#ft_36)」を使用します。FlowPartTestDriverが提供する主なメソッド[^37](#ft_37)を以下に示します。

* `FlowPartTestDriver()`：テストドライバを生成します。
    * 引数なしのコンストラクタは、テストで使用するテストデータ定義シートを、以下の場所から取得します。<br><プロジェクトのルート>/src/main/data/excel/<テストクラス名（パッケージ部分除く）>/<テストメソッド名>
* `FlowPartTestDriver(List<File> testDataFileList)`：テストドライバを生成します。
    * Fileクラスのリストを指定するコンストラクタは、テストで使用するテストデータ定義シートのパスを個別に指定することができます。
* `void runTest(FlowDescription flowDescription)`：引数で指定したフロー部品を使ってテストを実行します。
* `<T> In<T> createIn(Class<T> modelType)`：フロー部品の入力となる、データモデルクラスを指定します。
    * なお引数にString型(テーブル名)をとる同名のメソッドも存在しますが、こちらのメソッドの使用を推奨します。
* `<T> In<T> createIn(Class<T> modelType, excelFileName)`：フロー部品の入力オブジェクトを生成します。
    * フロー部品の入力に同一モデル（テーブル）が複数存在する場合には、第2に引数に入力となるテストデータ定義シートを指定します。
* `<T> Out<T> createOut(Class<T> modelType)`：フロー部品の出力となる、データモデルクラスを指定します。
    * なお引数にString型(テーブル名)をとる同名のメソッドも存在しますが、こちらのメソッドの使用を推奨します。
* `<T> Out<T> createOut(Class<T> modelType, excelFileName)`：フロー部品の出力となる、データモデルクラスに対応するテーブル名を指定します。
    * フロー部品の出力に同一モデル（テーブル）が複数存在する場合には、第2に引数に期待値を定義したテストデータ定義シートを指定します。
    * なお、このメソッドを使用する場合、期待値用のテストデータ定義シートは入力用のテストデータ定義シートのサブディレクトリに配置する必要があります。

###5.6.2.2. フロー部品用テストクラスの例
フロー部品用テストクラス（テストメソッド）の例を以下に示します。

* 以下の例では、テストドライバを引数なしで生成しているため、テストデータ定義シートを以下に配置しています。
  * <プロジェクトのルート>/src/main/data/excel/ExFlowPartTest/testExample/EX1.xls

**リスト フロー部品用テストクラスの作成例**
```java
public class ExFlowPartTest {
    @Test
    public void testExample() throws Throwable {

        FlowPartTestDriver driver = new FlowPartTestDriver();
        In<Ex1> in = driver.createIn(Ex1.class);
        Out<Ex1> out = driver.createOut(Ex1.class);

        FlowDescription flowDesc = new ExFlowPart(in, out);

        driver.runTest(flowDesc);
    }
}
```

基本的なフロー部品用テストメソッドは、以下の流れで処理を記述します。

1. テストデータ定義シートのファイルパスを指定して、FlowPartTestDriverを生成する。
2. テストデータの入出力に使用するデータモデル用テーブル名を指定し、入出力インターフェースを生成する。
3. 2.で生成した入出力インターフェースと、フロー部品用のパラメータを指定して、フロー部品を生成する。
4. 3で生成したフロー部品を指定して、テストを実行する。

###5.6.3. フロー部品用テストクラスの実行
フロー部品用テストクラスは、通常のJUnitテストクラスと同じ方法で実行することができます。テストを実行すると、指定したテストデータ定義シートに基づいてテスト結果が検証されます。

#<a name="chapter_6"></a>6.	ジョブフローの作成
ジョブフローは演算子(4)やフロー部品(5)を組み合わせて、より大きな処理を記述するための構造です。また、ジョブフローは外部システムと連携するインポータ(6.1)とエクスポータ(6.2)という仕組みを利用して、アトミックな処理単位を実現できるように設計されています。

複雑な処理を記述する場合、ジョブフローは組み込みの演算子を直接利用せずに、フロー部品のみを組み合わせて処理を記述することを推奨しています。これは、ジョブフローそのものはあまり再利用性を考慮していないという理由と、ジョブフローに細かい演算子を利用しすぎると処理全体の見通しが悪くなるという理由からです。

##6.1. インポータの利用
インポータは外部システムのデータをHadoopクラスタにロードするための仕組みです。現在のところ、Asakusa Frameworkはインポータとして外部のMySQLデータベースと連携する「Asakusa ThunderGate」（以下「ThunderGate」）というモジュールを提供しています。ThunderGateを利用すると、MySQLデータベースのテーブルからデータをロードし、ジョブフローの中でそのデータを処理することができます。

このThunderGateを利用してインポート処理を行うには、「リスト ThunderGateを利用したインポート処理の記述例」のように「DbImporterDescription[^38](#ft_38)」を継承したクラス(インポート処理記述クラス)を作成[^39](#ft_39)し、必要なメソッドをオーバーライドします。DbImporterDescriptionに指定するメソッドを以下に示します。

* `String getTargetName()`：必須：インポータが使用するターゲット名（データソースを表す識別子）を戻り値に指定します。
    * インポータは実行時に $ASAKUSA_HOME/bulkloader/conf 配下に配置した[ターゲット名]-jdbc.properties に記述されたデータベース接続情報定義ファイルを使用してデータベースに対するアクセスを行います。
    * 開発環境上では、デフォルトでasakusa-jdbc.properties が用意されています。任意のデータソース名を使用する場合は、上記に記したディレクトリ配下にデータベース接続情報定義ファイルを追加で作成して下さい。
* `Class<?> getModelType()`：必須：インポータが処理対象とするモデルオブジェクトの型を表すクラスを戻り値に指定します。
    * インポータは実行時にモデルクラスを作成する元となったテーブル名に対してインポート処理を行います。
* `LockType getLockType()`：必須：インポータの処理時に行われるロックの種類を戻り値に指定します。
    * 指定可能なロック種別についてはcom.asakusafw.vocabulary.bulkloader.BulkLoadImporterDescription.LockType のJavaDocを参照して下さい。
* `String getWhere()`：任意：インポータが利用する抽出条件をSQLの条件式で指定します。
    * 指定する文字列はMySQL形式の"WHERE"以降の文字列である必要があります。
* `DataSize getDataSize()`：任意：インポートするデータのおおよそのサイズを指定します。
    * コンパイラはこのデータサイズをヒントに実行計画を作成します。

以下の例では、テーブルモデルクラスHogeに対応するテーブルの全データをロードして、その際にテーブルロックを取得します。

**リスト ThunderGateを利用したインポート処理の記述例**
```java
public class HogeFromDb extends DbImporterDescription {

    public String getTargetName() {
        return "asakusa";
    }

    public Class<?> getModelType() {
        return Hoge.class;
    }

    public LockType getLockType() {
        return LockType.TABLE;
    }
}
```

##6.2. エクスポータの利用
エクスポータはインポータの逆で、Hadoopクラスタ上での計算結果を、外部システムにロードするための仕組みです。現在、Asakusa Frameworkでは「ThunderGate」モジュールが利用可能です。

ThunderGateを利用してエクスポート処理を行うには、「リスト ThunderGateを利用したエクスポート処理の記述」のように「DbExporterDescription[^40](#ft_40)」を継承したクラス(エクスポート処理記述クラス)を作成[^41](#ft_41)し、必要なメソッドをオーバーライドします。DbExporterDescriptionに指定するメソッドを以下に示します。

* `String getTargetName()`：必須：エクスポータが使用するターゲット名（データソースを表す識別子）を戻り値に指定します。
    * 利用方法はインポータのgetTargetName()と同様です。
* `Class<?> getModelType()`：必須：エクスポータが処理対象とするモデルオブジェクトの型を表すクラスを戻り値に指定します。
    * エクスポータは実行時にモデルクラスを作成する元となったテーブル名に対してエクスポート処理を行います。

この例では、テーブルモデルクラスHogeに対応するテーブルに対して、Hadoopでの処理結果を書き戻します。

**リスト ThunderGateを利用したエクスポート処理の記述**
```java
public class HogeIntoDb extends DbExporterDescription {

    public Class<?> getModelType() {
        return Hoge.class;
    }
}
```

##6.3. ジョブフロークラスの作成
それぞれのジョブフローは、フロー部品と同様にFlowDescription[^42](#ft_42)を継承したJavaのクラス(ジョブフロークラス)として宣言します[^43](#ft_43)。ただしジョブフローであることを表すために、クラスの注釈として「JobFlow[^44](#ft_44)」を指定し、要素「name」にこのジョブフローの名前[^45](#ft_45)を指定します。

**リスト ジョブフロークラスの作成例**
```java
package com.example.jobflow;

import com.asakusafw.vocabulary.flow.*;

@JobFlow(name = "example")
public class ExampleJobFlow extends FlowDescription {
    ...
}
```

なお、それぞれのジョブフロークラスは、末尾の名前が"jobflow"であるようなパッケージ[^46](#ft_46)に配置することを推奨しています。

##6.4. コンストラクタの作成
ジョブフローの入出力は、ジョブフロークラスのコンストラクタで宣言します。このコンストラクタはpublicコンストラクタとして宣言し、次のような型の仮引数を宣言します。

* ジョブフローへの入力を表す`In<T>`
  * 型引数には入力されるデータモデルクラスの型を指定する
  * インポート処理記述を注釈「Import[^47](#ft_47)」で指定する
* ジョブフローからの出力を表す`Out<T>`
  * 型引数には出力するデータモデルクラスの型を指定する
  * エクスポート処理記述を注釈「Export[^48](#ft_48)」で指定する
    
上記はフロー部品と似た構成ですが、インポートやエクスポートの指定が必要な点や、入出力以外の引数を宣言できない点が異なっています。なお、注釈「Import」および「Export」には、それぞれ名前[^49](#ft_49)と処理記述クラスを指定します。

なお、「リスト ジョブフローのコンストラクタの作成例」のように、コンストラクタの引数と同名のインスタンスフィールドをフロー部品クラスに作成し、コンストラクタの引数をフィールドに代入するとよいでしょう。

**リスト ジョブフローのコンストラクタの作成例**
```java
package com.example.flowpart;

import com.asakusafw.vocabulary.flow.*;

@JobFlow(name = "example")
public class ExampleJobFlow extends FlowDescription {
    private In<Hoge> in;
    private Out<Hoge> out;
    public ExampleFlowPart(
            @Import(name = "hoge", description = HogeFromDb.class)
            In<Hoge> in,
            @Export(name = "hoge", description = HogeIntoDb.class)
            Out<Hoge> out) {
        this.in = in;
        this.out = out;
    }
    ...
}
```

##6.5. ジョブフローメソッドの作成
ジョブフローの内容は、FlowDescriptionクラスのdescribeメソッドをオーバーライドして記述します。このメソッドの中にはフロー部品と同様に、指定された入出力と作成した演算子を接続して、ジョブフロー全体のデータフローを構築するようなプログラムを書きます(リスト ジョブフローのテンプレート)。

**リスト ジョブフローのテンプレート**
```java
...
@JobFlow(name = "example")
public class ExampleJobFlow extends FlowDescription {
    ...
    @Override
    public void describe() {
        // ここにデータフローを記述する
    }
}
```

##6.6. ジョブフローの実装例
ジョブフローの単純な例を示します。ここで紹介する例の完全なコードは、サンプルプロジェクト「example-business」にあります。

まず、「リスト インポート記述の例」はSTOCKテーブルに含まれる行のうち、QUANTITYが1以上のもののみをロードする例です。また、ロード時にテーブル全体をロックします。

**リスト インポート記述の例**
```java
package com.example.business.jobflow;

import com.example.business.model.table.model.Stock;
import com.asakusafw.vocabulary.bulkloader.DbImporterDescription;

public class StockFromDb extends DbImporterDescription {
    @Override
    public Class<?> getModelType() {
        return Stock.class;
    }
    @Override
    public String getWhere() {
        // 在庫が1個以上ないと計算しても無駄
        return "QUANTITY > 0";
    }
    @Override
    public LockType getLockType() {
        // テーブル全体をロックしておく
        return LockType.TABLE;
    }
}
```

次に、「リスト エクスポート記述の例」はHadoopでの処理内容をSTOCKテーブルに書き戻す例です。テーブルモデルクラスである「Stock」を指定するだけで、その他の情報はクラスの情報を元に自動的に計算します。

**リスト エクスポート記述の例**
```java
package com.example.business.jobflow;

import com.example.business.model.table.model.Stock;
import com.asakusafw.vocabulary.bulkloader.DbExporterDescription;

public class StockToDb extends DbExporterDescription {
    @Override
    public Class<?> getModelType() {
        return Stock.class;
    }
}
```

最後に、「リスト ジョブフロー記述の例 (一部)」はジョブフローの例です。メソッド「describe」の書き方はフロー部品のものとほぼ同様なので省略していますが、インポート記述やエクスポート記述を指定しているところはフロー部品と異なっています。また、このジョブフローの名前は「stock」です。

**リスト ジョブフロー記述の例 (一部)**
```java
package com.example.business.jobflow;

import com.example.business.model.table.model.*;
import com.example.business.operator.StockOpFactory;
import com.example.business.operator.StockOpFactory.*;
import com.asakusafw.vocabulary.flow.*;
import com.asakusafw.vocabulary.flow.util.CoreOperatorFactory;

@JobFlow(name = "stock")
public class StockJob extends FlowDescription {
    private In<Shipment> shipmentIn;
    private In<Stock> stockIn;
    private Out<Shipment> shipmentOut;
    private Out<Stock> stockOut;
    /**
     * コンストラクタ。
     * @param shipmentIn 処理対象の注文情報
     * @param stockIn 処理対象の在庫情報
     * @param shipmentOut 処理結果の注文情報
     * @param stockOut 処理結果の在庫情報
     */
    public StockJob(
            @Import(name = "shipment", description = ShipmentFromDb.class)
            In<Shipment> shipmentIn,
            @Import(name = "stock", description = StockFromDb.class)
            In<Stock> stockIn,
            @Export(name = "shipment", description = ShipmentToDb.class)
            Out<Shipment> shipmentOut,
            @Export(name = "stock", description = StockToDb.class)
            Out<Stock> stockOut) {
        this.shipmentIn = shipmentIn;
        this.stockIn = stockIn;
        this.shipmentOut = shipmentOut;
        this.stockOut = stockOut;
    }

    @Override
    protected void describe() {
        // (省略)
    }
}
```

##6.7. ジョブフローのビルド
Eclipse上では、通常のJavaを使った開発と同様、ソースを記述するとインクリメンタルビルドによってジョブフローのビルドが自動的に行われます。ジョブフローには、演算子やフロー部品のような注釈プロセッサによるJavaソースコードの自動生成はありません。

##6.8. ジョブフローのテスト
ジョブフローのテストは、フロー部品のテストとほぼ同じ流れでテストを行います。

###6.8.1. ジョブフローのテストデータ作成
ジョブフローのテストデータ作成方法は、フロー部品のテストデータ作成方法と同じく、テストデータ定義シートを作成することで行います。詳しくは、『5.6.1 フロー部品のテストデータ作成』を参照して下さい。

###6.8.2. ジョブフローのテストクラス作成
ジョブフローをテストクラスから実行するためには、フロー部品用のテストドライバクラス「JobFlowTestDriver[^50](#ft_50)」を使用します。JobFlowTestDriverが提供する主なメソッド[^51](#ft_51)を以下に示します。

* `JobFlowTestDriver()`：テストドライバを生成します。
    * 引数なしのコンストラクタは、テストで使用するテストデータ定義シートを、以下の場所から取得します。
    * <プロジェクトのルート>/src/main/data/excel/<テストクラス名（パッケージ部分除く）>/<テストメソッド名>
* `JobFlowTestDriver (List<File> testDataFileList)`：テストドライバを生成します。
    * Fileクラスのリストを指定するコンストラクタは、テストで使用するテストデータ定義シートのパスを個別に指定することができます。
    * ジョブフローの実行には、「バッチID」を指定する必要があります。ここで示すコンストラクタを使った場合、バッチIDは固定で「bid」が使用されます。コンストラクタには「バッチID」を引数に指定するものも用意していますが、通常は使用する必要はありません。
* `void runTest(FlowDescription flowDescription)`：引数で指定したジョブフロークラスを使ってテストを実行します。

###6.8.2.1. ジョブフロー用テストクラスの例
ジョブフロー用テストクラス（テストメソッド）の例を以下に示します。

* 以下の例では、テストドライバを引数なしで生成しているため、テストデータ定義シートを以下に配置しています。
  * <プロジェクトのルート>/src/main/data/excel/ExJobFlowTest/testExample/EX1.xls

**リスト ジョブフロー用テストクラスの作成例**
```java
public class ExJobFlowTest {
    @Test
    public void testExample() throws Throwable {
        JobFlowTestDriver driver = new JobFlowTestDriver();
        driver.runTest(ExJobFlow.class);
    }
}
```

基本的なジョブフロー用テストメソッドは、以下の流れで処理を記述します。

1. テストデータ定義シートのファイルパスを指定して、JobFlowTestDriverを生成する。
2. テスト対象のジョブフロークラスを指定して、テストを実行する。

###6.8.3. ジョブフロー用テストクラスの実行
ジョブフロー用テストクラスは、フロー部品のテスト同様。通常のJUnitテストクラスと同じ方法で実行することができます。
テストを実行すると、指定したテストデータ定義シートに基づいてテスト結果が検証されます。

##6.9. ThunderGateの拡張機能
###6.9.1. 補助インポータの利用
補助インポータは、１つのジョブフロー中に通常のインポート／エクスポート処理を行うデータベースとは別のデータベースからデータをインポートする際に使用するインポータです。

通常のインポータはデータの更新を前提としてロック取得（排他制御）の指定を行いますが、補助インポータは指定したテーブルに対してデータを参照のみを行います。つまり、補助インポータを利用すると、「他のデータベースからマスタデータなどの参照データを読み出せる」ということになります[^52](#ft_52)。

補助インポータを使用してインポート処理を行うには、「リスト 補助インポータの動作を定義するクラスの例」のように「SecondaryImporterDescription[^53](#ft_53)」を継承したクラス(インポート処理記述クラス)を作成し、必要なメソッドをオーバーライドします。SecondaryImporterDescriptionに指定するメソッドを以下に示します。

* `String getTargetName()`：必須：補助インポータが使用するターゲット名（データソースを表す識別子）を戻り値に指定します。
    * 通常のインポータとは異なるターゲット名を指定します。補助インポータ実行時にはターゲット名に対応するデータベース接続情報定義ファイルを配置しておく必要があります。
    * データベース接続情報定義ファイルの定義方法は通常のインポータと同様です。
* `Class<?> getModelType()`：必須：補助インポータが処理対象とするモデルオブジェクトの型を表すクラスを戻り値に指定します。
    * 利用方法は通常のインポータと同様です。
* `String getWhere()`：任意：補助インポータが利用する抽出条件をSQLの条件式で指定します。
    * 利用方法は通常のインポータと同様です。

**リスト 補助インポータの動作を定義するクラスの例**
```java
/**
 * 補助インポータの動作を定義する。
 */
public class SecondaryImporterExample extends SecondaryImporterDescription {

    @Override
    public String getTargetName() {
        return "target2";
    }

    @Override
    public Class<?> getModelType() {
        return Ex2.class;
    }

    // 補助インポータはgetLockType()をオーバーライドできない。
}
```

以下は補助インポータを利用する場合の注意点です。

* 補助インポータでないインポータのターゲットは、ジョブフロー中で1種類までです
  * 「DbImporterDescription」を使う場合、「getTargetName()」はジョブフロー中で全て同じものにしてください
* エクスポータのターゲットは、通常のインポータと同じターゲットにしてください
  * 通常のインポータでターゲットAを指定し、エクスポータと補助インポータにターゲットBを指定、のようなことはできません

通常の開発では、「バッチからは参照専用のデータベース」というものを決めてしまって、そこからデータを参照する場合には「SecondaryImporterDescription」を利用する、という運用を推奨します[^54](#ft_54)。

###6.9.2. 重複チェックつきエクスポータの利用
エクスポータの拡張機能で、新しいレコードをテーブルに追加する際に、特定のカラムが同じデータが既にデータベース上にあるかどうかをチェックできます。重複データがデータベース上に既に存在する場合には、そのデータを通常のテーブルには追加せずに、かわりにエラー情報のテーブルに追加します。この機能は既存のレコードに対しては利用できず、**新しいレコードを追加する際にだけ利用できます**。

重複チェックを行う場合、まずは次のようなテーブルが必要です。

* 正常レコードを登録するテーブル
  * 重複チェック用のカラムがテーブルに存在すること
* 重複したレコードを登録するエラーテーブル
  * エラーコードを格納するカラム(CHAR/VARCHAR型)がテーブルに存在すること

この機能の利用方法を、2つのケースに分けて説明します。

###6.9.2.1. 正常テーブルよりもエラーテーブルの情報が少ない場合
正常テーブルよりもエラーテーブルの情報が少ない場合に、重複チェックを行う方法を紹介します。このとき、正常テーブルとエラーテーブルは次のような関係であるとします。

* 正常テーブル
  * 必要な業務情報やシステムカラムを含んでいる
  * 重複チェック用のカラムを含んでいる
* エラーテーブル
  * 正常テーブルの一部または全部のカラムが、同じ名前で存在する
  * さらに、エラーコードを格納するカラムが存在する (正常テーブルに含まれていなくてよい)

つまり、正常テーブルにない情報をエラーテーブルに設定したい場合[^55](#ft_55)には、この方法は利用できません。この場合には6.9.2.2を参照して下さい。上記のような状況で、重複チェックを行うには「DbExporterDescription」の代わりに「DupCheckDbExporterDescription[^56](#ft_56)」を継承したエクスポータ記述を作成します。

**リスト 重複チェックつきエクスポータの例 (1)**
```java
/**
 * 重複チェックつきエクスポータの動作を定義する (正常テーブル中心)。
 */
public class DupCheckExporterExample1 extends DupCheckDbExporterDescription {

    @Override
    public String getTargetName() {
        return "asakusa";
    }

    @Override
    public Class<?> getModelType() {
        return Ex1.class;
    }
    
    @Override
    protected Class<?> getNormalModelType() {
        return Ex1.class;
    }

    @Override
    protected Class<?> getErrorModelType() {
        return Ex1Error.class;
    }

    @Override
    protected List<String> getCheckColumnNames() {
        return Arrays.asList("VALUE");
    }

    @Override
    protected String getErrorCodeColumnName() {
        return "ERR_CODE";
    }

    @Override
    protected String getErrorCodeValue() {
        return "999";
    }
}
```

それぞれのオーバーライドしたメソッドでは、以下のように設定します。

* `getTargetName()`：エクスポータが使用するターゲット名（データソースを表す識別子）を戻り値に指定します。
    * 利用方法は通常のエクスポータやインポータと同様です。
* `getModelType()`：正常テーブルのテーブルモデルクラスを返します。
* `getNormalModelType()`：正常テーブルのテーブルモデルクラスを返します。
* `getErrorModelType()`：エラーテーブルのテーブルモデルクラスを返します。
* `getCheckColumnNames()`：重複チェックを行うカラム名の一覧を返します。
    * この値は、正常テーブルのテーブルモデルに存在するカラムを指定する必要があります。
* `getErrorCodeColumnName()`：エラーコードを格納するカラム名を返します。
    * この値は、エラーテーブルに実際に存在するカラム名である必要があります。
* `getErrorCodeValue()`：重複チェックに失敗した場合に設定されるエラーコードです。
    * この値は重複チェックに失敗したレコードがエラーテーブルに格納される際に、上記「エラーコードを格納するカラム」に自動的に設定されます。

###6.9.2.2. 正常テーブルとエラーテーブルの構造が大きく異なる場合
正常テーブルよりもエラーテーブルの情報が多い場合や、正常テーブルとエラーテーブルの構造が大きく異なる場合には、それらの両方のカラムを持つテーブルを仮に作成する必要があります。ここでは、そのようなテーブルを「ユニオンテーブル」と仮に呼ぶことにします。

このとき、ユニオンテーブル、正常テーブル、エラーテーブルは、それぞれ次のような関係にする必要があります。

* ユニオンテーブル
  * 必要な業務情報や、エラートラッキングの情報、システムカラムなど必要な情報をすべて含んでいる
  * 重複チェック用のカラムを含んでいる
* 正常テーブル
  * ユニオンテーブルの一部のカラムが、同じ名前で存在する
  * 重複チェック用のカラムを含んでいる
* エラーテーブル
  * ユニオンテーブルの一部のカラムが、同じ名前で存在する
  * さらに、エラーコードを格納するカラムが存在する (ユニオンテーブルに含まれていなくてよい)
  
また、ジョブフローやフロー部品では、ユニオンテーブルのテーブルモデルを使って処理を行います。ユニオンテーブルのテーブルモデルをエクスポートする際に、先ほどと同様に「DupCheckDbExporterDescription」を指定して、次のように書きます。

**リスト 重複チェックつきエクスポータの例 (2)**
```java
/**
 * 重複チェックつきエクスポータの動作を定義する (ユニオンテーブル)。
 */
public class DupCheckExporterExample2 extends DupCheckDbExporterDescription {

    @Override
    public String getTargetName() {
        return "asakusa";
    }

    @Override
    public Class<?> getModelType() {
        return Ex1Union.class;
    }
    
    @Override
    protected Class<?> getNormalModelType() {
        return Ex1.class;
    }

    @Override
    protected Class<?> getErrorModelType() {
        return Ex1Error.class;
    }

    @Override
    protected List<String> getCheckColumnNames() {
        return Arrays.asList("VALUE");
    }

    @Override
    protected String getErrorCodeColumnName() {
        return "ERR_CODE";
    }

    @Override
    protected String getErrorCodeValue() {
        return "999";
    }
}
```

この構造は「6.9.2.1 正常テーブルよりもエラーテーブルの情報が少ない場合」とほとんど同じですが、メソッド「getModelType()」の戻り値が異なっています。ジョブフローの出力もここに指定する型(ユニオンテーブルのテーブルモデル)でなくてはならないことに注意して下さい。全体としては以下のように設定します。

`getTargetName()`：エクスポータが使用するターゲット名（データソースを表す識別子）を戻り値に指定します。
    * 利用方法は通常のエクスポータやインポータと同様です。
`getModelType()`：ユニオンテーブルのテーブルモデルクラスを返します。
`getNormalModelType()`：正常テーブルのテーブルモデルクラスを返します。
`getErrorModelType()`：エラーテーブルのテーブルモデルクラスを返します。
`getCheckColumnNames()：重複チェックを行うカラム名の一覧を返します。
    * この値は、正常テーブルのテーブルモデルに存在するカラムを指定する必要があります。
`getErrorCodeColumnName()：エラーコードを格納するカラム名を返します。
    * この値は、エラーテーブルに実際に存在するカラム名である必要があります。
`getErrorCodeValue()`：重複チェックに失敗した場合に設定されるエラーコードです。
    * この値は重複チェックに失敗したレコードがエラーテーブルに格納される際に、上記「エラーコードを格納するカラム」に自動的に設定されます。

この機能で想定するユースケースは、「別システムからの取り込みとクレンジング処理のバッチ」です。

* 取込みデータの形式をユニオンテーブルで表す
* 正常テーブルは、ユニオンテーブルのうち業務に必要なカラムだけを含める
* エラーテーブルは、ユニオンテーブルのうちエラートラッキングに必要なカラムだけを含める
* 取込みデータをクレンジングして、エラーがあればエラーカラムに情報をセットして、エラーテーブルに情報を書き出す
* クレンジングしたデータは、重複チェック機能を使って正常テーブルに情報を書き出す
  * 重複チェックに成功した場合には、必要なカラムだけを正常テーブルに書き出す
  * 重複チェックに失敗した場合には、エラーカラムに「重複エラー」の情報を設定して、エラーテーブルに情報を書き出す

#<a name="chapter_7"></a>7. バッチの作成
バッチはこれまでに紹介したジョブフローや、その他にシェルスクリプト などをワークフローの形式で組み合わせて、一連の処理を実現するための構造です。ただし、バッチはジョブフローと異なりアトミック処理の単位にはなっていません。

##7.1. バッチクラスの作成
それぞれのバッチは、BatchDescription[^58](#ft_58)を継承したJavaのクラス(バッチクラス)として宣言します[^59](#ft_59)。また、付加情報を表すために、クラスの注釈として「Batch[^60](#ft_60)」を指定して要素「name」にこのバッチの名前[^61](#ft_61)を指定します (リスト バッチクラスの作成例)。

**リスト バッチクラスの作成例**
```java
package com.example.flowpart;

import com.asakusafw.vocabulary.flow.*;

@Batch(name = "example")
public class ExampleBatch extends BatchDescription {
    ...
}
```

なお、それぞれのバッチクラスは、末尾の名前が"batch"であるようなパッケージ[^62](#ft_62)に配置することを推奨しています。

##7.2. バッチメソッドの作成
バッチの内容は、BatchDescriptionクラスのdescribeメソッドをオーバーライドして記述します。このメソッドの中には、ジョブフローの依存関係を記述して、バッチ全体を構築するようなプログラムを書きます (リスト バッチの例)。

**リストバッチの例**
```java
...
@Batch(name = "example")
public class ExampleBatch extends BatchDescription {
    @Override
    public void describe() {
        Work first = run(FirstFlow.class).soon();
        Work second = run(SecondFlow.class).after(first);
        Work para = run(ParallelFlow.class).after(first);
        Work join = run(JoinFlow.class).after(second, para);
        ...
    }
}
```

バッチの内部で実行するジョブフローは、BatchDescriptionクラスから継承した「run()」メソッドで指定します。同メソッドには対象のジョブフロークラスのクラスリテラルを指定し、そのままメソッドチェインで「soon()」や「after()」メソッドを起動します。

soonメソッドはバッチの内部で最初に実行される[^63](#ft_63)ジョブフローを表し、afterメソッドは依存関係にある処理を引数に指定して、それらの処理が全て完了後に実行されるジョブフローを表します。

##7.3. バッチの実装例
バッチの単純な例を示します。ここで紹介する例の完全なコードは、サンプルプロジェクト「example-tutorial」にあります。「リスト バッチの実装例」は非常に簡単なバッチで、TutorialJobというジョブフローを実行するのみです。また、バッチの名前は「tutorial」と指定しています。

**リスト バッチの実装例**
```java
package com.example.tutorial.batch;

import com.asakusafw.vocabulary.batch.*;

import com.example.tutorial.jobflow.*;

@Batch(name = "tutorial")
public class TutorialBatch extends BatchDescription {

    @Override
    protected void describe() {
        run(TutorialJob.class).soon();
    }
}
```

##7.4. バッチのビルド
バッチアプリケーションを作成したら「バッチコンパイル」を実行し、バッチアプリケーション用のアーカイブファイルを作成します。

Asakusa Frameworkが提供するアプリケーション開発用アーキタイプから生成したプロジェクトでは、Mavenの「package」フェーズを実行するとバッチコンパイルが実行されます。

バッチコンパイルを実行するには、以下のようにMavenを実行してください。

```sh
$ mvn clean package
```

Maven実行時に、コンパイルフェーズにてフロー部品クラス、ジョブフロークラスをコンパイルする時に以下例のように演算子ファクトリクラスのシンボルが見つからない旨のワーニングメッセージが出力されますが、このメッセージは無視してください。
```
[WARNING] ... src/main/java/example/flowpart/ExFlowPart.java:[20,23] シンボルを見つけられません。
シンボル: クラス ExOperatorFactory
```

Mavenの「BUILD SUCCESS」が出力されればバッチコンパイルは成功です。バッチコンパイルが完了すると以下のディレクトリにバッチコンパイル結果のアーカイブファイルが生成されます。

* <プロジェクトのルート>/target/${artifactid}-batchapps-${version}.jar
  * ${artifactid}-batchapps-${version}.jarはAsakusaのアプリケーションを動作させるHadoopクラスター上でjarを展開して配置します。詳しくは「[[Deployment Guide]]」を参照して下さい。
  * ${artifactid}-batchapps-${version}.jarにはEclipseプロジェクト上に存在するすべてのBatchクラスに関連するモジュール一式が含まれます。アーカイブに含まれるバッチIDと同名のディレクトリ配下のbin以下には、バッチ動作確認用のシェルスクリプト「experimental.sh」が生成されます。experimental.shを実行するとバッチに含まれるジョブフローが全て実行されます。
    * このシェルスクリプトは事前/事後にデータベースに対する操作を行わないので、必要に応じてシェルスクリプト実行前にバッチ処理対象データをデータベースに登録して下さい。

###7.4.1. ビルドオプションの指定
バッチのビルドオプションを指定するには、pom.xmlのプロファイルに定義されているプロパティ「asakusa.compiler.options」に値を設定します。設定できる値は「+<有効にするオプション名>」や「-<無効にするオプション名>」のように、オプション名の先頭に「+」や「-」を指定します。また、複数のオプションを指定するには「,」(カンマ)でそれぞれを区切ります。

現在、オプションに指定できる項目は下記の通りです。

**表 ビルドオプションの一覧**

<table>
<thead>
<tr><th>オプション名</th><th>デフォルト</th><th>効果</th></tr>
<tr><td>enableCombiner</td><td>無効</td><td>Combinerの処理が可能である場合に、Combinerを自動生成する</td></tr>
<tr><td>compressFlowPart</td><td>無効</td><td>フロー部品の展開の際に、バリアを外してステージ数が少なくなるように圧縮する</td></tr>
<tr><td>compressConcurrentStage</td><td>有効</td><td>互いに影響のないステージを合成して圧縮する</td></tr>
<tr><td>hashJoinForTiny</td><td>有効</td><td>データサイズがTINY指定 (6.1) のデータをハッシュ表で結合する (実装中)</td></tr>
<tr><td>hashJoinForSmall</td><td>無効</td><td>データサイズがSMALL指定(6.1) のデータをハッシュ表で結合する (実装中)</td></tr>
<tr><td>enableDebugLogging</td><td>無効</td><td>DEBUG指定されたロギング演算子を有効にする</td></tr>
</tbody>
</table>

##7.5. バッチのテスト
バッチのテストは、外部のワークフローエンジンと連携して行うことを想定していますが、開発環境上からもジョブフローのテストとほぼ同じ方法で、以下に示す方法でテストを行うことが可能です。

###7.5.1. バッチのテストデータ作成
バッチのテストデータ作成方法は、フロー部品、ジョブフローのテストデータ作成方法と同じく、テストデータ定義シートを作成することで行います。詳しくは、『5.6.1 フロー部品のテストデータ作成』を参照して下さい。

###7.5.2. バッチのテストクラス作成
バッチをテストクラスから実行するためには、バッチのテストドライバクラス「BatchTestDriver[^64](#ft_64)」を使用します。BatchTestDriverが提供する主なメソッド[^65](#ft_65)を以下に示します。

* `BatchTestDriver()`：テストドライバを生成します。
    * 引数なしのコンストラクタは、テストで使用するテストデータ定義シートを、以下の場所から取得します。
    * <プロジェクトのルート>/src/main/data/excel/<テストクラス名（パッケージ部分除く）>/<テストメソッド名>
* `BatchTestDriver (List<File> testDataFileList)`：テストドライバを生成します。
    * Fileクラスのリストを指定するコンストラクタは、テストで使用するテストデータ定義シートのパスを個別に指定することができます。
* `void runTest(FlowDescription flowDescription)`：引数で指定したバッチクラスを使ってテストを実行します。

###7.5.2.1. バッチ用テストクラスの例
バッチ用テストクラス（テストメソッド）の例を以下に示します。

* 以下の例では、テストドライバを引数なしで生成しているため、テストデータ定義シートを以下に配置しています。
  * <プロジェクトのルート>/src/test/data/excel/ExBatchTest/testExample/EX1.xls

**リスト バッチ用テストクラスの作成例**
```java
public class ExBatchTest {
    @Test
    public void testExample() throws Throwable {
        BatchTestDriver driver = new BatchTestDriver();
        driver.runTest(ExBatch.class);
    }
}
```

基本的なバッチ用テストメソッドは、以下の流れで処理を記述します。

1. テストデータ定義シートのファイルパスを指定して、BatchTestDriverを生成する。
2. テスト対象のバッチクラスを指定して、テストを実行する。

###7.5.3. バッチ用テストクラスの実行
バッチ用テストクラスは、ジョブフローのテスト同様。通常のJUnitテストクラスと同じ方法で実行することができます。テストを実行すると、指定したテストデータ定義シートに基づいてテスト結果が検証されます。

#<a name="chapter_8"></a>8. フレームワークAPIの利用
フレームワークAPIは演算子の中で利用できる、便利なJavaのAPIです。通常は演算子の中で禁止されているような処理を、フレームワークAPIを利用することで実現できます。

なお、フレームワークAPIは演算子の中でのみ利用可能です。インポータやエクスポータの記述の中では、基本的に利用できません。

##8.1. レポートAPI
レポートAPIは、バッチプログラムの中から警告やエラーなどの情報をレポートするためのAPIです。これらはあくまで通知を行うだけなので、レポートを行ってもバッチ処理の制御が変わることはありません。

このAPIは、クラス「Report[^66](#ft_66)」の3種類のメソッド「info（）」「warn()」「error()」から利用できます。これらのメソッドはそれぞれ「情報」「警告」「エラー」の通知を行うためのもので、ワークフローエンジンによってはレポートされた内容を元にオペレーターに様々な通知を行うこともできます。

以下はレポートAPIを利用する演算子の例です。

**リスト レポートAPIを利用する演算子の例**
```java
/**
 * レポートAPIを利用する例。
 * @param model 入力データ
 */
@Sticky
@Update
public void checkAndReport(Example model) {
    if (model.getPositiveValue() < 0) {
        Report.error("値が不正なので調整します");
        model.setPositiveValue(0);
    }
}
```

例にもあるように、このAPIを使う演算子には、「@Sticky[^67](#ft_67)」という注釈を指定しなければなりません。これが指定されていない場合、コンパイラの最適化によって、演算子の実行自体が行われなくなる場合があります。この動作が煩わしい場合には、「@Logging[^68](#ft_68)」を指定したロギング演算子を使うとよいでしょう。この演算子の注釈には、ロギングのレベルも設定でき、内部的にはレポートAPIを使用しています。

なお、バッチの実行自体を止めたい場合は、以下のようにランタイム例外をスローします。

**リスト レポートAPIを利用する演算子の例**
```java
/**
 * レポートAPIを利用する例。
 * @param model 入力データ
 */
@Sticky
@Update
public void checkAndReport(Example model) {
    if (model.getPositiveValue() < 0) {
        Report.error("値が不正なので処理を強制終了します");
        throw new IllegalStateException("アプリケーションエラー");
    }
    ...
}
```

###8.1.1. レポートAPIを利用する場合の演算子のテスト
フレームワークAPIを利用する場合には、演算子のテストは少し複雑になります。JUnitのテストクラスを作成したら、「OperatorTestEnvironment[^69](#ft_69)」クラスのpublicフィールドを作成し、フィールドにその場でインスタンスを代入します。また、そのフィールドには「@Rule[^70](#ft_70)」という注釈を付けておくことで、JUnitが自動的にフレームワークAPIの初期化を行います。

その後、演算子メソッドをテストの中で実行すると、「Report」クラスのAPIをそのまま利用できます。

**リスト レポートAPIを利用する場合の演算子のテスト**
```java
public class ExOperatorTest {

    /**
     * 演算子テスト用にフレームワークAPIを設定する。
     */
    @Rule
    public OperatorTestEnvironment environment = new OperatorTestEnvironment();

    /**
     * 演算子のテスト。
     */
    @Test
    public void test() {
        Example model = new Example();
        model.setPositiveValue(-1);
        ExOperator impl = new ExOperatorImpl();
        impl.checkAndReport(model);
        assertThat(model.getPositiveValue(), is(0));
    }
}
```

###8.1.2. レポートAPIを利用する場合のフローやバッチのテスト
通常のテストと同様です。なお、演算子のテストのような「OperatorTestEnvironment」クラスは不要です。

##8.2. 設定情報API
設定情報APIは、バッチ起動時の引数を演算子の中から参照するためのAPIです。たとえば会社コードなど、バッチに起動のたびに指定して、その値によって処理を変更したい場合には、このAPIを利用します。

このAPIは、クラス「BatchContext[^71](#ft_71)」のメソッド「get()」から利用できます。同メソッドに引数の名前を指定すると、バッチの起動時に指定された引数の内容を返します。

以下は設定情報APIを利用する例です。

**リスト 設定情報APIを利用する演算子の例**
```java
/**
 * 設定情報APIを利用する例。
 * @param model 入力データ
 */
@Update
public void setFromConfig(Example model) {
    String companyCode = BatchContext.get("company_code");
    if (companyCode == null) {
        throw new AssertionError("company_codeの設定がありません");
    }
    model.setBatchCompanyCodeAsString(companyCode);
}
```

また、設定情報はインポータの条件式の中からも利用できます。ここで利用するには、条件式の中に「${引数の名前}」の形式で文字列を埋め込みます。例にあるように、文字列リテラルを使う場合にはクウォートの中に含めるようにしてください。

**リスト 設定情報APIをインポータの条件式に含める例**
```java
public class Ex1FromDbWithbatchArgs extends DbImporterDescription {

    @Override
    public String getTargetName() {
        return "asakusa";
    }

    @Override
    public Class<?> getModelType() {
        return Ex1.class;
    }

    @Override
    public LockType getLockType() {
        return LockType.TABLE;
    }

    @Override
    public String getWhere() {
        return "COMPANY_CODE = '${company_code}'";
    }
}
```

###8.2.1. 設定情報APIを利用する演算子のテスト
設定情報APIを利用する場合の演算子のテストは、ほとんどレポートAPIを利用する場合と同様です。テスト中に参照する設定情報は、フィールドに作成した「OperatorTestEnvironment」クラスのインスタンスに対して、「setBatchArg()」というメソッドを使って設定の名前と値を登録します。ここで登録した設定情報は、「BatchContext.get()」を通して利用できます。なお、setBatchArgメソッドを実行したら、reload()メソッドを実行して設定をリロードして下さい。

**リスト 設定情報APIを利用する場合の演算子のテスト**
```java
public class ExOperatorTest {

    /**
     * 演算子テスト用にフレームワークAPIを設定する。
     */
    @Rule
    public OperatorTestEnvironment environment = new OperatorTestEnvironment();

    /**
     * 演算子のテスト。
     */
    @Test
    public void test() {
        environment.setBatchArg("company_code", "999999");
        environment.reload(); // 設定を反映

        Example model = new Example();
        ExOperator impl = new ExOperatorImpl();
        impl.setFromConfig(model);
        assertThat(model.getBatchCompanyCodeAsString(), is("999999"));
    }
}
```

###8.2.2. 設定情報APIを利用するフローやバッチのテスト
フローやバッチのテストで設定情報APIを利用する場合には、「FlowPartTestDriver」「JobFlowTestDriver」「BatchTestDriver」のそれぞれのクラスに用意された「setBatchArg()」というメソッドで設定情報を登録してから、処理を実行して下さい。なお、演算子のテストのような「OperatorTestEnvironment」クラスは不要です。

**リスト 設定情報APIを利用する場合の演算子のテスト**
```java
public class BatchContextFlowTest {

    /**
     * 設定情報APIの設定を行う。
     * @throws Throwable コンパイルや起動に失敗した場合
     */
    @Test
    public void test() throws Throwable {
        JobFlowTestDriver driver = new JobFlowTestDriver();
        driver.setBatchArg("company_code", "999999");

        driver.runTest(BatchArgsJobFlow.class);
    }
}
```

###8.2.3. 設定情報APIを利用するバッチのコマンドラインからの起動

バッチのビルド (7.4)で生成した「experimental.sh」をコマンドラインから起動する際に、バッチの引数を指定できます。この場合、環境変数「ASAKUSA_BATCH_ARGS」に"<引数名>=<値>"をカンマ区切りで指定します[^72](#ft_72)。

以下は、バッチ名(batch_name)と会社コード(company_code)をバッチ引数に指定する例です。

**リスト experimental.shを実行する際にバッチ引数を指定する方法**
```sh
$ export ASAKUSA_BATCH_ARGS='batch_name=example-batch,company_code=999999'
$ bin/experimental.sh
```

#<a name="chapter_9"></a>9. Tips
この章では、バッチ実装に関する細かなTipsを掲載します。

##9.1. 詳細設計についてのTips
###9.1.1. 3表以上の結合
フレームワークでは現在のところ、2つの表を結合することはできますが、3つ以上の表を一度に結合することはできません。3つ以上の表を結合する場合には、まず2つの表を結合して、その結果ともう1つの表を結合します。

実装の段階では、表A, B, Cの結合は次の手順で行うことになります (MasterJoinを利用する場合)。

* 2つの表A, Bに対する結合ビューSを作成する
* 上記のビューSを使って、MasterJoinの演算子を作成する
* ビューSと表Cに対する結合ビューTを作成する
* 上記のビューTを使って、MasterJoinの演算子を作成する

上記の他にも、A, Cを先に結合して、その結果とBを結合することもできます。結合の順番によってメモリ効率やネットワーク転送効率が変化しますので、「小さいものを先に結合する」ということが重要です。

###9.1.2. 3表以上のCoGroup
CoGroup演算子は、3つ以上のデータモデルに対して処理を行うこともできます[^73](#ft_73)。たとえばある「仕入」のデータに対して「請求」と「支払」のデータがそれぞれある場合、それらを一つのCoGroupで処理できます。

実装の段階では、CoGroupのそれぞれの引数に「仕入」「請求」「支払」のデータモデルに対するリストを用意して、「@Key」注釈を指定する形になります。それらがすべて「仕入」のIDなどでまとめられる場合には、それぞれのキーにそのIDを指定すれば、仕入ごとにグループ化された情報を演算子の中で利用できます。

なお、単一の表でのCoGroupもできます。これは、「GroupSort[^74](#ft_74)」演算子と同様の動きをします。

上記のようにCoGroup演算子は様々な計算を行えます[^75](#ft_75)が、コンパイラの最適化が効きにくいため、他の演算子で代用可能ならばできるだけ別の演算子を使うようにしましょう。

##9.2. モデル操作についてのTips
###9.2.1. NULL値をとるプロパティの操作
Asakusa Frameworkを利用した場合、Javaのデータモデルクラスには「NULL値を許容したプロパティ」が作成されます。モデルクラスに生成された普通のゲッターメソッド(「get<カラム名>()」など)を利用する場合、プロパティにNULL値が指定されているとNullPointerExceptioの例外を発生させます。

NULL値が入ることがあるプロパティを取り扱う場合、通常のゲッターメソッドの代わりに末尾に「Option」がついたメソッドを利用します。これには、次のようなメソッドが用意されています。

* isNull()
  * このプロパティにNULL値が指定されているかどうか調べる
* has(<値>)
  * このプロパティの中身が引数の値と同じかどうか調べる
* or(<値>)
  * このプロパティにNULL値が指定されていれば引数の値を返し、そうでなければプロパティの値を返す

また、データモデル間でプロパティをコピーするには、通常のセッターメソッドの代わりに末尾に「Option」がついたメソッドを利用します。これは、「get<カラム名>Option()」で取得した値をそのまま設定でき、プロパティがNULL値であればコピー先のプロパティもNULL値を表すようになります。

###9.2.2. 文字列の比較
Asakusa Frameworkでは、文字列にUTF-8形式でエンコードされたバイナリデータを利用しています。これはHadoopの組み込みである「Text[^76](#ft_76)」クラスを内部的に利用しています。文字列を比較する場合、Text型のオブジェクトを作成して比較するか、または「get<カラム名>AsString()」というメソッドを利用して一度java.lang.String型の値を作成し、それと文字列リテラルを比較することになります。

プロパティの内容をjava.lang.Stringオブジェクトに変換するのは処理に時間がかかってしまう場合があります。もしもこの部分が処理のボトルネックになる場合、次のように「StringOption」型のデータをあらかじめ定数として作成しておき、それと「get<カラム名>Option()」で取得した値を比較することをお勧めします。

**リスト パフォーマンスを考慮した文字列の比較**
```java
private static final StringOption ANSWER = new StringOption("比較する文字列");
// ...
@Update
public void someOperator(Hoge hoge) {
    if (hoge.getSomeOption().equals(ANSWER)) {
        // 比較結果が正しい場合の処理
    }
}
```

##9.3. 演算子の作成についてのTips
###9.3.1. @Keyに記述する内容
データモデルのグループ化条件やソート条件を記載するには、演算子の仕様に従って注釈「Key[^77](#ft_77)」をメソッド引数などに付与します。この注釈には、それぞれ「表 @Keyの要素」のような要素を記載できます。

**表 @Keyの要素**

<table>
<thead>
<tr><th>要素名</th><th>記載内容</th><th>例</th></tr>
</thead>
<tbody>
<tr><td>group</td><td>グループ化に利用するプロパティ名<a href=ft_78>[^78]</a>の一覧。<br>これらのフィールドが全て同じものでグループを構成する。<br>空の配列を指定すると全てを単一のグループにまとめる。</td><td>group = "value"<br>group = { "string", "name" }<br>group = {}</td></tr>
<tr><td>order</td><td>順序付けに利用するプロパティ名と、順序の一覧。<br>フィールド名の後に"ASC"や"DESC"で順序を指定する。<br>指定しない場合の整列順序は実装依存。</td><td>order = "value ASC"<br>order = { "age DESC", "name ASC" }<br>order = {}</td></tr>
</tbody>
</table>

単一の演算子の中に複数の@Key注釈を指定する場合には、次のことに注意して下さい。
* それぞれのキーに出現するgroupの項目は、同じ個数である必要があります
* groupの各項目は、それぞれのキーにおいて以下のように計算を行います
  * 同じ位置のそれぞれの項目で等価比較を行います
  * 同じ位置のそれぞれの項目は、完全に同じ型である必要があります
* orderの項目については上記のような制約はありません

###9.3.2. 複数のフィールドを利用したグループ化条件やソート条件の記述
注釈「Key」の要素では、複数の条件を記述することもできます。その場合、要素には文字列リテラルを直接記述するのではなく、「group = { "a", "b", "c" }」のようにカンマ区切りの条件を { と } で括ります。「リスト @Keyの例」は様々な記述方法の例です。

**リスト @Keyの例**
```java
// 名前でグループ化
@Key(group = "name")

// 名前と性別でグループ化
@Key(group = { "name", "sex" })

// 名前でグループ化し、年齢の昇順で整列
@Key(group = "name", order = "age ASC")

// 名前でグループ化し、収入の昇順, 年齢の降順で整列
@Key(group = "name", order = { "income ASC", "age DESC" })

// 全てを単一のグループにまとめ、回数の降順で整列
@Key(group = {}, order = "count DESC")
```

###9.3.3. 非等価結合条件の記述
結合条件を記述する際に、注釈「Key」では結合対象のグループ化条件をそろえることで等価結合条件のみを記述できます。非等価結合を行いたい場合、「CoGroup[^79](#ft_79)」などの演算子を利用してJavaプログラムから結合対象を選択することもできますが、「Master」から始まるいくつかの演算子では、非等価結合用の仕組みがあらかじめ用意されています。

「リスト 非等価結合条件の記述」にある注釈「MasterSelection[^80](#ft_80)」が付いたメソッドは、マスタ結合、マスタ確認、マスタ分岐、マスタつき更新のそれぞれの補助演算子として利用します。元の演算子注釈では要素「selection」に補助演算子のメソッド名を指定し、補助演算子ではマスタの一覧から非等価条件にあうようなオブジェクトを返すプログラムを記述します。

**リスト 非等価結合条件の記述**
```java
/**
 * 有効なマスタを選択する。
 * @param masters 選択対象のマスタデータ一覧
 * @param tx トランザクションデータ
 * @return 実際に利用するマスタデータ、利用可能なものがない場合はnull
 */
@MasterSelection
public ItemMst selectItemMst(List<ItemMst> masters, HogeTrn tx) {
    for (ItemMst mst : masters) {
        if (mst.getStart() <= tx.getDate() &&
                tx.getDate() <= mst.getEnd()) {
            return mst;
        }
    }
    return null;
}

/**
 * マスタの価格をトランザクションデータに設定する。
 * @param master マスタデータ
 * @param tx 変更するトランザクションデータ
 */
@MasterJoinUpdate(selection = "selectItemMst")
public void updateWithMaster(
        @Key(group = "id") ItemMst master,
        @Key(group = "itemId") HogeTrn tx) {
    tx.setPrice(master.getPrice());
}
```

###9.3.4. 必須の副作用がある演算子の作成
オペレーターにエラーを通知したり、重要なログを出力したりする演算子については、演算子メソッドに注釈「Sticky[^81](#ft_81)」を指定します。本SDKに付属のコンパイラは、演算子がフロー全体の出力に接続されていない場合に、それらを削除してしまう場合があります。この注釈を付与することで、コンパイラの最適化を抑止して必ずその演算子が処理されるようになります。

###9.3.5. 重複実行を禁止する演算子の作成
演算子内でランダムな値を利用したり、ユニークな値を取得したりする場合には、その演算子メソッドに注釈「Volatile[^82](#ft_82)」を指定します。本SDKに付属のコンパイラは、大量のデータを分散環境で効率よく処理するために、同じデータに対して同じ演算子による処理を複数回実行してしまう場合があります。この注釈を付与することで、コンパイラの最適化を抑制して[^83](#ft_83)同じデータに対する重複回の処理を行わないようにします。

##9.4. テストに関するTips
###9.4.1. デバッグモードでフローやバッチのテストを起動
次の手順でHadoop上での実行内容(演算子での処理)をテストできます。なお、下記手順はHadoopをスタンドアロンモードで実行することを想定しています。

* 1.デバッグしたい対象の演算子メソッドの内部にブレークポイントを設定する
  * フロー部品やジョブフローなどにブレークポイントを設定しても、ジョブ実行時には参照されません
* 2.テストメソッドをJUnitで実行する
  * Quick JUnitがインストールされている環境であれば、テストメソッド内にカーソルを移動して「Ctrl+0」でそのテストメソッドのみをJUnitで実行します
  * テストクラス全体をJUnitで実行してもデバッグできますが、手続きが煩雑になるためテストメソッドだけを起動します
* 3.メニューの「Run > Run Configuration...」から起動したテストメソッドの設定を選択する[^84](#ft_84)
  * Quick JUnitの場合は「<テストクラス名>.<テストメソッド名>」の名前で登録されています
* 4.同設定の中から「Environment」を選択し、下記の環境変数を追加する[^85](#ft_85)
  * Key: HADOOP_OPTS
  * Value: -agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=y
* 5.同設定の「Run」ボタンを押下し、プログラムを起動する
* 6.コンソールを開き、「Listening for transport dt_socket at address: 8000」と表示されるまで待つ
  * Hadoopが起動し、デバッガのアタッチを待機している状態です
* 7.テスト対象のプロジェクトを選択した状態で、「Debug > Debug Configuration」を開く
* 8.左側の「Remote Java Application」を選択し、コンテキストメニューから「New」を選択する
  * テスト対象のプロジェクトに対するリモートデバッグの設定が作成されます
* 9.追加された設定を開き、以下を入力する
  * Name: わかりやすい名前
  * Project: デバッグ対象のプロジェクト名
  * Connection Type: Standard (Socket Attach)
  * Host: localhost
  * Port: 8000
  * Allow termination of remote VM: チェックを入れる
* 10.同設定の「Debug」ボタンを押下し、プログラムにアタッチする
* 11.再度「Listening for transport dt_socket at address: 8000」と表示されたら[^86](#ft_86)、ヒストリから再度リモートデバッグの設定を選択して起動
* 12.ブレークポイントにあたるまで上記を繰り返す

ブレークポイント中にリモートセッションのVM[^87](#ft_87)を強制終了させると、テストは自動的にリカバリプロセスに移行します

###9.4.2. デバッグログを表示する
注釈「Logging[^88](#ft_88)」を使って演算子メソッドを作成する際に、注釈の引数にログレベルを指定できます。

**リスト ログレベルを指定するLogging演算子**
```java
/**
 * マスタの価格をトランザクションデータに設定する。
 * @param master マスタデータ
 * @param tx 変更するトランザクションデータ
 */
@Logging(Logging.Level.INFO)
public String logging(HogeTrn tx) {
    return tx.toString();
}
```

ここには、下記のようなログレベルを指定できます。

レベル|Reportとの対応|備考
-|-
Logging.Level.ERROR|ERROR|なし
Logging.Level.WARN|WARN|なし
Logging.Level.INFO|INFO|なし
Logging.Level.DEBUG|DEBUG|ビルドオプション(7.4.1)「enableDebugLogging」が有効になっている場合のみ

各種テスト時にデバッグログを表示するには、「FlowPartTestDriver[^89](#ft_89)」「JobFlowTestDriver[^90](#ft_90)」「BatchTestDriver[^91](#ft_91)」に定義された「setDebug()」メソッドの引数にtrueを指定します。

###9.4.3. フローDSLのコンパイル結果をグラフ化する
フローDSLのコンパイルによって、どのような実行計画に基づくMapReduceプログラムが生成されたかを確認するため、AshigelコンパイラはDSLのコンパイル時にGraphviz(<http://www.graphviz.org/>)用の以下のdotファイルを生成し、ジョブフロー毎のjarファイルに格納します。

ファイル名|説明
-|-
META-INF/visualize/flowgraph.dot|フローの入出力を示すグラフ
META-INF/visualize/stagegraph.dot|ステージ全体の構造を示すグラフ
META-INF/visualize/stageblock-XX.dot|各ステージ単位の構造を示すグラフ

Graphvizを使って上記に示すdotファイルからPDF形式でグラフを作成する方法を以下に示します。

1. フローDSLのコンパイル結果生成されたジョブフローのjarファイルに対して、Grapviz用のdotファイルを取り出します。
2. dotコマンドを使用して、dotファイルをグラフPDFに変換します。

以下、example-businessプロジェクトのバッチコンパイル結果からステージ全体の構造を示すグラフPDFを生成する例を示します。

**リスト Graphvizによるグラフファイル作成**
```sh
# バッチコンパイル結果の出力ディレクトリに移動
$ cd workspace/example-business/target/batchc/business/lib
# jarファイルからdotファイルを取りだす
$ jar -xf jobflow-stock.jar META-INF/visualize
# 取り出したdotファイルをPDFに変換
$ dot -Tpdf -o flowgraph.pdf META-INF/visualize/flowgraph.dot
```

#<a name="chapter_10"></a>10. 未実装の機能について
以下の機能は未実装です。今後実装される予定です。

* 各種フロー最適化
* Combinerの生成 (試験中)
* 出力の合成

#<a name="chapter_footnotes"></a>脚注

* <a name="ft_1">1. </a>いずれも、com.asakusafw.runtime.valueパッケージに含まれています
* <a name="ft_2">2. </a>com.asakusafw.runtime.value.Date
* <a name="ft_3">3. </a>com.asakusafw.runtime.value.DateTime
* <a name="ft_4">4. </a>Thundergateが使用するカラムです。Thundergateについては(6.1, 6.2)にて解説します
* <a name="ft_5">5. </a>Thundergateを利用しない場合はテーブルの管理用カラムは不要です
* <a name="ft_6">6. </a>表2および表3に示すカラム名は、設定ファイルにより変更することが可能です
* <a name="ft_7">7. </a>ここでは演算を行えません。たとえば、「t1.SID + 1」などのようには書けません
* <a name="ft_8">8. </a>2つの結合元で同じカラム名が存在しない場合は省略できます
* <a name="ft_9">9. </a>COUNT(*)は利用できませんので、SIDなどのNULLを許さないカラムを代わりに指定します
* <a name="ft_10">10. </a>ルートパッケージの変更するにはプロジェクト直下に配置されているbuild.propertiesに定義されている「asakusa.modelgen.package」の値を変更します
* <a name="ft_11">11. </a>実際にはカラム名をキャメルケースに変換し、Javaの規約に沿った名前を使います
* <a name="ft_12">12. </a>boolean型のメソッドの場合は「is<カラム名>」となります
* <a name="ft_13">13. </a>その他、publicなトップレベルクラスであり、型引数を宣言しない、明示的な親クラスや親インターフェースを指定しない、明示的なコンストラクタを宣言しない、などの制約があります。
* <a name="ft_14">14. </a>"com.example.operator"など
* <a name="ft_15">15. </a>つまり、Asakusa Frameworkではメソッドのオーバーロードを禁止しています
* <a name="ft_16">16. </a>com.asakusafw.vocabulary.operator.Update
* <a name="ft_17">17. </a>com.asakusafw.vocabulary.operator.MasterJoin
* <a name="ft_18">18. </a>com.asakusafw.vocabulary.operator.MasterJoinUpdate
* <a name="ft_19">19. </a>com.asakusafw.vocabulary.operator.MasterSelection
* <a name="ft_20">20. </a>com.asakusafw.vocabulary.model.Key
* <a name="ft_21">21. </a>com.asakusafw.vocabulary.operator.Summarize
* <a name="ft_22">22. </a>com.asakusafw.vocabulary.operator.GroupSort
* <a name="ft_23">23. </a>com.asakusafw.runtime.core.Result
* <a name="ft_24">24. </a>Javaのメソッドは複数の値を返したり、値を複数回返したりするプログラムを記述しにくいため、このような型を利用しています
* <a name="ft_25">25. </a>com.asakusafw.vocabulary.flow.FlowDescription
* <a name="ft_26">26. </a>その他、publicなトップレベルクラスであり、具象クラスである(abstractを指定しない)、型引数を宣言しない、明示的な親クラスや親インターフェースを指定しない、などの制約があります。
* <a name="ft_27">27. </a>com.asakusafw.vocabulary.flow.FlowPart
* <a name="ft_28">28. </a>"com.example.flowpart"など
* <a name="ft_29">29. </a>com.asakusafw.vocabulary.flow.In
* <a name="ft_30">30. </a>com.asakusafw.vocabulary.flow.Out
* <a name="ft_31">31. </a>つまり、com.example.OpFactory#exampleOperator() というメソッドは、com.example.OpFactory.ExampleOperatorという名前の型を持つオブジェクトを返します
* <a name="ft_32">32. </a>com.asakusafw.vocabulary.flow.util.CoreOperatorFactory
* <a name="ft_33">33. </a>作成した演算子のデータフロー構造の中に循環を含めてしまうと、DSLコンパイラの処理でエラーとなります
* <a name="ft_34">34. </a>これは、停止演算子に該当します
* <a name="ft_35">35. </a>実装クラスは生成されません
* <a name="ft_36">36. </a>com.asakusafw.testdriver.FlowPartTestDriver
* <a name="ft_37">37. </a>例外の説明は省略します。詳しくはJavaDocを参照して下さい。
* <a name="ft_38">38. </a>com.asakusafw.vocabulary.bulkloader.DbImporterDescription
* <a name="ft_39">39. </a>なお、このクラスはpublicな具象クラス (abstractでない) で、明示的なコンストラクタを宣言できません。ただし、トップレベルクラスとして宣言する必要はなく、ジョブフロークラスのstaticな内部クラスとして宣言することも可能です
* <a name="ft_40">40. </a>com.asakusafw.vocabulary.bulkloader.DbExporterDescription
* <a name="ft_41">41. </a>インポータと同様に、publicな具象クラスで、明示的なコンストラクタを宣言できません。
* <a name="ft_42">42. </a>com.asakusafw.vocabulary.flow.FlowDescription
* <a name="ft_43">43. </a>その他、publicなトップレベルクラスであり、具象クラスである(abstractを指定しない)、型引数を宣言しない、明示的な親クラスや親インターフェースを指定しない、などの制約があります。
* <a name="ft_44">44. </a>com.asakusafw.vocabulary.flow.JobFlow
* <a name="ft_45">45. </a>ジョブフローの名前は、バッチ(7)の中でユニークでなければなりません。また、Javaの変数名と似たような文字のみを利用できます (ただし、アルファベットと数字以外は利用できません)。
* <a name="ft_46">46. </a>"com.example.jobflow"など
* <a name="ft_47">47. </a>com.asakusafw.vocabulary.flow.Import
* <a name="ft_48">48. </a>com.asakusafw.vocabulary.flow.Export
* <a name="ft_49">49. </a>それぞれの入力や出力では、ユニークな名前を指定しなければなりません。ただし、入力と出力でそれぞれ同じ名前を指定することは可能です
* <a name="ft_50">50. </a>com.asakusafw.testdriver.JobFlowTestDriver
* <a name="ft_51">51. </a>例外の説明は省略します。詳しくはJavaDocを参照して下さい。
* <a name="ft_52">52. </a>なお、「補助エクスポータ」のようなものはありません
* <a name="ft_53">53. </a>com.asakusafw.vocabulary.bulkloader.SecondaryImporterDescription
* <a name="ft_54">54. </a>あまり考慮する必要はないと思いますが、通常のインポータと補助インポータに同じターゲット名を指定して、ジョブフローに混在させることも可能です。この場合、補助インポータは通常のインポータに自動的に昇格して、ロックを取らずにデータを読み出す処理を行います。「参照専用のデータベースにあるデータ」のつもりでインポータ記述を作成したものの、そのデータが別のデータベースに移動することになっても、SecondaryImporterDescriptionのターゲット名を変更するだけで同じ動作をするようになります。
* <a name="ft_55">55. </a>エラーコードを格納するカラムだけは、正常テーブルになくても大丈夫です
* <a name="ft_56">56. </a>com.asakusafw.vocabulary.bulkloader.DupCheckDbExporterDescription
* <a name="ft_57">57. </a>ver.0.1.0 時点ではバッチからシェルスクリプトを実行する機能は提供されていません
* <a name="ft_58">58. </a>com.asakusafw.vocabulary.batch.BatchDescription
* <a name="ft_59">59. </a>その他、publicなトップレベルクラスであり、具象クラスである(abstractを指定しない)、型引数を宣言しない、明示的な親クラスや親インターフェースを指定しない、明示的なコンストラクタを宣言しない、などの制約があります。
* <a name="ft_60">60. </a>com.asakusafw.vocabulary.batch.Batch
* <a name="ft_61">61. </a>バッチの名前は、システムの中でユニークでなければなりません。また、Javaのパッケージ名と似たような文字のみを利用できます (ただし、アルファベットと数字、ドット以外は利用できません)。
* <a name="ft_62">62. </a>"com.example.batch"など
* <a name="ft_63">63. </a>実際には利用するワークフローエンジンの特性によって最初に実行されない場合もあります。他のジョブフローの終了を待たずに実行し得るという性質を表しています。
* <a name="ft_64">64. </a>com.asakusafw.testdriver.BatchTestDriver
* <a name="ft_65">65. </a>例外の説明は省略します。詳しくはJavaDocを参照して下さい。
* <a name="ft_66">66. </a>com.asakusafw.runtime.core.Report
* <a name="ft_67">67. </a>com.asakusafw.vocabulary.operator.Sticky
* <a name="ft_68">68. </a>com.asakusafw.vocabulary.operator.Logging
* <a name="ft_69">69. </a>com.asakusafw.testdriver.OperatorTestEnvironment
* <a name="ft_70">70. </a>org.junit.Rule
* <a name="ft_71">71. </a>com.asakusafw.runtime.core.BatchContext
* <a name="ft_72">72. </a>値に「=」、「,」、「\」を含めたい場合には、その手前に「\」を付けてエスケープして下さい。たとえば、キーに「message」値に「Hello, world!」と書く場合には「message=Hello\, world!」と書くことになります。
* <a name="ft_73">73. </a>ただし、全てのグループ化条件が一致している必要があります
* <a name="ft_74">74. </a>com.asakusafw.vocabulary.operator.GroupSort
* <a name="ft_75">75. </a>MapReduceで計算可能なものは、CoGroupでも基本的に同じことができます（メモリ使用量などを考慮しなければ）。
* <a name="ft_76">76. </a>org.apache.io.Text
* <a name="ft_77">77. </a>com.asakusafw.vocabulary.model.Key
* <a name="ft_78">78. </a>カラム名が"SOME_VALUE"の場合、対応するプロパティ名は"someValue"となります。ただし、ここにはカラム名を直接記述しても正しく動作するようになっています。
* <a name="ft_79">79. </a>com.asakusafw.vocabulary.operator.CoGroup
* <a name="ft_80">80. </a>com.asakusafw.vocabulary.operator.MasterSelection
* <a name="ft_81">81. </a>com.asakusafw.vocabulary.operator.Sticky
* <a name="ft_82">82. </a>com.asakusafw.vocabulary.operator.Volatile
* <a name="ft_83">83. </a>現在のところ、VolatileとStickyを同時に動作させた場合に、Volatileが正しく動作しない場合があります。
* <a name="ft_84">84. </a>こちらはデバッグモードで起動する必要はありません
* <a name="ft_85">85. </a>HADOOP_OPTSはHadoopのコマンドを実行した際にJavaのコマンドラインに追加する値を指定します。ここでは、デバッグモードでJavaを起動するオプションを指定しています。
* <a name="ft_86">86. </a>目的の演算子にたどり着くまで、フロー内のMapReduceジョブごとに1回ずつリモートセッションを起動する必要があります。このため、フロー部品などの小さなものでテストを始めることをお勧めします
* <a name="ft_87">87. </a>Hadoop側のJava VMです。これを強制終了させると、Java VMがクラッシュしたときのような動作になり、テストドライバは通常のエラーと同様にリカバリプロセスを起動します
* <a name="ft_88">88. </a>com.asakusafw.operator.Logging
* <a name="ft_89">89. </a>com.asakusafw.testdriver.FlowTestDriver
* <a name="ft_90">90. </a>com.asakusafw.testdriver.JobFlowTestDriver
* <a name="ft_91">91. </a>com.asakusafw.testdriver.BatchTestDriver
