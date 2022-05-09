## 5/8/2022

Managed to get unmarshaling working finally. Turns out that structs cannot have a beginning lowercase letter for their field names for some reason. I believe it is due to private/public conventions, but very strange.

Learned how to handle threading/concurrency in Go.

`go DoStuff` will mark the action as async. Unsure when it decides to spawn a new thread.

Discovered that channels are what can be used to communicate between go functions. Something like `func (message chan string)`