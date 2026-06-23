# 架构草案

## 1. 总体架构

```text
uni-app 前端
  ├─ 首页 / 扫码 / 我的
  ├─ 本地缓存
  ├─ 离线队列
  └─ 云函数调用

uniCloud 后端
  ├─ login
  ├─ getProductDetail
  ├─ addItem
  ├─ syncData
  └─ getUserData

云数据库
  ├─ users
  ├─ categories
  └─ items

云存储
  └─ item images
```

## 2. 页面结构建议

- `pages/index`
  - 分类列表
- `pages/scan`
  - 居中扫码入口
- `pages/me`
  - 同步状态、用户信息、手动同步
- `pages/category/detail`
  - 分类下物品列表
- `pages/item/edit`
  - 手动新增和编辑物品

## 3. 本地与云端职责

### 本地

- 缓存已拉取数据
- 保存离线草稿
- 保存待同步队列
- 提升启动速度和弱网可用性

### 云端

- 保存最终数据
- 负责登录态识别
- 负责鉴权
- 负责跨端同步

## 4. 同步策略建议

推荐一个简单且可落地的策略：

1. 所有写入都记录 `updatedAt`
2. 本地生成变更队列
3. 联网后先上传本地待同步数据
4. 云端返回最新数据
5. 本地用云端结果覆盖对应记录

如果后面冲突变复杂，再升级到：

- `version` 对比
- `lastWriteWins`
- 字段级合并

## 5. 安全建议

- 云函数内通过上下文获取用户身份
- 前端不要直接信任用户传来的 `user_id`
- 扫码内容要做格式校验
- 图片上传后只保存 `fileID`

