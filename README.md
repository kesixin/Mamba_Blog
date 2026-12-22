## 如果本项目对您有帮助，欢迎点击Star一下！！！

### 欢迎使用
#### 简介
* 一个基于Laravel开发，支持markdown语法开源的简易博客。

### 功能介绍
- markdown文章编辑器
- 文章发布
- 时间轴
- 评论功能
- 浏览数统计
- 文章分类
- 文章标签
- 导航栏自定义
- 文章评论
- 关键词
- 搜索功能
- 系统基本设置
- 友情链接
- 文件上传管理

<!-- ---
## 特别感谢 ❤️
感谢 [序点算力](https://api.xudiansuanli.com/register?aff=28XRF9WC85YR) 赞助本项目！**【序点算力】🛡️ 企业级极速稳定，满血并发、专线直连不卡顿，满血、不掺水 。**

<table align="center">
  <tr>
    <td align="center" width="120">
      <a href="https://api.xudiansuanli.com/register?aff=28XRF9WC85YR"><img src="https://treasure.mambaxin.com/uploads/question/20261116/s_6afa624790178.png" alt="序点算力" height="32"></a><br>
      <a href="https://api.xudiansuanli.com/register?aff=28XRF9WC85YR"><strong>序点算力</strong></a>
    </td>
    <td align="left">
      感谢序点算力赞助本项目！序点算力，企业级极速稳定，满血并发、专线直连不卡顿，满血、不掺水。稳定、高性价比的一站式大模型聚合分发与中转枢纽。让接入更简单，让每一份算力物有所值。兼容标准 OpenAI 接口规范，沿用熟悉的 SDK 与工具，让现有应用轻松接入。面向多节点的智能路由与故障切换，减少单点依赖，让每一次请求更从容。<a href="https://api.xudiansuanli.com/register?aff=28XRF9WC85YR">立即前往</a>
    </td>
  </tr>
</table>



--- -->

### 获取源码

源码地址：[Github](https://github.com/kesixin/new_blog)

* 使用gitclone获取源码

```
git clone https://github.com/kesixin/new_blog.git

```

### 运行环境要求
* PHP : 5.6+
* MYSQL : 5.6+
* Composer

### 进入项目目录

```
cd new_blog
```

### 安装项目依赖

```
composer install
```

### 生成.env

```
cp .env.example .env
php artisan key:generate
```
### 新建数据库，并导入sql，sql文件在源码目录/database/blog.sql
### 修改.env文件配置

```
APP_DEBUG=true #开启调试
DB_HOST= #数据库地址
DB_PORT=3306 #数据库端口
DB_DATABASE= #数据库名称
DB_USERNAME= #数据库用户
DB_PASSWORD= #数据库密码
```

### 数据填充

```
php artisan db:seed --class=UserTableSeeder
```

### 调优
* 部署到线上可选，本地测试无需执行

```
php artisan optimize  //优化类加载
php artisan config:cache  //配置缓存
php artisan route:cache  //路由缓存
```

### 后台登录

* 后台地址: 域名/backend
* email：test@qq.com
* password : 123456

### 博客界面
![](https://mamba-blog-images.oss-cn-shanghai.aliyuncs.com/2020-03-06/4d3ce7bb19dec596f99e4dc77f3359b2.png)
![](https://mamba-blog-images.oss-cn-shanghai.aliyuncs.com/2020-03-06/2f2aedd7664ac89e7e2da89e29225a87.png)
![](https://mamba-blog-images.oss-cn-shanghai.aliyuncs.com/2020-03-06/f9f2ef0bd6f643e8d02a9afe60be9575.png)
![](https://mamba-blog-images.oss-cn-shanghai.aliyuncs.com/2020-03-06/265a8b46043c42c3332d3f6bb27a8c20.png)


