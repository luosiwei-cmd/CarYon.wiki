# 更换自带对拍模式 使用 Special Judge

## 更换对拍模式

什么叫做对拍模式呢？其实就是比较您的程序输出文件和标准程序输出文件的方案。

CarYon 提供了两种对拍模式：`FULLtest`和`NOIPStyle`。

下面分别介绍两种比较方法。

`NOIPStyle` 是 `NOI` 系列比赛采用的比较方法，其规定是过滤掉每一行末的一个空格和行尾的换行。其他的地方进行逐元素的比较。

下面提供 `NOIPStyle` 的源码供参考：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define UKE -1
#define AC 1
#define WA 0
int compareFile(FILE* file_compared, FILE* file_checked){
    bool diff=0;
    int N=65536;
    char b1[N],b2[N];
    size_t s1,s2;
    while(1){   
		if(fgets(b1,N,file_compared)==NULL||fgets(b2,N,file_checked)==NULL){
			break;
		}  
        s1=strlen(b1);
        s2=strlen(b2);
        if((s1!=s2&&s1+2!=s2&&s1-2!=s2&&s1+1!=s2&&s1-1!=s2)||memcmp(b1,b2,min(s1,s2)-1)){
            diff=1;
            break;
        }
    }
    free(b1);
    free(b2);
    if(diff)
		return 0;
    else 
		return 1;
}
int main(int argc,char* argv[]){
	if(argc<=2){
		return UKE;
	}
	FILE* fuser=fopen(argv[1],"r");
	FILE* fstd=fopen(argv[2],"r");
	if(compareFile(fuser,fstd)==1){
		return AC;
	}
	else {
		return WA;
	}
	return 0;
} 
```

`FULLtest` 是比较不常见的比较方法，一般用于对输出格式要求非常严格的场所，并且对换行和行末空格非常区分，这样的话会做出一些无意义的丢分，一般不建议使用。下面给出源码：

```cpp
#include<bits/stdc++.h>
#include<ctime>
using namespace std;
#define UKE -1
#define AC 1
#define WA 0
int compareFile(FILE* file_compared, FILE* file_checked){
    bool diff = 0;
    int N = 65536;
    char* b1 = (char*) calloc (1, N+1);
    char* b2 = (char*) calloc (1, N+1);
    size_t s1, s2;

    do {
        s1= fread(b1,1, N, file_compared);
        s2 = fread(b2,1, N, file_checked);
        if ((s1!=s2)||memcmp(b1, b2, s1)) {
            diff = 1;
            break;
        }
    }while(!feof(file_compared)||!feof(file_checked));

    free(b1);
    free(b2);

    if (diff) return 0;
    else return 1;
}
int main(int argc,char* argv[]){
	if(argc<=2){
		return UKE;
	}
	FILE* fuser=fopen(argv[1],"r");
	FILE* fstd=fopen(argv[2],"r");
	if(compareFile(fuser,fstd)==1){
		return AC;
	}
	else {
		return WA;
	}
	return 0;
} 
```

默认的比较器为 `NOIPStyle`，如果您需要更换比较器，您需要在`caryon.h`中搜索：

```cpp
std::string command="tools\\Compare\\NOIPStyle.exe debug-"+dataname+"//"+dataname+Debug1+".ans data-"+dataname+"//"+dataname+Debug1+".out";
```

改为

```cpp
std::string command="tools\\Compare\\FULLtest.exe debug-"+dataname+"//"+dataname+Debug1+".ans data-"+dataname+"//"+dataname+Debug1+".out";
```

## 使用 Special Judge

> Special Judge （简称：spj，别名：checker）是当一道题有多组解时，用来判断答案合法性的程序。

> 判断浮点数时应注意 NaN。不合理的判断方式会导致输出 NaN 即可 AC 的情况。

> 在对选手文件进行读入操作时应该要检查是否正确读入了所需的内容，防止造成 spj 的运行错误。（部分 OJ 会将 spj 的运行错误作为系统错误处理）。

> 一些题目要求输出浮点数，但是会有精度误差。

上面这些东西，用 Special Judge 都可以很好地解决。下面介绍对于 CarYon 的对拍器中 Special Judge 的写法。

请按照下面的格式编写 spj：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define UKE -1
#define AC 1
#define WA 0
int Special_Judge(FILE* file_compared, FILE* file_checked){
   //Your SPJ, Accept return 1, Wrong Answer return 0.

}
int main(int argc,char* argv[]){
	if(argc<=2){
		return UKE; //此行不用修改
	}
	FILE* fuser=fopen(argv[1],"r"); //myprogram.exe 输出文件
	FILE* fstd=fopen(argv[2],"r");  //std.exe 输出文件
	if(Special_Judge(fuser,fstd)==1){
		return AC;
	}
	else {
		return WA;
	}
	return 0;
} 
``` 

下面是使用说明：

程序的返回值决定了评测的结果（`TLE`由 CarYon 判断，不由 spj 判断），其中主函数的参数 `argv[1]` 是 `myprogram.exe` 输出的文件名，`argv[2]` 则是标准程序输出的文件名，`fuser,fstd` 两个文件指针分别指向两个程序输出的文件。

您需要做的是编写 Special_Judge 函数，函数返回 1 则程序`AC`，返回`0`则程序`WA`。

编写完请把程序保存至`tools/Compare`并编译成`spj.exe`，在`caryon.h`中，搜索：

```cpp
std::string command="tools\\Compare\\NOIPStyle.exe debug-"+dataname+"//"+dataname+Debug1+".ans data-"+dataname+"//"+dataname+Debug1+".out";
```

改为：

```cpp
std::string command="tools\\Compare\\spj.exe debug-"+dataname+"//"+dataname+Debug1+".ans data-"+dataname+"//"+dataname+Debug1+".out";
```