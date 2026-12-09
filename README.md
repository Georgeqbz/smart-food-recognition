# 智能食材识别与个性化膳食推荐系统

一个面向减脂人群的 Web 应用，实现从「拍照识别食材 → 查询热量营养 → 推荐低卡菜谱 → 饮食趋势分析 → AI 营养问答」的一体化闭环服务，并在个人中心提供健康档案管理，用于记录用户身体数据、计算 BMI 与基础代谢。

用户上传食材图片后，系统调用百度 AI 通用物体识别接口识别食材名称，结合天聚数行营养数据接口获取每 100 克的热量、蛋白质、脂肪和碳水化合物；基于自建的减脂餐库与食材替代映射表推荐低卡菜品；同时提供饮食数据可视化分析和基于大模型的 AI 营养助手。

## 功能特性

- **图像识别**：调用百度 AI 通用物体识别接口，支持图像格式归一化、透明通道处理和识别结果名称映射
- **营养查询**：调用天聚数行接口获取每 100g 营养数据，并设计降级策略（Fallback），外部接口异常时自动查询本地食材表兜底
- **膳食推荐**：采用基于规则的推荐策略（Rule-based Recommendation），通过 SQL LIKE 做食材模糊匹配，召回失败时触发替代映射兜底，提升推荐覆盖率
- **饮食分析**：基于用户历史检测记录做聚合统计，前端集成 ECharts 完成数据可视化，生成营养比例饼图、最常检测食材柱状图、近 7 天热量趋势折线图，并自动生成健康建议
- **健康档案**：用户可在个人中心填写性别、年龄、身高、体重、活动水平和当前目标（如减脂、维持等），系统计算 BMI（身体质量指数）与 BMR（基础代谢率）并保存，作为个性化参考
- **AI 助手**：本地规则 + 阿里云通义千问大模型的混合模式，本地规则处理个人数据查询，大模型处理开放性饮食问题
- **用户管理**：注册登录、Session 会话管理、密码采用加盐哈希（Salted Hash）存储、历史记录、食谱收藏（支持想吃/做过/拿手多标签分类，通过数据库唯一约束防止重复收藏）
- **响应式前端**：基于 CSS 媒体查询实现响应式布局，适配 PC 与移动端，包含可拖拽的 AI 助手悬浮按钮，通过 localStorage 实现位置记忆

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
│   ├── profile.html        # 个人中心：收藏管理、历史记录、健康档案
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

在 `app.py` 中配置数据库连接与 API 密钥。**以下每一项都需要替换为你自己的真实信息，请勿将真实密钥提交到公开仓库**：

```python
# ===== 数据库配置：替换为你自己的 MySQL 信息 =====
CLOUD_DB_CONFIG = {
    "host": "填你的数据库地址，例如 rm-xxxx.mysql.rds.aliyuncs.com 或 localhost",
    "port": 3306,  # 默认3306，没改就保留
    "user": "填你的数据库用户名，例如 root 或 QBflask",
    "password": "填你的数据库密码",
    "database": "填你的数据库名，例如 food_db"
}

# ===== 外部 API 密钥：替换为你自己申请的密钥 =====
# 百度AI开放平台：https://ai.baidu.com/ 创建应用后获取
BAIDU_API_KEY = "填你的百度API Key"
BAIDU_SECRET_KEY = "填你的百度Secret Key"

# 天聚数行：https://www.tianapi.com/ 申请营养数据接口后获取
TIANAPI_KEY = "填你的天聚数行API Key"

# 阿里云百炼：https://bailian.console.aliyun.com/ 创建API Key
DASHSCOPE_API_KEY = "填你的阿里云百炼API Key"
```

**更安全的做法（推荐）**：不要直接把密钥写在代码里，改用环境变量。在运行前设置：

```bash
# Linux / macOS
export DB_HOST="你的数据库地址"
export DB_USER="你的数据库用户名"
export DB_PASSWORD="你的数据库密码"
export BAIDU_API_KEY="你的百度API Key"
export BAIDU_SECRET_KEY="你的百度Secret Key"
export TIANAPI_KEY="你的天聚API Key"
export DASHSCOPE_API_KEY="你的阿里云API Key"
```

然后在 `app.py` 里这样读取：

```python
import os

CLOUD_DB_CONFIG = {
    "host": os.environ.get("DB_HOST"),
    "port": 3306,
    "user": os.environ.get("DB_USER"),
    "password": os.environ.get("DB_PASSWORD"),
    "database": "food_db"
}

BAIDU_API_KEY = os.environ.get("BAIDU_API_KEY")
BAIDU_SECRET_KEY = os.environ.get("BAIDU_SECRET_KEY")
TIANAPI_KEY = os.environ.get("TIANAPI_KEY")
DASHSCOPE_API_KEY = os.environ.get("DASHSCOPE_API_KEY")
```

### 4. 初始化数据库

首次运行 `app.py` 时会自动调用 `init_database()` 创建所需数据表。也可手动执行建表 SQL。

### 5. 启动服务

```bash
python app.py
```

默认监听 `http://0.0.0.0:5000`，浏览器访问 `http://localhost:5000` 即可。

## 数据库设计

系统共设计 8 张基础数据表，另含用户健康档案相关表：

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
| 健康档案相关表 | 存储用户性别、年龄、身高、体重、活动水平、目标状态、BMI、BMR 等 |

对高频查询字段建立索引，通过外键和唯一约束保证数据一致性。

## 项目截图

### 首页 · 图片上传与识别结果
![首页识别](screenshots/home-detect.png)

### 首页 · 热门食材参考
![首页热门食材](screenshots/home-popular.png)

### 食谱库 · 今日轻食推荐
![食谱库首页](screenshots/recipes-main.png)

### 食谱库 · 菜谱详情与营养分析
![菜谱详情](screenshots/recipes-detail.png)

### 饮食分析 · 今日累计与 7 日热量趋势
![饮食分析](screenshots/analysis.png)

### 个人中心 · 食谱收藏与健康目标
![个人中心](screenshots/profile.png)

### AI 助手 · 对话问答
![AI助手](screenshots/ai.png)

## 核心实现说明

### 图像识别流程

1. 前端使用 `FormData` 上传图片到 `/detect` 接口
2. 后端使用 Pillow 做图像格式归一化，RGBA 图片先合成白色背景再转 RGB，统一保存为 JPEG
3. 通过 OAuth2.0 客户端凭证模式获取百度 AI `access_token`
4. 将图片 Base64 编码后通过 HTTP POST 调用通用物体识别接口
5. 解析返回的 `keyword`，通过名称映射表做识别结果归一化，统一为标准食材名（如「非菜」→「土豆」）
6. 调用营养查询接口，返回热量与营养成分

### 营养查询与降级策略

1. 优先调用天聚数行营养数据接口，获取每 100g 的热量、蛋白质、脂肪、碳水化合物
2. 接口异常或返回空数据时，触发降级策略（Fallback），自动查询本地 `ingredients` 表兜底
3. 保证外部接口不可用时系统仍可返回基础营养数据，提升服务可用性

### 膳食推荐策略

1. 在 `healthy_recipes` 表中用 `LIKE` 模糊搜索包含该食材的菜谱
2. 命中则随机打乱返回最多 6 条
3. 召回失败则查询 `ingredient_alternatives` 表获取替代食材，用替代食材再次搜索
4. 返回结果中标记是否使用了替代推荐，提升推荐覆盖率

### 健康档案

1. 用户在个人中心填写性别、年龄、身高、体重、活动水平和当前目标
2. 后端根据身高体重计算 BMI，结合性别、年龄、活动系数计算 BMR（基础代谢率）
3. 计算结果与用户填写信息一并保存，供用户查看和后续参考

### 饮食分析

1. 后端查询用户近 30 天历史检测记录，做聚合统计
2. 通过正则表达式对 `calorie_per_100g` 字段做数值提取与累加，兼容「76 千卡」等格式
3. 统计总热量、蛋白质/脂肪/碳水比例、最常检测食材 Top5、每日热量趋势
4. 前端集成 ECharts 完成数据可视化，并根据营养素比例自动生成健康建议

### AI 助手混合模式与 Prompt 设计

1. 用户问题先经过关键词匹配，命中本地规则则直接查数据库返回（如收藏数量、今日检测、最常检测食材），不消耗大模型 token
2. 未命中本地规则的问题，才进入大模型分支。调用通义千问（qwen-plus）前会构造 Prompt：
   - **角色设定**：系统提示词限定为“营养健康助手，只回答饮食相关问题，回答简洁实用”
   - **上下文拼接**：涉及个人饮食分析时，把用户最近 7 天的检测记录拼进 Prompt，让模型基于真实数据回答，减少编造
   - **输出控制**：限制回答范围和风格，避免跑题或过度展开
   - **异常兜底**：API 超时或失败时返回友好提示，不把原始错误抛给用户
3. 个人数据类问题毫秒级响应，开放性问题约 1.5 秒返回

## 注意事项

- 项目依赖百度 AI、天聚数行、阿里云通义千问三个外部接口，需自行申请密钥
- 百度 AI 和天聚数行接口可能存在调用频率限制或偶发失败，系统已做本地数据库降级处理
- 上传的图片仅用于临时识别，识别完成后自动删除
- 请勿将 `uploads/` 目录、数据库配置和 API 密钥提交到公开仓库

## 致谢

感谢百度 AI 开放平台、天聚数行、阿里云百炼提供的接口支持。
