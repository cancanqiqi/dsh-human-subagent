# dsh-human-subagent

这是一个 DeepSeek Harness（DSH）插件。主 Agent 调用 `ask_user_as_subagent` 时，Web 界面会弹出带计时器的任务卡片。你可以提交回答或交回任务；提交的内容会作为工具结果返回给主 Agent。

## 安装与启用

在 DSH 的插件管理器中输入 `github:cancanqiqi/dsh-human-subagent` 安装，也可以用命令行安装到实际使用的配置档：

```bash
dsh plugin --profile <你的配置档> install github:cancanqiqi/dsh-human-subagent
```

如果插件没有自动启用，请在插件管理器中手动启用。更新已安装的插件后，重启 `dsh web` 并刷新页面以加载新版。插件的界面部分仅支持 Web。

## 使用任务卡片

- **回答任务**：直接填写答案；如果 Agent 提供了 2–8 个预设选项，可以单选，也可以选「其他」输入自定义回答。
- **查看附图**：先把图片上传到发起委派的同一会话。Agent 可用 `images: ["latest-image:1", "latest-image:2"]` 引用最近一条含图片附件的消息中的图片，从 1 开始编号，每次最多 4 张。不接受 HTTPS 链接、本地文件路径或 Base64。
- **放大附图**：点击缩略图打开大图，点击「关闭预览」或按 `Esc` 返回卡片。
- **交回任务**：不提交答案，结束本次委派。如果设置了等待时限，到期也会结束。

默认用简体中文撰写任务、背景和选项，明确要求其他语言时除外。每次委派只提一个任务或问题，收到答复后再决定是否追问。

## 配置

打开「设置 → 插件 → Ask User as Subagent」：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `delegationBias` | `50` | 委派倾向，范围 0–100。0 偏向自行完成，50 较均衡，100 会主动寻找可委派的步骤。 |
| `timeoutSeconds` | `0` | 等待答复的秒数。0 表示无限等待。 |
| `subagentDescription` | 空 | 写入主 Agent 系统提示词的子代理描述，最多 2,000 字符。留空使用默认设定。 |

描述可从「设备协助」「主动学习」「澄清需求」「方案复核」四个预设开始。选中预设只会替换草稿，可以继续修改，点击「保存」后才会生效。设备协助不应索取密码或验证码；卡片中的答复不能代替系统权限确认。

也可以直接编辑配置档的 `cordis.patch.yml`。该层会整体替换插件的 `config`，请保留所有仍需使用的配置项：

```yaml
- id: ask-user-subagent
  config:
    delegationBias: 80
    timeoutSeconds: 0
    subagentDescription: "擅长审阅代码，并指出最重要的问题。"
```

## 开发与测试

```bash
pnpm install
npm run verify
npm run verify:config
```

`verify` 通过 HTTP 检查服务端工具注册、任务生命周期和设置保存等行为；`verify:config` 检查配置字段及其可编辑性。修改服务端代码后需要重启 `dsh web`。

## 许可证

[MIT](./LICENSE) © 2025 惨戚（cancanqiqi）。版本记录见 [CHANGELOG.md](./CHANGELOG.md)。
