# 更新记录 / Changelog

本文件记录 `dsh-gilded-sidebar` 的版本变更。

## 1.2.4 (2027-01-02)

**UI 同步美化**

- 皮肤元数据同步：skin.json 版本号对齐 package.json，tagline 与 description 同步实际 CSS 效果；patches.css 视觉不变。

## 1.2.3 (2026-12-28)

**变更**

- 将 `engines.dsh` 与 `dsh.compatibility.dsh` 下界对齐到当前 DSH 运行版本：`>=0.4.0-rc.1 <0.5.0-0`（`>=0.4.0-rc.1 <0.5.0-0`），明确支持 0.4.0-rc.1 及后续 0.4.x。
- 经 DSH 0.4.0-alpha.1~3 升级指引与 `evaluatePluginCompatibility` 核对，无破坏性 API 命中；功能代码无变更。

## 1.2.2 (2026-12-24)

**变更**

- 放宽 DSH 版本声明 `engines.dsh` 与 `dsh.compatibility.dsh` 上界至 `<0.5.0-0`（`>=0.2.0-rc.1 <0.5.0-0`），支持 DSH 0.4.x 预发布线及 `0.4.0-alpha.1`。
- 经官方 0.4.0-alpha.1 升级指引核对，无破坏性 API 命中；在隔离 profile 真机加载与 Web 页面渲染通过。
- 功能代码无变更；仅升级兼容性声明与版本号。


## 1.2.1 (2026-12-13)

**变更**

- 新增 DSH 版本声明 `engines.dsh` 与 `dsh.compatibility.dsh`：`>=0.2.0-rc.1 <0.4.0-0`，支持 DSH 0.3.x。
- 功能代码无变更；仅补齐兼容性声明以便版本管理。

## 1.2.0 (2026-12-11)

**变更**

- 移除：左侧栏半透明动漫图铺底背景，恢复到 1.0.2 的无背景视觉。`patches.css` 删除对应的内嵌 data URI 章节，功能逻辑零改动。
- 同步 `skin.json`、`README.md`、`locale` 文案，去掉与背景相关的描述。

功能代码与 1.0.2 一致，本版本只移除 1.1.0 引入的背景图。

## 1.1.0 (2026-12-09)

**变更**

- 新增：左侧栏半透明动漫图铺底背景。图片以内嵌 data URI 写入 `patches.css`，无需新增文件、不改部署逻辑；`opacity: 0.16` + `pointer-events: none` + z-index 分层，保证原有金色文字可读、点击不受影响。
- 同步 `skin.json` 的版本、tagline 与描述。

功能逻辑零改动，纯 CSS 视觉追加。

## 1.0.2 (2026-12-06)

首个发布到 npm registry 的版本。

**变更**

- 同步发布至 npm，插件市场可以读取并显示版本号。
- 补齐包元数据：`repository`、`homepage`、`bugs`，以及显式的 `publishConfig`。
- `author` 统一为「口口口口亦大」。
- `README.md` 与 `CHANGELOG.md` 纳入发布文件白名单。

**分发方式**

- GitHub：`https://github.com/jyz48prsbr-netizen/dsh-gilded-sidebar`
- npm：`dsh-gilded-sidebar`

功能代码与 1.0.1 一致，本版本只调整分发与元数据。

## 1.0.1

上一版本。
