```
package main

import (
	"crypto/sha1"
	"encoding/hex"
	"fmt"
)

func main() {
	s := "hello world1"
	h := sha1.New()
	h.Write([]byte(s))
	sha1_hash := hex.EncodeToString(h.Sum(nil))
	fmt.Println(s, sha1_hash)
}

```