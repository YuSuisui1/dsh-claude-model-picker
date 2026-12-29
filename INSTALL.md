# 安装说明

## 要求

- DeepSeek Harness (DSH) >= 0.2.2-rc.3（已在 0.4.0-rc.1 测试）

## 安装步骤

1. 完全退出 DSH。
2. 在 PowerShell 执行以下任意一种方式：

从 GitHub 安装：

```powershell
dsh plugin --profile desktop add "git+https://github.com/Wjk260011/dsh-claude-model-picker.git"
```

或从 tgz 安装包安装（把路径换成实际路径）：

```powershell
dsh plugin --profile desktop add "D:\path\to\dsh-claude-model-picker-0.24.0.tgz"
```

3. 重新打开 DSH，输入框下方的模型选择器会变成 Claude 风格。

## 卸载

```powershell
dsh plugin --profile desktop remove dsh-claude-model-picker
```

## 备注

- `desktop` 可以换成其他 profile 名称。
- 安装包不含任何账号、密钥、Cookie 或聊天记录。
