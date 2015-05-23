wordcount

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| word | string | false |  | | htmlからパースされたword |
| count | integer | false |  | | 処理のされたhtmlの中のwordの出現回数 |
| timestamp | datetime | false| | | 処理が終了した時間 |
