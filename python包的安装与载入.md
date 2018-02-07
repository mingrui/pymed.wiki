1. 打开Anaconda，选择左侧Environment选项,创建一个名为“deep_learning”的环境（注意，安装的环境名字不要与python里的包的名字重复，如不要起“tensorflow”这种名字，最好使用下划线加一些单词作为环境名字）。

![Image of Yaktocat](https://github.com/mingrui/pymed/blob/master/%E5%88%9B%E5%BB%BA%E7%8E%AF%E5%A2%83.png?raw=true)

2. 框1选择All，框2输入包的名字，如“tensorflow”，然后点击框3的Apply，即可完成下包。

![Image of Yaktocat](https://github.com/mingrui/pymed/blob/master/%E4%B8%8B%E5%8C%85.png?raw=true)

3. 打开pycharm，创建一个新的project。随便起一个名字，比如deep_learning。然后选择一下interpreter（编译器）。Anaconda可以创建多个环境，每个环境里都有一套编译器。所以想通过project做什么事需要选相对应环境里的interpreter。点击红色箭头处进行interpreter的选择。

![Image of Yaktocat](https://github.com/mingrui/pymed/blob/master/new%20project.png?raw=true)

首选选择Conda environment，然后在interpreter里选择anaconda程序文件夹下的env（environment）子文件夹中在第1步里安装的环境相对应文件夹里的python.exe作为这个project的interpreter（如下图），这样就进入了之前用anaconda下载安装的“deep_learning”的环境。

![Image of Yaktocat](https://github.com/mingrui/pymed/blob/master/interpreter.png?raw=true)

4. 进入新建的project，第一步先通过鼠标右键在deep_learning文件夹下新建一个python file，起名为“tensor_test”，然后在tensor_test.py里输入tensorflow的例子。control+shift+F10运行该命令，下面python console显示“Hello, TensorFlow!”，说明tensorflow已经成功安装。

![Image of Yaktocat](https://github.com/mingrui/pymed/blob/master/run%20tensorflow.png?raw=true)



