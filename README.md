# dsh-claude-model-picker

一个从 [Nwflower/dsh-claude-style](https://github.com/Nwflower/dsh-claude-style) v0.24.0 提取出来的独立 DSH 模型选择器插件。

**只保留模型选择器，不带整套 Claude 主题皮肤**：DSH 的侧栏、字体、配色和页面布局保持原样，只把输入框下方的模型座和模型菜单换成 Claude 风格。

## 功能

- 输入框下方模型座：模型名 + 推理等级，支持快捷切换
- 模型菜单：搜索模型、供应商分组、模型说明、更多模型
- 夜间折扣 / 限时免费 / 倍率徽标
- 「启用智能体团队协作」开关
- 不修改 DSH 的侧栏、字体、配色和页面布局

## 安装

要求：DSH >= 0.2.2-rc.3（已在 DSH 0.4.0-rc.1 测试）。

### 方式一：直接从 GitHub 安装

完全退出 DSH 后，在 PowerShell 中执行：

```powershell
dsh plugin --profile desktop add "git+https://github.com/YuSuisui1/dsh-claude-model-picker.git"
```

如果 `dsh` 没有加入 PATH，可以用完整路径：

```powershell
& "C:\Users\<你的用户名>\AppData\Local\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add "git+https://github.com/YuSuisui1/dsh-claude-model-picker.git"
```

### 方式二：从 tgz 安装包安装

```powershell
dsh plugin --profile desktop add "D:\path\to\dsh-claude-model-picker-0.24.0.tgz"
```

安装完成后重新打开 DSH 即可生效；插件版本为 `dsh-claude-model-picker@0.24.0`。`desktop` 可以换成其他 profile 名。

## 卸载

```powershell
dsh plugin --profile desktop remove dsh-claude-model-picker
```

## 说明

- 安装包不包含任何账号、密钥、Cookie 或聊天记录。
- 只内置模型选择器相关页面功能；其余主题模块不会加载，也不修改宿主主题。
- 基于 [Nwflower/dsh-claude-style](https://github.com/Nwflower/dsh-claude-style)（v0.24.0）提取。原项目许可证与第三方声明保留在仓库内：`LICENSE`、`docs/NOTICE.md`、`docs/THIRD_PARTY_NOTICES.md`。
