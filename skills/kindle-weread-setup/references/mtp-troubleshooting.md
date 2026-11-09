# MTP 设备适配与故障排查

## 问题背景

较新的 Kindle 设备（如 Kindle Paperwhite 12 代）使用 **MTP（媒体传输协议）** 而非传统的大容量存储模式。MTP 协议在文件操作上有特殊行为，可能导致安装和升级失败。

### 测试环境

本文档基于以下环境的实际测试：

- **设备**: Kindle Paperwhite 12th Gen (KPW6 签名版，硬件代码 GN43)
- **固件**: 5.17.1.0.4
- **场景**: 微信读书 Kindle 版本 0.3.6-rc.5 升级至 0.3.7

## MTP 协议的三个关键限制

### 1. 静默跳过现有文件

**问题描述**：
当向已存在的目录复制文件时，MTP 会静默跳过已存在的文件，而不是覆盖它们。这会导致核心二进制文件无法更新。

**症状**：
- 复制操作显示成功完成
- 文件时间戳和大小未改变
- 应用仍运行旧版本代码

**解决方案**：
1. 升级前先删除或重命名目标目录
2. 使用"全新安装"流程（见下文）
3. 验证关键二进制文件的哈希值

### 2. 重命名对话框阻塞

**问题描述**：
对带扩展名的文件进行重命名操作会触发确认对话框，导致自动化脚本挂起。文件夹重命名则可以原子化执行。

**症状**：
- 脚本在重命名操作时停止响应
- Windows 资源管理器显示"正在重命名..."
- 需要手动确认才能继续

**解决方案**：
- **推荐**：重命名整个目录而非单个文件
- 使用 `weread` → `weread_old_archive` 的方式归档旧版本
- 避免在脚本中对单个文件使用重命名操作

### 3. 大量文件复制时子目录丢失

**问题描述**：
递归复制包含数千个文件的目录时，Shell 队列可能提前退出，导致深层子目录丢失。

**症状**：
- 运行时错误："ui cache ... save failed rc=-1"
- 部分子目录未被复制
- 应用缓存损坏

**解决方案**：
1. 分批复制文件，而非一次性复制全部
2. 使用全新安装流程，避免复制缓存目录
3. 验证关键目录结构的完整性

## 检测方法

### 识别 MTP 设备

```powershell
# Windows: 检查设备协议
Get-PnpDevice -FriendlyName "*Kindle*" | Format-List

# 查找 "Portable Devices" 类别表示 MTP 设备
# "Disk drives" 类别表示传统大容量存储
```

### 验证文件是否实际更新

```powershell
# 比较文件哈希
python scripts/kindle_tools.py verify-files --device F:\ --manifest expected_files.json

# 检查关键二进制文件的修改时间
dir F:\weread\*.so /s
```

## 已知工作方案

### 方案 A：全新安装流程（推荐）

适用于主版本升级（如 0.3.6 → 0.3.7）。见[升级流程文档](upgrade-procedures.md)。

### 方案 B：手动覆盖核心文件

1. 在电脑上解压新版本安装包
2. 连接 Kindle（MTP 模式）
3. **手动删除** `weread/` 目录中的核心文件：
   - `*.so` 共享库
   - `weread` 主程序二进制
4. 复制新版本的核心文件
5. 重启 Kindle

**警告**：此方法保留旧配置和缓存，可能导致兼容性问题。

### 方案 C：使用 adb 模式（高级）

若设备支持 adb 调试：

```bash
# 通过 adb 传输文件（绕过 MTP）
adb push weread/ /mnt/us/weread/

# 设置正确权限
adb shell chmod 755 /mnt/us/weread/weread
```

**注意**：需要启用开发者模式和 USB 调试。

## 预防措施

1. **版本检查**：升级前验证当前版本
   ```bash
   python scripts/kindle_tools.py version-check --device F:\
   ```

2. **完整备份**：包含 `weread/` 目录的所有内容
   ```bash
   python scripts/kindle_tools.py backup --device F:\ --out backups/before-upgrade
   ```

3. **清理验证**：确认临时文件已删除
   ```bash
   python scripts/kindle_tools.py verify-cleanup --device F:\
   ```

## 调试检查清单

遇到 MTP 相关问题时，按此顺序检查：

- [ ] 设备是否识别为 MTP 而非大容量存储？
- [ ] 关键二进制文件的哈希值是否与预期一致？
- [ ] 是否存在同名但内容不同的文件？
- [ ] 复制操作是否显示成功但文件未改变？
- [ ] 深层目录结构是否完整？
- [ ] 是否有待确认的重命名对话框？

## 参考资源

- [MTP 协议规范](https://en.wikipedia.org/wiki/Media_Transfer_Protocol)
- [Windows MTP 已知问题](https://docs.microsoft.com/en-us/windows-hardware/drivers/portable/)
- [微信读书版本发布说明](由用户从官方渠道获取)

## 贡献者

本文档基于 [@DikiFive](https://github.com/DikiFive) 在 KPW6 / 固件 5.17.1.0.4 上的实际测试经验整理。

---

**更新时间**: 2024-11-09  
**适用版本**: 微信读书 0.3.6+ 及使用 MTP 协议的 Kindle 设备
