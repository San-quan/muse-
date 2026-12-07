# muse-

## 1. 项目简介
公开的 ThinkPHP 游戏站点源码。`application/` 下有充值管理、游戏、会员和支付模块。`game_server/` 下有多款棋牌的 Composer 工程。最后一次推送是 2026-09-29。默认分支是 `main`，另有 `master`。

## 2. 核心功能
目录名称对应的模块：

- `application/chargeadmin`：充值管理
- `application/game`、`application/happymahua`：游戏与麻将相关业务
- `application/member`：会员
- `application/pay`：支付
- `application/index`：前台
- `game_server/` 中的 Composer 工程：`Doudz`、`HappyMajong`、`Runfast`、`ShisanWater`、`SifuCards`、`platform`
- 根目录有 `workerman.bat`、`开发文档.md`

## 3. 技术架构
- Web：PHP / ThinkPHP，根目录和 `thinkphp/` 均在
- 长连接：Workerman 启动脚本
- 游戏服务：`game_server/` 内多个 Composer 项目
- 数据库：`application/database.php` 与 `config/database.php` 都存在
- 支付证书材料出现在 `addons/epay/certs/` 与 `public/assets/libs/WxPayPubHelper/cacert/` 路径中
- 没有根级 Docker Compose

## 4. 项目目录结构
- `application/`：后台与业务模块
- `game_server/`：各游戏服务
- `public/`：Web 根，含大量静态和上传目录
- `thinkphp/`、`extend/`、`vendor/`：框架和依赖
- `addons/`：插件，含 epay
- `开发文档.md`：开发说明

## 5. 核心业务流程
玩家从 `public` 和 `application/index` 进入。会员、充值和支付分模块处理。具体牌局在 `game_server` 对应工程里跑，Web 与 Workerman 之间的调用以 `开发文档.md` 和启动脚本为准。

## 6. 部署说明
需要 PHP 和 ThinkPHP 站点环境，网站根指向 `public/`。游戏进程看 `game_server` 各目录的 Composer 脚本和根目录 `workerman.bat`。数据库使用已有的 `database.php` 形式配置。仓库未提供统一的一键部署脚本，不要补写。

## 7. 配置说明
数据库账号写在服务器上的 `application/database.php` 或部署时覆盖的配置里。支付证书和微信相关材料不要复制到新仓库或文档。本文不记录任何口令或证书内容。

## 8. 当前项目状态
完整源码。文件量大，近期提交以修复为主。源码在库里不等于棋牌进程已经在某台机器上运行。

## 9. 已知问题与注意事项
- `main` 与 `master` 都存在，发布前确认使用的分支
- 支付证书路径已在树里，扩散仓库等于扩散证书
- `public/uploads` 一类目录可能含历史上传，不应当成模板数据
- 多套数据库配置文件，改漏会导致前后台连到不同库

## 10. 项目维护建议
改某一款游戏只进对应的 `game_server` 子目录。改支付先确认证书来源和回调域名。不要把本仓库和客服仓库 `kf`、`aikefu` 混用。

## 11. 文档核查信息
- GitHub 仓库：San-quan/muse-
- 核查分支：main
- 核查日期：2026-12-08
- 最新提交：6706241cc43a9cc8d8197acabe535d64513ce4de
- 依据：`application/` 与 `game_server/` 目录名、根目录文件名
