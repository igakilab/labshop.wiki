##クライアントの起動
mongodbの実行ファイルのあるディレクトリに(例:c:\Program Files\mongodb\...\bin)にある、mongo.exeを起動する  
```
...> mongo <DB名>
```
`<DB名>`を選択した状態でクライアントを起動する  
指定なしで起動した場合、`test`を選択して起動する

##コマンド集
###db操作
`DB`: DB名
####db一覧
```
> show dbs
```
####dbの変更(作成)
```
> use DB
```
dbを選択した状態でコレクションを作成すると、dbが自動的に作成される
####dbの削除
```
> DB.dropDatabase();
```

###コレクション操作
`COL`: コレクション名
####コレクション一覧 
```
> show collections
```
####コレクション作成 
```
> db.createCollection('COL');
```
####コレクション削除
```
> db.COL.drop();
```