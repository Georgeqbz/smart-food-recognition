# 智能食材识别与个性化膳食推荐系统

一个面向减脂人群的 Web 应用，实现从「拍照识别食材 → 查询热量营养 → 推荐低卡菜谱 → 饮食趋势分析 → AI 营养问答」的一体化闭环服务。

用户上传食材图片后，系统调用百度 AI 通用物体识别接口识别食材名称，结合天聚数行营养数据接口获取每 100 克的热量、蛋白质、脂肪和碳水化合物；基于自建的减脂餐库与食材替代映射表推荐低卡菜品；同时提供饮食数据可视化分析和基于大模型的 AI 营养助手。

## 功能特性

- **图像识别**：调用百度 AI 通用物体识别接口，支持图片预处理、透明通道处理和识别结果名称映射
- **营养查询**：调用天聚数行接口获取每 100g 营养数据，并设计本地数据库降级方案，接口异常时自动兜底
- **膳食推荐**：基于规则的模糊匹配，无直接匹配时通过食材替代映射表推荐营养相近的替代菜品
- **饮食分析**：基于用户历史检测记录，用 ECharts 生成营养比例饼图、最常检测食材柱状图、近 7 天热量趋势折线图，并自动生成健康建议
- **AI 助手**：本地规则 + 阿里云通义千问大模型的混合模式，本地规则处理个人数据查询，大模型处理开放性饮食问题
- **用户管理**：注册登录、Session 会话管理、密码加盐哈希存储、历史记录、食谱收藏（支持想吃/做过/拿手标签）
- **响应式前端**：原生 HTML/CSS/JS，适配 PC 与移动端，包含可拖拽的 AI 助手悬浮按钮

## 技术栈

| 层次 | 技术 |
|------|------|
| 后端 | Python 3.9、Flask、pymysql、requests、Pillow |
| 前端 | HTML5、CSS3、原生 JavaScript、Fetch API、ECharts |
| 数据库 | MySQL（阿里云 RDS / 本地 MySQL） |
| 外部 API | 百度 AI 通用物体识别、天聚数行营养数据、阿里云通义千问 |
| 部署 | 阿里云轻量应用服务器 |

## 项目结构

```text
.
├── app.py                  # Flask 主程序，包含所有路由与业务逻辑
├── requirements.txt        # Python 依赖
├── uploads/                # 临时图片上传目录（运行时自动创建）
├── templates/
│   ├── index.html          # 首页：图片上传、识别结果、推荐侧边栏、热门食材
│   ├── recipes.html        # 食谱库：搜索、结果网格、收藏
│   ├── profile.html        # 个人中心：收藏管理、历史记录
│   ├── analysis.html       # 饮食分析：ECharts 图表与健康建议
│   └── login.html          # 登录 / 注册
└── README.md
```

## 快速开始

### 1. 环境要求

- Python 3.9+
- MySQL 5.7+ / 8.0
- 可访问外网（用于调用百度 AI、天聚数行、通义千问接口）

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

`requirements.txt` 参考内容：

```text
Flask
pymysql
requests
Pillow
werkzeug
```

### 3. 配置

在 `app.py` 中配置数据库连接与 API 密钥（**请勿将真实密钥提交到公开仓库**，建议改用环境变量）：

```python
CLOUD_DB_CONFIG = {
    "host": "your_host",
    "port": 3306,
    "user": "your_user",
    "password": "your_password",
    "database": "food_db"
}

BAIDU_API_KEY = "your_baidu_api_key"
BAIDU_SECRET_KEY = "your_baidu_secret_key"
TIANAPI_KEY = "your_tianapi_key"
DASHSCOPE_API_KEY = "your_dashscope_api_key"
```

### 4. 初始化数据库

首次运行 `app.py` 时会自动调用 `init_database()` 创建所需数据表。也可手动执行建表 SQL。

### 5. 启动服务

```bash
python app.py
```

默认监听 `http://0.0.0.0:5000`，浏览器访问 `http://localhost:5000` 即可。

## 数据库设计

系统共设计 8 张数据表：

| 表名 | 说明 |
|------|------|
| `users` | 用户信息，密码加盐哈希存储 |
| `ingredients` | 食材营养数据，预置 100 种常见食材 |
| `healthy_recipes` | 减脂餐食谱，预置 100 余道低卡菜谱 |
| `user_favorites` | 用户收藏，支持想吃/做过/拿手标签 |
| `history` | 用户识别历史记录 |
| `search_history` | 用户搜索关键词历史 |
| `hot_searches` | 全局热门搜索统计 |
| `ingredient_alternatives` | 食材替代映射，预置 200 余条替代关系 |

## 核心实现说明

### 图像识别流程

1. 前端使用 `FormData` 上传图片到 `/detect` 接口
2. 后端用 Pillow 统一转换为 JPEG（RGBA 图片先合成白色背景）
3. 获取百度 AI `access_token`，将图片 Base64 编码后调用通用物体识别接口
4. 解析返回的 `keyword`，通过名称映射表统一为标准食材名（如「非菜」→「土豆」）
5. 调用营养查询接口，返回热量与营养成分

### 膳食推荐策略

1. 在 `healthy_recipes` 表中用 `LIKE` 模糊搜索包含该食材的菜谱
2. 命中则随机打乱返回最多 6 条
3. 未命中则查询 `ingredient_alternatives` 表获取替代食材，用替代食材再次搜索
4. 返回结果中标记是否使用了替代推荐

### AI 助手混合模式

1. 用户问题先经过关键词匹配，命中本地规则则直接查数据库返回（如收藏数量、今日检测、最常检测食材）
2. 未命中本地规则的问题，拼接上下文后调用阿里云通义千问（qwen-plus）生成回答
3. 个人数据类问题毫秒级响应，开放性问题约 1.5 秒返回

## 注意事项

- 项目依赖百度 AI、天聚数行、阿里云通义千问三个外部接口，需自行申请密钥
- 百度 AI 和天聚数行接口可能存在调用频率限制或偶发失败，系统已做本地数据库降级处理
- 上传的图片仅用于临时识别，识别完成后自动删除
- 请勿将 `uploads/` 目录、数据库配置和 API 密钥提交到公开仓库

## 致谢

感谢百度 AI 开放平台、天聚数行、阿里云百炼提供的接口支持。
