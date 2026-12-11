# photo-crayon-poster

一个将上传照片逐张转化为 **3:4 竖版「照片 × 蜡笔手绘风」上下 1:1 分屏设计海报** 的 Agent Skill。

- **上半部分（50%）**：保留原照片主体与光影氛围，微调为艺术杂志 / 独立出版物质感。
- **下半部分（50%）**：在明亮浅色复古纸面上，将主体重构为带颗粒感的蜡笔涂鸦、极简符号、大面积留白与打字机风短句。
- **逐张独立输出**：支持一次上传多张照片，严格逐张单独生成，不拼贴。

## 目录结构

```text
photo-crayon-poster/
├── LICENSE
├── README.md
└── skills/
    └── photo-crayon-poster/
        └── SKILL.md
```

## 安装与使用

### 方式一：通过 Agent Skills CLI 安装

```bash
npx skills add <your-github-username>/photo-crayon-poster --skill photo-crayon-poster
```

### 方式二：直接导入

下载本仓库中的 `skills/photo-crayon-poster/SKILL.md`，在支持 Agent Skills 的客户端中导入即可使用。

### 触发示例

上传一张或多张照片后，直接说：

> 帮我用照片×蜡笔手绘风把这几张照片做成海报

## License

MIT
