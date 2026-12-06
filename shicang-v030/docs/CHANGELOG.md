# 更新记录

## 0.3.0（开发中）
- 分类管理改为递归树，支持多层分类路径、后代聚合筛选和按完整路径移动。
- 移除标签分组 UI 和新建分组行为，保留旧数据兼容。
- 修复完整 ZIP 不导出 Asset.thumbnailBlob 的问题：封面/预览以 previews/<asset-id>.jpg 独立存储并做 SHA-256 校验，导入时恢复 thumbnailBlob。
- 应用版本和备份格式升级为 0.3.0 / 3。
- 修复完整 ZIP 不导出 Asset.thumbnailBlob 的问题：封面/预览以 previews/<asset-id>.jpg 独立存储并做 SHA-256 校验，导入时恢复 thumbnailBlob。
- 应用版本和备份格式升级为 0.3.0 / 3。
- 建立独立工作树和基线审计文档；尚无 0.3.0 应用功能完成。

## 0.2.0
见 main 分支原始源码和交接包。