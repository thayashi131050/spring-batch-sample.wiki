Welcome to the spring-batch-sample wiki!

# Spring Boot で Spring Batch プログラムを作る
## ガイド
[Spring Batch Guide](https://spring.io/guides/gs/batch-processing/)

## 手順
### 1. Spring Boot プロジェクトの作成
#### Spring Initializr
[Spring Initializr](https://start.spring.io/#!type=maven-project&language=java&platformVersion=2.2.7.RELEASE&packaging=jar&jvmVersion=1.8&groupId=com.example&artifactId=batchprocessing&name=batchprocessing&description=Demo%20project%20for%20Spring%20Boot&packageName=com.example.batchprocessing&dependencies=batch,hsql) のサイトからSpring Boot プロジェクトを作成する。  

- Project Metadata
  - Artifact: `batchprocessing`
  - その他はデフォルトのまま
- Dependencies
  - `Spring Batch`
  - `HyperSQL Database`
    - ここでは組込のデータベースを利用

#### 動作確認
Mavenでビルド、実行を行う。(`mvn spring-boot:run`)  
`BUILD SUCCESS`のログが出力されればOK。  
Mavenでのビルドについてはページ最後の参考文献を参照のこと。

```
PS C:\workspace\batchprocessing> & "c:\workspace\batchprocessing\mvnw.cmd" spring-boot:run -f "c:\workspace\batchprocessing\pom.xml"
--- 省略 ---
2020-05-10 11:59:23.015  INFO 9616 --- [           main] c.e.b.BatchprocessingApplication         : Started BatchprocessingApplication in 1.84 seconds (JVM running for 2.3)
2020-05-10 11:59:23.020  INFO 9616 --- [extShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown initiated...
2020-05-10 11:59:23.054  INFO 9616 --- [extShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown completed.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  11.921 s
[INFO] Finished at: 2020-05-10T11:59:23+09:00
[INFO] ------------------------------------------------------------------------
```

### 2. バッチプログラムの作成
#### プログラム概要
CSVファイルからデータを読み込み、データベースに出力する。  
Spring BatchのChunkモデルを利用する。Spring Batchの基本的な考え方はページ最後の参考文献を参照のこと。

#### フォルダ構成
ガイドに記載の[サンプルプログラム](https://github.com/spring-guides/gs-batch-processing/archive/master.zip)をダウンロードして、1. の手順で作成したプロジェクトにコピーする。  
(zipファイル内の`complete`フォルダからコピー)  
個々のファイルの詳細はガイドを参照のこと。

- src/main
  - java
    - com/example/batchprocessing
      - **BatchConfiguration.java**
        - Reader/Processor/Writer の定義
        - Job/Step の定義
        - 各種アノテーションによって実行時に必要なクラスが関連付けられる(Dependency Injection)
      - **BatchProcessingApplication.java**
        - メインプログラム
        - 1.の手順で作成された`BatchprocessingApplication.java`は置き換える
      - **JobCompletionNotificationListener.java**
        - Jobのリスナー
        - Job完了時に処理結果の検証を実行
      - **Person.java**
        - 入出力データのDTOクラス
      - **PersonItemProcessor.java**
        - Processorの実装
  - resources
    - **sample-data.csv**
      - 入力データ
    - **schema-all.sql**
      - 出力データを格納するテーブルを定義

#### 動作確認
Mavenでビルド、実行を行う。(`mvn spring-boot:run`)  
`PersonItemProcessor`のログから、CSVファイルから読み込んだデータが変換されていること、  
`JobCompletionNotificationListener`のログから、変換後のデータがテーブルに格納されていることが確認できる。

```
PS C:\workspace\batchprocessing> & "c:\workspace\batchprocessing\mvnw.cmd" spring-boot:run -f "c:\workspace\batchprocessing\pom.xml"
--- 省略 ---
2020-05-10 12:04:19.272  INFO 13472 --- [           main] c.e.b.BatchProcessingApplication         : Started BatchProcessingApplication in 2.095 seconds (JVM running for 2.721)
2020-05-10 12:04:19.274  INFO 13472 --- [           main] o.s.b.a.b.JobLauncherCommandLineRunner   : Running default command line with: []
2020-05-10 12:04:19.400  INFO 13472 --- [           main] o.s.b.c.l.support.SimpleJobLauncher      : Job: [FlowJob: [name=importUserJob]] launched with the following parameters: [{run.id=1}]
2020-05-10 12:04:19.442  INFO 13472 --- [           main] o.s.batch.core.job.SimpleStepHandler     : Executing step: [step1]
2020-05-10 12:04:19.537  INFO 13472 --- [           main] c.e.batchprocessing.PersonItemProcessor  : Converting (firstName: Jill, lastName: Doe) into (firstName: JILL, lastName: DOE)
2020-05-10 12:04:19.539  INFO 13472 --- [           main] c.e.batchprocessing.PersonItemProcessor  : Converting (firstName: Joe, lastName: Doe) into (firstName: JOE, lastName: DOE)
2020-05-10 12:04:19.539  INFO 13472 --- [           main] c.e.batchprocessing.PersonItemProcessor  : Converting (firstName: Justin, lastName: Doe) into (firstName: JUSTIN, lastName: DOE)
2020-05-10 12:04:19.543  INFO 13472 --- [           main] c.e.batchprocessing.PersonItemProcessor  : Converting (firstName: Jane, lastName: Doe) into (firstName: JANE, lastName: DOE)
2020-05-10 12:04:19.543  INFO 13472 --- [           main] c.e.batchprocessing.PersonItemProcessor  : Converting (firstName: John, lastName: Doe) into (firstName: JOHN, lastName: DOE)
2020-05-10 12:04:19.552  INFO 13472 --- [           main] o.s.batch.core.step.AbstractStep         : Step: [step1] executed in 105ms
2020-05-10 12:04:19.556  INFO 13472 --- [           main] c.e.b.JobCompletionNotificationListener  : !!! JOB FINISHED! Time to verify the results
2020-05-10 12:04:19.589  INFO 13472 --- [           main] c.e.b.JobCompletionNotificationListener  : Found <firstName: JILL, lastName: DOE> in the database.
2020-05-10 12:04:19.626  INFO 13472 --- [           main] c.e.b.JobCompletionNotificationListener  : Found <firstName: JOE, lastName: DOE> in the database.
2020-05-10 12:04:19.629  INFO 13472 --- [           main] c.e.b.JobCompletionNotificationListener  : Found <firstName: JUSTIN, lastName: DOE> in the database.
2020-05-10 12:04:19.631  INFO 13472 --- [           main] c.e.b.JobCompletionNotificationListener  : Found <firstName: JANE, lastName: DOE> in the database.
2020-05-10 12:04:19.634  INFO 13472 --- [           main] c.e.b.JobCompletionNotificationListener  : Found <firstName: JOHN, lastName: DOE> in the database.
2020-05-10 12:04:19.645  INFO 13472 --- [           main] o.s.b.c.l.support.SimpleJobLauncher      : Job: [FlowJob: [name=importUserJob]] completed with the following parameters: [{run.id=1}] and the following status: [COMPLETED] in 133ms
2020-05-10 12:04:19.684  INFO 13472 --- [extShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown initiated...
2020-05-10 12:04:19.698  INFO 13472 --- [extShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown completed.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  10.451 s
[INFO] Finished at: 2020-05-10T12:04:19+09:00
[INFO] ------------------------------------------------------------------------
```

# Spring Boot のデータソース設定
- [Spring Boot - Working with SQL Databases](https://docs.spring.io/spring-boot/docs/2.2.6.RELEASE/reference/htmlsingle/#boot-features-sql)
- [Spring Boot - Application Properties#Data Properties](https://docs.spring.io/spring-boot/docs/2.2.6.RELEASE/reference/html/appendix-application-properties.html#data-properties)

## インメモリDBを使用する
インメモリDBを使用する場合はPOMに依存関係を追加するだけで良い。接続先の設定は不要。  
例）`HyperSQL Database`を使用する場合  
pom.xml:
```
<dependency>
	<groupId>org.hsqldb</groupId>
	<artifactId>hsqldb</artifactId>
	<scope>runtime</scope>
</dependency>
```

## ローカルDBを使用する  
書き込み先DBにpostgresを指定して、テーブルに書き込む。
- [使用するDBの変更(組込み⇒ローカル)](https://github.com/thayashi131050/spring-batch-sample/pull/4/commits/b1fdacbe7880cb405caf9936a405f23383ba8af2)

### 手順
- postgresへの接続情報を読み込ませるために、プロパティファイルにDBの接続情報を追記する。
```
src/main/resources/application.properties

  spring.datasource.driver-class-name=org.postgresql.Driver
  spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
  spring.datasource.username=postgres
  spring.datasource.password=postgres
```

- postgres側がSQLを解釈できるように、PostgreSQL用の構文に書き換える。  
  - src/main/resources/schema-all.sql

- 起動時にschema-all.sqlを自動実行させるためプロパティファイルに以下を加える。
```
src/main/resources/application.properties
SQLファイルを利用したデータベース初期化を行うかどうかの設定。alwaysを設定することで起動時に初期化する。

    spring.datasource.initialization-mode=always
```

- POMにPostgreSQLの依存関係を追記する。
  - pom.xml
  hsqldbからpostgresqlに変更。

# Spring Batch の入出力設定
## ファイルの入出力
- CSVファイルからの入力
  - CSVファイルの値を入力データとして扱うには、FlatFileItemReaderBuilderクラスを使用して  
ファイル読込みからPersonクラスへの変換までを行うことができる。
```
src/main/java/com/example/batchprocessing/BatchConfiguration.java

	@Bean
	public FlatFileItemReader<Person> reader() {
		return new FlatFileItemReaderBuilder<Person>()
			.name("personItemReader")
			.resource(new ClassPathResource("sample-data.csv"))
			.delimited()
			.names(new String[]{"firstName", "lastName"})
			.fieldSetMapper(new BeanWrapperFieldSetMapper<Person>() {{
				setTargetType(Person.class);
			}})
			.build();
	}
```

## DBの入出力
  読み込み元をcsvファイルからDBに変更する。加えて、DBから読み込んだ2つの文字列を結合して別のテーブルに書き込む。
- [入力の変更(ファイル⇒DB)](https://github.com/thayashi131050/spring-batch-sample/pull/10/commits/575731e9201e20bef411a2e90ad6e69a715765c0)

### 手順
- 入力情報をcsvファイルからDBへ変更する  
  - バッチの読込みプロセスにあたるメソッドを、FlatFileItemReaderから[JdbcCursorItemReader](https://kagamihoge.hatenablog.com/entry/2019/03/17/183628)に変更して、DBからレコードを取得するように変更する。
```
src/main/java/com/example/batchprocessing/BatchConfiguration.java

    public JdbcCursorItemReader<Person> reader() {

        return new JdbcCursorItemReaderBuilder<Person>()
        .dataSource(dataSource)
        .name("jdbcCursorItemReader")
        .sql("select first_name, last_name from peopleInput")
        .rowMapper(new PersonMapper())
        .build();
    }
```
  - JdbcCursorItemReaderにてDBから取得するレコードのMapperが必要になるので、PersonMapperクラスを追加する
    - src/main/java/com/example/batchprocessing/PersonMapper.java

- 動作確認のために、バッチ起動時に入力Tableにレコードを追加と、出力tableの再作成を行う。
  - src/main/resources/schema-all.sql

- firstName, lastNameからfullNameを取得する処理を追加する。
  - PersonクラスにfullNameを取得する処理を追加する。
```
src/main/java/com/example/batchprocessing/Person.java

	public String getFullName() {
		return this.firstName + this.lastName;
	}
```
  - fullNameの追加によりログ出力処理を修正。
    - src/main/java/com/example/batchprocessing/JobCompletionNotificationListener.java
    - src/main/java/com/example/batchprocessing/PersonItemProcessor.java

# Spring Batch で O/Rマッパー(MyBatis)を使う
Spring Batch + MybatisでDBの更新を行う。  
Mybatisを利用することにより、マッピングファイル（JavaソースとSQL文を関連付けるファイル）を修正するだけで、Javaソースに修正を入れずにSQLを修正することができるようになる。
- [jdbcからMybatisへ変更](https://github.com/thayashi131050/spring-batch-sample/commit/f951063d0ade1f60278d9c23782844185649c536)
## 手順
- pomに依存関係を追加
  - Spring BootにMyBatisを組み込むために「mybatis-spring-boot-starter」をpomに追加する。  
これでMyBatis本体とMyBatis-Springが導入できる。
```
pom.xml

		<dependency>
			<groupId>org.mybatis.spring.boot</groupId>
			<artifactId>mybatis-spring-boot-starter</artifactId>
			<version>2.1.2</version>
		</dependency>
```
- ItemReader, ItemWriterのMybatis対応
  - バッチの読込みプロセスにあたるメソッドをJdbcCursorItemReaderからMyBatisCursorItemReaderに変更する。MyBatisCursorItemReaderBuilderを使用し、指定したqueryIdに紐づくSQLをマッピングファイルから取得して読み込む。
  - バッチの書込みプロセスにあたるメソッドをJdbcBatchItemWriterからMyBatisBatchItemWriterに変更する。MyBatisBatchItemWriterBuilderを使用し、指定したqueryIdに紐づくSQLをマッピングファイルから取得して書き込む。
  - mybatis-spring-boot-starter導入に伴い、内部でDataSourceからSqlSessionFactoryが作成されるため、SqlSessionFactoryを使用するよう変更する。
    - src/main/java/com/example/batchprocessing/BatchConfiguration.java
```
	@Autowired
	private SqlSessionFactory sqlSessionFactory;
```
```
        public MyBatisCursorItemReader<Person> reader() {
            return new MyBatisCursorItemReaderBuilder<Person>()
                    .sqlSessionFactory(sqlSessionFactory)
                    .queryId("com.example.batchprocessing.PersonMapper.select")
                    .build();
        }
```
```
	public MyBatisBatchItemWriter<Person> writer(DataSource dataSource) {
		return new MyBatisBatchItemWriterBuilder<Person>()
			.sqlSessionFactory(sqlSessionFactory)
			.statementId("com.example.batchprocessing.PersonMapper.save")
			.build();
	}
```
- PersonMapperインターフェースの作成
  - PersonMapperクラスをインターフェースに変更する。
```
	public interface PersonMapper {
	    public List<Person> select();
	    public void save(Person person);
	}
```
- マッピングファイルの作成（PersonMapper.xml）
  - マッピングファイルを自動的に読み込ませるためには、 PersonMapperインタフェースのパッケージ階層と同じ階層で  
マッピングファイルをクラスパス上に格納する必要がある。([マッピングファイルの作成](https://terasolunaorg.github.io/guideline/5.0.0.RELEASE/ja/ArchitectureInDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtodababaseaccesscreatemappingfile))
    - src/main/resources/com/example/batchprocessing/PersonMapper.xml

- 自動マッピングの警告ログ
  - 自動マッピング対象のプロパティが存在しない(又はプロパティ型がサポート外の)カラムを検知した時に警告ログを出力するようにプロパティを追加。([Mybatis-setting autoMappingUnknownColumnBehavior](https://mybatis.org/mybatis-3/ja/configuration.html#settings))
    - src/main/resources/application.properties  
`mybatis.configuration.auto-mapping-unknown-column-behavior=WARNING`

# Spring Boot でのユニットテスト
作成したspring Batchのユニットテストを実装する。
## 手順
- 依存関係の追加
  - xmlファイルに書いたデータベースの状態を設定するため、依存関係にspring-test-dbunitとdbunitを加える。
```
pom.xml

	<dependency>
		<groupId>com.github.springtestdbunit</groupId>
		<artifactId>spring-test-dbunit</artifactId>
		<version>1.3.0</version>
		<scope>test</scope>
	</dependency>
	<dependency>
		<groupId>org.dbunit</groupId>
		<artifactId>dbunit</artifactId>
		<version>2.6.0</version>
		<scope>test</scope>
	</dependency>
```
- ユニットテストを実行するクラスの作成  
  - テストクラスにアノテーションを付与する。
    - @RunWith(SpringRunner.class)
      - Springの機能が使えるようになる。
    - @SpringBootTest
      - application.propertiesなどを読み込めるようになる。
    - @TestExecutionListeners(...)
      - テストを監視し、様々な機能を提供するlistenerを設定できる。
        - DependencyInjectionTestExecutionListener.class  
テスト実行時にSpringのDI機能が利用可能になる。
        - DbUnitTestExecutionListener.class  
アノテーションを使用したデータのセットアップ、検証、後処理の機能が利用可能になる。
  - テストメソッドにアノテーションを付与する。
    - @ExpectedDatabase
      - テスト実行後のデータベースの想定結果を定義できる。
```
src/test/java/com/example/batchprocessing/BatchProcessingApplicationTest.java

    @RunWith(SpringRunner.class)
    @SpringBootTest
    @TestExecutionListeners({
        DependencyInjectionTestExecutionListener.class, DbUnitTestExecutionListener.class
    })
    public class BatchProcessingApplicationTest {
    	...
    }
```
```
        @Test
        @ExpectedDatabase(
            value="/dbunit/expectedDataset1.xml",
            assertionMode=DatabaseAssertionMode.NON_STRICT
        )
        public void test() throws Exception{
            BatchProcessingApplication.main(new String[] {""});
        }
```

- 想定結果ファイルの作成
  - 確認したいテーブルをタグ名にし、そのテーブルのバッチ実行後の想定レコードを記述する。
```
src/test/resources/dbunit/expectedDataset1.xml 

    <peopleoutput person_id="1" full_name="ABCAAA"/>
    <peopleoutput person_id="2" full_name="BCDAAA"/>
    <peopleoutput person_id="3" full_name="CDEAAA"/>
    <peopleoutput person_id="4" full_name="DEFAAA"/>
```


- [Testing a Spring Batch Job](https://www.baeldung.com/spring-batch-testing-job)
- [Spring Batch - Unit Testing](https://docs.spring.io/spring-batch/docs/current/reference/html/index-single.html#testing)
- [SpringBootのテストでDBUnitを利用する](https://qiita.com/kurukuruz/items/a3c09f818ae41e59f1b5)
- [SpringBootでDBも絡めた単体テストを書いてみる](https://ucwork.hatenablog.com/entry/2018/08/26/145605)

# 参考文献
## Spring Batch
- [Spring Batch](https://spring.io/projects/spring-batch)
  - Spring Batch の公式ドキュメント
- [Spring Initializr](https://start.spring.io/)
  - Spring Boot アプリケーション作成ツール
- [Leaning Spring Batch](https://www.baeldung.com/tag/spring-batch/)
  - Spring Batch の学習

## Maven
- [Maven 3.5のビルドライフサイクルを学ぶ](https://qiita.com/rubytomato@github/items/8b159a9e4376bbe04d0b)
  - Maven の学習(簡易版)
- [Apache Maven Tutorial](https://www.codetab.org/tutorial/apache-maven/introduction/)
  - Maven の学習(詳細版)

## MyBatis
- [MyBatis](https://mybatis.org/mybatis-3/ja/index.html)
  - MyBatis の公式ドキュメント
  - MyBatis の基本ライブラリ
- [MyBatis Spring](http://mybatis.org/spring/ja/index.html)
  - MyBatis の公式ドキュメント
  - MyBatis のSpring用ライブラリ
- [MyBatis Spring Boot](http://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/index.html)
  - MyBatis の公式ドキュメント
  - MyBatis のSpring Boot用ライブラリ
- [SpringBatchとMyBatisでDBを定期更新する-Qiita](https://qiita.com/hysdsk/items/80caee7046308774401d)
  - SpringBatchとMyBatisを使用しているサンプル。

## DB接続
- [Spring Batch サンプルコード (Java/Gradle)](https://www.qoosky.io/techs/3f60bee741)
  - [Spring Batch Guide](https://spring.io/guides/gs/batch-processing/)を、CSV読込からDB読込に改変したサンプル。
- [Spring Batch 4.1.x - Reference Documentation - ItemReaders and ItemWriters](https://kagamihoge.hatenablog.com/entry/2019/03/17/183628)
  - JdbcCursorItemReaderについて参考にしたサイト。ItemReaders、ItemWritersについて大まかに書いてある。
- [JdbcPagingItemReader/JdbcCursorItemReader/JdbcBatchItemWriterの実装サンプル](https://qiita.com/yuuman/items/9c28b8af0e2b08ad200c#jdbccursoritemreader)
  - JdbcCursorItemReaderについて参考にしたサイト。
