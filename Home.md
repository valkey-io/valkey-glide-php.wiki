For general valkey-glide concepts, see [here](https://github.com/valkey-io/valkey-glide/wiki/General-Concepts)
### Command support status

| cmd type                 | PHP              |
| ------------------------ | ---------------- |
| ping                     | Done             |
| info                     | Done.            |
| Config get               | Done.            |
| Config set               | Done.            |
| Config rewrite           | Done.            |
| Config resetstat         | Done.            |
| incrby                   | Done.            |
| incr                     | Done.            |
| incrbyfloat              | Done.            |
| decr                     | Done             |
| decrby                   | Done             |
| del                      | Done.            |
| select                   | Done             |
| client ID                | Done             |
| multi                    | Not started      |
| exec                     | Not started      |
| client getname           | Done             |
| auth                     | API not required |
| set                      | Done.            |
| mset                     | Done.            |
| mget                     | Done             |
| get                      | Done.            |
| hset                     | Done.            |
| sadd                     | Done.            |
| srem                     | Done.            |
| smembers                 | Done.            |
| scard                    | Done.            |
| hmset                    | deprecated       |
| exists                   | Done.            |
| command                  | N/A              |
| readonly                 | N/A              |
| hget                     | Done.            |
| hgetall                  | Done.            |
| hdel                     | Done.            |
| hmget                    | Done.            |
| hexists                  | Done.            |
| hincrby                  | Done.            |
| hincrbyfloat             | Done.            |
| expire                   | Done.            |
| pexpireat                | Done.            |
| pexpire                  | Done.            |
| expireat                 | Done.            |
| lpush                    | Done.            |
| lpop                     | Done.            |
| rpush                    | Done.            |
| rpop                     | Done.            |
| rpoplpush                | deprecated       |
| llen                     | Done.            |
| lrem                     | Done.            |
| ltrim                    | Done.            |
| lrange                   | Done.            |
| unlink                   | Done             |
| ttl                      | Done.            |
| publish                  | Not started      |
| subscribe                | Not started      |
| eval                     | Not started      |
| evalsha                  | Not started      |
| script API (load + eval) | Not started      |
| script exists            | Not started      |
| script flush             | Not started      |
| script kill              | Not started      |
| scan                     | Done.            |
| zrangebyscore            | deprecated       |
| zremrangebyscore         | Done.            |
| setnx                    | deprecated       |
| bgsave                   | Not needed       |
| setex                    | deprecated       |
| zadd                     | Done.            |
| zrem                     | Done.            |
| zrange                   | Done.            |
| unsubscribe              | Not started      |
| psubscribe               | Not started      |
| zcard                    | Done.            |
| type                     | Done.            |
| echo                     | Done.            |
| brpop                    | Done.            |
| zremrangebyrank          | Done.            |
| psetex                   | deprecated       |
| flushall                 | Done.            |
| sscan                    | Done.            |
| flushdb                  | Done.            |
| xadd                     | Done.            |
| hlen                     | Done.            |
| hsetnx                   | Done.            |
| zrevrangebyscore         | deprecated       |
| watch                    | Not started      |
| sismember                | Done.            |
| pttl                     | Done.            |
| zscore                   | Done.            |
| dbsize                   | Done.            |
| zrevrange                | deprecated       |
| hscan                    | Done.            |
| unwatch                  | Not started      |
| hkeys                    | Done.            |
| xread                    | Done.            |
| readwrite                | API not required |
| zcount                   | Done.            |
| time                     | Done.            |
| append                   | Done.            |
| rename                   | Done.            |
| lindex                   | Done.            |
| punsubscribe             | Not started      |
| persist                  | Done.            |
| strlen                   | Done.            |
| zincrby                  | Done.            |
| xgroup create            | Done.            |
| xgroup createconsumer    | Done.            |
| xgroup delconsumer       | Done.            |
| xgroup destroy           | Done.            |
| xgroup setid             | Done.            |
| getset                   | Deprecated       |
| blpop                    | Done.            |
| zscan                    | Done.            |
| xreadgroup               | Done.            |
| pfadd                    | Done.            |
| renamenx                 | Done.            |
| zpopmin                  | Done.            |
| pfcount                  | Done.            |
| wait                     | Done.            |
| spop                     | Done.            |
| restore                  | Done.            |
| hvals                    | Done.            |
| sinter                   | Done.            |
| xtrim                    | Done.            |
| zrank                    | Done.            |
| zinterstore              | Done.            |
| xack                     | Done.            |
| object encoding          | Done.            |
| object freq              | Done.            |
| object idletime          | Done.            |
| object refcount          | Done.            |
| spublish                 | Not started      |
| ssubscribe               | Not started      |
| zrevrank                 | Done.            |
| pubsub channels          | Not started      |
| pubsub numpat            | Not started      |
| pubsub numsub            | Not started      |
| pubsub shardchannels     | Not started      |
| pubsub shardnumsub       | Not started      |
| sunion                   | Done.            |
| zunionstore              | Done.            |
| lset                     | Done.            |
| xclaim                   | Done.            |
| bitfield                 | Not started      |
| getrange                 | Done.            |
| randomkey                | Done.            |
| srandmember              | Done.            |
| dump                     | Done.            |
| xinfo consumers          | Done.            |
| xinfo groups             | Done.            |
| xinfo stream             | Done.            |
| setbit                   | Done.            |
| smove                    | Done.            |
| xrange                   | Done.            |
| xdel                     | Done.            |
| linsert                  | Done.            |
| xlen                     | Done.            |
| xpending                 | Done.            |
| discard                  | API not required |
| sunionstore              | Done.            |
| xrevrange                | Done.            |
| bzpopmin                 | Done.            |
| rpushx                   | Done.            |
| sort                     | Done.            |
| geoadd                   | Done.            |
| zrangebylex              | deprecated       |
| getbit                   | Done.            |
| msetnx                   | Done.            |
| sdiff                    | Done.            |
| setrange                 | Done.            |
| sinterstore              | Done.            |
| zpopmax                  | Done.            |
| georadius_ro             | Deprecated       |
| georadius                | Deprecated       |
| pfmerge                  | Done.            |
| bitcount                 | Done.            |
| sdiffstore               | Done.            |
| touch                    | Done.            |
| smismember               | Done.            |
| zremrangebylex           | Done.            |
| zrevrangebylex           | deprecated       |
| lpushx                   | Done.            |
| copy                     | Done.            |
| hrandfield               | Done.            |
| lpos                     | Done.            |
| geopos                   | Done.            |
| xautoclaim               | Done.            |
| zmscore                  | Done.            |
| bitop                    | Done.            |
| lastsave                 | Not started      |
| geosearch                | Done.            |
| function delete          | Done.            |
| function dump            | Done.            |
| function flush           | Done             |
| function kill            | Not started      |
| function list            | Done             |
| function load            | Done             |
| function restore         | Done             |
| function stats           | Not started      |
| zlexcount                | Done.            |
| zrandmember              | Done.            |
| replicaof                | API not required |
| bitfield_ro              | Not started      |
| fcall                    | Not started      |
| zdiffstore               | Done.            |
| move                     | Done.            |
| geohash                  | Done.            |
| bitpos                   | Done             |
| substr                   | Deprecated       |
| zdiff                    | Done.            |
| zrangestore              | Done.            |
| geodist                  | Done.            |
| georadiusbymember        | Deprecated       |
| bzpopmax                 | Done.            |
| zinter                   | Done.            |
| georadiusbymember_ro     | Deprecated       |
| sunsubscribe             | Not started      |
| zunion                   | Done.            |
| sortstore                | Not started      |
| sort_ro                  | Done.            |
| fcall_ro                 | Not started      |
| lmpop                    | Done.            |
| geosearchstore           | Done.            |
| zintercard               | Done.            |
| zmpop                    | Done             |
| bzmpop                   | Done             |
| lcs                      | Done.            |
| lolwut                   | Not started      |
| expiretime               | Done.            |
| pexpiretime              | Done.            |
| hstrlen                  | Done.            |
| blmove                   | Done.            |
| blmpop                   | Done.            |
| brpoplpush               | deprecated       |
| lmove                    | Done.            |
| sintercard               | Done.            |
| getdel                   | Done.            |
| getex                    | Done.            |
| quit                     | API not required |

### JSON Module

| cmd type       | PHP         |
| -------------- | ----------- |
| JSON.ARRAPPEND | Not started |
| JSON.ARRINDEX  | Not started |
| JSON.ARRINSERT | Not started |
| JSON.ARRLEN    | Not started |
| JSON.ARRPOP    | Not started |
| JSON.ARRTRIM   | Not started |
| JSON.CLEAR     | Not started |
| JSON.DEBUG     | Not started |
| JSON.DEL       | Not started |
| JSON.FORGET    | Not started |
| JSON.GET       | Not started |
| JSON.MGET      | Not started |
| JSON.NUMINCRBY | Not started |
| JSON.NUMMULTBY | Not started |
| JSON.OBJLEN    | Not started |
| JSON.OBJKEYS   | Not started |
| JSON.RESP      | Not started |
| JSON.SET       | Not started |
| JSON.STRAPPEND | Not started |
| JSON.STRLEN    | Not started |
| JSON.TOGGLE    | Not started |
| JSON.TYPE      | Not started |

### Vector Search Module

| cmd type       | PHP         |
| -------------- | ----------- |
| FT.CREATE      | Not started |
| FT.SEARCH      | Not started |
| FT.AGGREGATE   | Not started |
| FT.DROPINDEX   | Not started |
| FT.INFO        | Not started |
| FT._LIST       | Not started |
| FT.ALIASADD    | Not started |
| FT.ALIASDEL    | Not started |
| FT.ALIASUPDATE | Not started |
| FT._ALIASLIST  | Not started |
| FT.PROFILE     | Not started |
| FT.EXPLAIN     | Not started |
| FT.EXPLAINCLI  | Not started |
