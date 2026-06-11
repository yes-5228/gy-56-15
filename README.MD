# 旅游线路规划系统

Django + Vue 的旅游线路规划系统，覆盖景点路线设计、费用预算、报名成团和出行通知。项目按前后端模块拆分，后端提供 REST API，前端提供运营工作台界面。

## 功能模块

- 景点库：维护城市、类型、游玩时长、票价和亮点信息。
- 线路设计：组合多日景点停靠点，展示基础费用、门票合计、导游费和预计总价。
- 报名成团：新增报名、统计已报名人数、展示最低成团进度。
- 出行通知：按线路发布集合提醒、天气提示、物品清单和行程变更。

## 目录结构

```text
backend/
  apps/
    attractions/      景点模块
    routes/           线路与预算模块
    bookings/         报名成团模块
    notifications/    出行通知模块
  travel_planner/     Django 项目配置
frontend/
  src/api/            API 请求封装
  src/components/     通用组件
  src/pages/          独立业务页面
  src/styles/         全局样式
docker-compose.yml
```

## Docker 启动

```bash
docker compose up --build
```

### 镜像源说明

构建过程中会从以下源下载依赖，默认已配置国内镜像加速：

| 模块 | 依赖类型 | 默认镜像源 | 环境变量 |
|------|----------|------------|----------|
| backend | Python (pip) | 清华大学 PyPI | `PIP_INDEX_URL`, `PIP_TRUSTED_HOST` |
| frontend | Node.js (npm) | 阿里云 npmmirror | `NPM_REGISTRY` |

#### 可用 PyPI 镜像源

| 名称 | PIP_INDEX_URL | PIP_TRUSTED_HOST | 适用场景 |
|------|---------------|------------------|----------|
| 清华大学（默认） | `https://pypi.tuna.tsinghua.edu.cn/simple` | `pypi.tuna.tsinghua.edu.cn` | 国内用户推荐 |
| 阿里云 | `https://mirrors.aliyun.com/pypi/simple/` | `mirrors.aliyun.com` | 国内用户备选 |
| 中科大 | `https://pypi.mirrors.ustc.edu.cn/simple/` | `pypi.mirrors.ustc.edu.cn` | 国内用户备选 |
| 官方源 | `https://pypi.org/simple` | `pypi.org` | 海外用户或镜像故障时 |

#### 可用 npm 镜像源

| 名称 | NPM_REGISTRY | 适用场景 |
|------|--------------|----------|
| 阿里云 npmmirror（默认） | `https://registry.npmmirror.com` | 国内用户推荐 |
| 腾讯云 | `https://mirrors.cloud.tencent.com/npm/` | 国内用户备选 |
| 华为云 | `https://mirrors.huaweicloud.com/repository/npm/` | 国内用户备选 |
| 官方源 | `https://registry.npmjs.org/` | 海外用户或镜像故障时 |

### 切换镜像源

#### 方式一：通过环境变量（推荐）

```bash
# 临时切换到官方源
export PIP_INDEX_URL=https://pypi.org/simple
export PIP_TRUSTED_HOST=pypi.org
export NPM_REGISTRY=https://registry.npmjs.org/

# 重新构建
docker compose build --no-cache
docker compose up
```

#### 方式二：通过 docker compose build 参数

```bash
# 单独构建后端并切换源
docker compose build backend \
  --build-arg PIP_INDEX_URL=https://pypi.org/simple \
  --build-arg PIP_TRUSTED_HOST=pypi.org \
  --no-cache

# 单独构建前端并切换源
docker compose build frontend \
  --build-arg NPM_REGISTRY=https://registry.npmjs.org/ \
  --no-cache

# 启动
docker compose up
```

#### 方式三：修改 docker-compose.yml 默认值

在 [docker-compose.yml](file:///Users/yurik/Desktop/trae_label_project/SOLO_DOG_10_2/solo_dog_10_15/gy-56/docker-compose.yml#L6-L7) 中修改 `args` 的默认值：

```yaml
args:
  PIP_INDEX_URL: ${PIP_INDEX_URL:-https://pypi.org/simple}
  PIP_TRUSTED_HOST: ${PIP_TRUSTED_HOST:-pypi.org}
  NPM_REGISTRY: ${NPM_REGISTRY:-https://registry.npmjs.org/}
```

### 构建失败排查

#### 常见错误 1：pip install 超时或网络错误

**错误特征**：
```
WARNING: Retrying (Retry(total=4, connect=None, read=None, redirect=None, status=None))
ERROR: Could not find a version that satisfies the requirement
```

**解决方案**：
1. 尝试切换 PyPI 镜像源（见上文）
2. 如果所有镜像都失败，尝试使用官方源
3. 增加超时时间：在 [backend/Dockerfile](file:///Users/yurik/Desktop/trae_label_project/SOLO_DOG_10_2/solo_dog_10_15/gy-56/backend/Dockerfile#L6) 中修改 `PIP_DEFAULT_TIMEOUT`

#### 常见错误 2：npm install 网络错误

**错误特征**：
```
npm ERR! network timeout
npm ERR! code ECONNRESET
```

**解决方案**：
1. 尝试切换 npm 镜像源（见上文）
2. 清除 npm 缓存后重试：
   ```bash
   docker compose build frontend --no-cache
   ```

#### 常见错误 3：SSL 证书验证失败

**错误特征**：
```
SSLError: [SSL: CERTIFICATE_VERIFY_FAILED]
```

**解决方案**：
切换到使用 HTTP 的镜像源，或添加 `--trusted-host` 参数。

### 启动后访问

- 前端：http://localhost:5173
- 后端健康检查：http://localhost:8000/api/health/
- API 示例：http://localhost:8000/api/routes/

后端容器启动时会自动执行数据库迁移并写入示例数据。

## 本地开发

后端：

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py seed_demo
python manage.py runserver 127.0.0.1:8000
```

前端：

```bash
cd frontend
npm install
npm run dev
```

## API 概览

- `GET/POST /api/attractions/`
- `GET/POST /api/routes/`
- `GET/POST /api/bookings/`
- `GET/POST /api/notifications/`
- `GET /api/health/`
