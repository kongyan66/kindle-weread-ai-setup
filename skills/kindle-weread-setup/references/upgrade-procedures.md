# 跨版本升级流程与全新安装

## 概述

微信读书 Kindle 版本在进行**主版本升级**时（如 0.3.6 → 0.3.7），保留旧版本的账号目录可能导致兼容性问题。本文档提供经过验证的升级流程。

## 何时需要全新安装

### 需要全新安装的情况

- **主版本升级**：如 0.3.6 → 0.3.7
- **跨架构更新**：核心库版本变化
- **遇到以下症状**：
  - 阅读时长记录无法核对
  - 云端进度同步失败
  - 应用反复崩溃或卡死
  - 缓存错误提示

### 可以保留安装的情况

- **补丁版本升级**：如 0.3.6-rc.4 → 0.3.6-rc.5
- **字体或资源更新**：未涉及核心二进制
- **配置文件修改**：不影响数据格式

## 已知兼容性问题

### 问题 1：原生阅读时长记录超时

**背景**：
微信读书 0.3.7 引入了原生阅读时长记录功能，带有防作弊验证机制。

**症状**：
- 升级后反复弹出提示："阅读小时记录无法核对，时长已保留"
- 从 0.3.6 继承的旧记录（超过 24 小时）被服务器拒绝
- 时长数据卡在本地，无法同步到云端

**原因**：
0.3.6 的时长记录格式与 0.3.7 的验证逻辑不兼容。

**解决方案**：
全新安装，放弃旧的时长记录（云端已同步的历史记录不受影响）。

### 问题 2：进度同步死锁

**背景**：
保留旧账号目录升级后，本地进度可以正常保存，但无法上传到云端。

**症状**：
1. 在设备上阅读并保存进度成功
2. 离线队列被卡住的时长记录阻塞
3. 应用从云端拉取数据时，发现云端时间戳更旧
4. 0.3.7 的冲突解决逻辑信任云端时间戳
5. **本地进度被强制回退到旧的云端位置**

**原因**：
离线队列堵塞 + 云端冲突解决策略改变的组合效应。

**解决方案**：
全新安装，让云端同步作为初始对齐的唯一来源。

## 全新安装流程（推荐）

### 前置条件

- 已完成当前版本的备份
- 已退出微信读书应用
- 设备已连接到电脑
- 新版本安装包已准备就绪

### 第 1 步：归档旧版本目录

**不要删除，而是重命名以便回滚**：

```powershell
# Windows 示例（F:\ 替换为实际盘符）
# 在 Kindle 根目录执行
Rename-Item F:\weread F:\weread_0.3.6_archive

# 或通过 Python 工具
python scripts/kindle_tools.py archive-app --device F:\ --version 0.3.6
```

**验证**：
- `weread/` 目录已不存在
- `weread_0.3.6_archive/` 目录存在且完整

### 第 2 步：复制全新核心包

**只复制核心文件（约 26MB），不包含任何缓存或历史数据**：

```powershell
# 使用工具的 clean-install 模式
python scripts/kindle_tools.py install \
  --device F:\ \
  --package "微信读书-0.3.7.zip" \
  --mode clean \
  --apply
```

**复制内容**：
- `weread/` 核心二进制和库
- `documents/` 文档入口（微信读书、兼容性检查等）
- `extensions/` 扩展配置
- `fonts/` 字体文件（如果有）

**不复制**：
- `ui-cache/` 界面缓存
- `weread/accounts/` 旧账号数据
- `weread/books/` 旧书籍缓存
- 任何以 `.log` 结尾的日志文件

### 第 3 步：安全弹出并启动

1. 安全弹出 Kindle
2. 拔线并重启设备（可选但推荐）
3. 打开微信读书应用
4. **使用全新二维码登录**：
   - 连接 Wi-Fi
   - 用手机微信扫描设备上的二维码
   - 确认登录

### 第 4 步：完整云端同步

**重要**：让云端数据作为初始对齐的单一真相来源。

1. 首次登录后，等待云端同步完成
2. 检查书架是否正确加载
3. 打开一本书，验证阅读进度是否正确
4. **不要立即开始阅读**，先确认同步完成

**验证检查**：
- [ ] 书架显示与手机端一致
- [ ] 阅读进度与云端记录一致
- [ ] 笔记和标注正确加载
- [ ] 账户信息显示正常

### 第 5 步：功能验证

测试关键功能：

```
✓ 打开应用
✓ 扫码登录
✓ 书架加载
✓ 打开书籍
✓ 翻页阅读
✓ 添加笔记
✓ 退出应用（不是退出登录）
✓ 休眠唤醒
✓ 进度同步到云端
```

**验证方法**：
在手机微信读书中检查阅读进度是否已更新。

## 旧数据迁移（可选）

### 可以迁移的内容

全新安装完成后，如需恢复部分数据：

1. **个人书籍**（非 DRM 保护）：
   ```powershell
   # 复制到新版本的 documents 目录
   copy F:\weread_0.3.6_archive\documents\*.epub F:\documents\
   ```

2. **字体**（如果新版本缺少）：
   ```powershell
   copy F:\weread_0.3.6_archive\fonts\*.ttf F:\fonts\
   ```

### 不应迁移的内容

**绝对不要复制**以下目录，否则会重现兼容性问题：

- `weread/accounts/` - 旧账号会话数据
- `weread/ui-cache/` - 旧 UI 缓存
- `weread/books/*/cache/` - 书籍缓存
- `weread/*.log` - 旧日志文件
- `weread/offline_queue/` - 离线队列（如果存在）

## 回滚流程

如果新版本无法正常工作：

### 第 1 步：删除新版本

```powershell
# 完全删除新版本目录
Remove-Item F:\weread -Recurse -Force
```

### 第 2 步：恢复旧版本

```powershell
# 将归档目录改回原名
Rename-Item F:\weread_0.3.6_archive F:\weread
```

### 第 3 步：验证恢复

1. 安全弹出并重启 Kindle
2. 打开微信读书
3. 确认版本和数据正确

**注意**：回滚后会丢失新版本中产生的阅读进度，需要从云端重新同步。

## MTP 设备特别注意事项

如果设备使用 MTP 协议（Kindle Paperwhite 12 代等）：

1. **必须删除或重命名旧目录**，不能依赖覆盖
2. **重命名整个文件夹**而非单个文件，避免确认对话框
3. **验证复制完整性**，特别是深层子目录
4. 参考 [MTP 故障排查文档](mtp-troubleshooting.md)

## 自动化脚本示例

### 完整升级脚本

```powershell
# upgrade-weread.ps1
param(
    [string]$Device = "F:\",
    [string]$NewPackage = "微信读书-0.3.7.zip",
    [string]$OldVersion = "0.3.6"
)

Write-Host "=== 微信读书升级流程 ===" -ForegroundColor Cyan

# 1. 备份
Write-Host "`n[1/5] 创建备份..." -ForegroundColor Yellow
python scripts/kindle_tools.py backup --device $Device --out "backups/before-upgrade-$(Get-Date -Format 'yyyyMMdd-HHmmss')"

# 2. 归档旧版本
Write-Host "`n[2/5] 归档旧版本..." -ForegroundColor Yellow
Rename-Item "$Device\weread" "$Device\weread_${OldVersion}_archive" -ErrorAction Stop

# 3. 验证归档
Write-Host "`n[3/5] 验证归档..." -ForegroundColor Yellow
if (-not (Test-Path "$Device\weread_${OldVersion}_archive")) {
    Write-Host "错误：归档失败" -ForegroundColor Red
    exit 1
}

# 4. 全新安装
Write-Host "`n[4/5] 安装新版本..." -ForegroundColor Yellow
python scripts/kindle_tools.py install --device $Device --package $NewPackage --mode clean --apply

# 5. 验证安装
Write-Host "`n[5/5] 验证安装..." -ForegroundColor Yellow
python scripts/kindle_tools.py verify-install --device $Device

Write-Host "`n=== 升级完成 ===" -ForegroundColor Green
Write-Host "请安全弹出设备，然后："
Write-Host "1. 打开微信读书"
Write-Host "2. 扫码重新登录"
Write-Host "3. 等待云端同步完成"
```

### 使用方法

```powershell
# 执行升级（根据实际情况修改参数）
.\upgrade-weread.ps1 -Device "F:\" -NewPackage "微信读书-0.3.7.zip" -OldVersion "0.3.6"
```

## 常见问题

### Q1: 全新安装会丢失阅读进度吗？

**A**: 不会。阅读进度存储在微信云端，重新登录后会自动同步。只有**未同步到云端**的进度才会丢失。

### Q2: 需要重新下载所有书籍吗？

**A**: 是的。全新安装后书籍缓存被清空，需要重新下载。但书架和云端笔记不受影响。

### Q3: 可以跳过全新安装，直接覆盖吗？

**A**: 对于**主版本升级**（如 0.3.6 → 0.3.7），不推荐覆盖安装。如果遇到本文档描述的兼容性问题，最终仍需全新安装。

### Q4: 归档的旧版本占用空间，可以删除吗？

**A**: 确认新版本稳定运行至少一周后，可以删除归档。建议先完整备份到电脑。

### Q5: MTP 设备上重命名失败怎么办？

**A**: 
1. 尝试在 Kindle 设备本身上操作（通过文件管理器）
2. 或者直接删除旧目录（确保已备份）
3. 参考 [MTP 故障排查文档](mtp-troubleshooting.md)

## 测试验证

本流程经过以下配置验证：

| 项目 | 配置 |
|------|------|
| 设备 | Kindle Paperwhite 12th Gen (KPW6 签名版) |
| 固件 | 5.17.1.0.4 |
| 升级场景 | 微信读书 0.3.6-rc.5 → 0.3.7 |
| 协议 | MTP |
| 验证项 | 登录、阅读、进度同步、休眠唤醒 |

## 参考资源

- [MTP 设备故障排查](mtp-troubleshooting.md)
- [完整安装教程](guide.md)
- [备份与恢复指南](guide.md#2-备份与恢复边界)

## 贡献者

本文档基于 [@DikiFive](https://github.com/DikiFive) 的实际测试经验（[Issue #1](https://github.com/kongyan66/kindle-weread-ai-setup/issues/1)）整理编写。

---

**最后更新**: 2024-11-09  
**适用版本**: 微信读书 Kindle 0.3.6 及以上主版本升级
