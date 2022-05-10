## 5/9/2022

Still trying to remember pointers. lol. 

&: I believe this is to reference (get) the pointer of a variable. If you have a variable x, &x will give you x's pointer. You can also use it shorthand to create and reference a new struct object. &MyStruct{} will create a new MyStruct and hand you the pointer. 

*: * has been trying to confuse me. It's used in two cases. It signifies that something (a parameter) is a pointer. func doStuff(*x int) {} allows you to manipulate x directly. * also can dereference a pointer into the value. *x will get x's value. 

## 5/8/2022

Managed to get unmarshaling working finally. Turns out that structs cannot have a beginning lowercase letter for their field names for some reason. I believe it is due to private/public conventions, but very strange.

Learned how to handle threading/concurrency in Go.

`go DoStuff` will mark the action as async. Unsure when it decides to spawn a new thread.

Discovered that channels are what can be used to communicate between go functions. Something like `func (message chan string)`