# 部署到阿里云 ECS

本站不再依赖 GitHub Pages，正式环境跑在一台阿里云 ECS 上（nginx 静态托管 + Let's Encrypt HTTPS）。

## 线上信息

| 项目 | 值 |
| --- | --- |
| 站点地址 | https://siliconnomad.cn |
| 服务器 | 阿里云 ECS `i-wz9iw7zex655ul94qfhf`（cn-shenzhen）|
| 公网 IP | 47.115.131.241 |
| 安全组 | `sg-wz93ca9i12g72izigz4s`，入方向放行 22 / 80 / 443 |
| Web 服务 | nginx 1.24 |
| 站点根目录 | `/var/www/siliconnomad.cn/current`（指向 `releases/<时间戳>-<内容哈希>`）|
| nginx 站点配置 | `/etc/nginx/conf.d/siliconnomad.conf` |
| 发布脚本 | `/usr/local/bin/siliconnomad-deploy` |
| 发布定时器 | `siliconnomad-deploy.timer`（每 15 分钟检查一次）|
| 证书 | Let's Encrypt，`/etc/letsencrypt/live/siliconnomad.cn/`，自动续期 |

## 发布链路

```
push 到 main
   └─ GitHub Actions: .github/workflows/deploy-ecs.yml
         ├─ npm ci && npm run build
         └─ 把 dist/ 强制推到 ecs-dist 分支
                 └─ 服务器 siliconnomad-deploy.timer（每 15 分钟）
                       ├─ 下载 ecs-dist 的 tar.gz（多 URL × 多次重试，失败回退到本地缓存）
                       ├─ 解包到 releases/<时间戳>-<sha>
                       ├─ 原子切换 current 软链
                       ├─ 校验并 reload nginx
                       └─ 只保留最近 5 个版本
```

构建发生在 GitHub Actions 上，服务器只负责拉取已构建好的静态文件，因此 ECS 上不需要安装 Node.js，也不会因为 2 GB 内存构建失败。

## 常用操作

立即发布一次（不用等定时器）：

```sh
ssh root@47.115.131.241
/usr/local/bin/siliconnomad-deploy
```

查看定时器与发布日志：

```sh
systemctl list-timers siliconnomad-deploy.timer --no-pager
journalctl -u siliconnomad-deploy.service -n 50 --no-pager
```

暂停 / 恢复自动同步：

```sh
systemctl stop siliconnomad-deploy.timer      # 暂停
systemctl start siliconnomad-deploy.timer     # 恢复
```

回滚到上一个版本（把软链指回旧目录即可）：

```sh
ls -1dt /var/www/siliconnomad.cn/releases/*
ln -sfn /var/www/siliconnomad.cn/releases/<旧目录> /var/www/siliconnomad.cn/.tmp
mv -Tf /var/www/siliconnomad.cn/.tmp /var/www/siliconnomad.cn/current
systemctl reload nginx
```

证书续期：

```sh
certbot renew --dry-run    # 演练
certbot certificates       # 查看有效期
```

续期成功后由 `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh` 自动 reload nginx，无需手动干预。

## 注意事项

- **GitHub 连通性**：这台深圳机器到 `github.com` 的链路时好时坏（git 协议尤其容易卡住），所以发布脚本用 codeload 的 tar.gz，带两个官方地址和四次重试，并把最近一次成功的包缓存在 `/var/lib/siliconnomad/site-cache.tar.gz`。全部失败时保持当前版本不动，不会把站点弄坏。脚本刻意不走第三方镜像（无法校验内容，存在被篡改风险）。
- **安全组**：只有 22 / 80 / 443 放行。换实例或重建安全组后，要重新放行 80 和 443，否则公网访问和内网证书签发都会失败。
- **ICP 备案**：服务器在中国大陆，域名解析到大陆 IP 需要完成 ICP 备案。若备案未完成，阿里云后续可能限制 80/443 访问。
- **不要直接改 `/var/www/siliconnomad.cn/current` 里的文件**：每次发布都会换成新的 releases 目录，改动会丢失。要改内容请改仓库源码并推到 `main`。
