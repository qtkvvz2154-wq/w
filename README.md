# 调料商城后端API

基于 FastAPI 构建的电商后端API，为调料商城提供商品管理和订单处理功能。

## 功能特性

- 商品管理
- 订单处理
- RESTful API
- MySQL 数据库

## 安装和运行

1. 安装依赖：`pip install -r requirements.txt`
2. 初始化数据库：`python init_db.py`
3. 启动服务：`uvicorn app.main:app --reload`

## API文档

启动后访问：http://localhost:8000/docs