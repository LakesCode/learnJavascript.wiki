苦B的前端每次在制作和修改页面时，都有一个特定的三部曲：coding-save-F5。很多时候都希望自己一改东西，页面就能立刻显示，而现在LiveReload就能做到这点。

LiveReload会监控你指定的目录中文件，如果有文件被更改，它就自动触发浏览器刷新页面。但如果你修改的是CSS或者图片，页面内容会即时更新，无需重新加载。这样我们不用每次修改文件后，都要去按下F5刷新页面，而是直接就能显示，有点类似所见即所得的编辑模式，特别适合使用双屏coding的人。另外同时结合Sublime text和Emmet LiveStyle，能提高不少开发效率。

**LiveReload安装前的准备工作：**
安装**Node.js**和**Grunt**，如果第一次接触，可以参考：[Windows下安装Grunt的指南和相关说明](http://www.bluesdream.com/blog/windows-installs-the-grunt-and-instructions.html)，根据步骤操作，创建完package.json 和 Gruntfile.js这2个文件就行。

接下来，开始配置**LiveReload**所需要的环境和相关插件。这里所提供的有两种安装方案，根据自己需求进行选择。

**方案一：grunt-livereload + Chrome Plug-in**

优点：安装、配置简单方便。
缺点：需要配合指定的浏览器插件（Firefox也有相关插件，IE么你懂的）。

1. 需要安装2个插接件：grunt-contrib-watch、connect-livereload

  执行命令：**npm install --save-dev grunt-contrib-watch connect-livereload**

2. 安装浏览器插件：[Chrome LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei)

3. 配置一个Web服务器（IIS/Apache），LiveReload需要在本地服务器环境下运行（对file:///文件路径支持并不是很好）。

4. 修改Gruntfile.js文件：

```
module.exports = function(grunt) {
  // 项目配置(任务配置)
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'),
    watch: {
      client: {
        files: ['*.html', 'css/*', 'js/*', 'images/**/*'],
        options: {
          livereload: true
        }
      }
    }
  });
 
  // 加载插件
  grunt.loadNpmTasks('grunt-contrib-watch');
 
  // 自定义任务
  grunt.registerTask('live', ['watch']);
 
};
```

5. 执行：**grunt live**> 111