这里是lua用到的所有的头文件
在我的linux下，条件
```cpp
#include <assert.h>
#include <ctype.h>
#include <errno.h>
#include <float.h>
#include <limits.h>
#include <locale.h>
#include <math.h>
#include <setjmp.h>
#include <signal.h>
#include <stdarg.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
```
我是通过`cat *.c *.h | grep "#include <" | sort | uniq`得到这些头文件的。
其中以下头文件因为条件编译的原因实际上没有被引用
```cpp
#include <dlfcn.h>
#include <io.h>
#include <readline/history.h>
#include <readline/readline.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>
#include <windows.h>
```
每个人迁移头文件并写出测试代码，可以通过在引用这个头文件的代码里注释掉这个头文件，看红色高亮的部分来知道具体使用的哪些调用

除非它需要我们实现lua并不需要的新机制或者系统调用，否则尽量完整移植，不要删功能