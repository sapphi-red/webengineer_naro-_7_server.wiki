# `auth` テーブル
| Field      | Type         | Null | Key | Default | Extra |説明|
|------------|--------------|------|-----|---------|-------|---|
| id         | varchar(30)  | NO   | PRI | NULL    |       |ユーザーID|
| hashed_pass | varchar(200) | NO   |     | NULL    |       |ハッシュ化されたパスワード|

# `user` テーブル
| Field | Type        | Null | Key | Default | Extra |説明|
|-------|-------------|------|-----|---------|-------|---|
| id    | varchar(30) | NO   | PRI | NULL    |       |ユーザーID|
| name  | varchar(30) | NO   |     | NULL    |       |表示名|

# `post` テーブル
| Field        | Type                | Null | Key | Default | Extra          |説明|
|--------------|---------------------|------|-----|---------|----------------|---|
| id           | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |投稿のID|
| content      | bigint(20) unsigned | YES  |     | NULL    |                |添付画像などの紐づけID|
| desc         | text                | NO   |     | NULL    |                |文章|
| created_user | varchar(30)         | NO   |     | NULL    |                |作ったユーザーのID|
| created_date | datetime            | NO   |     | NULL    |                |作成日時|
