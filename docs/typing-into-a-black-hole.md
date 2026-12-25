### 1，准备阶段

插上键盘，切换成字符模式（按 `Ctrl+Space`），然后**键盘**盲敲直接输入`root`，紧接着跟着两个`Enter`，此时已经进入车机终端，屏幕上看不到任何反馈，不要紧。

### 2，开启引导通道

接下来，**键盘**盲敲下面命令：

```
busybox nc -l -p 4445 -e /bin/sh &
```

```
/usr/sbin/iptables -I INPUT -p tcp --dport 4445 -j ACCEPT
```

屏幕仍然看不到任何反馈，不要紧。

下一步在**笔记本**上验证是否开启成功：

```
printf 'id\n' | nc -w 5 <AGL_IP> 4445
```

如果输出：
```
uid=0(root)
```
则代表开启成功，这小节下面的步骤就不用操作了。

如果输出不正确，那么再是下面的方法：

在**键盘**上盲敲下面命令：

```
/usr/bin/socat TCP-LISTEN:4445,reuseaddr,fork EXEC:/bin/sh,pty &
```

然后在**笔记本**上再次验证是否开启成功：
```
printf 'id\n' | nc -w 5 <AGL_IP> 4445
```
如果输出：
```
uid=0(root)
```
则代表开启成功，否则代表失败，盲敲有误，需要重试。


