```mermaid
erDiagram

task {
  int id
  int status
  string title
  detetime deadline
}
```

|status|意味|
|---|---|
|0| 未着手|
|1|着手中|
|2|完了|
|-1|削除