# linux基本操作
## **0.Linux快捷键及常用操作**
>**01.快捷键**
```
01.tab ： 命令行自动补全－自动补全当前的命令行。如果启用自动补全脚本命令参数和选项也可以自动补齐。
02.ctrl-l ： 清屏或者clear
03.ctrl-a ： 把光标移动到命令行最开始的地方。
04.ctrl-e ： 把光标移动到命令行末尾。
05.ctrl-u ： 清除命令行中光标所处位置之前的所有字符。
06.ctrl-k ： 清除从提示符所在位置到行末尾之间的字符
07.ctrl-w ： 清除左边的字段
08.ctrl-y ： 将会贴上被ctrl-u 或者ctrl-k 或者ctrl-w清除的部分。
09.ctrl-D ： 关闭窗口，结束任务。
10.ctrl-C :  打断，强行停止。
11.ctrl-r ： 将自动在命令历史缓存中增量搜索后面入的字符。
```
>**02.技巧操作**
>**001.打印**
```
0001.shift + 打印键
0002.shift + Alt + 打印键
0003.打印键
```
>**002.查看是否支持某种语言**
```
locale -a
```
>**003.打印**
```
echo
```
## **1.注销重启关机**
>**logou、reboot、shutdown**
### 01.logou 注销
### 02.reboot 重启
```
001.shutdown -r now #现在立即重启
002.shutdown -r +3 #三分钟后重启
003.shutdown -r 1212 #三分钟后重启
```
### 03.shutdown 关机
```
001.shutdown -h now #现在立即关机
002.shutdown -h +3  “The System will shutdown after 3 minutes” #提示使用者将在三分钟后关机
003.shutdown -h +5  #  5分钟后关机
004.shutdown -h 1200  # 12点钟关机
005.shutdown -c   # 取消关机操作
```
## **2.切换目录**
>**cd**
```
01. cd # 回到当前用户的家目录
02. cd - # 切换到上一次的目录
03.cd /etc # 切换到etc目录

```
>**小贴士**
```
01.～  #可用于表示用户家目录
02. . #当前目录
03. .. #上一级目录
```
## **3.查看当前的工作路径**
> **pwd**

## **4.创建目录(文件夹)**
>**mkdir**
```
01. mkdir 目录名 
    #mkdir my_dir
02.mkdir- p 
    #参数  递归创建目录，用于同时创建多级目录
    #例子 mkdir -p abcd 
```
## **5.创建文件**
>**touch**
```
01. 改变文件或目录的时间，文件不存在时会创建一个空文件。
touch file1 # file1 不存在时被创建
touch -c file1 # 不创建文件
02.更改文件夹的时间戳
touch -r ref_file file1 更新file1.txt的时间戳和ref+file相同
touch -t 201210120505.25 file1
```
**注意： 如果文件以 ”.“ 开头，则表示文件是隐藏文件。** 

## **6.获取帮助**
**01. -h
02. --help
03. info
04. man**
```
001.man man  # 查看man命令的手册  
002.man cd 
003.man pwd 
man 5 passwd #第五章内passwd内容
man -k passwd # 模糊查找
man -f  passwd  # 精确查找 
```
## **7.修改密码**
>**passwd**
```
01. passwd #修改当前用户密码
02. sudo passwd username #更改制定用户密码,需要权限
```
## **8.删除**

>**rm**
```
01.rm -f file1 # 强制删除文件
02.rm -r a/b/file1 # 删除指定目录及其下的所有文件和目录
03.rm -rf a/b/file1 # 强制删除指定目录及其下的所有文件和目录
04.rm -i #提示后删除
```
**rm 命令太危险，不建议使用**
## **9.移动或重命令文件或目录**
>**mv**  
```
01.mv test.log test.txt # 文件改名
02.mv test1.txt dir1/ #移动文件
03.mv test1.txt test2.tx test3.tx dir1/ #移动多个文件
```
## **10.复制**
>**cp**
```
01.cp -i SOURCE DEST # 如果遇到需要覆盖的情况，则提示
02.cp -r dir1 dir2 #若给出的源文件是一目录文件，此时cp将递归复制该目录下所有的子目录和文件。此时目标文件必须为一个目录名
03.cp -p file1 file2 #此时cp除复制源文件的内容外，还将把其修改时间和访问权限也复制到新文件中。(需要权限)
04.cp -rp dir1 dir2
```
## **11.查看文件相信信息**
>**stat**
```
stat file
```




