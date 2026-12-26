# Marco Movie 自用订阅配置

Marco Movie 的 TVBox 兼容 JSON 订阅文件（16 个资源站，按实测速度排序）。

## 订阅地址

- 主用（镜像，国内可访问）：https://gh-proxy.com/https://raw.githubusercontent.com/mz265/marco-tvbox/main/marco-config.json
- 备用（jsDelivr）：https://cdn.jsdelivr.net/gh/mz265/marco-tvbox@main/marco-config.json
- 直连：https://raw.githubusercontent.com/mz265/marco-tvbox/main/marco-config.json

## 长期维护

1. 源失效时，直接修改 `marco-config.json` 并提交（或在网页上编辑）。
2. 手机 App 进入「订阅管理」，对该订阅点「更新」，不需要重新导入。
3. 建议手机保留一份本地 JSON 备份，并在 App 内导出配置备份（卸载 App 会清本地数据）。

## 已知情况

- 16 个源全部已 https 化（仅「最大」仍为 http）。
- 实测首集可直接出流的有 11 个；接口存活但 play_url 需网页解析的 5 个（U酷影视、光速资源、豪华资源、虎牙、红牛资源）可能点播失败。
- 已剔除测活失败的「百度云zy」。

最后更新：2026-12-26
