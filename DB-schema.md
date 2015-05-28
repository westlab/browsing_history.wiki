# word

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| word | string | false |  | | htmlからパースされたword |
| count | integer | false |  | | 処理のされたhtmlの中のwordの出現回数 |
| timestamp | datetime | false| | | 処理が終了した時間 |


# negi_meta
Store meta data like KVS

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| name | varchar(255) | false | index_negi_meta_on_name | |  name |
| value | text | false |  | | value |

