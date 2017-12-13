发包注意事项：

npm设置账户不能明文，所以给到的user:pass需要转为base64.

以`onvno:onvnoPass`为例：


#### Linux & Mac

```
$ echo -n 'onvno:onvnoPass' | openssl base64
输出：b252bm86b252bm9QYXNz

$ npm cofnig set email=you@example.com
$ npm config set _auth=b252bm86b252bm9QYXNz

```

#### Window

```
# 创建一个文件，如in.txt,写入：
admin:admin123

# 生成base64文件：
$ c:\certutil /encode in.txt out.txt
输出：

-----BEGIN CERTIFICATE-----
b252bm86b252bm9QYXNz
-----END CERTIFICATE-----

# 设置
$ npm cofnig set email=you@example.com
$ npm config set _auth=b252bm86b252bm9QYXNz
```
