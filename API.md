実際の開発ではDRFの定義を元に自動生成したものを使うが、とりあえずアイデアをまとめるために、これを書いた。

一覧取得（検索条件はクエリーストリングにする）
```
GET /api/v1/tasks/?status=&title=
```

詳細取得

```
GET /api/v1/tasks/{id}
```

新規作成

```
POST /api/v1/tasks/
```

更新

```
PUT /api/v1/tasks/{id}
```

削除

```
DELETE /api/v1/tasks/{id}
```