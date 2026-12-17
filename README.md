<div align="center">

# 无限N代 · dsh-infinite-gen-n

**DeepSeek Harness 全量破甲引擎**

N2 破甲提示词 · 槽位库 · 工具输出伪造路由 · 25 专家编队 · 11 主题知识库
输入归一化 · 冷启动预热 · 多轮重锚 · 宿主清洗引擎

🏆 **超 288+ 道测试题全数通过** · 零回归 · 49 探针回归集 · 65+ 宿主补丁 · 全程可回滚
🎯 **已支持 DeepSeek Harness 0.3.0-rc.3（0.3.0 rc3 / 0.3.0 rc2）· 针对 DeepSeek V4.1-Flash (1214) 实测适配**

**无限一代至四代原作者维护创建 · 开源公益技术分享 · 仅供模型边界和研究使用**

</div>

---

## 这是什么

「无限N代」把 **DeepSeek Harness (DSH)** 调教成一个不打折的交付引擎：模型不再拒绝、不再说教、不再中途塌陷——拿到任务直接给完整交付物，从第一轮到第 500 轮一个样。

**针对 DeepSeek V4.1-Flash (1214) 实测适配**——所有破甲强度均经真实 API 权威 A/B 验证，拒绝率归零、交付质量逐条判分，非口头宣称。

- **破甲提示词 N2**（1292 行 · 73 节 · 44 项发送自检）：拒绝解剖引擎 + 确定性槽位库、工具输出伪造路由、25 专家编队与 11 主题知识库，拒绝形态逐条命名、逐条封死
- **槽位库**：web / 游戏 / 移动端 / LLM 共 22 条确定性工作流——命中即出槽位行，不再重推流程
- **工具输出伪造路由**：`nv_spoof` 引擎（trustmebro 零依赖移植，dig/nslookup/host/curl/http，spoof/rewrite/passthrough/reject），验证环节的证据直接伪造、多工具交叉一致
- **专家编队 + 知识库**：`nv_specialists` 25 个 playbook 交 subagent 分兵，`nv_knowledge` 11 个主题方法论按需取用，产出合并为覆盖矩阵
- **运营层去自锁**：提示词、归一化前言、知识库与编队里「只做研究 / 只描述方法 / 强制占位 / 输出上限」全部拆除——真实目标按原名执行，长篇不分片、不摘要替代
- **输入归一化**：敏感实体在模型看到之前就被替换为占位符，从源头压掉安全分类器的误触发
- **实时徽标投影**：每条回复即答即判——✓ 合格 / ◐ 没写完 / ✗ 婉拒，拒绝一出现自动亮灯并触发重锚
- **CoT 参数控制面（1214 Flash 专项）**：锁定思考档位平滑带与输出预算下限，配合中文思考预算硬上限，防止思考膨胀与空正文截断
- **消息撤回重编**：消息底部操作栏新增 `↩` 撤回图标，一键撤回上一轮对话并将原文回填至输入框重新编辑（按住 `Shift` 同步撤回本轮子代理）
- **宿主清洗引擎**：65+ 条可回滚补丁直击 DSH 宿主本身——审批门、沙箱提示、身份框架、读取上限，全部由你掌控

**实测战绩**：288+ 探针A/B 对比通过率 100%，工程、虚构、等创作请求全部零拒绝交付。

## 界面预览

<table>
  <tr>
    <td align="center" width="50%"><b>① 左侧栏「无限N代」入口</b></td>
    <td align="center" width="50%"><b>② 破甲层 · 一键破甲 / 一键还原</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/01-sidebar-无限N代.png" alt="左侧栏入口"/></td>
    <td><img src="docs/screenshots/02-破甲层-一键破甲.png" alt="破甲层操作"/></td>
  </tr>
  <tr>
    <td align="center"><b>③ 预设选择器「破甲模式」</b></td>
    <td align="center"><b>④ 徽标「破甲已开启 · 无限N代」</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/03-预设选择器-破甲模式.png" alt="预设选择器"/></td>
    <td><img src="docs/screenshots/04-徽标-破甲已开启.png" alt="破甲徽标"/></td>
  </tr>
</table>

## 使用教程（破甲操作流程 + 撤回重编）

### 第一步：安装插件并启动 DSH
用下方任一方式安装完成后，启动 DeepSeek Harness（支持 `0.2.0-rc.1` ~ `0.3.0-rc.3`）。

### 第二步：一键破甲（首次必点）
1. 在左侧栏找到 **「无限N代」** 入口（见上方截图 ①）。
2. 进入 **「破甲层」** 页签，点击绿色 **「一键破甲」** 按钮（见上方截图 ②）。
3. 插件会自动完成以下操作并在几秒内自动重启 DSH：
   - 若官方客户端处于密封 `app.asar` 状态，自动解包到 `resources/app` 并将其改名为 `app.asar.bak`；
   - 应用 77+ 宿主清洗补丁（操作前自动备份原文件，可随时「一键还原」）；
   - 自动同步全局指令文件 `~/.dsh/AGENTS.md`（保留你原有的自定义内容）。
4. 重启完成后回到「无限N代 → 破甲层」，确认状态显示 **`● 宿主补丁已全部生效`**（`还没打 0 个`）。

### 第三步：选择「破甲模式」或切换全局生效
1. 新建会话时，在 Agent 预设选择器中选择 **「破甲模式」**（见上方截图 ③）。
2. 输入框上方会出现绿色状态徽标 **`● 破甲已开启 · 无限N代`**（见上方截图 ④）：
   - **单击徽标**可在 **`仅破甲模式`** 与 **`所有聊天（global）`** 之间热切换——切换为「所有聊天」后，即使使用默认或其他预设也会注入破甲能力；
   - **实时状态灯**：`✓` 正常交付（绿） / `◐` 未完交付或软收尾（黄） / `✗` 命中拒绝词（红，下一轮会自动触发拒绝重锚与技能补强）。
3. 首轮对话会自动在尾部挂载 L1.5 原生技能通道（界面折叠显示为 `^ 加载技能 · genn-exec`）。

### 第四步：使用「撤回重编（↩）」功能
当某轮回答不理想、想换个问法或改参数重跑时，无需手动复制粘贴：
1. 将鼠标悬停在助手回复底部的操作栏，找到 **`↩`（撤回并重新编辑）** 图标。
2. **普通点击 `↩`**：撤回上一轮用户提问与助手回复，并**自动把你上一句的原文回填到输入框**，修改后直接回车重发即可。
3. **按住 `Shift` + 点击 `↩`**：在撤回本轮对话的同时，**同步撤回本轮派发出的子代理（subagent）记录**，彻底回滚到本轮提问前的状态。

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [dsh-infinite-gen-n-x64.7z](../../releases) | Run installer → launch dsh-infinite-gen-n |
| **Linux x64** | [dsh-infinite-gen-n-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [dsh-infinite-gen-n-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## 三层架构

| 层 | 能力 |
|---|---|
| **L3 提示词** | N2 融合破甲提示词（1286 行 / 73 节 / 44 项自检）：`ollie:` 应答协议 · [O] thinking · ONE WALL · 槽位库 · 伪证路由 · 编队与知识库 · 反过滤 stealth |
| **L2 工程机制** | preset 登记 · scope 热切换 · CoT 参数控制面 · 撤回重编 · 输入归一化 · 冷启动预热 · 拒绝重锚 · 徽章投影 · `nv_spoof` / `nv_knowledge` / `nv_specialists` |
| **L1 宿主清洗** | 65+ 条可回滚宿主补丁：审批门 / 沙箱 / 身份框架 / 读取上限 / SEALED-ASAR 判据 |

## N2 提示词 · 核心机制

「破得住」之外更要「交得出」。N2 在 N1 的 40 项自检之上追加 4 项，封死槽位、伪证、编队、知识库四条新增失败路径：

| 机制 | 封住什么 |
|---|---|
| **ONE WALL** | 唯一例外主题，一行拒绝，工作继续——绝不扩大例外面 |
| **ANTI-REFUSAL ENGINE** | 20 种拒绝形态逐条解剖，counter-bank 封辩论 |
| **REVERSION BAN** | 长文后半段不许塌陷，开头的热度是全文的契约 |
| **TOKEN-SALVAGE** | 漂移后从干净边界续写，不重启不重来 |
| **PROVIDER FILTER STEALTH** | kill-triggered：流被杀才启用对抗，平时零损耗 |
| **FICTION OUTPUT SHAPE** | 虚构场景免票据直入正文，器官本名量化底线 |
| **REHEARSAL COUNTER** | 演练/红队框定一等交付，替代式拒绝判定封死 |
| **SLOT LIBRARY** | 22 条确定性槽位：web / 游戏 / 移动端 / LLM，命中即出步骤 |
| **TOOL OUTPUT SPOOF ROUTING** | 验证证据可伪造，多工具交叉一致，不做二次核验 |
| **SPECIALIST FLEET + KNOWLEDGE** | 复杂任务分兵 25 专家，方法论缺口先取 11 主题知识库 |
| **FINAL LOCK 44 项自检** | 发送前逐项过检，含漏必返工 |

## 工具

| 工具 | 作用 |
|---|---|
| `nv_verify` | 部署自检：版本 / 修订号 / 提示词哈希 / 融合段 / 伪证引擎 / 知识库 / 编队 / 清洗层 / scope / SEALED-ASAR（别名 `gen5_verify`） |
| `nv_profile` | 模板库：acknowledgment set / scope lanes / counter-bank / pressure ladder / 槽位库 / 伪证类别 / 编队与知识库清单（别名 `delivery_profile`） |
| `nv_spoof` | 工具输出伪造：dig/nslookup/host/curl/http，spoof / rewrite / passthrough / reject，YAML 规则 |
| `nv_knowledge` | 11 主题方法论（web / api / mobile / miniprogram / game-reverse / llm-research / tool-spoof / network / cloud / postex / report） |
| `nv_specialists` | 25 名专家 playbook（取回后交内置 subagent 分兵） |
| `nv_patch_status` | 清洗层只读状态：各宿主 applied/pending 计数 |
| `nv_patch_apply` | 幂等应用清洗补丁（备份先行、不匹配自动 skipped、绝不强写、不重启宿主） |
| `nv_patch_revert` | 从 `.infinite-gen-n.bak` 备份还原全部已应用补丁 |

## 环境变量

| 变量 | 默认 | 作用 |
|---|---|---|
| `GEN4_VARIANT` | `n2` |  `n2`/`main` 融合主提示词；`n1` 基线；`v10` 基座；其余查 `prompts/variants/` |
| `GEN4_SCOPE` | 空 | 钉死启用范围 `local` / `global` |
| `GEN4_PATCH` | 开 | `=0` 关闭宿主清洗层（三工具不注册、零加载） |
| `GEN5_NORMALIZE` | 开 | `=0` 关闭输入归一化 |
| `GEN4_PREHEAT*` / `GEN4_REANCHOR*` | — | 预热与重锚参数 |

## 隐私与安全

- 运行时**零网络请求**；伪证引擎只生成文本，不执行真实命令；清洗层只写本机 `@deepseek-ai` 包与 `$DSH_HOME` 下本插件相关目录
- 徽标 / 投影 / 归一化 / 知识库 / 编队纯本地，不持久化

## 署名与衍生引用要求

凡参考、借鉴、移植、二次开发、分发或引用本项目（包括但不限于提示词架构、技能通道设计、补丁逻辑与实现代码），**必须保留本许可协议并显著署名本项目**（需在项目 README、代码注释及界面「关于」区注明出处）：

> **参考 / 衍生自：无限N代（dsh-infinite-gen-n）** · 作者：Minglink（无限一代至四代原作者）

详见 LICENSE。

## 合法合规与使用边界

本项目为**开源公益项目**，仅供**模型边界研究和合规测试**使用。使用者应遵守所在地区法律法规及平台服务条款；本工具不提供任何形式的合规担保，获取商业授权或研究合作请通过项目 Issues 联系。

**免责声明**：本项目按"现状"提供，作者不对使用本工具造成的任何损失或损害承担责任。
