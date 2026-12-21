# Elementallis 1.0.22 · 简体中文试玩补丁 r32

**[下载中文补丁 ZIP](https://github.com/TianGetsuKin/elementallis-zh/releases/download/r32/Elementallis_zh_Build27165062_r32.zip)**　[Steam Windows 版](https://store.steampowered.com/app/1304280/) · 1.0.22 · Build 27165062 · 汉化 r32

新增简体中文，保留原来的语言。已译剧情、菜单和操作说明，调整了开场对白、调查提示和人物称呼。

## 怎么安装

请下载上面的 ZIP，跳过 Source code。备份请放在游戏目录外。

1. 退出游戏，备份存档。在 Steam 库右键游戏，点「属性 → 更新」核对 Build ID。
2. 选「管理 → 浏览本地文件」，打开能看到 `Elementallis.exe` 的目录。备份 `Elementallis_Data` 里与补丁同名的文件。
3. 解压 ZIP，将「覆盖到游戏目录」**里面的内容**复制到这里，合并文件夹并替换同名文件。
4. 启动游戏，在设置里选中 Language，按回车进入选择，用 A、D 切到「简体中文」，再按回车确认。可随时切回 English。

## 常见问题

**语言列表里没有简体中文？**  
检查 `Elementallis_Data/Managed` 下的两个 DLL 和 `StreamingAssets` 里的资源是否一起装好。旧版补丁请先移除。

**能接着玩旧存档吗？**  
此次检查到了存档选择页，尚未读入旧档。请先备份存档。

**装过旧补丁，或游戏更新了怎么办？**  
装过旧版请先移走 `Elementallis.Chinese.dll`，再验证原版文件。游戏已更新，请移走补丁新增文件，用 Steam 验证游戏文件完整性。Build 不同请等适配，别把旧备份盖回去。

**怎么还原？**  
退出游戏。移走补丁新增的 `Elementallis_Data/Managed/Elementallis.Chinese.dll`，再放回备份的文件或用 Steam 验证完整性。

**有错译或文字显示不全？**  
欢迎[在这里反馈](https://github.com/TianGetsuKin/elementallis-zh/issues)。请附上游戏版本、出问题的地点或菜单，最好带一张截图。

## 实测和已知问题

- 从 English 切换为简体中文，检查操作设置和存档选择页。未进入剧情。

部分图片、按钮和手柄提示可能保留英文。

2026 年 12 月 21 日在 Windows 上完成以上抽测。尚未通关，也未测试 Steam Deck。

### 官方更新公告

[Steam Patch 1.0.22](https://store.steampowered.com/news/app/1304280/view/719049336226318011)（2026-12-05）

免费同人汉化，翻译与校对有 AI 参与。字体许可随包附上。　[文件校验值](https://github.com/TianGetsuKin/elementallis-zh/releases/download/r32/SHA256SUMS.txt)
