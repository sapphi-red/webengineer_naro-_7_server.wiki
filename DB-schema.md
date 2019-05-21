# `auth` テーブル
| Field      | Type         | Null | Key | Default | Extra |説明|
|------------|--------------|------|-----|---------|-------|---|
| Id         | varchar(30)  | NO   | PRI | NULL    |       |ユーザーID|
| HashedPass | varchar(200) | NO   |     | NULL    |       |ハッシュ化されたパスワード|