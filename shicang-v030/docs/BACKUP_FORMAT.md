# 备份格式（0.3.0 工作版）

## v2 兼容
旧版 ZIP 包含 manifest.json、records.json、assets.json、categories.json、tags.json、checksums.json 和 assets/<id>.<ext>。0.2.0 没有导出 Asset.thumbnailBlob，因此 v2 备份里原本缺失的封面无法凭空恢复。

## v3 当前实现
- 原始附件：assets/<asset-id>.<ext>
- 缩略图/视频封面：previews/<asset-id>.jpg
- assets.json 对应条目增加 thumbnailPath 与 thumbnailSha256。
- checksums.json 同时校验原始附件和预览图。
- 导入时恢复 Asset.blob 和 Asset.thumbnailBlob；如果 v3 清单声明了 thumbnailPath 但文件缺失，导入失败，不静默丢封面。

## 仍未解决
此版本仍使用 ZIP32 store，并在打包前将附件读入内存；导入也会把整个 ZIP 读入内存。流式 ZIP64/分卷尚未实现。不要把当前版本当作大型资料库备份能力已达标。