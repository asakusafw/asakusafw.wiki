# FAQ (ja)

## Getting Started に関して

### Q1. mvn clean testするとモデル生成時にビューの解析に失敗する
Getting Startedで mvn clean test を実行した時に以下のようなエラーが出力されて、ビルドに失敗します。

```
     [java] 17:03:16 [main] INFO  com.asakusafw.modelgen.Main - データベース"jdbc:mysql://localhost/asakusa"からビューの定義を読み込んでいます
     [java] 17:03:16 [main] INFO  c.a.modelgen.source.DatabaseSource - 2個のビュー定義を読み込みました
     [java] 17:03:16 [main] INFO  c.a.modelgen.source.DatabaseSource - ビュー"EX_JOINED"を解析しています
     [java] 17:03:16 [main] ERROR com.asakusafw.modelgen.Main - データベースからビューモデルの定義を読み出す際にエラーが発生しました
     [java] java.io.IOException: ビューEX_JOINEDの解析に失敗しました (/* ALGORITHM=UNDEFINED */ select `asakusa`.`EX1`.`SID` AS `SID1`,`asakusa`.`EX2`.`SID` AS `SID2`,`asakusa`.`EX1`.`VALUE` AS `VALUE` from (`asakusa`.`EX1` join `asakusa`.`EX2`) where (`asakusa`.`EX1`.`VALUE` = `asakusa`.`EX2`.`VALUE`))
     [java]     at com.asakusafw.modelgen.view.ViewParser.parse(ViewParser.java:47) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.source.DatabaseSource.collectViews(DatabaseSource.java:250) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.Main.collectFromViews(Main.java:127) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.Main.call(Main.java:78) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.generator.ModelSheetGenerator.main(ModelSheetGenerator.java:42) [asakusa-test-driver-0.1.0.jar:na]
     [java] Caused by: com.asakusafw.modelgen.view.TokenMgrError: Lexical error at line 1, column 1.  Encountered: "/" (47), after : ""
     [java]     at com.asakusafw.modelgen.view.JjViewParserTokenManager.getNextToken(JjViewParserTokenManager.java:715) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.view.JjViewParser.jj_consume_token(JjViewParser.java:486) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.view.JjViewParser.SelectList(JjViewParser.java:76) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.view.JjViewParser.Start(JjViewParser.java:54) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.view.JjViewParser.parse(JjViewParser.java:35) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     at com.asakusafw.modelgen.view.ViewParser.parse(ViewParser.java:44) ~[asakusa-model-generator-0.1.0.jar:na]
     [java]     ... 4 common frames omitted
     [java] Exception in thread "main" java.lang.NullPointerException
     [java]     at com.asakusafw.generator.ModelSheetGenerator.main(ModelSheetGenerator.java:45)
     [java] Java Result: 1
      [sql] Executing resource: /home/asakusa/workspace/bar/target/sql/bulkloader_generated_table.sql
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1:52.147s
[INFO] Finished at: Fri Jun 03 17:03:17 JST 2011
[INFO] Final Memory: 11M/64M
[INFO] ------------------------------------------------------------------------
```

### A1. MySQL 5.0系が使われている。
使用しているMySQLのバージョンが5.0系の場合にこのエラーが発生します。MySQL5.1系以上を使用してください。
