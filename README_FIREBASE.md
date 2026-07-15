# 行政書士試験2026 合格ナビ — Firebase設定

## 実装済みの同期機能

- Googleアカウントでログイン
- 未ログイン時はブラウザのLocalStorageへ保存
- ログイン時に端末とクラウドの履歴を安全に統合
- 解答履歴は日別のFirestoreドキュメントに保存
- 古い端末からログインしても、新しい解答履歴を削除しない
- 「今すぐ同期」「クラウドから読込」「この端末を保存」
- Google認証・Firestore読込・書込・削除の接続テスト
- 同期エラーのコードと内容を画面表示

## Firebaseコンソールで必要な設定

### 1. Googleログインを有効化

1. Firebaseコンソールで `gyoseishoshi-f10a0` を開く
2. **Authentication** → **Sign-in method**
3. **Google** を有効化
4. プロジェクトのサポートメールを選択して保存

### 2. Cloud Firestoreを作成

1. **Firestore Database** → **データベースの作成**
2. Standard editionを選択
3. 本番環境モードで作成
4. 利用地域を選択

### 3. セキュリティルールを設定

Firestore Database → **ルール** に、同梱の `firestore.rules` の内容を貼り付けて公開してください。

このルールでは、ログインユーザー本人だけが `users/{uid}/...` を読み書きできます。

### 4. 公開ドメインを承認

Authentication → **Settings** → **Authorized domains** に、公開先のドメインを追加します。

例：

- `your-project.vercel.app`
- 独自ドメインを使う場合はそのドメイン
- ローカル開発をする場合は `localhost`

`file://` で直接開いた場合、問題演習と端末保存はできますが、Googleログインは利用できません。Googleログインを使う場合はVercelなどのHTTPS環境で公開してください。

## 公開後の確認

1. アプリの **データ管理** を開く
2. **Googleでログイン**
3. **接続テスト**を押す
4. 「Google認証・Firestore読込・書込・削除が正常です」と表示されることを確認
5. 問題を1問解き、「クラウドへ自動保存」の後に同期完了となることを確認

## Firestoreの保存場所

- 進捗情報：`users/{uid}/apps/gyoseishoshi2026`
- 解答履歴：`users/{uid}/apps/gyoseishoshi2026/history/{YYYY-MM-DD}`
- 接続テスト：一時的に `users/{uid}/apps/gyoseishoshi2026/meta/connectionTest` を作成し、確認後に削除

FirebaseのWeb APIキーはブラウザアプリに含める前提の識別情報です。データ保護はAPIキーの秘匿ではなく、AuthenticationとFirestore Security Rulesで行います。
