#基本结构

##基本语句
* `pass`: 空白语句，就是什么用都没有
* `type(a)`: 查看a的类型
* `#注释`: 注释行
* `a=1`: 定义a
* `raw_input('输入提示：')`：输入语句
* `print('输出')`：输出语句
* `#coding=utf8`：如果要使用中文的话，在文件第一行加上这句

##循环

###while循环

```python
while(true == false):
    pass
```

###for循环

```python
for i in (1,2,3):
    print(i)
```

###退出循环

```python
break
continue
```

##特殊注意点
* python中缩进代表程序段，例如以下的c程序与以下的python程序等价

```c++
//C代码
for(int i = 0;i < 10; i++){
    std::cout<<i<<endl;
}
```

```python
# python实现
for i in range(10):
    print(i)
```
* python中的变量不需要声明类型，赋值之后即可使用
* 碰到不会用的知识点直接百度即可，python有相当多的内置函数
