# Picora Plugin Maker

Picora图床插件开发SKILL。只需给图床地址，即可完成接口勘察、可行性判断、`uploader.json` 编写、预检回放、打包，以及可选的 GitHub Release 与插件仓库投稿全流程。解放双手，随心适配。

## 内容
| 路径 | 说明 |
| --- | --- |
| [SKILL.md](SKILL.md) | 主入口：流程、交付物、校验、发布与常见踩坑 |
| [references/uploader-schema.md](references/uploader-schema.md) | `uploader.json` 字段、能力与版本速查 |
| [references/host-discovery.md](references/host-discovery.md) | 接口抓包与可行性判断 |
| [references/roles-and-tags.md](references/roles-and-tags.md) | `role` 与插件标签 |
| [references/publishing.md](references/publishing.md) | 打包、发布与投稿规则 |
| [references/contribution.md](references/contribution.md) | 发布与提交 PR 的操作步骤 |
| [scripts/picora_plugin.py](scripts/picora_plugin.py) | 标准库实现的预检、回放、打包与发布脚本 |

## 常用命令

```bash
python scripts/picora_plugin.py new --slug example \
  --id io.github.<name>.example --name "Example" --author "<name>" \
  --repo <name>/picora-plugin-example --host api.example.com

python scripts/picora_plugin.py validate <插件目录>
python scripts/picora_plugin.py validate <插件目录> --registration <registration.json>
python scripts/picora_plugin.py replay <插件目录> -c config.json -i test.jpg
python scripts/picora_plugin.py pack <插件目录>
python scripts/picora_plugin.py publish <插件目录> --repo <owner>/<repo>
```

`publish` 默认只预演，确认后加 `--execute` 才会创建仓库、发布 Release 或提交 PR。

## 环境

- Python 3.8+
- `scripts/picora_plugin.py` 只使用标准库
- `publish` 额外使用本机的 `git` 与 `gh`

完整协议以 `picora-plugins/docs/PLUGINS.md` 为准。
