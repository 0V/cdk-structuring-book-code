# 『AWS CDK実践ガイド』の補足

『AWS CDK実践ガイド』を読んでいただいた皆さん、ありがとうございます。

本書には、AWS CDKの公式ドキュメントにあるベストプラクティスと違うことを書いているように見える箇所がいくつかあります。公式ドキュメントと読み比べて「どちらに従えばよいのか」と迷った方に向けて、この記事で整理します。

なお、本書には事実の誤りもいくつか見つかっています。正誤表は出版社（技術評論社）の本書のサポートページに掲載しているので、あわせて確認してください。

## あわせて読んでほしい資料

この記事では、公式ドキュメントのほかに、AWS CDK Conference Japanで発表された資料をいくつか引用します。どれも、CDKを使い始めた方に読んでほしい資料です。

[「AWS CDKのあるあるお悩みに答えたい」](https://speakerdeck.com/tmokmss/answering-cdk-faqs)（AWS CDK Conference Japan 2023）は、言語の選び方、Stackの分け方、テストの書き方、複数環境の定義方法といった、最初に迷うポイントごとに選択肢とメリット・デメリットを並べています。答えを1つに決めつけず、プロジェクトごとに自分で決めるための考え方が書かれているのが良いところです。資料の中でも勧めているとおり、CDKに少し慣れてから読むと、より役に立ちます。

[「初心者がおさえておきたいAWS CDKのベストプラクティス 2024」](https://speakerdeck.com/konokenj/cdk-best-practice-2024)（同 2024）は、Gitの使い方からStackの分け方、パラメータの渡し方、スナップショットテストまでを20項目にまとめたもので、いくつかの項目には公式ドキュメントへのリンクが付いています。

[「ご注文の差分はこちらですか？ 〜 AWS CDK のいろいろな差分検出と安全なデプロイ」](https://speakerdeck.com/konokenj/cdk-snapshot-diff-drift)（同 2025）は、スナップショットテスト、`cdk diff`、`cdk drift`がそれぞれ何と何を比べているのかを図で整理しています。

本書を読む前でも後でも、ぜひあわせて読んでみてください。

## Stackをいつ分けるか

[公式のベストプラクティス](https://docs.aws.amazon.com/cdk/v2/guide/best-practices.html)には「できるだけ多くのリソースを同じStackに置き、分けたい理由がはっきりするまでは一緒にしておく」とあります。「AWS CDKのあるあるお悩みに答えたい」でも、基本ルールは「必要がないなら分けない」です。分けるとStack間の参照の扱いが面倒になること、依存関係のあるStackは並列にデプロイできないのでかえって遅くなることが、理由として挙げられています。

本書の第4章も、実はこの考え方から出発しています。判断フローでは、複数のチームが関わるか、変更頻度が大きく違うか、CloudFormationのクォータに近づいているかを順に確認し、どれにも当てはまらなければStackは1つのままでよい、としています。それでも分割の例が多いのは、エンタープライズの案件ではネットワークやセキュリティを別のチームが管理していることが多く、1つ目の条件に当てはまりやすいからです。

ただ、第2章では分割のメリットとして「全体のデプロイ時間を大幅に短縮できます」と書きました。これは言い過ぎでした。Stackを分けても、依存関係があれば順番にデプロイすることになるので、全体の時間が短くなるとは限りません。また、第4章の「クォータによる分割」では、上限500に対して180個と上限に収まっているStackを、管理のしやすさを理由にリソースの種類ごとに分ける例を載せました。これは同じ章の判断フロー「上限に余裕があるうちは分割の理由になりません」と矛盾する誤りだったので、正誤表で訂正しています。上限に収まっているなら、リソースの種類ごとに分ける必要はありません。

初めてCDKを使うなら、「AWS CDKのあるあるお悩みに答えたい」のとおり、まずは分けずに始めてください。資料に挙がっている理由（リソース数の上限や、アカウント・リージョンをまたぐデプロイなど）か、本書の判断フローの条件に当てはまったら、そこで分ければ十分です。

なお、データを持つリソースとそれ以外を分けるかどうか（変更頻度の違いによる分割）は、人によって意見が分かれます。公式はこの分割を検討してよいとしていますが、Stackは1つにまとめて、データを持つリソースは削除保護や`RemovalPolicy`で守れば十分だという意見もあります。本書は、第4章「ライフサイクルによる分割」で、公式の勧めに沿ってデータを持つリソースを別のStackに分け、termination protectionを有効にする立場を取っています。データを誤って消したときの影響が大きい本番環境では、この分割をおすすめします。

## 環境ごとの設定値をどう渡すか

公式は「本番を含むすべての環境をコードで定義し、環境ごとの設定値もコードに書く」ことを勧めています。「初心者がおさえておきたいAWS CDKのベストプラクティス 2024」も、AWSアカウントIDやリージョンも含めて設定値をすべてコミットし、パラメータはApp（CDKアプリの一番上の階層）で決めてStackに渡す、としています。こうしておくと、どのコミットからでも同じテンプレートが合成されるので、`cdk deploy --app cdk.out`で1回のビルド結果を各環境へ順番に展開できます。

一方、本書の第5章では、`--context env=prod`のようにデプロイ時のコマンド引数で環境を選ぶやり方を最初に紹介し、CI/CDの例でもこのやり方を使いました。AWS Hero 2名の共著記事[「CDK Environment Management: Static vs Dynamic Stack Creation」](https://dev.to/aws-heroes/cdk-environment-management-static-vs-dynamic-stack-creation-383l)は、全環境を一度に合成するやり方と、コマンド引数で1つの環境を選ぶやり方を比べたうえで、どちらも本番で広く使われている妥当なやり方で、どちらかが正解というわけではないとしています。本書もこの立場です。そのうえで、第5章ではコマンド引数で選ぶやり方を先に紹介しました。同じ章で紹介している「環境名を受け取って設定値を返すクラス」や、`cdk.json`のcontextに書いた環境ごとの設定と組み合わせやすいためです。

コマンド引数で選ぶやり方は、開発者ごとの一時的な環境を作りやすく、合成するのが選んだ環境だけで済むのがメリットです。全環境を一度に合成するやり方は、`cdk synth`を1回実行するだけで本番を含む全環境の設定ミスを見つけられ、同じビルド結果を各環境に順番に展開できるのがメリットです。

どちらを選ぶにしても、設定値そのものはリポジトリにコミットしたファイル（`cdk.json`のcontextを含む）に書いておき、デプロイのたびに手で値を渡すのはやめましょう。コマンド引数で渡すのは、どの環境を選ぶかだけにします。迷ったら、公式と「初心者がおさえておきたいAWS CDKのベストプラクティス 2024」が勧める全環境を一度に合成するやり方から始めて、開発者ごとの環境が必要になったらコマンド引数での切り替えを足すのがおすすめです。

あわせて、CDKが問い合わせ結果を保存する`cdk.context.json`もリポジトリにコミットしてください。本書ではこのファイルを手で編集しないよう説明していましたが、コミットすることは書いていませんでした。

## アプリケーションコードをCDKでデプロイするか

公式は「インフラと実行時のコードは同じパッケージに置く」ことをベストプラクティスとしています。Lambda関数のコードやコンテナイメージをCDKのアセットとして扱えば、インフラとアプリケーションを1つのパイプラインで変更・テスト・デプロイできます。ECRとECSのどちらを先に作るか、という問題も起きません。

ただ、この話題は現場によってやり方が分かれます。CDK自身も、イメージタグやLambdaのコードを外から渡す仕組み（[`TagParameterContainerImage`](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_ecs.TagParameterContainerImage.html)や[`CfnParametersCode`](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda.CfnParametersCode.html)）を用意していますし、[AWS Compute Blogの記事](https://aws.amazon.com/blogs/compute/modernizing-deployments-with-container-images-in-aws-lambda/)でも、組織がECRやS3を中央で管理していて、アプリケーションのパイプラインを分ける必要があるケースが取り上げられています。ECSでは、ecspressoなどのツールでアプリケーションのデプロイをCDKから切り離す構成の事例もあります。著者の一人も、実際の案件でecspressoを使い、ECSのアプリケーションのデプロイをCDKから分離しました。ecspressoではタスク定義をアプリケーションのリポジトリに置けるので、環境変数やイメージの変更をアプリケーションのチームだけで進められました。また、CodeDeployを使ったBlue/Greenデプロイをecspressoから扱えたことも、分離してよかった点です。

本書の第5章では、アプリケーションコードの扱いを「CDKでリリースすべきでないもの」という見出しの下で説明しました。本文では公式の推奨も紹介し、2つのやり方のメリットとデメリットを比べましたが、見出しや「良い例」というラベルのせいで、公式の推奨が間違っているように読める書き方になっていました。別のパイプラインで扱うやり方を取り上げたのは、アプリケーションのチームとインフラのチームが分かれている現場を想定していたためです。チームが分かれていると、インフラを変更できる人とアプリケーションを変更できる人の権限も分けたくなります。1つのパイプラインにまとめると、この権限を分けにくくなります。

1つのチームでインフラとアプリケーションの両方を見ているなら、まずはアセットとしてデプロイするやり方を使ってください。チームが分かれていて、変更の権限も分けたい場合は、別のパイプラインに分けるやり方が選択肢に入ります。本書のLambda関数の例では、CDK側には仮のコードを置き、実際のコードは別のパイプラインが反映する形にしています。この形では、CDKのコードを見ても、実際にどのコードが動いているかは分かりません。リリースしたコードのバージョンは、別のパイプラインで記録しておいてください。

## リソースに物理名を付けるか

公式は「物理名を付けず、CDKが生成する名前を使う」ことを勧めています。名前を固定すると、同じアカウントに同じStackを2回デプロイできなくなりますし、作成後に変更できないプロパティを変えたときのリソースの置き換えにも失敗するからです。

本書で物理名を付けた主な例は4つあります。そのうち2つには理由があります。

第5章の「同一アカウント内でのマルチ環境運用」で`myapp-dev-vpc`のようにリソース名に環境名を入れているのは、アカウントを分けられない場合に、名前の接頭辞とタグを使ってIAMポリシーで環境間のアクセスを制御するためです。本書ではこれを公式の推奨から外れる理由があるケースとして扱い、同じ節で、エンタープライズではアカウントを分けるべきで、このやり方は簡易的な選択肢だとも書きました。

第4章の`cdk import`の例でバケット名を書いているのは、取り込む既存のバケットを指定するためです。

一方で、残りの2つには理由がありません。第2章の「保守性の向上」で`create_secure_bucket(self, "DataBucket", "my-data-bucket")`のように名前を渡している例は、共通関数の使い方を示すための例です。第4章の共通ログバケットの例で`bucket_name="my-app-logs"`としているのも、Stackの分け方を説明するための例です。どちらも、名前を付けることに意図はありません。

共通ログバケットの例ではバケットをオブジェクトのまま各Stackに渡しているので、Stack間をつなぐだけなら名前は要りません。ログ分析の仕組みなど、CDKの外から名前で参照する場合は名前を決めておきます。その場合も、S3のバケット名はすべてのAWSアカウントの間で重複できないので、アカウントIDや環境名を名前に含めてください。固定の文字列のままだと、別の環境にデプロイしたときに作成が失敗します。

外部のシステムから決まった名前で参照される場合、上のように1つのアカウントに複数の環境を置く場合、既存のリソースを取り込む場合を除けば、基本はCDKが生成する名前を使ってください。アカウントを環境ごとに分けているなら、名前に環境名を入れなくても環境は区別できます。コンソールで見分けやすくしたいときは、`Stage`やStackのConstruct IDに環境名を入れておけば、生成される名前にも環境名が入ります。

## ブランチと環境をどう対応させるか

本書の第5章では、develop・staging・mainの3つの長期ブランチをそれぞれの環境に対応させるGit Flowの例を紹介しました。一方、「初心者がおさえておきたいAWS CDKのベストプラクティス 2024」は、大規模で複雑なマージが必要になる長命のブランチは作らず、常に全Stackのデプロイから始めることを勧めています。Git Flowを考案したVincent Driessen氏自身も、[元の記事](https://nvie.com/posts/a-successful-git-branching-model/)に追記した注記で、継続的デリバリーをしているチームにはGitHub Flowのような、もっとシンプルなやり方を勧めています。

ただ、AWS Prescriptive Guidanceの[「Choosing a Git branching strategy for multi-account DevOps environments」](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/advantages-and-disadvantages-of-the-gitflow-strategy.html)では、Git Flowを、リリースとコンプライアンスの要件が厳しい大規模で分散したチームに向くやり方として紹介しています。同じページで、本番への頻繁なリリースには向かないとも書かれています。本書がGit Flowを紹介したのは、リリースの承認手続きが決まっている金融機関などの現場を想定していたためです。Git Flowと、1本のmainブランチで運用するやり方のどちらか一方だけが正しい、という立場ではありません。

本番へ頻繁にリリースしたいチームや、決まった承認手続きのないチームなら、1本のmainブランチと短命の作業ブランチで運用し、全Stackのデプロイから始めるのがおすすめです。リリースの周期や承認手続きが決まっている組織なら、Git Flowも選択肢に入ります。その場合も、環境ごとの設定はブランチごとに変えず、「環境ごとの設定値をどう渡すか」で書いたようにコードに書いておくと、ブランチ間で設定が食い違う事故を防げます。

## 迷ったときはどこから始めればいいか

Stackの分け方と物理名は、この記事や本書で挙げたような理由に当てはまらなければ、公式のとおりにしてください。設定値の渡し方、アプリケーションコードの扱い、ブランチの分け方は、チームの体制とリリースの進め方で選び方が変わります。迷ったら[公式のベストプラクティス](https://docs.aws.amazon.com/cdk/v2/guide/best-practices.html)から始めて、本書が想定した条件（複数チームでの分担や、決まったリリースの承認手続きなど）に自分の現場が当てはまったときに、本書のやり方を試してみてください。

## 参考資料

- AWS「Best practices for developing and deploying cloud infrastructure with the AWS CDK」AWS CDK v2 Developer Guide https://docs.aws.amazon.com/cdk/v2/guide/best-practices.html
- 友岡雅志「AWS CDKのあるあるお悩みに答えたい」AWS CDK Conference Japan 2023（2023-05-20） https://speakerdeck.com/tmokmss/answering-cdk-faqs
- 高野賢司「初心者がおさえておきたいAWS CDKのベストプラクティス 2024」AWS CDK Conference Japan 2024（2024-07-06） https://speakerdeck.com/konokenj/cdk-best-practice-2024
- Thorsten Höger、Kenta Goto「CDK Environment Management: Static vs Dynamic Stack Creation」DEV Community（2025-09-25） https://dev.to/aws-heroes/cdk-environment-management-static-vs-dynamic-stack-creation-383l
- AWS「Advantages and disadvantages of the Gitflow strategy」AWS Prescriptive Guidance https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/advantages-and-disadvantages-of-the-gitflow-strategy.html
- AWS Compute Blog「Modernizing deployments with container images in AWS Lambda」（2021-11） https://aws.amazon.com/blogs/compute/modernizing-deployments-with-container-images-in-aws-lambda/
- Vincent Driessen「A successful Git branching model」Note of reflection（2020-03-05） https://nvie.com/posts/a-successful-git-branching-model/
- 高野賢司「ご注文の差分はこちらですか？ 〜 AWS CDK のいろいろな差分検出と安全なデプロイ」AWS CDK Conference Japan 2025（2025-07-12） https://speakerdeck.com/konokenj/cdk-snapshot-diff-drift
