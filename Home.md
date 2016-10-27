CVE-ID ： CVE-2016-5195
漏洞名称： Linux写拷贝污染(也叫：脏牛(Dirty COW))
漏洞危害：低权限用户可利用该漏洞在linux系统上实现本地提权
影响范围：Linux内核>=2.6.22(包括Pc与Android)
 
Linux内核的内存子系统在处理写时拷贝(Copy-on-Write)时存在条件竞争漏洞，导致可以破坏私有只读内存映射。一个低权限的本地用户能够利用此漏洞获取其它只读内存映射的写权限，有可能进一步导致提权漏洞。
 
该漏洞早在2007年的2.6.22版本中便已存在，直到今年的10月18日才被修補。
 
安全专家David Manouchehri日前公布了这个名为脏牛（Dirty COW）的Linux漏洞的源代码，该漏洞允许攻击者在内核操作中不断提升自己的权限并作为合法用户来执行远程代码。
 
测试的Poc在https://github.com/dirtycow/dirtycow.github.io/blob/master/dirtyc0w.c
![](http://mmbiz.qpic.cn/mmbiz_jpg/2LYDcicQ0xHGWYaLC4WytiagqrFQLax5icPbBVhAoyebr2lRpn9TGRxDS8fke8iaM7Tbf4whesfdGFpR3gQCLKcYrg/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)
将代码下载到本地后，使用gcc进行编译。根据源码的注释，可以看出利用poc将foo文件的内容进行篡改。同理只要把/etc/passwd中低权限用户的 uid改成 0 后面这个低权限用户就可以以 root权限登录了。
 ![](http://mmbiz.qpic.cn/mmbiz_png/2LYDcicQ0xHGWYaLC4WytiagqrFQLax5icPFmuaEoLICvnZibJXP8uLv1VuLX7wrrb6gialk2hRq947A3FzBEsFAfMg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)
该漏洞由安全专家Phil Oester发现，之后Manouchehri在上周末通过存放在GitHub上的源代码证明同样也能够利用该漏洞入侵Android设备。

Manouchehri表示使用脏牛漏洞的衍生版本已经在运行Android 6.0.1的设备上获得root权限，而更糟的是，据Manouchehri的说法，自1.0版本以来的所有Android版本都存在脏牛漏洞。这意味着目前几乎所有Android设备都存在脏牛漏洞，也就是说全都处于可以被利用的状态。 