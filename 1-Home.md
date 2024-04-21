Welcome to the JVMByteSwapTool wiki!

# 1 Introduce
`JVMByteSwapTool (jbs)` is a jvm diagnose tool that can swap the class bytecode without restart Java process. It's similar to [Alibaba Arthas](https://github.com/alibaba/arthas), but more lightweight, less code, also less features. I just add several most useful features to this tool. This tool has a very user-friendly web UI. It is easy to use, yet it possesses powerful features.


# 2 Install
Prepare java environment, of course, it's needed. This tool is built by Java 1.8, so you need a `Java >= 1.8`.

Download `swapper.jar` file with lastest verion from [release page](https://github.com/sunwu51/JVMByteSwapTool/releases), unzip the file, get a `swapper.jar`.
# 3 Bootstrap
First, start up a java process that you want to attach and swap bytecode. If you just want to have a try, you can run the `demo.jar` in the demo directory of this github repo. It's a simple spring boot project, [here](https://github.com/sunwu51/jbs-demo/tree/master) is the source code.
```bash
$ java -jar demo/demo.jar
# sprint start...

$ curl 'http://localhost:8080/add?a=1&b=2'
3

$ curl 'http://localhost:8080/base64?str=123'
Base64(123) = MTIz

$ curl 'http://localhost:8080/user/1'
{"id":1,"name":"A"}
```

Secondly, run the swapper.jar to attach this process.
```bash
$ java -jar swapper.jar
# choose the process
```
 
![mintty_313DpwrdZo](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/734227de-f4a9-4da8-af42-f40ee9435ff1)

Visit url `http://localhost:8000`, the web ui is showed as following.

![chrome_GHTgLJXXNp](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/9b8b8d2a-c7d2-4876-a995-e89cd6043578)

Go to the [usage](https://github.com/sunwu51/JVMByteSwapTool/wiki/2-Usage) wiki page, will show you how to use the jbs tool.

# 4 tui
In some cases, local network cannot connect to the server. So that, the web ui is unaccessable. You can also use the tui named `jbs-client`, also can get it from [release page](https://github.com/sunwu51/JVMByteSwapTool/releases).

Similar with web ui, using `tab` to change selection, `enter` to select.

![chrome_HlLPWXMbc7](https://github.com/sunwu51/JVMByteSwapTool/assets/15844103/e3d69170-ee3c-4998-8c95-ff0747ef47f2)
