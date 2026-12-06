# 0.2.0 基线审计

审计对象：`PPP985/shicang-project-files` main，基线提交 `e065e559870b8d42701e78192e66501a431b26f1`。

## 结构与数据
静态 PWA，IndexedDB DB_VERSION=2，备份 FORMAT_VERSION=2。仓库 records/assets/categories/tags/meta。Record 与 Asset 分离；四种记录类型 image/video/web/text。Record 通过 assetIds、coverAssetId 引用附件。项目完整目录应为 index.html、src/、tests/、docs/；仓库根目录另有平铺源码副本。

## 分类与标签（代码已确认）
Category 用 id/name/parentId。当前 UI 只渲染根分类及直接子分类；新建时拒绝在子分类下继续建；导入逻辑会把超过两级的分类提升到第二级。Tag 有 group 字段，管理页按组显示，编辑器可输入标签分组。多层分类可沿用稳定 ID 和 parentId，但必须重写递归 UI、祖先/后代筛选、移动/删除、导入校验，并阻止循环引用。旧 Tag.group 兼容读取即可，不应删除 Tag 或改变 tagIds。

## 自定义字段与搜索
当前编辑表单字段写死，没有 FieldDefinition、自定义字段值或按媒体类型配置。搜索筛选面板含分类、状态、版权、排序；没有 2×3 可配置快捷索引或高级组合筛选。六格需要先建立字段定义、类型、选项、适用媒体、记录值和配置；排序仍是独立行为。

## 视频封面（代码已确认）
视频截图保存在 Asset.thumbnailBlob；原片在 Asset.blob。当前 ZIP 仅导出 blob，assets.json 不含 thumbnailBlob，导入也不恢复 thumbnailBlob。因此跨浏览器迁移封面丢失有明确数据链路原因。需把封面/预览变为备份中明确的数据对象，并将旧 thumbnailBlob 迁移成可独立恢复的封面附件。

## 重复检测
保存附件时未计算/持久化 SHA-256，也无记录疑似重复提醒。备份导出会算哈希，导入 ID 冲突时会比较哈希。新建记录重复检测应区分内容哈希完全相同与元数据相似；大文件哈希不能一次性读入整块内存。

## 大文件备份（代码已确认）
导出为 ZIP32 store：每个附件先 arrayBuffer，再放进 files 数组，最后一次性 Blob 打包。导入先 file.arrayBuffer()，再将全部 ZIP 条目解压进 Map。不是流式处理；32 位大小/偏移限制。大文件优化必须单独评估 ZIP64/流式容器或清单校验分卷，不能把巨型 Blob 误称流式。

## 数据中心与 UI
当前有 ZIP 导出、ZIP/JSON 导入；没有 JSON/CSV 导出、单条/批量分享。设置偏好在 localStorage，未进入完整备份。没有头像。底部导航 fixed bottom，未处理 Netlify 徽章避让。顶栏和分类行可压缩。Netlify 徽章需优先检查部署端能否关闭，CSS 仅作安全间距兜底。

## 未验证
本次没有真实 Android 运行、跨浏览器端到端迁移或 500MB/1GB/5GB 压力测试。不能将现有自动测试描述成此次已运行。