# 快速开始

## 环境要求
- Python 3.7+
- Windows/Linux/macOS

## 安装运行

### 1. 直接运行
```bash
python server.py
```

### 2. 集成启动脚本
```powershell
.an-file-server-launcher.ps1
```

### 3. 初始化并运行
```powershell
.nitialize-server.ps1
```

## 首次使用

1. 启动服务器后，在浏览器中访问控制台显示的地址
2. 输入默认用户名和密码（可在config.json中配置）
3. 配置共享目录和其他设置
4. 开始使用文件服务器

## 常见启动问题

- **端口被占用**：服务器会自动检测并选择可用端口
- **Python版本不兼容**：确保安装了Python 3.7或更高版本
- **配置文件错误**：检查配置文件格式是否正确

## 下一步

- [配置说明](configuration)：了解如何配置服务器
- [使用指南](usage-guide)：详细了解如何使用文件服务器
- [安全说明](security)：了解服务器的安全特性