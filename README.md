# 校园活动助手（后端骨架）

这是一个校园活动助手后端项目的初始骨架，包含：

- FastAPI 服务示例（认证、活动、报名、通知 API）
- SQLAlchemy 数据模型与数据库会话示例
- 异步任务（Celery + Redis）示例及自动报名/通知任务
- 通知适配层（邮件、QQ、微信）模板
- Docker 与 docker-compose 配置（web、db、redis、worker）
- GitHub Actions CI（lint + pytest）

本仓库已初始化。完整骨架内容已在分支 `feature/seed-backend-skeleton` 中提交。

目录结构（概览）

- app/
  - main.py
  - api/v1/
  - core/
  - models/
  - db/
  - tasks/
  - services/
  - adapters/
  - tests/
- Dockerfile
- docker-compose.yml
- requirements.txt
- .env.example
- .github/workflows/ci.yml

使用说明（快速）

1. 克隆仓库并切换到分支：
   git clone <repo_url>
   git checkout feature/seed-backend-skeleton

2. 本地开发（使用 docker-compose）：
   docker-compose up --build

3. 运行测试：
   pytest

请查看分支 `feature/seed-backend-skeleton` 的提交以获取完整文件与示例代码。
