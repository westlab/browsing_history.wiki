| Path | Description | 
| --- | --- |
| GET /browsings | すべての閲覧履歴を返す。 |
| HEAD /browsings | 閲覧履歴の総数を返す。 |
| GET /browsings/:ip | ipの閲覧履歴を返す。 |
| GET /words | 頻出する単語を返す。 |
| GET /rankings | 頻出度でソートしたランキングを返す。 |


# GET /browsings

- データはcreate_atを降順で返す。
- キーワードでdst_ip, src_ip, title, urlをOR検索し、ヒットしたものを返す。

Queries

| Field | Type | Default | Description
| --- | --- | --- | ---
| keyword | string |  | 検索キーワード
| page | integer | 1 | ページ指定
| limit | integer | 100 | 取得件数 (範囲1~100)

```
GET /browsings?page=1&limit=100

```

```
HTTP/1.1 200 OK
Content-Type: appication/json
X-Data-Count: 2

[
{
   "id": 1,
   "src_ip": "10.24.1.1",
   "dst_ip": "10.24.1.2",
   "title": "西研",
   "url": "west.sd.keio.ac.jp",
   "browsing_time": 10,
   "created_at": "2014-09-10 13:49:24"
},
{
   "id": 2,
   "src_ip": "10.24.1.1",
   "dst_ip": "10.24.1.2",
   "title": "西研",
   "url": "west.sd.keio.ac.jp",
   "browsing_time": 10,
   "created_at": "2014-09-10 13:49:24"
}
]
```

# HEAD /browsings

- GET /borwsingsのHTTP headerのみを返すもの

```
HEAD /browsings

```

```
HTTP/1.1 200 OK
Content-Type: appication/json
X-Data-Count: 2
```


# GET /browsings/:ip

特定の人間(src_ip)の履歴を降順で返す。

```
GET /browsings/10.24.1.1

```

```
HTTP/1.1 200 OK
Content-Type: appication/json
X-Data-Count: 2

[
{
   "id": 1,
   "src_ip": "10.24.1.1",
   "dst_ip": "10.24.1.2",
   "title": "西研",
   "url": "west.sd.keio.ac.jp",
   "browsing_time": 10,
   "created_at": "2014-09-10 13:49:24"
},
{
   "id": 2,
   "src_ip": "10.24.1.1",
   "dst_ip": "10.24.1.2",
   "title": "西研",
   "url": "west.sd.keio.ac.jp",
   "browsing_time": 10,
   "created_at": "2014-09-10 13:49:24"
}
]
```

# GET /rankings/domain

頻出度でソートしたドメインを降順で返す。
ドメインなので、すべてのURLをパースしなければならない。

```
GET /rankings/domain

```

```
HTTP/1.1 200 OK
Content-Type: appication/json
X-Data-Count: 2

[
{
   "url": "http://google.com",
   "count": 100
},
{
   "url": "http://yahoo.com",
   "count": 90
}

]
```


# GET /rankings/src_ip

web ページを見ている回数が多い順で返す。

```
GET /rankings/src_ip

```

```
HTTP/1.1 200 OK
Content-Type: appication/json
X-Data-Count: 2

[
{
   "name": "10.24.1.1",
   "count": 100
},
{
   "name": "10.24.1.2",
   "count": 90
}

]
```



# GET /pofiles/:ip

```
/profiles/10.24.1.1
```


```
{
 "src_ip": "10.24.1.1",
  "most_view":{ "url":"http://foo.bar",
                "time": 1231234}
  "number_of_view":123
}
```


# GET /histograms/http

```
/histograms/http

[
{ "time": "10:00", "count": 100},
{ "time": "10:10", "count": 200},
{ "time": "10:20", "count": 300}
]
```


