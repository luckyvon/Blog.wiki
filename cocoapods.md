## cocospods更新失败

1. 打开Mac上的终端（或别的命令行工具）
2. 输入rm -rf ~/.cocoapods按回车
3. 输入mkdir -p ~/.cocoapods/repos按回车
4. 输入cd ~/.cocoapods/repos按回车
5. git clone https://github.com/CocoaPods/Specs.git

## git clone慢

git clone特别慢是因为github.global.ssl.fastly.net域名被限制了。

只要找到这个域名对应的ip地址，然后在hosts文件中加上ip–>域名的映射，刷新DNS缓存便可。

1. 在网站 [ipAddress](https://www.ipaddress.com/) 分别搜索：

```
github.global.ssl.fastly.net
github.com
```

得到ip:

2. 打开hosts文件

* Windows上的hosts文件路径在C:\Windows\System32\drivers\etc\hosts
* Linux的hosts文件路径在：sudo vim /etc/hosts

3. 在hosts文件末尾添加两行(对应上面查到的ip)

```
151.101.185.194 github.global-ssl.fastly.net
192.30.253.112 github.com
```

4. 保存更新DNS

* Winodws系统的做法：打开CMD，输入ipconfig /flushdns
* Linux的做法：在终端输入sudo /etc/init.d/networking restart