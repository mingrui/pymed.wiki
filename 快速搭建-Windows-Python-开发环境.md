# 0. 科学上网 - Scientific Interneting

因为 Python 很多 Package 可能是外面的源，所以需要科学上网，速度更快下载更稳定
需要两个软件 Shadowsocks + Proxifier (给 Anaconda 软件翻墙用的)
建议科学利用下面这三个软件：

https://bwh1.net/

http://shadowsocks.org/en/index.html

http://proxifier.com/

# 1. Anaconda环境:

Anaconda 是一个 Python 环境管理系统，可以想象成 Python 专门的虚拟机。你可以通过 Anaconda 安装各个不同版本的 Python ，同时每个 Python 和对应的 Package ，都在自己的沙盒环境内，互不干扰。

按照官方教程安装

注意环境叫 Conda ， Anaconda 是管理 Conda 环境的软件。

在 Conda 环境内，可以使用 pip

# 2. PyCharm IDE:
Community Edition

Anaconda 路径问题，Windows 电脑上 Anaconda 可能安装到了自定的路径，需要按这个方法把路径 link 上 https://stackoverflow.com/questions/47624777/pycharm-anaconda-installation-is-not-found

在Setting -> Interpreter 选择 Conda 。之后选择自己新创建的 Python 环境里面的 python.exe