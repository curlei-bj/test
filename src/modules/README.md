# modules 目录说明

按业务域组织代码，例如：
- `user/`：用户相关
- `order/`：订单相关
- `billing/`：计费相关

每个业务模块建议包含：
- `service`（业务逻辑）
- `repository`（数据访问）
- `types`（领域类型）
- `tests`（模块测试）
