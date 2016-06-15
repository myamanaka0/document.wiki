# JavaDayTokyo 2016
- テーマ  
「Innovate, Collaborate, with Java - 創り出す力、Javaとともに」


### 各セッション情報

全41セッション(?)
- Keynote
- ハッシュタグ
  - .#JavaDayTokyo

## Keynote
- 参考
  - USTREAM配信  
  http://www.ustream.tv/channel/RdH5GdW9JgB
- OracleCEO杉原さんのお話
  - 杉原さんからの言葉「Javaを愛していますか?」
- Java9 の話
  - Java9の機能状況はOpenJDKのスケジュールを見て。
  - Java9 の先  
  https://twitter.com/nave_kazu/status/734913722087411712/photo/1
  - Javaのロードマップ  
  https://twitter.com/rey_DVL/status/734918221749325824/photo/1
  - JavaEE のオンプレ→クラウド (もうすぐできます)
- Geertjan Wielenga氏のお話
  - NetBeansでのデモ。
  - NetBeans IDE について, NetBeansコミュニティ
  - gigsaw モジュールの紹介?
- David Delabasseeのお話
  - マイクロサービスについて言及。
- 損害保険ジャパン日本興亜の取締役常務執行役員である浦川 伸一氏 のお話
  - なぜJavaを選択したのか？という観点からのお話
  - 損害保険ジャパン日での Java 環境　３つの Decision
    1. 実現方式の決定
    2. 言語の決定　→　COBOLから Java
    3. フレームワークの決定 , OSS FW(Springとか)?, ベンダー提供FW?, JavaEE? → JavaEE7 を選択
  - クライアント層（プレゼンテーション層）をどうするか？ → MVC1.0 は EE7 には入っていない. JSF2.2を採用.
  - 業務ロジック層 → CDI(Contexts and Dependency Injection) → CDI1.1 を採用  
 CDI周りはまだ技術チャレンジが多く、定まっていない状態
  - DB層はJPAを採用
  - jBatch を検討中
  - まとめツイート  
    「SJNKのJavaEE利用方針, JSF+CDI+JPA：JavaEE7の標準的な組み合わせを採用, アノテーションのフル活用, バッチレス指向！」
- 日本JavaUserGroupの紹介
  - リンク
- ドローンのデモ
  - Oracle IoT Cloud Service の紹介
- Pepper + Oracle Cloud Platform のデモ (アットマークテクノ様から)
  - 紹介者イトウさんTwitterアカ　https://twitter.com/itakash/

## 13:00-13:50
### [1-2] JavaEE - Introduction to MVC 1.0 (JSR 371)

MVC（Model View Controller）は、Webアプリケーションの最も普及しているUIパターンであると言って間違いありません。

本セッションでは、現在JSR 371で標準化が進められている新しいアクション・ベースのMVC APIについて説明します。このAPIがJAX-RSやCDIなどの既存のJava EEのAPIをどのように利用して構成し、いかにシンプルで効果的なUIを構築できるかを紹介します。
- 参考
  - MVC1.0の参照実装, Ozark, https://ozark.java.net/
  - MVC1.0, http://www.slideshare.net/masatoshitada7/java-ee-8mvc-10
- 目次について：Context, MVC1.0 JSR, Conclusion
- MVCのベタベタな基本概要について説明
- Action ベースの MVC にフォーカスして説明
- コンポーネントベース MVC
  - JavaEE で広く使われた JSF(JavaServerFaces)
  - Wicket
  - Tapestry
  - Seam(discontinued), Apache Click()
    - → Model と View だけハンドリングすればよい。
    - → ステートフル
    - → より高レベル
- アクションベースの MVC
  - Struts 1 (EoL), Struts 2
  - Spring MVC
    - → Model, View, Controller をハンドリングする。
    - → ステートレス → クライアントサイド処理多い → より作業が必要
    - → より低レベル
- 選択肢の提供
  - JSF で複雑な機能を使いたい場合や、よりシンプルな使い方をしたい場合の両方のニーズにマッチできるように、選択肢を提供したい
  - MVC1.0 にて Action-based MVC を提供したい
    - 既存の JavaEE　の機能を組み合わせて実現したい。このために新機能追加とかはしたくない。既にあるものを再利用。
    - Model - CDI, Bean Validation , JPA
    - View - Facelets, JSP, more?
    - Controller - Invent new technology vs. Leverage existing ...
  - Controller について詳細
    - メソッドレベル
    ```
    @Get
    @Controller
    public String hello() {
    　　　　return "hello.xhtml";
    }
    ```
    - クラスレベル
    ```
    @Get
    @View("hello.xhtml")
    public void hello() {
    }
    ```
    - 戻りが違うとか
    ```
    @Get
    @Controller
    public Viewable hello() {
    　return new Viewable("hello.xhtml");
    }
    ```
    - また違ったやり方
    ```
    @Get
    @Controller
    public Response hello(@PathParam("id") String id) {
    　return Response.setStatus...;
    }
    ```
    - Model も交える
    ```
    @Inject
    private Models models;
    　
    @Get
    @Controller
    public String hello() {
    　models.put("", "");
    　return "hello.xhtml";
    }
    ```
  - View
    - Facelet ... XHTML が JavaServer からくる
    - elタグを使っている ... モデルから参照している
    - Faclet はわりとポピュラーかと思います。JSPは枯れてきていると思います。
    - View Engine の2つのインタフェース
      - boolean supports(String views);
      - void processView(ViewEngineContext context) throws ViewEngineException:;
    - Ozarkは既に以下のテンプレートを実装している。
      - FreeMarker, Velocitty, Thymeleaf, Mustache, AsciiDoc, Handler...
  - JAX-RS には非常にいい例外ハンドリングが実装されてあります。
    - 非常に優雅な形でコントローラ内で発生した例外をハンドリングしていくことが可能になっています(直訳)。
  - Miscellaneous
    - Bootstrap
    - Validation
    - Exception Mapping Providers
    - @Produces
    - CDI Events ... CDI 1.0 の一部
    - Tooling ... NetBeansにプロトタイプあり。IDEとかツール使うと簡単
- JAX-RS の仕組みが理解できれば、他の機能がでても素早く理解ができる
- ActionベースのMVCのフレームワークも選択肢として用意しているため、JSPからの移行もできます。
- Ozarkのソースコードをみるとよい。
  - spec をみてサンプルを書くこともできる。
  - コミュニティにアクションベースの MVC を広めてほしい。
  - 問題があったら、spec, もしくは Ozarkへ連絡してください。
  - Aquarium のブログあり。サポートしてください。
- コンポーネントベースMVCのJSFはなくなるわけではなく、MVC1.0では選択肢を広げるためにアクションベースMVCを提供したとのこと。


## 14:05-14:55

### [2-1] JavaSE - Project Jigsawではじめるモジュール開発
長年にわたる議論の末、Project JigsawがJava SE 9に導入されることが決まりました。Project Jigsawを使用することで、モジュールを使用したアプリケーションの開発が可能になります。また、標準ライブラリもモジュール化され、必要なモジュールだけを使用できるようになりました。

そこで、本セッションではJava SE 9を先取りし、Project Jigsawを使用したアプリケーションの開発や、カスタムランタイムの作成などをデモを交えながらご紹介します。
Java in the Box 櫻庭 祐一 氏

- 参考
  - 桜庭祐一 @skrb
    - Java in the Box
    - ITpro, gihyo.jpなどに桃居投稿
    - Java SE 7/8 速攻入門 ... 日本語でプロジェクトラムダについて詳しく書いているよう。
- Background
  - classpath
  - jar HELL
    - hadoopのjarファイル100以上入っていて。。。バージョン違いが入っていたり
      - jar の欠如
      - Conflict ... バージョン違いで
      - jar のパブリック問題
    - 依存性を書くことができない。
      - ビルドのときにはできるけど、実行時は依存性かけない。
    - jar ファイルの中にバージョンがほしい (だいたいファイル名にバージョン含まれている)
- Jigsaw 導入までの 10 年間
  - JSR 277 JAM導入検討
    - jar と jam で別物なので、移植性がなく、廃止。
  - JSR 294 superpackage導入検討
    - メンテナンスどこまでやるの？→なくなった。
  - 2009 Project Jigsaw 開始
    - いろいろ揉めて、JavaSE9でやっと入った。
- OSGi も JSR になっている...が、Sunによりふさわしくないと言われて除外
- Jgsaw四天王
  - Mark Reinhold, ...
- module とは...
```
  module extends JAR {
    dependency
    export
    version
  }
```
  - 依存性を書けるようにする
  - 公開範囲を書けるようにする
- module-info.java について
  - src-net -jitb-jigsaw-Peace.java  
    　　|- module-info.java
  - src直下に配置する。探索がはやいから。
  ```
  module net.jitb.jigsaw {
  }
  ↑ module パッケージ名 {}
  ```
  - 依存性 Dependency を書く
  - 公開範囲を書く
  ```
  module net.jitb.jigsaw {
    　// module dependency
  　　requires javafx.controls;
  　　requires public javafx.graphics;
      　
  　　// puckage exportation
  　　exports net.jitb.jigsaw;
  }
  ```
- コンパイルオプションは -mp(module path) でディレクトリを指定する
- module 生成 . バージョンもつけることができる。
  - jar --create --file=mods/jigsaw.jar --module-version 1.0a -C bin .
- 生成モジュールのプロパティ情報
  - jar -p --file mods/jigsaw.jar
- JLINK ... Make Custom JRE
  - 自分が好きな JRE だけを集めて、module をつくることができる
  - jlink --modulepath mods:"%JDK_HOME"/jmods --addmods ... --output jigsaw
- jdk9.java.net/ からすぐ使える
- 所感
  - コンパイル時の依存関係はMavenで書けるけど実行時の依存関係チェックはできなかったので作ったという感じ。→これまでは実行時になかったらクラスNoDefFoundで落ちたりする部分がちゃんとした依存エラーに変わるってこと?（←だとするとあまり便利に思えない）
  - (Javaでいうところの)公開APIを定義できるので、使ってほしくないAPIはpublicクラスでもパッケージ単位で制御できるとのこと。ただしmodule-info.java に書くことになるので、それで便利になるかは効率化(自動化)の仕方でだいぶ変わってきそう。

## 15:10-16:00

### [3-1] JavaEE - Putting Hypermedia Back in REST with JAX-RS
いまやRESTの活用は多岐に渡っていますが、ほとんどのWeb APIではハイパーメディアは活用までは至っておらず、クライアントは定型的なリソースへのアクセスに限られることが多い状態です。

本セッションでは、ハイパーメディアで活用されるREST APIのコンセプトとメリットをご紹介し、Java EE 7ベースのJAX-RSを使ってどのように実装すればよいかをご説明します。
Freelance Consultant　Sebastian Daschner 氏

- 参考
  - Sebastian Daschner 氏, Java チャンピオンの方によるお話
  - @DaschnerS, http://t.co/CihtQkOHjG
  - jaxrs-heypermedia の GITHUB プロジェクトあり。そこ見たほうが良い。  
  https://github.com/sdaschner/jaxrs-hypermedia
- RESTについての基本的な話
- semantic HTTP
  - Hypermedia はリンク。
    - href = "/users/12345"
  Hypermedia Formats
  - HAL, ColectionsLJSON, Siren, JSON Schema, JSON-LD & Hydra
- GitHubのjaxrs-heypermediaサンプルプログラムについてデモ

## 16:15-17:05

### [4-5] Tech - 実践して分かったJavaマイクロサービス開発
最近、マイクロサービス・アーキテクチャという言葉を頻繁に目にするようになりました。マイクロサービスは、小さなサービスを積み重ねてシステムを構築するという考え方ですが、ただ単にアプリケーション・アーキテクチャだけではなく、開発手法や運用手法（DevOps）、果ては組織や文化など、様々な要素と結びつけて考える必要があります。

本セッションでは、実際にSpring BootとSpring Cloudを用いてマイクロサービスを開発・運用した経験をもとに、マイクロサービスの概念や考え方、使うべき技術スタック、そして成功談と失敗談を紹介します。
Acroquest Technology株式会社 顧客価値創造グループ シニアソリューションアーキテクト 谷本 心 氏

- 参考
  - Acroquest Technology 株式会社  谷本 心
  - オライリー本 マイクロサービスアーキテクチャ
  - 講演者ブログ, http://acro-engineer.hatenablog.com/entry/2016/05/26/082726
  - Microservicesについて(2年前にバズってた記事), http://martinfowler.com/articles/microservices.html
    - ↑2年ほど前、これが原典でマイクロサービスが一旦バズってエンジニア界隈で話題になっていました。ここら辺の言及はブログ／twitter等でもあふれています。
- Microservices の概要, だいたい知っているけど実践していない人が多い。
- 「Microservices　は目指すものではなく結果論である」
- 組織論や文化論まで至る概念
- Microservices 開発でやってきたことを話すのが趣旨のセッション ... 教科書的な内容ではないのでご了承ください。
- 事例 ECサイト
  - JavaSE6, JBosss, Struts2, Hibernate3, MySQL5.1
  - 「Start simple, not small」
- 購入サイトを HTML5 + WebAPI に分割
- バックエンドシステムをマイクロサービス化、管理画面をマイクロサービス化、購入し後をマイクロサービス化
- まずはAPI化
  - Struts2 K Hibernate のサーバサイドレンダリング系システムを、 「Angular1 + SpringMVC」　でWebAPI化
  - AWS上で開発/構築
  - よかったこと
    - 画面とAPIで、完全な分業ができた
    - 一部の重い処理に、画面全体の描画がひきづられることがなくなった。
    - 検索APIを再利用して別の画面を作成することができた
  - 失敗したこと
    - ★APIを画面に特化しすぎた.
    - 買い物かごをセッションに入れた
      - スティキーセッションにせざるをえず、再デプロイや、スケールアウトしづらい.  ステートフルになってしまった。
    - 困ったこと
      - APIサーバのスケールアウト
- マイクロサービストライアル第1弾
  -  同期処理、非同期処理ともに、依存を明確にする。 IDEの Call Hieralky によるトレースができる
  - Eurekaの導入　サービスディエスカバリ
    - ホスト名、ポート番号のような環境依存をサービスとして登録する。ロードバランシングできる。スケールしやすい。
    - Spring Boot + Spring Cloud を使うことで、数行の設定だけで利用可
    - サービスのホスト名など管理する必要がなくなった
    - →サービスディスカバリつかっているからかあｎ？
- マイクロサービストライアル題2弾(管理画面)
  - 困ったこと
    - 第一弾でつくったものとの互換性、バージョン違いが吸収できないなど
- マイクロサービストライアル第三弾(購入画面)
  - 技術スタックはあまり変わらない
  - HTTPセッションは共有したいため、Hezelcast 使った。
  - 困ったこと
    - 画面に API がひきずられる。
    - 既存処理にある巨大なSQL（1万行くらい） が分割できない
- 今後取り組みたいこと
  - 障害第一設計
    - Circuit Breaker という概念
  - キャッシュ
    - ドメインを分ければ、ドメインに特化したキャッシュをつくることができる。
    - 商品情報や料金は頻繁に変わらないからキャシュがきくとか、在庫は変動するからキャッシュがきかないとか
  - ポリグロット(多言語対応)
    - Go のようなメモリフットプリントの小さな言語を使いたい
    - 複数言語で記載するときの障壁はミドルウェア, Eureka を他の言語で使いたい
  - イベントドリブンでやりたい
    - バッチなし、オンラインですべて処理する??!
  - PaaS をもっと使いたい.

- 所感
  - サービス(or つくりこむ単位)の粒度を細かくして、疎結合にすることでメリットが生まれることがある(たとえば以下のメリット)。
    1. リスク分散(重い処理を分散化して他の軽い処理に影響を与えない), 負荷分散, スケールアウトがしやすい → システム品質向上につながる。
    2. 開発ドメインの分離 → 開発体制が組みやすい。ドメインごとに必要な人員をアサインすればよいので。ドメインを疎結合にしておけばドメイン内では好きな(得意な)言語で開発できる。
    3. クラウド(IaaS/PaaS/SaaS等)と相性が良い → AWS等のクラウドサービスで構築するとオートスケール(自動デプロイ)やサービスディスバリ、モニタリング、ログ一括収集等が比較的楽にできる。
  - 上記メリットがある一方でデメリットもある
    1. サービスの粒度設計が困難 → 共通化の粒度などは将来性も考慮して考えないと、中途半端な共通化になってしまい、流用困難になるケースもある。
    2. サービス全体を統合するフェーズが必要 → 複数サービスに分割するのは良いが、それらを統治しなくてはならない。一枚岩のシステムよりも分割＆統治フェーズ分のコストが上乗せされる（将来的には資産流用とかで回収できるはず）。
    3. 既存システムのマイクロサービス化は少々困難？ → マイクロサービスは根本的にアーキテクチャの設計に関わる思想も含まれるので、そもそも既存システムをアーキテクチャから変えようとすると困難というか大変か。。
  - 「APIを画面に特化しすぎた」という失敗談はよくわかる気がした。  
    マイクロサービスの思想でAPI設計するなら、本来APIで処理すべき内容は画面とは"ある程度"独立しておくべきだけど、かといってDB上のテーブルのレイアウトそのままを返すのは画面側で(必要なデータを組み立てる)処理が出てきてしまってよろしくない。  
    DBテーブルと画面との間を上手く吸収したAPI設計をするのには、結構想像力がいるなーと感じる。  
    みんなどうしているのだろう。
  - ウォータフォールで大規模開発した一枚岩の巨大システムでも、エンハンスなく長期運用するというのはあまり聞いたことがない(実際にはあるのかもしれないですが…)。   
    要件追加でエンハンスが発生するケースの方が多いかとは思うので、サービス粒度を小さく疎結合にしてエンハンスの範囲を絞り込むのはありだと思う。
  - クラウドの構築とかはやったことがあるのでオートスケールあたりのイメージはあるけど、Spring Boot + Spring Cloudでサービスディスバリはやったことないので気になる。講師曰く「かなり楽だからオススメだよ」って言っていたので試してみたい。
  - Hezelcastってなに
    - オープンソースのインメモリデータグリッドとのこと(Oracle製品のCoherenceとかは有名)
    - インメモリデータグリッドなのでデータを分散してキャッシュ管理することができたりして、要はスケールアウトと親和性が高い
    - やっぱりスケールアウトとか考えると分散データ管理とか必要になってくるから、こういうKVS×分散の仕組みは必ず必要なんだなぁーという感想。

## 17:20-18:10

### [5-4] JavaSE - オラクルコンサルが語るJava SE 8新機能の勘所
Java SE 8の新機能であるStream API、 Lambda式、Date&Time APIなどを使用した実装の注意点をJava Flight Recorderを使用して分析・解説します。
日本オラクル株式会社 クラウド・テクノロジーコンサルティング統括本部 プリンシパルコンサルタント 伊藤 智博

- 参考
  - 伊藤智博（ちひろ）
- Agenda 以下の３機能本当に早いの？
  - Date and Time API
  - Lambda 式
  - Stream API
- パフォーマンス解析は JFR を使って記録できる
- Date and Time API
  - JSR310
  - スレッドセーフ(SimpleDateFormat はスレッドセーフではない)
  - データ形式ごとにクラスを定義
  - イミュータブルになっているので、参照わたししても大丈夫(Calendarはミュータブル)
  - GC時間がすこし多いが、処理時間が早い。オブジェクトサイズは少しサ大きいけど、あまり深刻な問題になるほどではない。
- Lambda 式
  - コンパイル数が for 文の 約 5 倍!!コンパイルなので、ミリ秒ほどの差なので微量。
  - 処理時間は、lambda 式のほうが 3% ほど早い。秒単位なので短いといえる。
- Stream API
  - どっちもどっち
- 所感
  - 内容的には新機能の勘所ということでもなくJava8 の3機能を性能測定した話だった。結論としては、オブジェクトの生成コストは微量に増加するが、処理時間は短くなるので使っても特別性能劣化することはないとのこと。
  - オラクルコンサルでなくても語れる話だし、50分聴講するより技術ポストで読んだ方が理解しやすい内容だったので少し残念。
