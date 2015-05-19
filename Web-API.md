| Path | Description | 
| --- | --- |
| GET /browsings | すべての閲覧履歴を返す。 |
| HEAD /browsings | 閲覧履歴の総数を返す。 |
| GET /browsings/:ip | ipの閲覧履歴を返す。 |
| GET /words | 頻出する単語を返す。 |


# GET /browsings
```
GET /browsings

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
   "id": 1,
   "src_ip": "10.24.1.1",
   "dst_ip": "10.24.1.2",
   "title": "西研",
   "url": "west.sd.keio.ac.jp",
   "browsing_time": 10,
   "created_at": "2014-09-10 13:49:24"
}
]
```

