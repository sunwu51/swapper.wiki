# 1 First of ALL
Assuming you have completed [this step](https://github.com/sunwu51/JVMByteSwapTool/wiki#3-bootstrap)
# 2 Watch
`Watch` is a function, that enhances specific method, and record the input and output params and time consuming.

Once you exec the cmd as following, you will get a string `Base64(123) = MTIz`
```bash
$ curl 'http://localhost:8080/base64?str=123'
Base64(123) = MTIz
```
Becuase the demo project has code like [this](https://github.com/sunwu51/jbs-demo/blob/master/src/main/java/com/example/demo/DemoApplication.java#L23)
```java
@GetMapping("/base64")
public ResponseEntity<String> base64(String str) {
   return ResponseEntity.ok("Base64("+str+") = " 
          + new BASE64Encoder().encode(str.getBytes()));
}
```
Enter the `className#MethodName` which is `com.example.demo.DemoApplication#base64` to the input of the Watch section in the Web UI. Then click the watch button, will get some logs in the right log window, which shows the transformer is added success.

![chrome_TlIc3s8ATz](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/f91a7d30-2d3c-4500-aec7-8139626e0f6c)

Run the cmd `curl 'http://localhost:8080/base64?str=123'` again , and have a look at the log window. The time consuming as well as input and output params have been printed, that is the `Watch`.

![ConEmu64_Q7uKeRXh6K](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/5366ebfc-3b72-4a2d-bdc7-79fe4384f8b5)

By default, the watch will effect 100 times. If you want to remove the watch monitor, click the `effected class` button, all of the effected classes will be list in a dialog. You can input the uuid of the transformer to delete it. Well, if you want to delete all the effects, click the `reset` button.
![chrome_NuMB87uYXM](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/539d4a95-46f8-4d0c-859c-71d262652f5a)


# 3 OuterWatch
Similar with `Watch`, `OuterWatch` enhances the outer method to record same things. 

`Watch` change the code of the method self:
```java
// watch
void mechod() {
    ...some code    // change the code, insert some code before and after original code
} 

==> 
void mechod() {
    ...record input params and start time
    ...some code    // change the code, insert some code before and after original code
    ...record output params and end time - start time
} 
```

`OuterWatch` change the code of outMethod:
```java
void outMethod() {
    ...some code
    innerMethod();   // change this line, insert some code before and after this line
    ...some code
}
==>
void outMethod() {
    ...some code
    ...record input params of innerMethod and start time
    innerMethod();   // change this line, insert some code before and after this line
    ...record output params and end time - start time
    ...some code
}
```
Outer watch the 

![chrome_bKbPEzsSpW](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/f2f3dcfc-788b-476b-8d13-fc2d378b947e)


# 4 Trace

# 5 ChangeBody

# 6 ChangeResult(OuterChangeBody)

# 7 Exec

# 8 ReplaceClass