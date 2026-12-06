# AI / 开发者接手说明

本项目必须可脱离任何 AI 平台、账号、会话和专有工作区独立维护。接手者只需源码与文档。

阅读顺序：README、BASELINE_AUDIT、IMPLEMENTATION_PLAN、ARCHITECTURE、DATA_SCHEMA、BACKUP_FORMAT、TESTING、STATUS、CHANGELOG。

约束：
- 保留稳定 ID；Record 与 Asset 分离。
- 旧 v2 备份必须可读取；未知更高格式版本安全拒绝。
- DB 仓库变化必须提升 DB_VERSION 并提供迁移；备份格式变化提升 FORMAT_VERSION。
- 任意深度分类需校验父节点、阻止循环。
- 旧 Tag.group 兼容读取，不再作为新功能。
- 封面/预览必须有可备份数据与稳定关系。
- 用户导入视为不可信输入；校验路径、大小、哈希、引用和循环。
- 不用 Base64 或整库 arrayBuffer 处理中转大型附件。
- 不未经实测承诺容量、兼容性、分享成功或视频转码。
- 不添加后端、账号、自动同步或运行时 CDN，除非重新评审。
- 修改后运行测试并更新文档；计划功能不得标记为已实现。
- 保留 main 和 0.2.0 原包；工作分支验收后再发布。