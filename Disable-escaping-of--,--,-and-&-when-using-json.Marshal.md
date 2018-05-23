```
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
)

func BuildJson(data map[string]interface{}) ([]byte, error) {
	buf := bytes.NewBufferString("")
	encoder := json.NewEncoder(buf)
	encoder.SetEscapeHTML(false)
	if err := encoder.Encode(&data); err != nil {
		return nil, err
	} else {
		return buf.Bytes(), nil
	}
}

func main() {
	data := make(map[string]interface{})
	data["a"] = "<p>hello world</p>"
	b, err := BuildJson(data)
	if err != nil {
		panic(err)
	}
	fmt.Println(string(b))
}
```