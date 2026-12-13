# profile/assets · 素材与来源

组织主页 `profile/README.md` 用到的图片，以及它们的来源。**改图之前先看这里。**

| 文件 | 是什么 | 来源 |
| --- | --- | --- |
| `banner.png` | 组织主页头图：`logo01` 完整锁版（校徽 + 校名 + 学院标识 + 院名）右接 AICC 锁版（图形 + `AICC` 字），**已切掉源图自带的英文副标题**，未重排任何文字 | 由 `CUHK-SAI-Logo-01_1.png` 与 `aicc-logo-source-hires.png` 拼合；副标题不合 `GLOSSARY.md`，故不保留 |
| `aicc-logo-source-hires.png` | AICC 标识高分辨率源图（1448×1086），含图形、`AICC` 字与英文副标题 | 2026-12-13 由维护者提供（原文件名 `AICC logo source.jpg`，实际编码为 PNG） |
| `aicc-logo-source.png` | AICC 标识旧源图（250×208，**144 DPI 屏幕截图**，图形本体仅 176×124） | 2026-12-11 并入。已被上一行取代，仅存档 |
| `logo01.webp` | 校徽 + 中英文校名 + 学院标识 + 中英文院名（完整横版） | 学院官网 `CUHK-SAI-Logo-01_1.png` |
| `logo02.webp` | 同上，去掉文字的双标识版 | 学院官网 `CUHK-SAI-Logo-02.png` |

## 三处不能违反的约定

1. **英文名只有一种写法**：`Center for Academia-Industry Innovation and Collaboration (AICC)`。`aicc-logo-source*` 两张源图上的副标题是 `Academia-Industry Collaboration Center`，**不合规范**，不要连同副标题一起使用；`banner.png` 里的英文名已按规范重排。依据见私有仓库 `org-internal/GLOSSARY.md`。
2. **头图用绝对 raw URL 引用**，不要用相对路径 —— 组织主页渲染 `profile/README.md` 时的相对路径基准没有官方说明。
3. **改 `banner.png` 要同时改 `README.md` 与 `README_en.md`**，两份主页共用这一张图。
