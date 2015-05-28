# word

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| word | varchar(255) | false |  | | htmlからパースされたword |
| count | int(11) | false |  | | 処理のされたhtmlの中のwordの出現回数 |
| timestamp | datetime | false| | index_word_on_timestamp | 処理が終了した時間 |


# negi_meta
Store meta data like KVS

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| name | varchar(255) | false | ture |unique_negi_meta_on_name |  name |
| value | text |  |  | | value |

# browsing_history

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| src_ip | varchar(255) | false |  | index_browsing_history_on_src_ip|  soruce IP |
| dst_ip | varchar(255) | false | | |  destination IP |
| src_port | int(11) | false | | | source port  |
| dst_port | int(11) | false |  | |destination port  |
| timestamp | datetime | false |  | index_browsing_history_on_timestamp |datetime when url is accessed  |
|title | text |  |  | | title |
|url | text |  |  |  |URL |
|browsing_time | float |  |  |   |