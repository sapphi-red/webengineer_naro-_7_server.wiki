# `auth` テーブル
| Field      | Type         | Null | Key | Default | Extra |説明|
|------------|--------------|------|-----|---------|-------|---|
| id         | varchar(30)  | NO   | PRI | NULL    |       |ユーザーID|
| hashed_pass | varchar(200) | NO   |     | NULL    |       |ハッシュ化されたパスワード|
