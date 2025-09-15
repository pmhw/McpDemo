# 🚀 快速开始指南

## 1. 安装依赖
```bash
npm install
```

## 2. 运行演示
```bash
npm run demo
```

## 3. 测试功能
```bash
npm test
```

## 4. 启动服务器

**标准输入输出模式（用于 AI 客户端集成）：**
```bash
npm start
```

**HTTP 服务器模式（支持 Web 界面）：**
```bash
npm run start:http
```
然后访问 http://localhost:3000

## 5. 交互式测试
```bash
node test-client.js
```

## 常用命令

| 命令 | 说明 |
|------|------|
| `npm install` | 安装依赖 |
| `npm start` | 启动标准输入输出 MCP 服务器 |
| `npm run start:http` | 启动 HTTP MCP 服务器 |
| `npm run dev` | 开发模式（自动重启） |
| `npm run dev:http` | HTTP 开发模式（自动重启） |
| `npm run demo` | 运行演示脚本 |
| `npm test` | 运行自动测试 |
| `npm run test:http` | 运行 HTTP 测试 |
| `node test-client.js` | 交互式测试 |
| `node test-http-client.js` | HTTP 交互式测试 |

## 快速体验

1. **运行演示**：`npm run demo` 查看各种使用场景
2. **Web 界面**：`npm run start:http` 然后访问 http://localhost:3000
3. **交互测试**：`node test-client.js` 进入交互模式
4. **HTTP 测试**：`npm run test:http` 验证 HTTP 功能
5. **自动测试**：`npm test` 验证所有功能

## 与 AI 助手集成

如果你使用 Claude Desktop 等支持 MCP 的客户端，可以配置：

```json
{
  "mcpServers": {
    "lottery-tool": {
      "command": "node",
      "args": ["D:/代码存储/McpDemo/src/server.js"],
      "cwd": "D:/代码存储/McpDemo"
    }
  }
}
```

然后就可以直接与 AI 对话：
```
帮我从这些水果中随机选一个：苹果、香蕉、橙子、葡萄、草莓
```

## 项目文件说明

- `src/server.js` - MCP 服务器实现
- `demo.js` - 演示脚本
- `test-client.js` - 测试客户端
- `demo-prompts.md` - 演示 prompt 集合
- `README.md` - 详细文档
- `install-and-run.md` - 安装运行指南

## 下一步

1. 查看 `demo-prompts.md` 了解更多使用场景
2. 阅读 `README.md` 了解详细功能
3. 修改代码添加自定义功能
4. 与你的 AI 助手集成使用

🎉 开始享受 MCP 抽签工具吧！
