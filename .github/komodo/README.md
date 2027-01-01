# 单端发布

业务改动推送到本仓库 main 后，由 Component CI and release 检查并构建 linux/amd64 镜像。GitHub Actions 经 Cloudflare Worker 和 NAS AutoCICD 只更新 `xiaomi-note` 栈的 `xiaomi-note-blog`，使用 `KOMODO_BLOG_IMAGE` 对应的镜像摘要。纯文档不发布，纯流水线变更走只读预检。手动验证选 main、xiaomi-note-blog，保持 deploy 关闭。暂停自动部署时将 NAS_DEPLOY_ENABLED 设为 false。禁止提交生产凭据或为应用升级重建存储。
