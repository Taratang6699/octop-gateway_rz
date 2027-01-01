# 融智品牌文案升级说明

项目自带的 Markdown 消息品牌文案和发布 skill 的品牌描述统一使用「融智」。升级覆盖后，按下表恢复修改。

| 文件 | 恢复方式 |
| --- | --- |
| `src/octop_gateway/channels/dingtalk.py` | 在 `_send_via_webhook` 的 `markdown.title` 和 `_send_via_openapi` 的 `sampleMarkdown` 参数中，都设置 `"title": "融智"`。此版本两处原值都是 `Octop`。上游若在同类文案中使用「腾讯」或「腾讯云」，也改为「融智」。 |
| `.cursor/skills/publish/SKILL.md` 和 `.codebuddy/skills/publish/SKILL.md` | 两份文件同步修改。将 YAML `description` 首句中的 `Publish the octop-gateway Python package` 改为 `Publish the 融智 Python package`，将正文开头改为 ``自动化融智（PyPI 包名 `octop-gateway`）的完整发布流程。`` |
| `tests/channels/test_dingtalk.py` | 在 `test_session_webhook_sends_markdown` 和 `test_expired_session_webhook_falls_back_to_group_openapi` 中断言 Markdown 标题为「融智」。 |

替换范围限于项目内置品牌文案。消息正文继续透传，PyPI 包名 `octop-gateway`、GitHub 仓库 `TencentCloud/octop-gateway`、安装命令和协议字段沿用原值。

升级后执行 `uv run --extra dev python -m pytest tests/channels/test_dingtalk.py -q` 验证两条 Markdown 发送路径。
