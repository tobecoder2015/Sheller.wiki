#### 主要功能
对文本进行替换、删除、增加操作，支持正则匹配，sed 不直接修改文件，需要保存修改文件的话，需要重定向保存

#### sed 中正则表达式应用
正则表达式在linux指令使用比较频繁，主要结果是      /模式/
模式中涉及到的字符有 

| 字符 | 含义 | 示例 |
| --- | ---------------------------------------------- |--------------------------------------------------------------- |
| ^ | 首字符匹配 | sed -n /^\/task\//p test.log |
| $ | 末尾字符匹配 |sed -n /^\.css/p test.log |
| . | 匹配除换行符以外的单个字符 | sed -n  /t..k/p test.log |
| * | 匹配零个或多个字符 | sed -n  /t*k/p test.log |
| [] | 匹配指定字符组内的任一字符 | sed -n  /[^G]/p test.log |
| [^] |  匹配不在指定字符组内的任一字符 | sed -n  /[^G]/p test.log |
| [a-zA-Z] | 字母匹配 |  |
| [0-9] | 数字匹配 | sed -n '/[0-9]\{7\}/p' test.log |
| \(..\) | 保存已匹配的字符 | 1,20s/\(you\)self/\1r/  标记元字符之间的模式，并将其保存为标签1，之后可以使用\1来引用它。最多可以定义9个标签，从左边开始编号，最左边的是第一个。此例中，对第1到第20行进行处理，you被保存为标签1，如果发现youself，则替换为your |
| \< |词首定位符	 | sed  -n '/\<ma/p' test.log 匹配单词以ma开头的语句 |
| \> |词尾定位符	 | sed  -n '/ma\>/p' test.log 匹配单词以ma结尾的语句 |
| & | 保存查找串以便在替换串中引用	 | sed -n 's/nurse/little &/p' test.log |

#### P命令
命令p用于显示模式空间的内容。默认情况下，sed把输入行打印在屏幕上，选项-n用于取消默认的打印操作。当选项-n和命令p同时出现时,sed可打印选定的内容

模式
sed '/my/p' datafile
#默认情况下，sed把所有输入行都打印在标准输出上。如果某行匹配模式my，p命令将把该行另外打印一遍。


sed -n '/my/p' datafile
#选项-n取消sed默认的打印，p命令把匹配模式my的行打印一遍。

sed -n '3p' datafile
只打印第三行

sed -n '3p' datafile
只打印第三行

sed -n '1,3p' datafile
打印第1-3行

sed -n '/GET/,/POST/p'  test.log 
多个规则匹配，但是有个问题，POST其实有多个，最后只匹配了一个？？？？？

```
$sed  '/POST/p' test.log 
30.29.159.30 - - [14/Jul/2017:19:48:05 +0800] "GET /task/1322986 HTTP/1.1" 200 541 22
30.29.159.30 - - [14/Jul/2017:19:48:05 +0800] "GET /task/data/ocrMatch/1322986 HTTP/1.1" 200 63 26
30.29.159.30 - - [14/Jul/2017:19:48:05 +0800] "GET /task/data/1322986/proc/open HTTP/1.1" 200 1671 40
30.29.159.30 - - [14/Jul/2017:19:48:05 +0800] "GET /material/0/5/C66A515E00B34A4881D19DF554E90FD905 HTTP/1.1" 200 919 50
30.29.159.30 - - [14/Jul/2017:19:48:05 +0800] "GET /task/data/remark/list?taskId=1322986 HTTP/1.1" 200 63 28
30.29.159.30 - - [14/Jul/2017:19:48:14 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:48:14 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:48:16 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 30
30.29.159.30 - - [14/Jul/2017:19:48:16 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 30
30.29.159.30 - - [14/Jul/2017:19:48:18 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:48:18 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:49:21 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:49:21 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:49:22 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 30
30.29.159.30 - - [14/Jul/2017:19:49:22 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 30
```
开启静默模式
```
$sed -n '/POST/p' test.log 
30.29.159.30 - - [14/Jul/2017:19:48:14 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:48:16 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 30
30.29.159.30 - - [14/Jul/2017:19:48:18 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:49:21 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 29
30.29.159.30 - - [14/Jul/2017:19:49:22 +0800] "POST /task/data/1322986/proc/updatePoi?indoStep=1&materialId=6348 HTTP/1.1" 200 85 30
```

#### d 删除命令
主要对指定行、指定的行范围进行删除、或是匹配某模式的行进行删除,默认删除对源文件不生效，可以通过重定向将删除后的结果保存到指定文件
也可以通过-i 操作将删除的结果直接保存到源文件

sed '$d' datafile
#删除最后一行，其余的都被显示

sed '1d' datafile
#删除第一行，其余的都被显示，源文件不变，只是输出不显示第一行

sed -i '1d' datafile
#删除第一行，其余的都被显示，源文件第一行被删除

sed '2,5d' datafile
#删除第二行到第五行的内容，其余的都被显示

sed '/my/d' datafile
#删除包含my的行，其余的都被显示




#### s 替换命令
主要对指定模式或字符串进行替换,默认替换对源文件不生效，可以通过重定向将删除后的结果保存到指定文件
也可以通过-i 操作将替换的结果直接保存到源文件

sed  -i 's/replace/task/g' test.log 
#每一行进行替换操作，将replace 替换为 task

sed  -i 's/replace/task/2' test.log 
#每一行进行替换操作，将第二个 replace 替换为 task

