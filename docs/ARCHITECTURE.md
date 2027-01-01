# 技术架构

## 前端

+ 微信原生小程序（WXML、WXSS、JavaScript、Json）
+ 微信开发者工具（编译、模拟器、扫码预览与真机调试）


## 后端

+ Python 3.15.3
+ FastAPI
+ Python 运行环境管理：venv


## 数据库

+ PostgreSQL 18


## 部署

**前端页面**
+ 开发版：
    + 微信开发者工具本地编译并扫码预览
    + 使用微信开发者工具导入 `src/frontend`，自动生成/使用测试号或正式申请的 AppID，不使用云服务
    + 在微信开发者工具设置中临时关闭域名校验
+ 体验版：另走微信上传流程
+ 正式版：另走微信审核流程


**后端 API**
+ Nginx 反向代理
    + 后端 API 都以 /api 开头
    + 在服务器上配置 Nginx 反向代理，对于[域名](#域名)，把所有  /api 开头的请求都转交给本机后端 API 服务（http://127.0.0.1:8001）

+ Systemd 常驻服务
    + 在服务器上写一份 milktea-miniprogram-backend.service 文件，存放到 /etc/systemd/system/ 文件夹下。
    + 服务名称：milktea-miniprogram-backend
    + 工作目录：[服务器后端部署目录](#服务器后端部署目录)
    + 运行环境：[服务器后端部署目录](#服务器后端部署目录)/.venv
    + 启动命令：fastapi run server.py
    + 其他要求：常驻系统运行、开机自启动

**自动化部署**
帮我写一份 deploy.yml，存到 .github/workflows，要求：

+ 执行时机：每次 main 分支合并到新代码时
+ 工作流程：
    + SSH 连接服务器。如需配置 secrets、variables 等 github 环境变量，使用 gh cli 进行配置
    + 后端部署：更新[服务器后端代码](#服务器后端部署目录)，systemctl restart milktea-miniprogram-backend 重启后端服务


## 附录

### 域名
+ 域名：milktea.guoxiaoqu.xyz
+ https 证书与自动续期：Let's Encrypt + certbot

### 服务器项目目录
+ /home/milktea-miniprogram

### 服务器后端部署目录
+ /home/milktea-miniprogram/src/backend

