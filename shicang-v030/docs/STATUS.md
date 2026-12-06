# 0.3.0 状态

## 新增修复
- 完整 ZIP 现在把 Asset.thumbnailBlob 保存到 previews/<asset-id>.jpg，并在导入时恢复和校验。

已完成：独立分支 `dev/0.3.0-foundation`；建立标准目录镜像；完成 0.2.0 代码审计与实施计划。

尚未实现：DB/schema v3、分类树 UI、自定义字段、六格索引、封面迁移、重复提醒、流式/分卷备份、JSON/CSV 导出、分享、头像、设置分层、导航调整。

尚未验证：本工作树运行、npm test、Chrome/Edge/Android 实机、500MB/1GB/5GB压力、v2→v3真实数据迁移。

**当前不是可部署版本。**