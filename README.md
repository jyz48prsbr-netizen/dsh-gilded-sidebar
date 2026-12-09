# 鎏金侧栏 / Gilded Sidebar

黑金风格的 DeepSeek Harness 皮肤，基于 silicon-sbt 的 `black-gold-vip`（MIT）二次修改。

它保留左上角的金属金品牌卡，并额外把**左侧栏全部文字**（导航项、工作区标题、会话列表、用量等）染成金属金色。1.1.0 起，左侧栏还铺有一层**半透明动漫图背景**（图片内嵌于 CSS，不影响点击与文字可读）。深浅主题自适应，纯 CSS 实现——不改设计令牌、不改布局、不影响功能。

## 功能与使用

这是一个 DSH 皮肤插件。安装后插件会自动把皮肤资源部署到皮肤中心的用户目录；在皮肤中心启用「鎏金侧栏」即可生效，关闭后恢复原样。支持浅色与深色主题，纯 CSS，不修改任何功能逻辑。

## 安装

从 DSH 皮肤中心安装，或把本目录复制到 `~/.dsh/skins/gilded-sidebar/`。

作为 DSH 插件安装时，可用 GitHub 源：

```
dsh plugin --profile web add github:jyz48prsbr-netizen/dsh-gilded-sidebar
```

## 从旧版迁移（重要）

> 本节适用于 **2026-12-06 之前**从 DSH 插件市场安装本插件的用户。

早期市场上架的条目携带的是指向固定版本 Release 的 tarball（`releases/download/v1.0.0/...`）。这种安装方式**收不到后续更新**：DSH 市场的更新检测只把 `releases/latest/download/` 形式的浮动资产视为可更新来源，固定 tag 的归档会被判定为「无更新」，插件将一直停留在安装时的版本。

市场条目已在 [awesome-dsh-plugin#21196](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/21196) 改为源码安装（`github:` 源）。**该 PR 合并后**：

- **新安装**：在插件市场搜索本插件直接安装，之后会自动跟随 `main` 分支更新。
- **已安装旧版**：在插件市场卸载后重新安装，或在 profile 目录执行：

  ```
  dsh plugin --profile <你的 profile> add github:jyz48prsbr-netizen/dsh-gilded-sidebar
  ```

  重装后 profile 的 `package.json` 中该依赖会变为 `github:jyz48prsbr-netizen/dsh-gilded-sidebar`，此后即可正常收到版本更新。

如果暂时不迁移，已装的旧版仍可正常使用，只是不会自动升级。

## 致谢

基于 `black-gold-vip`（© silicon-sbt，MIT）。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与 [LICENSE](LICENSE)。
