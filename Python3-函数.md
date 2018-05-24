## Python3 函数

    函数是组织好的，可重复使用的，用来实现单一，或相关联功能的代码段。
    函数能提高应用的模块性，和代码的重复利用率。你已经知道Python提供了许多内建函数，
    比如print()。但你也可以自己创建函数，这被叫做用户自定义函数。

### 定义一个函数
    你可以定义一个由自己想要功能的函数，以下是简单的规则：

    函数代码块以 def 关键词开头，后接函数标识符名称和圆括号 ()。
    任何传入参数和自变量必须放在圆括号中间，圆括号之间可以用于定义参数。
    函数的第一行语句可以选择性地使用文档字符串—用于存放函数说明。
    函数内容以冒号起始，并且缩进。
    return [表达式] 结束函数，选择性地返回一个值给调用方。不带表达式的return相当于返回 None。
***
    语法
    Python 定义函数使用 def 关键字，一般格式如下：
***
    def 函数名（参数列表）:
        函数体
    默认情况下，参数值和参数名称是按函数声明中定义的顺序匹配起来的。
***
    实例
    让我们使用函数来输出"Hello World！"：

    def hello() :
        print("Hello World!")

    调用这个函数:
      hello()
      Hello World!
***
    更复杂点的应用，函数中带上参数变量:
***
    # 计算面积函数
    def area(width, height):
        return width * height
 
    def print_welcome(name):
        print("Welcome", name)

    print_welcome("Runoob")
    w = 4
    h = 5
    print("width =", w, " height =", h, " area =", area(w, h))
    以上实例输出结果：
    Welcome Runoob
    width = 4  height = 5  area = 20
***
### 函数调用
    定义一个函数：给了函数一个名称，指定了函数里包含的参数，和代码块结构。
    这个函数的基本结构完成以后，你可以通过另一个函数调用执行，也可以直接从 Python 命令提示符执行。

    如下实例调用了 printme() 函数：
***
    # 定义函数
    def printme( str ):
       "打印任何传入的字符串"
       print (str)
       return
 
    # 调用函数
    printme("我要调用用户自定义函数!")
    printme("再次调用同一函数")
***
    以上实例输出结果：

    我要调用用户自定义函数!
    再次调用同一函数
***
