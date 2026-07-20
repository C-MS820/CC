# 秀屿国投充电站数据监控服务

## 项目结构

```
server/
├── package.json       # 项目依赖配置
├── server.js          # Express后端服务
├── scraper.js         # 数据抓取脚本
├── data.json          # 充电站数据存储
└── README.md          # 使用说明
```

## 安装步骤

### 1. 安装Node.js
确保已安装Node.js（建议版本16+）：
```bash
node --version
```

### 2. 安装依赖
在server目录下运行：
```bash
cd server
npm install
```

### 3. 安装Playwright浏览器
```bash
npx playwright install chromium
```

## 启动服务

### 启动后端API服务
```bash
npm start
```

服务启动后：
- API地址: http://localhost:3000
- 获取所有数据: GET http://localhost:3000/api/stations
- 手动触发抓取: POST http://localhost:3000/api/scrape

### 手动运行数据抓取
```bash
npm run scrape
```

## 配置说明

### 修改抓取逻辑 (scraper.js)

由于每个充电站网页的结构可能不同，需要根据实际情况调整`scraper.js`中的选择器：

1. **登录表单选择器**
```javascript
const passwordInput = await page.$('input[type="password"]');
const loginButton = await page.$('button[type="submit"]');
```

2. **数据提取选择器**
```javascript
const onlineElement = await page.$('.online-count');
```

3. **文本匹配规则**
```javascript
const onlineMatch = pageText.match(/在线[:：]\s*(\d+)/);
```

### 调整定时任务频率 (server.js)

默认每5分钟抓取一次，可修改cron表达式：
```javascript
// 每5分钟
cron.schedule('*/5 * * * *', async () => { ... });

// 每10分钟
cron.schedule('*/10 * * * *', async () => { ... });

// 每小时
cron.schedule('0 * * * *', async () => { ... });
```

## 前端数据更新

前端页面(index.html)已配置为每30秒自动从API获取最新数据：

```javascript
// 每30秒获取一次最新数据
setInterval(fetchStationData, 30000);
```

## 注意事项

1. **网络要求**: 服务器需要能够访问外网（星星充电平台）
2. **登录限制**: 频繁登录可能会触发验证码，建议适当调整抓取频率
3. **数据安全**: 播放码（密码）存储在服务端，前端通过API获取数据时不包含密码
4. **调试模式**: 可将`headless: true`改为`headless: false`查看浏览器操作过程

## 故障排查

### 抓取失败
- 检查网络连接
- 确认网页URL和播放码正确
- 查看控制台错误信息调整选择器

### API无法访问
- 确认服务已启动（端口3000）
- 检查防火墙设置
- 确认CORS配置正确

### 前端无法获取数据
- 确认后端服务已启动
- 检查浏览器控制台网络请求
- 确认fetch地址正确
