# 开发信息

本页面提供LAN文件服务器的开发相关信息，包括技术栈、核心功能模块、项目结构等。

## 1. 技术栈

|类别|技术|版本|说明|
|---|---|---|---|
|后端|Python|3.7+|核心开发语言|
|服务器|http.server|内置|Python原生HTTP服务器|
|配置管理|json|内置|JSON配置文件处理|
|前端|HTML/CSS/JavaScript|原生|页面开发|
|安全|PBKDF2-HMAC-SHA256|内置|密码哈希算法|
|版本控制|Git|2.0+|代码版本管理|

## 2. 核心功能模块

### 2.1 整体架构

本系统采用轻量级Python HTTP服务器架构，主要组件如下：

- **ConfigManager**: 配置管理器，负责加载和保存配置文件，管理服务器设置、认证信息、白名单文件类型等
- **FileServerHandler**: 文件服务器处理器，继承自BaseHTTPRequestHandler，处理HTTP请求

### 2.2 核心模块详解

#### 2.2.1 ConfigManager (配置管理器)

```python
class ConfigManager:
    # 白名单文件扩展名
    WHITELIST_EXTENSIONS = {
        'image': ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
        'audio': ['.wav', '.mp3', '.ogg', '.wma', '.m4a', '.flac'],
        'video': ['.mp4', '.mov', '.avi', '.flv', '.mkv', '.wmv', '.mpeg', '.mpg']
    }
```

关键功能：
- 配置文件管理（config.json）
- 白名单文件类型管理
- 端口检查和自动选择
- 文件大小格式化
- 路径安全检查
- 会话管理
- IP封禁逻辑

#### 2.2.2 FileServerHandler (文件服务器处理器)

```python
class FileServerHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        # 处理GET请求
    
    def do_POST(self):
        # 处理POST请求
    
    def _handle_index(self, query_params):
        # 处理索引页面请求
    
    def _handle_browse(self, path):
        # 处理目录浏览请求
    
    def _handle_download(self, path):
        # 处理文件下载请求
```

关键功能：
- HTTP请求路由
- 会话验证
- 文件下载处理
- 范围请求支持（视频播放）
- 静态资源处理

## 3. 项目结构

```
lan-file-server/
├── server.py                    # 主服务器文件
├── config.py                    # 配置管理模块
├── config.json                  # 配置文件（用户生成）
├── lan-file-server-launcher.ps1 # 集成启动脚本
├── initialize-server.ps1        # 初始化服务器脚本
├── README.md                    # 项目说明
├── wiki/                        # 维基文档
│   ├── _Sidebar.md              # 侧边栏导航
│   ├── Home.md                  # 首页
│   ├── quick-start.md           # 快速开始
│   ├── configuration.md         # 配置说明
│   ├── usage-guide.md           # 使用指南
│   ├── development-info.md      # 开发信息
│   ├── security.md              # 安全说明
│   ├── faq.md                   # 常见问题
│   ├── troubleshooting.md       # 故障排除
│   ├── changelog.md             # 更新日志
│   ├── user-requirements.md     # 用户需求规格说明书
│   └── technical-requirements.md # 技术需求规格说明书
└── .gitignore                   # Git忽略文件
```

## 4. 开发流程

### 4.1 环境搭建

1. 克隆代码仓库
2. 安装Python 3.7+
3. 运行`python server.py`启动开发服务器

### 4.2 代码规范

- 遵循PEP 8代码规范
- 保持代码简洁明了
- 添加必要的注释
- 使用有意义的变量和函数名

### 4.3 测试流程

1. 功能测试：测试各项功能是否正常
2. 性能测试：测试服务器在不同负载下的性能
3. 安全测试：测试服务器的安全特性
4. 兼容性测试：测试服务器在不同环境下的兼容性

## 5. 贡献指南

欢迎提交Issue和Pull Request来改进这个项目。

### 5.1 提交Issue

1. 详细描述问题
2. 提供重现步骤
3. 提供相关日志和截图
4. 说明预期行为和实际行为

### 5.2 提交Pull Request

1. Fork代码仓库
2. 创建新分支
3. 实现功能或修复bug
4. 提交测试用例
5. 提交Pull Request

## 6. 未来扩展

1. **多用户支持**: 扩展认证系统支持多个用户
2. **文件上传**: 添加文件上传功能
3. **权限管理**: 实现基于用户/组的访问权限控制
4. **HTTPS支持**: 实现安全的HTTPS连接
5. **视频转码**: 添加视频格式转换功能
6. **API支持**: 提供RESTful API接口

## 下一步

- [技术需求规格说明书](technical-requirements): 详细的技术需求文档
- [用户需求规格说明书](user-requirements): 详细的用户需求文档
- [安全说明](security): 了解服务器的安全特性