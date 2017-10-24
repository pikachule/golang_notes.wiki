```
sr:=theTime.Unix()
fmt.Println(theTime)
fmt.Println(sr)
dataTimeStr:=time.Unix(sr,0).Format(timeLayout)
fmt.Println(dataTimeStr)
```