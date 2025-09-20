# 力江视频压缩工具 - 构建说明

> 📅 **最后更新**: 2025年9月20日  
> 🏷️ **当前版本**: v1.0.0  
> 📄 **许可证**: MIT License

## 📋 构建要求

### 系统要求
- Windows 10/11
- Python 3.11 或更高版本
- 至少 2GB 可用磁盘空间

### 必需软件
1. **Python 3.11+**
   - 下载地址: https://www.python.org/downloads/
   - 安装时勾选 "Add Python to PATH"

2. **NSIS (Nullsoft Scriptable Install System)**
   - 下载地址: https://nsis.sourceforge.io/Download
   - 安装后确保 `makensis` 命令在 PATH 中

## 🚀 快速构建

### 方法一：使用Python构建脚本（推荐）
```bash
# 运行自动化构建脚本
python build.py
```

构建脚本会自动：
- 检测并安装 PyInstaller
- 检测 NSIS 安装（用于创建安装包）
- 打包应用程序为单个可执行文件
- 创建 Windows 安装包

### 方法二：手动构建
```bash
# 1. 准备图标文件（可选）
# 将您的图标文件命名为 'icon.ico' 并放在项目根目录

# 2. 安装依赖
pip install -r requirements.txt

# 3. 使用PyInstaller构建
pyinstaller --clean --noconfirm video_compression.spec

# 4. 创建安装包（需要NSIS）
makensis installer.nsi
```

## 📁 构建输出

构建完成后，您将得到：

### 可执行文件
- 位置: `dist/LijiangVideoCompressionTool.exe`
- 大小: 约 90-130MB
- 类型: 单文件可执行程序
- 功能: 独立运行，无需安装

### 安装包
- 文件名: `LijiangVideoCompressionTool_Setup_v1.0.0.exe`
- 位置: 项目根目录
- 大小: 约 90-150MB
- 功能: 完整的Windows安装程序
- 特性: 自动创建桌面快捷方式、开始菜单项、卸载程序

## 🔧 构建配置

### 图标文件
- 将您的图标文件命名为 `icon.ico` 并放在项目根目录
- 如果没有图标文件，将使用默认图标
- 推荐图标尺寸：256x256像素或更高

### PyInstaller配置 (`video_compression.spec`)
- 包含FFmpeg二进制文件
- 包含所有必要的Python模块
- 创建单文件可执行程序
- 隐藏控制台窗口

### NSIS安装脚本 (`installer.nsi`)
- 创建桌面快捷方式
- 添加到开始菜单
- 支持卸载功能
- 写入注册表信息

## 🐛 常见问题

### 1. PyInstaller构建失败
**问题**: 模块导入错误
**解决**: 检查 `video_compression.spec` 中的 `hiddenimports` 列表

### 2. NSIS构建失败
**问题**: `makensis` 命令未找到
**解决**: 确保NSIS已安装并添加到PATH环境变量

### 3. 可执行文件过大
**问题**: 打包文件体积过大
**解决**: 
- 使用 `--exclude-module` 排除不需要的模块
- 检查是否包含了不必要的文件

### 4. 运行时错误
**问题**: 找不到FFmpeg或资源文件
**解决**: 检查 `video_compression.spec` 中的 `datas` 配置

## 📝 自定义构建

### 修改应用程序信息
编辑以下文件：
- `main.py`: 应用程序名称和版本
- `config.py`: 应用程序配置信息
- `installer.nsi`: 安装程序信息
- `video_compression.spec`: 可执行文件信息

### 添加新的资源文件
在 `video_compression.spec` 的 `datas` 列表中添加：
```python
datas.append(('源文件路径', '目标路径'))
```

### 修改安装选项
编辑 `installer.nsi` 文件：
- 添加/删除安装组件
- 修改安装目录
- 自定义安装界面

## 🔍 测试安装包

1. **在干净的系统上测试**
   - 使用虚拟机或临时用户账户
   - 确保没有安装Python或相关依赖

2. **测试功能**
   - 启动应用程序
   - 测试视频压缩功能
   - 检查FFmpeg是否正常工作

3. **测试卸载**
   - 通过控制面板卸载
   - 检查是否完全清理

## 📦 分发准备

### 文件清单
- `LijiangVideoCompressionTool_Setup_v1.0.0.exe` - 主安装包
- `README.md` - 用户说明文档
- `LICENSE` - MIT 许可证文件
- `docs/` - 详细文档目录

### 分发建议
1. 在多个Windows版本上测试
2. 提供详细的安装说明
3. 准备用户手册或帮助文档
4. 考虑代码签名以提高安全性

## 🆘 获取帮助

如果遇到构建问题：
1. 检查Python和NSIS版本
2. 查看构建日志中的错误信息
3. 确保所有依赖都已正确安装
4. 参考PyInstaller和NSIS官方文档
5. 查看项目的 [故障排除指南](../README.md#故障排除)

## 📋 构建检查清单

构建前请确认：
- [ ] Python 3.11+ 已安装
- [ ] 项目依赖已安装 (`pip install -r requirements.txt`)
- [ ] FFmpeg 文件完整 (`ffmpeg/bin/` 目录)
- [ ] 图标文件已准备 (`icon.ico`)
- [ ] NSIS 已安装（如需创建安装包）
- [ ] 磁盘空间充足（至少2GB）

构建后请验证：
- [ ] 可执行文件能正常启动
- [ ] 视频压缩功能正常
- [ ] FFmpeg 集成正常
- [ ] 安装包能正常安装
- [ ] 卸载功能正常
