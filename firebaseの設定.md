# Authentication
**Sign-in method**タブで設定変更

## ログイン プロバイダ
- Google追加
- GitHub追加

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
