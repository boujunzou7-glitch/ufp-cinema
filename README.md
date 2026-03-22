# 🎬 UFP Cinema — 智能电影票务平台

<p align="center">
  <img src="页面展示/主页.png" alt="UFP Cinema 首页" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-4.2-0C4B33?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-MariaDB_10.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Chart.js-4.x-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" />
</p>

<p align="center">
  <strong>发现电影 · 预测票房 · 智能推荐 · 便捷购票</strong><br>
  基于 Django 全栈开发的在线电影票务与推荐系统
</p>

---

## ✨ 核心功能

| 模块 | 功能描述 |
|------|----------|
| 🏠 **首页** | 热映电影网格 + Top10 口碑排行榜 |
| 🎬 **电影浏览** | 按类型/地区/年份多维筛选，关键词搜索 |
| 📈 **票房预测** | ARIMA 时间序列模型，14天票房预测折线图 |
| 🤖 **AI 推荐** | SVD 协同过滤 + KNN 内容相似度混合推荐 |
| 🎟️ **在线购票** | 选影院 → 选场次 → 可视化选座 → 确认购票 |
| ⭐ **用户评价** | 星级评分 + 评论，支持编辑、删除、举报 |
| 🛠️ **管理后台** | 电影/排期/用户/举报的后台管理 |

---

## 📸 页面展示

<table>
  <tr>
    <td width="50%">
      <img src="页面展示/主页.png" alt="首页"/>
      <p align="center"><b>首页</b> — 热映电影 + Top10 排行</p>
    </td>
    <td width="50%">
      <img src="页面展示/全部影片.png" alt="电影列表"/>
      <p align="center"><b>电影列表</b> — 多维筛选 + 响应式网格</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="页面展示/电影详情.png" alt="电影详情"/>
      <p align="center"><b>电影详情</b> — ARIMA 票房预测 + 用户评价</p>
    </td>
    <td width="50%">
      <img src="页面展示/针对性内容偏好.png" alt="AI 推荐"/>
      <p align="center"><b>AI 推荐</b> — 个性化推荐 + 偏好分析图表</p>
    </td>
  </tr>
</table>

---

## 🛠️ 技术架构

```
UFP Cinema
├── 后端框架     Django 4.2 LTS
├── 数据库       MySQL / MariaDB 10.4  (PyMySQL 驱动)
├── 推荐算法     scikit-surprise SVD + KNN 混合推荐
├── 预测算法     statsmodels ARIMA 时间序列
├── 前端图表     Chart.js 4.x  (交互式折线图 / 饼图)
├── 前端样式     自定义 CSS Variables 设计系统 (Lumière 主题)
├── 字体         Playfair Display + DM Sans + JetBrains Mono
└── 认证方式     Django Session-based 认证
```

---

## 🗂️ 项目结构

```
djangoProjectTRY/
├── djangoProject1/       # 项目配置 (settings, urls)
├── show/                 # 核心应用 (电影/推荐/购票/评价)
│   ├── views.py          # 业务逻辑 (含 ARIMA 预测 + 混合推荐)
│   ├── models.py         # 数据模型
│   └── templates/        # 页面模板
│       ├── indexshow.html    首页
│       ├── film.html         电影列表
│       ├── film_detail.html  电影详情
│       ├── cinema.html       影院选择
│       └── recommendations.html  AI 推荐
├── login/                # 用户认证模块
│   ├── views.py
│   └── templates/login/
│       ├── login.html
│       └── register.html
├── staff/                # 管理员后台
├── static/css/style.css  # Lumière 设计系统
└── manage.py
```

---

## 🚀 快速启动

### 环境要求

- Python 3.8+（推荐 3.10，Python 3.14 需额外处理 scikit-surprise 兼容性）
- MySQL / MariaDB 10.4+

### 安装步骤

```bash
# 1. 克隆项目
git clone <your-repo-url>
cd website_project/djangoProjectTRY

# 2. 安装依赖
pip install django==4.2.* pymysql statsmodels numpy pandas

# 3. 配置数据库 (修改 djangoProject1/settings.py)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'your_db_name',
        'USER': 'root',
        'PASSWORD': 'your_password',
        'HOST': '127.0.0.1',
        'PORT': '3306',
    }
}

# 4. 导入数据库
mysql -u root -p < ufp.sql

# 5. 执行迁移
python manage.py migrate --fake-initial

# 6. 启动开发服务器
python manage.py runserver
```

访问 http://127.0.0.1:8000

---

## 🤖 推荐算法说明

### 混合推荐策略

```
用户请求推荐
    ├── SVD 协同过滤
    │     └── 用户-电影评分矩阵分解
    │           → 预测未观看电影的评分
    │
    ├── KNN 内容相似度
    │     └── 电影特征向量 (类型/地区/演员)
    │           → 余弦相似度计算
    │
    └── 混合加权排序 → Top 6 推荐结果
```

### 票房预测 (ARIMA)

- 读取数据库中该电影历史票房数据
- 自动定阶 ARIMA(p,d,q) 模型拟合
- 输出未来 14 天预测值 + 日均增长率

---

## 📋 数据库设计

核心表：`film` · `user` · `review` · `cinema` · `session` · `seat` · `order` · `box_office` · `actor` · `director`

详见 [`ufp.sql`](ufp.sql)

---

## 📄 项目文档

| 文档 | 说明 |
|------|------|
| [PRD 产品需求文档](UFP_Cinema_PRD.md) | 完整产品需求规格说明 |
| [需求分析文档.docx](UFP_Cinema_需求分析文档.docx) | 七章需求分析 |
| [产品功能流程.docx](UFP_Cinema_产品功能流程文档.docx) | 九章功能流程说明 |
| [流程图 Mermaid](UFP_Cinema_流程图_ProcessOn.md) | 可导入 ProcessOn / draw.io |

---

## 🔖 原型展示

[`prototype/`](prototype/) 目录包含完整 HTML 可交互原型，直接用浏览器打开 `prototype/index.html` 即可体验。

---

## ⚠️ 已知问题

- 密码目前为明文存储，生产环境需迁移至 pbkdf2/bcrypt
- scikit-surprise 在 Python 3.14 下需使用 Stub 模块替代
- 购票流程为模拟实现，未接入真实支付网关

---

<p align="center">UFP Cinema &copy; 2026 — 智能电影票务平台</p>
