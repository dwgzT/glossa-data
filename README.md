# glossa-data

Glossa 的文章数据包：文章库各篇的词组清单和事先挑好的义项。Glossa 读 `manifest.json`，发现新版本就下载 `article_data.json`。

文件由 Glossa 项目的 `scripts/build_article_data.py` 生成，不要手改。格式和发布步骤见 Glossa 项目的 `docs/文章数据包.md`。

`appcast.xml` 和 Releases 里的 `Glossa-<版本>.zip` 是 Glossa App 本身的自动更新（Sparkle），由 Glossa 项目的 `scripts/release_app.sh` 生成，见 `docs/App自动更新.md`。
