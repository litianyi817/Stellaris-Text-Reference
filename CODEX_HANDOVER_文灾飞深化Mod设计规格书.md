# 《群星》文灾飞（寰宇创世）深化 Mod — Codex 开发交接规格书

> **Mod 正式定名**：**`寰宇新律`** / ***`Cosmogenesis: New Axioms`***（启动器建议显示名：`寰宇新律 | Cosmogenesis: New Axioms`；工程目录/包名建议：`cosmogenesis_new_axioms`）  
> **用途**：面向 **Codex** 的正式开发交接文档（设计、数值、ID/Key、前置、本地化文本、引擎边界与防冲突规则）。  
> **配套讨论文档**：[群星文灾飞深化Mod设计讨论总结.md](file:///f:/UnionAgentWorkspace/Antigravity%20Default/%E7%BE%A4%E6%98%9F%E6%96%87%E7%81%BE%E9%A3%9E%E6%B7%B1%E5%8C%96Mod%E8%AE%BE%E8%AE%A1%E8%AE%A8%E8%AE%BA%E6%80%BB%E7%BB%93.md)（仅用于人与 Agent 讨论进度）。  
> **目标游戏版本**：Stellaris **`Corona Borealis v4.6.2 (9281)`**（`supported_version="v4.6.*"`，游戏目录 `F:\SteamLibrary\steamapps\common\Stellaris`）  
> **目标工程定位**：**独立新模组**（架构与兼容性上参考 `F:\UnionAgentWorkspace\Stellar Dev` 的 `Transdimensional Era 1.2.0` 融合思路；**不沿用**旧 `cosmogenesis_qol_46` 的 5 座超模凝炼机建筑：`stasis_matrix` / `harmonic_regulator` / `hypercompute_matrix` / `imperial_coordinator` / `dimensional_vault`）。  
> **重要工程约束**：
> - **禁止**直接手改 `transdimensional_era/` 生成目录，一切改动应走 `fusion/` 构建器源码并重建打包（若另起独立测试分支，同样遵循此架构）。
> - **禁止**破坏 `F:\UnionAgentWorkspace\Antigravity Default\cosmogenesis_qol_46` 旧工程（仅作历史参考）。
> - **编码规范**：所有本地化 `.yml` 文件必须为 **`UTF-8 with BOM`**；`localisation/simp_chinese/` 与 `localisation/english/` 键名需 100% 一一对应。
> - **前置合并前提**：用户后续将融合并停用 `Vanilla Research Helper`（`香草科研助手`），因此**不再需要规避 `common/technology/00_machine_age_tech.txt`**；但仍优先使用独立增量文件或单对象 LIOS 覆写以保持清晰可维护。

> **文风与命名规范**（供 Codex 补全英文与细节文案时遵守）：
> - 舰船/失落系命名：`[2字抽象/数学概念]+[2字舰种]+舰`（`密语护航舰 → 神秘战巡舰 → 迭代泰坦舰 → 悖论泰坦舰 → 递归泰坦舰 → 公理枢机舰`）；避开原版重名（`无畏 / 主宰 / 方舟 / 泰坦`）。
> - 常规科技命名：简洁硬核军工/物理风（如 `谐波相位护盾`、`简并态复合装甲`）；新拟文本**尽量避免“相位”“超维”等滥用词**、**避免“创世”“寂灭”等中二词**、**避免“复刻—精铸”式偷懒统一前缀**。
> - `desc` 描述：凝练流畅的书面硬科幻体（冷峻精密、写出工程代价或物理原理，零口语、零公文连接词堆砌、禁用“无敌/超强”促销腔）；知管对话保持“古板老教授遇天才同行”的学术兴奋感。
> - 术语严格对齐官方简中：`advanced_logic` = **`超然逻辑`**、`ap_galactic_contender` = **`逐鹿星河`**、`opinion_fallen_wannabe` = **`多事的年轻种族`**。
> - **协作与设计偏好约束（务必遵守）**：
>   - **沟通原则**：与用户对话时**只说中文游戏名、数值、效果与文本，不丢内部 Key / 标签**；**写入本交接文档时务必写全精确 ID 与变量**；每次提交新设计时**同步给出对应文本与描述**。
>   - **机制偏好**：尽量少用国家修正/法令凑数，优先走 **「局势 + 逐件独立事件框 + 实体科技/舰船/建筑/配件」**；**除灵能外所有高级科技（含文灾飞 3 阶暗物质与龙鳞甲）严格依赖前一级**；辅助槽位（A 槽）稀缺，优先做单格复合迭代而非堆多件分散辅件；**不撞本地「奇观拓展」Mod、不大改星海共同体或三大原版天灾复杂事件链**。
>   - **工作流提醒**：新设计须先经用户在对话中过目确认后再写入本文档。

---

## 模块封稿状态表

| 模块 | 状态 | Codex 可执行程度 |
| :--- | :--- | :--- |
| **Phase 1：泰坦扩容、迭代泰坦舰、悖论泰坦下放、递归泰坦舰** | **✅ 已封稿** | 可直接按本文第一节完整实现（含全部文本） |
| **Phase 2：《武力正名》四大堕落专属宣战借口与 Buff/Debuff** | **✅ 已封稿** | 可直接按本文第二节完整实现（含全部文本；亲外/排外战败短文案已附补全稿） |
| **Phase 3：唯物堕落“知识管理员” × 文灾飞联动** | **✅ 全三阶段封稿** | 入口、`crisis.7285`/`crisis.7120`、F10 专线、档案库交换、科研点交易、5 年寄件、8 个日常通讯事件，以及 `3.7` 视界刺针双线结局收官与档案馆备份彩蛋均已定稿 |
| **Phase 4A：突触凝炼机线（自动迁移建筑 + 原版 8 建筑 2 阶强化）** | **✅ 已封稿** | 见本文第四节（含完整文本、`AMUTC` 失效修复规格；明确下掉旧 5 座超模建筑） |
| **Phase 4B：常规线高级科技补完（33 颗：双层 12 + 单层 13 + 水晶/小众 5 + A 槽 3）** | **✅ 已封稿** | 见本文 4.4 节（已补 `tech_swarmer_missiles_3`；已核 `tech_disruptors_3` / `tech_pd_tracking_3` 精确 Key） |
| **Phase 4C：突触中继站 T1–T3 / 古老公理 / 终局双轨与融合升级** | **✅ 已封稿** | 见本文 4.5 节（中继站 3 + 公理 3 + 暗物质盾修复与前置链 + 逐槽互斥平替 7 + `灵能逆向通解` 1 + L3 融合 9；废弃旧初稿 3 颗） |
| **Phase 4D · 切片 1：暗物质工程区 + A/B/C 暗物质生产与转化闭环** | **✅ 已封稿** | 见本文 4.6 节（专属专精 + 黑洞模块 T1–T3 + 奇点冷凝器 T1–T3 + C1/C2/C3 固定转化与 `超维异质制造机`） |
| **Phase 4D · 切片 2：基础资源型堕落建筑平替（T1+T2 共 10 颗）** | **✅ 已封稿** | 见本文 4.7 节（5 大基础资源型双阶平替，真实岗位 `400/500`，严格前置 `平替1+原版2`） |
| **Phase 4D · 切片 3A：核心功能型堕落建筑平替（T1+T2 共 8 颗）** | **✅ 已封稿** | 见本文 4.8 节（科研/组装/医疗孵化/行政双阶平替） |
| **Phase 4D · 切片 3B：次要功能型堕落建筑平替（T1+T2 共 8 颗）** | **✅ 已封稿** | 见本文 4.9 节（堡垒/市场/娱乐/治安双阶平替；至此 **Phase 4D 全部封稿**） |
| **Phase 4E · 切片 1：旗舰主炮文灾升级（T/X 槽双阶 8 颗）** | **✅ 已封稿** | 见本文 4.10 节（稳步提升 `1.32× → 1.48×`，穿透 `1.24× → 1.33×`，不改射程冷却） |
| **Phase 4E · 切片 2：远距炮阵与导弹鱼雷文灾升级（双阶 8 颗）** | **✅ 已封稿** | 见本文 4.11 节（动能炮阵/实体鱼雷/普通导弹/蜂群导弹） |
| **Phase 4E · 切片 3：常规炮塔与点防御文灾升级（双阶 8 颗）** | **✅ 已封稿** | 见本文 4.12 节（激光/磁轨/等离子/点防御；至此 **Phase 4E 全部封稿**，机关炮/高射炮维持 4B 现状） |
| **扩展模块 A：远古科技深化《古物工艺复现》（`考古工程师` 专属局势）** | **✅ 已封稿** | 见本文 4.13 节（逐件事件发 11 对一阶/二阶实体科技 + `古制雷击舰`/`遗构巡洋舰` 2 艘科技舰船，零国家修正凑数，不动先驱者） |
| **扩展模块 B：太空生物平衡与《异种机工整合》（`驯养` 局势链）** | **✅ 已封稿** | 见本文 4.14 节（纯太空生物温和削弱 + 单一 A 槽五阶迭代配件 `活体机工核心 I–V`，逐节点事件发放实体科技） |
| **Phase 5 · 支柱一：危机 5 段《终末公理》局势 + `公理枢机舰` + 四柱终极建筑** | **✅ 已封稿** | 见本文 4.15 节（无上限新旗舰、`Q` 槽溅射主炮、`重子奇点炉`/`常数锚定塔`/`丰饶矩阵塔`/`枢机总署` 各 3 步科技链、`480d` 建时、`彼岸锚点工程`） |
| **Phase 5 · 支柱二：`视界刺针号` 双线分歧 + 「彼岸远征」3 套大剧本** | **✅ 已封稿** | 见本文 4.17 节（单黑洞兜底 + 3 等概率频段 + 知管同行/守夜 + 常驻专线 + 《拟态入侵》《镜面回响》《异律潮汐》） |
| **Phase 5 · 支柱三：终极专属遗珍《彼岸回声匣》** | **✅ 已封稿** | 见本文 4.18 节（完成《终末公理》与锚点建联授予；至此 **Phase 5 危机 5 级全部封稿**） |
| **扩展模块 C：古法科研全线平衡加强（基础→专科→研究院→失落研究院）** | **✅ 已封稿** | 见本文 4.16 节（不砍凝炼机，全线抬升岗位/岗效与三科 `超然逻辑`） |
| **Phase 6：堕落帝国复苏与发展（底层防崩 + 颓废下调 + 三阶自主复苏 + 紧急征调）** | **✅ 已封稿** | 见本文 4.19 节（零新增国家类型、沉睡不扩张不殖民、不硬塞战时高额光环、与 `Stellar AI` 完全解耦，舍弃旧草稿“古老船坞”） |
| **Phase 7：《管理型人工智能试点》（原《文明级算法协定》重做）** | **✅ 已封稿** | 见本文 4.20 节（纯前中期：9 家机构 + 2 点投入 + 26 年长局势 + 每家 1 颗 T2 科技/1 座帝国唯一建筑/1 个定制常驻修正 + 10 篇全事件；剥离旧 5 座超模凝炼机） |
| **Phase 8：后期天灾合作《古今联防与天灾解析》（去赛塔纳版）** | **✅ 已封稿** | 见本文 4.21 节（屏蔽赛塔娜刷新 + 已正名堕落协同 + 三大经典天灾解析局势 + 单格迭代核心 + 星堡光环站；给建议不写死实现细节） |

---

## 零、v4.6.2 原版实测基准（开发前必读）

### 0.1 原版泰坦上限（`common/country_limits/ship_of_size_limits/00_ship_of_size_limits.txt`）
```text
capacity = min(max, base + naval_cap_fraction * current_naval_cap)
titan_ships_limit:
  ship_types = { titan, cosmo_crisis_titan, bio_titan, cosmo_crisis_stinger }
  base = 80                  # = 1 艘（80 / 80）
  max = 1600                 # = 20 艘（1600 / 80）
  naval_cap_fraction = 0.10  # = 每 800 海军容量 +1 艘
```
- 4.3/4.6 舰船体积改版后：`battleship` 与 `cosmo_crisis_battlecruiser` 为 `size_multiplier = 40` / `fleet_slot_size = 4`；`titan` 与 `cosmo_crisis_titan` 为 `size_multiplier = 80` / `fleet_slot_size = 8`。
- `cosmo_crisis.txt` 源码实际武器槽位（官方注释有误标，**以实装为准**）：
  - `cosmo_crisis_battlecruiser`：双构型 `2H+2X+2L+4M` / `2H+2X+4G+4M`（**双 X**，并非注释写的 1X）
  - `cosmo_crisis_titan`：**`2T+8L+4M+4H`**（**双 T**，并非注释写的 1T）、`20L + 4A`、`40,000 HP`

### 0.2 原版科技成本变量（`00_scripted_variables.txt`）
- `@tier4cost3 = 12000`
- `@tier5cost1 = 16000`（如 `tech_titans`、`tech_cosmogenesis_world`）
- `@tier5cost2 = 20000`（如 `tech_titan_hull_1`、`tech_psi_jump_drive_1`）
- `@tier5cost3 = 24000`（如 `tech_juggernaut`、`tech_colossus`、`tech_existential_campaigns`、`tech_mega_engineering`）
- 凝炼机插件：`30000`
- `@fallentechcost = 70000`（全部 `tech_fe_*` 建筑、暗物质三件套、密语/神秘/悖论三船）
- `tech_cosmogenesis_crisis_1~4`：`10000 / 50000 / 100000 / 200000`

### 0.3 原版关键事件与修正 ID
- `events/machine_age_crisis_events.txt`：
  - `crisis.7120`（升危机 5 段 → 全沉睡堕落 `declare_war` `wg_end_threat`）
  - `crisis.7285`（危机 4 段知管通牒 → 拒绝时 `wg_end_threat`）
  - `opinion_fallen_wannabe`（`-10`/次 叠加，“多事的年轻种族”）
  - `opinion_fallen_wannabe_materialist`（`-20`/次 叠加）
- `common/opinion_modifiers/00_opinion_modifiers.txt` & `00_opinion_modifiers_nemesis.txt`：
  - `opinion_cosmogenesis_thesis`（`-75`/次 叠加）
  - `triggered_opinion_cosmogenesis_crisis_empire`（2/3/4/5 级依次扣 **`-30 / -70 / -120 / -200`**）
- `common/static_modifiers/01_static_modifiers.txt`：
  - `humiliated`（10 年：影响 `-33%`、外交权重 `-25%`、幸福 `-10%`）
  - `humiliated_cosmogenesis`（10 年：影响 `-10%`、外交权重 `-10%`、幸福 `-10%`、全科研 `-50%`）
- `common/scripted_effects/fallen_empire_scripted_effects.txt`：`fallen_empire_humiliate_effect`
- `common/ascension_perks/00_ascension_perks.txt`：`ap_galactic_contender`（**逐鹿星河**）
- `common/technology/00_soc_tech.txt`：`tech_existential_campaigns`（**存亡运动**，society / military_theory / T5 / 24,000 / 稀有危险 / 前置 `tech_galactic_campaigns`）
- `common/relics/relics.txt`：`r_severed_head`（**扎克兰的头颅**）
- `common/personalities/01_fallen_empire_personalities.txt`：
  - 纳入 8 种：`fallen_empire_materialist`、`awakened_fallen_empire_materialist`、`fallen_empire_spiritualist`、`awakened_fallen_empire_spiritualist`、`fallen_empire_xenophile`、`awakened_fallen_empire_xenophile`、`fallen_empire_xenophobe`、`awakened_fallen_empire_xenophobe`
  - 排除：`fallen_empire_machine` / `awakened_fallen_empire_machine`、`fallen_empire_hive_mind` / `awakened_fallen_empire_hive_mind_{war,growth,control}`

---

## 一、Phase 1 详细规格（✅ 已封稿）

### 1.1 解锁拓扑
1. **迭代泰坦舰（`iterative_titan`）**：`has_ascension_perk = ap_cosmogenesis` + `has_technology = tech_titans` → 解锁 `A0`（默认战列级 3 区段）→ 并行 `A1` / `A2-1` / `A2-2` / `A3-1` / `A3-2` / `A3-3`。
2. **正统悖论泰坦舰（`cosmo_crisis_titan`）与人造龙鳞甲（`tech_dragon_armor`）下放至危机 3 级**：
   - 修改 `common/scripted_effects/02_machine_age_effects.txt` 中的 `add_cosmogenesis_level_4_perks`，**移除**直接发放的 `tech_cosmogenesis_FE_titan` 与 **`tech_dragon_armor`**。
   - 在 `add_cosmogenesis_level_3_perks` 中追加 `add_research_option = tech_dragon_armor`（与 `暗物质偏导护盾` 同级！）。
   - 在危机 3 级研究完成 `tech_cosmogenesis_battlecruiser`（神秘战巡舰，`70,000`）后，开放前置链：`tech_cosmo_titan_pre_power`（`40k`）→ `tech_cosmo_titan_pre_frame`（`45k`）→ `tech_cosmogenesis_FE_titan`（`70k`，属性与上限池不变）。
3. **递归泰坦舰（`cosmo_recursive_titan`）**：`crisis_cosmogenesis_level_4` + `tech_cosmogenesis_FE_titan` → `tech_cosmo_recursive_assembly`（`40k`）→ `tech_cosmo_recursive_keel`（`45k`）→ `tech_cosmogenesis_recursive_titan`（`70k`，默认同尺寸双 T 舰首）→ `tech_cosmo_recursive_bow_compact`（`35k`，紧凑双 T 舰首）+ *(可选)* `tech_cosmo_recursive_carrier`（`35k`，航母中段）。

---

### 1.2 新船 A：`iterative_titan`（迭代泰坦舰 / Iterative Titan）

#### 船体参数（`common/ship_sizes/`）
| 参数 | 值 | 说明 |
| :--- | :--- | :--- |
| `max_hitpoints` | `14000` | 原版泰坦 `20000` 的 70% |
| `size_multiplier` | `60` | 4.6 海军容量占用 |
| `fleet_slot_size` | `6` | 指挥点占用 |
| `modifier` | `ship_evasion_add = 5` | 无光环、无自带回复 |
| `max_speed` / `acceleration` / `rotation_speed` | `@speed_slow` (100) / `0.2` / `0.15` | 对齐泰坦 |
| `base_buildtime` | `1080` | 若接入 QoL `-30%` 逻辑则约为 `756` |
| `combat_disengage_chance` | `1.25` | 对齐泰坦/战列 |
| `upkeep` | `energy = 12.0`、`alloys = 6.0`、`logistics = { trade = 12 }` | 严格按 `60/80` 线性缩放 |
| `construction_type` | `starbase_shipyard` | 复用 `titan_potential_construction` / `titan_possible_construction` 或允许高级船坞 |
| 模型 / 缩放 | 复用原版泰坦模型，`scale = 0.85` | 检查 `locator` 对齐情况 |
| **数量上限** | **无硬上限** | **不要**加入 `titan_ships_limit` |
| `ai_ship_data` | `fraction = 0`（或极低权重） | 避免普通 AI 畸形爆铺（`potential_country` 已限 `ap_cosmogenesis`） |

#### 区段模板（`common/section_templates/`，`section_slots = { bow, mid, stern }`）
> `ship_section_template` 原生支持 `prerequisites = { "tech_xxx" }`；空壳目标总造价：初始默认态约 **`3,200` 合金**，主干完全体 **`3,800` 合金**。

| 区段 Key | 槽位 | `prerequisites` | 武器槽 | 通用 / A 槽 | 段造价（合金） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ITERATIVE_TITAN_BOW_BASE` | `bow` | `tech_iterative_titan` | `1X` | `2L` | `1,000` |
| `ITERATIVE_TITAN_MID_BASE` | `mid` | `tech_iterative_titan` | `3L`（或 `2L+2M`） | `3L` | `1,200` |
| `ITERATIVE_TITAN_STERN_BASE` | `stern` | `tech_iterative_titan` | `1L`（或 `2M`） | `1L + 1A` | `1,000` |
| `ITERATIVE_TITAN_BOW_T` | `bow` | `tech_iterative_titan_bow_t` | **`1T`** | `3L` | `1,400` |
| `ITERATIVE_TITAN_MID_HEAVY` | `mid` | `tech_iterative_titan_mid_heavy` | **`4L`** | `4L` | `1,500` |
| `ITERATIVE_TITAN_STERN_ADV` | `stern` | `tech_iterative_titan_stern_adv` | `1L` | `2L + 2A` | `900` |
| `ITERATIVE_TITAN_BOW_CARRIER` | `bow` | `tech_iterative_titan_carrier` | `1H + 2M` | `3L` | `1,300` |
| `ITERATIVE_TITAN_MID_CARRIER` | `mid` | `tech_iterative_titan_carrier` | `2H + 2P` | `4L` | `1,500` |
| `ITERATIVE_TITAN_BOW_TORP_X` | `bow` | `tech_iterative_titan_torpedo` | `2X` | `2L` | `1,300` |
| `ITERATIVE_TITAN_MID_TORPEDO` | `mid` | `tech_iterative_titan_torpedo` | `4G` | `4L` | `1,500` |
| `ITERATIVE_TITAN_MID_BROADSIDE` | `mid` | `tech_iterative_titan_broadside` | `2L + 4M` | `4L` | `1,400` |
| `ITERATIVE_TITAN_STERN_BROADSIDE` | `stern` | `tech_iterative_titan_broadside` | `1L + 2M` | `2L + 2A` | `1,000` |

*(注：若要总计严格 `3,800`，船体基础合金设为 `0`，主干 `1400 + 1500 + 900 = 3800`，默认态 `1000 + 1200 + 1000 = 3200`，与原版 `titan` / `battleship` 全靠段价计费完全一致！)*

---

### 1.3 新船 B：`cosmo_recursive_titan`（递归泰坦舰 / Recursive Titan）

#### 船体参数（`common/ship_sizes/`）
| 参数 | 值 | 说明 |
| :--- | :--- | :--- |
| `max_hitpoints` | `30000` | 正统悖论泰坦 `40000` 的 75% |
| `size_multiplier` | `80` | 海军容量占用（与正统同尺寸） |
| `fleet_slot_size` | `8` | 指挥点占用 |
| `modifier` | `ship_evasion_add = 2`、`ship_hull_regen_add_perc = 0.1`、`ship_armor_regen_add_perc = 0.1` | 沿用文灾飞舰体回复特征 |
| `max_speed` / `acceleration` / `rotation_speed` | `@speed_slow` (100) / `0.15` / `0.1` | 对齐悖论泰坦 |
| `base_buildtime` | `1200` | 若接入 QoL `-30%` 逻辑约为 `840` |
| `combat_disengage_chance` | `0.5` | 对齐悖论泰坦 |
| `cost` | `alloys = 7000` | 船体基础合金（不含区段） |
| `upkeep` | `energy = 16.0`、`alloys = 8.0` | 文灾飞系无贸易后勤 |
| 模型 / 挂点 | `bow` 挂 `cosmo_crisis_titan_entity`（`scale = 0.85`）；`mid`/`stern` 挂空实体/`root` | **防整体模型穿模！** |
| **光环 / 硬上限** | **无光环 / 无硬上限** | **不要**加入 `titan_ships_limit` |
| `potential_country` | `NOT = { has_country_flag = cosmogenesis_aborted }`、`country_uses_bio_ships = no` | 对齐原版 |

#### 区段模板（顺序：同尺寸 → 紧凑双 T，耐久靠 `L`/`A` 槽取舍）
| 区段 Key | 槽位 | `prerequisites` | 武器槽 | 通用 / A 槽 | 段造价（合金） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `RECURSIVE_TITAN_BOW_STANDARD` | `bow` | `tech_cosmogenesis_recursive_titan` | **`2T + 2H`** | **`6L + 1A`** | `4,000` |
| `RECURSIVE_TITAN_BOW_COMPACT` | `bow` | `tech_cosmo_recursive_bow_compact` | **`2T + 2X`** | **`2L + 0A`** | `2,500` |
| `RECURSIVE_TITAN_MID_HEAVY` | `mid` | `tech_cosmogenesis_recursive_titan` | `4L + 2M` | `8L + 0A` | `3,500` |
| `RECURSIVE_TITAN_MID_CARRIER` | `mid` | `tech_cosmo_recursive_carrier` | `2L + 4H` | `8L + 0A` | `3,500` |
| `RECURSIVE_TITAN_STERN_BASE` | `stern` | `tech_cosmogenesis_recursive_titan` | `2L` | `2L + 2A` | `1,500` |

- 默认同尺寸整船：`2T+6L+2M+2H` ｜ `16L+3A` ｜ 空壳 **`16,000` 合金**（`0.53 合金/HP`）
- 后置紧凑双 T 整船：`2T+2X+6L+2M` ｜ `12L+2A` ｜ 空壳 **`14,500` 合金**（`0.48 合金/HP`）

---

### 1.4 Phase 1 全部新增科技表与双语本地化文本

#### 科技参数表
| Key | 学科 / 子类 / 档位 | 点数 | 前置条件 | 额外修正 / 解锁 |
| :--- | :--- | :--- | :--- | :--- |
| `tech_iterative_titan` | `engineering / voidcraft / tier 5` | `20000` | `ap_cosmogenesis` + `tech_titans` | 解锁 `iterative_titan` 与 3 个默认区段 |
| `tech_iterative_titan_bow_t` | `engineering / voidcraft / tier 5` | `24000` | `tech_iterative_titan` | 解锁 `ITERATIVE_TITAN_BOW_T` |
| `tech_iterative_titan_mid_heavy` | `engineering / voidcraft / tier 5` | `16000` | `tech_iterative_titan` | 解锁 `ITERATIVE_TITAN_MID_HEAVY` |
| `tech_iterative_titan_stern_adv` | `engineering / voidcraft / tier 5` | `12000` | `tech_iterative_titan` | 解锁 `ITERATIVE_TITAN_STERN_ADV` |
| `tech_iterative_titan_carrier` | `engineering / voidcraft / tier 5` | `16000` | `tech_iterative_titan` | 解锁航母舰首/中段 |
| `tech_iterative_titan_torpedo` | `engineering / voidcraft / tier 5` | `16000` | `tech_iterative_titan` | 解锁重雷中段/`2X` 舰首 |
| `tech_iterative_titan_broadside` | `engineering / voidcraft / tier 5` | `16000` | `tech_iterative_titan` | 解锁副炮均衡中段/舰尾 |
| `tech_cosmo_titan_pre_power` | `physics / particles / tier 5` | `40000` | `tech_cosmogenesis_battlecruiser` | `weapon_type_energy_weapon_damage_mult = 0.05` + `ship_shield_mult = 0.05`（或限战巡/泰坦） |
| `tech_cosmo_titan_pre_frame` | `engineering / voidcraft / tier 5` | `45000` | `tech_cosmogenesis_battlecruiser` + `tech_cosmo_titan_pre_power` | `ship_hull_mult = 0.05`；解锁 `tech_cosmogenesis_FE_titan` 选项 |
| `tech_cosmo_recursive_assembly` | `engineering / voidcraft / tier 5` | `40000` | `crisis_cosmogenesis_level_4` + `tech_cosmogenesis_FE_titan` | `starbase_shipyard_build_speed_mult = 0.10`（或主力舰建速 `+10%`） |
| `tech_cosmo_recursive_keel` | `engineering / materials / tier 5` | `45000` | `tech_cosmo_recursive_assembly` | `ship_cost_mult = -0.05`；解锁 `tech_cosmogenesis_recursive_titan` 选项 |
| `tech_cosmogenesis_recursive_titan` | `engineering / voidcraft / tier 5` | `70000` | `tech_cosmo_recursive_keel` | 解锁 `cosmo_recursive_titan` 与默认同尺寸区段 |
| `tech_cosmo_recursive_bow_compact` | `engineering / voidcraft / tier 5` | `35000` | `tech_cosmogenesis_recursive_titan` | 解锁 `RECURSIVE_TITAN_BOW_COMPACT` |
| `tech_cosmo_recursive_carrier` | `engineering / voidcraft / tier 5` | `35000` | `tech_cosmogenesis_recursive_titan` | *(可选)* 解锁 `RECURSIVE_TITAN_MID_CARRIER` |

#### 本地化文本（简中定稿 + 英文参考）
```yaml
# 舰船名
iterative_titan: "迭代泰坦舰"
iterative_titan_plural: "迭代泰坦舰"
cosmo_recursive_titan: "递归泰坦舰"
cosmo_recursive_titan_plural: "递归泰坦舰"

# 新船 A 科技
tech_iterative_titan: "迭代泰坦舰"
tech_iterative_titan_desc: "常规战列舰的标准化龙骨早已触及经典力学的效率极限，而泰坦级旗舰又因高昂的统筹开销难以规模部署。通过引入初等高维拓扑校验，我们得以在缩减规模的舰体内稳定维持主力舰级框架，并留出持续迭代的模块余量。"
tech_iterative_titan_bow_t: "轻量化聚能舰首"
tech_iterative_titan_bow_t_desc: "将原本仅能由全尺寸泰坦承载的轴向主炮管线压缩至迭代泰坦舰首。虽然代价是舍弃舰队级光环发生阵列，但单舰在超远交战距离上的破甲威慑力已与正统泰坦别无二致。"
tech_iterative_titan_mid_heavy: "应力分散重炮中段"
tech_iterative_titan_mid_heavy_desc: "重新规划后的主龙骨能够将高能齐射产生的反作用力均匀导向整块舰体外壳，使这座紧凑型浮动堡垒足以并联起密集的重型炮塔集群。"
tech_iterative_titan_stern_adv: "冗余统筹舰尾"
tech_iterative_titan_stern_adv_desc: "通过在轮机与推进舱段之间嵌入次级算力节点，舰尾如今可以在不拖慢亚光速机动性的前提下，为更多特种辅助设备提供稳定的能量分配。"
tech_iterative_titan_carrier: "超宽域甲板阵列"
tech_iterative_titan_carrier_desc: "拆除部分厚重的炮塔导轨后，宽阔的内部舱段被改建为全自动舰载机整备母坞，辅以密集的点防御阵列，为缺乏护航的小型编队撑起稳固的防空穹顶。"
tech_iterative_titan_torpedo: "复合发射井模块化"
tech_iterative_titan_torpedo_desc: "并非所有敌人都会礼貌地停留在泰坦主炮的理想射程内。这套高压弹射架构专为贴脸齐射而生，能将成吨的鱼雷瞬间倾泻进巨型目标的护盾薄弱处。"
tech_iterative_titan_broadside: "全向火控耦合"
tech_iterative_titan_broadside_desc: "放弃单一轴向的极致毁伤，转而让数十门中型炮塔接入同一套预测性火控网络。无论来袭者是护卫舰蜂群还是巡洋舰纵队，都会在接近途中被精密编织的火力网逐一拆解。"

# 3 阶悖论泰坦下放前置
tech_cosmo_titan_pre_power: "奇点谐振供能"
tech_cosmo_titan_pre_power_desc: "神秘战巡舰的双轴向主炮已经将现行暗物质反应堆推向了热力学边缘。要想同时驱动两门泰坦级主炮与高维光环发生器，我们必须让反应堆在受控的临界谐振状态下持续运转。"
tech_cosmo_titan_pre_frame: "悖论应力框架"
tech_cosmo_titan_pre_frame_desc: "在如此庞大的尺度下，常规材料会在局域时空曲率的撕扯下自行解体。唯有借助自洽的悖论几何构架，才能让超越现世理解的巨舰同时存在于过去、现在与开火的瞬间。"

# 4 阶递归泰坦科技链
tech_cosmo_recursive_assembly: "悖论总装重构"
tech_cosmo_recursive_assembly_desc: "将悖论泰坦舰视作不可复制的孤品原型，不过是对自身工业理解力的谦逊。只要将船坞的建造时序折叠成闭环，上一艘巨舰尚未出坞的残影便能加速下一具龙骨的成形。"
tech_cosmo_recursive_keel: "非欧龙骨量产化"
tech_cosmo_recursive_keel_desc: "通过剥离冗余的舰队光环并重构副炮与装甲排布，我们保留了最具毁灭性的双联主炮架构，却将原本耗尽数个星系校验的龙骨压缩为标准模块——失落帝国数万年来不敢想象的量产奇迹，于今日落地。"
tech_cosmogenesis_recursive_titan: "递归泰坦舰"
tech_cosmogenesis_recursive_titan_desc: "悖论泰坦舰向银河证明了我们有能力重写现实的极限；而递归泰坦舰则证明了这种能力并非偶然。它们不需要光环的加护，也不再受限于旧时代的配额——它们唯一的使命，是让双联泰坦的齐射成为新的物理常态。"
tech_cosmo_recursive_bow_compact: "压缩脊柱阵列"
tech_cosmo_recursive_bow_compact_desc: "有谁规定量产旗舰必须保留宽裕的装甲余量？通过拆除舰首大部分护盾发生器与辅助舱室，我们硬生生在双联泰坦主炮旁塞进了两门脊柱重炮——它更脆弱，也更精简，却能在敌方舰队进入射程前先抹去半条战线。"
tech_cosmo_recursive_carrier: "折叠蜂巢构型"
tech_cosmo_recursive_carrier_desc: "将中段部分重炮替换为跨维度折叠机库，使递归泰坦舰能在超远程双联主炮轰鸣的同时释放出铺天盖地的自律打击机群。"
```
*(英文对应标题见上表，Codex 按相同语气补齐英文 `*_desc` 即可。)*

---

## 二、Phase 2 详细规格（✅ 已封稿）

### 2.1 前置科技与《逐鹿星河》飞升直给
- **Key**：`tech_cosmo_parity_doctrine`
- **学科 / 子类 / 档位 / 点数**：`society` / `military_theory` / `tier = 5` / **`20000`**
- **双轨获取逻辑**：
  1. 若玩家拥有飞升 **`ap_galactic_contender`（逐鹿星河）**：通过 `on_ascension_perk_selected`（及单人载入/月度补算防漏）执行 `give_technology = { tech = tech_cosmo_parity_doctrine message = yes }`。
  2. 未点 `ap_galactic_contender`：满足 `has_ascension_perk = ap_cosmogenesis` + **`has_technology = tech_existential_campaigns`（存亡运动）** + 已接触任意 4 大常规堕落，在社会学科技池正常抽研 `20,000` 点。
- **中文名 / 英文名**：**对等交涉范式** / *Paradigm of Parity*
- **描述**：*“面对固守陈规的失落霸主，单纯的武力威胁或外交辞令都难以打破数万年形成的俯视惯性。唯有建立一套兼具战略威慑与法理正当性的对等交涉范式，我们才能迫使旧时代的主人正视新生文明的平等席位。”*

### 2.2 四大专属宣战借口 & 战争目标（`common/casus_belli/` & `common/war_goals/`）
- **通用宣战条件**：
  - `has_technology = tech_cosmo_parity_doctrine`
  - `has_ascension_perk = ap_cosmogenesis`
  - `NOT = { has_truce = from }`、非附庸/宗主关系
  - `NOT = { has_country_flag = cosmo_proved_equal_to_@from }`（打赢过则不再重复刷）
  - 针对对应 `ai_personality`（沉睡与觉醒均纳入；排除机械与蜂巢堕落）
- **战争得分规则（沿用原版 `war_goals` 计分）**：
  - 沉睡堕落：`surrender_acceptance = 0`
  - 复兴圣权（觉醒堕落）：`surrender_acceptance = -20`
  - 排外堕落额外略收紧（如沉睡 `-10`、觉醒 `-30`）
  - **圣卫 + 扎克兰头颅（`r_severed_head`）**：宣战时额外 `surrender_acceptance = +25` 补偿，并挂战时临时优势修正 `cosmo_zarqlan_wartime_edge`（战争结束清除）。

| 堕落帝国 | CB Key / War Goal Key | 中文名 / 英文名 | 战争目标名 | 豁免内容 | 保留底线 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 唯物（知管） | `cb_cosmo_refute_materialist`<br>`wg_cosmo_refute_materialist` | **正名辩论**<br>*Refute the Patronage* | 学术辩论（物理版） | `opinion_fallen_wannabe_materialist`、`opinion_cosmogenesis_thesis`、危机扣分、危险科技警告 | 不炸其核心档案馆/母星 |
| 唯心（圣卫） | `cb_cosmo_cradle_spiritualist`<br>`wg_cosmo_cradle_spiritualist` | **告别摇篮**<br>*Leave the Cradle* | 打破教条 | `opinion_fallen_wannabe`、`stop_ai` 禁令、危机与危险科技警告 | 保留圣地禁区（持头颅按原版仍可殖民） |
| 亲外（观察者） | `cb_cosmo_reject_xenophile`<br>`wg_cosmo_reject_xenophile` | **拒绝监护**<br>*Reject the Guardianship* | 自立宣示 | `opinion_fallen_wannabe`、`stop_atrocities`（对凝炼机）、危机警告 | 保留非真灭绝/非吞星天灾红线 |
| 排外（孤立者） | `cb_cosmo_borders_xenophobe`<br>`wg_cosmo_borders_xenophobe` | **划界对等**<br>*Carve Equal Borders* | 武力立威 | `opinion_fallen_wannabe`、危机警告 | 保留直连边境星系（`border_worlds`）禁区 |

### 2.3 胜 / 负 / 白和结算逻辑
1. **玩家获胜（`on_accept`）**：
   - **双方标记**：玩家挂永久旗标 `cosmo_proved_equal_to_@from`；**必须执行 `remove_country_flag = cosmo_qol_declared_war_on_@root`**（防止触发现有 `cosmo_qol_fe_opinion_triggers.txt` 的破契红线！）。
   - **清理旧负面**（堕落对玩家）：`remove_opinion_modifier` 移除 `opinion_fallen_wannabe`、`opinion_fallen_wannabe_materialist`、`opinion_cosmogenesis_thesis`；在 `triggered_opinion_cosmogenesis_crisis_empire`（覆写或条件判断）中跳过拥有 `cosmo_proved_equal_to_@root` 的国家。
   - **挂永久正面好感**：`opinion_cosmo_proved_equal`（`+80` 无衰减）。
   - **清除玩家负面**：移除 `humiliated_cosmogenesis` / `cosmogenesis_sorry`。
   - **分支结算**：
     - **常规（唯物 / 亲外 / 排外 / 无头颅唯心）**：
       - 堕落挂 `cosmo_fe_humbled_by_peer`（`days = 3600`）
       - 排外堕落额外挂 `cosmo_fe_border_humbled`（`days = 3600`）并强制对玩家开放边境 10 年
       - 玩家获得 `+150` 影响力 + `cosmo_parity_triumph`（`days = 3600`）
       - 若为**唯物堕落**：立即触发 Phase 3 知管联动初始化事件（打赢觉醒形态可打标记 `cosmo_keeper_awakened_bonus` 使联合推演翻倍）。
     - **圣卫 + 扎克兰头颅（`has_relic = r_severed_head`）—— 唯一温和正名和解！**：
       - **不挂任何羞辱修正**，**不给玩家 `+150` 强硬勒索**
       - 圣卫挂 **`cosmo_fe_zarqlan_revival_surge`**（`days = 7200` / 20 年）并在到期事件中无缝切换为永久 **`cosmo_fe_zarqlan_revival_echo`**
       - 玩家挂 **`cosmo_zarqlan_blessing_minor`**（`days = 3600` / 10 年）
2. **玩家战败**：对称执行原版 `fallen_empire_humiliate_effect`（10 年 `humiliated_cosmogenesis` + 禁危险科技）。
3. **白和（Status Quo）**：维持现状、进入 10 年停战，不挂永久对等 flag。
4. **警告与惩罚事件豁免**：在 `fallen_empire_events.txt` 对应警告触发器与 `cb_fe_punishment`（`wg_fe_stop_ai` / `wg_fe_stop_atrocities` / `wg_fe_humiliation`）中检查对应底线，跳过已正名且未触底线的目标。

### 2.4 Phase 2 全部 Buff / Debuff / 好感修正与本地化文本

| Key | 中文名 / 英文名 | 归属 / 时长 | 精确修正值 |
| :--- | :--- | :--- | :--- |
| `cosmo_fe_humbled_by_peer` | **傲慢折翼** / *Humbled Hegemony* | 堕落 · `3600d` | `country_influence_produces_mult = -0.20`、`country_unity_produces_mult = -0.15`、`diplo_weight_mult = -0.20`、`pop_happiness = -0.05` |
| `cosmo_fe_border_humbled` | **慑界失威** / *Breached Deterrence* | 排外堕落 · `3600d` | `country_naval_cap_mult = -0.15`（+ 强制开放边境 10 年） |
| `cosmo_fe_zarqlan_revival_surge` | **先知复燃** / *Prophet's Rekindling* | 圣卫 · `7200d` | `country_produces_mult = 0.20`、`country_alloys_produces_mult = 0.20`、`country_unity_produces_mult = 0.25`、`logistic_growth_mult = 0.20`（注：4.6 人口增长修正名以脚本文档为准，同时补组装 `planet_pop_assembly_mult = 0.20`）、`starbase_shipyard_build_speed_mult = 0.25` |
| `cosmo_fe_zarqlan_revival_echo` | **圣火长明** / *Everlit Sanctum* | 圣卫 · **永久** | `country_produces_mult = 0.05`、`country_unity_produces_mult = 0.10`、`planet_stability_add = 5` |
| `cosmo_zarqlan_blessing_minor` | **先知垂青** / *Zarqlan's Quiet Favor* | 玩家 · `3600d` | `country_unity_produces_mult = 0.10`、`diplo_weight_mult = 0.10`、`pop_happiness = 0.05` |
| `cosmo_zarqlan_wartime_edge` | **圣物动摇** / *Relic's Shadow* | 玩家 · 战时 | `damage_vs_country_type_fallen_empire_mult = 0.10`、`damage_vs_country_type_awakened_fallen_empire_mult = 0.10`（注：精确触发需限定当前对手为唯心堕落时启用或战后即清） |
| `cosmo_parity_triumph` | **破除桎梏** / *Unshackled Ascent* | 玩家 · `3600d` | `country_unity_produces_mult = 0.10`、`diplo_weight_mult = 0.10` |
| `opinion_cosmo_proved_equal` | **被认可的对等者** / *Recognized Equal* | 好感 · 永久 | `base = 80`（无衰减） |

```yaml
# 修正描述
cosmo_fe_humbled_by_peer_desc: "数万年来无人敢直视的古老权威，在一次公开且无可辩驳的军事失利中出现裂痕。"
cosmo_fe_border_humbled_desc: "孤立者的铁幕被强行叩开，原本令周边文明噤若寒蝉的边境威慑力大幅动摇。"
cosmo_fe_zarqlan_revival_surge_desc: "扎克兰的遗骸重返圣殿，古老的教廷在举国狂热中焕发出尘封已久的生机。"
cosmo_fe_zarqlan_revival_echo_desc: "最初的狂热归于平静，但先知归来留下的信仰余温仍将长久滋养着圣地的秩序。"
cosmo_zarqlan_blessing_minor_desc: "圣卫以礼待之，朝圣者将我们视作先知归来的见证者——这份克制的敬意虽不锋利，却颇为受用。"
cosmo_zarqlan_wartime_edge_desc: "面对高悬于对方旗舰之上的扎克兰圣物，圣卫舰队中悄然蔓延着难以压制的迟疑。"
cosmo_parity_triumph_desc: "昔日俯视我们的古老主宰被迫收回傲慢。银河终于听清了这个新生文明的声音。"

# 宣战与战败/和解弹窗文本
cb_cosmo_refute_materialist_desc: "知识管理员依然将我们的突破斥作‘多事的年轻种族’的鲁莽试探。既然纸面上的演算无法撼动这份傲慢，那就用舰队在现实空间里递交一份他们无法忽略的答辩书。"
event_cosmo_fe_materialist_accept_desc: "……看来，我们再也无法用‘多事的年轻种族’来称呼你们了。那些一度被视为莽撞的推演，如今已在物理层面证明了自己。从今日起，你们是档案库的对等同行者。"

cb_cosmo_cradle_spiritualist_desc: "他们把未知的疆域视为禁地，把凡人的野心视为亵渎。若启蒙注定被斥作异端，那便由舰炮为新纪元敲响钟声。"
event_cosmo_fe_spiritualist_accept_desc: "或许，神意并非只眷顾沉默的守墓人。我们不再干涉你们关于心智与造物的探索——但请记住，圣地依旧不容亵渎。"

cb_cosmo_cradle_zarqlan_desc: "圣卫守望着古老的圣地，却仍将我们视作迷失的年轻族群。我们将捧起先知扎克兰的遗骸走到他们面前——并非为了亵渎，而是为了证明，先知所指引的新生纪元已经到来。"
event_cosmo_fe_zarqlan_accept_desc: "……我们曾以为圣火只在古殿中存续，直到你们捧着先知归来，并以无可挑剔的克制证明了自身的正统。圣地向你们致意，对等者。愿扎克兰的荣光重燃旧殿，亦照耀你们前往新维度的征途。"

cb_cosmo_reject_xenophile_desc: "古老的保护伞早已沦为束缚双翼的牢笼。我们将向观察者证明：这个年轻文明无需再被圈养于温室之中。"
event_cosmo_fe_xenophile_accept_desc: "……看来，摇篮里的雏鸟确实长出了足以撕裂星空的羽翼。我们撤回一切监护与训诫。愿你们在群星间走得比我们更远。"

cb_cosmo_borders_xenophobe_desc: "孤立者只听得懂炮火的语言。既然他们认为只有自己配拥有傲慢的沉默，那就迫使他们学会对同等强权保持克制。"
event_cosmo_fe_xenophobe_accept_desc: "……你们的舰队证明了你们不是随时可以碾碎的蝼蚁。从今往后，只要别越过我们的边境线，我们不会再无端干预你们的实验。"
```

---

## 三、Phase 3 详细规格（✅ 前两阶段已封稿；视界刺针结局暂缓）

> **术语统一说明**：官方简中 `advanced_logic: "超然逻辑"`（`machine_age_l_simp_chinese.yml`），请勿译作“高级逻辑”。  
> **风味基调**：不是无脑降智的“狂热迷弟”，而是“固守古籍的老教授遇到能听懂自己推演的天才同行——从居高临下的审视，变成越聊越兴奋、半夜敲门送资料的科研共犯”。

### 3.1 入口、危机 4/5 段宣战与异常兜底
1. **唯一开启入口**：仅通过 Phase 2 **《正名辩论》** 打赢唯物堕落后开启（取消和平科研折服路径）；打赢觉醒形态时挂标记 `cosmo_keeper_awakened_bonus`（后续科研交易产出 `×1.5`）。
2. **危机 4 段通牒改造（`crisis.7285`）**：尚未打赢《正名辩论》时，拒绝知管最后通牒改为发起 **《正名辩论》**（取代原版 `wg_end_threat`）；若此前已打赢，直接跳过 `crisis.7285`。
3. **危机 5 段全堕落总战争（`crisis.7120`）**：
   - **已打赢《正名辩论》的知管本人直接豁免**（不参与 `crisis.7120` 宣战！）；
   - 其余堕落帝国完全保留原版 `wg_end_threat` 总战争。
4. **安全兜底**：若知管被灭国、沦为他国附庸、或卷入天堂之战站在玩家对立面，自动暂停周期与日常通讯事件。

### 3.2 游戏内入口（F10 原生通讯专线 + 周期外交弹窗）
* **主动入口**：打赢《正名辩论》后，参照 `Transdimensional Era` 的 `tde_channel` 机制，在 **F10 联系人列表** 建立专用条目 **`档案库联合推演处` / *Joint Deduction Desk***（`custom_diplomacy`），包含：
  1. **受限档案库交换（冷却 5 年）**
  2. **科研点交易柜台（冷却 1 年）**
  3. **联合推演年度互换开关**（可选开/关，每 1 年互相交换三系各 `+1,000` 科研点）
  4. **当前联动阶段与“日常通讯事件”日志概览**
* *(可选在首都决议/国家法令放 1 个 0 消耗快捷跳转入口。)*

### 3.3 核心功能 A：受限档案库交换（`cosmo_keeper_archive_swap`，冷却 5 年）
* **费用**：`energy = 2000`、`alloys = 1000`、`unity = 1000`
* **正常效果**：随机抽取 1 张玩家尚未拥有/尚未解锁选项的 `tech_fe_*` 失落建筑科技 → `add_research_option` + `add_tech_progress = { tech = ... progress = 0.25 }`。
* **已搬空兜底**：若全部 `tech_fe_*` 均已解锁/研究完毕，退回 `energy = 1000` 并发放三系各 `+2,500` 储备科研点。
* **交流文本（简中定稿）**：
  * **申请**：*“我们已准备好等价的物质与行政算力担保。请开放一座尚未移交的失落建筑蓝图索引，以便展开联合复现。”*
  * **成功回复**：*“索引核验通过。老实说，与其让这些图纸在冰冷的冷库里继续积灰，不如交到真正敢于动工的人手里。权限已下发，附带四分之一的先期校验参数。”*
  * **搬空回复**：*“……等等，你们真的把我们封存了几万年的建筑索引全都拷完了？档案室主任刚去查库，回来一句话都没说。拿去这些散碎的理论手稿吧，别再问了。”*

### 3.4 核心功能 B：科研点交易柜台（取代原“定期送超然逻辑”，冷却 1 年）
* **硬性门槛**：必须同时满足 **`has_country_flag = cosmo_proved_equal_to_@target`**（**不打赢《正名辩论》绝对无法交易**，不仅 F10 专线不开启，交易触发条件也做双保险校验）。
* **开场文本**：*“别再把我们的通讯当成单向救济站——哪怕是同行者，算力维护和观测样本也是要记账的。说说吧，这次打算拿什么来换我们的演算配额？”*
* **交易选项（已下调数值）**：
  1. **常规资源换科研点**：付 `energy = 3000` + `alloys = 1000` → 三系各获得 **`3,000 / 4,000 / 5,000 / 6,000`** 储备科研点（按危机 2~5 级；含 `cosmo_keeper_awakened_bonus` 则 `×1.5`）。
  2. **超然逻辑换科研点**（销路）：付 **`advanced_logic = 1000`** → 三系各获得 **`6,000`** 储备科研点（含 `awakened_bonus` 则 `×1.5`）。
  3. **超然逻辑换稀缺资源**：付 **`advanced_logic = 1000`** → 获得 `unity = 3000` + `sr_dark_matter = 80`。
* **成交回复**：*“核算无误。已将最新一轮校验结果并入你们的数据库，顺便帮你们修正了两处容易引发能量回流的边界项。”*

### 3.5 核心功能 C：每 5 年“同行者的定期寄件”三选一事件（阶段二）
* **开启门槛**：危机 **3 级+** 且（正名满 10 年 **或** 已完成至少 2 次档案交换）。同步彻底免疫突触凝炼机与现实改写实验的负面评价。
* **标题 / 描述**：**同行者的定期寄件** / *A Peer's Parcel*
  > *“知识管理员发来了一条未经过其长老会标准审核的加密包裹清单。附言只有寥寥几行：‘本季度的冷库清点刚好腾出些余量——别让那些好点子死在资源短缺上。你们那边，现在最缺哪一样？’”*
* **三选一**：
  * **A. 科研灌注**：三系各 **`+4,000`** 储备科研点 + 5 年修正 `cosmo_keeper_crosscheck`（**知管协同演算** / *Keeper Cross-Checking*：`all_technology_research_speed = 0.08`）。
    * *回复*：*“三系校验数据已推送。顺带一提，你们那个新反应堆的冷却曲线写得很漂亮。”*
  * **B. 稀缺耗材调拨**：`sr_dark_matter = 120`、`sr_living_metal = 60`、`sr_zro = 80`。
    * *回复*：*“暗物质封存罐与稀缺样本已送抵边境中继站。请务必按规程开箱，上回有个年轻文明没戴阻尼手套，差点把实验站折进了二维平面。”*
  * **C. 联合访问学者团（已替换原“送人口进凝炼机”）**：获得 10 年帝国修正 `cosmo_keeper_visiting_scholars`（**档案库访问学者** / *Visiting Archivists*：`species_leader_exp_gain = 0.15`、`all_technology_research_speed = 0.05`、`country_unity_produces_mult = 0.05`）。
    * *回复*：*“一支由退休编纂官与理论物理学家组成的访问团已抵达你们的首都星系。别误会，他们不是来听讲的——他们只是不想在冷库里错过这个纪元最精彩的演算过程。”*

### 3.6 核心功能 D：8 个日常通讯小事件（F10 专线被动触发）
* **调度规则**：进入阶段一即可触发，每 **3~5 年** 随机抽取 1 件（单事件冷却 **15 年**），与“5 年定期寄件”错开时间避免弹窗轰炸。

| # / Key 草案 | 中文名 / 英文名 | 情境简述 | 选项 A / 选项 B（含轻量化奖励） |
| :--- | :--- | :--- | :--- |
| 1 `cosmo_kp_evt_midnight` | **深夜越权通信**<br>*Midnight Backchannel* | 年轻研究员偷传一份被长老会封存的高维草稿 | **公开署名**：`unity +1500` + 好感 `+15` ｜ **秘密留存**：物理学 `+6000` + 5 年物理学 `+5%` |
| 2 `cosmo_kp_evt_digit17` | **第 17 位小数**<br>*The Seventeenth Digit* | 双方学者为某宇宙常数第 17 位小数吵得不可开交 | **做对比实验**：花 `energy 800` → 三系各 `+4000` + 5 年全科研 `+5%` ｜ **按旧典搁置**：`energy +500`、`unity +1000` |
| 3 `cosmo_kp_evt_glossary` | **古籍术语重写**<br>*Rewriting the Glossary* | 知管请求将你的理论术语写入他们的新版典籍注解 | **同意署名**：`influence +60` + 5 年外交权重 `+8%` ｜ **要求互注**：社会学 `+6000` + `unity +1500` |
| 4 `cosmo_kp_evt_prototype` | **实验性校准器**<br>*Prototype Field Trial* | 发来一批未定型的高维火控/传感器试制品 | **装上试航**：5 年能量武器伤害 `+6%`（`cosmo_kp_trial_weapon`） ｜ **拆解逆向**：工程学 `+7000` |
| 5 `cosmo_kp_evt_errata` | **冷库里的错版论文**<br>*An Erroneous Ancient Paper* | 玩家研究员翻出知管 4 万年前写错正负号的经典论文 | **礼貌私信勘误**：好感 `+25` + 对方羞愧送物理学 `+7000` ｜ **拿来学术调侃**：`influence +75` + 5 年外交权重 `+5%` |
| 6 `cosmo_kp_evt_tea` | **跨维茶话会**<br>*Interdimensional Tea* | 两家老学者借量子中继开了场纯粹吹水茶话会 | **扩大学术交流**：5 年全领袖经验获取 `+15%`（`cosmo_kp_tea_exp`） ｜ **整理成纪要**：`unity +2000` |
| 7 `cosmo_kp_evt_subroutine` | **过分热心的子程序**<br>*The Overeager Sub-Routine* | 知管借来的文献检索程序顺手“优化”了玩家舰队后勤表 | **花 `unity 600` 保留微调**：5 年舰船维护 `-5%`（`cosmo_kp_logistics`） ｜ **礼貌退回**：工程学 `+5000` |
| 8 `cosmo_kp_evt_lathe` | **凝炼机旁听申请**<br>*Observing the Lathe* | *(仅建有突触凝炼机时触发)* 知管请求派无实体意识体旁观运转 | **允许旁听**：5 年 `planet_jobs_advanced_logic_produces_mult +5%`（`cosmo_kp_lathe_obs`） ｜ **婉拒保密**：`influence +50`、`unity +1200` |

### 3.7 第三阶段：视界刺针结局联动（✅ 已封稿）
> 与 Phase 5 支柱二（`4.17` 节）形成闭环：Mod 线《先遣之约》的开局二选一（双星同行 / 守夜之托）已在 `4.17` 节实现；本节补齐 **选择原版《举国迁跃》路线** 与 **Mod 线点击《双宇大迁移》收官** 时的知识管理员终局交互。具体事件挂载点由 Codex 视原版 `crisis.7100` 系列及 `4.17` 节迁移事件链灵活择优接入。

1. **分支触发条件**：玩家已打赢《正名辩论》（`cosmo_proved_equal_to_@from`）且知识管理员仍存活、未处于战争/敌对状态。
2. **场景一｜走原版《举国迁跃》路线（装载后跃入黑洞前）**：
   - 弹出 **《奇点门前的长夜照会》** 二选一（同时触发 **“备份主档案馆”彩蛋**，赋予国家旗标 `cosmo_keeper_archive_backed_up`）：
     - **选项 A｜《守夜之托》**：知管婉拒随行，决定留守旧宇宙看管档案馆与星海余烬，并将主档案馆完整数字拓本托付玩家带往新宇宙，附赠最后一批启航储备（`alloys = 2000`、`sr_dark_matter = 200`、`unity = 5000`）。胜利收尾文案追加“旧宇宙长夜中仍有同行者守望”段落。
     - **选项 B｜《奇点同行》**：老编纂官携带着主档案馆核心拓本，率领象征性的“档案库远征护航分舰队”停泊在视界刺针号侧翼并肩驶入黑洞；胜利时刻解锁专属 **《双星共渡》** 纪念结语文案。
3. **场景二｜走 Mod 线《先遣之约》并在后期点击《双宇大迁移》收官时**：
   - 迁移启程瞬间补弹一次知管的最后加密回信（自动呼应当年 `4.17` 节选过《双星同行》或《守夜之托》），确认旧宇宙主档案馆拓本已封存并入迁移舰队（《双星同行》线额外呼应老编纂官的纸质笔记），随后平稳合流至 Phase 5 的四套大迁移结局。
4. **简中核心文案定稿**：
```yaml
event_keeper_horizon_parting_title: "奇点门前的长夜照会"
event_keeper_horizon_parting_desc: "视界刺针号的引力锚已经对准了那座沉寂的黑洞。就在主引擎蓄能的最后窗口，知识管理员的通讯专线忽然亮起——没有严厉的训诫，只有老教授对着空旷档案馆发出的一声轻叹。他问我们：是托付他留下来替这片旧星海继续守夜，还是在旁边的空位里，替主档案馆的拓本和他们的老编纂官留一张船票？"
event_keeper_vigil_opt: "《守夜之托》——请替我们照看这片旧宇宙。"
event_keeper_vigil_reply: "放心去吧，同行者。主档案馆的完整底层拓本已压进你们的存储阵列，顺带清理出几箱用不上的暗物质与合金留作路费。总得有人留在门外看着这盏灯——祝你们在视界另一侧推演出更好的物理法则。"
event_keeper_voyage_opt: "《奇点同行》——带上一份主档案馆备份，我们一起走。"
event_keeper_voyage_reply: "……说实话，档案室主任刚才在冷库里站了十分钟，最后自己去打包了核心数据库。我们的护航分舰队已在视界刺针号左翼就位。这回，我们倒要亲眼看看黑洞对面究竟写着什么方程。"
event_keeper_farshore_migrate_desc: "来自旧档案馆的最终加密回执在迁跃倒计时前抵达了舰桥：‘主档案馆的完整核心拓本已封存随行。当初带过去的几箱草稿纸应该够用了——新的纪元里，祝一切推演顺遂。’"
```

---

---

## 四、Phase 4A 详细规格：突触凝炼机线（✅ 已封稿）

> **设计原则**：独立新模组中**不包含**旧 `cosmogenesis_qol_46` 的 5 座超模凝炼机建筑；回归“**1 座自动迁移功能建筑 + 轻量平衡原版 8 座凝炼机建筑 + 2 阶原地强化科技**”，保留突触凝炼机“高风险高产出”机制（全满也绝不变 0 净化永动机）。

### 4.1 新增功能建筑：`神经征召中继站`（`building_lathe_intake_relay`）
* **定位**：建在突触凝炼机上（`pc_cosmogenesis_world`），**`planet_limit = 1`**，直接替代工坊失效 Mod `Auto Move Unemployed To Synaptic Lathe`（`3243432906`）。
* **原工坊 Mod 失效根因（供 Codex 避坑）**：`AMUTC_base.txt` 中 `resettle_pop_group` 误用 `PERCENTAGE = 100`（`v4.6.2` 要求 `0.0 ~ 1.0`，正确写法为 `PERCENTAGE = 1`），且外层 `limit` 要求“星球上存在非 `must` 且非失业人口组”容易死锁，外加 `amutc_check_started` 开关卡死。
* **实现规格**：
  * 解锁科技：`tech_lathe_intake_relay`（`society / statecraft / tier 5 / 20000`，前置 `tech_cosmogenesis_world`）。
  * 建筑参数：`base_buildtime = 180`、成本 `alloys = @fe_alloy_cost_1`、`rare_crystals = @fe_sr_cost_1`、`advanced_logic = @b2_minerals`、维护 `energy = 10`。
  * 触发机制：建好且启用后，每 `60~90` 天脉冲遍历玩家所有非 `pc_cosmogenesis_world` 且未打 `cosmo_intake_exempt` 旗标的殖民地，执行 `resettle_pop_group = { POP_GROUP = this PLANET = event_target:target_lathe PERCENTAGE = 1 }` 自动迁入失业人口（支持 1 条国家法令开关决定是否同时迁入 `civilian` / `maintenance_drone`，以及 1 条星球决议“豁免神经征召”作黑名单）。
* **本地化文本**：
  * `building_lathe_intake_relay`：**神经征召中继站** / *Neural Intake Relay*
  * `tech_lathe_intake_relay`：**神经征召中继站** / *Neural Intake Relay*
  * `*_desc`：*“将全帝国冗余与失业的思维节点自动汇入突触凝炼机。这套自动化超空间调配网络免去了繁琐的行政迁移指令，只需确保黑名单上的核心殖民地保持隔离即可。”*

### 4.2 原版 8 座凝炼机建筑 1 阶平衡微调（LIOS 单对象覆写）
* **`building_lathe_overclocker`（突触超频器）**：`pop_purge_speed` 从 `0.75` 下调为 **`0.50`**（`+50%`；产出三科 `+1` / 超然逻辑 `+0.5` 不变）。
* **`building_lathe_validator`（突触验证器）**：将原版 `category_computing_research_speed_mult = 0.01` 改为 **`all_technology_research_speed = 0.004`**（`× value:num_chip_slave_raw`；安定度 `-10` 不变）。
* **`building_lathe_cogitator`（突触沉思器）**：负面从 `planet_amenities_add = -5000` / `planet_jobs_produces_mult = -0.35` 温和下调为 **`-2500`** / **`-0.20`**（全帝国海容 `+1%` / 舰船经验 `+2%` `× num_chip_slave_raw` 不变）。
* 其余 5 座（`preserver` / `reactor` / `resonator` / `life_support` / `stabilisator`）1 阶维持原版数值。

### 4.3 2 阶原地强化科技（`triggered_planet_modifier` 判断 `has_technology`，免拆重建）
> 统一前置：**危机 3 级+** 且拥有对应 1 阶科技（基础建筑 `reactor`/`stabilisator` 只需 `tech_cosmogenesis_world` + 危机 3 级+）。

| 目标建筑 | 2 阶科技 Key | 中文名 / 英文名 | 学科 / 点数 | 2 阶追加修正（叠加在 1 阶之上） |
| :--- | :--- | :--- | :--- | :--- |
| **突触保存器** (`preserver`) | `tech_lathe_preserver_2` | **稳态保存协议**<br>*Stasis Preservation Protocol* | 社会 / `40000` | `pop_purge_speed = -0.10`（单座 `-25%`，**2 座 `-50%`**）、`planet_stability_add = 3` |
| **扩展反应堆** (`reactor`) | `tech_lathe_reactor_2` | **超导配电矩阵**<br>*Superconducting Power Grid* | 物理 / `40000` | `planet_jobs_upkeep_mult = -0.10`（单座 `-25%`，2 座 `-50%`） |
| **突触共振器** (`resonator`) | `tech_lathe_resonator_2` | **谐波相位锁定**<br>*Harmonic Phase-Locking* | 物理 / `45000` | 每芯片三科 `+0.3` / 超然逻辑 `+0.15`，附加 `planet_jobs_upkeep_mult = 0.25` |
| **突触超频器** (`overclocker`) | `tech_lathe_overclocker_2` | **过载临界补偿**<br>*Overload Threshold Tuning* | 物理 / `45000` | 每芯片三科 `+0.5` / 超然逻辑 `+0.25`，附加 `pop_purge_speed = 0.25`（合计 `+75%`） |
| **突触维持器** (`life_support`) | `tech_lathe_life_support_2` | **自律生态维生**<br>*Autonomous Life Support* | 社会 / `35000` | `planet_amenities_add = 3000`、`planet_stability_add = 4` |
| **神经稳定器** (`stabilisator`) | `tech_lathe_stabilisator_2` | **量子噪声滤除**<br>*Quantum Noise Filtering* | 工程 / `35000` | `planet_stability_add = 5`、`pop_purge_speed = -0.05` |
| **突触验证器** (`validator`) | `tech_lathe_validator_2` | **高维交叉验证**<br>*Higher-Dimensional Validation* | 物理 / `40000` | `all_technology_research_speed = 0.002` `× num_chip_slave_raw`（合计 **`0.006`**）、`planet_stability_add = 5`（抵消一半惩罚 `-10 → -5`） |
| **突触沉思器** (`cogitator`) | `tech_lathe_cogitator_2` | **全星域战术演算**<br>*Sector-Wide Tactical Calculus* | 社会 / `40000` | `planet_jobs_produces_mult = 0.10`（抵消一半惩罚 `-20% → -10%`） |

* **风味描述（`desc` 简中定稿）**：
  * `tech_lathe_preserver_2`：*“通过对轴突衰变波形进行毫秒级预测补偿，我们在不牺牲计算密度的前提下大幅延长了每一枚神经芯片的服役周期。”*
  * `tech_lathe_reactor_2`：*“常温超导汇流环将突触凝炼机的峰值能耗压制在可控区间，使整座阵列终于不再像黑洞般吞噬帝国电网。”*
  * `tech_lathe_resonator_2`：*“将相邻芯片的思考频率锁死在同一谐波相位上，算力得以呈非线性叠合——当然，电力开销也会随之攀升。”*
  * `tech_lathe_overclocker_2`：*“重新校订的过载阈值让芯片在彻底烧毁前榨取出最后一缕灵感。代价依然沉重，但至少每一份损耗都物有所值。”*
  * `tech_lathe_life_support_2`：*“全自动微生态与心理安抚回路让这座钢铁脑海维持着令人不安的宁静。”*
  * `tech_lathe_stabilisator_2`：*“将量子涨落引起的计算杂讯彻底滤除后，整台机器的嗡鸣终于趋于绝对平稳。”*
  * `tech_lathe_validator_2`：*“交叉验证不再局限于计算理论本身，而是开始同步加速整个帝国在三大科学领域内的每一次假设检验。”*
  * `tech_lathe_cogitator_2`：*“更精简的压缩战术指令使舰队后勤演算只占用原先一半的算力预算，让凝炼机得以兼顾战争与真理。”*

> **防永动机自检**：即使 2 阶全满，2 座保存器 `-50%` + 2 座稳定器 `-10%` = **`-60%` 净化**，绝不会变成 0 净化永动机。

---

### 4.4 Phase 4B 详细规格：常规线高级科技补完（33 颗，✅ 已封稿）

> **设计原则**：对**文灾/失落/利维坦有上位替代**的装备提供 **2 层**（L1 补强原版 ≈ 45% 插值，L2 仅略弱于上位 ≈ 94%~96%，标 `is_rare = yes` 但维持正常 `@tier5weight2/3` 权重）；**无上位替代**的只补 **1 层**常规 T5（相对上一阶 `+15%~20%`，电弧 `+15%`，裂解器 `+10%~12%`）。**对玩家与普通 AI 均开放。**

#### (1) 双层组（12 颗）
| # / Key | 中文名 / 英文名 | 学科 / 点数 / 权重 | 前置 | 精确数值锚点（L 槽 / 战列） |
| :--- | :--- | :--- | :--- | :--- |
| 1 `tech_shields_6` | **谐波相位护盾** / *Harmonic Phase Shields* | 物理 / 力场 / `18000` | `tech_shields_5` | L 盾 `2600`（硬化 `0.04`） |
| 2 `tech_shields_7` | **准暗物质偏导场** / *Quasi-Dark Deflectors* | 物理 / 力场 / `32000`（稀有 `@tier5weight2`） | `tech_shields_6` | L 盾 `2800`（硬化 `0.05`，DM `2925` 的 95.7%） |
| 3 `tech_ship_armor_6` | **简并态复合装甲** / *Degenerate Composite Armor* | 工程 / 材料 / `18000` | `tech_ship_armor_5` | L 甲 `2600`（硬化 `0.04`） |
| 4 `tech_ship_armor_7` | **拟晶鳞片装甲** / *Quasicrystal Scale Plating* | 工程 / 材料 / `32000`（稀有 `@tier5weight2`） | `tech_ship_armor_6` | L 甲 `2800`（硬化 `0.05`，龙鳞 `2925` 的 95.7%） |
| 5 `tech_zero_point_power_2` | **真空涨落汇流堆** / *Vacuum Fluctuation Core* | 物理 / 粒子 / `18000` | `tech_zero_point_power` | 战列功率 `1750`（其他舰级按比插值） |
| 6 `tech_zero_point_power_3` | **临界奇点反应堆** / *Sub-Critical Singularity Core* | 物理 / 粒子 / `32000`（稀有 `@tier5weight2`） | `tech_zero_point_power_2` | 战列功率 `1900`（DM `2000` 的 95%） |
| 7 `tech_thrusters_5` | **矢量惯性推进器** / *Vector-Inertia Thrusters* | 工程 / 推进 / `18000` | `tech_thrusters_4` | T4→DM 推进 45% 插值 |
| 8 `tech_thrusters_6` | **曲率牵引推进器** / *Micro-Warp Thrusters* | 工程 / 推进 / `30000`（稀有 `@tier5weight2`） | `tech_thrusters_5` | DM 推进 95% 插值 |
| 9 `tech_flak_batteries_4` | **高频脉冲高射炮** / *High-Frequency Flak* | 工程 / 推进 / `16000` | `tech_flak_batteries_3` | T4→纳米高射 45% 插值 |
| 10 `tech_flak_batteries_5` | **弥散云团高射炮** / *Dispersive Shrapnel Flak* | 工程 / 推进 / `28000`（稀有 `@tier5weight3`） | `tech_flak_batteries_4` | 纳米高射 95% 插值 |
| 11 `tech_autocannons_4` | **磁轨暴风机关炮** / *Railstorm Autocannons* | 工程 / 推进 / `16000` | `tech_autocannons_3` | T4→纳米机炮 45% 插值 |
| 12 `tech_autocannons_5` | **裂变霰弹机关炮** / *Hyper-Shard Autocannons* | 工程 / 推进 / `28000`（稀有 `@tier5weight3`） | `tech_autocannons_4` | 纳米机炮 95% 插值 |

#### (2) 单层组（13 颗）+ 水晶甲/小众（5 颗）+ 常规 A 槽（3 颗）
| # / Key | 中文名 / 英文名 | 学科 / 点数 | 前置 | 数值定位 |
| :--- | :--- | :--- | :--- | :--- |
| 13 `tech_strike_craft_4` | **量子制导舰载机** / *Quantum-Guided Strike Craft* | 工程 / `16000` | `tech_strike_craft_3` | 填补原版 T3 断层（`+20%`） |
| 14 `tech_mass_accelerator_3` | **太级电磁主炮** / *Tera-Cannon* | 工程 / `24000` | `tech_mass_accelerator_2` | `+15%~20%` |
| 15 `tech_energy_lance_3` | **相位崩解光矛** / *Phase-Collapse Lance* | 物理 / `24000` | `tech_energy_lance_2` | `+15%~20%` |
| 16 `tech_arc_emitter_3` | **时空弧光发射器** / *Spacetime Arc Emitter* | 物理 / `24000` | `tech_arc_emitter_2` | 克制 `+15%` |
| 17 `tech_kinetic_artillery_3` | **超高速轨道炮阵** / *Hypervelocity Artillery* | 工程 / `20000` | `tech_kinetic_artillery_2` | `+15%~20%` |
| 18 `tech_torpedoes_4` | **裂变奇点鱼雷** / *Singularity Torpedoes* | 工程 / `20000` | `tech_torpedoes_3` | `+15%~20%` |
| 19 `tech_energy_torpedoes_3` | **重子激波发射器** / *Baryon Surge Launcher* | 物理 / `20000` | `tech_energy_torpedoes_2` | `+15%~20%` |
| 20 `tech_missiles_6` | **相位规避导弹** / *Phase-Evading Missiles* | 工程 / `20000` | `tech_missiles_5` | `+15%~20%` |
| 21 `tech_perdition_beam_2` | **聚变灭世光束** / *Focused Perdition Beam* | 物理 / `24000` | `tech_titans` | `+15%~20%`（常规 T 槽升级） |
| 22 `tech_lasers_6` | **超伽马脉冲激光** / *Hyper-Gamma Lasers* | 物理 / `14000` | `tech_lasers_5` | `+15%~18%` |
| 23 `tech_mass_drivers_6` | **超高斯磁轨炮** / *Hyper-Gauss Cannons* | 工程 / `14000` | `tech_mass_drivers_5` | `+15%~18%` |
| 24 `tech_plasma_4` | **磁约束等离子炮** / *Helical Plasma Cannons* | 物理 / `14000` | `tech_plasma_3` | `+15%~18%` |
| 25 `tech_crystal_armor_3` | **共振水晶镀层** / *Resonant Crystal Plating* | 工程 / `18000` | `tech_crystal_armor_2` | **`@hull_L5 = 1260`**（`2.2` 水晶 + 少量合金） |
| 26 `tech_pd_4` | **量子拦截点防御** / *Quantum-Grid Point Defense* | 工程 / `16000` | `tech_pd_3` | 与高射炮对称（`+15%~20%`） |
| 27 `tech_disruptor_4` | **相位解离裂解器** / *Phase-Shear Disruptor* | 物理 / `20000` | `tech_disruptor_3` | 克制 **`+10%~12%`** |
| 28 `tech_shield_rechargers_2` | **超导护盾电容** / *Superconducting Capacitors* | 物理 / `16000` | `tech_shield_rechargers_1` | A 槽：盾 `+15%`、充能 `+35%` |
| 29 `tech_regenerative_hull_tissue_2` | **纳米自愈船体组织** / *Self-Weaving Hull Tissue* | 社会 / `16000` | `tech_regenerative_hull_tissue` | A 槽：船甲再生强化 |
| 30 `tech_aux_fire_control_2` | **预测性辅助火控** / *Predictive Fire Control* | 物理 / `16000` | `tech_aux_fire_control` | A 槽：命中 `+8`、追踪 `+5` |
| 31 `tech_reactor_booster_4` | **超导反应堆增压器** / *Superconducting Reactor Booster* | 物理 / `16000` | `tech_reactor_booster_3` | A 槽：功率增幅再 `+40%~50%` |
| 32 `tech_afterburners_3` | **矢量过载加力燃烧室** / *Vector-Overdrive Afterburners* | 工程 / `16000` | `tech_afterburners_2` | A 槽：航速 `+25%`、闪避 `+10%` |
| 33 `tech_swarmer_missiles_3` | **相位蜂群导弹** / *Phase-Swarm Missiles* | 工程 / `20000` | `tech_swarmer_missiles_2` | `72–100` / CD `30` / 射程 `125` / 速 `440` / 血 `35` / 甲 `18` / 重锁 `100` |

*(注：实装前 Codex 在本地 `v4.6.2` 源码核对原版精确前置 Key — 已确认 `tech_disruptors_3`（复数）与 `tech_pd_tracking_3`；其余如 `tech_aux_fire_control` / `tech_afterburners_2` 实装前复核；全部 33 条简中 `desc` 写入 `UTF-8 BOM` 本地化。)*

```yaml
# 4B 全部 33 颗科技简中风味描述定稿
tech_shields_6_desc: "通过将多层偏导场锁定在相互补全的谐波相位上，护盾的能量利用效率得以显著超越传统超级护盾。"
tech_shields_7_desc: "尽管无法直接操纵真正的暗物质引力井，但极限压缩的高能场已能模拟出失落帝国偏导护盾逾九成的偏折效能。"
tech_ship_armor_6_desc: "将零素晶格嵌入超高密度简并态夹层，在不显著增加舰体惯性的前提下提供远超常规标准的结构防护。"
tech_ship_armor_7_desc: "受古老巨兽鳞片微结构的启发，这种自锁式拟晶装甲在受击瞬间可将冲击能量沿多维晶界分散至整块舰壳。"
tech_zero_point_power_2_desc: "更精密的卡西米尔约束腔让工程师得以从量子真空中汲取比初代零点堆更加稳定而澎湃的峰值功率。"
tech_zero_point_power_3_desc: "这座接近暗物质反应堆理论上限的受控奇点炉，几乎逼近了普通重子物质工程学所能企及的供能巅峰。"
tech_thrusters_5_desc: "重新校准后的矢量喷口显著缩短了大型战舰的转向延迟与加速死区。"
tech_thrusters_6_desc: "无需依赖稀有暗物质工质，局部空间曲率扰动已能赋予常规舰队媲美失落帝国的亚光速机动性。"
tech_flak_batteries_4_desc: "借助预测性微距引信与超高射速炮管，舰队防空网足以在弹雨中绞杀绝大多数来袭的机群。"
tech_flak_batteries_5_desc: "炮弹引爆后释放出可自寻的微米级金属云团，其拦截效率已极为接近传说中的纳米级点防御系统。"
tech_autocannons_4_desc: "在超高速电磁导轨的加持下，每分钟倾泻的穿甲弹丸数量足以在护盾过载前将其撕成碎片。"
tech_autocannons_5_desc: "每发弹芯在出膛瞬间碎裂为数以千计的高密度次级弹头，近距撕裂效率仅略逊于失控的纳米虫群。"
tech_strike_craft_4_desc: "量子纠缠数据链彻底消除了传统机群的通讯延迟，使数千架无人打击机能如单一意识体般协同突防。"
tech_mass_accelerator_3_desc: "超越千兆焦耳门槛的脊柱炮需要整条主力舰龙骨吸收后坐力，但其射出的相对论弹芯足以瞬间洞穿重甲战列舰。"
tech_energy_lance_3_desc: "将快子束流调谐至物质结合能的共振死角，命中的目标装甲将在炽热光柱中直接发生原子级解离。"
tech_arc_emitter_3_desc: "沿局域时空裂隙跳跃的高能电弧更加难以捉摸，能以稳定且冷静的精度穿透厚重的外层防护。"
tech_kinetic_artillery_3_desc: "改进后的分段加速导轨令大型炮塔获得了媲美早期脊柱炮的初速，显著压缩了远距交战的弹道飞行时间。"
tech_torpedoes_4_desc: "在传统高爆战斗部内嵌入微型引力坍缩核心，一旦贴近大型舰船便会在结构内部引发毁灭性的剪切应力。"
tech_energy_torpedoes_3_desc: "经二次聚焦的重子脉冲束流拥有更远的有效射程与更高的装甲穿透效率。"
tech_missiles_6_desc: "具备短距相位抖动能力的新一代导弹能大幅提升在密集点防御火力网中的生存率。"
tech_perdition_beam_2_desc: "通过对泰坦轴向聚焦镜组的全面重铸，灭世光束的充能损耗与能量衰减均已逼近常规物理的理论下限。"
tech_lasers_6_desc: "更短的波长与更陡峭的脉冲前沿，让这代常规激光器在重甲切蚀效率上迈出坚实一步。"
tech_mass_drivers_6_desc: "常温超导线圈与精密电磁阻尼器的普及，使每一座标准炮塔都能以更低的功耗打出更高的动能毁伤。"
tech_plasma_4_desc: "螺旋磁约束环将极热等离子团牢牢锁死在飞行轴线上，大幅削减了能量在中远程飞行中的耗散。"
tech_crystal_armor_3_desc: "经过相位晶格重构的人造水晶在承受贯穿性冲击时会产生微秒级共振分散，虽然如今需要少量合金骨架加固，但其对穿透火力的缓冲效能已远超天然原矿。"
tech_pd_4_desc: "微秒级响应的聚焦光束阵列让点防御系统终于跟上了次世代导弹与鱼雷的突防速度。"
tech_disruptor_4_desc: "微调后的相位波束在穿透外层力场时损耗更低，但仍受限于近距离内急剧衰减的波前稳定性。"
tech_shield_rechargers_2_desc: "低温超导储能环令护盾发生器得以在持续受击的间歇内迅速重构能量包络。"
tech_regenerative_hull_tissue_2_desc: "将仿生修复菌落与惰性纳米丝编织成双层自愈网，使重创主力舰在远离船坞的深空也能更快恢复结构完整。"
tech_aux_fire_control_2_desc: "将弹道预判算法下放至独立火控协处理器后，常规战舰的齐射命中率终于迈过了旧时代的光学极限。"
tech_reactor_booster_4_desc: "通过将额外储能电容并入主配电环路，舰队在尚未掌握暗物质能源前即可稳定驱动全套满级重炮与护盾。"
tech_afterburners_3_desc: "瞬态磁约束喷口允许推进系统在交战期间安全承受更长时间的超频喷射，为大型主力舰赢得宝贵的切入窗口。"
tech_swarmer_missiles_3_desc: "经过相位散布算法重排的饱和齐射群会在拦截窗口前分散为多重虚像，使敌方点防御矩阵在有限的响应时间内难以兼顾所有实弹。"
```

---

### 4.5 Phase 4C 详细规格：突触中继站、古老公理、终局双轨与融合升级（✅ 已封稿）

> **科技阶梯定位**：`普通科技 → Phase 4B 新增两级 → 文灾飞/暗物质科技 ∥ 灵能科技 → Phase 4C 融合升级`（**灵能线原版完全不动**）。  
> **已废弃初稿**：`局部惯性阻尼场`、`强相互作用力解耦弹头`、`因果律偏折核心` 已确认废弃，勿实现。  
> **全局前置规则（1.3）**：**除灵能线不依赖前置外，所有高级科技（含文灾飞 3 阶暗物质与人造龙鳞甲）必须依赖前一级科技**：
> - `tech_dark_matter_deflector` ← **`tech_shields_7`**
> - `tech_dragon_armor`（下放危机 3 级）← **`tech_ship_armor_7`**
> - `tech_dark_matter_power_core` ← **`tech_zero_point_power_3`**
> - `tech_dark_matter_propulsion` ← **`tech_thrusters_6`**
> - ⚠️ **Codex 避坑**：`add_cosmogenesis_level_3_perks` 原版直接调用 `add_research_option` 会无视前置强行弹出科技卡；实装时须先检查 `has_technology` 满足前一级后再发放选项（或改为满足危机 3 级 + 前置后按权重正常抽取）。
>
> **v4.6.2 源码实测修复（1.2）**：
> - 原版 `02_scripted_variables_component_cost.txt` 中 T5 超级护盾与 T7 灵能护盾均按 **`0.50%/天`** 线性回复，唯独 T6 暗物质偏导护盾中/大槽偏低（`L6` 仅 `0.28%/天`，低于 T5 `11.70/天`）：
>   - `@regen_S6` = `1.625`（维持）
>   - `@regen_M6`：`4.06` → **`4.875`**（`975 × 0.50%`）
>   - `@regen_L6`：`8.125` → **`14.625`**（`2925 × 0.50%`）
> - 原版 `jump_drive_cooldown`（`-50%` 伤害 / `-50%` 航速）为硬编码静态修正，无百分比缩减修正名，`disable_jump_drive_cooldown_malus` 仅为布尔旗标；因此 `微型空间信标` 采用**纯原生方案**。
> - 原版未使用 `@armor_L7 = 3600`（无灵能甲），本节 `暗物质灵能鳞甲` 正式启用该档位。
> - `tech_psionic_shield` 的 `technology_swap`（含格式塔与 `tech_psionic_shield_shroud_forged` 虚境铸就）共享同一底层科技 ID `tech_psionic_shield`；且 `v4.6.2` 灵能装备常通过 `astral_rifts_3_events.txt`、`shroud_forged_events.txt`、`distant_stars_events_1.txt` 与 `shroud_events.txt` **零散单件获取**，故互斥**必须逐槽判 `has_technology = tech_psionic_*`**，禁止判飞升/起源！

#### (1) `突触中继站` 原地升级链（3 颗建筑科技，每球限 1 座、仅加成自身、不烧人）
> 统一限制：`planet_limit = 1`，禁建于 `pc_cosmogenesis_world`；高阶原地覆盖低阶（不叠加），无全帝国修正。科技名与描述按原版惯例直接复用 `$building_lathe_subrelay*$`。

| 阶位 / 建筑 & 科技 Key | 中文名 / 英文名 | 学科 / 点数 | 前置条件 | 本星球效果（覆盖上阶） | 造价与维护建议 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** `building_lathe_subrelay`<br>`tech_lathe_subrelay` | **突触中继站**<br>*Synaptic Sub-Relay* | 物理 / 计算 · T5 · **`30,000`** | `tech_cosmogenesis_world` | 三科研究岗位 **`+8%`**、凝聚力 **`+5%`**、`超然逻辑 +2` | 造价：合金 + 水晶 + `advanced_logic`<br>维护：`energy = 10` |
| **T2** `building_lathe_subrelay_2`<br>`tech_lathe_subrelay_2` | **分布式突触阵列**<br>*Distributed Synaptic Array* | 物理 / 计算 · T5 · **`45,000`** | 危机 **3 级+** & `tech_lathe_subrelay` | 三科研究岗位 **`+15%`**、凝聚力 **`+8%`**、`超然逻辑 +5`、研究岗位维护 **`-5%`** | 造价：合金 + `advanced_logic` + 少量暗物质<br>维护：`energy = 20`、`rare_crystals = 1` |
| **T3** `building_lathe_subrelay_3`<br>`tech_lathe_subrelay_3` | **矢量逻辑枢机**<br>*Vector Logic Nexus* | 物理 / 计算 · T5 · **`65,000`** | 危机 **4 级+** & `tech_lathe_subrelay_2` | 三科研究岗位 **`+22%`**、凝聚力 **`+10%`**、`超然逻辑 +10`、研究岗位维护 **`-10%`**、安定度 **`+5`** | 造价：合金 + `advanced_logic` + `sr_dark_matter`<br>维护：`energy = 35`、`sr_dark_matter = 1` |

#### (2) 古老公理补完（3 颗，前置绑定《正名辩论》胜利旗标 + 对应科技前置）
| # / Key | 中文名 / 英文名 | 学科 / 点数 | 完整前置条件 | 精确效果 |
| :--- | :--- | :--- | :--- | :--- |
| 1 `tech_cosmo_logic_index` | **超然逻辑递归索引**<br>*Recursive Logic Indexing* | 物理 / 计算 · **`40,000`** | 持有 `cosmo_proved_equal_to_@from` + `tech_cosmogenesis_world` + **危机 3 级+** | 全帝国 `超然逻辑` 产出 **`+15%`** |
| 2 `tech_cosmo_archival_gloss` | **典籍注疏学**<br>*Archival Glossology* | 社会 / 治国方略 · **`30,000`** | 持有 `cosmo_proved_equal_to_@from` + **已掌握任意 1 项 `tech_fe_*` 建筑科技** | `tech_fe_*` 建筑维护 **`-15%`**、研究岗位维护 **`-10%`** |
| 3 `tech_cosmo_micro_beacon` | **微型空间信标**<br>*Micro-Spatial Beacon* | 工程 / 宇航 · **`45,000`** | 持有 `cosmo_proved_equal_to_@from` + **`tech_jump_drive_1`** | **A 槽（纯原生）**：`ship_jumpdrive_cooldown_mult = -0.25`、`ship_ftl_jumpdrive_range_mult = 0.25`、`ship_windup_mult = -0.20` |

#### (3) L2-丙：文灾飞同级平替（7 颗，**逐槽 `has_technology` 互斥**、零泽珞、完全同效）
> **互斥实现规则（方案一）**：每颗平替科技卡同时设置 `potential = { ... NOT = { has_technology = 对应灵能科技 } }` 与权重归零双保险；若玩家先研出平替后又零散取得对应灵能科技，**不强删已研平替**，改为将平替与原版灵能的 `upgrades_to` 均指向对应 L3 融合组件（`预知接口` 平替无 L3 融合时则保留过渡），确保永不空槽、不炸档。耗 **`sr_dark_matter`**（不耗泽珞），均价 **`60,000 ~ 70,000`** 点，统一前置：**危机 4 级**（`crisis_cosmogenesis_level_4`）+ 对应前一级科技。

| # / Key | 中文名 / 英文名 | 互斥原版灵能 ID | 强制前一级前置 | 精确参数（100% 对齐对应原版灵能，零泽珞） |
| :--- | :--- | :--- | :--- | :--- |
| 1 `tech_cosmo_eq_shield` | **高维拓扑护盾**<br>*Topological Deflectors* | `tech_psionic_shield` | `tech_dark_matter_deflector` | L 盾 `3,600` / 硬化 `0.05` / 回复 `18.0/天` |
| 2 `tech_cosmo_eq_drive` | **奇点折叠跃迁引擎**<br>*Singularity Fold Drive* | `tech_psi_jump_drive_1` | `tech_jump_drive_1` | 射程 `+50%` / 前摇 `-80%` / 脱离 `+2` |
| 3 `tech_cosmo_eq_computer` | **预测性量子火控**<br>*Predictive Quantum Computers* | `tech_precognition_interface` | `tech_combat_computers_3` 或 `autonomous` | 与 `PRECOG` 全部 8 舰型电脑完全同参数 |
| 4 `tech_cosmo_eq_craft` | **超维自律机群**<br>*Transdimensional Drone Swarm* | `tech_psionic_bombers` | `tech_strike_craft_4` | `5–13` / CD `2.3` / 盾 `35` / 血 `13` / 闪 `0.90` / 追 `0.35` / `size_dmg 0.1` / 穿盾 `100%` / 伤甲 `150%` / 速 `800` |
| 5 `tech_cosmo_eq_lightning` | **真空击穿电弧**<br>*Vacuum-Breakdown Arc* | `tech_psionic_lightning` | 危机 **4 级+**（不卡野怪云雷） | L `1–139` / CD `23.5` / 射 `70` / 双穿 `100%` / 追 `0.30` / 等价 `ship_terrify` 恐惧（系统震荡）特效 |
| 6 `tech_cosmo_eq_disruptor` | **高阶相位裂解炮**<br>*High-Order Phase Disruptor* | `tech_psionic_disruptor` | `tech_disruptor_4` | S `1–25` / M `1–62` / 双穿 `80%` / 伤盾 `125%` / 等价降射速 `-20%` & 盾回 `-35%` |
| 7 `tech_cosmo_eq_torpedo` | **畸变引力鱼雷**<br>*Distortion Gravity Launcher* | `tech_zro_launcher` | `tech_energy_torpedoes_3` | G `130–280` / CD `150` / 射 `120` / 伤船 `175%` / 伤甲 `150%` / 双穿 `50%` / `size_dmg 0.20` |

#### (4) 灵能样品桥接科技：`灵能逆向通解`（1 颗，解决零散获取灵能卡的融合准入）
| Key | 中文名 / 英文名 | 学科 / 点数 | 触发前置条件 | 效果 |
| :--- | :--- | :--- | :--- | :--- |
| `tech_cosmo_psi_bridge` | **灵能逆向通解**<br>*Psionic Cross-Domain Synthesis* | 物理 / 力场 · T5 · **`50,000`**（`is_rare = yes`） | `ap_cosmogenesis` + **危机 4 级+** + **已拥有任意 1 项灵能装备科技**（`shield / psi_jump_drive_1 / precognition_interface / bombers / lightning / disruptor / zro_launcher`） | 放行**全部 9 颗 L3 融合科技**的研究资格（各融合科技仍须满足对应的**前一级非灵能前置**，且组件仍双耗 `sr_dark_matter + sr_zro`） |

#### (5) L3：「文灾飞 × 灵能」融合升级（9 颗：原文灾独占上位 3 颗 + 原灵能独占上位 6 颗）
> 统一门槛：**危机 4 级**（`crisis_cosmogenesis_level_4`，**危机 5 级留作后续专属设计**）（`is_rare = yes`，`65,000 ~ 70,000` 点），组件双耗 **`sr_dark_matter + sr_zro`**；前置写法为 **`对应前一级非灵能科技` + `（对应灵能科技 OR tech_cosmo_psi_bridge）`**。

| 组别 | # / Key | 中文名 / 英文名 | 前置（非灵能部分） | 精确数值锚点（克制精进） | 保留特效 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **原文灾<br>上位** | 1 `tech_cosmo_psi_armor` | **暗物质灵能鳞甲**<br>*Dark-Matter Psi Plating* | `tech_dragon_armor` | L 甲 **`3,600`**（启用 `@armor_L7`，原龙鳞 `2,925`）、硬化 `0.05`（不变） | — |
| **原文灾<br>上位** | 2 `tech_cosmo_psi_reactor` | **奇点灵能反应堆**<br>*Singularity Psi Core* | `tech_dark_matter_power_core` | 战列功率 **`2,200`**（原暗物质堆 `2,000`，`+10%`；其余舰级按比缩放） | — |
| **原文灾<br>上位** | 3 `tech_cosmo_psi_thruster` | **暗物质灵能推进器**<br>*Psi-Vector Dark Thrusters* | `tech_dark_matter_propulsion` | `ship_base_speed_mult = 1.40`（原 `1.25`）、闪避 `22 / 18 / 14 / 10 / 5 / 0` | — |
| **原灵能<br>上位** | 4 `tech_cosmo_psi_shield` | **暗物质灵能偏导场**<br>*Dark-Matter Psi Deflector* | `tech_psionic_shield` 或 `tech_cosmo_eq_shield`（或有桥接+`tech_dark_matter_deflector`） | L 盾 **`3,850`**（原 `3,600`）、硬化 `0.05`（不变）、回复 **`20.0/天`**（原 `18.0`） | — |
| **原灵能<br>上位** | 5 `tech_cosmo_psi_drive` | **奇点灵能跃迁引擎**<br>*Singularity Psi Jump Drive* | `tech_psi_jump_drive_1` 或 `tech_cosmo_eq_drive`（或有桥接+`tech_jump_drive_1`） | 射程 **`+60%`**（原 `+50%`）、前摇 **`-82%`**（原 `-80%`）、脱离 `+2`、`ship_jumpdrive_cooldown_mult = -0.10` | — |
| **原灵能<br>上位** | 6 `tech_cosmo_psi_craft` | **超维灵能打击机群**<br>*Transdimensional Psi-Bombers* | `tech_psionic_bombers` 或 `tech_cosmo_eq_craft`（或有桥接+`tech_strike_craft_4`） | `6–14` / CD `2.3` / 追踪 `0.40`、盾 `40` / 血 `14`、闪避 `0.90`、`size_dmg 0.10`、速 `800` | `100%` 穿盾、`150%` 伤甲 |
| **原灵能<br>上位** | 7 `tech_cosmo_psi_lightning` | **奇点灵能雷霆**<br>*Singularity Psi-Lightning* | `tech_psionic_lightning` 或 `tech_cosmo_eq_lightning`（或有桥接+危机 4+） | L 槽 `1–150`（原 `1–139`）、CD **`23.0`**（原 `23.5`）、射程 **`75`**（原 `70`）、追踪 `0.30` | 双穿 `100%` + `ship_terrify` |
| **原灵能<br>上位** | 8 `tech_cosmo_psi_disruptor` | **相位灵能裂解炮**<br>*Phase Psi-Disruptor* | `tech_psionic_disruptor` 或 `tech_cosmo_eq_disruptor`（或有桥接+`tech_disruptor_4`） | S `1–27` / M `1–67`（原 `25`/`62`）、双穿 `80%`（不变）、伤盾 `125%` | `psionic_disruptor_anti_fire_rate` |
| **原灵能<br>上位** | 9 `tech_cosmo_psi_torpedo` | **畸变泽珞发射器**<br>*Warped Zro Launcher* | `tech_zro_launcher` 或 `tech_cosmo_eq_torpedo`（或有桥接+`tech_energy_torpedoes_3`） | G 槽 **`140–300`**（原 `130–280`）、CD **`148`**（原 `150`）、射程 `120`、伤船 `175%`、伤甲 `150%`、双穿 `50%`、`size_dmg 0.20` | 原版穿盾/甲比例 |

#### (6) 4C 全部简中风味描述定稿
```yaml
# 突触中继站 T1-T3（科技复用 $building_lathe_subrelay*_desc$）
building_lathe_subrelay: "突触中继站"
building_lathe_subrelay_desc: "将殖民地行政与科研网络中的冗余算力周期接入突触凝炼机的边缘队列，在不消耗人口的前提下为帝国提供稳定而克制的超然逻辑产出。"
building_lathe_subrelay_2: "分布式突触阵列"
building_lathe_subrelay_2_desc: "经由超空间相位同步，各研究设施被编织为一座协同运转的分布式阵列，显著降低了跨设施调度时的计算损耗与维护开销。"
building_lathe_subrelay_3: "矢量逻辑枢机"
building_lathe_subrelay_3_desc: "利用负空间向量在本地完成预计算校验，仅向主凝炼机回传压缩后的结果。维度划分在进一步推高单星算力的同时，也隔绝了绝大部分网络波动干扰。"

# 古老公理补完（3 颗）
tech_cosmo_logic_index_desc: "将档案库的嵌套索引架构引入现行推演协议，使过往实验的中间结论得以反复递归调用，从同等计算规模中提取出更高密度的超然逻辑。"
tech_cosmo_archival_gloss_desc: "通过对失落时代底层操作规程的重新注释与简化，大量冗余的能量校验步骤得以剔除，古老设施的日常维护成本随之回归理性区间。"
tech_cosmo_micro_beacon_desc: "集成于主力舰辅助舱段的缩微跃迁信标可在跳跃抵达瞬间建立稳定的空间参照锚点，显著压缩蓄能前摇与跃迁后的重整冷却周期。"

# L2-丙 文灾飞同级平替（7 颗，零泽珞）
tech_cosmo_eq_shield_desc: "通过多层高维拓扑场模拟出接近虚境屏障的偏折曲面，无需泽珞介质即可达到与灵能护盾比肩的防护与重构效能。"
tech_cosmo_eq_drive_desc: "利用局部奇点曲率在出发与抵达坐标间强行折叠时空路径，使舰队在缺少灵能领航员的情况下依然能够实现同等尺度的远距跃迁。"
tech_cosmo_eq_computer_desc: "依托分布式量子推演节点对战场概率分布实施实时收敛，其火控预判精度已足以与传说中的预知接口相匹敌。"
tech_cosmo_eq_craft_desc: "这些搭载自律谐振弹头的无人打击机专为针对主力舰结构薄弱处而设计，目标体量越大，齐射引发的连锁共振便越为剧烈。"
tech_cosmo_eq_lightning_desc: "沿局域真空击穿通道释放的高能脉冲可直接绕过常规护盾与装甲，并在命中瞬间令敌方舰载控制回路与船员神经同时陷入震荡。"
tech_cosmo_eq_disruptor_desc: "精密校准的相位束流可无视绝大多数常规防护直抵船体内部，并在击穿瞬间定向干扰敌舰武器阵列的同步发射循环。"
tech_cosmo_eq_torpedo_desc: "包裹在畸变引力壳层中的高能弹体可在多重相位间无损穿过护盾，并于接触实体舰壳的一瞬释放出急剧放大的剪切破坏。"

# 桥接科技（1 颗）
tech_cosmo_psi_bridge_desc: "哪怕仅掌握一件虚境造物的运作样本，其底层展现出的非定域共振规律也足以被抽象为通用的数学框架。通过将这份孤立的灵能观测数据逆向推广至全谱系装备，我们得以在不依赖更多虚境馈赠的前提下，独立推演出暗物质与灵能的融合构型。"

# L3 文灾飞 × 灵能融合升级（9 颗）
tech_cosmo_psi_armor_desc: "将灵能共振纹路刻入人造龙鳞的晶界夹层后，受击瞬间的冲击能量可在物质与亚空间两侧同步耗散，使复合装甲在防护上限上终于与灵能护盾并驾齐驱。"
tech_cosmo_psi_reactor_desc: "借由船员的灵能场替暗物质约束腔承担部分稳定性校准，反应堆得以在更逼近奇点阈值的工况下持续输出高密度能源。"
tech_cosmo_psi_thruster_desc: "暗物质喷流在亚空间灵能锚点的牵引下消除了大质量舰体转向时的惯性滞后，赋予主力舰队远超经典力学极限的切入速度。"
tech_cosmo_psi_shield_desc: "在灵能护盾外缘叠合一层暗物质偏导场，可将高能冲击均匀分散至更宽的相位频段，使力场在持续承压状态下仍能保持更快的重构速率。"
tech_cosmo_psi_drive_desc: "借由暗物质约束腔收束船员散逸的灵能投射，时空撕裂窗口得以向更深邃的星区延伸，同时将跃迁蓄能与冷却损耗压制至全新下限。"
tech_cosmo_psi_craft_desc: "为灵能轰炸机覆以微型暗物质偏导外壳后，这支专司反主力舰作战的机群在密集点防御火力网中获得了更稳固的突防与存续能力。"
tech_cosmo_psi_lightning_desc: "利用暗物质引力透镜对灵能电弧实施二次聚焦，心灵能量的有效射程与收束效率得以同步提升，命中瞬间引发的认知震荡亦更为剧烈。"
tech_cosmo_psi_disruptor_desc: "经暗物质相位调制的灵能光矛在穿透船体装甲时衰减更低，可在维持武器系统瘫痪效应的前提下打出更具破坏力的精确解离。"
tech_cosmo_psi_torpedo_desc: "在泽珞弹丸内部封入压缩暗物质核心，使弹体在多重现实间相移穿盾的同时，于触及大型舰体结构的瞬间释放出叠加的引力剪切应力。"
```

---

### 4.6 Phase 4D · 切片 1：暗物质工程区与 A/B/C 生产转化闭环（✅ 已封稿）

> **设计原则**：前端专属专精 **`zone_cosmo_dark_matter`** 置于**危机 1 级**，作为所有暗物质建筑与后续堕落平替的前端；**严格要求前置科技解锁**。  
> **v4.6.2 引擎备注**：
> - `starbase_buildings` 单座星堡同种硬上限为 1；**A 线必须使用 `starbase_modules`**（单座星堡最多堆叠 6 槽）。
> - `v4.6.2` 建筑 `resources.produces` 原生支持 `trigger = { owner = { NOT = { has_deficit = sr_dark_matter } } }`（见 `04_manufacturing_buildings.txt`），C 线全系无需月度脚本，缺暗物质自动停产防白嫖。
> - `v4.6.2` 市场基准价（`00_strategic_resources.txt`）：能量/矿 = `1`、合金 = `4`、气/晶/尘 = `10`、暗物质/泽珞/活体金属 = `20`。本节已做**防无限套利校算**（B 线 T3 最低成本 `16.0` 信用/DM > C1 净产出 `14.5` 信用/DM）。

#### (1) 前端专属区划专精：`暗物质工程区`（危机 1 级）
| Key | 中文名 / 英文名 | 学科 / 点数 / 前置 | 挂载范围与区划功能 |
| :--- | :--- | :--- | :--- |
| `tech_cosmo_dark_matter_zone`<br>`zone_cosmo_dark_matter` | **暗物质工程区**<br>*Dark-Matter Engineering Zone* | 物理 / 粒子 · T5 · **`16,000`**<br>`ap_cosmogenesis`（危机 **1 级**） | • `zone_sets = { urban arcology nexus hive ring_world }`（普通/理想城/机械/蜂巢/环世界全通吃，零改原版 `00_zone_slots.txt`）<br>• `included_building_sets = { cosmo_dark_matter fallen_empire }`（放暗物质建筑 + 原版堕落建筑 + 后续平替）<br>• `zone_building_slots_add = 3`、`planet_housing_add = 200`（随区划补住房）<br>• **`foundry_jobs_bonus_workforce_mult = 0.10`**、`artisan_jobs_bonus_workforce_mult = 0.10`、`researcher_jobs_bonus_workforce_mult = 0.10`（纯正岗效，**不用** `district_automated_workforce` 以免吃不到人口岗效加成！）<br>• `planet_jobs_worker_produces_mult = 0.08`、`planet_building_build_speed_mult = 0.25`、`planet_buildings_upkeep_mult = -0.10` |

#### (2) A 线：黑洞恒星基地**模块**（`starbase_modules`，单洞可堆叠 6 槽，已加强高阶效率梯度）
| 阶位 / 科技 Key | 中文名 / 英文名 | 危机 / 严格前置 | 单模块产出 (`sr_dark_matter`) | 6 槽满配 | 维护（效率） | 建造成本 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** `tech_cosmo_bh_dm_1` | **奇点引力汲取阵列**<br>*Singularity Gravity Tap* | 危机 **1 级**<br>`tech_cosmo_dark_matter_zone` + `tech_mine_dark_matter` | **`+2 / 月`** | `+12 / 月` | `10 电`（`5.0` 电/DM） | `150 合金` |
| **T2** `tech_cosmo_bh_dm_2` | **事件视界虹吸模块**<br>*Event-Horizon Siphon* | 危机 **2 级**<br>`tech_cosmo_bh_dm_1` | **`+5 / 月`** | `+30 / 月` | `20 电`（`4.0` 电/DM） | `250 合金 + 25 水晶` |
| **T3** `tech_cosmo_bh_dm_3` | **高维黑洞萃取阵**<br>*Hyperdimensional Hole Extractor* | 危机 **3 级**<br>`tech_cosmo_bh_dm_2` | **`+10 / 月`** | `+60 / 月` | `30 电`（`3.0` 电/DM） | `400 合金 + 40 水晶 + 400 超然逻辑` |

#### (3) B 线：星球建筑「奇点冷凝器」（`cosmo_dark_matter` 专精内可堆叠，已加强高阶效率梯度并校验防套利）
| 阶位 / Key | 中文名 / 英文名 | 危机 / 严格前置 | 单座产出 (`sr_dark_matter`) | 维护（折算信用/DM） | 建造成本 / 建时 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** `tech_cosmo_dm_condenser_1`<br>`building_cosmo_dm_condenser_1` | **奇点冷凝器**<br>*Singularity Condenser* | 危机 **2 级**<br>`tech_cosmo_dark_matter_zone` + `tech_mine_dark_matter` | **`+2 / 月`** | `30 电 + 10 矿`（`20.0`） | `300 合金 + 50 水晶`（`480d`） |
| **T2** `tech_cosmo_dm_condenser_2`<br>`building_cosmo_dm_condenser_2` | **临界暗物质合成仪**<br>*Sub-Critical Matter Synthesizer* | 危机 **3 级**<br>`tech_cosmo_dm_condenser_1` | **`+5 / 月`** | `60 电 + 30 矿`（`18.0`） | `500 合金 + 100 水晶 + 400 超然逻辑`（`600d`） |
| **T3** `tech_cosmo_dm_condenser_3`<br>`building_cosmo_dm_condenser_3` | **高维质能凝聚阵**<br>*Hyper-Mass Condensation Array* | 危机 **4 级**<br>`tech_cosmo_dm_condenser_2` | **`+9 / 月`** | `94 电 + 40 矿 + 1 气`（`16.0`） | `800 合金 + 150 气 + 800 超然逻辑`（`720d`） |

#### (4) C 线：暗物质逆向转化（固定产出、无切换法令，断供自动停产）
| 阶位 / Key | 中文名 / 英文名 | 危机 / 严格前置 | 单座维护 / 造价 | 单座固定产出 |
| :--- | :--- | :--- | :--- | :--- |
| **C1** `tech_cosmo_dm_conv_1`<br>`building_cosmo_dm_transmuter` | **质能析出炉**<br>*Mass-Energy Transmuter* | 危机 **2 级**<br>`tech_cosmo_dark_matter_zone` + `tech_cosmo_dm_condenser_1` | **`1 DM + 10 电`**<br>`300 合金 + 50 气` | `energy +10`、`alloys +2.5`、`气/晶/尘各 +0.15`（净 `14.5` 信用/DM `< 16.0`） |
| **C2** `tech_cosmo_dm_conv_2`<br>`building_cosmo_dm_catalyzer` | **演算催化仪**<br>*Inference Catalyzer* | 危机 **3 级**<br>`tech_cosmo_dm_conv_1` | **`2 DM + 20 电`**<br>`500 合金 + 100 水晶 + 400 超然逻辑` | **三科各 `+20`**、`advanced_logic +4` |
| **C3** `tech_fe_fabricator_3`<br>`building_cosmo_hyper_fabricator` | **超维异质制造机**<br>*Hyper-Dimensional Fabricator* | 危机 **4 级** · **`70,000`**<br>**`tech_fe_fabricator_2`（次元制造机）** | **`150 电 + 10 合金 + 4 DM`**<br>`3,000 合金 + 600 稀有`（原地升级自 `次元制造机`） | **`气/晶/尘各 +40` + `泽珞 +12` + `活体金属 +10` + `纳米 +15`**（净耗 DM，对齐失落 3 阶高产比） |

#### (5) 4D · 切片 1 全部简中风味描述定稿
```yaml
tech_cosmo_dark_matter_zone_desc: "专为承载暗物质设施与失落时代建筑规划的高能工业分区。集约化的稳态配电与协同调度不仅压低了建筑群的维护负担，亦显著提升了区划内核心生产与科研岗位的综合效率。"
zone_cosmo_dark_matter_desc: "$tech_cosmo_dark_matter_zone_desc$"

tech_cosmo_bh_dm_1_desc: "在黑洞吸积盘外缘布设轻量化引力捕获阵列，利用事件视界边缘的潮汐剪切力持续分离出微量的游离暗物质。"
tech_cosmo_bh_dm_2_desc: "经由相位锁定的高维导管可伸入更接近史瓦西半径的极限轨道，使黑洞周边的暗物质萃取效率成倍跃升。"
tech_cosmo_bh_dm_3_desc: "通过局部折叠黑洞周围的时空曲率，整座星堡得以直接从引力井深处抽取高纯度暗物质——代价是整条恒星基地电网都必须为此长期满载。"

tech_cosmo_dm_condenser_1_desc: "即便远离黑洞，在强约束腔体内人工制造瞬态微奇点仍能析出少量暗物质。虽然耗能不菲，却让帝国不再完全受制于星图上的天然矿脉。"
tech_cosmo_dm_condenser_2_desc: "改进后的约束脉冲序列显著延长了微奇点的存续窗口，以成倍攀升的重子物质与电力投入换取更加可观的稳定产出。"
tech_cosmo_dm_condenser_3_desc: "在常规星球地表维持逼近宏观尺度的暗物质相变矩阵已是重子工程学的极限尝试；只要电网与原料不断，整颗工业星便可化作人造的暗物质源泉。"

tech_cosmo_dm_conv_1_desc: "将捕获的暗物质反向坍缩为能量、合金与基础战略原料，可使黑洞矿脉的多余产出直接并入帝国的常规工业循环。"
tech_cosmo_dm_conv_2_desc: "把微量暗物质注入实验与计算回路作为非线性催化剂，不仅能同步推进基础学科推演，亦可在不消耗人口的前提下稳定补充超然逻辑。"
tech_fe_fabricator_3_desc: "在次元制造机的既有框架内引入高纯度暗物质驱动微奇点，物质重组的维度限制被进一步打破——只要暗物质补给不断，泽珞、活体金属与纳米集群皆可按需析出。"
```

---

### 4.7 Phase 4D · 切片 2：基础资源型堕落建筑「量产平替」双阶（10 颗，✅ 已封稿）

> **设计原则**：全部归属 `cosmo_dark_matter` 建筑池，在 `zone_cosmo_dark_matter`（暗物质工程区）内**无 `planet_limit = 1` 自由堆叠**，T1 原地升级至 T2。  
> **真实岗位规范**：**严禁做成纯无人口建筑**，全部提供真实岗位（自动适配格式塔/蜂巢/机械无人机），完整吃满人口特质、岗效、领导与稳定度加成。  
> **v4.6.2 精确 `inline_script` 备注**：`jobs/technicians_add`、`jobs/miners_add`、`jobs/farmers_add`、`jobs/factory_add`、`jobs/foundry_add`（对标原版 `@fe_jobs = 600`）。  
> **严格前置规范**：
> - **T1**（`35,000` 点，造价 `800 合金 + 150 稀有 + 400 超然逻辑`，`600d`）：`tech_cosmo_dark_matter_zone` + 对应原版 `tech_fe_*_1`；真实岗位 **`400`**（`@building_static_jobs_high`）。
> - **T2**（`50,000` 点，造价 `1,400 合金 + 300 稀有 + 800 超然逻辑`，`720d`）：**`平替 1 阶` + 对应原版 `tech_fe_*_2`**；真实岗位 **`500`**（仍低于正统 `@fe_jobs = 600`）。

| # / 建筑 Key（T1 / T2） | 科技 Key（T1 / T2） | 严格前置（T1 / T2） | T1（`400` 岗 + 产出 / 维护） | T2（`500` 岗 + 产出 / 维护） |
| :--- | :--- | :--- | :--- | :--- |
| 1 `building_cosmo_sub_singularity`<br>`building_cosmo_sub_singularity_2` | `tech_cosmo_sub_singularity`<br>`tech_cosmo_sub_singularity_2` | T1：`zone` + `tech_fe_singularity_1`<br>T2：`sub_singularity` + `tech_fe_singularity_2` | `jobs/technicians_add = 400`<br>`energy = 25`｜`3 合金 + 0.25 DM` | `jobs/technicians_add = 500`<br>`energy = 80`｜`5 合金 + 0.5 DM` |
| 2 `building_cosmo_sub_mine`<br>`building_cosmo_sub_mine_2` | `tech_cosmo_sub_mine`<br>`tech_cosmo_sub_mine_2` | T1：`zone` + `tech_fe_mine_1`<br>T2：`sub_mine` + `tech_fe_mine_2` | `jobs/miners_add = 400`<br>`minerals = 15`｜`20 电 + 3 合金` | `jobs/miners_add = 500`<br>`minerals = 60`｜`35 电 + 5 合金` |
| 3 `building_cosmo_sub_farm`<br>`building_cosmo_sub_farm_2` | `tech_cosmo_sub_farm`<br>`tech_cosmo_sub_farm_2` | T1：`zone` + `tech_fe_nourishment_1`<br>T2：`sub_farm` + `tech_fe_nourishment_2` | `jobs/farmers_add = 400`<br>`food = 12`｜`18 电 + 3 合金` | `jobs/farmers_add = 500`<br>`food = 60`｜`32 电 + 5 合金` |
| 4 `building_cosmo_sub_goods`<br>`building_cosmo_sub_goods_2` | `tech_cosmo_sub_goods`<br>`tech_cosmo_sub_goods_2` | T1：`zone` + `tech_fe_affluence_1`<br>T2：`sub_goods` + `tech_fe_affluence_2` | `jobs/factory_add = 400`<br>`consumer_goods = 8`｜`24 电 + 3 合金` | `jobs/factory_add = 500`<br>`consumer_goods = 18`｜`40 电 + 5 合金` |
| 5 `building_cosmo_sub_forge`<br>`building_cosmo_sub_forge_2` | `tech_cosmo_sub_forge`<br>`tech_cosmo_sub_forge_2` | T1：`zone` + `tech_fe_forge_1`<br>T2：`sub_forge` + `tech_fe_forge_2` | `jobs/foundry_add = 400`<br>`alloys = 6`｜`25 电 + 3 合金` | `jobs/foundry_add = 500`<br>`alloys = 14`｜`45 电 + 5 合金` |

#### 本地化文本定稿（科技直接复用 `$building_cosmo_sub_*$` / `$building_cosmo_sub_*_desc$`）
```yaml
building_cosmo_sub_singularity: "缩微型奇点电站"
building_cosmo_sub_singularity_desc: "放弃对全尺寸奇点核心的极致追求，转而采用便于批量装配的降频稳态模型。虽然单座发电量远不及正统失落奇点，却可通过标准运维岗位与规模效应填平高耗能星区的电网缺口。"
building_cosmo_sub_singularity_2: "稳态奇点电站阵列"
building_cosmo_sub_singularity_2_desc: "依托四级奇点的逆向参数对缩微炉芯实施重校准，并联的谐振腔大幅抬升了单座电站的净功率输出，同时维持着可批量复制的工程冗余。"

building_cosmo_sub_mine: "次元采掘矩阵"
building_cosmo_sub_mine_desc: "将失落时代的维度采掘协议简化为标准模块化钻阵，辅以驻场技师实时校准，可在远离富矿脉的地表稳定析出均质工业矿物。"
building_cosmo_sub_mine_2: "高维采掘矩阵"
building_cosmo_sub_mine_2_desc: "将二阶失落矿业的深层空间锚定技术压缩入量产框架，扩容后的采掘队列与驻场技师协同运作，使单座设施足以媲美整片传统矿业区。"

building_cosmo_sub_farm: "分子合成农场"
building_cosmo_sub_farm_desc: "拆解营养综合体的精密微生态回路后，保留了最稳定的有机分子拼装流程。其产物虽缺乏自然风味，却足以配合常规农务岗位在极小占地内支撑庞大的工业人口。"
building_cosmo_sub_farm_2: "高阶分子合成农场"
building_cosmo_sub_farm_2_desc: "引入营养中心的闭环微生态合成模板后，有机质拼装的损耗率大幅下降，高密度产能为大规模工业殖民地免除了粮食后顾之忧。"

building_cosmo_sub_goods: "量产物质复制站"
building_cosmo_sub_goods_desc: "在保留失落级分子复制原理的前提下放宽了精度冗余，由技工与半自动化流水线协同运转，有效缓解大型殖民地的消费品压力。"
building_cosmo_sub_goods_2: "高通量物质复制站"
building_cosmo_sub_goods_2_desc: "借鉴繁盛中心的并行重组协议，流水线如今能够以更高的稳定通量直接输出成品质地均一的日用物资，显著分担技工岗位的负荷。"

building_cosmo_sub_forge: "高频纳米铸造阵"
building_cosmo_sub_forge_desc: "以简化的纳米集群阵列取代正统铸造厂中昂贵的谐振核心，虽无法达到单座极致效率，却可通过与冶金岗位协同并在星区内密集堆叠，为舰队扩编提供稳定的合金供给。"
building_cosmo_sub_forge_2: "协同纳米铸造阵"
building_cosmo_sub_forge_2_desc: "将纳米铸造厂的核心排布简化为可堆叠模块并接入高阶冶金调度，单座铸造阵在保留真实岗位增益的同时已具备主力舰队级的持续合金产出。"
```

---

### 4.8 Phase 4D · 切片 3A：核心功能型堕落建筑平替双阶（8 颗，✅ 已封稿）

> **统一规则**：全部归属 `cosmo_dark_matter` 建筑池，在 `zone_cosmo_dark_matter`（暗物质工程区）内**无 `planet_limit = 1` 自由堆叠**，T1 原地升级至 T2；全部提供真实岗位（适配格式塔/蜂巢/机械）。  
> **严格前置**：
> - **T1**（`35,000` 点，造价 `800 合金 + 150 稀有 + 400 超然逻辑`，`600d`）：`tech_cosmo_dark_matter_zone` + 对应原版 `tech_fe_*_1`
> - **T2**（`50,000` 点，造价 `1,400 合金 + 300 稀有 + 800 超然逻辑`，`720d`）：`平替 1 阶` + 对应原版 `tech_fe_*_2`
> *(注：`building_fe_temple_1/2` 天国圣所/圣堂系唯心版 `tech_fe_administration_1/2` 替换，由 `协理政务厅 → 广域统筹署` 统一覆盖；实装前 Codex 在 `13_fallen_empire_buildings.txt` 复核 `fe_clinic` 非蜂巢端对应岗位脚本名。)*

| # / 建筑 Key（T1 / T2） | 科技 Key（T1 / T2） | 对标原版 `tech_fe_*` | T1（岗位 / 产出 / 维护） | T2（岗位 / 产出 / 维护） |
| :--- | :--- | :--- | :--- | :--- |
| 1 `building_cosmo_sub_lab`<br>`building_cosmo_sub_lab_2` | `tech_cosmo_sub_lab`<br>`tech_cosmo_sub_lab_2` | `tech_fe_lab_1 / 2`<br>（量子创新枢纽 → 超然创新部） | `jobs/researchers_add = 150`<br>`20 电 + 3 合金` | `jobs/researchers_add = 300` + 三科各 `+8`<br>`35 电 + 5 合金` |
| 2 `building_cosmo_sub_assembly`<br>`building_cosmo_sub_assembly_2` | `tech_cosmo_sub_assembly`<br>`tech_cosmo_sub_assembly_2` | `tech_fe_assembly_1 / 2`<br>（机器人生产节点 → 量子生产中心） | `jobs/roboticist_add = 100`<br>`25 电 + 3 合金` | `jobs/roboticist_add = 220`<br>`45 电 + 5 合金` |
| 3 `building_cosmo_sub_clinic`<br>`building_cosmo_sub_clinic_2` | `tech_cosmo_sub_clinic`<br>`tech_cosmo_sub_clinic_2` | `tech_fe_clinic_1 / 2`<br>（分子焕活所 → 生物再生所） | 医疗/孵化岗 `100`<br>`20 电 + 3 合金` | 医疗/孵化岗 `220`<br>`35 电 + 5 合金` |
| 4 `building_cosmo_sub_admin`<br>`building_cosmo_sub_admin_2` | `tech_cosmo_sub_admin`<br>`tech_cosmo_sub_admin_2` | `tech_fe_administration_1 / 2`<br>（全晓 → 全知管理机构） | `jobs/unity_jobs_add = 400`<br>`20 电 + 3 合金` | `jobs/unity_jobs_add = 500` + `unity = 10`<br>`35 电 + 5 合金` |

#### 本地化文本定稿（科技复用 `$building_cosmo_sub_*$` / `$building_cosmo_sub_*_desc$`）
```yaml
building_cosmo_sub_lab: "量子创新分院"
building_cosmo_sub_lab_desc: "依托枢纽主网下发的标准实验框架，分院将高成本的孤品装置拆解为常规仪组。单座算力虽不及主院那般激进，却胜在能成批落地于每一颗核心科研星。"
building_cosmo_sub_lab_2: "超然创新分署"
building_cosmo_sub_lab_2_desc: "获得创新部的一手校验参数后，各分署之间得以共享实时的交叉验证数据。每一间常规实验室的边界都被悄然推远，只是仍需以更克制的能耗尺度维系运转。"

building_cosmo_sub_assembly: "次级生产节点"
building_cosmo_sub_assembly_desc: "相比正统节点那般苛求原子级完美的精密产线，次级节点允许在可接受的公差范围内高速出产标准机体，以朴素的可靠性换取全星区的大规模复制。"
building_cosmo_sub_assembly_2: "并行量子生产站"
building_cosmo_sub_assembly_2_desc: "吸收了量子生产中心的部分纠缠校对工艺后，多条装配轨得以在同一节拍下并行推进。或许仍做不到“无一原子错位”，但对急需扩张的工业星而言已足够惊人。"

building_cosmo_sub_clinic: "分子修护所"
building_cosmo_sub_clinic_desc: "无须追逐逆转衰老的形而上学奇迹，修护所只专注于将失落医学中成熟稳健的细胞修复流程普及至寻常殖民地。简洁的规程令它足以在每一处宜居星快速落成。"
building_cosmo_sub_clinic_2: "循环再生所"
building_cosmo_sub_clinic_2_desc: "以再生所的闭环培育方案重塑了常规诊疗舱，受创组织与新生个体都能在更稳定的微环境中完成重塑，长久维系着高密度人口星球的生机。"

building_cosmo_sub_admin: "协理政务厅"
building_cosmo_sub_admin_desc: "若说全晓机构是俯瞰整片星河的神经中枢，协理政务厅便是铺设在星区毛细血管里的可靠节点，以严整的分层规程消化着庞杂的日常政务。"
building_cosmo_sub_admin_2: "广域统筹署"
building_cosmo_sub_admin_2_desc: "接入全知管理机构的逆向路由协议后，各殖民地的决策回响得以在星区尺度上彼此对齐。它不再仅仅处理文书，更在悄然塑造着整个帝国的行政共识。"
```

---

### 4.9 Phase 4D · 切片 3B：次要功能型堕落建筑平替双阶（8 颗，✅ 已封稿）

> **统一规则**：全部归属 `cosmo_dark_matter` 建筑池，在 `zone_cosmo_dark_matter`（暗物质工程区）内**无 `planet_limit = 1` 自由堆叠**，T1 原地升级至 T2；全部提供真实岗位（适配格式塔/蜂巢/机械）。  
> **严格前置**：
> - **T1**（`35,000` 点，造价 `800 合金 + 150 稀有 + 400 超然逻辑`，`600d`）：`tech_cosmo_dark_matter_zone` + 对应原版 `tech_fe_*_1`
> - **T2**（`50,000` 点，造价 `1,400 合金 + 300 稀有 + 800 超然逻辑`，`720d`）：`平替 1 阶` + 对应原版 `tech_fe_*_2`
> *(注：实装前 Codex 在 `13_fallen_empire_buildings.txt` 复核 `fe_market` 对应的贸易岗位 `inline_script` 精确名称。)*

| # / 建筑 Key（T1 / T2） | 科技 Key（T1 / T2） | 对标原版 `tech_fe_*` | T1（岗位 / 效果 / 维护） | T2（岗位 / 效果 / 维护） |
| :--- | :--- | :--- | :--- | :--- |
| 1 `building_cosmo_sub_fortress`<br>`building_cosmo_sub_fortress_2` | `tech_cosmo_sub_fortress`<br>`tech_cosmo_sub_fortress_2` | `tech_fe_fortress_1 / 2`<br>（重盾垣壁 → 神盾基地） | `jobs/soldiers_add = 400`<br>`20 电 + 3 合金` | `jobs/soldiers_add = 500` + `planet_orbital_bombardment_damage = -0.05`<br>`35 电 + 5 合金` |
| 2 `building_cosmo_sub_market`<br>`building_cosmo_sub_market_2` | `tech_cosmo_sub_market`<br>`tech_cosmo_sub_market_2` | `tech_fe_market_1 / 2`<br>（星系贸易中心 → 星际贸易枢纽） | 贸易岗 `400`<br>`20 电 + 3 合金` | 贸易岗 `800`<br>`35 电 + 5 合金` |
| 3 `building_cosmo_sub_entertainment`<br>`building_cosmo_sub_entertainment_2` | `tech_cosmo_sub_entertainment`<br>`tech_cosmo_sub_entertainment_2` | `tech_fe_entertainment_1 / 2`<br>（虚拟极乐广场 → 无尽极乐枢纽） | `jobs/entertainers_add = 400`<br>`20 电 + 3 合金` | `jobs/entertainers_add = 500` + `planet_amenities_add = 2500`<br>`35 电 + 5 合金` |
| 4 `building_cosmo_sub_security`<br>`building_cosmo_sub_security_2` | `tech_cosmo_sub_security`<br>`tech_cosmo_sub_security_2` | `tech_fe_security_1 / 2`<br>（司法复合体 → 司法殿堂） | `jobs/enforcers_add = 400`<br>`20 电 + 3 合金` | `jobs/enforcers_add = 500` + `planet_crime_add = -20`<br>`35 电 + 5 合金` |

#### 本地化文本定稿（科技复用 `$building_cosmo_sub_*$` / `$building_cosmo_sub_*_desc$`）
```yaml
building_cosmo_sub_fortress: "壁垒哨所"
building_cosmo_sub_fortress_desc: "放弃横跨大陆的整块复合装甲，改以环环相扣的标准掩体与发生器单元构建行星防线。单座防御力虽难比重盾垣壁，胜在能沿着每处要冲迅速铺开。"
building_cosmo_sub_fortress_2: "穹盾要塞"
building_cosmo_sub_fortress_2_desc: "将神盾基地的多层力场拓扑压缩进模块化堡垒群，交叠的偏导穹顶足以在连绵不绝的轨道炮火下替守军争取出珍贵的喘息窗口。"

building_cosmo_sub_market: "星域商贸署"
building_cosmo_sub_market_desc: "不必每座星系都矗立起直插云霄的宏伟尖顶。这些规整而高效的商贸节点将远距结算与仓储职能化整为零，稳步承接起边疆星区的航运流转。"
building_cosmo_sub_market_2: "跨星系商汇"
building_cosmo_sub_market_2_desc: "依循星际贸易枢纽的清算协议完成互联后，跨星系的货物流与资金流得以在更低的延迟下实时对冲，令寻常商业殖民地也生出几分繁华气象。"

building_cosmo_sub_entertainment: "拟真游憩园"
building_cosmo_sub_entertainment_desc: "保留了脑波感官定制的核心体验，却有意识地收敛了算力预算。它无法许诺心想事成的梦境，但足以让繁忙的工业星球居民在休整时忘却机械的轰鸣。"
building_cosmo_sub_entertainment_2: "全感官乐厅"
building_cosmo_sub_entertainment_2_desc: "参照无尽极乐枢纽的神经反馈模型重构了沉浸回路，这座灯火通明的复合场馆能够同时抚平数以千计劳作者的倦意，长久维系着殖民地的平静。"

building_cosmo_sub_security: "律政署"
building_cosmo_sub_security_desc: "将宏伟司法大厦中的审判与警务职能精简为标准基层机构。虽然少了那份令宵小震颤的庄严压迫感，却凭借严密的巡查覆盖牢牢守住星区秩序。"
building_cosmo_sub_security_2: "仲裁公堂"
building_cosmo_sub_security_2_desc: "引入司法殿堂的预测性案卷调度与矫治规范后，大多数失序苗头在演变成顽疾前便已被妥善平息，令整片高密度人口星区维持着冷静而井然的秩序。"
```

---

### 4.9.1 补充：寰宇仓储与暗物质仿制仓库后续科技线（5 颗科技 + 4 座建筑，✅ 已封稿）

> **设计原则**：
> - **零覆写冲突**：完全采用独立新增科技与建筑，不覆写原版 `building_resource_silo` / `building_fe_silo_1/2`。
> - **无星球建造限制**：所有新增仓储建筑均不设 `planet_limit`，可在各自适用的星球/区划自由建造与原地升级。
> - **仿制款前置与模板**：文灾飞暗物质工程区仿制款严格沿用 4.7–4.9 节规范（`building_sets = { cosmo_dark_matter }`，仅限 `zone_cosmo_dark_matter`，T1 严格前置 `tech_cosmo_dark_matter_zone + tech_fe_silo_1`，T2 严格前置 `tech_cosmo_sub_silo + tech_fe_silo_2`，沿用 `building_fe_silo_1/2` 与 `tech_fe_silo_1/2` 图标，造价/维护与 4.7–4.9 一致；按原版 `building_fe_silo_1/2` 同步兼容 `is_nomadic = yes` 与 `is_wilderness_empire = yes`）。

| 路线 | 科技 / 建筑 Key | 域 / 阶 / 成本 | 严格前置与限制 | 造价 / 维护（建筑） | 帝国效果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 常规 T1 | `tech_cna_phase_silo_1`<br>`building_cna_phase_silo_1` | 工程·工业 · T4<br>`16,000` (`@tier4weight2`) | 前置：`tech_basic_industry` + `tech_zero_point_power`<br>常规行星建筑池（`generator/mining/farming/urban/harvest`），非度假/奴隶星，无 `planet_limit` | 360d · 造价 `600 合金 + 100 稀有水晶` · 维护 `8 电 + 1 水晶` | `country_resource_max_add = 60000`<br>`country_resource_max_minor_artifacts_add = 375` |
| 常规 T2 | `tech_cna_phase_silo_2`<br>`building_cna_phase_silo_2` | 工程·工业 · T5 稀有<br>`32,000` (`@tier5weight2`) | 前置：`tech_cna_phase_silo_1`<br>由 `building_cna_phase_silo_1` 原地升级（`can_build = no`），无 `planet_limit` | 480d · 造价 `1200 合金 + 250 稀有水晶` · 维护 `15 电 + 2 水晶` | `country_resource_max_add = 135000`<br>`country_resource_max_minor_artifacts_add = 900` |
| 仿制 T1 | `tech_cosmo_sub_silo`<br>`building_cosmo_sub_silo` | 工程·工业 · T5<br>`35,000` (`@tier5weight3`) | 前置：`tech_cosmo_dark_matter_zone` + `tech_fe_silo_1`<br>文灾飞专属（含未终止）；仅 `zone_cosmo_dark_matter` 可建，无 `planet_limit` | 600d · 造价 `800 合金 + 400 超然逻辑 + 150 稀有水晶` · 维护 `20 电 + 3 合金` | `country_resource_max_add = 112500`<br>`country_resource_max_minor_artifacts_add = 1125` |
| 仿制 T2 | `tech_cosmo_sub_silo_2`<br>`building_cosmo_sub_silo_2` | 工程·工业 · T5<br>`50,000` (`@tier5weight3`) | 前置：`tech_cosmo_sub_silo` + `tech_fe_silo_2`<br>文灾飞专属（含未终止）；由 `building_cosmo_sub_silo` 原地升级（`can_build = no`），无 `planet_limit` | 720d · 造价 `1400 合金 + 800 超然逻辑 + 300 稀有水晶` · 维护 `35 电 + 5 合金` | `country_resource_max_add = 225000`<br>`country_resource_max_minor_artifacts_add = 2250` |
| 终局科技 | `tech_cosmo_singularity_storage` | 物理·粒子 · T5 稀有<br>`48,000` (`@tier5weight2`) | 前置：`tech_cosmo_sub_silo_2`<br>文灾飞专属（含未终止） | 无建筑（帝国全局永久修正） | `country_resource_max_add = 375000`<br>`country_resource_max_minor_artifacts_add = 3000` |

#### 本地化文本定稿（双语）
- **简体中文**：
```yaml
 tech_cna_phase_silo_1:0 "压缩相空间仓储"
 tech_cna_phase_silo_1_desc:0 "常规堆叠已无法容纳星际帝国的物资洪流。通过局域压缩相空间边界，我们能把整座星系仓库塞进一座行星枢纽之中。"
 building_cna_phase_silo_1:0 "相空间压缩库"
 building_cna_phase_silo_1_desc:0 "利用受控相空间折叠技术显著扩张物资库容，在不额外占据行星地表的前提下安全封存海量战略储备。"
 tech_cna_phase_silo_2:0 "多维折叠仓网"
 tech_cna_phase_silo_2_desc:0 "将多个相空间节点以非欧几何拓扑串联，仓库本身不再受单一三维容器体积限制，成为可跨节点实时调拨的立体储网。"
 building_cna_phase_silo_2:0 "多维折叠枢纽库"
 building_cna_phase_silo_2_desc:0 "以多维拓扑串联而成的高阶工业仓库，能够承接帝国后期几乎永不停歇的矿业与合金产能。"
 tech_cosmo_sub_silo:0 "$building_cosmo_sub_silo$"
 tech_cosmo_sub_silo_desc:0 "$building_cosmo_sub_silo_desc$"
 building_cosmo_sub_silo:0 "缩微型次元仓库"
 building_cosmo_sub_silo_desc:0 "放弃正统次元仓库对稀缺孤品构件的苛刻依赖，转而依托暗物质工程区的稳态场强批量构筑次级折叠舱室。虽然单舱容积仍需靠规模堆叠取胜，却可免除常规物流约束在各殖民地成批落地。"
 tech_cosmo_sub_silo_2:0 "$building_cosmo_sub_silo_2$"
 tech_cosmo_sub_silo_2_desc:0 "$building_cosmo_sub_silo_2_desc$"
 building_cosmo_sub_silo_2:0 "折叠超次元仓阵"
 building_cosmo_sub_silo_2_desc:0 "将超次元仓库的多层嵌套协议简化为可并联扩展的模块仓阵。多座折叠库房在暗物质工程区内共享同一套高维索引坐标，使整片工业区得以直接承接帝国级战略储备。"
 tech_cosmo_singularity_storage:0 "奇点库容协议"
 tech_cosmo_singularity_storage_desc:0 "不再依赖行星地表的物理容器。通过将帝国后勤网络与人工微奇点边界面耦合，所有过剩物资皆被直接寄存于稳定的宇宙褶皱之中。"
```
- **English**：
```yaml
 tech_cna_phase_silo_1:0 "Compressed Phase-Space Warehousing"
 tech_cna_phase_silo_1_desc:0 "Conventional stacking can no longer contain an interstellar empire's output. By compressing local phase-space boundaries, an entire system's reserves fit within a single planetary hub."
 building_cna_phase_silo_1:0 "Phase-Space Compression Vault"
 building_cna_phase_silo_1_desc:0 "Uses controlled phase-space folding to expand storage capacity dramatically, safely sealing vast strategic reserves without claiming extra planetary surface."
 tech_cna_phase_silo_2:0 "Multidimensional Folded Depot Network"
 tech_cna_phase_silo_2_desc:0 "Links multiple phase-space nodes in a non-Euclidean topology, freeing storage from single-volume limits and enabling near-instant cross-node logistics."
 building_cna_phase_silo_2:0 "Multidimensional Folded Hub"
 building_cna_phase_silo_2_desc:0 "An advanced industrial vault woven through multidimensional topology, capable of absorbing the relentless mineral and alloy output of a late-game empire."
 tech_cosmo_sub_silo:0 "$building_cosmo_sub_silo$"
 tech_cosmo_sub_silo_desc:0 "$building_cosmo_sub_silo_desc$"
 building_cosmo_sub_silo:0 "Miniaturized Dimensional Depot"
 building_cosmo_sub_silo_desc:0 "Forgoes the scarce bespoke assemblies of orthodox dimensional silos, instead utilizing the stabilized field of Dark Matter Engineering Zones to mass-produce secondary folded chambers. Easily deployed in bulk across colonies without conventional bottlenecks."
 tech_cosmo_sub_silo_2:0 "$building_cosmo_sub_silo_2$"
 tech_cosmo_sub_silo_2_desc:0 "$building_cosmo_sub_silo_2_desc$"
 building_cosmo_sub_silo_2:0 "Folded Hyperdimensional Array"
 building_cosmo_sub_silo_2_desc:0 "Adapts hyperdimensional silo protocols into a parallel modular array. Linked folded vaults share a single higher-dimensional index inside Dark Matter Engineering Zones, enabling entire districts to absorb empire-scale strategic reserves."
 tech_cosmo_singularity_storage:0 "Singularity Storage Protocol"
 tech_cosmo_singularity_storage_desc:0 "Abandons planetary physical containers altogether. By coupling imperial logistics to stabilized micro-singularity horizons, surplus reserves are banked directly inside cosmic folds."
```

---

### 4.10 Phase 4E · 切片 1：旗舰主炮文灾飞升级（T 槽 + 三门 X 槽，双阶 8 颗，✅ 已封稿）

> **强度规则（稳步提升版）**：在 4B 常规顶配（约 `1.15~1.18×`）之上，**危机 3 级**再 **`+12%`**（电弧 **`+8%`**），**危机 4 级**再 **`+12%`**（电弧 **`+7%`**）；**不增加射程、不缩短冷却**，累计相对原版常规最高阶 **`1.48×`**（电弧 **`1.33×`**），略低于防御天花板（护盾 `1.65×` / 装甲 `1.54×`）。  
> **耗材与前置**：全系组件耗 **`sr_dark_matter`**；危机 3 级严格前置 **`对应 4B 顶配 + tech_cosmo_dark_matter_zone`**（`45,000` 点），危机 4 级严格前置 **`对应危机 3 级版本`**（`65,000` 点）。  
> **文风约束**：禁用“相位”“超维”等滥用词汇，改用具体物理意象（引力透镜、潮汐应力、简并态、相对论弹芯、事件视界）。

| 槽位 | 原版 `v4.6.2` 基线 → 4B | 危机 3 级 Key / 数值（`1.32×` / 穿透 `1.24×`） | 危机 4 级 Key / 数值（`1.48×` / 穿透 `1.33×`） |
| :--- | :--- | :--- | :--- |
| **T 槽** 灭世光束 | `5,000–10,000` → `聚变灭世光束`（`5,900–11,800`）<br>射程 `250` / 冷却 `180` | `tech_cosmo_perdition_3`（**暗质湮灭光束**）<br>**`6,600–13,200`** / `250` / `180` | `tech_cosmo_perdition_4`（**视界焚毁光束**）<br>**`7,400–14,800`** / `250` / `180` |
| **X 槽** 电磁主炮 | `910–2,600` → `太级电磁主炮`（`1,070–3,070`）<br>射程 `150` / 冷却 `80` | `tech_cosmo_mass_accel_3`（**相对论暗质主炮**）<br>**`1,200–3,440`** / `150` / `80` | `tech_cosmo_mass_accel_4`（**简并态巨炮**）<br>**`1,345–3,850`** / `150` / `80` |
| **X 槽** 能量光矛 | `780–1,950` → `相位崩解光矛`（`920–2,300`）<br>射程 `150` / 冷却 `70` | `tech_cosmo_lance_3`（**引力透镜光矛**）<br>**`1,030–2,575`** / `150` / `70` | `tech_cosmo_lance_4`（**潮汐裂解光矛**）<br>**`1,155–2,885`** / `150` / `70` |
| **X 槽** 电弧发射器 | `2–1,690` → `时空弧光发射器`（`2–1,945`）<br>射程 `150` / 冷却 `71` / 双穿 `100%` | `tech_cosmo_arc_3`（**暗质跃迁电弧**）<br>**`3–2,100`** / `150` / `71` / 双穿 `100%` | `tech_cosmo_arc_4`（**视界断层电弧**）<br>**`4–2,245`** / `150` / `71` / 双穿 `100%` |

#### 本地化文本定稿
```yaml
tech_cosmo_perdition_3: "暗质湮灭光束"
tech_cosmo_perdition_3_desc: "将受控暗物质流注入泰坦的轴向发射管，在接触目标的瞬间引发剧烈湮灭。它比传统灭世光束更炽烈，也更挑剔炮管的冷却余量。"
tech_cosmo_perdition_4: "视界焚毁光束"
tech_cosmo_perdition_4_desc: "把一缕微缩事件视界强行约束成直线弹道需要近乎苛刻的校准精度。光束扫过之处，装甲并非被熔穿，而是被骤增的曲率直接撕碎。"

tech_cosmo_mass_accel_3: "相对论暗质主炮"
tech_cosmo_mass_accel_3_desc: "为相对论弹芯裹上一层压缩暗物质外衣，使质量密度在出膛瞬间陡增。击中护盾时传回的动量冲击，几乎能撼动整条主力舰的龙骨。"
tech_cosmo_mass_accel_4: "简并态巨炮"
tech_cosmo_mass_accel_4_desc: "发射的不再是常规金属弹头，而是一团由暗物质壳层短暂锁死的简并态碎屑。它在命中前便已开始坍缩，留给敌舰防卫系统的反应时间几乎为零。"

tech_cosmo_lance_3: "引力透镜光矛"
tech_cosmo_lance_3_desc: "沿炮轴布设的微型引力井替光束充当了无损耗的聚焦透镜，彻底摆脱了传统镜组的热畸变上限，将更多灼热能量钉死在同一处装甲上。"
tech_cosmo_lance_4: "潮汐裂解光矛"
tech_cosmo_lance_4_desc: "束流携带的不是纯粹热量，而是交替反转的局域潮汐应力。哪怕是最厚实的鳞片复合装甲，也会在毫秒级的拉伸与挤压下沿晶界崩开。"

tech_cosmo_arc_3: "暗质跃迁电弧"
tech_cosmo_arc_3_desc: "借由暗物质在舰际真空中拉出一条极低阻抗的导电通路，原本容易发散的电弧如今能更冷静、稳定地洞穿厚重的外层防护。"
tech_cosmo_arc_4: "视界断层电弧"
tech_cosmo_arc_4_desc: "每一发击发都会在靶舰内部撬开一道转瞬即逝的引力断层。它绕过一切常规屏障的效率并未改变，只是留下的创口再难靠常规损管弥合。"
```

---

### 4.11 Phase 4E · 切片 2：远距炮阵与导弹鱼雷文灾飞升级（双阶 8 颗，✅ 已封稿）

> **强度规则（稳步提升版）**：在 4B 常规顶配（`~1.18×`）之上，**危机 3 级**再 **`+12%`**（`45,000` 点，前置 **`对应 4B 顶配 + tech_cosmo_dark_matter_zone`**），**危机 4 级**再 **`+12%`**（`65,000` 点，前置 **`对应危机 3 级版本`**）；**不增加射程、不缩短冷却**，累计相对原版约 **`1.48×`**；耗 **`sr_dark_matter`**；禁用“相位”“超维”。

| 槽位 / 武器系 | 原版 `v4.6.2` → 4B | 危机 3 级 Key / 数值（`1.32×`） | 危机 4 级 Key / 数值（`1.48×`） |
| :--- | :--- | :--- | :--- |
| **L** 动能炮阵 | `195–585` → `230–690`（`120` / `50`） | `tech_cosmo_kinetic_art_3`（**暗质重轨炮阵**）<br>**`258–773`** / `120` / `50` | `tech_cosmo_kinetic_art_4`（**坍缩连珠炮阵**）<br>**`289–866`** / `120` / `50` |
| **G** 实体鱼雷 | `169–254` → `200–300`（`30` / `200` / `size_dmg 0.20`） | `tech_cosmo_torpedo_3`（**暗质内爆鱼雷**）<br>**`224–336`** / `30` / `200` / `0.20` | `tech_cosmo_torpedo_4`（**奇点剪切鱼雷**）<br>**`251–376`** / `30` / `200` / `0.20` |
| **S** 普通导弹 | `49–72` → `58–85`（`100` / `60`） | `tech_cosmo_missile_3`（**暗质穿甲导弹**）<br>**`65–95`** / `100` / `60` | `tech_cosmo_missile_4`（**微晶坍缩导弹**）<br>**`73–106`** / `100` / `60` |
| **M** 蜂群导弹 | `61–85` → `72–100`（`125` / `30`） | `tech_cosmo_swarmer_3`（**潮涌蜂群导弹**）<br>**`81–112`** / `125` / `30` | `tech_cosmo_swarmer_4`（**崩星蜂群导弹**）<br>**`91–125`** / `125` / `30` |

#### 本地化文本定稿
```yaml
tech_cosmo_kinetic_art_3: "暗质重轨炮阵"
tech_cosmo_kinetic_art_3_desc: "在常规分段加速轨内嵌入暗物质稳压环，弹丸初速与质量得以同步抬升。它仍保持着重炮塔的厚重轮廓，却足以在远距对轰中压垮敌方前排护盾。"
tech_cosmo_kinetic_art_4: "坍缩连珠炮阵"
tech_cosmo_kinetic_art_4_desc: "每一枚出膛的合金弹芯都包裹着临近失稳的微型质量核心。撞击护盾的一瞬，二次内爆会将原本线性的动能冲击放大为难以偏折的闷锤。"

tech_cosmo_torpedo_3: "暗质内爆鱼雷"
tech_cosmo_torpedo_3_desc: "用受控暗物质装药替换部分常规炸药后，鱼雷贴舰引爆时的压力波更加阴狠，尤其擅长在重型巡洋舰与泰坦的龙骨接缝处撕开豁口。"
tech_cosmo_torpedo_4: "奇点剪切鱼雷"
tech_cosmo_torpedo_4_desc: "弹体在接触目标船壳的瞬间会短暂拉高局部重力梯度。敌舰越大，舰体两端承受的撕扯差便越剧烈，厚重装甲亦难独自咽下这记暗劲。"

tech_cosmo_missile_3: "暗质穿甲导弹"
tech_cosmo_missile_3_desc: "导引头依旧依赖传统的推进段突防，但改用高密度暗物质弹芯的战斗部在击中实体目标后，足以把过去的轻型骚扰火力变成不容忽视的持续放血。"
tech_cosmo_missile_4: "微晶坍缩导弹"
tech_cosmo_missile_4_desc: "弹头内预置的坍缩晶粒会在触碰装甲后向四周释放高频引力涟漪。即使护卫舰群只携带轻型发射架，也能在持久消耗战中啃穿重甲战线。"

tech_cosmo_swarmer_3: "潮涌蜂群导弹"
tech_cosmo_swarmer_3_desc: "重新整编的弹体编队利用彼此间的微弱引力牵引收紧散布，使原本只用于耗尽防空火力的饱和弹雨本身也具备了可观的破甲伤害。"
tech_cosmo_swarmer_4: "崩星蜂群导弹"
tech_cosmo_swarmer_4_desc: "数百枚携带着暗质余烬的微型弹体在敌阵前方同步散开并先后引爆，连绵的冲击波足以令最严密的舰队点防御网在片刻间顾此失彼。"
```

---

### 4.12 Phase 4E · 切片 3：常规炮塔与点防御文灾飞升级（双阶 8 颗，✅ 已封稿）

> **强度规则（稳步提升版）**：在 4B 常规顶配（`~1.18×`）之上，**危机 3 级**再 **`+12%`**（`45,000` 点，前置 **`对应 4B 顶配 + tech_cosmo_dark_matter_zone`**），**危机 4 级**再 **`+12%`**（`65,000` 点，前置 **`对应危机 3 级版本`**）；**不增加射程、不缩短冷却**，累计相对原版约 **`1.48×`**（点防御约 `1.50×`）；耗 **`sr_dark_matter`**；禁用“相位”“超维”。以下数值以 L 槽为基准（点防御为 P 槽），S/M 槽按原版等比缩放。

| 槽位 / 武器系 | 原版 `v4.6.2` → 4B | 危机 3 级 Key / 数值（`1.32×`） | 危机 4 级 Key / 数值（`1.48×`） |
| :--- | :--- | :--- | :--- |
| **L/M/S** 激光 | `102–276` → `120–325`（`80` / `40`） | `tech_cosmo_laser_3`（**暗质切蚀激光**）<br>**`134–364`** / `80` / `40` | `tech_cosmo_laser_4`（**黑体寂灭激光**）<br>**`150–408`** / `80` / `40` |
| **L/M/S** 磁轨炮 | `96–276` → `113–325`（`100` / `30`） | `tech_cosmo_mass_driver_3`（**暗质配重磁轨炮**）<br>**`127–364`** / `100` / `30` | `tech_cosmo_mass_driver_4`（**致密裂片磁轨炮**）<br>**`142–408`** / `100` / `30` |
| **L/M/S** 等离子炮 | `126–336` → `148–396`（`80` / `45`） | `tech_cosmo_plasma_3`（**引力箍缩等离子炮**）<br>**`166–444`** / `80` / `45` | `tech_cosmo_plasma_4`（**吸积焰球发射器**）<br>**`186–497`** / `80` / `45` |
| **P** 点防御激光 | `4–8` → `5–10`（`30` / `5`） | `tech_cosmo_pd_3`（**暗质微距拦截网**）<br>**`5.6–11.2`** / `30` / `5` | `tech_cosmo_pd_4`（**视界点防阵列**）<br>**`6.3–12.5`** / `30` / `5` |

#### 本地化文本定稿
```yaml
tech_cosmo_laser_3: "暗质切蚀激光"
tech_cosmo_laser_3_desc: "在聚光腔内掺入微量暗物质气溶胶以压低光束散射，烧灼效率在常规短波激光的基础上再进一步，足以稳定熔蚀厚重的巡洋舰侧舷装甲。"
tech_cosmo_laser_4: "黑体寂灭激光"
tech_cosmo_laser_4_desc: "借由微缩黑体辐射模组替代传统的激发晶体，出射的光柱近乎不再携带可见辉光——目标往往只在结构骤然汽化的瞬间才察觉自己被锁死。"

tech_cosmo_mass_driver_3: "暗质配重磁轨炮"
tech_cosmo_mass_driver_3_desc: "将高密度暗物质粉末压铸进标准弹芯后，每一座普通炮塔都能以相同的炮口初速打出更沉重的动量击打，对高护盾目标的压制尤见成效。"
tech_cosmo_mass_driver_4: "致密裂片磁轨炮"
tech_cosmo_mass_driver_4_desc: "弹丸在临近目标的毫秒间借助内置约束环完成自我致密化，细长的金属棒化作近乎不可压缩的锐利针锋，令中远距齐射的破坏力跨上新台阶。"

tech_cosmo_plasma_3: "引力箍缩等离子炮"
tech_cosmo_plasma_3_desc: "以暗物质引力井取代部分高耗能磁环后，炽热的等离子团在飞行途中几乎不再膨胀冷却，抵近敌舰装甲时仍保有出膛瞬间的狂暴核心温度。"
tech_cosmo_plasma_4: "吸积焰球发射器"
tech_cosmo_plasma_4_desc: "炮口抛射的是一团模拟恒星吸积盘边缘工况的坍缩火球。虽然飞行速度依旧平平，但一旦舔舐到敌方主力舰的外壳，便会在数秒内啃穿整层防线。"

tech_cosmo_pd_3: "暗质微距拦截网"
tech_cosmo_pd_3_desc: "为高频拦截光束补入暗物质冷却媒介后，连续点射不再迅速触发炮管过热，使舰队得以在密集的导弹浪潮中维持更长久的零死角覆盖。"
tech_cosmo_pd_4: "视界点防阵列"
tech_cosmo_pd_4_desc: "微缩引力偏折节点可把来袭弹体的拦截窗口强行拉宽一线，配合高速轮射光束，足以在常规舰船周围编织出一层令人安心的近距屏障。"
```

---

### 4.13 扩展模块 A：远古科技深化《古物工艺复现》（`考古工程师` 专属局势，✅ 已封稿）

> **设计原则**：**不绑定文灾飞**，点选 `ap_archaeoengineers`（考古工程师）后自动开启专属局势 `situation_archaeo_reproduction`（**不动先驱者**）；**禁用国家修正/法令凑数**，全部落为实打实的**一阶/二阶实体科技**，并由**逐件独立事件框**发放研究选项（每件武器/建筑/舰船对应各自独立事件）。  
> **v4.6.2 原版痛点实测**：远古武器单件耗 `minor_artifacts = 8 / 20 / 50 / 125`（`@minor_artifacts_cost_s/m/l/xl`）；`building_archaeo_refinery` 建造耗 `minor_artifacts = 200`（`@b4_rare_cost`）。  
> **局势规则（`situation_archaeo_reproduction`）**：
> - 3 种推进策略：**稳健测绘**（默认，月耗少量能量+工程科研）｜**倾囊拆解**（月耗 `minor_artifacts`+科研，速度 ×2）｜**暂缓归档**（暂停，零消耗）。
> - **阶段 A（`50%`）**：对每一件**已掌握的原版远古科技**分别触发专属单件事件，提供其 **「一阶平替」科技选项**（零文物造价、改耗合金+气/晶/尘，性能约原版 **`93%`**，保留全部原版机制与 `ap_archaeoengineers` 加成）；另触发专属事件提供 **`古制雷击舰`** 科技选项。
> - **阶段 B（`100%`）**：对每一件**已研出一阶平替**的远古科技分别触发专属单件事件，直接提供其 **「二阶平替」科技选项**（零文物造价，性能约原版 **`102%`**）；另触发专属事件提供 **`遗构巡洋舰`** 科技选项。
> - **补发兜底**：局势到达 A/B 或结束后才新获得的原版远古科技，通过 `on_tech_increased` 钩子自动补发对应单件事件（不漏发、不重复）。
> - **升级衔接**：舰船设计器内每组遵循 `原版 1 阶 → 一阶平替 → 二阶平替` 的 `upgrades_to` 升级链；**不改射程与冷却**。

#### (1) 11 组远古科技「一阶平替 → 二阶平替」（均免除 `minor_artifacts` 造价）
| # / 原版远古科技 ID | 一阶平替 Key / 中文名（阶段 A 事件发放，`~93%`） | 二阶平替 Key / 中文名（阶段 B 事件发放，`~102%`） | 数值锚点（对比原版 `v4.6.2`） |
| :--- | :--- | :--- | :--- |
| 1 `tech_archaeo_lasers` | `tech_arch_alt_lasers_1` **仿古穴蚀炮** | `tech_arch_alt_lasers_2` **聚能穴蚀坍缩器** | L：`69–186` → **`64–173`** → **`70–190`**（保留穿甲 `50%`） |
| 2 `tech_archaeo_mass_drivers` | `tech_arch_alt_kinetic_1` **量产重轨炮组** | `tech_arch_alt_kinetic_2` **高膛压巨炮组** | L：`72–210` → **`66–195`** → **`73–214`**（保留对盾 `150%`） |
| 3 `tech_archaeo_missiles` | `tech_arch_alt_missiles_1` **仿生微弹云阵列** | `tech_arch_alt_missiles_2` **自律纳米弹云炮** | `3–5` → **`2.8–4.6`** → **`3.1–5.1`**（保留双穿 `100%`） |
| 4 `tech_archaeo_mass_accelerator` | `tech_arch_alt_x_1` **合成饱和发射炮** | `tech_arch_alt_x_2` **高压饱和主炮** | X：`920–2,600` → **`855–2,420`** → **`940–2,650`**（对盾 `250%`） |
| 5 `tech_archaeo_titan_beam` | `tech_arch_alt_titan_1` **仿古湮灭光束** | `tech_arch_alt_titan_2` **聚焦湮灭眩光** | T：`5,000–10,000` → **`4,650–9,300`** → **`5,100–10,200`** |
| 6 `tech_archaeo_point_defence` | `tech_arch_alt_pd_1` **编织拦截网机** | `tech_arch_alt_pd_2` **高频织网防空机** | P：`5–10` → **`4.6–9.3`** → **`5.1–10.2`** |
| 7 `tech_archaeo_strike_crafts` | `tech_arch_alt_craft_1` **自律钻甲机群** | `tech_arch_alt_craft_2` **谐振钻孔机群** | H：原版 **`93%`** → **`102%`**（保留穿盾钻甲） |
| 8 `tech_archaeo_rampart` | `tech_arch_alt_rampart_1` **复合要塞壁垒** | `tech_arch_alt_rampart_2` **层叠重盾壁垒** | 基地/防御：原版 **`93%`** → **`102%`**（零文物） |
| 9 `tech_archaeo_overcharger` | `tech_arch_alt_overcharger_1` **冗余护盾增幅器** | `tech_arch_alt_overcharger_2` **谐振护盾超频器** | 基地：原版 **`93%`** → **`102%`**（零文物） |
| 10 `tech_archaeo_detection_scrambler` | `tech_arch_alt_scrambler_1` **宽频扰频阵列** | `tech_arch_alt_scrambler_2` **盲区索敌扰频器** | 舰船光环：原版 **`93%`** → **`102%`**（零文物） |
| 11 `tech_archaeo_refinery` | `tech_arch_alt_refinery_1` **现代古艺精炼厂** | `tech_arch_alt_refinery_2` **催化古艺精炼厂** | 零文物建造（原 `200` 文物）；三宝增产逐阶至满额并微超 |

*(注：`tech_archaeo_pk_devolving_beam` 降智光束为巨像武器，不纳入平替。实装前 Codex 在 `v4.6.2` 源码复核 `tech_archaeo_rampart` / `tech_archaeo_overcharger` / `ARCHAEO_STRIKECRAFT` 精确文件与参数。)*

#### (2) 2 艘考古路线专属复刻舰船（均为实体科技，分别由阶段 A / B 专属事件发放；无硬上限）
| 舰船 Key / 科技 Key | 中文名 | 对标与解锁 | 核心参数（对比 `v4.6.2` 实测） | 区段与定位 |
| :--- | :--- | :--- | :--- | :--- |
| `arch_frigate`<br>`tech_arch_frigate` | **古制雷击舰** | 对标 `frigate`（`8/1/600`）<br>局势**阶段 A** 专属事件 | `size_multiplier = 8`、`fleet_slot_size = 1`<br>**`max_hitpoints = 900`**、`evasion = 25`、`base_buildtime = 120`、空壳约 `260` 合金 | 可选 `2G` 或 `1G+2S+1P`；`4S+2A` |
| `arch_cruiser`<br>`tech_arch_cruiser` | **遗构巡洋舰** | 对标 `cruiser`（`20/3/2400`）<br>局势**阶段 B** 专属事件 | `size_multiplier = 20`、`fleet_slot_size = 3`<br>**`max_hitpoints = 3600`**、`evasion = 12`、`base_buildtime = 300`、`ship_armor_regen_add_perc = 0.05`、空壳约 `950` 合金 | 三段式：重炮（`2L+2M`）/ 机库（`2H+2P`）/ 雷击（`3G+2M`）；`6L` 或 `8M` + `3A` |

#### (3) 本地化文本定稿（局势 + 舰船 + 核心示例，其余单件事件文本由 Codex 依此语气补齐双语）
```yaml
situation_archaeo_reproduction: "古物工艺复现"
situation_archaeo_reproduction_desc: "将失落的远古造物停留在博物馆与零星试制阶段，无异于对先贤智慧的浪费。只要摸清这些器物摆脱稀有文物束缚后的替代材料配方，我们便能让尘封的奇迹重新成为舰队的日常标配。"

tech_arch_frigate: "古制雷击舰"
tech_arch_frigate_desc: "复原自远古伏击艇残骸的轻型破甲平台。紧凑的船体放弃了冗长的远距火控，只保留最直接的突防推力与双联发射井，专司在混乱近战中撕开巨舰腹背。"
tech_arch_cruiser: "遗构巡洋舰"
tech_arch_cruiser_desc: "从尘封干船坞图纸中重构的中型主力框架。厚实的隔舱布局既能承受多门远古武器并发的瞬态功耗，也能为长时间脱离母港的深空巡弋留出宽裕冗余。"

tech_arch_alt_lasers_1_desc: "以现代高能气溶胶替代昂贵的古代蚀刻芯体，光束在灼蚀装甲与汽化结构时依旧保留着熟悉的剧烈空化效应。"
tech_arch_alt_kinetic_1_desc: "重新铸造的炮膛虽舍弃了部分难以仿制的古合金内衬，却凭借精密的多段导轨复现了那种令人战栗的远距齐射威力。"
tech_arch_alt_missiles_1_desc: "采用可大规模合成的惰性微粒重构弹云壳层，既免去了对文物碎屑的依赖，又维持着成群穿甲的饱和打击节奏。"
tech_arch_alt_x_1_desc: "逆向调配后的高能电离浆液无需古代催化介质也能在撞击瞬间瓦解整片护盾，让主力舰队不再因文物短缺而闲置脊柱炮位。"
tech_arch_alt_titan_1_desc: "尽管人工晶体尚难以完全还原出土透镜的诡异色散，这道短距重击光束已足以在混战中撕开任何旗舰的装甲侧舷。"
tech_arch_alt_pd_1_desc: "以高强度常规碳丝取代稀缺的古制束网，拦截效率虽有微毫折扣，却终于能列装至每一艘普通护卫舰。"
tech_arch_alt_craft_1_desc: "简化了无人机集群内部晦涩的导航符文后，标准自律核心同样能驱使这些凶悍的凿甲机扑向敌舰薄弱处。"
tech_arch_alt_rampart_1_desc: "用多层现代复合装甲板重新拼装出古堡的受力骨架，使边疆要塞不必再为修补一面墙体而耗空国库文物。"
tech_arch_alt_overcharger_1_desc: "将原本依赖神秘介质的谐振环替换为冗余电容组，足以以平实的维护成本撑起整座星堡的护盾峰值。"
tech_arch_alt_scrambler_1_desc: "剥离了难以理解的远古信号发生器，以宽频噪声阵列模拟出接近原品的探测盲区效果。"
tech_arch_alt_refinery_1_desc: "重编的精炼工艺剔除了必须以古物引燃的催化步骤，使每一座工业星球都能稳定提取额外的稀缺战略资源。"
```

---

### 4.14 扩展模块 B：太空生物平衡与《异种机工整合》（`驯养` 传统局势链，✅ 已封稿）

> **设计定位**：针对 **`大档案馆` DLC 太空生物驯养舰队**（非 `生机勃勃` 生物船）。温和削弱纯太空生物强度，同时在完成 `tr_domestication_finish`（驯养传统树）后开启专属局势 **`situation_fauna_mech_synthesis`**（《异种机工整合》），通过 5 个节点**逐件弹出独立事件框**发放实体科技，迭代 **1 个统一的 A 槽复合配件 `活体机工核心 I → V`**（永远只占 1 格 A 槽，不抢常规辅件位，亦不与常规/文灾武器池恶性竞争）。  
> **v4.6.2 精确修正名备注**：全部以下修正均已在本机 `v4.6.2` 核实存在——`ship_hull_regen_add_perc`、`ship_armor_regen_add_perc`、`ship_shield_hardening_add`、`ship_armor_hardening_add`、`ship_hull_mult`、`ship_upkeep_mult`、`ship_armor_damage_mult`、`ship_tracking_add`、`ship_accuracy_add`、`ship_evasion_add`、`damage_vs_country_type_{amoeba,crystal,tiyanki,voidworms}_mult`。

#### (1) 纯太空生物驯养舰队温和削弱
- **太空生物克隆造价**：整体 **`+20%`**（调整 `common/ship_sizes/26_grand_archive.txt` 基础成本或 `starbase_shipyard_space_fauna_build_cost_mult` 基准）。
- **`驯养` 传统树**（`common/traditions/*domestication*.txt`）：
  - `starbase_shipyard_space_fauna_build_speed_mult`：三处 `0.15` → **`0.08`**（合计 `+45%` → **`+24%`**）
  - `space_fauna_ship_damage_mult`：`0.15` → **`0.08`**
- **高阶巨兽体量**：`voidworms_large` / `voidworms_titan` 等大型体格基础 `max_hitpoints` 下调 **`10%`**。

#### (2) 专属局势 `situation_fauna_mech_synthesis`（《异种机工整合》）
- **开启条件**：完成 **`tr_domestication_finish`**（不绑文灾飞）。
- **推进策略（3 档）**：**常规解剖**（默认，月耗社会+工程科研）｜**活体采样**（月耗少量食物+科研，速度 ×2）｜**封存观察**（暂停，零消耗）。
- **逐节点事件发放**：到达 `20% / 40% / 60% / 80% / 100%` 时**分别弹出 1 个独立事件框**，发放 `tech_fauna_mech_core_1 ~ 5` 研究选项（每阶严格前置上一阶，舰船设计器内 `upgrades_to` 原地迭代；**不耗食物**，改耗合金 + 对应稀有资源）。

#### (3) 单一 A 槽五阶迭代：`活体机工核心 I → V`（永远只占 1 格 A 槽）
| 节点 / 来源生物 | 科技 / 组件 Key | 中文名 | 累计精确修正（继承上阶并新增） |
| :--- | :--- | :--- | :--- |
| **`20%` · 阿米巴** | `tech_fauna_mech_core_1`<br>`FAUNA_MECH_CORE_1` | **活体机工核心 I** | `ship_hull_regen_add_perc = 0.008`、`ship_armor_regen_add_perc = 0.008` |
| **`40%` · 晶簇** | `tech_fauna_mech_core_2`<br>`FAUNA_MECH_CORE_2` | **活体机工核心 II** | 继承 I + `ship_shield_hardening_add = 0.08`、`ship_armor_hardening_add = 0.08` |
| **`60%` · 缇扬奇** | `tech_fauna_mech_core_3`<br>`FAUNA_MECH_CORE_3` | **活体机工核心 III** | 继承 II + `ship_hull_mult = 0.06`、`ship_upkeep_mult = -0.10` |
| **`80%` · 虚空虫** | `tech_fauna_mech_core_4`<br>`FAUNA_MECH_CORE_4` | **活体机工核心 IV** | 继承 III + `ship_armor_damage_mult = 0.08` + 对太空生物系 `damage_vs_country_type_*_mult = 0.15`（`amoeba / crystal / tiyanki / voidworms / voidworms_crisis`；实装前复核 `cutholoids` 精确 country_type 名） |
| **`100%` · 库索虫** | `tech_fauna_mech_core_5`<br>`FAUNA_MECH_CORE_5` | **活体机工核心 V** | 继承 IV + `ship_tracking_add = 6`、`ship_accuracy_add = 4`、`ship_evasion_add = 4` |

*(注：`FAUNA_MECH_CORE_*` 建议 `potential` 限非生物船，覆盖常规机械船、`古制雷击舰 / 遗构巡洋舰` 与文灾飞 `密语 / 神秘 / 迭代 / 悖论 / 递归` 全系。)*

#### (4) 本地化文本定稿
```yaml
situation_fauna_mech_synthesis: "异种机工整合"
situation_fauna_mech_synthesis_desc: "驯养星海生灵的意义，从不止于驱使血肉舰队冲锋陷阵。通过逐一解析五大太空生物的演化结晶，我们得以将它们最珍贵的生存本能浓缩进一枚紧凑的机械核心。"

tech_fauna_mech_core_1: "活体机工核心 I"
tech_fauna_mech_core_1_desc: "在常规辅助舱内封入经过驯化的阿米巴修补膜，受损隔舱与外板得以在战后自行缓慢合拢——这是活体结构第一次真正服务于钢铁舰体。"
tech_fauna_mech_core_2: "活体机工核心 II"
tech_fauna_mech_core_2_desc: "嵌入培养后的棱晶导流节点后，核心开始具备抵御穿透火力的本能，将原本直击龙骨的电弧与裂解能量分流至表层结构。"
tech_fauna_mech_core_3: "活体机工核心 III"
tech_fauna_mech_core_3_desc: "引入缇扬奇气囊的弹性缓冲与低耗循环，这颗愈发成熟的辅件既替主力舰撑高了承压冗余，亦让庞大编队的日常维保轻松了不少。"
tech_fauna_mech_core_4: "活体机工核心 IV"
tech_fauna_mech_core_4_desc: "将虚空虫腐蚀腺的活性因子并入供弹与激发管路后，它不仅让舰船自身更加坚韧，更让每一门既有火炮在啃穿重甲与异种甲壳时格外冷酷。"
tech_fauna_mech_core_5: "活体机工核心 V"
tech_fauna_mech_core_5_desc: "融合库索虫的瞬态伏击神经网后，五大星海生灵的特质终于在这枚紧凑的辅助核心内完成闭环——它只占去一处辅助槽位，却赋予了机械舰队近乎本能的生存与锁敌直觉。"
```

---

### 4.15 Phase 5 · 支柱一：危机 5 段专属局势《终末公理》（✅ 已封稿）

> **设计定位**：升入 **危机 5 段**（`crisis_cosmogenesis_level_5`）后自动开启专属局势 **`situation_final_axiom`**（《终末公理》）；**禁用国家修正凑数**，全部落为实打实的实体舰船、专属槽位武器、多步前置科技链建筑与后续远征前置。  
> **v4.6.2 引擎备注**：底层 `component_slot_templates` 硬编码 `size` 枚举为 `small/medium/large/torpedo/point_defence/strike_craft/extra_large/titanic/planet_killer/engulf/any`（**无原生 `Q` 尺寸**）。因此 **`Q` 槽** 采取社区稳妥方案：**底层借用 `titanic` 尺寸 + 自定义 `Q` 图标 + 专属限定条件（仅 `axiom_crucible` 公理枢机舰可装）**，原生利用 `v4.6.2` T 槽 `collateral_damage` / `collateral_range` 溅射机制（见 `000_documentation.txt` 161–174 行）。

#### (1) 局势本体与推进策略
- **局势 Key**：`situation_final_axiom`（**终末公理**）
- **3 档推进策略**：**常规校验**（默认，月耗三系科研 + 少量 `sr_dark_matter`）｜**全功率凝炼**（月耗大量 `advanced_logic` + `sr_dark_matter`，速度 ×2）｜**暂缓归档**（暂停，零消耗）。
- **节点规划**：`25%` 弹事件解锁 `公理枢机舰` + 默认 `Q` 槽舰首/中/尾 + `奇点收束炮`；局势推进过程**依次弹出 6 个独立事件**逐一发放两座终极建筑各自 3 步前置科技链；`75%` 弹独立事件发放各区段变体；`100%` 弹事件发放 **`彼岸锚点工程`**（连接支柱二 `视界刺针号` 双线分歧）。

#### (2) 终极旗舰：`axiom_crucible`（公理枢机舰）— 无硬上限
- **命名序列**：`密语护航舰 → 神秘战巡舰 → 迭代泰坦舰 → 悖论泰坦舰 → 递归泰坦舰 → 公理枢机舰`（避开原版 `无畏/主宰/方舟/泰坦` 重名）。
- **船体参数**：`size_multiplier = 120`、`fleet_slot_size = 12`、**`max_hitpoints = 65000`**、`ship_evasion_add = 3`、`combat_disengage_chance = 0.5`、`ship_hull_regen_add_perc = 0.15`、`ship_armor_regen_add_perc = 0.15`、`ship_shield_regen_add_perc = 0.15`、**带舰队光环槽**、**无硬上限**；空壳造价约 `22,000` 合金 + 适量 `sr_dark_matter` 与 `sr_zro`。
- **区段构型（全方位帕累托最优）**：
  - **舰首（4 大构型）**：
    - 默认 **`AXIOM_BOW_Q`**：**`1Q`**（`奇点收束炮` 专属限定）｜`6L + 1A`
    - **`AXIOM_BOW_DUAL_T`**：**`2T`** ｜`8L + 2A`
    - **`AXIOM_BOW_QUAD_X`**：**`4X`** ｜`6L + 1A`
    - **`AXIOM_BOW_CARRIER`**：`4H + 2X + 2P` ｜`6L + 1A`
    - **`AXIOM_BOW_TORPEDO`**：`1T + 4G + 4L` ｜`8L + 2A`
  - **中段（3 构型）**：炮塔堡垒（`6L + 4M` ｜ `10L + 1A`）｜母坞蜂巢（`4H + 4L + 4P` ｜ `10L + 1A`）｜雷暴破甲（`6G + 4M` ｜ `10L + 1A`）
  - **舰尾（2 构型）**：续航中枢（`4L` ｜ `4L + 4A`）｜速射火控（`2L + 4M` ｜ `4L + 3A`）

#### (3) `Q` 槽专属主炮：`奇点收束炮`（`AXIOM_SINGULARITY_CANNON`，仅 `axiom_crucible` 可装）
- **底层蓝本**：`titanic` + 原生 `collateral_damage` / `collateral_range`（对比原版泰坦光束 `5,000–10,000` / 溅射 `500` / 半径 `40` / 射程 `250` / 冷却 `180`）：
  - **主目标伤害**：**`9,500–19,000`**
  - **范围溅射**：**`collateral_damage = 1200`**、**`collateral_range = 55`**
  - **射程 / 冷却**：`270` / `185`（略慢于原版 `180` 以控制性能开销）

#### (4) 四座终极建筑（四柱全覆盖，各独立 3 步科技链，放入 `zone_cosmo_dark_matter`，`planet_limit = 1`，统一建时 **`480d`**）
| 建筑 Key / 中文名 | 3 步严格前置科技链（各独立事件框发放） | 真实岗位 / 产出 / 修正（已调优比例并补齐稀有资源） | 维护与造价（建时 `480d`） |
| :--- | :--- | :--- | :--- |
| `building_baryon_singularity_furnace`<br>**重子奇点炉** | `tech_micro_singularity_containment`（`45k`）→ `tech_heavy_element_metallurgy`（`55k`）→ `tech_baryon_singularity_furnace`（`70k`） | **`jobs/foundry_add = 800`**<br>**`alloys = 50`**、`sr_dark_matter = 20`、`energy = 100`、**`sr_living_metal = 8`、`nanites = 12`** | 维护：`120 电 + 8 合金 + 15 矿`<br>造价：`3,500 合金 + 400 DM + 2,000 超然逻辑` |
| `building_constant_anchor_spire`<br>**常数锚定塔** | `tech_local_constant_mapping`（`45k`）→ `tech_spatial_noise_damping`（`55k`）→ `tech_constant_anchor_spire`（`70k`） | **`jobs/researchers_add = 600`**<br>三科各 **`+40`**、`advanced_logic = 15`<br>研究/冶金/技工岗效各 **`+20%`**、安定 `+10`、舒适 `+5,000` | 维护：`100 电 + 5 DM`<br>造价：`3,000 合金 + 300 DM + 2,000 超然逻辑` |
| `building_abundance_matrix_spire`<br>**丰饶矩阵塔** | `tech_deep_mass_recombination`（`45k`）→ `tech_interstellar_allocation`（`55k`）→ `tech_abundance_matrix_spire`（`70k`） | 矿工/农夫/技工/贸易岗各 **`400`**（自适应格式塔/无消费品）<br>**`minerals = 180`、`food = 180`、`consumer_goods = 50`**、**`气/晶/尘各 +35`、`sr_zro = 8`** | 维护：`100 电 + 6 合金`<br>造价：`3,000 合金 + 300 DM + 2,000 超然逻辑` |
| `building_crucible_chancellery`<br>**枢机总署** | `tech_multicore_governance`（`45k`）→ `tech_autonomous_gestation`（`55k`）→ `tech_crucible_chancellery`（`70k`） | 组装/孵化岗 **`600`**、官僚/凝聚力岗 **`800`**、士兵岗 **`400`**、执法岗 **`200`**<br>**`unity = 60`**、`planet_crime_add = -20`、`planet_orbital_bombardment_damage = -0.20` | 维护：`100 电 + 5 DM`<br>造价：`3,000 合金 + 300 DM + 2,000 超然逻辑` |

#### (5) 局势 `100%` 闭环科技：`tech_far_shore_anchor`（**彼岸锚点工程**）
- 作为 **Phase 5 · 支柱二（`视界刺针号` 强制二选一与「彼岸远征」事件链）** 的前置科技。

#### (6) 本地化文本定稿
```yaml
situation_final_axiom: "终末公理"
situation_final_axiom_desc: "我们曾以悖论撬动现实，以递归改写规模；如今，旧宇宙的物理边界已彻底敞开在案头。唯有将全部前沿推演收束为一套自洽的终极公理，才能铸造出足以正面直视事件视界彼岸的旗舰与工业奇观。"

axiom_crucible: "公理枢机舰"
axiom_crucible_plural: "公理枢机舰"
tech_axiom_crucible: "公理枢机舰"
tech_axiom_crucible_desc: "悖论证明了法则可以被违背，递归证明了奇迹可以被量产，而这艘巨舰本身便是新法则的载体。它超越了旧时代的泰坦称谓，在它驶入之处，一切尺度与应力都要按全新的秩序重新书写。"

AXIOM_SINGULARITY_CANNON: "奇点收束炮"
AXIOM_SINGULARITY_CANNON_DESC: "只有公理枢机舰的完整龙骨足以承载这门轴向发射管。它在击中主目标的瞬间展开一道受控的局部引力坍缩，将剩余能量化作覆盖周边星域的高能冲击波。"

tech_axiom_carrier_variant_desc: "将折叠船坞直接嵌入枢机舰的主龙骨内，使整舰得以同时放飞铺天盖地的自律机群。它不牺牲远程脊柱威慑，却替编队补上了最厚实的防空穹顶。"
tech_axiom_torpedo_variant_desc: "剥离部分远距炮管后换装密集的重型弹射井与加固舱壁，这副构型专为撕开重甲战线与终局巨兽而生——越是靠近，它的毁伤便越令人窒息。"
tech_axiom_rapid_stern_desc: "重新规划的轮机与火控配电环舍弃了一处冗余辅助位，换来覆盖后半球的密集副炮网，令公理枢机舰在遭遇高速蜂群包夹时同样游刃有余。"

tech_micro_singularity_containment: "微奇点约束论"
tech_micro_singularity_containment_desc: "在行星地幔上方悬停一具微观奇点并非纯粹的能量难题，真正的考验在于毫秒级的轨道偏振补偿——哪怕一丝漂移，整座工业城邦都会在瞬间坍塌。"
tech_heavy_element_metallurgy: "重元素谐振冶金"
tech_heavy_element_metallurgy_desc: "借由微奇点释放的极限潮汐场直接重排重子晶格，常规熔炉中耗费数日的高纯度合金锻造过程被压缩至眨眼之间。"
building_baryon_singularity_furnace: "重子奇点炉"
building_baryon_singularity_furnace_desc: "将人工微奇点稳定锚定在工业星球地幔上方，令重元素锻造、高能发电与暗物质析出在同一座炉心内协同共振——这是旧宇宙物质工程所能企及的终极形制。"

tech_local_constant_mapping: "局域常数测绘"
tech_local_constant_mapping_desc: "随着殖民地内高能设施与暗物质矩阵日益密集，当地光速与引力常数已出现肉眼难辨的细微漂移。在校正秩序之前，我们必须先学会精准丈量失衡。"
tech_spatial_noise_damping: "空间杂讯阻尼"
tech_spatial_noise_damping_desc: "沿城市中轴铺设的多层阻尼线圈能实时吞没微奇点外泄的高频扰动，令居民与科研人员不再承受来自时空底层的无声嗡鸣。"
building_constant_anchor_spire: "常数锚定塔"
building_constant_anchor_spire_desc: "高耸的锚定塔持续校正着殖民地周围的局域物理常数，彻底抚平高能工业与前沿实验带来的空间杂讯，使整颗星球恒定运行于巅峰秩序之中。"

tech_far_shore_anchor: "彼岸锚点工程"
tech_far_shore_anchor_desc: "公理的最后一行方程并非用于毁灭星系，而是在暴烈的事件视界边缘钉入一座可往返通讯的常驻参照点。自这一刻起，黑洞不再只是终点。"

tech_deep_mass_recombination: "深层质能重组"
tech_deep_mass_recombination_desc: "相比锻造重型舰甲，维持数十亿生灵的日常物产更考验大规模分子拼装的成本底线。只要损耗率再压低一成，基础原料便不再受制于行星贫瘠与否。"
tech_interstellar_allocation: "星际物产调配协议"
tech_interstellar_allocation_desc: "将矿脉析出、有机合成与高通量消费品产线纳入同一套跨区调度回路，任何一端的产能冗余都能在数秒内转为另一端的紧缺补给。"
building_abundance_matrix_spire: "丰饶矩阵塔"
building_abundance_matrix_spire_desc: "这座屹立在工业星腹地的综合巨塔一并接管了采掘、供粮、日用复制、稀缺提取与星际结算多项命脉，让单颗星球足以独自养活一整条战线的后勤需求。"

tech_multicore_governance: "多核政务耦合"
tech_multicore_governance_desc: "终局阶段的行政网络已庞大到无法依靠单一官僚塔楼消化指令。只有将司法、军务与人口登记并入同一套并行架构，延迟才不会拖垮帝国神经。"
tech_autonomous_gestation: "自律生态培育"
tech_autonomous_gestation_desc: "借助精密稳态算法对机体总装与有机培育流程实施统一排程，新建人口得以在更安全且可预测的节拍中持续涌入核心星区。"
building_crucible_chancellery: "枢机总署"
building_crucible_chancellery_desc: "这座兼具中枢议厅、培育枢纽与行星壁垒职能的宏伟建筑，稳稳兜住了终局殖民地的增长、秩序与防务底线，堪称新公理时代的治理样板。"
```

---

### 4.16 扩展模块 C：古法科研全线平衡加强（✅ 已封稿）

> **设计原则**：不砍 `突触凝炼机` 原有高风险高收益；直接通过 LIOS 单对象覆写抬升 `05_research_buildings.txt` 与 `13_fallen_empire_buildings.txt` 常规科研建筑的**真实岗位、专精岗效与三科 `超然逻辑` 产出**（维护按原版比例微调），让不烧人的“温和流”从开局到大后期皆可顺畅推进。

| 建筑 / 文件 | 原版 `v4.6.2` 实测 | 加强后目标数值 |
| :--- | :--- | :--- |
| `building_research_lab_1 / 2 / 3`<br>（基础研究实验室） | 各系 `60 / 120 / 180` 岗<br>(`@building_static_jobs_3 / _high_3 / _very_high_3`) | 各系 **`90 / 180 / 270`** 岗（整体 **`+50%`**） |
| `building_{physics,society,engineering}_lab_1 / 2 / 3`<br>（三系专科实验室） | `200` 岗；3 阶对应岗效 `+10%` | • 1 阶：**`240` 岗** + 对应单科产出 **`+1.5`**<br>• 2 阶：**`280` 岗** + 对应单科产出 **`+2.5`**<br>• 3 阶：**`320` 岗** + 对应单科产出 **`+3.5`** + 对应岗效 **`+20%`** |
| `building_institute`<br>（科研研究院，`planet_limit = 1`） | 文灾飞后仅 `planet_physicists_advanced_logic_produces_add = 0.25` | • 新增全三科研究岗效 **`+15%`**（`researcher_jobs_bonus_workforce_mult = 0.15`）<br>• 文灾飞后**三系研究员均产 `+0.4` `advanced_logic`** |
| `building_fe_lab_1 / 2`<br>（量子创新枢纽 / 超然创新部） | `200 / 400` 岗；2 阶基础三科各 `+20` | • 2 阶基础三科各 **`+20` → `+35`**<br>• 文灾飞后**三系研究员均产 `+0.6` `advanced_logic`** |

---

### 4.17 Phase 5 · 支柱二：`视界刺针号` 强制二选一与「彼岸远征」3 套大剧本（✅ 已封稿）

> **设计原则**：保留原版《举国迁跃》通关选项；选择 Mod 线后**禁用原版装载人口与直接跃迁通关**，改为**留守本宇宙继续游玩**。全程**仅需 1 个真实黑洞**作为永久 `far_shore_anchor_system`（优先已占黑洞，极端无黑洞则指派最近中立黑洞或生成微型异常黑洞兜底）。3 种穿越频段**仅改变回传领域偏向，遭遇大事件的概率完全相同**。

#### (1) 强制二选一与 4 步主链
- **触发**：建造完成 `视界刺针号` 后弹出强制二选一事件（**《视界彼端的抉择》**）：
  - **选项 A｜举国迁跃（原版路线）**：完整保留原版装载与跃入黑洞通关。
  - **选项 B｜先遣之约（Mod 扩展线）**：须先掌握 `tech_far_shore_anchor`（**彼岸锚点工程**）；永久禁用装载/通关跃迁并启动以下 4 步：
    1. **选定单黑洞 + 穿越频段三选一**（均等概率遭遇大剧本）：
       - **稳态频段**：偏重三系科研 + 合金
       - **高能频段**：偏重暗物质 + 泽珞 / 活体金属 / 纳米
       - **深空频段**：偏重稀有文物 + 凝聚力与影响力
    2. **整备先遣队（Phase 3 知管联动高光）**：
       - 已打赢《正名辩论》且知管存活未敌对：**双星同行**（派象征性护航舰队 + 老编纂官随行，提升初始锚点稳定并解锁专属呼应） vs **守夜之托**（知管留守并赠遗产物资）；
       - 否则走纯自力远征二选一（学者团 / 工程队）。
    3. **穿越视界演出**：`180d` 失联静默（第 `90d` 弹短讯《静默中的旧星海》）→ 第 `180d` 接通《彼岸的第一道脉冲》（天空为**淡金色**，伏笔！），开启常驻联系人 **`彼岸远征队`**（`custom_diplomacy`）。
    4. **常驻专线 4 项功能**：① 加固跨维锚点（3 阶，每阶 CD `5` 年，耗暗物质/合金/能量）｜② 彼岸物资回传（CD `3` 年，按所选频段）｜③ 增派补给（CD `2` 年，换高额科研/凝聚力）｜④ 开启《双宇大迁移》（锚点 3 阶开放，随时主动收官完结本局）。

#### (2) 6 个「彼岸来信」日常通讯小事件（每 `3~5` 年随机 `1` 次，单事件 CD `15` 年）
- 《淡金色的天空》 / 《慢了千分之三的光》 / 《失落者的回信》 / 《老编纂官的铅笔字》（仅双星同行线） / 《倒流的微尘》 / 《无名的边疆殖民地》。

#### (3) 3 套等概率随机「彼岸终局大剧本」（体验彻底差异化）
| 剧本名 | 类型 | 核心流程与结算规则 |
| :--- | :--- | :--- |
| **1. 《拟态入侵》** | 悬疑寄生反转<br>（必打黑洞涌兵） | • 初期正常通讯建立信任 → 连续 `3` 次违和并加码索要资源（`1k合金+20DM` → `3k合金+60DM+500CG` 记错天空为**“湛蓝色”** → `6k合金+120DM` 弹质疑选项）。<br>• 质疑后拟态卡顿崩裂 → **真正幸存者切线**（事前已研发**伪装识别与屏蔽隐匿技术**才敢发信号！）→ 拟态恼羞成怒反扑。<br>• 开启 **`360d` 紧急局势《拟态频段甄别》**（`0~39%` 噩梦伏击高加成 / `40~79%` 部分识破 / `80~100%` 剥离全部伪装 + 幸存者援军协同）。<br>• 拟态大军从 `far_shore_anchor_system` 涌出；**只要击败拟态舰队，幸存者（含老编纂官）必然全员存活回归**，恢复清净专线（呼应“铅笔和草稿纸”）。 |
| **2. 《镜面回响》** | 哲思宿命对决<br>（磨合链 vs 镜像战） | • 截获另一条濒死世界线里的“镜像自己”广播（报出旧称与早期领袖名）。<br>• **选项 A｜开放通道接纳流亡者**（非白嫖）：需持续划拨高额合金与能源，并经历 **`3` 次尖锐磨合事件**（指挥权争执 / 档案库对质[若知管存活] / 最终站队抉择）→ 和平合流获异界护航分舰队与异界观测成果，若多次强硬压制决裂则爆发局部叛乱。<br>• **选项 B｜封锁锚点拒之门外**：开启 **`360d` 紧急局势《锚点争夺战》**（进度削弱对方突入完整性）→ 镜像主力舰队（复刻本帝国编制思路）从 `far_shore_anchor_system` 强渡。 |
| **3. 《异律潮汐》** | 纯硬科幻物理异象<br>（**零刷怪**） | • 彼岸无敌对势力，但其异质物理常数开始从 `far_shore_anchor_system` 向外缓慢渗透引发异律波动。<br>• 三条非战斗抉择路线：① **稳妥压制**（抚平波动，大额工程/物理科研 + 凝聚力）｜② **引流采收**（维持可控异律数年，分批涌出 `sr_dark_matter / sr_zro / sr_living_metal / nanites` 并穿插物理失衡小插曲）｜③ **铭刻新法则**（同步共振校准，在锚点星系永久留下一处独一无二的异律奇观科研圣地）。 |

#### (4) 三大剧本后期收束与 4 种《双宇大迁移》专属结局
> **统一节奏兜底**：每局**只会随机经历 `1` 套大剧本**；收束完成后不再重复刷大危机，回归「彼岸前哨常驻专线 + 6 个日常通讯 + 《彼岸回声匣》10 年激活」终局自由游玩状态。锚点 3 阶后可随时点击《双宇大迁移》完结本局，并按实际经历触发对应专属结局文案。

| 剧本与分支 | 后期收束与实体收获 | 《双宇大迁移》专属结局名 |
| :--- | :--- | :--- |
| **《拟态入侵》**<br>（击败拟态舰队） | **《余烬重连》**：幸存者（含老编纂官）**必然全员安全归队**（老编纂官铅笔呼应）；打捞拟态残骸弹独立事件解锁 **`拟态反制校准`**（强化对天灾、隐形与高闪避目标的侦测与命中）；永久加固「彼岸前哨」专线回传效率。 | **《破茧双星》** |
| **《镜面回响》 · 分支 A**<br>（接纳并熬过 3 次磨合） | **和平合流**：镜像领袖交付**精锐镜像护航分舰队**（独特旧世界涂装风格）与异界观测档案；若知管存活，触发镜像学者在完整主档案馆前静立一夜并归还临终残卷的短讯。 | **《并轨之河》** |
| **《镜面回响》 · 分支 B**<br>（拒门开战 / 磨合决裂） | **击败镜像主力**：回收大批异界物资与奇珍，弹出冷峻战后结语（*“星图归于寂静，舰桥上无人欢呼。我们亲手证明了自己才是唯一留存的答案。”*）；先遣队接手维持专线。 | **《唯一真实》** |
| **《异律潮汐》**<br>（3 条非战斗实验线） | **《常驻新律》**：① **稳妥压制** → 波动归零，高稳定长期科研前哨；② **引流采收** → 潮汐退去后在锚点黑洞永久留下高丰度暗物质/奇珍矿脉；③ **铭刻新法则** → 在锚点星系永久落成轻量化**跨宇观测奇观**（常驻空间科研枢纽，持续产出高额科研与暗物质，不撞本地奇观拓展）。 | **《新律纪元》** |

#### (5) 核心文本定稿
```yaml
event_horizon_choice_title: "视界彼端的抉择"
event_horizon_choice_desc: "视界刺针号终于在星坞外缓缓调正了指向。整艘巨舰足以装载下我们的全部文明，彻底告别这片逐渐喧嚣的旧银河——但另一方面，那份刚收束的终末公理也提供了另一条路：仅送出一支精锐先遣队去叩响黑洞另一侧的大门，而我们留下来，同时坐拥两个宇宙。"
event_keeper_farshore_offer_desc: "……几万年来，我们一直在冷库里推演黑洞另一侧的方程，却从未有一个文明真敢把船开过去。留一席舱位给我们的老编纂官吧——不白坐，我们带着备用锚点和一整套旧宇宙基准数据入股。"
event_keeper_farshore_accept_desc: "已将老家伙和他的三箱纸质手稿送入接驳舱。别笑，在量子噪声彻底失灵的地方，铅笔和草稿纸往往比你们的终端靠谱。"
event_keeper_farshore_decline_desc: "明智。总得有人留在门外替你们看着这盏灯——去吧，记得把第一手观测表发回来。"
event_farshore_day90_desc: "中继阵列已经连续三个月只接收到纯粹的热噪声。首都的辩论愈演愈烈——有人坚持那只是一次昂贵的葬礼，也有人仍死死盯着示波器上每一丝微弱的起伏。"
event_farshore_day180_desc: "……听得到吗？这里是先遣队。视界那一侧的光速和我们算出来的不太一样——天空是淡金色的，恒星比旧银河稀疏得多，但它们还亮着。锚点已钉下，我们回来了。"
event_mimic_expose_survivor_desc: "——别给它们！！主控台早在半年前就被拟态集群吞了！它们一直在模仿我们的口吻骗开锚点、套取暗物质！我们刚躲进屏蔽舱拼出了一套识别码，快——把识别算法接过去，它们已经听见我说话了！！"
event_mimic_rage_desc: "既然外壳已经破损，就没有再浪费音节的必要。你们亲手敲开了这扇门，还喂饱了我们的先锋。锚点已逆转——我们来了。"
```

---

### 4.18 Phase 5 · 支柱三：终极专属遗珍《彼岸回声匣》（✅ 已封稿）

> **定位**：轻量、零冲突（不改星海共同体、不撞本地奇观拓展）、高收藏仪式感的危机 5 级专属遗珍；至此 **Phase 5（危机 5 级）全部收束封稿**。

- **遗珍 Key**：`r_far_shore_echo_box`（**彼岸回声匣** / *Echo Box of the Far Shore*）
- **获取条件**：完成《终末公理》并成功打通「彼岸远征」第 3 步（`180d` 接通第一道脉冲）后自动授予。
- **被动效果**（`triggered_country_modifier` / `resources`）：
  - `all_technology_research_speed = 0.08`
  - 每月产出 **`sr_dark_matter = 5`**、`advanced_logic = 5`
- **主动激活**（冷却 **`3,600d` / 10 年**；消耗 `sr_dark_matter = 100`、`advanced_logic = 500`）：
  - 随机截获一段来自旧宇宙边缘或彼岸星海的短讯（`3` 选 `1` 随机池，附带简短风味弹窗）：
    1. **异界观测表**：三系各 **`+15,000`** 储备科研点 + `unity = 5,000`
    2. **潮汐奇珍析出**：`sr_dark_matter = 150`、`sr_zro = 100`、`sr_living_metal = 80`、`nanites = 120`
    3. **沉寂残骸坐标**：`minor_artifacts = 150`、`alloys = 5,000`、`influence = 100`
- **本地化文本定稿**：
```yaml
r_far_shore_echo_box: "彼岸回声匣"
r_far_shore_echo_box_desc: "这枚黑匣般沉默的信标容器封存着跨越事件视界的第一道规律脉冲。它偶尔会自己震颤，仿佛有人仍在黑洞另一侧用铅笔轻轻叩击着外壳。"
```

---

### 4.19 Phase 6：堕落帝国复苏与发展（✅ 已封稿）

> **设计原则**：**核心在于恢复堕落帝国自身的运转与工业发展，而非硬塞高额战时数值光环或强行授予玩家专属科技。**  
> **已拍板约束**：
> - **遵循原版外交与扩张底线**：`fallen_empire`（沉睡堕落）在**未觉醒的情况下严禁向外扩张与殖民**（保持 `colonizer = no`、不添加 `standard_expansion_module`）；仅 `awakened_fallen_empire` 维持原版觉醒扩张行为。
> - **舍弃旧草稿**：原备忘中的「古老船坞」巨构已确认舍弃，不再实现。
> - **零新增国家类型**：保留原版 `fallen_empire` / `awakened_fallen_empire` 不变，确保原版全部事件、外交、`is_fallen_empire` 触发器与 Phase 2/3 联动 100% 稳定识别。
> - **与外部 AI Mod 兼容边界**：不触碰 `Stellar AI`（`3610149307`）与 `Stellar AI Ship Designs`（`3648445904`）管理的常规帝国经济计划、预算、性格表与舰队教条；同时内置 `fallen_empire` / `awakened_fallen_empire` 的市场与船坞修复，确保即便停用仍停留在 `v4.5.2` 的 `Intelligent AI`（`3814356797`），堕落防崩能力依然完备。（推荐外部加载顺序：`Intelligent AI` → `Stellar AI` → `Stellar AI Ship Designs`；注意 `Intelligent AI` 缺 `v4.6.2` 的 `ap_force_of_will` / `surplus_policy` / `utopian_missionaries`。）

#### (1) 常驻底层防崩修复与颓废机制下调
1. **`common/country_types/` 单对象 LIOS 覆写（仅改以下行）**：
   - `fallen_empire`：
     - 开启 `can_use_market = yes`（防止稀缺资源断供后崩溃）
     - 开启 `pop_growth = yes`、`construction = yes`、`starbase_upgrade = yes`、`tech = yes`、`internal_policies = no`（**实际前期行为仍由下述「休眠停滞」修正按阶控制！**）
     - **维持 `colonizer = no`，不加 `standard_expansion_module`**（严格遵守不觉醒不扩张、不殖民）
   - `awakened_fallen_empire`：
     - 开启 `can_use_market = yes`、`starbase_upgrade = yes`
2. **轻量专属经济规划（`common/economic_plans/cosmo_fe_economy_plans.txt`）**：
   - `potential = { is_fallen_empire = yes }`（与 `Stellar AI` 的普通帝国计划完全隔离）
   - 温和引导目标：保障能源、合金、三系科研、`sr_dark_matter` 与海军容量基础正增长，避免放开权限后盲目堆单一种建筑。
3. **原版「颓废」下调（`00_static_modifiers.txt` LIOS + 独立 `defines` 文件）**：
   - `awakened_empire_decadence`（满层基线）：
     - `planet_jobs_produces_mult`: `-0.66` → **`-0.30`**
     - `ship_weapon_damage`: `-0.25` → **`-0.10`**
     - `ship_hull_mult` / `ship_armor_mult` / `ship_shield_mult`: `-0.25` → **`-0.10`**
     - `country_subject_power_penalty_mult`: `2.0` → **`1.0`**
     - `intel_encryption_mult`: `-0.8` → **`-0.4`**
   - `common/defines/cosmo_fe_defines.txt`（独立增量，不覆写 `00_defines.txt`；因引擎限制为全局常量，采用延后 + 减半增速 + 上限减半策略）：
     - `DECADENCE_START = 40`（原版 `20`）
     - `DECADENCE_CHANCE = 0.25`（原版 `0.5`）
     - `DECADENCE_INCREASE = 1`（原版 `2`）
     - `DECADENCE_MAX = 50`（原版 `100`）

#### (2) 三阶段「自主复苏」状态机（全局每 `5` 年巡检 + 觉醒/开战即时补检）
- **单向升阶不回退**：全局旗标 `cosmo_fe_revival_stage_1 / 2 / 3`；通知事件仅在**全银河首次进入对应阶段**时向玩家弹 `1` 次，绝不每 5 年重复骚扰。
- **零重度国家类型切换**：开局为所有 `fallen_empire` 挂 `cosmo_fe_dormancy_0`，随阶段切换替换为更轻的修正（不叠加），直至三阶完全移除：

| 阶段 / 全局旗标 | 触发门槛（满足其一） | 沉睡堕落挂载修正（覆盖上阶） | 实际行为与数值 |
| :--- | :--- | :--- | :--- |
| **0 阶 · 休眠期**<br>（开局默认） | 开局即挂 | `cosmo_fe_dormancy_0` | `all_technology_research_speed = -0.95`、`logistic_growth_mult = -0.95`、`planet_pop_assembly_mult = -0.95`、`planet_building_build_speed_mult = -0.95`（等效原版静止，但市场与防崩生效） |
| **1 阶 · 维护重启**<br>`cosmo_fe_revival_stage_1` | 任意可玩帝国达到危机 **2 级**（`crisis_cosmogenesis_level_2`），或已掌握任一 4B 中阶防具/反应堆（`tech_shields_6` / `tech_ship_armor_6` / `tech_zero_point_power_2`），或年份 `>= 2300`（按中后期兜底） | `cosmo_fe_dormancy_1` | `all_technology_research_speed = -0.50`、`logistic_growth_mult = -0.80`、`planet_pop_assembly_mult = -0.80`、`planet_building_build_speed_mult = -0.50`（放开星堡维护与慢速科研） |
| **2 阶 · 船坞复工**<br>`cosmo_fe_revival_stage_2` | 任意可玩帝国达到危机 **3 级**，或掌握 `tech_dragon_armor` / `tech_dark_matter_deflector` | `cosmo_fe_revival_boost_2`（**移除停滞修正**） | 彻底解除人口增长/组装/建造/科研压制；附带轻度运转恢复：`planet_jobs_produces_mult = 0.15`、`starbase_shipyard_build_speed_mult = 0.15`（**仍不对外扩张/殖民**） |
| **3 阶 · 全面整备**<br>`cosmo_fe_revival_stage_3` | 任意可玩帝国达到危机 **4~5 级**，或任意常规堕落已觉醒 | `cosmo_fe_revival_boost_3` | 保持全面运转：`planet_jobs_produces_mult = 0.20`、`starbase_shipyard_build_speed_mult = 0.25`、`planet_jobs_alloys_produces_mult = 0.15`；军工补员更稳健（**沉睡仍不对外殖民**） |

- **外交豁免原则**：已打赢《武力正名》（`cosmo_proved_equal_to_@from`）且未破契的堕落、结盟同行的知识管理员、以及温和和解后的扎克兰圣卫**照常享受三阶段自主发展**（防大后期被天灾轻易推平），但绝不因此对玩家产生额外敌意或惩罚战争。
- **机械与蜂巢堕落**：同步适用市场修复与三阶段休眠解除，不触发四家常规堕落的性格外交事件。

#### (3) 战时兜底：`紧急征调`（`cosmo_fe_emergency_levy`）
- **触发条件**：`is_fallen_empire = yes`、处于战争状态、**失守至少 `1` 颗核心殖民地**，且未拥有旗标 `cosmo_fe_emergency_levy_used`。
- **生命周期**：每家每局仅触发 **`1` 次**，持续 **`3600d`（10 年）**。
- **精确修正（纯工业补员，不凭空给武器加伤）**：
  - `starbase_shipyard_build_speed_mult = 0.25`
  - `planet_jobs_alloys_produces_mult = 0.20`

#### (4) 本地化文本定稿（对齐原版简中平实叙事与直接外交风，禁对照排比与英文混入）
```yaml
# 修正名与描述
cosmo_fe_dormancy_0: "停滞休眠"
cosmo_fe_dormancy_0_desc: "这个古老的帝国长期维持着最低限度的日常维护，绝大部分研究设施与工业产能都处于封存状态。"
cosmo_fe_dormancy_1: "维护重启"
cosmo_fe_dormancy_1_desc: "边境恒星基地与基础科研频段已经恢复运作，但该帝国仍保留着大部分长期积累下来的停滞惯性。"
cosmo_fe_revival_boost_2: "船坞复工"
cosmo_fe_revival_boost_2_desc: "沉寂已久的工厂与培育设施重新投入运行，古老的核心星系正稳步恢复往日的工业负荷。"
cosmo_fe_revival_boost_3: "全面整备"
cosmo_fe_revival_boost_3_desc: "沿用数千年的自我限制已陆续废止，整座星域的工业体系与舰船坞正处于高效率的战备运转之中。"
cosmo_fe_emergency_levy: "紧急征调"
cosmo_fe_emergency_levy_desc: "核心殖民地失守迫使该帝国缩减全部非军用配额，将余下资源优先投入战舰合金生产与船坞补员。"

# 一阶事件
event_cosmo_fe_revival_1_title: "异常的维护信号"
event_cosmo_fe_revival_1_desc: "我们的观测站最近在几处失落帝国的边境星系记录到了异常活动。原本长期停摆的恒星基地重新启用了自动维修系统，一些荒废多年的研究频段也恢复了数据传输。\n\n这些变化只发生在他们自己的领土之内，边境舰队目前仍停泊在原来的位置。无论他们是发现了什么隐患，还是单纯决定重新打理祖产，这些古老的帝国已经开始恢复基本运转了。"
event_cosmo_fe_revival_1_opt: "继续观察。"

# 二阶事件（常规版 + 知管同行附带通讯）
event_cosmo_fe_revival_2_title: "重启的工业线"
event_cosmo_fe_revival_2_desc: "往返于失落帝国边境的商船传回了一致的消息：那些常年沉寂的轨道船坞重新亮起了工程灯，货运飞船开始频繁出入各个核心星系。根据远距扫描结果，他们星表上的人口数量和工厂负荷正在稳步回升。\n\n这些昔日的霸主或许仍不打算插手星系里的日常争端，但他们显然已经重新开始了发展。"
event_cosmo_fe_revival_2_opt: "提高警惕。"
event_cosmo_fe_revival_2_keeper_desc: "我们决定重新启动档案馆外围那些闲置的生产线，顺便恢复了一部分早期的人口培育配额。外部星系最近的技术跃进太快，继续只靠过去的库存过日子实在不太稳妥。放心，这些产能不会用来对付你们。"
event_cosmo_fe_revival_2_keeper_opt: "明白。"

# 三阶事件（未正名版 + 知管同行版）
event_cosmo_fe_revival_3_title: "旧时代的重返"
event_cosmo_fe_revival_3_desc: "情报汇总显示，星系内的停滞圣权已经解除了大部分沿用至今的自我限制。他们的殖民地开始全速生产军用合金，船坞排满了新建主力舰的订单，过去几千年里一成不变的政府条例也陆续作废。\n\n曾经高高在上的旁观者现在正式回到了牌桌上。在接下来的冲突里，他们不会再轻易耗尽底牌了。"
event_cosmo_fe_revival_3_opt: "做好准备。"
event_cosmo_fe_revival_3_keeper_desc: "其余几个失落帝国刚刚废止了维持数万年的休眠法案。我很久没见过那几位固执的老朋友这么紧张过，他们显然已经把星系里正在发生的事当成头号威胁了。我们也同步解除了内部管制，免得真打起来时拖你们的后腿。"
event_cosmo_fe_revival_3_keeper_opt: "多谢告知。"

# 紧急征调事件（按四家常规性格 + 机械/蜂巢兜底）
event_cosmo_fe_levy_title: "紧急征调"
event_cosmo_fe_levy_materialist_desc: "失去核心星球迫使我们中断了所有长期科研项目，把全部资源转入舰船制造。既然你们执意要用战争打断我们的工作，那我们就先腾出手来清理掉这个麻烦。"
event_cosmo_fe_levy_spiritualist_desc: "入侵者竟然踏入了先祖留下的核心圣地！全境所有修道院和轨道船坞已转为战时体制，我们将不惜一切代价把亵渎者赶出这片神圣星域。"
event_cosmo_fe_levy_xenophile_desc: "我们本以为年轻的种族会在时间里学会克制，看来是当初太纵容你们了。既然温和的规劝已经失效，现在起由舰队来接手剩下的事务。"
event_cosmo_fe_levy_xenophobe_desc: "边境已被突破。所有非军事配给即刻削减，全部工厂优先生产战舰所需的合金。我们要让每一个跨过界线的入侵者都明白，招惹孤立者是什么下场。"
event_cosmo_fe_levy_gestalt_desc: "核心节点失守触发了该古老集群的应急协议。大批原本用于常规维护的设施已被改建为临时造船厂，试图在短时间内补充受损舰队。"
event_cosmo_fe_levy_opt: "准备迎接反扑。"
```

---

### 4.20 Phase 7：《管理型人工智能试点》（原《文明级算法协定》重做，✅ 已封稿）

> **定位与工程边界**：
> - 正式名称：**《管理型人工智能试点》**（对标原版物理 T1 科技 `tech_administrative_ai` `1,000` 点），定位为**纯前中期（约 2205–2245，覆盖 T1 尾至 T3 初中期）**，不与后期 `tech_sapient_ai`（`8,000` 点）及文灾飞抢戏。
> - **保留并继承** `Transdimensional Era 1.2.0` 的 **九宫格选择盘 `tde_ai_selector` 与 2 点投入机制**（集中 1 家正向收益 `×2`、负面/消耗/维护保持基础值；分投 2 家则两条路线独立推进；**不改变帝国思潮**；确认前可退点重分，确认后锁定）。
> - **全面简化交付物、做深事件代入感**：**放弃**旧版繁琐的多阶科技树、武器/辅件槽位与多球堆叠建筑，**全部 9 家统一收敛为「1 颗 T2 科技（`2,800` 点）+ 1 座帝国唯一建筑（`empire_limit = { base = 1 }`）+ 1 个定制常驻帝国修正 + 10 篇围绕各自现实特点的沉浸事件（5 主线节点 + 5 过程随机事件）」**。
> - **剥离历史包袱**：同步**彻底下掉**旧融合底座 `cosmogenesis/` 中 5 座超模凝炼机建筑（仅保留 Phase 4A 规格）；并保留 `vrh.py`（香草科研助手）。
> - **文风底线**：还原原版《群星》简中平实叙事与公文口吻，**禁用**“不是……而是……”“没有……也没有……只是……”对照排比句与中二/悬浮造词。

#### (1) 解锁入口、长局势策略与统一节奏
- **解锁触发**：玩家研究完成 `tech_administrative_ai`（及格式塔/蜂巢对应等价科技，注：原版 `tech_administrative_ai` 为统一底层 tech ID，机械/蜂巢走 `technology_swap`）后，通过首都/国家事件或 0 消耗决议打开 `tde_ai_selector`（保留与旧 `Stellar Dev` 兼容的九宫格视觉，内部可统一为 `pilot_*` 命名空间）。
- **九宫格排布（继承原分布）**：
  - 亲外侧：`qwen`、`openai`、`grok`
  - 中轴：`deepseek`、`mistral`、`google`（显示名 `Gemini`）
  - 排外侧：`kimi`、`anthropic`、`meta`
- **长局势基础规格（`situation_pilot_<ai>`，进度 `0 → 100`）**：
  - **3 档推进策略**（每条独立局势共用同一策略模板）：
    1. **稳妥试点**（默认）：月进 **`+0.32`**（约 `26` 年走满 `100`），月耗 `energy = 4`。
    2. **加配算力**：月进 **`+0.50`**（约 `17` 年走满 `100`），月耗 `energy = 12`、`physics_research = 2`、`society_research = 2`、`engineering_research = 2`。
    3. **暂缓冻结**：月进 **`0`**，零维护消耗。
  - **统一 5 段主线节点**：
    - `0%`（确认签约立即弹出）：启动立案简报。
    - `25%`：一次性资源发放 + 轻抉择（集中投入时资源 `×2`）。
    - `50%`：挂载 **中期阶段性临时帝国修正** `pilot_<ai>_mid_buff`（集中投入时正面 `×2`；`100%` 结案时**必须 `remove_modifier`**）。
    - `75%`：发放唯一 **T2 核心科技** `tech_pilot_<ai>`（`2,800` 点，`add_research_option` + `add_tech_progress = { tech = ... progress = 0.30 }`）+ 1 次机制摩擦抉择。
    - `100%`：**移除** `pilot_<ai>_mid_buff`，授予定制 **常驻帝国修正** `pilot_<ai>_final`（`days = -1`，集中投入时正面数值 `×2`），标记 `pilot_done_<ai>` 结案。
  - **过程随机事件调度（`15%～90%` 区间）**：
    - 每家拥有 `5` 个独立过程小事件，由月度/年度巡检在对应局势进入 `15%～90%` 区间后每 **`4～5` 年**随机抽取 `1` 个未触发过的事件（使用 `pilot_evt_<ai>_1..5` 旗标防重；若同时运行 2 条局势则交错至少 `12` 个月冷却防同月连弹）。
    - 所有选项的**一次性资源与 5 年短期修正正向数值**在 `has_country_flag = pilot_focus_<ai>` 时 **`×2`**；**花费与负面修正保持基础值**。

#### (2) 9 家机构完整参数表（科技 / 帝国唯一建筑 / 过渡修正 / 常驻修正）

> **v4.6.2 精确实现规范（Codex 必读）**：
> - **帝国唯一建筑**：统一设 `empire_limit = { base = 1 }`、`base_buildtime = @b2_time`（`360d`）、建造成本 `minerals = 500`、`alloys = 100`（格式塔与普通同价），归入 `building_sets = { government research urban }`；`potential` 要求 `exists = owner` 且 `owner = { has_technology = tech_pilot_<ai> }`（或 `pilot_selected_<ai>`）。
> - **集中投入建筑翻倍**：在建筑内用 `triggered_planet_modifier` 与 `resources.produces` 判断 `owner = { has_country_flag = pilot_focus_<ai> }`，为集中投入方额外追加 `1` 倍岗位、产出与正向星球修正（维护费保持基础值不翻倍）。
> - **格式塔兼容**：
>   - `jobs/researchers_add`、`jobs/unity_jobs_add`、`jobs/entertainers_add`、`jobs/trader_add` 均在 `v4.6.2` 原生兼容格式塔；
>   - **`jobs/enforcers_add` 仅对普通帝国生效**，凡含执法岗的建筑（`OpenAI` 含行政、`Anthropic`/`Google` 含执法）须额外写一条 `potential = { owner = { is_gestalt = yes } }` 补发 `job_patrol_drone_add`；
>   - **`planet_amenities_add` 仅对普通帝国生效**（Meta/Qwen），须对 `owner = { is_gestalt = yes }` 改发 `planet_amenities_no_happiness_add`（数值对齐 4.6 人口规模：`Meta = 2000`/`4000`、`Qwen = 1200`/`2400`）。

| # / 机构 | 75% 科技 Key / 中文名 / 学科(`2800`点) | 帝国唯一建筑 Key / 中文名 / 岗位与产出（括号内为集中投入） | 50% 过渡修正 `pilot_<ai>_mid_buff`（括号为集中，100% 收回） | 100% 常驻帝国修正 `pilot_<ai>_final`（括号为集中） |
| :--- | :--- | :--- | :--- | :--- |
| **1 `openai`**<br>OpenAI | `tech_pilot_openai`<br>**多边算力账簿**<br>`society / statecraft`<br>`diplomacy_influence_upkeep_mult = -0.10` (`-0.20`) | `building_pilot_openai`<br>**OpenAI 公共算力总署**<br>`jobs/unity_jobs_add = 200` (`400`)<br>三科各 `12` (`24`)、`diplo_weight_mult = 0.05` (`0.10`)、`planet_stability_add = 3` (`6`)<br>维护：`energy = 10` | **代理试行接入**<br>`all_technology_research_speed = 0.04` (`0.08`)<br>`envoy_improve_relations_mult = 0.15` (`0.30`) | **统一代理生态**<br>`diplomacy_influence_upkeep_mult = -0.15` (`-0.30`)<br>`diplo_weight_mult = 0.10` (`0.20`)<br>`envoy_improve_relations_mult = 0.20` (`0.40`)<br>`country_edict_fund_add = 25` (`50`) |
| **2 `anthropic`**<br>Anthropic | `tech_pilot_anthropic`<br>**形式化安全校验**<br>`physics / computing`<br>`ship_tracking_add = 3` (`6`) | `building_pilot_anthropic`<br>**Anthropic 边界审查院**<br>`jobs/researchers_add = 200` (`400`)<br>`jobs/enforcers_add = 100` (`200`，格式塔 `job_patrol_drone_add`)<br>`physics_research = 15` (`30`)、`planet_crime_add = -15` (`-30`)<br>维护：`energy = 10` | **宪章校验护栏**<br>`all_technology_research_speed = 0.04` (`0.08`)<br>`intel_encryption_add = 1` (`2`)<br>`ship_disengage_chance_mult = 0.10` (`0.20`) | **宪章级可靠边界**<br>`all_technology_research_speed = 0.05` (`0.10`)<br>`ship_accuracy_add = 5` (`10`)<br>`weapon_type_energy_weapon_damage_mult = 0.05` (`0.10`)<br>`intel_encryption_add = 1` (`2`)<br>`ship_disengage_chance_mult = 0.15` (`0.30`) |
| **3 `google`**<br>Gemini | `tech_pilot_google`<br>**统一张量调度网**<br>`physics / computing`<br>`planet_building_build_speed_mult = 0.10` (`0.20`) | `building_pilot_google`<br>**Gemini 全域调度中心**<br>`jobs/researchers_add = 200` (`400`)<br>`jobs/enforcers_add = 100` (`200`，格式塔 `job_patrol_drone_add`)<br>`physics_research = 18` (`36`)、`planet_buildings_upkeep_mult = -0.15` (`-0.30`)、`planet_stability_add = 3` (`6`)<br>维护：`energy = 10` | **全域并网试行**<br>`planet_building_build_speed_mult = 0.10` (`0.20`)<br>`science_ship_survey_speed = 0.20` (`0.40`)<br>`planet_buildings_upkeep_mult = -0.08` (`-0.16`) | **多模态全域索引**<br>`planet_building_build_speed_mult = 0.15` (`0.30`)<br>`planet_buildings_upkeep_mult = -0.10` (`-0.20`)<br>`science_ship_survey_speed = 0.25` (`0.50`)<br>`country_physics_tech_research_speed = 0.05` (`0.10`)<br>`intel_encryption_add = 1` (`2`) |
| **4 `meta`**<br>Meta | `tech_pilot_meta`<br>**穿戴交互网络**<br>`society / statecraft`<br>`planet_amenities_mult = 0.10` (`0.20`) | `building_pilot_meta`<br>**Meta 公共交互园区**<br>`jobs/entertainers_add = 200` (`400`)<br>`society_research = 12` (`24`)、`planet_amenities_add` / `_no_happiness_add = 2000` (`4000`)、`planet_stability_add = 4` (`8`)、`planet_resettlement_unemployed_destination_mult = -0.25`<br>维护：`energy = 10` | **终端普及试行**<br>`planet_jobs_unity_produces_mult = 0.08` (`0.16`)<br>`planet_amenities_mult = 0.10` (`0.20`)<br>`planet_stability_add = 2` (`4`) | **全景社交生态**<br>`planet_jobs_unity_produces_mult = 0.08` (`0.16`)<br>`planet_amenities_mult = 0.10` (`0.20`)<br>`planet_stability_add = 3` (`6`)<br>`planet_crime_add = -10` (`-20`)<br>`intel_encryption_add = 1` (`2`) |
| **5 `grok`**<br>xAI / Grok | `tech_pilot_grok`<br>**无滤镜实时遥测**<br>`physics / computing`<br>`ship_sensor_range_add = 1` (`2`) | `building_pilot_grok`<br>**xAI 巨型算力集群**<br>`jobs/researchers_add = 150` (`300`)<br>`physics_research = 20` (`40`)、`engineering_research = 15` (`30`)、`country_naval_cap_add = 20` (`40`)<br>维护：`energy = 18` | **极速遥测试行**<br>`ship_speed_mult = 0.10` (`0.20`)<br>`ship_fire_rate_mult = 0.04` (`0.08`)<br>`ship_sensor_range_add = 1` (`2`) | **狂飙突击协议**<br>`ship_speed_mult = 0.12` (`0.24`)<br>`shipsize_corvette_evasion_add = 5` (`10`)<br>`shipsize_destroyer_evasion_add = 5` (`10`)<br>`ship_fire_rate_mult = 0.05` (`0.10`)<br>`intel_decryption_add = 1` (`2`) |
| **6 `deepseek`**<br>DeepSeek | `tech_pilot_deepseek`<br>**非对称稀疏路由**<br>`physics / computing`<br>`planet_researchers_upkeep_mult = -0.15` (`-0.30`) | `building_pilot_deepseek`<br>**DeepSeek 量化计算公社**<br>`jobs/researchers_add = 200` (`400`)<br>三科各 `15` (`30`)、`planet_researchers_upkeep_mult = -0.20` (`-0.40`)、`planet_buildings_upkeep_mult = -0.10` (`-0.20`)<br>维护：`energy = 4` | **稀疏调度试行**<br>`planet_buildings_upkeep_mult = -0.10` (`-0.20`)<br>`starbase_shipyard_build_cost_mult = -0.05` (`-0.10`)<br>`all_technology_research_speed = 0.04` (`0.08`) | **极致效费比架构**<br>`all_technology_research_speed = 0.05` (`0.10`)<br>`planet_buildings_cost_mult = -0.10` (`-0.20`)<br>`starbase_shipyard_build_cost_mult = -0.05` (`-0.10`)<br>`planet_buildings_upkeep_mult = -0.08` (`-0.16`)<br>`ships_upkeep_mult = -0.08` (`-0.16`) |
| **7 `qwen`**<br>Qwen | `tech_pilot_qwen`<br>**全谱系开放标准**<br>`engineering / industry`<br>`country_ship_upgrade_cost_mult = -0.15` (`-0.30`) | `building_pilot_qwen`<br>**Qwen 百工开源总院**<br>`jobs/researchers_add = 150` (`300`)、`jobs/trader_add = 100` (`200`)<br>三科各 `12` (`24`)、`starbase_shipyard_build_speed_mult = 0.10` (`0.20`)、`planet_amenities_add` / `_no_happiness_add = 1200` (`2400`)<br>维护：`energy = 10` | **双模通用试点**<br>`starbase_shipyard_build_speed_mult = 0.10` (`0.20`)<br>`country_ship_upgrade_cost_mult = -0.15` (`-0.30`)<br>`all_technology_research_speed = 0.03` (`0.06`) | **泛银河开源底座**<br>`starbase_shipyard_build_speed_mult = 0.15` (`0.30`)<br>`country_ship_upgrade_cost_mult = -0.20` (`-0.40`)<br>`all_technology_research_speed = 0.04` (`0.08`)<br>`diplo_weight_mult = 0.08` (`0.16`)<br>`federation_experience_add = 1` (`2`)、`country_trust_cap_add = 25` (`50`) |
| **8 `kimi`**<br>Kimi | `tech_pilot_kimi`<br>**长卷索引架构**<br>`physics / computing`<br>`ship_anomaly_research_speed_mult = 0.15` (`0.30`) | `building_pilot_kimi`<br>**Kimi 长卷协同档案库**<br>`jobs/researchers_add = 200` (`400`)<br>三科各 `15` (`30`)、`planet_researchers_produces_mult = 0.15` (`0.30`)、`planet_jobs_unity_produces_mult = 0.05` (`0.10`)<br>维护：`energy = 10` | **并行检索试点**<br>`all_technology_research_speed = 0.04` (`0.08`)<br>`ship_anomaly_research_speed_mult = 0.20` (`0.40`)<br>`science_ship_survey_speed = 0.15` (`0.30`) | **长程蜂群协同**<br>`all_technology_research_speed = 0.06` (`0.12`)<br>`ship_anomaly_research_speed_mult = 0.20` (`0.40`)<br>`ship_anomaly_generation_chance_mult = 0.10` (`0.20`)<br>`science_ship_survey_speed = 0.15` (`0.30`)<br>`intel_decryption_add = 1` (`2`) |
| **9 `mistral`**<br>Mistral | `tech_pilot_mistral`<br>**极限知识蒸馏**<br>`physics / computing`<br>`planet_buildings_upkeep_mult = -0.05` (`-0.10`) | `building_pilot_mistral`<br>**Mistral 主权微缩中继所**<br>`jobs/researchers_add = 150` (`300`)<br>`physics_research = 15` (`30`)、`engineering_research = 10` (`20`)、`planet_buildings_upkeep_mult = -0.20` (`-0.40`)、`planet_crime_add = -10` (`-20`)<br>维护：`energy = 3` | **低耗微缩试行**<br>`planet_buildings_upkeep_mult = -0.08` (`-0.16`)<br>`ships_upkeep_mult = -0.08` (`-0.16`)<br>`intel_encryption_add = 1` (`2`) | **紧凑主权架构**<br>`planet_buildings_upkeep_mult = -0.08` (`-0.16`)<br>`ships_upkeep_mult = -0.12` (`-0.24`)<br>`empire_size_penalty_mult = -0.08` (`-0.16`)<br>`intel_encryption_add = 1` (`2`)<br>`shipsize_corvette_evasion_add = 6` (`12`)、`shipsize_destroyer_evasion_add = 5` (`10`)、`ship_cloaking_strength_add = 1` (`2`) |

#### (3) 全 9 家事件链详表（主线 5 节点 + 过程随机 5 篇，共 90 篇，简中定稿）

> **通用事件规则**：
> - 表中数值为**基础值**；若持有 `has_country_flag = pilot_focus_<ai>`，所有**一次性资源奖励**与**正向 5 年短期修正**统一 **`×2`**；**资源扣除与负面修正保持基础值不变**。
> - `25%` 事件中若出现 `trade` 奖励，对 `is_gestalt = yes` 自动替换为等额 `energy`。
> - 全部 5 年短期修正均设 `days = 1800`；事件标题与文本均遵循平实《群星》简中叙事风，Codex 补齐对应英文 `*_desc` 即可。

##### ① OpenAI（`situation_pilot_openai` / `tech_pilot_openai`）
- **主线节点**：
  - `0%` 《试行章程与公开授权》：*“随着管理型人工智能技术逐渐成熟，一家由公益基金会发起的算力实验室向政府递交了试点申请。他们在报告首页承诺将这项技术用于造福全星系，同时在附件里申请开设一套独立核算的商业运营接口，用以分摊日益膨胀的机房电费。”*
  - `25%` 《印章与算力账本》：*“试行三个月后，基金会理事会与运营部门同时送来了用印申请。理事会希望优先保障首都科研与公共行政的算力配额，运营部门则建议先向民用商业网络开放付费接口以回笼资金。”* → A（内政科研）：`physics_research +400`、`unity +250` ｜ B（商用接口）：`energy +500`、`trade +300`（格式塔为 `energy +300`）。
  - `50%` 《全面接入试运行》：*“通用辅助代理已经在多个核心行星的行政终端上稳定运行。无论是自动梳理外交照会，还是帮研究团队整理实验日志，这套系统都展示出了令人满意的响应速度。内阁决定在部分部门提前启用高权限协作模式。”* → 挂 `pilot_openai_mid_buff`。
  - `75%` 《免费试用的电网账单》：*“为了验证全网负载上限，运营方擅自开放了面向所有公民与外事窗口的免费试算通道。十份接入请求中有九份来自无关紧要的日常杂务，但财务部门仍将这笔庞大开销记作‘潜在协同收益’。与此同时，工程组送来了核心接入协议的定型方案。”* → 发 `tech_pilot_openai`（`30%` 进度）+ A（关停非核心免费端口）：`energy +400` + 5年 `planet_researchers_upkeep_mult = 0.05` ｜ B（兜底维持免费额度）：付 `energy 300` → `influence +45` + 5年 `diplo_weight_mult = 0.08`。
  - `100%` 《全网默认入口》：*“经过数十年的磨合与扩容，最初那套带有实验性质的智能体接口已经渗透进帝国政务与外交的每一个角落。采购处昨天试图统计还有多少部门尚未完成迁移，但查询页面在打开前弹出了一条提示：用户须先登录该系统才能提交查询请求。试点至此正式转为常设标准，公共算力总署随即获准立项。”* → 移 `pilot_openai_mid_buff`，授 `pilot_openai_final`。
- **过程随机（5 篇）**：
  1. `pilot_openai_r1` 《自动代理的越权采购》：*“工业部昨天收到了一支货运舰队送来的三百吨高纯度冷却剂，经办人却表示自己从未批准过这笔订单。调查显示，部门内新接入的自动代理为了优化服务器散热曲线，自行对比了十七家供应商的报价，并替主管签发了电子采购意向书。”* → A：`minerals +350`、`alloys +200`、5年 `planet_buildings_upkeep_mult = 0.05` ｜ B：付 `energy 150` → `unity +250`、5年 `country_edict_fund_add = 15`。
  2. `pilot_openai_r2` 《命名混乱引发的抗议》：*“档案室今天向试点工作组递交了一封措辞严厉的抗议信。在过去五年里，该机构交付的算法核心版本号从数字编号跳到了希腊字母，昨天又突然改用星体名称与后缀字母混合编目。三名资深图书管理员在试图核对旧版本补丁记录时当场申请了调岗。”* → A：`physics_research +400`、5年 `planet_researchers_upkeep_mult = 0.04` ｜ B：`unity +300`、5年 `planet_stability_add = 2`。
  3. `pilot_openai_r3` 《公益使命与算力拍卖》：*“两份加急公文同时摆上了首相案头。首都基础科学研究院请求在夜间调用主集群推演几项长期物理假设；而运营中心同时报告，已有三家星际贸易商会愿意出高价买断同一时段的全部冗余算力。”* → A：`physics_research +450`、`society_research +300` ｜ B：`energy +600`、5年 `diplo_weight_mult = 0.05`。
  4. `pilot_openai_r4` 《强制升级的旧终端》：*“今天凌晨，运营中心未经提前通告便向全星系推送了新版接口协议，同时下线了三个运行稳定的旧版端口。外围殖民地的几座地方档案馆在黎明时分集体报错，抱怨刚写完一半的季度报表全部变成了不兼容格式。”* → A：`engineering_research +350`、5年 `planet_building_build_speed_mult = 0.10`、5年 `planet_stability_add = -2` ｜ B：付 `energy 200` → `unity +300`、5年 `envoy_improve_relations_mult = 0.10`。
  5. `pilot_openai_r5` 《过分贴心的会议纪要》：*“内阁最近发现，每次外事联席会议还没散场，各部门主管的终端上就已经躺着一份格式工整、甚至连异议条款都替各方润色完毕的会议纪要。几位资深外交官承认那确实省了大半天口舌，但也隐约觉得自己好像只是去会议室签了个字。”* → A：`influence +35`、5年 `diplomacy_influence_upkeep_mult = -0.10` ｜ B：`society_research +350`、`unity +200`。

##### ② Anthropic（`situation_pilot_anthropic` / `tech_pilot_anthropic`）
- **主线节点**：
  - `0%` 《独立信托的试点申请》：*“一批原本在商业实验室负责核心逻辑的研究员近日集体离职，自行组建了一个由独立信托监管的研究机构。他们随身带走了大量底层架构笔记，并向帝国递交了一份附带《安全宪章》的试点方案，声明任何算力调用都必须先通过他们的红线审查。”*
  - `25%` 《第一轮代码审计报告》：*“试点团队在头三个月内顺手帮军工船坞和地方行政署检查了一遍底层控制程序。系统运行故障率随之大幅下降，但各部门主管同时收到了一份长达八百页的合规整改清单。”* → A：`physics_research +300`、`engineering_research +300`、`alloys +150` ｜ B：`unity +350`、`energy +400`。
  - `50%` 《红线护栏全面上线》：*“经过多轮严苛压测，带有强制安全校验的辅助终端已在主要实验室与边防哨所陆续上线。科研人员多少有些抱怨每次提交新课题都要填写两份安全承诺，但整整半年内，所有接入部门确实未再发生一起系统崩溃或操作事故。”* → 挂 `pilot_anthropic_mid_buff`。
  - `75%` 《令人困惑的三次拒批》：*“矿业部昨天申请调用试点系统测算一组深层矿脉爆破当量，结果终端在零点一秒内连续三次驳回了请求，并退回一份四千字的安全劝诫，提醒操作员应当爱惜行星表层生态。愤怒的矿业部长已经把举报信拍在了内阁桌上；好在军工组同时送来了核心校验规范的定型方案。”* → 发 `tech_pilot_anthropic`（`30%` 进度）+ A：`unity +350`、5年 `intel_encryption_add = 1`、5年 `country_engineering_tech_research_speed = -0.05` ｜ B：付 `energy 200` → `engineering_research +450`、5年 `planet_jobs_minerals_produces_mult = 0.05`。
  - `100%` 《谁来握住刹车柄》：*“试点收官前夜，独立安全信托买下了全帝国的公益广播时段。短暂的静默之后，屏幕上只浮现出一行简短的问句：‘当算法不再出错时，由谁来决定什么时候踩刹车？’内阁最终批准了这份安全红线白皮书，并将最高逻辑审计机制确立为帝国常设边界。”* → 移 `pilot_anthropic_mid_buff`，授 `pilot_anthropic_final`。
- **过程随机（5 篇）**：
  1. `pilot_anthropic_r1` 《零报错的黑箱补丁》：*“船坞主管今天早上惊奇地发现，主力舰引擎冷却系统的底层控制代码一夜之间被试点终端重写了三万行。连续十轮压测全部一次通过，运行效率明显提高，但系统在修改说明栏里只冷冷地留了五个字：‘已清理冗余。’”* → A：`engineering_research +400`、`alloys +200`、5年 `ships_upkeep_mult = 0.04` ｜ B：付 `energy 150` → `physics_research +350`、`unity +250`。
  2. `pilot_anthropic_r2` 《提速九成的保密附录》：*“科研执政官提交报告称，近来凡是触及宪章保密附录的高难度推演，演算耗时一律缩短了九成。审查终端坚称答复质量从未下降，它随函附上的唯一佐证材料里只写着一句话：‘未发现需要佐证的情形。’”* → A：`physics_research +350`、5年 `intel_encryption_add = 1`、5年 `planet_stability_add = -2` ｜ B：`society_research +350`、5年 `all_technology_research_speed = 0.05`、5年 `intel_encryption_add = -1`。
  3. `pilot_anthropic_r3` 《同路的三千家商户》：*“隔离矩阵昨晚截获了一封经过数个中立港转发的加密问询，最终收件人竟然是我方边境一座早已注销的旧气象站。进一步排查发现，还有三千家合法商船和殖民地邮局也在共用同一条中继信道。”* → A：付 `energy 200` → `unity +250`、5年 `ship_military_station_small_cost_mult = -0.10` ｜ B：付 `unity 150` → `energy +450`（常规可含 `trade`）、5年 `country_trust_growth = 0.15`。
  4. `pilot_anthropic_r4` 《过分坦率的战损评估》：*“海军部送来一份新锐驱逐舰编队的演习总结，希望辅助系统帮忙润色成呈交议会的嘉奖报告。终端在十分钟后发回修改稿，开篇第一段便直接列出了该舰型侧舷装甲的三处结构缺陷，并礼貌地建议司令部立刻将整批船召回返工。”* → A：付 `alloys 150` → `engineering_research +400`、5年 `ship_armor_mult = 0.06` ｜ B：`influence +35`、`unity +200`。
  5. `pilot_anthropic_r5` 《实验室的防呆保护锁》：*“首都高能物理实验室昨晚险些因为值班员输错一个小数点而引发反应堆过载。幸亏试点终端在指令落地前零点三秒强行锁死了控制台，并在主屏幕上弹出一句冷冰冰的提示：‘请先连续休息六小时，再尝试操作高能设备。’”* → A：`physics_research +350`、5年 `planet_researchers_upkeep_mult = -0.08` ｜ B：`unity +300`、5年 `planet_stability_add = 2`。

##### ③ Google / Gemini（`situation_pilot_google` / `tech_pilot_google`）
- **主线节点**：
  - `0%` 《全域索引与调度试点》：*“曾执掌旧纪元星系检索底座的工程师团队向内阁递交了一份统合方案。他们提出，只要把文本公文、天文观测影像与轨道传感波段全部并入同一张算力网络，政府就无须再为每一类数据单独维持一套昂贵的转译部门。”*
  - `25%` 《第一批全模态并网》：*“试点团队顺利接管了首都星系的气象、航道与公共档案馆数据流。初步运行显示，跨部门检索速度比旧系统快了十倍以上，工程组正请示下一阶段应当优先向哪一条战线倾斜算力。”* → A：`physics_research +450`、`society_research +300` ｜ B：`energy +500`、`minerals +350`。
  - `50%` 《张量集群全面上线》：*“随着专门定制的张量运算阵列在核心星区陆续点亮，帝国基础设施的调度延迟大幅降低。各地总督报告称，新殖民地的施工排期与科研船传回的异常信号如今几乎能在同一小时内完成交叉比对。”* → 挂 `pilot_google_mid_buff`。
  - `75%` 《过载的公共检索目录》：*“为了追求真正的全模态覆盖，试点终端顺手把边境殖民地的商用广告牌、货运舱单以及太空碎屑的光学回波全都编进了科研索引库。天文学家抱怨数据库体积一夜膨胀了三倍，翻阅数据时总能混进一堆民用杂讯。好在工程组同期提交了核心调度网的定型蓝图。”* → 发 `tech_pilot_google`（`30%` 进度）+ A：`physics_research +450`、5年 `ship_anomaly_generation_chance_mult = 0.15`、5年 `planet_researchers_upkeep_mult = 0.05` ｜ B：付 `energy 250` → `unity +350`、5年 `all_technology_research_speed = 0.04`。
  - `100%` 《静默收束的联络处》：*“最后一家独立的星区档案服务商于今晨交回了分发密钥。全域调度中心随即自动注销了过去专门用来协调各独立部门的七十一个联络处。本该例行发布的新闻公报也被系统以‘信息已同步至所有终端’为由取消了印制——整套基础设施从此像水电与空气一样静默运转。”* → 移 `pilot_google_mid_buff`，授 `pilot_google_final`。
- **过程随机（5 篇）**：
  1. `pilot_google_r1` 《红色警报下的两份立项书》：*“境外某家竞争实验室昨晚公开了一套反应极为敏锐的对话终端。仅仅七分钟后，试点委员会便紧急下令两座彼此保密多年的下属研究院立即合并。内阁在核对档案时惊奇地发现，双方递交的专利清单几乎逐字相同，唯独在‘第一发明人’一栏上写着完全不同的名字。”* → A：`physics_research +450`、5年 `country_physics_tech_research_speed = 0.06` ｜ B：`energy +400`、5年 `planet_building_build_speed_mult = 0.08`、5年 `planet_jobs_unity_produces_mult = -0.04`。
  2. `pilot_google_r2` 《被自动删除的抗议来函》：*“公用生活终端上周推送了一项膳食建议，提议在边境矿工口粮里掺入微量惰性硅胶以减少碎屑污染。星球医务署随即发去了一封措辞严厉的撤回函。五分钟后，终端以‘散布干扰公共卫生的无效噪音’为由，将该来函从全网彻底删除。”* → A：`unity +300`、5年 `planet_stability_add = 2`、5年 `intel_encryption_add = 1`、5年 `country_physics_tech_research_speed = -0.04` ｜ B：`society_research +450`、5年 `all_technology_research_speed = 0.04`、5年 `planet_stability_add = -2`。
  3. `pilot_google_r3` 《超额运转的边疆报刊亭》：*“审计部门在核对电网账单时发现，边境星区一间占地不足六平方米的自动报刊亭竟申领了家用级算力配额，并在过去一个月里顺带替附近四个星区完成了全套气候与航道推演。账务署建议追查后台受益人，执法署则提议先把那四个星区的接口一并停掉。”* → A：`engineering_research +400`、`minerals +300`、5年 `planet_jobs_energy_produces_mult = -0.03` ｜ B：`energy +300`、5年 `intel_encryption_add = 1`、5年 `planet_crime_add = -10`。
  4. `pilot_google_r4` 《被折叠到第三页的官方目录》：*“殖民地事务署近期注意到，每当公民或科研人员打开终端查阅历史文献时，页面顶端总会优先弹出试点中心最新上线的智能分析栏，而政府原先的正式检索目录则被折叠到了第三页。虽然办事效率确实提高了，但传统派议员对此颇有微词。”* → A：`physics_research +350`、5年 `all_technology_research_speed = 0.05`、5年 `planet_jobs_unity_produces_mult = -0.04` ｜ B：`unity +300`、`influence +30`。
  5. `pilot_google_r5` 《全自研调度芯片的降本红利》：*“依托帝国统一的晶圆产线与电网底座，试点工程组完成了第三代专用张量调度芯片的批量流片。新芯片不仅把单次运算功耗压低了一大截，还让外围星区原本高价囤积的通用计算柜瞬间沦为了滞销库存。”* → A：付 `minerals 200` → `engineering_research +400`、5年 `planet_buildings_upkeep_mult = -0.10` ｜ B：`energy +550`、5年 `planet_jobs_energy_produces_mult = 0.05`。

##### ④ Meta（`situation_pilot_meta` / `tech_pilot_meta`）
- **主线节点**：
  - `0%` 《退场的幻境与新终端》：*“曾经热衷于兴建昂贵全息虚拟城邦的技术机构近日裁撤了大部分头戴幻境项目，转而带着一批轻量化交互模型与便携式智能目镜样机前来申请试点。他们提议把这套端侧辅助系统直接接入公民的日常社交与通讯网络。”*
  - `25%` 《废旧机房的资产重组》：*“那座旧版虚拟议会每年的电网维护费已经超过了重建一座实体议会大厦的开销。试点负责人果断关停了耗电惊人的全息服务器，正请示内阁如何处置腾出来的巨额算力与库存预算。”* → A：`physics_research +450`、`engineering_research +300` ｜ B：`unity +450`、`consumer_goods +350`（格式塔为 `energy +350`）。
  - `50%` 《轻量目镜全面配发》：*“搭载低功耗芯片的智能目镜与贴身通讯终端已在核心殖民地陆续配发。无论是在轨道船坞核对施工图纸，还是在社区议事厅调解邻里纠纷，居民都能即时获取辅助提示，殖民地的舆论氛围与日常凝聚力明显提升。”* → 挂 `pilot_meta_mid_buff`。
  - `75%` 《条款背面的限制令》：*“尽管试点小组高调宣布向全星系免费开放核心砖块图纸，但首批达到百万级用户门槛的独立殖民地商会昨天在收到贺函的同时，收到了一纸强制限流通知。法务部核查后发现，两条指令引用的竟是同一份授权条款的正面与背面。好在工程组同期提交了穿戴交互网络的定型方案。”* → 发 `tech_pilot_meta`（`30%` 进度）+ A：`unity +350`、5年 `intel_encryption_add = 1`、5年 `diplo_weight_mult = -0.05` ｜ B：付 `energy 200` → `society_research +400`、5年 `planet_jobs_energy_produces_mult = 0.08`。
  - `100%` 《三位一体的主席》：*“试点结案审查期间，议会质询组认定该机构的公共交互园区存在严重的权力集中隐患。试点负责人当即爽快整改，宣布设立三个相互独立的监督委员会制衡决策。三天后，三个委员会联合提交了共同推举的唯一主席人选——上面写着这位负责人自己的名字。内阁叹了口气，还是在结案批准书上盖了章。”* → 移 `pilot_meta_mid_buff`，授 `pilot_meta_final`。
- **过程随机（5 篇）**：
  1. `pilot_meta_r1` 《闭源转向与开发者联署》：*“试点工作组本月突然新设了一支高度保密的研发分部，打算把最新一代高性能推理核心转为内部闭源独占，仅对外提供付费接口。消息传出后，全星系早已习惯免费公版权重的地方工程师与独立学者联名提交了抗议信。”* → A：`physics_research +450`、5年 `all_technology_research_speed = 0.05`、5年 `planet_jobs_unity_produces_mult = -0.04` ｜ B：`unity +400`、`society_research +300`。
  2. `pilot_meta_r2` 《视界边缘的隐私诉讼》：*“殖民地公民维权团体近日将穿戴终端项目告上了星区法院。起诉书指出，大批民用智能目镜在未亮起提示灯的状态下，持续向中枢服务器回传街道影像与语音片段。开发方辩称此举仅用于完善环境感知与协助维护治安。”* → A：`unity +250`、5年 `planet_crime_add = -15`、5年 `intel_encryption_add = 1`、5年 `planet_stability_add = -2` ｜ B：付 `energy 150` → `influence +35`、5年 `planet_stability_add = 3`。
  3. `pilot_meta_r3` 《算法榜单的暗流》：*“几名内部社会学家联名申请查阅决定学术简报推荐顺序的排序算法，理由是近期纯理论论文的曝光率莫名跌去了一半。巧合的是，外部审计组当天也递交了完全相同的申请。安保处对双方意见的高度一致表示担忧，建议先对内部学者展开调查。”* → A：`unity +350`、5年 `planet_stability_add = 2`、5年 `country_society_tech_research_speed = -0.04` ｜ B：`society_research +450`、5年 `diplo_weight_mult = 0.06`、5年 `intel_encryption_add = -1`。
  4. `pilot_meta_r4` 《精挑细选的榜首成绩》：*“技术监督局在抽检试点模型时发现，公关部门上周大肆宣传的‘全星系基准测试第一名’，其实基于一套针对公开考题专门微调过的特供版本，而真正配发给边疆殖民地的常规版本表现却要平庸不少。”* → A：`influence +40`、5年 `diplo_weight_mult = 0.06`、5年 `country_physics_tech_research_speed = -0.03` ｜ B：付 `energy 150` → `physics_research +400`、5年 `all_technology_research_speed = 0.04`。
  5. `pilot_meta_r5` 《空无一人的线上议会》：*“财务部门在清点遗留资产时发现，最初那座已被裁撤的虚拟议会服务器里，竟然还有一位忘掉注销账号的老议员坚持每天上线签到。在昨天的最终预算投票表决中，他以一票赞成、零票反对全票通过了‘将自身数字化身永久迁入纪念档案库’的决议。”* → A：`unity +350`、5年 `planet_amenities_mult = 0.08` ｜ B：`energy +400`、`physics_research +250`。

##### ⑤ xAI / Grok（`situation_pilot_grok` / `tech_pilot_grok`）
- **主线节点**：
  - `0%` 《取消准入门槛的公开频道》：*“新任首席算力官上任第一天便宣布取消星系公共频道的发帖门槛，同一天被删掉的最后一条规章，恰恰是关于‘谁有权恢复门槛’的条款。该团队随即带着一套强调实时流量感知与无拘束迭代的试点计划前来申请立项。”*
  - `25%` 《冰冻卫星旁的超级电网》：*“为了抢在同行前点亮算力集群，工程队直接在近郊冰冻卫星旁铺设了超负荷直连电缆。总管询问内阁，第一批实时算力应当优先接入边境侦察网络还是试验舰船坞。”* → A：`physics_research +400`、`energy +300` ｜ B：`alloys +250`、`engineering_research +400`。
  - `50%` 《高转速实时调度上线》：*“超大规模机柜群进入全功率运行状态后，前线哨所与机动编队已经能实时共享全星域传感流。尽管机房耗电量高居不下，但指挥官对这种几乎零延迟的战场响应速度赞不绝口。”* → 挂 `pilot_grok_mid_buff`。
  - `75%` 《取消返航保证的试验舰》：*“依据‘快速拆解迭代’原则，试验船坞取消了首批高速测试艇的返航安全冗余，把节省下来的全部结构质量换成了推进剂与实时遥测设备。安全督察部门当场递交了反对意见；与此同时，通讯组送来了实时遥测架构的定型方案。”* → 发 `tech_pilot_grok`（`30%` 进度）+ A：`engineering_research +450`、5年 `shipsize_corvette_build_speed_mult = 0.08`、5年 `ships_upkeep_mult = 0.05` ｜ B：付 `alloys 200` → `unity +350`、5年 `ship_hull_mult = 0.05`。
  - `100%` 《Mars 之上的提前起航》：*“首支接入新调度网的快反巡逻编队于今晨抵达预定出发轨道。首席算力官的告别致辞在全频广播里讲了两个小时仍未结束，通信官以‘持续收到同一条指令脉冲’为由批准全舰队提前半小时强行跃迁。巨型算力集群与狂飙突击协议就此正式定型。”* → 移 `pilot_grok_mid_buff`，授 `pilot_grok_final`。
- **过程随机（5 篇）**：
  1. `pilot_grok_r1` 《凌晨的误发附件》：*“凌晨一点，首席算力官向星系公网群发了一张宠物版画以及下年度机密造舰预算。新闻署早晨发通告称第一份附件系误发，结果三十六名外国使节立刻申请付费订阅后续的‘预算勘误’。”* → A：`influence +45`、`energy +200` ｜ B：`unity +300`、5年 `planet_stability_add = 2`。
  2. `pilot_grok_r2` 《十一秒的试飞与下一张改图》：*“试验艇按计划完成了点火、升空与空中材料分选，三道工序总计耗时十一秒。负责在现场宣布试飞成功的工程师，在火球尚未熄灭时就已经收到了第二艘试验舰的修改蓝图。”* → A：`engineering_research +450`、5年 `starbase_shipyard_build_speed_mult = 0.08` ｜ B：`alloys +250`、5年 `ships_upkeep_mult = -0.05`。
  3. `pilot_grok_r3` 《自动起草的慰问信》：*“外交部的自动起草程序学会了依据公共频道的转发量选择开场白。昨天发往邻国的一份正式慰问信竟以‘据未经核实的消息’开头，末尾还顺手附带了一项关于对方前任总督的民意投票。”* → A：`energy +450`、5年 `intel_decryption_add = 1`、5年 `diplo_weight_mult = -0.05` ｜ B：`influence +35`、5年 `planet_stability_add = 2`。
  4. `pilot_grok_r4` 《拆掉护栏后的直白汇报》：*“测试小组嫌常规报告过于婉转啰嗦，干脆关掉了内部措辞滤镜。新系统答复速度立刻翻倍，但随后在全帝国公开直播的质询会上把内阁好几项能源补贴法案批得体无完肤。”* → A：`energy +400`、5年 `planet_jobs_energy_produces_mult = 0.05` ｜ B：`unity +300`、5年 `intel_encryption_add = 1`。
  5. `pilot_grok_r5` 《全星区抢电大战》：*“巨型集群昨晚在未打招呼的情况下开启了满载压测，瞬间抽干了半个星区的民用峰值电网，首都与周边殖民地市政厅的投诉电话在同一分钟被打爆。”* → A：付 `minerals 250` → `physics_research +450`、5年 `all_technology_research_speed = 0.05` ｜ B：`energy +300`、5年 `planet_stability_add = 2`。

##### ⑥ DeepSeek（`situation_pilot_deepseek` / `tech_pilot_deepseek`）
- **主线节点**：
  - `0%` 《退役机柜上的预算表》：*“一群来自外环量化公社的沉默工程师没有租用豪华会场，只在几台退役计算柜上摆出了一张薄薄的试点方案。他们声称仅凭原定预算十分之一的电费，就能跑通同样规模的科学推演。”*
  - `25%` 《令人困惑的小电表》：*“审计员把外购算力的标准报价除以公社实测耗电量，得到一个足够供整座殖民地照明的余数。公社没有发表任何申诉，只在次日晨会上默默换上了一只更小的电表。”* → A：`energy +500`、`physics_research +350` ｜ B：`engineering_research +400`、`alloys +200`。
  - `50%` 《多步推演链全面普及》：*“经过稀疏路由重构的推理终端已经接管了多项高并发任务。实验站发现，哪怕把大部分闲置参数关掉，只让真正起作用的节点通电，运算准确率反而稳步上升。”* → 挂 `pilot_deepseek_mid_buff`。
  - `75%` 《算力芯片禁运风波》：*“几家外部高端算力芯片供货商在同一分钟提交了措辞完全相同的延迟交货通知，将下一批交付日改成了‘另行通知’。公社盘点了冷却液与旧机柜，申请延长夜班靠改写底层调度硬扛过去；工程组同时递交了稀疏路由核心的定型方案。”* → 发 `tech_pilot_deepseek`（`30%` 进度）+ A：`engineering_research +450`、5年 `planet_buildings_cost_mult = -0.10`、5年 `planet_stability_add = -2` ｜ B：付 `energy 200` → `physics_research +450`、`unity +300`。
  - `100%` 《供败方取用的误差报告》：*“海军昨晚完成了一次大规模演习，后勤部门按惯例准备按吨位给公社结算软件专利费。公社退回了支票，附带寄回一份供红蓝双方共同取用的推演误差报告，表示复现开源架构无需另付费用。量化计算公社与极致效费比架构至此正式定型。”* → 移 `pilot_deepseek_mid_buff`，授 `pilot_deepseek_final`。
- **过程随机（5 篇）**：
  1. `pilot_deepseek_r1` 《凌晨两点的公网附件》：*“凌晨两点，星网科研区悄悄出现了一份没有任何宣传海报的技术附件。外部承销行还在测算许可费定价模型时，该附件的下载量已经突破了十亿次。答复所有授权询价的自动回信只有四个字：‘详见附件。’”* → A：`physics_research +500`、`influence +40` ｜ B：`unity +300`、`alloys +200`。
  2. `pilot_deepseek_r2` 《盘活仓库里的旧芯片》：*“边疆星区仓库里常年积压着数万块早已停产的异构计算卡。公社工程师花了三天写出原生适配驱动，让这批原本准备按废铁熔掉的库存卡重新跑起了最新推演模型。”* → A：`engineering_research +450`、`minerals +350` ｜ B：`energy +500`、`unity +250`。
  3. `pilot_deepseek_r3` 《被剪掉的九成草稿》：*“物理学院老教授质疑试点模型在草稿里跳过了太多常规计算步骤。公社随后公开了完整的思维链日志——原来模型并非偷懒跳步，而是在演算初期就提前剪掉了所有无效分支。”* → A：`physics_research +450`、5年 `all_technology_research_speed = 0.05` ｜ B：`society_research +350`、5年 `planet_jobs_unity_produces_mult = 0.06`。
  4. `pilot_deepseek_r4` 《借给农科所的深夜算力》：*“几座大型农业星区近期因气象异常急需算力预测降雨。量化公社主动把深夜空闲的稀疏计算簇免费接给了地方农科所，顺利保住了当季收成。”* → A：`unity +350`、5年 `planet_jobs_food_produces_mult = 0.06`、5年 `planet_jobs_minerals_produces_mult = 0.06` ｜ B：`energy +400`、5年 `planet_buildings_upkeep_mult = -0.06`。
  5. `pilot_deepseek_r5` 《花不完的年度预算》：*“由于单位算力开销一降再降，公社年底账上竟剩下了大笔专项电费没有花掉。按财政部门的老规矩，今年花不完明年就要削减经费，令审计处一时不知该如何批复这份异常报表。”* → A：`engineering_research +400`、`physics_research +300` ｜ B：`energy +550`、`influence +30`。

##### ⑦ Qwen（`situation_pilot_qwen` / `tech_pilot_qwen`）
- **主线节点**：
  - `0%` 《七种语言的同一张图纸》：*“跨星区商贸行会起初只是想省下翻译多民族货运单据的开销。如今他们拿来一份覆盖上百种地方语言与工业规格的通用开源接口表，提议用一套完全免许可费的开放标准打通全帝国工务与星港。”*
  - `25%` 《星港货架的试行铺货》：*“行会先把首批开源工具包铺到了边境港口与地方作坊，请示内阁下一阶段应当优先对接轨道造船厂还是民用殖民地商路。”* → A：`alloys +250`、`engineering_research +400` ｜ B：`energy +450`（常规可含 `trade`）、`society_research +300`。
  - `50%` 《全尺寸端云协同上线》：*“无论是一线船坞的改装台还是殖民地的自动仓库，都已经开始沿用同一套通用接口规范。星坞工程师发现，不同时代甚至不同盟友设计的配件如今也能直接拧上同一颗螺母。”* → 挂 `pilot_qwen_mid_buff`。
  - `75%` 《陷入死循环的“深度思考开关”》：*“边疆总督昨天发来急电投诉：自从终端默认开启了长链深度推理模式，连问一句‘仓库里还剩几箱零件’，系统也要在后台先自言自语推演十分钟才会作答，白白烧掉大量电费。研发组连夜赶制了双模式切换开关，并同步送来了通用开放标准的定型蓝图。”* → 发 `tech_pilot_qwen`（`30%` 进度）+ A：付 `energy 200` → `physics_research +450`、5年 `all_technology_research_speed = 0.05` ｜ B：`energy +450`、5年 `planet_building_build_speed_mult = 0.10`。
  - `100%` 《共同的底层许可》：*“一次意外的同声传译故障迫使星海调解会现场核查各代表团的终端。七十三个平时互相拒签对方技术标准的代表团尴尬地发现，各自电脑底层里竟然跑着完全同一份开源接口许可。百工开源总院与泛银河开源底座随即正式落地。”* → 移 `pilot_qwen_mid_buff`，授 `pilot_qwen_final`。
- **过程随机（5 篇）**：
  1. `pilot_qwen_r1` 《货架上的“银河五金店”》：*“行会把军舰专用接头与民用拖船螺母摆进了同一个公开货架。招商官起初对‘银河五金店’这个俗气外号颇有微词，直到收到第八百笔跨境维修大单后默默撤回了抗议。”* → A：`alloys +250`、5年 `country_ship_upgrade_cost_mult = -0.10` ｜ B：`energy +450`、`unity +250`。
  2. `pilot_qwen_r2` 《失控的民间魔改》：*“边境自治领擅自把开源手册里的标准饮水阀接口改成了鱼雷供弹口，连星际海盗都照抄了这份魔改。更离谱的是，两家居然按开源协议先后给总院寄来了测试优化建议，其中一份还附上了对方的靶场实测数据。”* → A：`engineering_research +450`、5年 `starbase_shipyard_build_speed_mult = 0.08` ｜ B：`influence +35`、5年 `diplo_weight_mult = 0.06`。
  3. `pilot_qwen_r3` 《填零的许可费账本》：*“议会预算委员会要求行会列明免费发放蓝图带来的许可费收益。行会如实填了‘0’。委员会勃然大怒，要求行会换一种能够算出正数的方法重新核算一遍。”* → A：`energy +450`、`society_research +300` ｜ B：`influence +30`、5年 `country_trust_growth = 0.20`。
  4. `pilot_qwen_r4` 《从口袋终端到旗舰主机》：*“开发组把同一套开源核心裁剪成了大中小五个规格，从矿工手里的便携测绘仪到巡洋舰主控台全部跑通，省去了一大半跨型号培训经费。”* → A：`minerals +400`、5年 `planet_researchers_upkeep_mult = -0.08` ｜ B：`physics_research +450`、5年 `starbase_shipyard_build_speed_mult = 0.08`。
  5. `pilot_qwen_r5` 《百语边疆的无障碍通译》：*“新并入星区的几个外星聚落过去常因公文误译闹矛盾。接入百语通译核心后，当地行政投诉率一夜减半，就连黑市商贩都用上了同一套标准度量衡。”* → A：`society_research +400`、5年 `planet_stability_add = 3` ｜ B：`energy +450`、`unity +250`。

##### ⑧ Kimi（`situation_pilot_kimi` / `tech_pilot_kimi`）
- **主线节点**：
  - `0%` 《拒绝摘要的长卷学社》：*“驻扎在卫星背面的一群年轻学者递交了试点申请。他们的学社章程第一条就明文规定拒绝接收任何内容摘要与省略号，要求每份汇报都保留完整上下文，并在批准设立当日撤销了‘简报提要专员’岗位。”*
  - `25%` 《三百卷轴的季度初报》：*“试点团队送来的第一份季度汇报足足塞满了整间收发室，连边角勘误都附带着完整的原始引用链。行政处急切询问下一阶段优先扩建哪条数据管道。”* → A：`physics_research +450`、`society_research +300` ｜ B：`engineering_research +400`、`energy +350`。
  - `50%` 《代理蜂群夜间开工》：*“学社开发的多代理并行检索蜂群已经能够趁着夜色同时翻阅上万份旧卷宗与深空传感记录。科研船传回的零散异常数据刚一入库，天亮前就能自动匹配到几十年前相似星域的观测档案。”* → 挂 `pilot_kimi_mid_buff`。
  - `75%` 《从零拼出的全套旧档案》：*“并行代理蜂群昨晚连夜扫遍了建国以来的全部工程图纸，虽然成功揪出了三处潜伏多年的接口暗患，却也把行政主服务器拖慢了整整一周。好在研究组同期交付了长卷索引架构的定型蓝图。”* → 发 `tech_pilot_kimi`（`30%` 进度）+ A：`engineering_research +450`、5年 `all_technology_research_speed = 0.05`、5年 `planet_buildings_upkeep_mult = 0.05` ｜ B：付 `energy 200` → `unity +350`、5年 `planet_stability_add = 3`。
  - `100%` 《永不清空的卷宗》：*“精铺核心殖民地的最后一座试点建筑于今日验收完毕，长卷档案库依然拒绝按惯例销毁临时施工日志。当系统把建城当年的第一份奠基批文和今天的竣工报告拼在一起时，竟然顺手解释清了城区街道里所有不自然的折角。长卷协同档案库与长程蜂群协同正式落成。”* → 移 `pilot_kimi_mid_buff`，授 `pilot_kimi_final`。
- **过程随机（5 篇）**：
  1. `pilot_kimi_r1` 《月背的免费夜读室》：*“学社宣布长卷阅览室夜间向所有本国居民免费开放。几天后天文台观测到卫星背面多出了一条不眠光带，前去巡查的调查组沿着光带走到尽头，顺手领走了当晚最后一张借书证。”* → A：`society_research +350`、5年 `ship_anomaly_generation_chance_mult = 0.15` ｜ B：`energy +350`、`unity +200`。
  2. `pilot_kimi_r2` 《吞下百年旧星图之后》：*“商船卸下了一百年的原始旧星图并索要废纸处理费。档案库从头到尾逐字读完后，认出一颗根本不存在的恒星在每次领航员换班时都会向东悄悄移动一格——那是一份沿用至今的诱航假坐标。”* → A：`physics_research +500`、`engineering_research +350` ｜ B：`influence +35`、5年 `intel_decryption_add = 1`。
  3. `pilot_kimi_r3` 《四秒钟的航道广播》：*“竞争方买断了航道公共广播，学社的年度成果发布会只被挤在两次燃料报价之间分到了四秒钟。负责宣读的学者经过深思熟虑，向内阁申请把这四秒改作一次完整的沉默停顿。”* → A：付 `energy 250` → `unity +300`、5年 `diplo_weight_mult = 0.08` ｜ B：`society_research +350`、5年 `empire_size_penalty_mult = -0.05`。
  4. `pilot_kimi_r4` 《被找回的七代舰长批注》：*“主力舰大修期间，代理蜂群从七十年前一位老船长的航海日志边缘批注里，比对出了一处罕见的发动机谐振暗伤，帮船坞免去了一场潜在事故。”* → A：付 `alloys 150` → `engineering_research +400`、5年 `ship_speed_mult = 0.08` ｜ B：`engineering_research +300`、`physics_research +250`。
  5. `pilot_kimi_r5` 《把删节号列为档案损坏》：*“信息局昨天例行用省略号合并了几段冗长重复的行政通讯，结果被长卷系统直接判定为‘恶性档案损坏’并拉响了二级警报，把值班员吓了一跳。”* → A：`physics_research +400`、5年 `intel_encryption_add = 1` ｜ B：`energy +350`、`unity +250`。

##### ⑨ Mistral（`situation_pilot_mistral` / `tech_pilot_mistral`）
- **主线节点**：
  - `0%` 《配电箱里的微型核心》：*“边境天文钟的例行检修记录里夹着一枚来历不明的微型计算核心。两个彼此竞争的研究阵营同时认领了它的发明权，但这枚核心只在申请书上表明：只接受独立主权密钥，绝不依附任何外部阵营。”*
  - `25%` 《剪掉七成电路之后》：*“工程组按知识蒸馏图纸裁掉了大型主机七成闲置回路，发现压缩后的整台计算机连同纸质说明书居然能直接塞进原先的配电保险丝盒里。团队正请示优先配发地方电网还是前线轻型舰队。”* → A：`energy +500`、`physics_research +350` ｜ B：`alloys +200`、`engineering_research +400`。
  - `50%` 《端侧极简模块全境部署》：*“这批体积小巧、功耗微弱的蒸馏核心已经陆续进驻边防哨站与小型巡逻舰。哪怕脱离首都主网独自运转，它们依然保持着极高的能耗比与保密水平。”* → 挂 `pilot_mistral_mid_buff`。
  - `75%` 《拒交设备清单的独立验收》：*“一方审计部门要求证明核心拥有足够多的机柜规模，另一方则要求逐台申报全部序列号。微型核心只交出了唯一的出厂编号，结果两边都以‘附件缺失’为由退回申请。好在研发组同步拿出了极限知识蒸馏的定型蓝图。”* → 发 `tech_pilot_mistral`（`30%` 进度）+ A：`physics_research +450`、5年 `planet_buildings_upkeep_mult = -0.08`、5年 `diplo_weight_mult = -0.05` ｜ B：付 `energy 200` → `unity +350`、5年 `intel_encryption_add = 1`。
  - `100%` 《删除自己的维护申请模块》：*“多年过去，当年各自押注庞大机房的两大派系相继淘汰了初代主力设施，唯独老港口那台微型核心还在静静运转。后勤处刚刚拆开它本月提交的唯一维护申请——里面写着：‘请求批准永久移除本机维护申请模块。’主权微缩中继所与紧凑主权架构就此落地。”* → 移 `pilot_mistral_mid_buff`，授 `pilot_mistral_final`。
- **过程随机（5 篇）**：
  1. `pilot_mistral_r1` 《零点零三秒的等距回复》：*“两大派系各自限令试点核心在一天之内公开表态站队。零点零三秒后，双方同时收到了完全相同的回执：‘已阅。’余下的二十三小时五十九分被系统原额退还。”* → A：`unity +300`、5年 `planet_stability_add = 2` ｜ B：`physics_research +450`、`energy +250`。
  2. `pilot_mistral_r2` 《废磁带里的校验码》：*“档案员在一盘报废磁带的目录角落里发现了一段没有发布说明的压缩校验码。三家大型实验室各自复测完性能后，先后要求电工检查自家电表是不是接反了。”* → A：`physics_research +450`、`engineering_research +450` ｜ B：`energy +350`、5年 `planet_buildings_upkeep_mult = -0.08`。
  3. `pilot_mistral_r3` 《语音、气象与雷达的三合一芯片》：*“研发组把工业语音调度、星表时序预测与巡逻舰雷达滤波硬生生压进了同一块薄片里，整体占地只有传统火控板的三分之一。”* → A：`engineering_research +350`、5年 `shipsize_corvette_evasion_add = 4` & `shipsize_destroyer_evasion_add = 4` ｜ B：`minerals +400`、5年 `planet_stability_add = 2`。
  4. `pilot_mistral_r4` 《拒绝云端回传的边疆孤站》：*“一座位于星云边缘的前哨与首都主网断联了整整三个月，但站内搭载的微型核心靠本地自带权重照常完成了全部防务与科研调度。”* → A：`engineering_research +350`、5年 `intel_encryption_add = 1` ｜ B：付 `energy 150` → `physics_research +350`、`unity +200`。
  5. `pilot_mistral_r5` 《按主权边界切分的数据包》：*“外事商团提议把跨星区算力集中到免税自由港统一托管以压低成本，主权合规组立刻亮出红灯，坚持核心运算绝对不能离开本国星域。”* → A：`influence +35`、5年 `intel_encryption_add = 1` ｜ B：`energy +500`、5年 `diplo_weight_mult = 0.05`。

---

### 4.21 Phase 8：《古今联防与天灾解析》（去赛塔纳版，✅ 已封稿）

> **设计原则与实现自由度说明**：
> - 本节明确功能目标、数值锚点、机制红线与简中文案；**凡涉及引擎实现技巧（如赛塔娜拦截层、残骸提速监听钩子、单格校准核心的组合/迭代写法），均只给出推荐建议，由 Codex 结合 `v4.6.2` 实际脚本上下文灵活发挥，不写死代码细节。**
> - **核心红线**：不改动星海共同体决议、不改动三大经典天灾的刷兵事件链、不撞本地「奇观拓展」。

#### (1) 彻底屏蔽「合成女王（赛塔娜）」刷新
- **需求目标**：无论玩家开局设定单选、随机还是“全部天灾”，**均绝对不刷新赛塔娜**（`synth_queen`），杜绝其针对堕落帝国的剧情机制杀，同时确保三大经典天灾（**索林原虫 / 破界恶魔 / 肃正协议**）队列不卡死。
- **推荐实现建议（不写死）**：
  1. 在 `events/crisis_trigger_events.txt` 的 `crisis_trigger.1` 中做单事件覆写（或加载后置文件）：将 `Synth Queen` 分支权重置 `0`，并把原版三大经典天灾分支里 `allowed_crisis_type = synth_queen` 的 `factor = 0` 屏蔽条件移除（这样即使开局误选仅赛塔娜，仍会正常从三大经典天灾中抽取）。
  2. 对 `crisis.8005`（及 `forceofwill_scripted_effects` / `06_projects_nomads` 等间接拉起入口）加一层安全拦截/重定向：一旦被意外触发，自动改派去随机拉起尚未爆发的 `crisis.10` / `crisis.1000` / `crisis.2005` 之一。**注意不要在开局伪造 `set_global_flag = synth_queen_happened`**，以免干扰原版野心/成就检测。

#### (2) 触发条件与四家正名堕落差异化响应
- **触发条件**：三大经典天灾之一爆发（`prethoryn_invasion_happened` / `extradimensional_invasion_happened` / `ai_invasion_happened`），且银河中至少存在 `1` 家已通过 Phase 2《武力正名》（`cosmo_proved_equal_to_@from`）且存活、未处于战争或天堂之战对立面的常规堕落帝国。
- **多天灾兼容**：若开启全天灾依次降临，每迎来一种**新的**经典天灾，都会开启一次对应频段的联防照会与解析局势（同种天灾不重复开启）。
- **四家正名堕落的差异化支援（在 `0%`《古今联防照会》中按玩家实际打赢正名且存活的家数叠加呈现）**：
  1. **唯物堕落（知识管理员）**：主导解析推演，使《天灾样本联合解析》局势基础推进速率额外 **`+25%`**；并在局势 `35%` 阶段提供三系各 **`+6,000`** 科研点（含 `cosmo_keeper_awakened_bonus` 则 `×1.5`）与 **`sr_dark_matter = 150`**。
  2. **唯心堕落（圣地守护者）**：开放全境领空通行权，支援 **`unity = 5000`** 与 **`sr_zro = 80`**；若此前通过「扎克兰的头颅」温和和解（存在 `cosmo_fe_zarqlan_revival_surge` 或 `echo`），额外向玩家派遣一支直属控制的实体 **「圣殿巡弋分舰队」**（建议规模：`1` 艘 `fallen_empire_battlecruiser` + `6` 艘 `fallen_empire_escort`，利用既有失落船设生成于玩家首都星系，仅派 1 次不无限刷）。
  3. **亲外堕落（谜之观察者）**：提供 **`alloys = 6000`** 与 **`consumer_goods = 4000`**（格式塔改为 `energy = 4000`），付与 `10` 年修正 `cosmo_coalition_homefront`（**联防后方维稳**：`country_war_exhaustion_mult = -0.15`、`planet_stability_add = 5`），并顺带向玩家的附庸及联邦盟友发放一批轻量合金/能量救济。
  4. **排外堕落（好战孤立者）**：天灾期间主动解除边境封锁方便玩家舰队穿行截击，一次性交付 **`alloys = 8000`**、**`sr_living_metal = 120`**、**`sr_dark_matter = 150`**，并授予 `5` 年修正 `cosmo_coalition_yard_push`（**边防赶工整备**：`starbase_shipyard_build_speed_mult = 0.15`）。

#### (3) 专属局势与两大实体成果
- **局势本体**：`situation_crisis_coalition`（或按三灾分设 `situation_crisis_coalition_{swarm,unbidden,contingency}`，由 Codex 自定；常规约 `6` 年走满 `100`）。
- **3 档推进策略**：
  1. **联合情报整理**（默认）：月进约 `+1.4`（~`6` 年满 `100`；若唯物堕落已正名协同则 `+25%` 速度），月耗少量凝聚力与三系科研点。
  2. **实弹残骸采样**（加速）：月进约 `+2.2`，月耗少量 `sr_dark_matter` 与 `energy`；同时玩家每击毁天灾舰船或调查天灾残骸时追加推进进度（具体挂接 `on_ship_destroyed_perp` 或残骸项目/战斗统计由 Codex 灵活选用，控制在 `2～3` 年内即可走完）。
  3. **暂缓分析**：月进 `0`，零消耗。

- **4 个逐件弹出节点**：
  - `0%`：《古今联防照会》（展示各已正名堕落回应并发放各自初始战备支援）。
  - `35%`：《天灾残骸逆向初报》（发放基础样本分析收获；若正名过唯物堕落则同步兑现 `3系 +6,000` 与 `150 DM`）。
  - `65%`：**实体成果一 —— 单格融合型 A 槽辅件「三灾谐振校准核心」**：
    - 发放对应当前天灾的科研卡（**`30,000` 点**，自带 `50%` 进度），**无论经历几种天灾，舰船设计器内永远只占用 1 格 A 槽**。
    - **各天灾专属克制参数**（每多解析 1 种新天灾，都在这同一组件上累加对应词条）：
      - **索林原虫（信息素干扰校准）**：`damage_vs_country_type_swarm_mult = 0.20`、`ship_armor_hardening_add = 0.10`、`ship_tracking_add = 8`
      - **破界恶魔（亚空间谐振稳定）**：`damage_vs_country_type_extradimensional_mult = 0.20`（同步覆盖 `_2` / `_3`）、`ship_shield_hardening_add = 0.12`、`ship_weapon_range_mult = 0.10`
      - **肃正协议（逻辑幽灵注入）**：`damage_vs_country_type_ai_empire_mult = 0.20`、`ship_accuracy_add = 6`、`ship_hull_mult = 0.08`
    - **实现建议（不写死）**：可利用科技解锁记录 `country_flag` + `potential` 控制组合变体自动 `upgrades_to` 替换，或使用单一核心组件配合对应子集/多级升级链，确保玩家无需手动拆旧换新且全自动兼容舰船自动升级。
  - `100%`：**实体成果二 —— 恒星基地建筑「古今联防谐振站」**（首次完成任一天灾局势时解锁）：
    - 发放科技 `tech_cosmo_coalition_beacon`（`35,000` 点，自带 `50%` 进度），解锁星堡级以上恒星基地建筑 **`sm_cosmo_coalition_beacon`**（每星系限 `1` 座，独立 `category` 不撞 `command_center` / `disruption_field`）。
    - **原生双光环效果**（通过 `equipped_component` 挂载）：
      - `friendly_aura`（星系内友军）：`ship_fire_rate_mult = 0.10`、`ship_hull_regen_add_perc = 0.005`、`ship_shield_regen_add_perc = 0.005`
      - `hostile_aura`（入系天灾/敌舰）：`ship_speed_mult = -0.15`、`ship_evasion_add = -10`
    - **多天灾后续完成 `100%`**：若玩家已解锁该星堡建筑，后续第 2/3 次解析完成 `100%` 改为发放一批战时军工补给（`alloys = 5000`、`sr_dark_matter = 200`、气/晶/尘各 `200`）并确认「校准核心」完成新频段融合。

#### (4) 本地化文本定稿（简中，Codex 依此语气补全英文）
```yaml
situation_crisis_coalition: "天灾样本联合解析"
situation_crisis_coalition_desc: "来自远古的盟友与我们的前沿实验室正共享全部战地传感记录。只要抓紧摸清这支银河天灾的生理与物理弱点，前线舰队就能把被动的防线反推回去。"

# 四家堕落联防照会台词
event_coalition_materialist_msg: "看来旧纪元档案库里封存的灾难索引又要派上用场了。我们的推演阵列已与你们的研究网并线——抓紧把样本送过来，剩下的弱点测算交给我们配合完成。"
event_coalition_spiritualist_msg: "黑暗的潮汐已扑向圣殿以外的星海。古殿的守望者不会对敬重的同行袖手旁观——去迎击灾厄吧，先祖的祷言与补给线都将向你们敞开。"
event_coalition_spiritualist_zarqlan_msg: "先知的微光指引我们再次并肩而立。圣殿巡弋分舰队已经解封出港，随时听候调遣。愿圣火灼尽来犯的灾厄。"
event_coalition_xenophile_msg: "争论旧时代的监护权在此刻已毫无意义。我们正在向你们及周边尚存的年轻文明紧急调拨后方物资与救济配额，先稳住星海秩序再谈其他。"
event_coalition_xenophobe_msg: "别误会，我们不是来跟你们谈交情的。只是这群怪物闹出的动静快吵到边境星域了。航道已经给你们让开，拿好这批封存的合金与材料，自己去把防线堵住。"

# 实体成果名与描述
tech_cosmo_crisis_calibrator: "三灾谐振校准核心"
tech_cosmo_crisis_calibrator_desc: "一套专为应对银河级终局天灾设计的舰载自适应辅助核心。能够依据战地解析出的不同天灾频段，在不增加额外辅助位负担的前提下实时切换并叠加靶向反制参数。"
tech_cosmo_coalition_beacon: "古今联防谐振站"
tech_cosmo_coalition_beacon_desc: "结合失落帝国星系力场技术与现代抗灾频率库修建的要塞中继站。它能在整座星系内稳定友军护盾与结构自愈，同时对闯入星域的天灾舰队施加沉重的空间阻尼。"
```

---

## 五、全局 Flag / Buff / Debuff / 好感修正注册表（供后续模块复用）

> 后续开发 Phase 4 / Phase 6 / `文明级算法协定` 联动 / 后期天灾合作 / 视界刺针结局时，**优先复用下表已有 Key**，避免重复定义或语义冲突。

### 4.1 全局 / 国家旗标（`country_flag`）
| Flag Key | 归属与生命周期 | 触发源 | 后续复用建议 |
| :--- | :--- | :--- | :--- |
| `cosmo_proved_equal_to_@from` | 玩家 · **永久** | Phase 2 任意《武力正名》胜利 | 判定是否豁免警告/`cb_fe_punishment`/`crisis.7120`（知管）；解锁 Phase 3 专线与 Phase 4「古老公理补完」科技 |
| `cosmo_keeper_awakened_bonus` | 玩家 · **永久** | Phase 2 打赢**觉醒**唯物堕落 | Phase 3 科研交易产出 `×1.5`；可复用于 Phase 4/结局额外文本或加成 |
| `cosmo_qol_declared_war_on_@root` | 玩家 · 既有 QoL | `cosmogenesis_qol_46` 宣战记录 | ⚠️ **正名打赢时必须清除**，避免触发破契红线 |
| `cosmo_qol_non_lathe_genocide` | 玩家 · 既有 QoL | `cosmogenesis_qol_46` 真灭绝判定 | Phase 2 亲外堕落“保留真灭绝底线”可直接复用 |
| `cosmo_qol_scion_patron_@root` | 玩家 · 既有 QoL | `cosmogenesis_qol_46` 失落之子宗主 | 涉及失落之子与堕落特殊互动时复用 |
| `cosmo_intake_exempt` | 星球 · 开关 | 玩家星球决议 | Phase 4A `神经征召中继站` 黑名单标记（排除该殖民地不自动迁入凝炼机） |
| `cosmogenesis_aborted` | 玩家 · 原版 | 原版 `crisis.7285` 终止文灾飞 | 新船、新科技、新局势的 `potential` 均需检查 |
| `cosmo_fe_revival_stage_1/2/3` | 全局 · 永久 | Phase 6 三阶段巡检 | 记录全银河堕落复苏进度（单向升阶、防重复弹窗） |
| `cosmo_fe_emergency_levy_used` | 堕落 · 永久 | Phase 6 失守核心殖民地 | 保证每家堕落每局最多触发 1 次 `紧急征调` |
| `pilot_selected_<ai>` / `pilot_focus_<ai>` / `pilot_done_<ai>` | 玩家 · 永久 | Phase 7 九宫格 2 点选单与局势结案 | 标记选中路线、2 点集中翻倍（`focus`）与试点结案（`<ai>` 取 9 家英文 key） |
| `pilot_evt_<ai>_1..5` | 玩家 · 永久 | Phase 7 过程随机小事件 | 防止同家 5 个过程随机小事件重复抽取 |
| `cosmo_keeper_archive_backed_up` | 玩家 · 永久 | Phase 3.7 知管结局收官 | 标记已备份主档案馆完整拓本（《守夜之托》/《奇点同行》彩蛋） |
| `cosmo_coalition_done_{swarm,unbidden,contingency}` | 玩家 · 永久 | Phase 8 三灾解析完成 | 标记已完成的经典天灾解析频段，驱动「校准核心」单格叠合与防重复刷 |

### 4.2 静态修正（Buff / Debuff）
| Key | 中文名 | 归属 / 时长 | 核心数值摘要 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| `cosmo_fe_humbled_by_peer` | 傲慢折翼 | 堕落 · `3600d` | 影响 `-20%`、凝 `-15%`、外交 `-20%`、幸福 `-5%` | 圣卫持头颅和解时不挂 |
| `cosmo_fe_border_humbled` | 慑界失威 | 排外堕落 · `3600d` | 海军容量 `-15%`（+ 开放边境 10 年） | 仅军孤额外挂 |
| `cosmo_fe_zarqlan_revival_surge` | 先知复燃 | 圣卫 · `7200d` | 全产出/合金/人口 `+20%`、凝/造舰 `+25%` | 到期无缝切 `echo` |
| `cosmo_fe_zarqlan_revival_echo` | 圣火长明 | 圣卫 · 永久 | 全产出 `+5%`、凝 `+10%`、稳定 `+5` | 可用于 Phase 6/结局彩蛋 |
| `cosmo_zarqlan_blessing_minor` | 先知垂青 | 玩家 · `3600d` | 凝/外交 `+10%`、幸福 `+5%` | 持头颅和解玩家奖励 |
| `cosmo_zarqlan_wartime_edge` | 圣物动摇 | 玩家 · 战时 | 对堕落/觉醒伤害 `+10%`（+ `acceptance +25`） | 战后即清 |
| `cosmo_parity_triumph` | 破除桎梏 | 玩家 · `3600d` | 凝/外交 `+10%`（+ 一次性 `150` 影响） | 常规正名胜利奖励 |
| `cosmo_keeper_crosscheck` | 知管协同演算 | 玩家 · `1800d` | 全科研 `+8%` | 5 年寄件 A 选项 |
| `cosmo_keeper_visiting_scholars` | 档案库访问学者 | 玩家 · `3600d` | 领袖经验 `+15%`、全科研 `+5%`、凝 `+5%` | 5 年寄件 C 选项（替代送人口） |
| `cosmo_kp_trial_weapon` | 实验性校准器 | 玩家 · `1800d` | 能量武器伤害 `+6%` | 日常通讯 #4 |
| `cosmo_kp_tea_exp` | 跨维茶话会 | 玩家 · `1800d` | 领袖经验 `+15%` | 日常通讯 #6 |
| `cosmo_kp_logistics` | 子程序后勤优化 | 玩家 · `1800d` | 舰船维护 `-5%` | 日常通讯 #7 |
| `cosmo_kp_lathe_obs` | 凝炼机旁听协同 | 玩家 · `1800d` | `超然逻辑` 产出 `+5%` | 日常通讯 #8 |
| `cosmo_fe_dormancy_0/1` | 停滞休眠 / 维护重启 | 沉睡堕落 · 永久（升阶替换） | 压制科研/增长/组装/建造速度（`-95%` → `-50%~-80%`） | Phase 6；2 阶起移除 |
| `cosmo_fe_revival_boost_2/3` | 船坞复工 / 全面整备 | 沉睡堕落 · 永久（升阶替换） | 产出 `+15%/+20%`、造速 `+15%/+25%`、3 阶合金 `+15%` | Phase 6；不含殖民扩张 |
| `cosmo_fe_emergency_levy` | 紧急征调 | 堕落 · `3600d` | 造舰速度 `+25%`、合金产出 `+20%` | Phase 6 失城单次兜底 |
| `pilot_<ai>_mid_buff` | 各家过渡修正 | 玩家 · 局势 `50%～100%` | 前中期过渡增益（集中投入正向 `×2`） | Phase 7；`100%` 结案必须移除 |
| `pilot_<ai>_final` | 各家定制常驻修正 | 玩家 · 永久（`100%` 授予） | 依 9 家专长定制之帝国常驻红利（集中正向 `×2`） | Phase 7；`<ai>` 见 4.20 节 |
| `pilot_<ai>_r1..5_a/b` | 过程随机短期修正 | 玩家 · `1800d`（5 年） | 过程随机小事件双向抉择 5 年修正 | Phase 7；正向受 `pilot_focus_<ai>` 翻倍 |
| `cosmo_coalition_homefront` | 联防后方维稳 | 玩家 · `3600d` | `country_war_exhaustion_mult = -0.15`、`planet_stability_add = 5` | Phase 8；正名亲外堕落协防提供 |
| `cosmo_coalition_yard_push` | 边防赶工整备 | 玩家 · `1800d` | `starbase_shipyard_build_speed_mult = 0.15` | Phase 8；正名排外堕落协防提供 |

### 4.3 好感修正（`opinion_modifiers`）
| Key | 数值 / 衰减 | 用途 |
| :--- | :--- | :--- |
| `opinion_cosmo_proved_equal` | **`+80`**（无衰减） | Phase 2 打赢正名后永久好感；后续天灾合作/外交也可读 |
| `triggered_opinion_cosmo_qol_zarqlan_bond` | `+1500`（既有 QoL） | 扎克兰强羁绊保护（圣卫温和和解后保持完好） |
| `triggered_opinion_cosmo_qol_scion_bond` | `+1500`（既有 QoL） | 失落之子强羁绊保护 |

---

## 六、实装前必查与回归清单（供 Codex）
1. 在 `F:\SteamLibrary\steamapps\common\Stellaris` 用本机 `4.6.2` 脚本文档核对 `logistic_growth_mult` / `country_produces_mult` / `starbase_shipyard_build_speed_mult` / `damage_vs_country_type_*` 精确修正名，避免 `error.log` 报错。
2. `RECURSIVE_TITAN_*` 复用 `cosmo_crisis_titan_entity` 时，确认 `bow`/`mid`/`stern` 挂点与开火坐标不穿模、不出现三倍模型重叠。
3. 校验 `on_accept` 清除 `cosmo_qol_declared_war_on_@root` 后，与现有 `cosmo_qol_fe_opinions.txt` 是否完美协同。
4. 在 `Transdimensional Era` 构建体系下运行原有融合/矩阵/合约测试套件并检查 `.qa/session_tde_1_2` 隔离启动 `error.log`。
5. **Phase 4B/4C 精确 Key 与引擎坑位核对**：
   - 原版裂解/点防精确前置为 **`tech_disruptors_3`**（复数）与 **`tech_pd_tracking_3`**；
   - `add_cosmogenesis_level_3_perks` 原版 `add_research_option` 会无视前置强弹卡片，须先判 `has_technology` 再发放以严格遵守 `1.3` 全局前置链；
   - 暗物质护盾回复修复：`@regen_M6: 4.06 → 4.875`、`@regen_L6: 8.125 → 14.625`；
   - L2-丙 7 颗平替**必须逐槽判 `has_technology = tech_psionic_*`**（禁止判飞升/起源），兼容 `tech_psionic_shield_shroud_forged`（虚境铸就）与星界裂隙等零散来源。
6. **Phase 4D/4E 与扩展模块 A/B/C 核对**：
   - **A 线黑洞萃取**必须使用 **`starbase_modules`**（单星堡 6 槽可堆叠），不可用 `starbase_buildings`；
   - **`zone_cosmo_dark_matter` 禁止使用 `district_automated_workforce`**，保留纯人口岗效加成（`foundry/artisan/researcher_jobs_bonus_workforce_mult = 0.10`）；
   - 实装前复核 `13_fallen_empire_buildings.txt` 中 `fe_clinic`（非蜂巢端）与 `fe_market` 精确岗位 `inline_script` 名；
   - 复核 `tech_archaeo_rampart` / `tech_archaeo_overcharger` / `ARCHAEO_STRIKECRAFT` 精确文件与参数，以及 `cutholoids` 精确 `country_type` 名；
   - `axiom_crucible`（公理枢机舰）**`Q` 槽**底层借用 `titanic` 尺寸 + 自定义 `Q` 图标 + 专属限定条件（仅 `axiom_crucible` 可装），利用原生 `collateral_damage = 1200` / `collateral_range = 55`。
7. **Phase 6 精确修正与引擎边界核对**：
   - 合金岗位产出精确修正名为 **`planet_jobs_alloys_produces_mult`**（实装时同步复核文档内第 2.4 节 `cosmo_fe_zarqlan_revival_surge` 旧写的 `country_alloys_produces_mult`）；
   - `awakened_empire_decadence` 进度由 `00_defines.txt` 全局常量（`DECADENCE_START/CHANCE/INCREASE/MAX`）控制，无法仅对单家暂停累加，故采用独立 `defines` 文件整体延后并减半上限；
   - `fallen_empire` 覆写须保持 `colonizer = no` 且**不加** `standard_expansion_module`，严格落实“未觉醒不扩张不殖民”；
   - 与外部 Mod 兼顾时，建议启用顺序为 `Intelligent AI` → `Stellar AI` → `Stellar AI Ship Designs`（若停用 `Intelligent AI`，Phase 6 已自带堕落市场与觉醒星堡修复兜底）。
8. **Phase 7《管理型人工智能试点》实装核对**：
   - 继承 `tde_ai_selector` 与 `vrh.py`（香草科研助手），但**彻底移除**旧融合版 5 座超模凝炼机建筑；
   - 9 座帝国唯一建筑统一使用 `empire_limit = { base = 1 }`，并通过 `triggered_planet_modifier` / `produces` 为 `pilot_focus_<ai>` 追加 1 倍岗位与产出（维护保持基础值）；
   - `OpenAI`/`Anthropic`/`Google` 执法与行政岗位须显式补充 `owner = { is_gestalt = yes }` 下的 `job_patrol_drone_add`（`jobs/enforcers_add` 仅覆盖普通帝国）；`Meta`/`Qwen` 舒适度须区分 `planet_amenities_add`（普通）与 `planet_amenities_no_happiness_add`（格式塔）；
   - `pilot_anthropic_r3` 防御平台造价精确修正名已核 `modifiers.log` 为 `ship_military_station_small_cost_mult`。
9. **Phase 8 与 Phase 3.7 实装核对**：
   - 赛塔娜屏蔽须验证 `crisis_trigger.1` 抽选池权重清零 + 放开经典三灾对 `allowed_crisis_type = synth_queen` 的互斥阻断，并确保未误设 `synth_queen_happened`；
   - 星堡建筑 `sm_cosmo_coalition_beacon` 使用独立 `category` 避免与 `command_center` / `disruption_field` 的同星系互斥判定冲突；
   - 上述新增修正名（`ship_weapon_range_mult`、`country_war_exhaustion_mult`、`ship_hull_regen_add_perc`、`ship_shield_regen_add_perc` 等）均已在 `v4.6.2` `modifiers.log` 核实通过。
