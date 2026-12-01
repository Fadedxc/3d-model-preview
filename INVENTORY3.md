# Model Hunt 3 — 动漫成品 VRM 清单（batch 3）

日期：2026-12-02。范围：只要**动漫风、做好的成品女性 VRM**。用户对 batch2 的裁决：VRoid 动漫款可以，写实（Rocketbox）和低模卡通（100 Avatars）不行 — 本批没有再收任何写实/低模模型。

验证方法：每个文件都解析了 GLB/VRM JSON 头（humanoid 骨、表情组、弹簧骨、**内嵌 licenseName / 许可 URL 参数**，数字均为实测），并用 Blender Cycles 渲染了全身+脸部图确认是动漫女性造型（渲染图与模型同目录，`_full.png` / `_face.png`；注意 Cycles 会把 MToon 洗淡，预览站里颜色正常）。

**总量：11 个新模型，约 190.5 MB。全部 VRM 0.x/1.0、54 humanoid 骨、14–18 组表情、带弹簧骨。**

---

## ⚠️ 先说清：有 4 个不能推公开仓

VRoid Hub 模型的内嵌许可逐个不同。其中 4 个写着 **redistribution=disallow / allowRedistribution=false** — 本人使用、改色都允许，但**把文件推到公开 GitHub 仓 = 再分发，违反作者条款**。这 4 个只留在本地（下表 B 组），要预览只能本地打开或放私仓。A 组 7 个 redistribution=allow，可以正常推仓上 Pages。

---

## A 组：可推公开仓（redistribution 允许）

| 模型 | 文件 | 大小 | 规格（实测） | 许可（内嵌实测） | 风格 |
|---|---|---|---|---|---|
| **Sendagaya Shibu** ⭐ | `vroid-beta-samples-2/sendagaya-shibu.vrm` | 16.3 MB | 129 关节 / 54 骨 / 15 表情 / 16 弹簧组 | **CC0** | 动漫。黑 bob 头 + 制服裙，和 Shino 同族同规格的姐妹角色。**不是** batch2 的 Darkness Shibu（那件 20.4MB/149 关节，是另一个文件） |
| **Autumn** | `hf-ssg-vroidhub/autumn.vrm` | 15.8 MB | 137 关节 / 54 骨 / 14 表情 / 20 弹簧组 | VRoid Hub 许可：改/再分发/商用均可，**须署名 NorthrnPoakr** | 动漫。白短发少女，条纹毛衣+牛仔裤休闲款 |
| **Via Anastashia** | `hf-ssg-vroidhub/via-anastashia.vrm` | 16.5 MB | 147 关节 / 54 骨 / 14 表情 / 18 弹簧组 | VRoid Hub 许可：再分发可、须署名 Lenka Oriza；**禁止改作、禁止商用** | 动漫。银长发，红上衣黑裤。只能原样当形象用，不能改色 |
| **Seifuku FREE** | `hf-kimono-assets/seifuku-free.vrm` | 19.3 MB | 111 关节 / 54 骨 / 14 表情 / 9 弹簧组 | VRoid Hub 许可：改/再分发/商用均可，免署名（作者 白米） | 动漫。制服少女（原名制服） |
| **Sailor Mizuiro 2** | `hf-kimono-assets/sailor-mizuiro2.vrm` | 19.1 MB | 139 关节 / 54 骨 / 14 表情 / 11 弹簧组 | 同上（作者 白米） | 动漫。水色水手服少女（原名水色2） |
| **Frieren 0.1** | `r3f-vrm-starter/frieren.vrm` | 13.2 MB | 107 关节 / 54 骨 / 14 表情 / 8 弹簧组 | VRoid Hub 许可：改/再分发可，个人商用仅限非营利，免署名（作者 Chuchugi） | 动漫。精灵耳白双马尾+白裙。**是《葬送的芙莉莲》同人角色**，个人用没问题，别拿去做商业项目 |
| **Savi Halloween** ⚠️ | `hf-kimono-assets/savi-halloween.vrm` | 20.7 MB | 149 关节 / 54 骨 / **18 表情** / 10 弹簧组 | VRoid Hub 许可：改/再分发/商用均可，免署名（作者 siroihakumai） | 动漫，但**性别气质存疑**：短蓝发+长外套短裤+猫耳，渲染图偏中性/少年感。规格是全批最强之一，先在预览里看脸再决定 |

来源 URL：
- Sendagaya Shibu：`https://raw.githubusercontent.com/madjin/vrm-samples/master/vroid/beta/Sendagaya_Shibu.vrm`（VRoid beta 官方样例镜像）
- Autumn / VIA：HuggingFace 数据集 `ssg-owo/embodied_dataflywheel_assets`，`avatars/vroid_hub/5398250910116762322_Autumn.vrm` / `3932291301606100615_VIA.vrm` 的 resolve 直链
- Seifuku / Sailor / Savi：HuggingFace 数据集 `bxloc-dev/kimono-3d-assets`，原文件名为 `female_seifuku.vrm` / `female_sailor_blue.vrm` / `female_kimono.vrm`（该数据集只是搬运，许可以内嵌元数据为准，已逐个核对）
- Frieren：`https://raw.githubusercontent.com/wass08/r3f-vrm-starter/main/public/models/8087383217573817818.vrm`

**AIRI：A 组除 VIA（禁改作，只能原样用）和 Savi（先看脸）外，全部可直接用、可改色。**

## B 组：只能本地用（redistribution 禁止 — 不要推公开仓）

| 模型 | 文件 | 大小 | 规格 | 许可要点 | 风格 |
|---|---|---|---|---|---|
| **Purple Twintail JK** | `r3f-vrm-starter/purple-twintail-jk.vrm` | 14.9 MB | 118 关节 / 54 骨 / 14 表情 / 12 弹簧组 | 改作可、**再分发禁**、须署名 水銀メイド | 动漫。紫双马尾水手服 JK 妹（原名 FREE MODEL 快活系紫ツインテールツインズJK妹） |
| **Honors JK** | `hf-kimono-assets/honors-jk.vrm` | 15.8 MB | 184 关节 / 54 骨 / 14 表情 / **21 弹簧组** | 改作可、**再分发禁**、须署名 水銀メイド | 动漫。黑发齐刘海优等生 JK（原名 黒髪ぱっつん優等生JK），弹簧骨全批最丰富 |
| **Haishin-chan** | `hf-kimono-assets/haishin-chan.vrm` | 21.3 MB | 155 关节 / 54 骨 / 14 表情 / 12 弹簧组 | 改作可、**再分发禁**、免署名（作者 Rurune） | 动漫。粉双马尾猫耳主播娘，红女仆风裙+过膝袜 |
| **Lapan for cluster** | `r3f-vrm-starter/lapan-for-cluster.vrm` | 17.8 MB | 213 关节 / 54 骨 / **18 表情** / VRMC 弹簧骨 | **VRM 1.0**，VRM Public License 1.0：改作可、商用可、免署名，但 **allowRedistribution=false**（作者 Haiiro no neko） | 动漫。银粉长发猫耳娘+尾巴，本批唯一的 VRM 1.0 |

来源：Purple Twintail / Lapan 为 `wass08/r3f-vrm-starter` 的 `public/models/262410318834873893.vrm` / `3636451243928341470.vrm`；Honors / Haishin 为 `bxloc-dev/kimono-3d-assets` 的 `female_honors.vrm` / `female_streamer.vrm`。

**AIRI：本地个人用全部没问题（形象使用+改作都允许），只是文件本身不能公开再分发。**

---

## 试过但没收的（及原因）

| 目标 | 结果 |
|---|---|
| YingNi（HF ssg 数据集第三件） | 许可很宽松，但实测 **0 表情组 / 0 弹簧骨**，达不到 AIRI 门槛，弃 |
| Sakurada Fumiriya（madjin VRoid beta，CC0） | 渲染确认是**男款**（制服背心+长裤、短发少年），弃。顺带确认 r3f 入门仓里那件无名模型（3859814441197244330）也是同类男款制服，一并弃 |
| Avatar_Orion（madjin） | batch2 已因许可不明跳过；这次直链下载到的不是有效 glTF（疑似 LFS/占位），维持跳过 |
| VRM1 Constraint Twist Sample（pixiv 官方 VRM 1.0 样例） | 三处都没取到：pixiv/three-vrm 仓库树里没有任何.vrm 文件、zz85/midiviz 的引用路径已 404、vrm-specification 猜测路径 404。未收 |
| madjin/vrm-samples 其余文件 | 全量清单核过：剩下的只有 HairSample_Male / masc_vroid（男）、AvatarSample/Seed-san/Shino/Darkness 等已拥有、以及 cryptovoxels/meebit（非动漫女性），无新货 |
| aituber-kit 内置模型 | 只有 AvatarSample_A/B/C，已拥有 |
| Mitsua 数据集提到的 AvatarSample-D/E/F/G | 只在图片数据集里出现（CC0 名单），没找到 VRM 文件本身的免登录直链，未收 |
| UniVRM VRM_Samples | 只有 Alicia（已拥有） |

---

## 部署说明（给推仓时用）

现有仓克隆在 `~/workspace/model-hunt-2/github-clone/`（仓：Fadedxc/3d-model-preview，预览站在 `preview-site/`，清单 `preview-site/models.json` 用 `../<文件夹>/<文件>` 相对路径）。

**要加进仓的只有 A 组 7 个文件**，按本地同名文件夹放进克隆根目录：
- 新文件夹：`vroid-beta-samples-2/`（只放 sendagaya-shibu.vrm）、`hf-ssg-vroidhub/`（autumn.vrm、via-anastashia.vrm）、`hf-kimono-assets/`（只放 savi-halloween.vrm、seifuku-free.vrm、sailor-mizuiro2.vrm）、`r3f-vrm-starter/`（只放 frieren.vrm）
- 渲染 PNG 不要推（只是本地核查用）。

**清单合并**：`~/workspace/model-hunt-3/preview-update/models3.json` 是 batch3 的完整条目（11 条，字段与 models.json 对齐）。推仓时把其中 **A 组 7 条** append 到 `preview-site/models.json` 的 `models` 数组，`total_mb` 相应增加；B 组 4 条不要进公开仓的清单（条目里 `repo_push` 字段已逐个标明）。

**总量核对**：A 组 7 个共约 121 MB，最大单文件 20.7 MB < GitHub 100 MB 上限；加上 batch2 的 131 MB 后全仓约 252 MB，仍远低于 Pages 约 1 GB 上限。

本地预览 B 组的方法：把 B 组文件夹同样拷进克隆目录、条目临时并入本地 models.json 即可看，但**不要 commit/push 这部分**；或者单独建私仓预览。

## 结论（挑选建议）

1. **Sendagaya Shibu 最稳** — CC0、与 Shino 同族同规格、制服裙黑 bob，是 Shino 的天然姐妹款/替换款。
2. **白米的两件（制服、水色水手服）** 条款最干净（免署名、全允许），画风也是标准 VRoid 动漫脸。
3. **Autumn** 是唯一休闲装（毛衣牛仔裤），想要非制服造型就看它，记得署名。
4. B 组四件质量都不差（Honors 的弹簧骨、Lapan 的 VRM 1.0+18 表情尤其好），可惜只能本地用 — 如果用户特别喜欢某件，本地进 AIRI 完全合法，只是不能挂公开预览站。
