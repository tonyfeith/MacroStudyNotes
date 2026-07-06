# MacroStudyNotes 项目约定

## 目标

记录宏观经济学习笔记和专题文章，形成可检索、可复盘、可持续更新的 Markdown 知识库。

## 文件结构

- `README.md`: 仓库说明、学习范围和笔记索引。
- `notes/`: 日常学习笔记与专题文章。
- `notes/README.md`: 笔记目录规则和写作模板。
- `notes/YYYY-MM-DD-full-english-title-translation.md`: 专题文章，直接放在 `notes/` 下。
- `notes/assets/YYYY-MM-DD-full-english-title-translation/`: 专题文章图片，随文章一起上传。

## 命名规则

- 纯文本日常笔记使用 `YYYY-MM-DD-topic.md`。
- 专题文章使用 `YYYY-MM-DD-full-english-title-translation.md`。
- 专题文章文件名必须是文章标题的完整英文翻译，不只写关键词。
- `topic` 使用简短英文小写单词，单词之间用连字符连接。
- 一个文件聚焦一个主题；主题发生明显变化时新建文件。

## 内容规则

- README 中的笔记索引与 `notes/` 内文件保持同步。
- 带图片文章使用 `./assets/<article-file-stem>/<filename>.png` 相对路径，确保 GitHub 页面可直接显示图片。
- 引用外部资料时标明来源链接和访问日期。
- 未验证的判断明确标注为“待验证”，不与事实混写。
- 不提交密钥、token、密码、客户数据、内部网络信息或其他敏感内容。

## 发布规则

- 草稿来源默认是 `../research-drafts/macro/`。
- 从草稿发布时，复制正文到 `notes/`，复制图片到 `notes/assets/<article-file-stem>/`。
- 发布前更新 `README.md` 和 `notes/README.md` 的索引。
- 发布前运行 Markdown 图片路径检查，确认所有本地图片存在。

## 清理规则

- 重复内容合并后删除旧文件。
- 失效链接在复查时更新或标记。
- 临时草稿若 30 天未继续整理，移入对应正式笔记、归档或删除。
