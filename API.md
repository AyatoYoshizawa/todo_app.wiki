まだ、アイデアレベルだが、概ね下記のようになるようにDRF側（Spectacular で）にREST API の定義を実装する。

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