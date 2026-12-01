# Model Hunt 2 — 成品 3D 女性模型清单（免登录下载批次）

日期：2026-12-02。范围：只要**做好的成品模型**（带骨骼/可直接用），不要 AI 生成器、不要 MakeHuman/CharMorph 参数化捏人。已拥有的 VRoid 官方样例（Shino、Vita、Vivi、AvatarSample A/B/C、Seed-san，在 `~/workspace/model-hunt/`）未重复下载。

验证方法：每个文件都解析了 GLB/VRM 的 JSON 头（骨骼数、humanoid 映射、blendshape 组、内嵌 license 元数据），数字均为实测，不是网页宣传。

**总量：21 个模型文件，约 130.6 MB。最大单文件 20.4 MB。**

---

## ⭐ 第一梯队：VRoid beta 样例新成员（动漫，CC0，和 Shino 同族）

这批是之前漏掉的 VRoid Studio beta 官方样例，GitHub 上有镜像（Diocal/claudia-chan、madjin/vrm-samples、zz85/midiviz），内嵌元数据实测 `licenseName: CC0`、54 根 humanoid 骨、15 组表情（口型 A/I/U/E/O + 眨眼 + 喜怒哀乐 + Surprised + Extra）、带弹簧骨。规格和 Shino 完全同级，是这批里对 AIRI 最对口的。

| 模型 | 文件 | 大小 | 网格/关节 | 风格判断 |
|---|---|---|---|---|
| Victoria Rubin | `vroid-beta-samples/victoria-rubin.vrm` | 15.5 MB | 3 网格 / 162 关节 | 动漫。浅金发渐变粉、绿松石缎带（据镜像仓库说明）。关节数最多，头发弹簧骨丰富 |
| HairSample Female | `vroid-beta-samples/hairsample-female.vrm` | 17.5 MB | 3 网格 / 119 关节 | 动漫。双马尾 + 白裙，本是官方头发展示样例，头发部分最完整 |
| Base Female | `vroid-beta-samples/base-female.vrm` | 16.3 MB | 2 网格 / 83 关节 | 动漫。制服基础款，无特色发型——最适合当“白坯”做改色/换装实验 |
| Darkness Shibu | `vroid-beta-samples/darkness-shibu.vrm` | 20.4 MB | 3 网格 / 149 关节 | 动漫。暗黑系造型；性别气质与前三者不同，先看预览再决定用不用 |

来源 URL：
- Victoria Rubin / HairSample Female / Darkness Shibu：`https://raw.githubusercontent.com/Diocal/claudia-chan/main/assets/models/<name>.vrm`（同文件亦见 madjin/vrm-samples 的 `vroid/beta/` 目录，字节大小一致）
- Base Female：zz85/midiviz `gh-pages` 分支 `pianist/assets/models/vroid-base-female.vrm`（经 GitHub Contents API 核实 download_url）

**AIRI：全部可直接用（VRM 0.x humanoid + 表情齐全）。fabric-lab/网页：同样可用。**

附带：`vroid-beta-clothes/` 有同族的 4 件样例衣服 GLB（长袖、迷你 T 恤、T 恤、白卫衣，T-pose 版，0.2–2.9 MB，来自 madjin/vrm-samples）。注意实测**无蒙皮（0 skins）**，是静态服装壳，只能作 fabric-lab 的服装参考/版型对照，不能直接穿到带骨模型上。许可证同属 VRoid beta 样例族（CC0），商用再分发前建议再核一遍。

---

## 第二梯队：Microsoft Rocketbox（写实，MIT）

115 个写实人物库里的女性款。原版是 FBX（Biped 骨骼），另有 Shapeweld 把 FBX 转好的 VRM 0.x 版本（免登录直链下载，转换时贴图降到 2K）——**VRM 版才是拿来即用的**。

| 模型 | 文件 | 大小 | 实测规格 |
|---|---|---|---|
| Female Adult 02 (VRM) | `shapeweld-rocketbox-vrm/rocketbox-female-adult-02.vrm` | 9.5 MB | 52 humanoid 骨 / 80 关节，17 组表情（口型+眨眼+喜怒哀乐+视线） |
| Business Female 01 (VRM) | `shapeweld-rocketbox-vrm/rocketbox-business-female-01.vrm` | 12.6 MB | 同上，西装职业装 |
| Female Adult 07 (VRM) | `shapeweld-rocketbox-vrm/rocketbox-female-adult-07.vrm` | 12.5 MB | 同上 |
| Female Adult 02 (FBX 原版+面部版) | `rocketbox/Female_Adult_02.fbx` / `_facial.fbx` | 0.6 / 2.1 MB | 原始 FBX；贴图未下（仓库里 6 张 TGA 各 ~12.6 MB，体积不划算，VRM 版已内嵌 2K 贴图） |
| Business Female 01 (FBX 原版+面部版) | `rocketbox/Business_Female_01.fbx` / `_facial.fbx` | 0.6 / 2.2 MB | 同上；预览图 `rocketbox/*.png` 已一并下载 |

来源：`https://github.com/microsoft/Microsoft-Rocketbox`（LICENSE 已存 `rocketbox/LICENSE-MIT.md`）；VRM 版 `https://shapeweld.com/media/vrm/<slug>/<slug>.vrm`。
许可证：MIT（VRM 内嵌元数据指向微软 LICENSE.md），保留版权声明即可改/商用/再分发。

**AIRI：技术上完全可以（VRM 0.x、表情和口型齐全），但画风是写实成人，和用户一贯的动漫形象不是一路——适合需要写实形象时用。fabric-lab/网页：VRM/GLB 直接可用；FBX 需先转换。**

---

## 第三梯队：Alicia Solid（动漫经典款，许可证要单独注意）

| 模型 | 文件 | 大小 | 实测规格 |
|---|---|---|---|
| Alicia Solid (VRM 0.51) | `univrm/AliciaSolid_vrm-0.51.vrm` | 7.9 MB | 12 网格 / 62 关节 / 55 humanoid 骨，17 组表情，带弹簧骨 |

来源：UniVRM 官方仓库测试模型 `https://raw.githubusercontent.com/vrm-c/UniVRM/master/Tests/Models/Alicia_vrm-0.51/AliciaSolid_vrm-0.51.vrm`。

⚠️ **许可证纠正**：网上常说“Alicia 是 MIT”——那是 UniVRM **代码**的许可证。模型文件内嵌元数据实测为 `licenseName: Other`，指向 DWANGO 的 Alicia 使用条款（3d.nicovideo.jp/alicia/rule.html）。个人使用没问题；**商用/再分发前必须先看那份条款**，不能按 MIT 处理。

**AIRI：技术规格没问题（老牌 VRM 0.x 样板）。风格是 2013 年代的动漫建模，比 VRoid 样例老一档。**

---

## 第四梯队：Polygonal Mind 100 Avatars（低模，CC0）

经 ToxSam/open-source-avatars 注册表（GitHub）里的 Arweave 直链下载，内嵌元数据实测 CC0。先说清：**这是搞怪低模风**（大部分角色是香蕉、马桶纸之类），挑的是其中少数女性人类造型。

| 模型 | 文件 | 大小 | 实测规格 |
|---|---|---|---|
| Olivia (R1) | `toxsam-100avatars/r1_056_Olivia.vrm` | 1.7 MB | 52 humanoid 骨，但只有 6 组表情（口型+眨眼，R1 无情绪表情） |
| Jennifer (R1) | `toxsam-100avatars/r1_052_Jennifer.vrm` | 2.1 MB | 同上 |
| Witch (R1) | `toxsam-100avatars/r1_039_Witch.vrm` | 1.5 MB | 同上 |
| Strawberry Princess (R3) | `toxsam-100avatars/r3_291_StrawberryPrincess.vrm` | 2.5 MB | 52 humanoid 骨，17 组表情齐全 |
| Juanita (R3) | `toxsam-100avatars/r3_252_Juanita.vrm` | 6.1 MB | 17 组表情，但 humanoid 只映射了 30 骨（低于常规 52），用前要查骨骼 |

**AIRI：R3 两款技术上勉强可用、R1 表情太缺；且画风和目标形象差距大，只建议当占位/测试模型。网页小游戏类场景倒是合适。**

---

## 跳过的目标（及原因）

| 目标 | 结果 |
|---|---|
| Quaternius Universal Base Characters（CC0 女性基础人+模块服装） | **没下成**。官方只通过 itch.io 页面交互下载，没有直链文件 URL；找到的 GitHub 镜像（programasweights/avatar）只有 Superhero **Male** 的 GLB，没有女性版。需要用户在浏览器里去 itch.io 点一次下载（免费），或之后用浏览器任务代下 |
| madjin/vrm-samples 的 Avatar_Orion.vrm | 许可证不明，跳过 |
| 初音未来官方 VRM（BOOTH） | 需 BOOTH 渠道且为个人使用许可，不符合“可改可再分发”，跳过 |
| VRoid Hub 社区模型 | 需 pixiv 登录，按任务要求跳过 |
| Unity-chan | 自有许可证（UCL），非宽松开源，跳过 |
| Rocketbox 其余女性款（Female Adult 01–17、Medical/Fire/Police Female 等） | 仓库里都在，随时可按同法补下；本批先取 3 款代表验通管线 |

---

## GitHub Pages 预览站（已备好，未推送）

目录：`preview-site/`（`index.html` + `models.json`）。

- 功能：左侧列表（17 个可在浏览器看的模型，FBX 除外）点选加载、OrbitControls 旋转缩放、自动旋转开关、正面视角重置、线框开关、许可证/骨骼/表情信息面板。three.js + GLTFLoader 经 jsDelivr CDN import map 加载；VRM 走 @pixiv/three-vrm 插件（加载失败时自动降级为普通 GLB 显示，几何骨骼照常可见）。
- 本地验证：已用本地 HTTP 服务实测 index/models.json/模型文件均可正常读取（200）。WebGL 画面需在用户浏览器里最终确认。
- 模型文件**没有**复制进 preview-site：清单 `models.json` 用相对路径 `../<文件夹>/<文件>` 引用同级目录。部署时把 `preview-site/` 和各模型文件夹**保持同级结构**一起推到仓库即可。
- GitHub 限制核对：单文件上限 100 MB——本批最大 20.4 MB，**全部合规**；总量约 131 MB，远低于 Pages 约 1 GB 上限。**没有任何文件超限。**
- 推送前置条件（和之前一样）：GitHub App 不能在个人账号建仓库，需要**用户先在网页上建一个空仓库**，然后才能推。本地已就绪，建好仓库给名字即可推。

## 结论（给挑选的建议）

1. **先看 VRoid beta 三款**（Victoria Rubin、HairSample Female、Base Female）——和 Shino 同规格同画风，是唯一可能直接换掉/补充 Shino 的一批。
2. Rocketbox VRM 三款是“写实路线”的完整备选，规格甚至更适合口型驱动，但画风不同。
3. Alicia 当情怀/测试样板可以，别按 MIT 商用。
4. 100 Avatars 只当占位符，别抱期待。
5. Quaternius 女性基础人值得补——就差一次 itch.io 手动下载。
