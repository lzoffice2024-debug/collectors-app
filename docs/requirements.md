# 需求草案

## 1. 项目目标

做一套收藏管理器，支持多端同步，重点解决两件事：

- 在线扫码后快速入库
- 离线状态下也能继续记录，联网后自动同步

## 2. 我建议补强的关键需求

### 2.1 统一用户身份

建议使用 `openid` 作为微信小程序内的基础身份，若后续接入更多微信生态能力，再用 `unionid` 做跨应用统一。

建议在云端维护一个内部 `user_id` 或直接使用 `uid` 作为业务主键，不要让前端自己拼接身份。

### 2.2 增加设备维度

建议补一个 `device_id` 或 `client_id`，便于排查同步冲突、离线队列和重复提交问题。

### 2.3 软删除和更新时间

建议在 `categories` 和 `items` 中补充：

- `updatedAt`
- `deletedAt`
- `version`

这样更容易做“最后修改时间优先”的冲突策略。

### 2.4 本地队列与云端状态分离

`syncStatus` 建议只保留在本地缓存中，不放到云数据库主表里。

云端表只保留业务数据，本地缓存单独保存：

- 待同步新增
- 待同步修改
- 待同步删除

这样结构会更干净。

## 3. 核心流程建议

### 3.1 在线扫码收集

1. 用户扫码得到 `code`
2. 调用云函数 `getProductDetail(code)`
3. 若分类不存在，自动创建分类
4. 自动写入 `items`
5. 返回新增结果并刷新列表

### 3.2 离线手动收集

1. 用户在无网络时创建分类或物品
2. 数据先写入本地缓存
3. 标记为待同步
4. 联网后批量上传到云端
5. 成功后清除本地待同步标记

### 3.3 多端同步

1. App 启动时拉取云端最新数据
2. 本地待同步队列先上传
3. 再拉取增量数据覆盖本地
4. 冲突时以云端最新更新时间为准，或按版本号比较

## 4. 数据模型建议

### 4.1 users

- `_id`
- `openid`
- `unionid`
- `nickname`
- `avatar`
- `createdAt`
- `updatedAt`

### 4.2 categories

- `_id`
- `user_id`
- `name`
- `icon`
- `sort`
- `createdAt`
- `updatedAt`
- `deletedAt`
- `version`

### 4.3 items

- `_id`
- `user_id`
- `category_id`
- `name`
- `image`
- `scan_code`
- `source`
- `note`
- `acquired_date`
- `createdAt`
- `updatedAt`
- `deletedAt`
- `version`

## 5. 云函数建议

- `login`
- `getProductDetail`
- `addItem`
- `syncData`
- `getUserData`

## 6. MVP 范围建议

第一版先只做：

- 微信登录
- 分类 CRUD
- 物品 CRUD
- 扫码导入
- 本地离线缓存
- 手动同步

等基础链路稳定后，再补：

- 图片大图预览
- 更精细的冲突处理
- 瀑布流展示
- 导出/备份

