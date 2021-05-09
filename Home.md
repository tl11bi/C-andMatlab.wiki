Welcome to the C-andMatlab wiki!
# C#与MATLAB混合编程
## 需求描述：
There are many math functions in HistorySpace program, this is a mini project of keeping track how to intergrade or convert some math function from Matlab to C#.
## 关键词：
MATLAB,C#,混合编程,DSP
软件版本：MATLAB 2020b(64bits)，Visual Studio 2019(64 bits)，.NET ?
## 应用详述：
第一步：编写M函数，并测试可以使用：   
做一个简单的MATLAB算法的封装，只先将MATLAB的myRand.m进行封装。首先在MATLAB中创建一个myRand.m的文件，源码如下:
```
%this function pass in a, b as integer, and c as a string
function [x,y] = myRand(a,b,c)
x = a + b;
y = sprintf('Hello %s',c); 
```
Running the code using command as below:
>[a,b] = myRand(1,2,'world')

The result as follows:
```
a =
     3
b =
    'Hello world'
```
