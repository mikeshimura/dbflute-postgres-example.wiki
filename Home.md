## PostgresデータベースのExampleです。 ##

Download後、Go Pathをルートに設定して下さい。

PostgresのexampledbというTEST用DBを作ります。

ログイン exampledb　パスワード exampledbのアドミ権限を
作成後　空のexampledbを作って下さい。

コマンドプロンプトでdbflute_postgresqlフォルダに移り、
replace-schema.batを実行すると、exampledbのテーブルが作成されます。

ここで、jdbc.bat generate.bat sql2entity.bat を実行すると、Go ファイルが自動作成されます。


basic-test\bhvtest\bhv_test.go を go testで実行すれば、
TEST出来ます。

尚 member_idの自動生成用の sequenseが既に作成されているIDとダブってエラーになる場合があります。この場合は現在の値をダブらない様に大きく変更後実行して下さい。