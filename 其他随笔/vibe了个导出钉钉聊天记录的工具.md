---
date: 2026-06-14T18:25:10+08:00
---

# vibe了个导出钉钉聊天记录的工具

在[Seroliya/dingtalk-exporter_dws](https://github.com/Seroliya/dingtalk-exporter_dws)下载导出工具喵

- 本工具需要下载dws库，并进行登录

```text
npm install -g dingtalk-workspace-cli
dws auth login
```

- 接下来，你需要获得user id或chat id

如果需要提取单聊，可获取 user id，请在终端运行

```text
dws contact user search --query "姓名"
```

返回的 "userId" 字段即为纯数字 ID。

如果需要提取群聊，可获取chat id (openConversationId)，请在终端运行

```text
dws chat search --query "群名称关键词"
```

返回的 "openConversationId" 字段为一串字母。

- 之后把获得的id导入配置，就可以运行啦
- 导出的格式为csv

在[Seroliya/dingtalk-exporter_dws](https://github.com/Seroliya/dingtalk-exporter_dws)下载导出工具

【你别说vibe coding还真好玩】
