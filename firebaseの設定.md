# Authentication


# Cloud Firestore
ルールタブで設定変更
```
allow read, write: if false;
```
　↓
```
allow read, write: if request.auth != null;
```


# Storage
Rulesタブで設定変更
```
allow read, write: if false;
```
　↓
```
allow read, write: if request.auth != null;
```
