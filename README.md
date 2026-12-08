# DreamGlass Icons · 定制图标库

供 DreamGlass ColorOS 17 使用的独立、按需下载图标库。安装包不内置这些定制素材。应用在本机按包名匹配，只下载已安装应用对应的图标，不上传应用列表。

目前包含 39 份图稿、48 个包名映射，包括第五人格、三角洲行动、系统钱包、瘟疫公司、一个木函、SakuraFRP、Hotlink、万年历、AGC 相机，以及相机、电话、信息、相册、时钟、日历。另有 Google Flow、民法典速查、卡拉彼丘、PicACG、七鲜、GPU GFLOPS、定时点击器Ultra、支付宝 InstallB、KARDS、Floating Camera、MPDL、TheNOexistenceNofyouANDme、暗区突围、番茄免费小说、三体视界、明日方舟和 Google Play 商店。本次新增云析（`com.yunx.app`）。此次另添加 Rubii、Glass Keys、LiquidIsland 和超级岛 Pro。王者荣耀（国服）也已加入。

![图标前景预览](preview.png)

预览为透明图标前景，灰色底板仅用于展示。下载后的前景与 DreamGlass 的壁纸折射、透光、边缘高光材质组合，不会把预览底板固定进图标。时钟指针与日历日期由客户端按照本机时间、时区绘制；下载文件仅提供底图。

## 应用中使用

在「桌面图标」中开启图标功能，点击「扫描已安装应用」，然后点击「一键下载匹配图标」。下载完成返回桌面即可应用，之后可离线使用。两种渲染模式共用这些前景，预制图标继续为实时模式和桌面动画提供回退。

用户自行上传的图片只保存在设备本地，优先于在线库，保留上传图片的原始颜色，不自动转为浮雕。可在自定义页面恢复所选应用的默认处理。

安卓默认图标由客户端匹配系统默认资源后统一生成玻璃机器人，不给每个占位图标应用建立专门适配。19 份精细图稿使用内置 imagegen，参考原图提取人物、发丝、眼睛、服饰、镜头和标志轮廓，生成银白玻璃浮雕；不再将复杂人物换成简单语义符号。番茄小说与三体视界使用精确矢量轮廓和分层玻璃明暗，保证种子镂空和轨道间隙透明。客户端保留图稿的灰阶细节。图标底板仍实时采样共享壁纸纹理。

「图标背景模糊」可在 0–100% 间调整，0% 为清晰底板，默认 26%；前景线条不受模糊影响。预制与实时模式共用，滑块松手后按需准备一次，桌面滑动不会触发壁纸读取或重新模糊。

## 数据格式

`index.json`：`schema: 1`，`icons` 数组中每条记录包含：

```json
{
  "package": "com.tencent.tmgp.dfm",
  "label": "三角洲行动",
  "path": "icons/delta-force.png",
  "sha256": "64 位小写 SHA-256",
  "dynamic": "",
  "render": "engraved"
}
```

`render` 为可选字段：`engraved` 表示保留精细灰阶雕刻，不重新进行通用色阶映射；空字符串沿用原有处理。需 DreamGlass 2.0.1-debug22 或更新版本，旧客户端会忽略此字段。

`dynamic` 可为 `clock`、`calendar` 或空字符串。素材是 256×256 透明 PNG，灰阶用于区分前景的深浅与高度。客户端仅接受相对 PNG 路径，验证散列、体积和解码尺寸，不下载或执行代码。

## 自定义 ZIP 导入

ZIP 中只放顶层图片，文件名直接使用应用包名，支持 PNG、JPG、JPEG、WebP。例如：

```text
com.netease.dwrg.png
com.tencent.tmgp.dfm.png
com.finshell.wallet.webp
```

无需清单，不放文件夹。单张原始图片最多 8 MiB，展开后原始图片总量最多 32 MiB，最多 500 个不同包名。导入会校验实际图片内容并居中裁切为正方形；任一图片不合法时，不修改现有应用配置。未安装应用的图标也可先导入，供以后匹配。

## 修改与构建

- 简洁符号编辑 `src/*.svg`；精细图稿源文件位于 `src-raster/*.png`。`catalog.json` 维护包名、源文件和渲染方式。
- `prompts/engraved-2026-11-17.json` 保存生图提示词。构建只统一尺寸及透明安全留白，不重新描画细节。
- `prompts/additions-2026-11-17-five.json` 保存 11 月 17 日新增图稿的生图候选提示词。番茄小说与三体视界采用 `src/*.svg`，其余三款采用 `src-raster/*.png`。
- `prompts/yunxi.json` 保存云析图标的生图提示词。
- 安装 `Pillow` 和 `fonttools`，执行 `python tools/build.py`。
- 脚本重新生成 `icons/*.png`、`index.json` 的散列与 `preview.png`。
- `python tools/validate.py` 检查所有公开数据及素材。

素材是根据用户提供的应用图标参考制作的 AI 辅助或矢量风格化适配。仓库不包含原始应用 APK、游戏素材包、手机日志或用户截图。应用名称和标志的商标权属于各自权利人，不代表官方授权或合作。

构建源码及本项目原创部分按 GPL-3.0 分发，见 [LICENSE](LICENSE)。
