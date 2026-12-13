# ChatGPT 电商架构师 Skill

这是一套可安装的“ChatGPT 电商架构师”Skill。它把聊天中五类业务构想整理为角色提示词、工作流规格和 Codex 开发需求，并保留版本与实现状态的边界。它本身不执行 A+ 策划、客服回复、店铺采集或邮件读取。

## 安装

将整个 `chatgpt-ecommerce-architect` 文件夹复制到 Codex 的 `skills` 目录，例如 Windows 的 `%USERPROFILE%\.codex\skills\chatgpt-ecommerce-architect`。重启或刷新技能列表后，可在请求中使用 `$chatgpt-ecommerce-architect`，也可直接描述对应任务让 Codex 自动匹配。

GitHub 仓库安装时，下载仓库压缩包后解压，将解压出的根文件夹重命名为 `chatgpt-ecommerce-architect`，再复制到 Codex 的 `skills` 目录。保持 `SKILL.md`、`references/` 和 `examples/` 的相对路径不变。

## 文件结构

- `SKILL.md`：模式路由和共用原则。
- `references/`：各能力的当前规则、来源与状态。
- `examples/`：架构师交付样例与 Codex 需求样例；示例均为虚构，不代表真实店铺或已执行操作。

## 注意

本技能不包含 Coupang 采集程序、浏览器插件、邮箱凭据或自动任务。安装技能不会连接账户，也不会修复竞品追踪采集故障。示例是架构设计样稿，不代表真实业务执行。

