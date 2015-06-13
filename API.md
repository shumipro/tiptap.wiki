## top

topページ表示時のAPIというかpreloadデータかな？

### URL

GET: `/`

### Request

なし

### Response

- user情報（ログインしてたら）
- パフォーマー情報(List)（近くにいれば... 近く is どういうこと...? ）

example:

```
{

}
```

## /performer/:id

### Request

- `:id`: ビーコンから取れるUUID

### Response

- パフォーマーの情報


