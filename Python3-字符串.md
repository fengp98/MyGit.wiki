## Python3 字符串
### 访问字符串中的值
    Python不支持单字符类型，单字符在 Python 中也是作为一个字符串使用。
    Python 访问子字符串，可以使用方括号来截取字符串，如下实例：

    实例(Python 3.0+)
    #!/usr/bin/python3
 
    var1 = 'Hello World!'
    var2 = "Runoob"
    print ("var1[0]: ", var1[0])     #H
    print ("var2[1:5]: ", var2[1:5]) #unoo

### 字符串更新
    你可以截取字符串的一部分并与其他字段拼接，如下实例：

    var1 = 'Hello World!'
    print ("已更新字符串 : ", var1[:6] + 'Runoob!')   #已更新字符串 :  Hello Runoob!