# V2Board 前端分离主题

这是一个基于 V2Board API 的现代化前端分离主题，专为 Cloudflare Pages 部署设计。

## 功能特性

- 🔐 用户登录和注册
- 📊 仪表盘数据展示
- 👤 个人中心管理
- 👥 邀请系统
- 📚 使用文档
- 🛒 订单管理
- 📈 流量明细统计
- 📱 响应式设计
- 🎨 现代化 UI 界面

## 技术栈

- **前端**: HTML5, CSS3, JavaScript (ES6+)
- **图表**: Chart.js
- **图标**: Font Awesome
- **部署**: Cloudflare Pages
- **API**: V2Board REST API

## 项目结构

```
v2board-frontend/
├── index.html          # 主页面
├── css/
│   └── style.css       # 样式文件
├── js/
│   ├── api.js          # API 调用封装
│   └── app.js          # 应用主逻辑
├── package.json        # 项目配置
└── README.md          # 说明文档
```

## 快速开始

### 本地开发

1. 克隆项目到本地
2. 使用任意 HTTP 服务器运行项目：

```bash
# 使用 Python
python -m http.server 8000

# 使用 Node.js
npx http-server

# 使用 PHP
php -S localhost:8000
```

3. 在浏览器中访问 `http://localhost:8000`

### 部署到 Cloudflare Pages

1. 将代码推送到 GitHub 仓库
2. 登录 Cloudflare 控制台
3. 选择 "Pages" 服务
4. 点击 "创建项目"
5. 选择 "连接到 Git"
6. 选择您的 GitHub 仓库
7. 配置构建设置：
   - **生产分支**: `main`
   - **构建命令**: `exit 0` (静态站点无需构建)
   - **构建输出目录**: `/` (根目录)
8. 点击 "保存并部署"

## API 配置

在 `js/api.js` 文件中修改 API 配置：

```javascript
const API_CONFIG = {
    baseURL: 'https://your-v2board-domain.com',  // 修改为您的 V2Board 后端域名
    timeout: 10000,
    headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
    }
};
```

## 页面说明

### 登录页面
- 用户邮箱和密码登录
- 表单验证
- 错误提示

### 注册页面
- 新用户注册
- 邀请码支持
- 密码确认

### 仪表盘
- 账户概览信息
- 剩余流量显示
- 到期时间提醒
- 邀请统计
- 流量使用趋势图

### 个人中心
- 基本信息编辑
- 密码修改
- 账户设置

### 我的邀请
- 邀请链接生成
- 邀请统计
- 邀请记录查看

### 使用文档
- 客户端配置指南
- 常见问题解答
- 使用教程

### 我的订单
- 订单列表查看
- 订单状态筛选
- 支付操作

### 流量明细
- 流量使用统计
- 详细使用记录
- 流量趋势图表

## 自定义配置

### 修改主题颜色

在 `css/style.css` 中修改 CSS 变量：

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --success-color: #48bb78;
    --error-color: #f56565;
    --warning-color: #ed8936;
}
```

### 添加新页面

1. 在 `index.html` 中添加页面结构
2. 在 `css/style.css` 中添加样式
3. 在 `js/app.js` 中添加页面逻辑
4. 在导航菜单中添加链接

### API 接口扩展

在 `js/api.js` 中添加新的 API 方法：

```javascript
async newApiMethod(params) {
    return await this.request('/api/v1/new-endpoint', {
        method: 'POST',
        body: params
    });
}
```

## 浏览器支持

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 注意事项

1. 确保 V2Board 后端 API 支持 CORS
2. 生产环境建议启用 HTTPS
3. 定期更新 API 接口以保持兼容性
4. 建议配置 CDN 加速静态资源

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目。

## 联系方式

如有问题，请通过以下方式联系：

- GitHub Issues
- Email: support@example.com
