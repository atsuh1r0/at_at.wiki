# 主に使用するコマンド

### 起動
```bash
supabase start
```

### 停止
```bash
supabase stop
```


### マイグレーションリストの表示
passwordは管理者より配布。
```bash
supabase migration list -p ************
```


### マイグレーションファイルの作成
- SQLを自作する方法
```bash
supabase migration new ********
```
`********`は作りたいファイルの名前。**なお本開発では基本的にこの方法は使わない。**

詳しくは開発ルールを参照。

- ローカルのダッシュボードで作成した差分をコードとして取り込む方法

http://localhost:54323 にアクセス。ローカル用のダッシュボードが開くのでそこでテーブル作成などの操作を実行。その後以下のコマンドを叩く。
```bash
supabase db diff -f ********
```
`********`は作りたいファイルの名前。**本開発ではこの方法を使用する。**

詳しくは開発ルールを参照。


### マイグレーションのロールバック&実行
```bash
supabase db reset
```


### types・型生成
DB変更後は基本的に以下のコマンドを叩いて都度型情報を更新する。
```bash
supabase gen types typescript --local > src/types/database.types.ts
```


### 状態確認
```bash
supabase status
```
表示されるStudio URLのダッシュボードでDB操作を行う。また、 Inbucket URLではローカルで送信したメールなどの受信を行う。

詳しくは開発ルールを参照。



# 開発ルール
