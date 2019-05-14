···
package main

import (
        "fmt"
        "github.com/syndtr/goleveldb/leveldb"
        "strconv"
)

var (
        db, _ = leveldb.OpenFile("DB", nil)
        dbret string
)

func main() {

        defer db.Close()
        dbPut("abc", "")
        dbret, _ = dbGet("abc")

        for i := 0; i < 10000; i++ {
                dbPut("abc", dbret+strconv.Itoa(i))
                dbret, _ = dbGet("abc")
        }
        fmt.Printf("--------%s\n", dbret)
}

func dbPut(key string, value string) {
        db.Put([]byte(key), []byte(value), nil)
}
func dbGet(key string) (string, error) {
        value, err := db.Get([]byte(key), nil)
        return string(value[:]), err
}

···

1万次读写约8秒
'''
real	0m7.922s
user	0m2.403s
sys	0m0.825s
'''

1千次读写约0.6秒
'''
real	0m0.584s
user	0m0.491s
sys	0m0.123s
'''

考虑到工具读写频次不高，此性能已满足