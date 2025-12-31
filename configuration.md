# 配置说明

LAN文件服务器使用JSON格式的配置文件，包含服务器配置、认证配置、日志配置、主题配置和缓存配置等。

## 配置文件 (config.json)

服务器使用单一的JSON配置文件，包含所有配置项。

### 配置示例

```json
{
  "version": "1.0.0",
  "server": {
    "port": 8000,
    "max_concurrent_threads": 10,
    "share_dir": "C:\\Path\\To\\Your\\Share\\Directory",
    "ssl_enabled": false,
    "ssl_cert_file": "",
    "ssl_key_file": "",
    "failed_auth_limit": 5,
    "failed_auth_block_time": 300,
    "session_timeout": 86400
  },
  "logging": {
    "log_level": "INFO",
    "log_file": "lan_file_server.log"
  },
  "theme": {
    "default_theme": "light"
  },
  "caching": {
    "index_cache_size": 1000,
    "search_cache_size": 500,
    "update_interval": 300
  },
  "auth": {
    "username": "admin",
    "password_hash": "your_password_hash",
    "salt": "your_salt"
  },
  "whitelist": {
    "image": [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".webp"],
    "audio": [".wav", ".mp3", ".ogg", ".wma", ".m4a", ".flac"],
    "video": [".mp4", ".mov", ".avi", ".flv", ".mkv", ".wmv", ".mpeg", ".mpg"]
  }
}
```

### 配置项说明

#### server 部分

|配置项|说明|默认值|可选值|
|---|---|---|---|
|port|服务器监听端口|8000|1-65535|
|max_concurrent_threads|最大并发线程数|10|1-100|
|share_dir|共享目录路径|用户文档目录|绝对路径|
|ssl_enabled|是否启用SSL/TLS加密|true|true, false|
|ssl_cert_file|SSL证书文件路径|ssl_cert.pem|文件路径|
|ssl_key_file|SSL私钥文件路径|ssl_key.pem|文件路径|
|failed_auth_limit|连续认证失败次数限制|5|1-100|
|failed_auth_block_time|认证失败后IP封禁时间（秒）|300|60-3600|
|session_timeout|会话超时时间（秒）|86400|60-2592000|

#### logging 部分

|配置项|说明|默认值|可选值|
|---|---|---|---|
|log_level|日志级别|INFO|DEBUG, INFO, WARNING, ERROR, CRITICAL|
|log_file|日志文件路径|lan_file_server.log|文件路径|

#### theme 部分

|配置项|说明|默认值|可选值|
|---|---|---|---|
|default_theme|默认主题|light|light, dark|

#### caching 部分

|配置项|说明|默认值|可选值|
|---|---|---|---|
|index_cache_size|索引缓存大小|1000|100-10000|
|search_cache_size|搜索结果缓存大小|500|100-5000|
|update_interval|缓存更新间隔（秒）|300|60-3600|

#### auth 部分

|配置项|说明|默认值|可选值|
|---|---|---|---|
|username|登录用户名|admin|字符串|
|password_hash|密码哈希值|空字符串|PBKDF2-HMAC-SHA256哈希值|
|salt|密码盐值|空字符串|32位随机字符串|

#### whitelist 部分

|配置项|说明|默认值|可选值|
|---|---|---|---|
|image|支持的图片文件扩展名|".jpg", ".jpeg", ".png", ".gif", ".bmp", ".webp"|数组|
|audio|支持的音频文件扩展名|".wav", ".mp3", ".ogg", ".wma", ".m4a", ".flac"|数组|
|video|支持的视频文件扩展名|".mp4", ".mov", ".avi", ".flv", ".mkv", ".wmv", ".mpeg", ".mpg"|数组|

## 配置文件生成

- 首次运行服务器时，会自动生成默认配置文件 `config.json`
- 如果存在旧的INI配置文件，会自动迁移到JSON格式

## 配置更新

- 修改配置文件后，服务器会自动检测并重载配置，无需重启
- 配置文件变更会在控制台输出提示

## 配置最佳实践

1. **共享目录**：选择一个专门用于共享的目录，避免共享系统目录
2. **密码设置**：使用强密码，定期更换
3. **日志级别**：生产环境建议使用INFO或WARNING级别
4. **缓存设置**：根据文件数量调整缓存大小，文件越多，缓存大小应越大
5. **安全设置**：根据实际需求调整认证失败限制和封禁时间

## 下一步

- [快速开始](quick-start)：了解如何启动服务器
- [使用指南](usage-guide)：详细了解如何使用文件服务器
- [安全说明](security)：了解服务器的安全特性