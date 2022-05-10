# Authentication
**Sign-in method**タブで設定変更

## ログイン プロバイダ
- Google追加（追加時の手順は[こちら](https://blog.katsubemakito.net/firebase/firebase-authentication-google-web1)）
- GitHub追加（追加時の手順は[こちら](https://blog.katsubemakito.net/firebase/firebase-authentication-github-web1)）

# Cloud Firestore
**ルール**タブで設定変更
```
allow read, write: if false;
```
　↓
```
allow read, write: if request.auth != null;
```


# Storage
**Rules**タブで設定変更
```
allow read, write: if false;
```
　↓
```
allow read, write: if request.auth != null;
```
