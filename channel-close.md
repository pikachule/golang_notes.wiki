```
package main

import (
	"fmt"
)

func main() {
	c := make(chan int, 10)
	c <- 1
	c <- 2
	c <- 3
	c <- 4
	c <- 5
	close(c)

	for {
		i, ok := <-c
		if !ok {
			fmt.Println("channel closed")
			break
		}
		fmt.Println(i)
	}
}

```