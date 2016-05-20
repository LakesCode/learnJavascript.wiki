作为一个web前端开发人员，掌握工具可以有效提高工作效率，用工程的方法解决问题，以下常用的工具在我司需要设置代理才能正常使用。

##### 1. npm代理设置

```
npm config set proxy "http://域账号:密码@proxy.xxx.com:8080"

npm config set https-proxy  "http://域账号:密码@proxyhk.xxx.com:8080"

npm config set registry "http://registry.npmjs.org"
```

##### 2. gem代理设置

```
gem source -a http://rubygems.org/ -p http://域账号:密码@proxy.xxx.com:8080

gem source -r https://rubygems.org/

```

##### 3. bower代理设置

在bowerrc文件里设置：

```
"registry": {
  "search": [
    "http://bower.herokuapp.com"
  ]
},

"proxy":"http://域账号:密码@proxy.xxx.com:8080",

"https-proxy":"http://域账号:密码@proxy.xxx.com:8080"

```

##### 4. github代理设置

```
git config --global http.proxy http://域账号:密码@proxyhk.huawei.com:8080

```
