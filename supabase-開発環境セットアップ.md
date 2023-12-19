## 1. CLIでsupabaseにログイン
### supabaseアカウントを作成
supabaseの個人アカウントを作成してください。
https://supabase.com/

### アクセストークンを取得
ダッシュボードにてアクセストークンを作成。トークンをコピーしておく。（作成直後しかコピーできないので注意）
https://supabase.com/dashboard/account/tokens
![スクリーンショット 2023-12-18 22 35 34](https://github.com/atsuh1r0/at_at/assets/90499315/ce7b23a1-6bb5-45f7-8fb7-1550e46f2bc8)

### CLIsupabaseにログインする
プロジェクトルートディレクトリにて
```bash
npx supabase login
```
アクセストークンを求められるため、先ほどコピーしたトークンを貼り付けてEnter⤵︎
![スクリーンショット 2023-12-18 22 35 49](https://github.com/atsuh1r0/at_at/assets/90499315/c0f44b16-ecad-4ed6-97b0-97b9bad45091)

## 2. プロジェクトと結び付ける
********************は本プロジェクトのReferenceIDが入る。

**ReferenceIDおよびpasswordは管理者によって配布される**。
```bash
npx supabase link --project-ref ********************
```
パスワードを求められるので入力してEnter⤵︎
![スクリーンショット 2023-12-18 22 45 50](https://github.com/atsuh1r0/at_at/assets/90499315/9528f89f-46cd-43f0-874d-9a720690889a)

## 3. ローカルDBの立ち上げ
```bash
npx supabase start
```
`supabase reset`を行わない限り2回目以降立ち上げた際もデータは継続される。
![スクリーンショット 2023-12-18 22 36 58](https://github.com/atsuh1r0/at_at/assets/90499315/331d29f6-644b-4daa-82f2-515ae21164ed)


## 4. .env.localの設定
1. 以下コマンドを叩き、`API URL`と`anon key`をコピー。
```bash
npx supabase status
```
2. ルートディレクトリに`.env.local`ファイルを作成し、以下をコピー&ペースト。**`SUPABASE_URL`及び`ANON_KEY`に先ほどコピーしたURLとkeyを貼り付け**。
```bash
## ローカル環境
NEXT_PUBLIC_SUPABASE_URL="**********************"
NEXT_PUBLIC_SUPABASE_ANON_KEY="************************"
```

## 5. ローカルDBのセットアップ
1. 以下のコマンドを叩くとルートディレクトリの`supabase/`のmigrationファイルの中身が随時実行され、ローカルのDBが構築される。
```bash
npx supabase db reset
```
![スクリーンショット 2023-12-18 22 56 05](https://github.com/atsuh1r0/at_at/assets/90499315/3ac2dfbe-d850-4e56-8550-44053282542d)


2. 以下のURLにアクセスし、右上の`Add User`->`Create a new user`を選択し任意のEmailとPasswordを入力、`Auto Confirm User?`にチェックを入れて`Create user`をクリック。


http://localhost:54323/project/default/auth/users


今後の開発ではこのユーザーでログインする。また、別ユーザーを作成する際もこの方法で作成することができる。


## 6. ローカルDBの停止
開発終了時は必ずローカルDBを停止する。
```bash
npx supabase stop
```
再開時は`supabase start`を再度打てばOK。



ローカルDBでの詳細な開発方法は以下を参照。

[supabase 開発方法&ルール](https://github.com/atsuh1r0/at_at/wiki/supabase-%E9%96%8B%E7%99%BA%E6%96%B9%E6%B3%95&%E3%83%AB%E3%83%BC%E3%83%AB)