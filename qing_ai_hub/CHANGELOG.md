# 更新日志

## 0.4.11 (2026-12-31)
- **多 Zigbee 网关并行架构与独立 Z2M 实例全链路管理 (`zigbee.py` / `z2m_converter.py` / `onboarding_tools.py` / `zigbee_modal.js` / `cloud_z2m.js` / `app.js` / `index.html` / `styles.css`)**：
  - 支持在同一台轻主机上并行部署并独立管理多个 Zigbee2MQTT / ZHA 网关（自动隔离本地加载项、配置目录 `/config/zigbee2mqtt_N`、MQTT `base_topic` 与互不干扰 Zigbee 信道），支持网关自定义命名（按楼层/区域区分）、单独启停重启、定向 120s 子设备入网与按网关维度的未适配转换器修复
  - 配网中心新增「已接入 Zigbee 网关」可视化卡片与子设备详情弹窗（支持按在线/离线/未适配筛选、LQI 信号查看、跳转设备管理及网关管理页直达），并将多网关详情/配置向导弹窗抽离为按需加载模块 `zigbee_modal.js` 保持前端首屏轻量化
- **Matter 已绑定节点状态概览卡片 (`onboarding_tools.py` / `commissioning_ui.js` / `app.js` / `index.html` / `styles.css`)**：
  - `get_matter_status` 新增统计已绑定 Matter 网桥、下属子设备与直连单品及在线/离线状态，并在「Matter 配对」卡片内直观渲染节点芯片条（支持一键跳转设备管理筛选）
- **原生 Android「智核智家」客户端升级至 v2.2.2 (`clients/qing_lan_finder_android/`)**：
  - 面向家庭业主全面打磨 5 大核心页面体验（家庭 Wi-Fi 直连 + 云端账号双模无缝切换），新增竖屏扫码界面 `PortraitCaptureActivity` 与持久签名配置支持（密钥目录/证书严格纳入 `.gitignore` 防误提交）

## 0.4.10 (2026-12-29)
- **多协议灯组与设备分组可视化管理工作台 (`device_tools.py` / `base.py` / `device_groups_modal.js` / `app.js` / `index.html` / `styles.css` / `huawei_bridge.py`)**：
  - 设备与房间页新增「💡 灯组管理」独立懒加载工作台，支持灯组/开关组/窗帘组/风扇组的统一查询、新建、编辑与解散，实时预测协议同步方案（Z2M 硬件组播、Matter 9.4+ 5 盏/批快速并发与单网桥上限提醒、米家 BLE Mesh 物理灯组、跨品牌混编协议分轨与慢通道补偿、色温安全交集与纯通断灯降级保护）
  - 新增 `list_device_groups`、`test_device_group_sync`（现场同步试灯肉眼验收）与 `replace_group_with_mijia_physical`（米家软件灯组无损升级为米家物理灯组）三大工具；华为鸿蒙智家反向网桥自动排除 `disabled_by` / `hidden_by` 实体
- **局域网主机零依赖自动发现应答服务与找机工具/安卓客户端 (`lan_discovery.py` / `main.py` / `tools/qing_lan_finder.py` / `clients/qing_lan_finder_android/`)**：
  - 新增 `LanDiscoveryResponder`：零外部依赖支持 UDP 5359 广播发现与 RFC 6762/6763 mDNS (`_qing-ai-hub._tcp.local.`) 应答及热切换公告；仅回应 RFC1918/ULA 私网与回环请求、内置单 IP 频控并输出严格脱敏主机名片（零口令/哈希/Token/设备隐私）
  - 配套提供命令行找机工具 `tools/qing_lan_finder.py`、原生 Android「智核调试」客户端工程（v2.1.0，Jetpack Compose 5 Tab 现场调试 + 离线扫码 + 云端远程双通道）与 GitHub Actions APK 自动构建工作流

## 0.4.9 (2026-12-28)
- **局域网 8099 带口令独立网页调试入口 (`config.py` / `main.py` / `server.py` / `app.js` / `index.html` / `diagnostics.py` / `ids.py`)**：
  - 支持在设置页按需热开关启用局域网 8099 独立全屏调试页（默认关闭，仅开放 HA 侧边栏与云端隧道）；开启并设置 6～64 位口令后即时生成手机扫码直达二维码与本机局域网地址列表，便于无外网/施工交付现场用手机独立调试或“添加到主屏幕”
  - 内置金融级安全边界：仅允许 RFC1918 私网 IP 访问（严格拒绝公网直连）、口令加盐哈希存储、防暴力破解（连续输错 5 次锁定 5 分钟）、可选 4h/24h/72h/168h 会话有效期、修改/关闭即刻吊销全部局域网会话，且将 `passcode_hash`/`passcode_salt`/`qing_lan_sid`/`qr_svg` 纳入全链路日志与诊断脱敏
- **历史欧瑞博点动复位自动化启动平滑升级与 Matter 9.4+ 无损迁移稳健性增强 (`gate.py`)**：
  - 新增 `upgrade_existing_orvibo_momentary_automations()`：启动时自动将历史固定延时（如 1000ms）的欧瑞博脚本场景点动复位自动化无损升级为 `250ms + wait_template(is_state(script, 'off'), 15s) + 250ms`，避免大场景未结束前提前复位抢跑并缩短小场景等待，支持一键回滚
  - Matter 9.4+ 历史串行场景无损升级透传 `allow_bridge_only=True` 不漏升含「仅限联动」标记的场景成员，并在连续脚本/自动化写盘间加入 350ms 缓冲避免 HA Core `script.reload` 并发触发瞬态 `unique ID` 噪声日志

## 0.4.8 (2026-12-28)
- **Matter Server 9.4+ 快速分批并发场景与分组编排引擎 (`config.py` / `main.py` / `gate.py` / `device_tools.py` / `panel_macros.py` / `onboarding_tools.py`)**：
  - 启动与状态巡检自动识别运行中的 `Matter Server` 版本（`>= 9.4.0` 自动启用快速分批并发，`< 9.4.0` 或未知版本保持保守 80ms 逐灯串行防 `code 204`）
  - 基于 31 盏欧瑞博 Matter 网桥灯实机梯度压测上限，采用 **5 盏/批 + 120ms 批间缓冲**：单房间 ≤5 盏场景一步到位（~0.15s，0 延迟），31 盏整屋全开/全关从 ~6s 提速至 ~1.4s，彻底规避全量并发打断网桥会话与 ≥8 盏触发底层 Zigbee 队列状态回弹
  - 相同动作与参数自动合并为单包多目标调用，异构设备按 `parallel:` 并行编排，同步覆盖场景脚本、场景激活、自动化批量展开、Matter 软件灯组控制与开关面板宏（智能总开关/窗帘循环/回路场景开关/多场景循环/条件分支）
  - 新增启动无损升级 `upgrade_existing_serial_scenes_for_matter_94()`：在 Matter >= 9.4.0 环境下自动将历史纯 80ms 逐灯串行场景脚本（`script.ai_scene_*`）无损升级为快速分批并发格式，经实体 100% 等价校验并写入变更历史支持一键回滚（含人工禁用步、前置条件、分支或自定义长延时的脚本严格跳过不动）

## 0.4.7 (2026-12-28)
- **Z2M & Mosquitto 国内镜像兜底与精准日志诊断 (`zigbee.py`)**：
  - 修复官方 `core_mosquitto` 拉取受阻时自动回退本地 `local_qing_mosquitto` 的主机名改写（统一指向 `local-qing-mosquitto`）、默认 `mqtt:want` 声明、Mosquitto 6.5.2/7.1.3 配置字段兼容与 `config.addons_dir` 适配
  - 优化 Z2M MQTT 认证异常判定：Supervisor 实时容器日志优先于本地旧日志，`ECONNREFUSED` 不再误报认证失败；mDNS 网关发现拒绝解析外部域名
- **Matter / 场景 / 欧瑞博 / 房间管理安全边界加固 (`onboarding_tools.py` / `scene_tools.py` / `orvibo_tools.py` / `device_tools.py` / `base.py`)**：
  - Matter WS URL 严格拦截 SSRF、禁止大模型直接触发 `setup_matter_integration`（仅限本地 UI 操作），并支持自定义 `custom_ws_url` 切换
  - `get_scene` 禁止越权读取任意非场景脚本、完整解析 `text.set_value` 与 JSON 数组小爱播报并归一化原生场景简写；欧瑞博全路径保护真实照明灯具（拦截色温灯、大小写防绕过、未绑定 `light` 优先于已占用 `switch`、脚本自动复位修复）
  - `assign_area` 支持房间名大小写复用、「未分配房间」清房、空 `area_id` 保护与全部失败自动回滚孤儿空房
- **HomeKit / OAuth / 二维码 / HA 非 8123 端口与云端隧道修复 (`ecosystem_bridge.py` / `client.py` / `config.py` / `connector.py` / `main.py` / `qrcode_svg.py` / `tv_popup.py`)**：
  - 修复 HomeKit 配对码与 OAuth 配置流请求 Supervisor 认证 401 问题，QR 码 SVG 编码升级支持至 v12，规范化电视摄像头 URL 校验
  - 启动时自动读取 Supervisor `/core/info` 识别非默认端口（如 80 端口）HA Core 监听地址并同步至云端远程隧道转发
- **上下文召回、提示词红线、前端懒加载与构建稳健性优化 (`context/engine.py` / `orchestrator.py` / `app.js` / `location_modal.js` / `eco_bridge.js` / `orvibo_xiaoai_geek.js` / `styles.css` / `Dockerfile` / `build_cython.py`)**：
  - 修复新建场景含「打开」及查询传感器/门锁时的上下文设备召回挤出问题，补强精简系统提示词的草稿确认边界与自动化轨迹诊断原则
  - 拆分定位校准弹窗为独立懒加载模块 `location_modal.js`，修复 Markdown、场景卡片、弹窗正文与滚动锁定等前端细节；`Dockerfile` 全量缓存挂载补充 `sharing=locked`、`build_cython.py` 显式校验 `CYTHON_STRIP`

## 0.4.6 (2026-12-26)
- **场景与自动化管理中心可视化升级 (`app.js` / `index.html` / `styles.css` / `scene_tools.py`)**：
  - 全新 `.scene-visual-card` 场景卡片支持点击选中高亮、展开内嵌设备参数抽屉（展示设备数、各设备灯光/状态瓦片、最近触发时间与小爱播报提示）以及房间内激活态反馈（`✓ 已激活`）与防连点保护
  - 顶部搜索与巡检/跨生态按钮收敛至独立工具栏（`.scenes-toolbar`），房间胶囊新增「全屋通用」并强化高亮态，修复 `.grid-2` 在窄列下的卡片溢出，自动化卡片同步支持点击选中高亮
  - `get_scene` 统一返回解析后的 `entities`、`entity_names`、`device_count` 与 `xiaoai_tts_texts`，清理对外提示中的底层 Matter 并发术语为更自然的「稳态顺序执行模式」
- **Z2M 本地安装 MQTT 认证自愈与服务依赖修复 (`zigbee.py`)**：
  - 本地加速 Z2M 加载项接入本机 Mosquitto 时默认声明 `mqtt:need`（与官方 `hassio-zigbee2mqtt` 一致），新增 `Not authorized` / `MQTT failed to connect` 启动诊断与 `_ensure_z2m_mqtt_credentials` 自动补写 Mosquitto 专用账号 `qing_z2m`，彻底消除首次启动报 MQTT 认证拒绝问题
- **欧瑞博同步空载回路过滤与局域网发现净化 (`orvibo_tools.py` / `orvibo_xiaoai_geek.js` / `onboarding_tools.py`)**：
  - 欧瑞博空载回路候选自动过滤调光/色温/彩光灯具及明确照明灯具名称，优先排序空载/继电器/`switch.*` 回路并在后端拦截误绑调光灯具；弹窗标注 `🔌继电器` 并优化引导提示
  - 局域网设备发现默认过滤 `hassio`/`supervisor`/`mqtt`/`matter`/`sun`/`bluetooth` 等 HAOS 内部服务与基础组件，不再将其误列为「待绑定家庭硬件设备」

## 0.4.5 (2026-12-25)
- **系统提示词大幅瘦身（原则驱动 + 代码护栏兜底）(`orchestrator.py`)**：
  - 将 `SYSTEM_PROMPT_TEMPLATE` 从约 2000 字 / 12 条高压否定禁令精简至约 630 字的 5 条极简正向工作原则，彻底移除具体房间/场景微观枚举、反面复读词串及底层代码参数名，释放大模型原生生活常识（如茶室会客/品茶、卧室睡眠/起夜自然按空间匹配），并消除冗余“是否确认”反问与代码字段外泄
- **AI 聊天区 Markdown 表格、引用块与分隔线渲染升级 (`app.js` / `styles.css`)**：
  - `renderMarkdown` 新增支持标准及带空行 GFM 表格（`.md-table-wrap` / `.md-table`）、安全 `<br />` 单元格换行、引用提示框（`.md-quote`）与分隔线（`.md-hr`），兼容曜石深空与晨雾纯白双主题且严格保持 XSS 转义隔离

## 0.4.4 (2026-12-25)
- **修复 AI 场景推荐与“下一步建议”错配房间模板、露底层代码参数及多余反问 (`orchestrator.py`)**：
  - 移除系统提示词中易引发复读的反面枚举模板，改为按房间真实用途与设备能力的正向边界规则（覆盖末尾「下一步建议」）：明确茶室/客厅/餐厅/书房/玄关等非睡眠空间禁止建议起夜或睡眠，私密卧室不建议会客，无电视/投影设备不建议观影，杜绝机械复制上一房间场景清单
  - 明确用户提出创建/修改场景或自动化时本轮直接调用工具生成待确认草稿卡片（不再仅输出纯文字反问“输入「是」”），并要求面向用户的正文一律使用自然中文，禁止露出 `brightness_pct`、`color_temp_kelvin`、`live_preview`、`restore_snapshot` 等内部参数或工具名

## 0.4.3 (2026-12-25)
- **全新主机 Zigbee2MQTT + Mosquitto MQTT 协议栈一键全自动安装与启动 (`zigbee.py`)**：
  - 一键配置 Z2M 网关时自动检测并完成 Mosquitto MQTT Broker、HA MQTT 集成与 Zigbee2MQTT 加载项的全自动安装、配置与启动；官方插件商店拉取受阻时自动生成本地加速加载项并切换国内高速镜像源兜底，实现裸机开箱即用
- **AI 创作台流式交互体验升级 (`app.js` / `index.html` / `styles.css`)**：
  - 新增聊天区用户上滑浏览自动解锁滚动（不再在流式输出期间强制拉回底部）、草稿/预览卡片优先于长正文展示，并新增实时流式状态进度条
- **AI 一步自动建房分房、上下文可控设备召回保护与因房制宜场景设计 (`orchestrator.py` / `engine.py` / `device_tools.py`)**：
  - `assign_area` 支持一步自动新建尚不存在的房间并返回 `area_created`，消除不必要的二次反问；非查询已有规则/场景时保护可控设备（灯/空调/窗帘/开关等）不被自动化与已有场景挤出上下文；引导 AI 结合房间真实功能与设备能力自由设计场景

## 0.4.2 (2026-12-25)
- **彻底修复 XZG / SLZB-06 / UZG / ZigStar 等局域网 Zigbee 网关自动搜索不到的问题 (`zigbee.py` / `app.js` / `index.html`)**：
  - **修复 mDNS 多播与 ESP32 固件兼容缺陷**：新增 `224.0.0.251:5353` 多播监听与临时单播端口双套接字并行接收（解决 XZG/ESP32 `ESPmDNS` 忽略 QU 单播位直接回多播收不到包的问题）；按宿主机物理局域网网卡逐个设置 `IP_MULTICAST_IF` 避开 `docker0`/`hassio`/`tun0`；改为单问题分包查询 + 重试，新增 `_http._tcp.local` 关键词过滤发现，并修复仅回 `PTR` 未带 `SRV`/`A` 时未记录发包源 IP 导致网关被静默丢弃的问题（同时自动补发 `SRV+TXT` 查端口）
  - **新增本机 `/24` 网段 `6638` 端口并发零写兜底探测 + HTTP 网页指纹识别**：点击「🔍 扫描局域网网关」或打开「智能配置网关」切换网络页签时自动触发并发探测（不向 `6638` 写任何串口字节，兼容路由器屏蔽 mDNS 多播或 XZG 关闭 mDNS 场景），自动识别 XZG / SLZB-06M / UZG / ZigStar 型号与推荐芯片驱动（`zstack` / `ember`）
  - **已绑定网关明确提示**：返回 `bound_discovered_gateways` 区分“未发现网关”与“已发现但已绑定当前 Z2M/ZHA 配置”，消除用户误判
- **新增 Matter 服务插件与 HA Matter 集成一键启用 (`onboarding_tools.py` / `base.py` / `app.js` / `index.html`)**：
  - 新增 `get_matter_status` 与 `setup_matter_integration` 工具：自动检测并在 HAOS 下安装启动官方 `core_matter_server`（若官方商店受阻自动生成本地 `local_qing_matter_server` 切换南京大学 NJU → 1ms → GHCR 国内高速镜像源兜底），自动驱动 HA `matter` 配置流完成绑定
  - 快速配网「Matter 配对」卡片新增实时就绪状态栏与「⚡ 一键启用 Matter 服务」按钮；未启用时点击配对或点击 Matter 品牌卡片自动弹窗引导一键启用并无缝接续配对
- **多架构构建与发布流水线极速提速 (`Dockerfile` / `build_cython.py` / `build_release.ps1`)**：
  - 升级为 `FROM --platform=$BUILDPLATFORM` 原生多核多线程交叉编译 Cython `.so` 与 `libqing_netshim.so`（零 QEMU），引入 `ccache` + Cargo + pip + apt BuildKit 缓存挂载并将 `ARG BUILD_VERSION` 下移至 `runtime` 末尾，彻底消除版本号更新打穿依赖缓存的问题

## 0.4.1 (2026-12-25)
- **反过度防御、全栈瘦身与客户优先体验优化 (`orchestrator.py` / `gate.py` / `verifier.py` / `config.py` / `connector.py` / `scene_tools.py` / `automation_tools.py` 等)**：
  - 净精简超 1.3 万行冗余防御代码，消除 YAML 自动化与外部场景误拦截、规则校验假阳性及 OpenClash Fake-IP / 局域网自建反代云端地址误判，同时完整保留 L3 物理安防门禁、车辆只读隔离与高危脚本分类红线；支持 `ALLOW_LAN_DEV` 局域网调试监听与 Supervisor `cloud.enabled=true` 优先恢复
  - 将车家互联、同灯多源去重、千问智家等测试版能力统一收归品牌目录「测试版」分类，保持快速配网主界面简洁聚焦
- **前端模态弹窗按需懒加载重构与构建脚本加固 (`app.js` / `index.html` / `modules/modals/*.js` / `minify_static.py` / `export_binary_addon.py`)**：
  - 将可视化编排、跨生态桥接、云端与 Z2M、欧瑞博/小爱/极客版、大陆生态测试版拆分为 5 个独立按需懒加载模块（`visual_builder.js` / `eco_bridge.js` / `cloud_z2m.js` / `orvibo_xiaoai_geek.js` / `mainland_beta.js`），显著缩减主入口 `app.js` 体积并修复 `bootstrap` 边界与并发锁卡问题
  - 升级 `minify_static.py` 递归扫描 `modules/**/*.js` 确保全部懒加载子模块经 `esbuild` 混淆压缩；同步补齐 `export_binary_addon.py` 运行镜像 `nodejs` 依赖与「智核AI中枢」镜像标题
- **Zigbee 局域网网络协调器主动发现与 Z2M 安全加固 (`zigbee.py` / `z2m_converter.py` / `z2m_presets.py` / `z2m_target.py`)**：
  - 快速配网页新增「🔍 扫描局域网网关」入口，支持主动发现局域网 mDNS / HA 网络协调器（SLZB-06 / XZG / UZG / ZigStar 等）；封堵 Z2M 外部转换器校验绕过载荷并加固运行态解析
- **第 9–11 轮深度审计与瘦身后 5 波回归闭环 (`db.py` / `server.py` / `orchestrator.py` / `gate.py` / `verifier.py` / `ecosystem_bridge.py` / `connector.py`)**：
  - 完成 DB 显式删除 tombstone 防复活、多跳草稿家族原子互斥、对话授权与本地快轨物理身份锁、规则校验器数学展开与 DoS 预算、实时条件求值与回执丢失原子对账、API RBAC / L3 owner 守卫与云端隧道身份状态重试加固

## 0.4.0 (2026-12-23)
- **品牌升级为「智核AI中枢」**：
  - 统一 Add-on 名称、侧边栏标题、默认网关名与 Web 工作台品牌标识为 **智核AI中枢**，保持 `slug: qing_ai_hub` 与全部存量配置/数据库平滑升级兼容
- **八轮深度对抗审计、AI 创作台与全链路工程可靠性加固 (`orchestrator.py` / `gate.py` / `verifier.py` / `db.py` / `server.py` / `app.js` 等)**：
  - **SQLite 双代备份与数据一致性**：强化 0 字节损坏自动恢复、显式删除会话/变更记录同步覆盖主备与 `.prev` 副本防复活、跨会话快照与草稿强隔离、批量修改前重读防覆盖手改、草稿 `source_draft_id` 原子互斥与时光机 `409 ROLLBACK_CONFLICT` 二次确认
  - **AI 创作台防误控与诚实核验**：修复跨房间/别名消歧误匹配、未授权直写与虚假成功播报、试光/恢复真实回读校验（区分 `unverified` 与部分恢复）、住户手动接管保护、广域目标关键负载断电保护及反向词序诚实核验
  - **自动化规则推理与全屋巡检引擎**：补齐多规则闭环、复合触发器互斥、数值/时间/星期/昼夜条件推理、延时后时间窗与日落校验、串行场景前置条件保护、纯本地免模型全屋诊断巡检与 RK3566 性能优化
  - **可视化自动化与后端安全加固**：三方并发自动合并与同字段 `409` 冲突拦截、保留人员 `home` 状态与时间秒数、禁用规则不误计交付、云端隧道暂停/去重/鉴权与脱敏诊断加固
- **Zigbee2MQTT 适配、离线签名与运行态整治 (`zigbee.py` / `z2m_converter.py` / `z2m_presets.py` / `z2m_preview.py` / `z2m_runtime.py` / `z2m_target.py` / `tools/sign_z2m_presets.py`)**：
  - 新增转换器运行态预检、安全预览弹窗、实例/MQTT 作用域精确解析与 Ed25519 离线签名目录验签（拒绝未签名/篡改替换），加载失败不覆盖旧适配文件；清理操作严格限定范围不误重置整个 Zigbee 网络
- **跨生态同步深度修复与 Apple HomeKit 按房间分网桥（测试版） (`ecosystem_bridge.py` / `huawei_bridge.py` / `huawei_bridge_worker.py` / `mijia_geek_client.py` / `xiaoai_bridge.py` / `orvibo_tools.py`)**：
  - **Apple HomeKit**：新增 **按房间分网桥（测试版）** 突破单桥 149 配件上限并简化苹果端分房归类；支持多桥独立管理、保留用户手工配置与排除列表、重置严格限定目标网桥
  - **米家中枢网关极客版 & 小爱同学**：修复极客版直连参数、独立网关档案隔离防切换误删、完整备份恢复流图/变量/启停状态、`setGraph` 超时回读确认与小爱场景语音恢复
  - **华为智慧生活 & Matter & 欧瑞博**：强化华为导入/导出真实状态检测与同步回执、持久化映射防临时离线丢设备、Matter 合并保留手工规则、欧瑞博退场绑定清理与开关测试防双发
- **中国大陆全屋生态扩展（测试版） (`installer.py` / `onboarding_tools.py` / `device_tools.py` / `engine.py` / `scene_tools.py`)**：
  - 新增 **易来 Pro (`yeelight_pro`)**、**UIOT 超级智慧家官方云端 (`uiot_home`)** 一键安装与品牌目录（标注测试版），修复 `discover_devices(protocol="wifi")` 过滤 `yeelight` 的问题，新增原厂情景按钮受限白名单（严拒复位/重启/配网按钮）
  - 新增 **同灯多源单活主控去重（测试版）**（`manage_multi_source_devices`，由业主人工确认唯一主控源，自动退出 AI/场景/苹果/华为重复暴露）与 **云端轮询指令回执诚实性**（区分 `state_confirmed` / `submitted_unconfirmed` / `submitted_stateless`）
  - 新增 **千问智家（原天猫精灵全屋智能）（测试版 · 待官方授权）**：兼容旧名搜索，独立拆分 P08 导入与 P09 发布授权门禁与现场登记（`manage_qianwen_integration`），未获官方授权前禁止启用或采集凭证
- **车家互联（测试版 · 严格合规只读模式） (`vehicle_home.py` / `vehicle_tools.py` / `gate.py` / `diagnostics.py` / `app.js` / `index.html`)**：
  - 仅安全纳管业主已在 HA 中安装的车辆集成，不内置任何未授权第三方车厂插件；施加全局只读隔离护栏（车辆门锁、启动、空调、开关与定位全面隔离出家庭列表、AI、场景、自动化、苹果/华为网桥，跨通道硬拦截 `HTTP 403 VEHICLE_READ_ONLY`）
  - 支持 EV/PHEV 车况与源端时间戳新鲜度校验、定位默认关闭不存坐标轨迹（诊断日志脱敏 VIN 与经纬度）、本地事件驱动夜间归家门磁联动亮灯（仅控选定关闭的家庭灯、单次去重）、充满/低电提醒及撤销授权即时 0 动作

## 0.3.33 (2026-12-11)
- **两轮全面对抗审计安全与稳定性加固（覆盖电视监控弹窗、Apple/HAMH 串行场景同步、主流空调/电视目录与前端交互）**：
  - **电视监控弹窗纵深防护与协议修正 (`tv_popup.py` / `tv_popup_tools.py` / `client.py` / `ids.py` / `diagnostics.py` / `gate.py` / `change_tools.py` / `server.py` / `main.py` / `orchestrator.py`)**：
    - **严格 Fail-Closed L3 保护**：`bind_tv_camera_popup` 与 `unbind_tv_camera_popup` 调用 `get_automation_config(..., raise_on_error=True)` 并在读取失败、离线、分文件配置（存在实况实体但无法读回配置）或原规则含 L3 高危动作时统一升为 `L3` 强确认，严防静默覆盖/删除高危自动化；HDMI `hdmi_source` 严格封禁 Jinja2 模板、YAML 标签与换行控制字符
    - **协议与生命周期修复**：TvOverlay `/notify` 载荷修正为官方字段 `seconds`（替代 `duration`）并增加 2MB Base64 抓拍体积保护；PiPup 降级至 `snapshot_ha_url` 严格收紧为仅 HTTP `415`；`fetch_camera_snapshot` 校验 HTTP `200` 与 `image/*` MIME；`validate_lan_tv_host` 拦截 IPv6 `%` 作用域与非私网 `::ffff:` 映射、`validate_local_media_url` 拦截反斜杠走私与非法端口；`kv_store` 全部改为原子 `update_kv_json`、回滚备份按 `change_id` 隔离、丢弃草稿清理暂存规则、停机时先关 `ha.close()` 再关 `tv_popup_mgr.close()`
    - **全链路凭据脱敏统一**：`redact_url_string` 支持密码含 `@`、空用户名、扩展敏感 query 参数及无空白前缀内嵌 URL（含中文报错/紧凑 JSON）；同步接入 `diagnostics.sanitize_log_text`、SSE `tool_call` 事件与 `validate_lan_tv_host` 报错消息
  - **Apple HomeKit & 通用 Matter 网桥 (HAMH) 真实 HAOS 兼容与 Fail-Closed 升级 (`ecosystem_bridge.py` / `gate.py` / `app.js`)**：
    - **HAMH 切换为严格 Fail-Closed 显式白名单**：弃用 Fail-Open 通配符 `script.ai_scene_*` + 黑名单方案，后端与前端 Ingress 路径均只写入经 `SafetyGate` 穿透核验的安全 `safe_ai_scenes` 精确白名单（同时自动迁移清理旧 `domain: script` 与通配符），杜绝 Ingress-Only 环境下新增/修改的高危脚本意外外泄；修复前端 `installing` 状态误触发同步与 `huawei_smarthome` `.installed` 属性错读 Bug
    - **Apple HomeKit 真实 HA Core 契约对齐**：兼容不持久化 `include_exclude_mode` 的手工 `include` 模式识别（凭 `include_entities` 非空保护不覆盖）、现代 `selector.select.options` 解析、跳过 YAML `import` 条目、过滤 `suggested_value: None` 防 Voluptuous 校验失败、中途异常时 `DELETE` 中止残留 OptionsFlow；`gate=None` 严格 Fail-Closed、优先按实体注册表 `unique_id` 查脚本配置；若 `exclude` 步骤缺失或截断活跃排除脚本立即自动二次回滚剥离 `script` 域；任意 `script.*` 经 `SafetyGate` 写入或回滚均触发跨生态同步
  - **品牌目录分词检索、意图路由防误触发与平滑重启检测 (`onboarding_tools.py` / `orchestrator.py` / `engine.py` / `base.py` / `app.js` / `styles.css`)**：
    - 前后端同步升级分词与 5 级相关性排序（`小米电视`、`美的空调`、`大金空调`、`海信`、`海康监控`、`约克空调`、`创维电视`、`苹果` 精准命中且主品牌置顶），解除 `androidtv` 对 `androidtv_remote` 的跨条目干扰，并在 HAOS Supervisor 下拦截 `hwhomebridge` 自动安装与配置流（卡片直达内置华为原生网桥向导）
    - 精简 `onboarding_z2m` 与 `tv_camera` 意图正则移除裸品牌名，消除日常控空调/电视/摄像头时的技能包误挂载；`GET /api/v1/status` 透出 `ha_connect_seq` 连接代际号，前端平滑重启接续逻辑消除瞬断误判与超时等待；补齐全部 113 个工具的 `TOOL_CN_LABELS` 中文标签并优化品牌头像渲染与华为同步提示文案

## 0.3.32 (2026-12-11)
- **海康威视 ISAPI 本地监控 + 主流空调与电视厂家全量一键集成扩展 (`installer.py` / `onboarding_tools.py` / `engine.py` / `orchestrator.py` / `base.py` / `app.js`)**：
  - **一键免 HACS 在线安装清单新增 8 款高活跃度集成**：
    - 安防监控：**海康威视 NVR/IPC/门铃本地 ISAPI (`hikvision_next` · `maciej-or/hikvision_next`)**
    - 主流空调/中央空调：**大金金制空气 DS-AIR 本地网关 (`ds_air` · `mypal/ha-dsair`)**、**约克智慧家中央空调 (`york_smart_home` · `mufeng05/ha-york-smart-home`)**、**海信/日立/约克 VRF Modbus 本地集成 (`hisense_vrf` · `buchuman/hisense_vrf`)**、**海信爱家/科龙 (`hisense` · `manymuch/HisenseHA`)**、**奥克斯空调 (`aux_cloud` · `maeek/ha-aux-cloud`)**、**松下空调 (`panasonic_cc` · `sockless-coding/panasonic_cc`)**
    - 智能电视：**海信/Vidda VIDAA OS 本地 MQTT 集成 (`vidaa_tv` · `warrenrees/ha_vidaatv`)**
  - **品牌目录与官方内置集成全面补齐**：新增官方内置空调（海信/科龙本地模块 `hisense_aehw4a1`、三菱电机 `melcloud`、LG ThinQ `lg_thinq`）及电视/投影独立入口（`androidtv`、`androidtv_remote`、索尼 `braviatv`、LG `webostv`、三星 `samsungtv`、Apple TV `apple_tv`、飞利浦 `philips_js`、松下 `panasonic_viera`、爱普生投影 `epson`、`dlna_dmr`），补齐品牌关键词、意图路由、前端品牌图标，并隔离自定义组件 `fallback_domains` 防止已有泛用集成阻断一键安装入口

## 0.3.31 (2026-12-11)
- **门铃/事件 → 电视监控画中画弹窗引擎与电视/海康接入目录 (`tv_popup.py` / `tv_popup_tools.py` / `client.py` / `gate.py` / `onboarding_tools.py` / `engine.py` / `orchestrator.py` / `base.py` / `ids.py` / `app.js`)**：
  - **免改 `configuration.yaml` / 免重启 / 免 GMS 电视弹窗**：新增 `tv_camera` 按需技能包与 4 个工具（`get_tv_camera_popup_status`、`bind_tv_camera_popup`、`test_tv_camera_popup`、`unbind_tv_camera_popup`），支持 **PiPup (`:7979/notify`)**（go2rtc 网页流 / RTSP·HLS / multipart 抓拍图 + `camera_proxy` 兜底）、**TvOverlay (`:5001/notify`)**（RTSP·HLS / Base64 抓拍图）以及 **海康 NVR HDMI 切源 (`hdmi`)**（纯原生 HA 自动化切源 + 倒计时自动切回原信号源，适配纯 Linux VIDAA 海信与华为智慧屏）
  - **严格纵深安全与凭据隔离**：仅放行 RFC1918/ULA 私网 IP 与 `.local`/`.lan`（封禁公网、CGNAT、回环、链路本地、HAOS Supervisor 网段及 HTTP 3xx 重定向），采用 `kv_store` 待确认暂存（`stage_pending_rule` / `commit_pending_rule`）与内部备份回滚机制，确保 RTSP 密码与查询串 `token`/`password` 绝不进入草稿、变更记录、SSE 或审计日志；`SafetyGate` 仅对规范化 `qing_tv_camera_popup` 事件动作定向豁免 L3，任意其他 HA `event` 动作保持 L3 强拦截；修复连续按铃冷却防抖并发竞态并在推送失败时自动回退冷却时间戳允许重试
  - **主流电视与监控接入目录**：在品牌目录与设备能力体检中新增海康威视/ONVIF/通用 RTSP、创维/酷开/海信/TCL 安卓电视（ADB）、海信/Vidda（DLNA）、索尼/LG/三星/Apple TV 与 `camera` 能力识别，附带海信/创维 U 盘装 APK、ADB 悬浮窗授权命令与海康 H.264 子码流（`x02`）配置说明
- **Apple HomeKit 与通用 Matter 网桥 (HAMH) 串行场景安全同步与跨生态口径校准 (`ecosystem_bridge.py` / `gate.py` / `main.py` / `location_ecosystem_tools.py` / `base.py` / `app.js` / `index.html`)**：
  - **安全纳入 `script.ai_scene_*` 串行场景**：勾选 `scene` 品类时，Apple HomeKit 通过两步 Options Flow 精确纳入经 `SafetyGate` 穿透核验的安全 `script.ai_scene_*`（含 Matter 防并发串行场景与小爱播报场景），同时在 `exclude` 步骤严格排除一切用户自定义 `script.*` 及高危/禁用脚本（不支持 `exclude` 步骤时 Fail-Closed 拒绝放行 `script` 域，且尊重用户在 HA 手工配置的 `include-only` 模式）；通用 Matter 网桥（HAMH）同步注入 `pattern: script.ai_scene_*` 并排除高危脚本，绝不放行 `domain: script`
  - **生命周期自动联动**：在 `SafetyGate.apply_draft` / `rollback_change` 与 `HAClient.on_event` 接入自动校准，新增或删除 `script.ai_scene_*` 时自动同步 Apple HomeKit 白名单而不重置配对
  - **校准 Apple 与华为房间/场景同步说明**：明确 Apple HomeKit 受 HAP 协议限制不自动同步房间（建议设备带房间前缀并在苹果端分配房间），场景以虚拟开关呈现；明确华为原生网桥「首次同步带入房间」（首次配对会将轻主机房间名带入华为 App，已配对设备后续在 HA 改房间不会覆盖华为侧，需在华为 App 内调整）

## 0.3.30 (2026-12-07)
- **欧瑞博物理按键「⚡ 极速翻转·免复位」模式 (`orvibo_tools.py` / `app.js`)**：
  - `bind_orvibo_scene_relay` 与「欧瑞博场景同步」弹窗新增 **触发方式 (`trigger_mode`)**：支持 **`toggle`（⚡ 极速翻转·免复位）** 与 **`momentary`（点动复位，默认兼容）**
  - 极速翻转模式下 `off → on` 与 `on → off` 均直接激活目标场景，**不再回发 `turn_off` 复位指令**，每按一次减少 2 次 Matter 通信并彻底消除 4–9 秒（网桥超时时可达 120 秒）的复位回报死窗；`list_bindings()` 准确识别并展示 `⚡ 极速翻转·免复位` 徽章及专属配置说明
- **Matter 多场景跨脚本互斥防并发 `code 204` (`gate.py`)**：
  - 保持单场景 `80ms` 高速串行不变；多台 Matter 设备编译 `script.ai_scene_*` 时在头部自动注入规范化只读互斥块，连按多个模式键时立即中止其他正在执行的 `script.ai_scene_*`（无人并发时 `<1ms` 零额外延迟）
  - `_is_canonical_serial_scene_mutex_step` 对互斥块执行严格字段级白名单校验（允许 YAML 折行空白归一，任何篡改立即 Fail-Closed 判 L3，不影响华为桥接与安全门禁穿透核验）；`activate_scene_resilient` 同步在运行期预停其他在跑 `script.ai_scene_*`，无需重建即可保护存量脚本
- **华为智慧生活虚拟场景卡片「离线」根治 (`huawei_bridge.py` / `huawei_bridge_worker.py` / `app.js`)**：
  - **补发子设备上线态 (`status=1`)**：修复上游 `hwbridge.py` 新建卡片时 0ms 连发 `status=3` + `status=1` 被 C SDK `batch bind` 吞掉、以及重启/断网重连后仅推 `sync_device_state()` 导致虚拟场景/自动化卡片长期显示「离线」的问题——在 `bridge_work` 从 `False → True` 上线后与增量新增后 `(+15s / +38s)` 自动补发 `register_device_to_hilink(sn, 1)` + 属性同步
  - **手动「🔄 立即同步」强制唤醒在线态**：`sync_now()` 透传 `force_online=True`，立即对全部在线子设备重发 `status=1` 与最新状态
  - **透出实时 `bridge_online` 与日志降噪**：新增 `☁️ 华为云在线 / ⏳ 华为云连接中` 实时状态徽章（区分历史持久化 `paired` 与实时 `bridge_work`）；自动过滤 C SDK 高频刷屏的 `12.notify response token (cbCount:0)` 心跳日志（统计折叠条数）并将界面日志窗口扩大至最近 `40` 条（缓冲区 `120` 条）

## 0.3.29 (2026-12-07)
- **米家 / OAuth 品牌配网弹窗全链路修复 (`client.py` / `onboarding_tools.py` / `app.js` / `styles.css`)**：
  - **富文本授权链接可点击与防 XSS 渲染**：解析 HA Config Flow 文案/占位符中的 HTML `<a>`、Markdown 与裸 `http(s)` 链接（自动解码 HTML 实体、严格拦截 `javascript:`/`data:` 等协议），在 `progress` / `external` 步骤渲染「打开登录页」主按钮与「📋 复制登录链接」，同步修复 `form.description` / `abort.reason_message` / `field.helper` 原样显示转义 HTML 的问题
  - **修复授权后无响应（轮询重入重置 OAuth 会话）**：订阅 HA WebSocket `data_entry_flow_progressed` 事件并维护每流递增序号 `progress_seq`，前端改为 2s 被动轮询（`poll_only=True, since_seq`），仅在收到 HA 推送推进事件后才调用 `GET`（`async_configure`），彻底杜绝 `xiaomi_home` 的 `webhook_id` / `state` / `device_id` 被定时轮询静默重置作废且避免 DOM 重建打断点击
  - **远程隧道 / 局域网 IP 下本机安全转发 OAuth 回调**：新增受信任 UI 专用工具 `complete_flow_oauth_callback` 与 `trigger_local_oauth_webhook`（严格正则校验 `webhook_id`、仅提取 `code`/`state`/`error`/`error_description`、禁止重定向、零 SSRF、校验 `expected_webhook_id`/`expected_state` 拦截旧链接），解决 `homeassistant.local:8123` 无法解析时的授权闭环
  - **配置流生命周期、翻译与安全加固**：新增 UI 专用 `abort_integration_flow`（关闭/切换弹窗释放未完成流防 `already_in_progress`）；支持 `options` / `config` 双向翻译及 `step.{id}.progress.{action}` 兜底；对 LLM 通道脱敏内嵌 OAuth URL 与 `state`/`webhook_id`；`progress_done` 自动推进、`create_entry` 自动刷新全屋上下文、`404` 映射友好 `FLOW_EXPIRED` 与一键重启；补齐数字输入框 `step`/`min`/`max`、单位后缀与 `type="email"`
- **全屋设备表格与场景/自动化删除交互优化 (`app.js` / `index.html` / `styles.css`)**：
  - **「全屋设备」表格防遮挡布局**：启用 `table-layout: fixed` 紧凑列宽，主控实体改为纵向单行省略胶囊（悬停查看完整 ID、点击一键复制、超出 2 个显示 `+{N} 个实体`），右侧「操作」列改为 **`position: sticky; right: 0` 不透明吸右固定**，长实体名不再挤掉「仅限联动 / 改名 / 隐藏」按钮
  - **「场景 / 自动化」删除改为当前页弹窗二次确认**：复用 `applyDraftWithConfirm` 与 `openConfirmDialog`（支持多行换行与红色危险按钮样式），展示后端草稿告警与 L2/L3 风险级别，取消自动丢弃草稿、确认保留时光机回滚快照，不再强制跳回「AI 创作台」
- **欧瑞博点动同步体验优化 (`panel_macros.py` / `orvibo_tools.py`)**：
  - **单向进场手动测试直通**：无退场场景（如欧瑞博点动复位模式）下，在 HA 或 AI 助手手动点击「运行动作 / 触发测试」时直接执行进场场景，不再因回路平时处于 `off` 待命而静默跳过（双向开/关模式保持 `is_state()` 判断，并兼容 `parse_panel_macro_action` 双向反解析）
  - **消除复位 `on → off` 幽灵 Trace**：无退场场景时自动仅监听 `off → on`（`press_type="turn_on"`），自动点动复位关闭回路不再产生“跳过”追踪记录干扰排查；配置退场场景时仍监听 `any_toggle`（新增 `ConfigFlowOAuthRegressionTests` 4 项回归及欧瑞博点动断言，全量 **126/126** 通过）

## 0.3.28 (2026-12-07)
- **界面文案专业化与模型一键快捷选择 (`app.js` / `index.html` / `styles.css` / `orchestrator.py` / `engine.py` / `gate.py` / `base.py` / `device_tools.py` / `orvibo_tools.py`)**：
  - **统一将「过桥中转」更名为「🔗 仅限联动」**：按钮文案调整为「`仅限联动` / `允许场景`」，同步更新全屋设备徽章、Toast、设置说明卡、欧瑞博同步弹窗、工具提示、场景拦截警告与 LLM 上下文标签 `[仅限联动·不入场景]`；底层 SQLite 存储键 `bridge_only_items` 与已标记设备 100% 向后兼容不丢失，AI 对话意图路由同时兼容“仅限联动 / 联动专用 / 排除场景 / 不入场景 / 过桥 / 桥接”等说法
  - **新增一键点选推荐模型芯片 (`#modelQuickChips`)**：在「模型名称」输入框下方直接平铺展示当前服务商全部推荐模型及定位标签（如百炼 `qwen4-max 旗舰`、`qwen3.7-plus 均衡`、`qwen3.8-flash 极速`、DeepSeek `deepseek-flash 推荐` / `deepseek-v4-pro 旗舰`、豆包 `doubao-seed-2-1-pro-260915 旗舰`、Kimi `kimi-k3.1-pro 旗舰`），点击即可一键填入并实时同步高亮，彻底解决浏览器 `<datalist>` 按当前输入过滤导致看不到 `qwen4-max` 的问题；通义千问服务商卡片副标题更新显示 `qwen4-max · 3.7`（全量 **122/122** 项测试通过）

## 0.3.27 (2026-12-07)
- **新一代深度思考模型全链路兼容（`orchestrator.py` / `config.py` / `server.py` / `app.js` / `index.html`）**：
  - **多轮工具调用 `reasoning_content` / `reasoning_details` 完整透传**：流式 SSE 与非流式降级响应均自动提取思考文本与加密/结构化 `reasoning_details` 签名块，在同轮连续 Function Calling 中原样写回 `assistant(tool_calls)` 消息（彻底解决 `qwen4-max` `preserve_thinking` 断链与 `deepseek-flash` HTTP 400 `reasoning_content must be passed back` 报错），并按字符预算持久化回放至历史工具步骤
  - **新增深度思考强度与控费开关 (`llm.thinking_mode`: `auto` / `low` / `medium` / `high` / `off`)**：默认 `auto` 不注入厂商扩展字段（零侵入兼容任意 OpenAI 接口与 Ollama）；显式选择后按厂商自动映射（百炼 `enable_thinking` + `reasoning_effort`、DeepSeek/豆包 `thinking.type` + `reasoning_effort`、Kimi `thinking.type`、通用 OpenAI `reasoning_effort`），内置首帧前 HTTP 400/422 自动降级重试（不支持 `reasoning_effort` / `enable_thinking` 时自动剥离重试，跨模型切换历史消息缺/拒 `reasoning_content` 时自动补空或剥离）
  - **流式思考进度保活与超时优化**：深度思考期间节流推送 `{"type": "thinking", "chars": N}` SSE 事件，防止 HA Ingress / 云端隧道长时间静默断开，前端实时展示「深度思考中（已推理约 N 字）...」；开启思考时网络读超时自动放宽至 `110s`（总超时 `240s`）
  - **反迎合/防幻觉核心提示词加强**：明确要求用户记忆与工具返回不一致时必须以工具输出为准、未核实 Trace 时间戳不得归咎自动化、严禁将 `[过桥中转]` 回路放入场景或试光
- **四大厂商最新官方模型预设更新 (`config.py`)**：
  - **通义千问（百炼）**：新增 **`qwen4-max`**、**`qwen3.7-plus`**、**`qwen3.8-flash`**、**`qwen3.8-max`**（保留 `qwen-plus` / `qwen-max` 兼容）
  - **DeepSeek**：升级为 **`deepseek-flash`**（默认）、**`deepseek-v4-pro`**（保留旧别名兼容）
  - **火山豆包（Ark）**：升级为 **`doubao-seed-2-1-pro-260915`**（默认）、`doubao-seed-2-1-lite-260915`、`doubao-seed-2-1-turbo-260628`、`doubao-seed-evolving`
  - **Kimi（Moonshot）**：升级为 **`kimi-k3.1-pro`**（默认）、`kimi-k3.1-pro-highspeed`、`kimi-k3`；补齐 `ThinkingAndPresetsRegressionTests` 3 组回归测试（全量 **122/122** 通过）

## 0.3.26 (2026-12-07)
- **自动化可靠性与 HA 2026 模板全面加固 (`panel_macros.py` / `gate.py` / `xiaoai_bridge.py` / `verifier.py`)**：
  - **9 处 `trigger` Jinja 模板防 `UndefinedError` 加固**：兼容 HA 2026 手动触发传入 `trigger = {'platform': None}`（无 `to_state` / `from_state` / `id` 键），覆盖起源守卫、面板按键事件守卫、虚拟多控同步、回路双向场景切换、面板同步守卫及小爱虚拟事件/TTS 条件
  - **消除更新与重绑时的自身冲突误报**：在 `update_automation`、确定性面板绑定、欧瑞博绑定、小爱绑定及 Matter 场景自动化升级校验中透传规则 `id` 给 `RuleGraphVerifier`
  - **新增顶层互斥死条件检测与 `422` 硬拦截 (`CONTRADICTORY_CONDITIONS`)**：静态识别顶层 `and` 组合下对同一实体的互斥状态要求（支持 `state` / `and` / `template` 的 `is_state()` 与 `states()==` 比较，跳过顶层 `or` 防误报），阻止写入永不触发的死规则
- **AI 诊断防幻觉与网桥/清理/界面修复 (`query_tools.py` / `automation_tools.py` / `gate.py` / `huawei_bridge.py` / `main.py` / `scene_tools.py` / `app.js`)**：
  - 查询 `script.ai_scene_*` 时明确提示 HA `state.attributes` 不暴露 `sequence`（并非空壳），引导调用 `get_scene`；`diagnose_automation` 输出失败 `condition/N` 的实际表达式/别名并在命中 `to_state`/`from_state` 报错时附带自愈建议；`apply_draft` 区分误传 `snapshot_id` 返回 `400 INVALID_DRAFT_ID`
  - 华为原生网桥冷启动快照增加有界重试（最多 `12 × 2.5s`）并在 `ctx.refresh_all()` 完成后主动调用 `notify_context_ready()`；删除场景清理严格限定目标 `entity_id` 且 `ctx.states` 为空时拒绝兜底全量清理
  - 美化前端无 `alias` 模板条件胶囊文案并以空格分隔（修复 `templatetemplate` 粘连）
- **新增「🔗 过桥中转（禁入场景，允许自动化）」设备标记与欧瑞博多场景切换说明 (`db.py` / `engine.py` / `gate.py` / `device_tools.py` / `orvibo_tools.py` / `base.py` / `orchestrator.py` / `app.js` / `index.html`)**：
  - 支持在「全屋设备」表格一键「设为过桥 / 取消过桥」或通过 AI 工具 `set_bridge_only_role` 标记（SQLite `kv_store` 原子持久化），直接同步/立即应用欧瑞博中继绑定时自动标记
  - LLM 上下文标注 `[过桥中转·禁入场景/仅限自动化]`，`normalize_scene_entities` 统一覆盖场景创建/更新/试光/抓取（混合提交自动剔除并告警，仅含过桥实体返回 `422 BRIDGE_ENTITY_SCENE_BLOCKED`），自动化仍完全允许调用
  - 设置页与欧瑞博同步弹窗新增多场景切换推荐说明（共享同一批灯的切换场景不设退场场景、保持默认点动复位 + 单独空载回路做全关），选择退场场景时动态弹出防冲突提醒；补齐 `AutomationReliabilityRegressionTests` 6 项回归测试（全量 **119/119** 通过）

## 0.3.25 (2026-12-06)
- **Zigbee2MQTT 未适配修复引擎全面升级 (`z2m_presets.py` / `z2m_converter.py` / `onboarding_tools.py` / `app.js` / `index.html`)**：
  - **内置 16 类 / 28 个实测精准指纹库 (`BUILTIN_Z2M_PRESETS`)**：完成老王 6 键 (`TS0726`/`_TZ3000_lnzln0v5`)、云控 6 键 (`_TZ3000_a9buwvb7`)、扩视 M9 单/二/三/四键（修复原 `3key.js` 缺失 `fzLocal`/`tzLocal` 崩溃，确认 `_TZ3000_iui8ijiw` 为标准 ZCL 4 端点）、扩视/华宇 M9 八键 (`TS0601`/`_TZE200_cfy91tl6`、`_TZE200_i7bbxvok`)、老王 6 键无线随意贴 (`TS0046`)、扩视/华宇 24G 毫米波雷达（升级 Z2M 2.x `e.illuminance()`）、自研 SmartAgent `SA-LD2410C-V1-DEV` 完整 `0xFC10` ESM 驱动 (`smartagent_presence_v1.mjs`)、华宇/扩视 92DA 窗帘电机、扩视 40A-1P 智能空开、双色温灯驱动与 RGBCW 五路灯带的去重清洗与 Z2M 2.x/1.x 双格式渲染；全面移除过宽 `zigbeeModel` 劫持
  - **修复 4 项通用硬件簇推导 Bug 并补齐模板**：标准窗帘/照明识别优先于辅助 `manuSpecificTuya` (`0xEF00`) 簇且 `TS0501`/`TS0502` 优先判为 `light_cct`（涂鸦灯具自动生成 `tuyaLight` + `colorCapabilities`）；修复单键 `TS0726` 误生成 4 路假开关；新增 `tuya_wireless_scene` (`TS004x` 电池随意贴) 与 `presence_env_sensor`（保留 `m.occupancy()` 并按供电类型避免插电雷达误生假电量）；单路涂鸦开关补齐 `reporting.bind`
  - **Gitee 远端指纹库一键热更新 (`sync_z2m_preset_library`)**：默认对接 `aismarthome-release/z2m_converters/index.json`（支持自定义公网 HTTPS 源，无需重打 Docker 镜像）；仅限受信任 Web UI 触发，内置 SSRF / 跨源 / 重定向 / 体积上限防护，逐条执行 SHA-256 与 `validate_converter_code()` 白名单校验后持久化缓存至 `data_dir/z2m_remote_presets.json`
  - **旧版 `.js` / 涂鸦 IoT DP `JSON` 一键转 `.mjs` (`convert_z2m_external_source`)**：支持本地选文件或直接粘贴；离线自动去除 `createRequire`、将白名单 `require()` 转为原生 ESM `import`、清理未使用废弃导入（`develco`/`lumi`/`legacy`/`logger`）、升级 `illuminance_lux` 与 `tuyaMagicPacket()`、自动补齐缺失的 `TS0726_action` / `TS0726_switch_mode` / `utils`、剥离过宽 `zigbeeModel` 并支持覆写精确指纹；涂鸦 API Explorer 规格 JSON 离线解析生成 `tuyaBase({ dp: true })` + `tuyaDatapoints`，并可选 AI 语义优化
  - **弹窗工作台与专项回归测试 (`test_49`)**：弹窗新增实测指纹库状态栏与 Gitee 同步按钮、命中实测指纹徽章、下拉框实测指纹分组及可折叠 `.js`/DP JSON 导入清洗面板

## 0.3.24 (2026-12-06)
- **分层智能设备编组引擎升级 (`zigbee.py` / `gate.py` / `device_tools.py` / `base.py` / `orchestrator.py`)**：
  - **Zigbee2MQTT 原生硬件组播组 (`upsert_z2m_group` / `remove_z2m_group` / `list_z2m_groups`)**：`create_device_group` 新增 `mode` 参数（`auto` / `z2m` / `ha`，默认 `auto`）；当全员为 Z2M 设备且桥接在线时自动优先创建 Z2M 原生 Zigbee 群组（单帧硬件组播、毫秒级齐亮），支持直连 MQTT 按 `transaction` 等待 `bridge/response/*` 回执（鉴权拒绝自动回退 HA `mqtt.publish`，已发出但超时无回执明确返回失败以便 `auto` 无感降级）
  - **Z2M 成员精确增量 diff 与安全防护**：兼容 `bridge/groups` 与 `configuration.yaml`（含 `!include` 同目录符号链接越界防护、`devices:` 友好名反查 IEEE、未加引号的 64 位十六进制 IEEE 被 PyYAML 解析为整数的自动还原、`l1 ↔ 1` 端点归一化）；新建组若部分成员加入失败自动 `group/remove(force=true)` 回滚残缺组并降级为 HA 分组；更新时移除旧成员失败透出 `status=partial` 与 `failed` 明细；校验多路 Z2M 实体 `device_ref` 唯一性防止端点折叠
  - **Z2M 原生分组安全解散 (`delete_device_group`)**：新增可选 `force` 参数，兼容 Z2M `homeassistant.ts` 原生 `<id>_(light|switch|cover|fan)_<base_topic>` / `group_<id>_*` / `model=Group` 实体签名；支持按用户仅在 HA 侧修改的名称 (`name_by_user`) 匹配并反查 Z2M 权威原名发送删除指令；严格拦截任何含 16 位 IEEE 地址的物理 Zigbee 设备
  - **米家原生灯组自动识别与 BLE Mesh 引导**：对 `xiaomi_home` / `xiaomi_miot` / `xiaomi_miio` 灯组自动扫描同房间/同名已同步原生灯组，区分 `physical_or_mesh` 物理灯组与易出现状态滞后的 `virtual` 虚拟灯组并过滤编号单灯；无物理灯组时附带 2 步 BLE Mesh 物理灯组创建指引
  - **Matter 桥接/直连分级提示 (`classify_matter_entity`)**：依据 `via_device_id` 与父网桥信息区分 `bridged`（按 Aqara M3 高级桥接、欧瑞博智家、涂鸦、飞利浦 Hue 给出针对性建议）与 `native` 直连（保留 80ms 串行防 `code 204` 并说明 `matter.js` + Matter 1.6.1 Groupcast 双端条件）
  - **软件灯组 `0.4s` 自动缓亮过渡 (`should_inject_group_transition`)**：严格校验 `LightEntityFeature.TRANSITION` (bit `32`)，仅对软件灯组（排除 `platform=mqtt` 硬件组播实体与单灯）在未显式指定 `transition` / `flash` / `effect` 时自动附加 `0.4s` 过渡，同步覆盖实时 `call_service`（含 Matter 串行按成员精准注入）、场景串行脚本编译（尊重 `off + transition: 0`）与自动化 Matter 灯组展开
  - **意图路由补齐与专项回归测试 (`test_smart_device_groups.py`)**：补全「绑定为一组 / 绑成一组 / 合并为一组 / 群组 / 物理灯组 / 风扇组」首轮自动加载 `device_admin` 技能包；新增 8 组专项单元测试与审查回归用例（全量 **112/112** 项测试通过）

## 0.3.23 (2026-12-06)
- **华为原生网桥虚拟场景单击触发与改名/换房同步修复 (`huawei_bridge_worker.py` / `huawei_bridge.py`)**：
  - **修复华为虚拟场景按钮需按两次才触发的问题**：`turn_on` / `toggle` 激活 `scene.*` 或 `script.ai_scene_*` 后先上报 `on`，在 `0.8s` 自动复位 `off` 并于 `3.0s` 二次确认推送 `off`；当华为 App 卡片缓存停留在 `ON` 导致首按发出单独 `turn_off` 时，经 `0.25s` 合并窗口与全实体 `0.6s` 批量全关防误触校验（拦截小艺「关闭所有设备/开关」误触发）及 `1.5s` 防抖后直接首按触发场景并回推确认 `off`
  - **新增已注册设备改名/换房增量重推**：按 `sn` 追踪 `(dev_name, room_name)`，增量快照检测到已注册设备改名或调整房间时主动调用 `register_device_to_hilink(sn, 1)` 触发 C SDK 重新拉取名称与房间信息，并为新增及变更设备安排 `5s` / `15s` 延迟状态同步
  - **补齐代理实体边界行为与后台任务强引用**：为 `automation.*` 与墙壁开关灯 `switch.*` 代理补齐 `toggle` 支持，墙壁开关灯 `turn_on(brightness<=0)` 自动转 `turn_off`，`automation.*` 镜像透传 `unavailable`；网桥子进程与指令转发 `asyncio.Task` 均持有强引用防 GC 静默回收
- **欧瑞博点动继电器复位与云端会话任务加固 (`orvibo_tools.py` / `connector.py`)**：
  - 绑定或生效欧瑞博场景点动继电器时自动复位卡在 `on` 的回路 (`reset_relay_if_stuck_on`)；端到端模拟触发测试在 `turn_off` 与 `turn_on` 之间增加 `0.35s` 间隔，防止 MatterBridge 合并指令或返回 `code 204`
  - 为云端 `_schedule_save_sessions()` 后台保存任务补齐 `_bg_tasks` 强引用与完成回调清理
- **界面文案专业化打磨与回归测试 (`commissioning_ui.js` / `index.html` / `xiaoai_tools.py` / `test_bridge_security_fixes.py`)**：
  - 全面清理前端与工具文案中的不正式措辞，将交付体检条调整为「开箱交付体检 · 完成全部检查项即可交付使用」
  - 补齐华为虚拟场景单击与防批量误触、代理 `toggle` / `brightness=0` / 改名换房重推、欧瑞博点动继电器复位 3 组回归测试（全量 104 项测试通过）

## 0.3.22 (2026-12-05)
- **AI 引擎架构深度升级：技能域按需加载 + 本地极速快轨 + 不可信数据围栏 (`orchestrator.py` / `tools/base.py` / `context/engine.py` / `config.py` / `server.py`)**：
  - **环境感知工具剪枝与技能包按需解锁 (`TOOL_SKILL_PACKS` / `load_tool_pack`)**：默认仅加载高频核心工具，结合家中实际接入生态按需动态加载专业技能包，工具 Schema Token 开销降幅 ≥ 60% 且保持 KV-Cache 前缀稳定，大幅降低大模型响应延迟与调用成本
  - **⚡ 可选本地 L0 极速单控快轨（`<30ms · 0 Token`，`local_fast_control`）**：设置页支持一键开启，简单开关、调亮度/色温、空调调温、窗帘开合度、激活场景与恢复试光在本地毫秒级直达执行，复杂联动与排错自动交由大模型；多候选设备歧义时返回结构化一键点选消歧卡
  - **CaMeL 不可信设备数据围栏与参数边界温柔夹紧 (`adjusted_notes`)**：对来自外部设备名称/属性的不可信字符串执行围栏转义防提示词注入逃逸；超出设备范围的亮度/色温/温度参数自动温柔夹紧并回传调整提示
- **神经符号自动化冲突验证器 & 6 项确定性秒诊体检 (`safety/verifier.py` / `safety/gate.py` / `automation_tools.py` / `device_tools.py`)**：
  - **新增 `RuleGraphVerifier` 四类静态冲突校验**：草稿落盘前与自动化诊断时毫秒级检测「同触发相反动作（含数值区间相交判定）」「自激与跨规则触发-动作死循环（自动豁免带防回打保护的虚拟双控）」「同一物理面板按键手势争用」与「物理常识安全冲突（如烟雾/燃气告警关窗锁门、开窗强制制冷制热）」
  - **自动化 6 项确定性体检与一键修复建议 (`diagnose_automation`)**：结合 HA Trace 与规则图静态体检，一键输出可执行修复方案
  - **防误操作安全护栏**：对路由器/光猫/冰箱/鱼缸/总闸等关键负载的关闭操作自动升至 L2 确认保护，并增加批量开关半径保护与时光机一键回滚
- **前端模块化交付体验与 SQLite 并发加固 (`static/modules/commissioning_ui.js` / `minify_static.py` / `store/db.py` / `index.html` / `app.js` / `styles.css`)**：
  - **开箱 5 步交付绿灯体检条**：聊天顶部动态展示「接入设备 → 房间分区 → 城市日落校准 → 调试场景/联动 → 云端绑定交付」5 步进度，点一项直达处理，全部绿灯后自动收起；新增自动化 6 项秒诊一键修复卡与歧义点选消歧卡，构建脚本同步支持 `static/modules/*.js` 压缩与哈希防缓存
  - **SQLite 单线程异步写队列**：串行化落盘并保障读后写一致性，彻底消除高并发场景下的数据库锁冲突；新增 `test_architecture_upgrades.py` 与 HomeBench-CN 轻量边界评测套件（总计 101 项测试全通过）

## 0.3.21 (2026-12-04)
- **欧瑞博级高阶开关面板自动化引擎（可视化工作台 + AI 对话全栈落地，`panel_macros.py` / `gate.py` / `automation_tools.py` / `app.js`）**：
  - **全形态开关面板触发器 (`panel_button`)**：统一支持普通墙壁智能开关/灯控面板（`switch.*`/`light.*` 任意翻转 `on ↔ off`）、现代无线开关/转无线面板（`event.*` 按 `trigger.id` 隔离匹配单击/双击/长按）、Zigbee2MQTT 动作传感器（`sensor.*_action`）及按钮实体（`button.*`），全系自动免疫 HA 重启与掉线重连 `unavailable/unknown` 误触发
  - **🪟 单键窗帘循环（`开 → 停 → 关 → 停`，`bind_panel_curtain_control`）**：双引擎纯 HA 本地状态机，实时感应电机 `opening/closing` 毫秒级刹停，并按主窗帘幂等创建共享隐藏 `input_select.qing_curtain_*` 方向/行程记忆（多面板自动共享状态、兼容不上报运动状态的涂鸦/射频电机、半开自动反向、Endpoints 自动纠偏、Matter 多轨 80ms 串行防抖与零辅助器兜底）
  - **🎛️ 回路驱动场景开关 & 回路状态判断 (`bind_circuit_scene_switch`)**：支持「开关/灯具回路开=进场景、关=退场景（内置 500ms 防自激冷却，亦支持欧瑞博空载按键/小欧语音反向触发 HA 跨品牌场景）」以及「按下按键时以指定灯具回路亮灭作为分支判断」两种模式
  - **🎨 单键多场景循环 (`bind_panel_scene_cycle`)**：按单个按键在 2~6 个场景间循环切换并可选末尾附加「一键全关」档位，自动创建隐藏档位记忆实体且严格保留档位顺序
  - **🔀 通用可视化「如果…否则… (If/Else)」条件分支 (`create_conditional_automation`)**：支持按灯具/回路状态、日落天黑期间、跨午夜时间段或传感器数值二选一执行场景、开灯（含亮度/色温）、关灯或窗帘控制
  - **💡 单键智能总开/总关 (`bind_panel_master_toggle`)、🔄 跨品牌虚拟双控/多控 (`bind_virtual_multiway_switch`) 与 ✨ 面板按键指示灯反向同步 (`bind_panel_indicator_sync`)**：支持手机/语音关灯后墙面空载场景键指示灯自动同步熄灭与免布线跨品牌开关双向实时同步
  - **📱 HA 场景反向同步到欧瑞博 App / 小欧语音 / MixPad 面板 (`orvibo_tools.py`：`get_orvibo_sync_status` / `bind_orvibo_scene_relay`)**：欧瑞博 App 不支持导入第三方场景，改为借助经 MatterBridge 接入 HA 的空载回路中转——自动识别欧瑞博设备（含 `via_device` 网桥子设备）并优先推荐空载/虚拟回路，按回路生成确定性自动化 ID 防重复堆积；默认「点动复位」（激活 HA 场景约 1 秒后回路自动拨回关闭，可在欧瑞博 App 中反复点击同一场景），亦可配置退场场景实现「开=进场、关=退场」，并返回欧瑞博 App 中的分步操作指引
    - **AI 新建/抓拍场景自动同步欧瑞博**：家中有欧瑞博设备时，`create_scene` / `capture_scene_from_current` 自动选用名称带「空载/场景/虚拟」的空闲回路（绝不占用带灯负载回路），草稿卡片直接附带「📱 欧瑞博 App 配置说明」，确认写入后连带落地绑定（等待确认期间回路被占用时自动换回路）；无空载回路时给出准备指引；删除场景时自动清理孤儿绑定
    - **可视化「📱 欧瑞博场景同步」面板**：场景页顶部与每个场景卡片均可打开，支持选择场景/空载回路/欧瑞博场景名/退场场景、一键同步或生成草稿、查看每条绑定的配置说明、`▶ 模拟欧瑞博触发` 端到端测试与解绑（新增 `unbind_orvibo_scene_relay` / `test_orvibo_scene_relay`）
  - **工作台 100% 无损回显编辑**：全部 7 类高阶面板联动均编译为标准原生 HA 自动化并支持在可视化工作台重新打开无损编辑，工作台同步新增 7 个一键快捷模板与多选芯片控件
  - **高阶自动化防呆与确定性平滑更新**：单键总开/总关自动剔除面板按键自身防乒乓跳动；虚拟双控与指示灯同步实体自动去重；条件分支对门锁/阀门等高危或非法实体明确报错（不再静默降级）；6 类面板绑定均改用确定性自动化 ID，重复绑定同一按键与目标时平滑更新并保留回滚快照
- **新增 AI 对话式跨品牌设备分组（建灯组/开关组/窗帘组，`device_tools.py` / `gate.py`）**：
  - 单一 AI 窗口直接语音/文字创建、更新与解散 HA 原生分组（`create_device_group` / `delete_device_group`，不在页面堆叠多余弹窗），支持 Matter/米家/Zigbee 跨品牌混编并自动继承成员房间；同名分组重复调用自动平滑更新成员，严禁编入门锁/阀门等安防实体
  - **Matter 分组自动 80ms 串行防 code 204**：当分组包含 ≥2 台 Matter 设备（如欧瑞博 MatterBridge 多路射灯）时，通过轻主机实时控制（含同步 `toggle`）、场景编译（`script.ai_scene_*`）或自动化控制该分组均自动展开为带 80ms 间隔的串行调用，彻底避免并发掉灯
- **全国省/市/区县三级离线定位与日落校准升级 (`china_regions_data.py` / `location.py` / `location_ecosystem_tools.py` / `index.html` / `app.js`)**：
  - 内置全国 34 个省级行政区、391 个地级单元、2876 个区/县/旗标准 WGS-84 坐标与海拔离线库，支持前端三级联动选择、边界县域坐标精准反查与国内 IP 定位防误报
- **华为原生网桥与米家/小爱安全与稳定性加固 (`huawei_bridge.py` / `xiaoai_bridge.py` / `mijia_geek_client.py` / `location_ecosystem_tools.py`)**：
  - 华为鸿蒙智家原生网桥对 AI 可见（可查状态、在界面卡片生成 8 位 PIN 与触发同步），驱动锁定上游 commit `9033ac0` 并校验组件文件树 SHA-256；子进程环境变量改为白名单彻底隔离 `SUPERVISOR_TOKEN` 等密钥；网关侧指令转发增加门锁/安防/阀门/系统服务拦截；补齐 `script.ai_scene_*` 同步、改名/换房自动同步、PIN 失败显式报错与冷启动空快照防护；全界面与工具文案彻底去“华为 Matter”化，明确华为走内置原生 8 位 PIN 反向网桥并修复配网页华为卡片状态徽章实时读取原生引擎运行状态
  - 修复 HA 重载场景导致小爱误播报与重载米家集成重放历史虚拟事件问题；极客版写变量前校验是否关联门锁/阀门规则防绕过 L3 门禁；删除场景自动清理对应小爱语音触发与播报规则，重命名重绑自动复用原规则 ID

## 0.3.19 (2026-12-03)
- **新增「米家中枢网关 · 自动化极客版」加密直连 & 小爱音箱双向互通工作台 (`mijia_geek_client.py` / `xiaoai_bridge.py` / `xiaoai_tools.py` / `app.js`)**：
  - 支持通过 6 位登录码与小米中枢网关建立本地 EC-JPAKE + AES-128-GCM 加密会话（支持可变长 mbedTLS MPI 标量与内置 `cryptography` 硬件加速轮子），直连管理极客版图形自动化、变量、在线设备 MIoT Spec 及网关运行日志排错
  - 支持一键绑定「小爱语音虚拟事件 → 触发 HA 场景」与「HA 场景/自动化 → 小爱 TTS 主动播报」（确定性自动化 ID 防重复堆积，默认兼容 `xiaomi_home` JSON 数组格式）
- **云端远程访问与安全架构全面加固 (`main.py` / `connector.py` / `server.py` / `config.py` / `diagnostics.py`)**：
  - 修复 HAOS Supervisor 环境下仅监听 `172.30.32.1` 导致云端隧道点击「进入 SA」与家庭中继连接 `127.0.0.1` 拒绝的阻断问题（改为双监听 `172.30.32.1 + 127.0.0.1` 并动态读取端口）
  - 彻底移除 `sessions_cache.json` 向 HA `.storage` 明文镜像，改为本地密钥加密落盘且 `ops` 运维会话仅驻留内存（2h TTL）；修复解绑/吊销未清理 `bound_account.json`、云端源校验、WS 代理 `ClientWSTimeout`、HTTP 代理流背压与 30s 空闲回收
  - 为 `index.html` 增加 `Cache-Control: no-store` 响应头 + 前端版本漂移自动刷新与状态同步，根治升级后浏览器旧缓存界面错位；在云端弹窗补充 HA 侧边栏 `伴侣 (:8124)` 局域网 HTTP 混合内容说明
  - 补全 `/api/v1/ai-scenes/{id}/trigger` Fail-Closed L3 门禁与 `xiaomi_home` `*_execute_text_directive` 语音指令 L3 防绕过拦截；修复 NOAA 日出日落小时角符号反置（`location.py`）与诊断包脱敏范围
- **全栈稳定性与生态桥接深度修复 (`gate.py` / `scene_tools.py` / `zigbee.py` / `z2m_converter.py` / `onboarding_tools.py` / `huawei_bridge.py` / `ecosystem_bridge.py` / `launcher`)**：
  - 修复 `update_scene` 对串行/小爱播报场景的增量合并与 `test_scene` 播报保留；`SafetyGate` 穿透核验 `script.ai_scene_*` 实际动作不再误判普通多灯场景为 L3
  - 补全涂鸦官方集成 `QrCodeSelector` 扫码渲染、ZHA 在线网络协调器防 ASH RST、Z2M 启停等待桥接实体真实在线、Z2M 2.11+ `enable_external_js` SemVer 版本门控、ZHC v25+ TS0601 模板与 JS 导入白名单校验
  - 华为原生网桥新增子进程 `wait()` 回收 + 退避保活重启、先下载再停机热更新、软链接校验及精准墙壁灯控判定（防小艺关灯误关家电）；Matter Hub 修正官方商店 URL、补全 `local_api_password` BasicAuth 并消除 2.0.60 冗余重启
  - 前端修复入网兜底轮询工具名 `get_pairing_status`、HTTP 剪贴板降级、`.btn-xs` 与亮色主题对比度、弹窗异步竞态及 L3 `confirm_token` 闭环；加固 `libqing_netshim.so`、Rust 启动器与离线导出包运行时依赖

## 0.3.18 (2026-11-28)
- **彻底解决更新 / 重启 / 重装加载项后需重新登录配置云端远程访问的问题 (`connector.py` / `config.py` / `app.js`)**：
  - **云端浏览器登录态持久化 (`sessions_cache.json`, `0600`)**：原本云端账号会话 (`qing_cloud_sid`) 仅保存在容器内存中，每次更新加载项重启容器都会清空登录态导致「一键进入远程 HA」消失并重新弹出登录表单；现已加密落盘并延长有效期至 30 天，更新/重启后保持无感已登录状态
  - **已绑定主机自动自愈启用隧道 (`user_paused` 显式暂停区分)**：只要本地存在合法的已配对 Ed25519 设备证书 (`pairing_state == "paired"`) 且用户未手动关闭隧道开关，启动时无视 Supervisor `options.json` 默认 `cloud.enabled: false` 覆盖自动恢复启用远程直连隧道
  - **跨卸载重装双保险备份 (`/homeassistant/.storage/qing_ai_hub_persist`)**：在 HAOS Supervisor 环境下自动将 `remote_gateway` 设备证书与 `runtime_settings.json` 镜像备份至 HA 持久存储区，即使通过「卸载再重装」方式升级加载项也能在首次启动时 100% 自动无感恢复（主动点击「解绑注销本机」或云端吊销时同步彻底销毁备份）
  - **已绑定状态 UI 引导优化**：主机在线时卡片按钮更新为「☁️ 远程连接管理 (已绑定)」，未登录新浏览器访问时折叠可选登录框并默认匹配已绑定账号类型（家庭客户 / 经销商运维）
- **新增轻主机官方高清品牌图标 (`icon.png` + `logo.png`)**：为 Home Assistant 加载项商店列表页与加载项详情页同步配备圆角流光科技蓝紫渐变高清图标与横幅徽标，完美适配 HA 浅色与深色主题

## 0.3.17 (2026-11-27)
- **欧瑞博 / 多端点 Matter 网桥场景自动走 HA 串行脚本 (`script.ai_scene_*`) 替代原生并发 `scene.*` (`gate.py` / `scene_tools.py` / `server.py` / `huawei_bridge_worker.py` / `app.js`)**：
  - **彻底根治 Matter Server 9.x 并发 `commandRef` 导致的 `No command response (code 204)`**：新建或实景抓拍场景时，若检测到包含 ≥ 2 台 Matter 设备（如欧瑞博 MatterBridge 多路灯具），自动在 HA 侧编译为带 `80ms` 间隔与 `continue_on_error: true` 的串行脚本 (`script.ai_scene_*`)，并自动绑定房间归属与别名，无论在 HA 原生界面、AI 工作台、SA 云端还是华为智慧生活/小艺触发均 100% 稳定成功
  - **自动化多灯动作自动拆分串行**：在自动化中若单条动作同时下发 ≥ 2 台 Matter 设备（`target.entity_id: [...]`）或连续下发多条 Matter 动作，自动拆分为带 `80ms` 间隔的逐条串行步骤；历史旧原生 Matter `scene.*` 激活时亦主动切换串行下发不再触发并发报错
  - **全链路透明管理**：`list_scenes`、`get_scene`、`update_scene`、`test_scene`（现场试光微调）、`activate_scene`、`delete_scene`、SA `/api/v1/ai-scenes` 及华为智慧生活点动开关同步均无缝兼容 `script.ai_scene_*`，并在场景卡片标注「串行防204」标识

## 0.3.16 (2026-11-27)
- **Zigbee2MQTT 外部转换器深度升级与涂鸦 `TS0726` 复合开关面板适配 (`z2m_converter.py` / `onboarding_tools.py` / `app.js`)**：
  - **全面兼容 Z2M 2.11+ (`2.14.3`) 外部转换器加载机制**：彻底移除无法解析容器内依赖的 `createRequire(import.meta.url)`，全面改为原生 ES Module 静态 `import`；在「Z2M 未适配修复」弹窗顶部新增 **「⚡ 一键开启/关闭 `advanced.enable_external_js`」** 总开关按钮，下发转换器时亦自动写入开启并平滑重启生效
  - **新增涂鸦 `TS0726` 复合开关面板专用模板并修复多键全路联动串控**：支持 4 路继电器 + 2 路无线情景键（如 `_TZ3000_lnzln0v5`）及所有涂鸦 `_TZ3000_*`/`TS000x` 多键开关，完整内置 `tzOnOffScoped`（拦截无端点全局 `state` 写入防全开全关）、`tuya.modernExtend.tuyaBase()`、`tuya.modernExtend.tuyaOnOff({ switchMode: true, powerOnBehavior2: true })`、`commandTuyaAction`/`raw` 情景按键解析与 `tuya.configureMagicPacket` + 逐端点 `reporting.bind`
- **Zigbee 网关自动识别、配网自动拉起 Z2M、冲突一键修复与实时入网雷达 (`zigbee.py` / `onboarding_tools.py` / `app.js` / `index.html` / `styles.css`)**：
  - 修复端口 `6638`（XZG / SLZB-06 / TI CC2652P）驱动误判为 `ember` 的问题，新增主动 TCP 协议探测（Z-Stack `SYS_PING` / EZSP `ASH RST`）与 mDNS/`configuration_url` 地址解析
  - 已绑定协调器与新发现协调器彻底去重区分，右侧「Matter 配对 & 局域网自动发现」不再混入 `zha` 协调器
  - 修复 Z2M 停止时被 HA 残留 MQTT 实体误判为运行中的问题；点击「开启 120s 入网」时自动拉起已配置的 Mosquitto & Z2M 并确认就绪；新增 Z2M `configuration-adapter mismatch` 启动崩溃自动诊断与一键修复
  - 入网雷达新增 SSE (`pairing.started`/`progress`/`finished`) + 4 秒兜底轮询实时刷新，无需手动刷新页面即可看到新入网设备，并改版为固定高度可滚动的多列紧凑卡片布局
- **欧瑞博 MatterBridge 房间智能同步与场景弹性容错 (`engine.py` / `gate.py` / `db.py` / `huawei_bridge.py` / `device_tools.py`)**：
  - 支持实体级房间归属同步与 Matter 桥接设备房间名称自动推断，增强场景调用对 HTTP 204 的容错与安全门禁处理

## 0.3.15 (2026-11-27)
- **内置「Zigbee2MQTT 未适配设备 (`Unsupported`) 一键智能适配舱」(`z2m_converter.py` / `onboarding_tools.py` / `app.js`)**：
  - **自动扫描与硬件簇诊断**：自动解析 Z2M `database.db` 与 MQTT `bridge/devices`，精准提取未适配设备的 `modelID`、`manufacturerName`、端点数量与 ZCL 底层簇（`genOnOff` / `lightingColorCtrl` / `closuresWindowCovering` / `ssIasZone` / 涂鸦 `0xEF00`），并在快速配网页实时提示未适配数量
  - **双引擎零代码生成外部转换器 (`.mjs` / `.js`)**：内置 20 类高频标准簇与涂鸦 `TS0601` 品类模板（覆盖单开/多开墙壁开关、计量插座、调光彩光灯、窗帘电机、温湿度/水浸/门磁传感器、毫米波人体存在雷达、地暖温控器），同时支持结合 DP 点说明调用 AI 定制生成，并通过严格 Node.js 安全沙箱语法校验
  - **一键热挂载与随时回退**：自动写入 `external_converters/` 并通过 `zigbee2mqtt/bridge/request/converter/save` 热挂载及重新触发设备 Interview（兼容 Z2M 2.x 与 1.x），支持随时查看与一键卸载

## 0.3.14 (2026-11-26)
- **全面新增 X86_64 (`amd64`) 架构原生支持（覆盖 Intel N100/J4125 迷你主机、软路由、NAS 与 PVE/VMware/Unraid HAOS 虚拟机）**：
  - **华为「智慧生活」& 小艺引擎 X86 网卡自动桥接垫片 (`native/netshim.c` / `huawei_bridge.py` / `huawei_bridge_worker.py` / `Dockerfile`)**：内置原生 `libqing_netshim.so` 用户态兼容垫片，在采用可预测网卡命名（`enp*` / `eno*` / `ens*`）而无 `eth0` 的 X86 HAOS 主机上自动将活动局域网网卡无感映射为 `eth0`（无需宿主机手动创建 `macvlan`），同时校验 64 位 ELF `e_machine` 杜绝 `amd64`/`aarch64` 跨架构 `.so` 误加载
  - **Rust 安全壳 `qing-launcher` X86 物理机与虚拟机指纹增强 (`fingerprint.rs`)**：过滤 AMI/OEM 主板常见未烧录占位 UUID（`Default string` / `To be filled by O.E.M.` / `03000200-...`），新增主板 `board_serial` 与 NVMe 硬盘序列号回退采集，并兼容 PVE/VMware/Hyper-V 虚拟化网卡 `NET_ADDR_SET` 固定 MAC（不影响既有 ARM64 设备机器码）
  - **X86 虚拟空壳串口去噪与双架构构建导出工具链升级 (`zigbee.py` / `build_release.ps1` / `export_binary_addon.py`)**：自动过滤 X86 Linux 内核默认暴露的 32 个 `platform/serial8250` 空壳 `/dev/ttyS*` 槽位；支持 `build_release.ps1 -Arch amd64|arm64|all` 与 `export_binary_addon.py --platform linux/amd64` 一键构建导出 X86 商业零源码安装包

## 0.3.13 (2026-11-26)
- **修复「华为智慧生活设备同步 (`huawei_smarthome`)」组件下载 `HTTP 404` 问题 (`installer.py`)**：
  - 原社区仓库 `xiasi0/ha-huawei-smarthome` 已下线迁移，现已切换至最新活跃维护源 `duanyudan86/ha-huawei-smarthome`（`v2026.11.15`），并内置 `kosmo888/ha-huawei-smarthome`、`lwd333/ha-huawei-smarthome` 多仓库自动故障转移兜底
- **保留 Web UI 云端远程隧道开关与自定义主机名 (`config.py`)**：升级加载项或在 Supervisor 配置页修改其他项时，不再被默认 `options.json` 静默重置已绑定的云端远程开关与名称

## 0.3.12 (2026-11-26)
- **华为「智慧生活」& 小艺墙壁开关灯控（一开/二开/三开/四开）逐路拆分与灯具映射**：
  - **墙壁开关每一路灯控独立映射为华为灯具 (`pid="002"`, `huawei_bridge_worker.py`)**：自动将单火/零火一开、二开、三开、四开智能墙壁开关上的每一路继电器及多路灯光面板拆分为独立华为「灯泡/灯具」并保留各自的房间归属与中文名称（对仅写“左键/中键/右键”的通道自动拼接面板名），既支持 App 独立开关，也支持呼叫“小艺小艺，打开客厅主灯 / 关闭客厅所有的灯”而不误关电视/路由器智能插座 (`pid="008"`)
  - **辅助配置开关与面板指示灯智能去噪**：自动剔除 `entity_category: config/diagnostic` 及面板背光灯、指示灯、童锁、转无线开关、凌动模式、断电记忆等非照明子实体，并自动清理旧版残留空壳设备

## 0.3.11 (2026-11-26)
- **华为「智慧生活」& 小艺场景一键触发、自动化双向启停与房间完整跟随同步**：
  - **场景 (`scene.*`) 自动映射为华为点动开关 (`huawei_bridge_worker.py`)**：支持在华为智慧生活 App 一键点击或对手机/音箱喊“小艺小艺，打开<场景名>”直接触发轻主机跨品牌场景，触发后 1.2 秒自动复位回待命状态
  - **自动化 (`automation.*`) 自动映射为华为双向状态开关 (`huawei_bridge_worker.py`)**：实时反映轻主机自动化的启用/停用状态，支持在华为 App 或通过小艺语音远程开启/暂停任意自动化，并与 HA 侧状态双向实时联动
  - **房间归属 (`area_id`) 智能回填与入口统一 (`huawei_bridge_worker.py` / `app.js`)**：自动将实体级房间归属回填至设备与虚拟场景/自动化；统一品牌接入卡片与顶部跨生态卡片的华为桥接入口，新增「立即同步设备/场景/自动化」与分项勾选开关

## 0.3.10 (2026-11-26)
- **华为鸿蒙智家反向网桥大快照缓冲与真实 C SDK 深度适配 + 阿里云杭州 ACR 极速预构建分发**：
  - **修复多设备环境下子进程 `Separator is not found, and chunk exceed the limit` 崩溃 (`huawei_bridge.py` / `huawei_bridge_worker.py`)**：将主子进程 JSON-Lines IPC 管道缓冲上限从默认 `64 KiB` 提升至 `32 MiB`，支持数千个 HA 实体全量快照秒级同步
  - **深度对齐上游 `ha_hwhomebridge` `v1.0.0` 原生 API (`huawei_bridge_worker.py`)**：内置零外部依赖 `aiofiles` / `psutil` / `homeassistant.config_entries` / `er.async_entries_for_device` 兼容层，真实调用 `start_hw_hilink_bridge` 与 `PINManager.generate_pin()` 联动 C 侧 `OnPINQueryCB` 回调校验，自动为无 `device_id` 的独立灯具/开关/风扇合成虚拟设备并实时回传已注册设备数与绑定状态
  - **修复 HA 配置/选项向导 `[value, label]` 二元组下拉框参数校验报错 (`onboarding_tools.py` / `app.js`)**：兼容 `vol.In({...})` 序列化出的二元数组选项，消除 `['pin_binding', 'PIN绑定']` 格式报错
  - **切换阿里云杭州公开 ACR 预构建镜像分发**：国内轻主机安装与更新无需现场构建或跨境拉取底座，10 秒直拉完成

## 0.3.9 (2026-11-25)
- **轻主机 Debian 原生 `glibc` 底座升级、内置独立子进程华为桥接引擎与远程隧道并发修复**：
  - **轻主机容器升级为 Debian 12 Bookworm (`Dockerfile` / `tools/export_binary_addon.py`)**：彻底解决 HAOS Alpine (`musl`) 缺少 `ld-linux-aarch64.so.1` 导致华为 `libhilink_bridge.so` 无法加载的问题
  - **内置独立子进程华为鸿蒙智家反向网桥 (`huawei_bridge.py` / `huawei_bridge_worker.py` / `location_ecosystem_tools.py` / `app.js`)**：驱动热更新目录 (`/data/huawei_bridge/driver`) 与配对凭证目录 (`/data/huawei_bridge/storage`) 彻底解耦，支持无需重启 HA Core 的一键下载/在线热更新、8 位 PIN 码获取、网卡自检与实时子进程日志
  - **修复 HA 远程页面 HTTP 与 WebSocket 并发配额冲突 (`bf3fac3`)**：解决远程访问 HA 首页资源间歇性 503 问题
  - **修复 HomeKit 二维码拉取触发 Supervisor 认证刷屏报错 (`ecosystem_bridge.py`)**：优先使用本地离线 `X-HM://` 渲染并绕过 `supervisor/core` 代理直连本机 `127.0.0.1:8123`

## 0.3.8 (2026-11-25)
- **华为「智慧生活」& 鸿蒙智家双向同步向导增强与双仓（Gitee + GitHub）同步发布**：
  - **支持 Options Flow 自动接续与翻译 (`client.py` / `onboarding_tools.py` / `app.js` / `index.html`)**：针对已接入的单实例集成（如 `hwhomebridge` 鸿蒙智家反向网桥与 `huawei_smarthome` 华为设备同步组件返回 `single_instance_allowed` / `already_configured`），点击配置自动无缝拉起其 `Options Flow`（实体勾同步与 PIN 绑定向导），并同步加载 `options` 中文翻译词典
  - **组件下载多分支镜像容错与 HA 重启友好提示 (`installer.py` / `onboarding_tools.py`)**：补齐 `ghfast` / `gh-proxy` 的 `HEAD`、`main`、`master` 多分支归档回退通道；当 HA Core 正在重启或后台安装组件 Python 依赖返回 `502/503` 时给出清晰的中文等待指引

## 0.3.7 (2026-11-25)
- **修复 Home Assistant 2026 Supervisor 加载项商店在线构建镜像兼容问题**：
  - 移除已废弃的 `build.yaml`（原单段镜像名 `"python:3.12-alpine"` 在新版 Supervisor 正则校验下回退至无 Python 的 `ghcr.io/home-assistant/base:latest`，触发 `python3: not found`），改为在 `Dockerfile` 首行直接锁定 HA 官方国内直连多架构基础镜像 `ghcr.io/home-assistant/base-python:3.12-alpine3.21`（不受 `--build-arg BUILD_FROM` 覆盖），并启用 `PIP_BREAK_SYSTEM_PACKAGES=1` 与 `CMD []` 适配 Alpine PEP 668 与 `qing-launcher` 守护入口

## 0.3.6 (2026-11-25)
- **全量兼容原 SA 统一云端体系（云端零改动，双通道直达 + 家庭端接口兼容）**：
  - **「进入 SA」直达轻主机 AI 助手界面 (`connector.py` / `server.py` / `app.js` / `index.html`)**：
    - 云端门户 (`https://cloud.tuojiayi.com/customer` 与 `/maintenance`) 点击 **「进入 HA」** (`target="ha"`) 直达本机 Home Assistant (`:8123`)；点击 **「进入 SA」** (`target="sa"`, `https://sa-<public_id>.<support_domain>/`) 通过进程级一次性随机隧道令牌 (`X-Qing-Tunnel-Token`) 直达本机「轻主机 AI 助手」工作台 (`:8099`)，同时支持 HTTP、长连接 SSE (`/api/v1/events`、`/api/v1/chat`) 与 WebSocket，无需先登录 HA 即可在外网直接使用 AI 助手
    - 本地云端管理弹窗同步提供 **「远程进入 HA」** 与 **「远程进入 AI 助手 (SA)」** 双通道一键新窗口启动按钮
  - **100% 兼容 SA 云端家庭端远程中继协议 (`type="request"` / `policy.py` 白名单)**：
    - 完整实现并对齐原 SA 家庭端契约白名单接口：`GET /api/v1/dashboard/summary`、`GET /api/v1/system/status`、`GET /api/v1/devices`（含 `projection=device_directory.v1` / `device_detail.v1` 与 `action_descriptors`）、`GET /api/v1/rooms`、`GET /api/v1/ai-scenes`、`POST /api/v1/ai-scenes/{scene_id}/trigger`（严格限定 `scene` 域并记录审计日志）、`GET /api/v1/events/recent` 与 `GET /api/v1/energy`，本地二次执行请求体 64 KiB、响应体预算与并发读限流校验，拒绝一切越界路径
    - 同时兼容 `/remote-gateway/{status,pairing/start,pairing/poll,revoke-local}` 原生本地配对接口与页内一键绑定 / `/bind#<pairing_code>` 扫码双绑定路径

## 0.3.5 (2026-11-25)
- **统一云端账号体系与零公网 IP 远程直连 Home Assistant 隧道（兼容 `https://cloud.tuojiayi.com`）**：
  - **共用云端账号与角色权限管理 (`connector.py` / `server.py` / `db.py` / `orchestrator.py`)**：
    - 对接 `POST /v1/auth/login`（家庭客户登录）、`GET /v1/account`（当前账号资料）、`PUT /v1/account/password`（修改密码）、`POST /v1/ops/login`（平台/经销商/运维人员登录）与 `GET /v1/ops/context`（运维角色及经销商成员归属）
    - 登录态 Bearer 令牌严格仅驻留本地进程内存（前端仅持 `HttpOnly` + `SameSite=Lax` 会话 Cookie，永不落盘或下发浏览器）；对话会话 (`chat_sessions.user_id`) 与安全审计日志统一关联云端 `user_id`，家庭成员 (`member`) 与户主/运维 (`owner`) 权限实时联动安全门禁
  - **零外部 C 依赖 Ed25519 X.509 证书链校验与直连 HA 加密隧道 (`connector.py` / `config.py`)**：
    - 内置纯 Python RFC 8032 Ed25519、PKCS#8/SPKI PEM 与 X.509 v3 DER 证书链验证器（无需额外 C 依赖，保持 25 个 `.so` 模块与 100% 离线打包体积）；支持页内一键家庭/经销商交付绑定与 `/bind#<pairing_code>` 扫码绑定
    - 建立出站 `wss://cloud.tuojiayi.com/v1/gateway/connect` 挑战签名隧道，直接将 `target="ha"` 的 HTTP 与 WebSocket 流量（含 >48KB 大帧自动分片重组）转发至本地 Home Assistant Core（无需独立 SA 中间层）；若在云端门户误点「进入 SA」，自动返回中文引导页提示点击「进入 HA」；收到云端 `revoke` 或 `4401`/`4403` 时立即销毁本地私钥并停止重连
  - **前端云端远程访问与账号工作台 (`index.html` / `app.js` / `styles.css` / `ecosystem_bridge.py`)**：
    - 顶栏新增云端状态胶囊按钮，快速接入中心新增「云端统一账号与手机远程访问 HA」卡片与配置弹窗（支持客户/经销商双模式登录、在线改密、一键绑定/解绑、签发单次票据一键外网打开 HA），并更新苹果 HomeKit / 华为生态桥接指引说明

## 0.3.4 (2026-11-24)
- **两轮全量深度审查闭环修复与移除虚拟测试沙箱（正式物理设备交付版）**：
  - **彻底移除测试期虚拟沙箱 (`qing_sim_lab` / `sim_tools`)**：删除模拟集成、沙箱工具及前端沙箱控件，成品二进制包实现 **100% 零业务 `.py` 源码文件**；历史旧机若残留空闲 `custom_components/qing_sim_lab` 目录将在启动时自动无感清退
  - **诊断中心、脱敏引擎与云端上报安全加固 (`diagnostics.py` / `net.py` / `server.py` / `app.js`)**：
    - 修复前端「实时运行日志」因 `log_tail` 字符串/数组类型判断不一致导致恒显示为空的问题，并修复 `pending_confirmation` 草稿调用在审计面板误标黄、`.seg-tabs` 样式冲突及缺失 `.chip-meta` / `--text-muted` 样式问题
    - 封堵 `upload_diagnostic_bundle` 的 HTTP `307` 重定向协议降级 SSRF、公网域名重绑定至 `127.0.0.1`/局域网（启用 `public_wan_only=True`）及响应体无上限读取风险；补齐 `recent_sessions.json` 中 `tool_calls`、混合单双引号密码、URL 内嵌账密、独立 JWT 与 HomeKit 8 位 PIN 的递归脱敏
    - 收紧 `POST /api/v1/diagnostics/client_error` 权限与 `context` 4KB 上限，将诊断 `.zip` 构建移入后台线程执行避免阻塞事件循环
  - **时光机恢复保护、AI 编排协议与设备/Zigbee 控制修复 (`gate.py` / `orchestrator.py` / `device_tools.py` / `zigbee.py` / `main.py` / `license.rs`)**：
    - 修复时光机「清理失效记录 (`mode="stale"`)」误删所有未回滚的“删除场景/自动化”恢复快照的缺陷
    - 修复对话达到 `MAX_TOOL_ROUNDS` 收尾总结在 DeepSeek / OpenAI 严格网关下报 HTTP 400 的消息序列问题，以及流式并行 `tool_calls` 同 `index` 重映射后续参数分片错位问题；修复删除流式会话竞态与停止容器时 `/api/v1/events` 长连接阻塞 `on_cleanup` 的问题
    - 支持 `call_service` 自动解析中文房间名及房间别名 `target.area_id`；打通全链路房间 `aliases` 检索；修复 Zigbee TCP 协调器首字节分包误判、在线网关探测发送 `ASH RST` 干扰及 `6638` 端口 EFR32 mDNS 主机名丢失误配问题
    - 修复配置页非法 `log_level` 持久化崩溃循环、Rust `qing-launcher` 多字节 UTF-8 字符串字节切片 Panic 及 `Dockerfile` / `build.yaml` `BUILD_FROM` 声明顺序

## 0.3.3 (2026-11-23)
- **全库函数签名与跨层接口契约终审收口**：
  - **修复前端 SSE 回调拼写不一致**：修复 `app.js` 在收到 `change.applied` / `change.rolled_back` 事件时调用 `loadScenesAndAutos()`（应为 `loadScenesAndAutomations()`）导致「场景与自动化」页不自动刷新的问题，并同步对齐 `index.html` 首屏静态版本占位符
  - **支持自动化/场景房间重置回「全屋通用」**：修复可视化工作台及 `update_automation` / `update_scene` 将已绑定房间的规则改回「全屋通用」（空字符串）时未向 HA 实体注册表清空 `area_id` 的问题
  - **补齐工具 JSON Schema 与非 UI 脱敏守卫**：为 `update_automation`（`area`）、`update_scene`（`icon`/`aliases`）、`capture_scene_from_current`（`domains`/`aliases`）、`search_entities`（`device_classes`）、`create_script`（`fields`）及 `stop_pairing`（`protocol`）补齐参数声明；为 `submit_flow_step` 与 `sync_huawei_bridge_cache` 补齐受信任 UI 通道保护与敏感字段脱敏
  - **Rust `qing-launcher` 隔离与自动回退完善**：子进程改用 `python3 -I -B -u` 完全隔离模式（免疫 `PYTHONPLATLIBDIR` 等外部环境变量干扰）并将 `stdin` 置为 `Stdio::null()` 消除交互式 TTY `SIGTTIN` 挂起风险，10 秒超时按 `-pid` 清理整个子进程组，OTA 静态校验失败时支持自动回退 `previous.txt`

## 0.3.2 (2026-11-22)
- **AI 主机外网隧道全兼容与 18 项深度审查闭环加固**：
  - **外网穿透隧道兼容与多层写接口防护（`server.py` + `app.js`）**：
    - 支持 AI 主机云端设备域名隧道 / FRP `host_header_rewrite` / 非标端口反代访问：优先信任浏览器 `Sec-Fetch-Site: same-origin` 同源证明与前端自定义请求头 `X-Qing-Client: webui`（强制触发跨域 CORS 预检阻断），同时严格拦截 `Sec-Fetch-Site: same-site`/`cross-site`、`Origin: null` 及所有携带非 `application/json` `Content-Type` 的 HTML `<form>` 写请求（含空请求体），修复畸形 IPv6 `Origin` 头导致的 500 异常
    - 兼容前置 SSO 反代自定义 `X-Remote-User-Groups` 组名，防止已通过 `panel_admin: true` 校验的管理员被误降级锁死；支持局域网免密本地模型（Ollama / vLLM）留空 API Key 直接对话；删除流式会话时立即中止对应后台 LLM 任务
  - **华为 Matter 与苹果 HomeKit 跨生态桥接稳定性升级（`ecosystem_bridge.py` + `app.js`）**：
    - 消除已装 `3fd9e6b0_hamh` (`v2.0.60`) 下的无效直连多地址轮询与启动预热锁阻塞（耗时从 >60s 降至秒级返回 Ingress 通道），新建 Matter 网桥自动选取空闲端口（默认 `5542` 起，避开官方 `core_matter_server` 占用的 `5540`）并自动修复端口冲突网桥，前端补齐 Ingress 建桥异常透出
    - 修复已绑定苹果 HomeKit 条目仍合成失效二维码或跨条目串用配对通知、以及未重置配对时误弹“二维码已就绪”提示的问题
  - **Rust `qing-launcher` 优雅停机、硬件指纹与离线打包加固（`supervisor.rs` / `ota.rs` / `fingerprint.rs` / `export_binary_addon.py`）**：
    - 修复信号处理双重发送 `SIGTERM` 打断 Python `on_cleanup` 导致 `code=143` 退出及 PID-1 `waitpid(-1)` 竞态误回滚 OTA 的问题；锁定 OTA `release_root` 顶层白名单防 `sitecustomize.py` 注入，剥离 `LD_LIBRARY_PATH` 并传入 `python3 -s` 与锁定 `DATA_DIR`
    - 硬件指纹仅采纳板载焊接 `eMMC`（`device/type=MMC`，排除外插 TF 卡）与内核永久 MAC `perm_addr`，提升 `amd64` `eno*`/`ens*` 有线网口优先级并降权 USB 网卡；离线导出包按架构自动隔离 `wheels` 镜像、收敛单架构 `config.yaml` 并补齐 `translations/en.yaml`
  - **安全门禁、时光机纯数据库清理与沙箱状态同步（`gate.py` / `client.py` / `db.py` / `sim_tools.py` / `ids.py`）**：
    - 时光机「清理失效记录」严格限定为纯本地数据库清理（不再触碰线上 HA 规则），区分 HTTP `404` 与瞬时 `5xx`/超时防误删回滚点，并覆盖已删对象的 `update_*` 记录；WS 闪断重连窗口对非可信通道回滚实行 Fail-Closed，扫描 `!secret` 标签与列表型场景实体；清除虚拟测试设备后实时推送 `draft.updated` SSE 灰化聊天残卡，审计日志补齐 Matter 驼峰配对码脱敏

## 0.3.1 (2026-11-21)
- **全量深度代码与商业化安全壳审查加固（22 项闭环修复）**：
  - **Rust 商业化安全壳 (`qing-launcher`) 与离线二进制分发加固**：
    - `fingerprint.rs`：修复无硬件特征回退分支读取 `/dev/urandom` 无上限阻塞导致容器无法启动的致命缺陷（改为定长 16 字节 `read_exact`），并严格校验 `/sys/class/net/<iface>/device` 物理网卡符号链接且排除 `02:42:` 容器虚拟 MAC，确保设备指纹 100% 稳定绑定宿主机物理硬件
    - `ota.rs` / `license.rs` / `supervisor.rs` / `main.rs`：OTA 包验签升级为递归统计完整目录树 SHA-256（拒绝软链接、校验 `arch` 与 `min_launcher_version`、启用 `verify_strict` 防签名延展性），`enforced` 授权模式强制锁死 `/data` 目录并剥离 `PYTHONSTARTUP`/`PYTHONHOME`/`LD_PRELOAD` 注入环境变量，补齐 PID 1 孤儿僵尸进程回收、修复 `SIGTERM` 竞态窗口并将 OTA 自动回退级数提升至 3 级（`current -> previous -> builtin`）；`license_tool.py` 新增 `ota-sign` 子命令
    - `export_binary_addon.py` / `minify_static.py` / `Dockerfile`：导出的商业零源码二进制安装包内置预下载 `aarch64` Python wheels（`--no-index --find-links`，客户盒子零公网依赖、零明文 HTTP 风险），静态资源自动注入内容哈希防缓存陈旧
  - **Ingress 单管理员门禁、CSRF/SSRF 防护与 SafetyGate L3 收口**：
    - `config.yaml` / `server.py` / `config.py`：显式声明 `panel_admin: true` 并结合 `X-Remote-User-Groups` 纵深校验管理员/成员/访客权限，拦截跨站 `Sec-Fetch-Site: cross-site` / `Origin` 与非 `application/json` 表单 CSRF 请求，拦截大模型 `base_url` 指向 `supervisor` / `172.30.32.0/23` 的内部控制面 SSRF，修复 `EventBus` 20s 心跳超时导致 SSE 事件流退订断连的缺陷及流式期间孤儿草稿重复恢复竞态
    - `gate.py` / `db.py`：回滚覆盖或删除 HA 现网规则前实时拉取现网配置复核 L3 风险（防借旧 L2 记录回滚抹除后期人工升级的安防规则），补齐 `xiaomi_home`/`esphome`/`automation.turn_on`/`homeassistant.set_location` L3 判定，豁免 `sun` 触发器 `event: sunset` 字段误报，按 `device_id` 配对合并前后型号保护真实设备记录，支持两趟清理「虚拟测试场景 + 调用该场景的测试自动化」
  - **HA 集成、跨生态桥接与前端体验完善**：
    - `client.py` / `engine.py` / `ecosystem_bridge.py`：新增兼容 `!secret`/`!input`/`!include` 的 `_HASafeLoader`，删除场景/自动化/脚本后自动清除 HA 实体注册表残留的 `restored: true` 僵尸项，分块校验完整 `</svg>` 读取 HomeKit 配对二维码并支持 Options Flow 更新同步品类，支持华为 Matter 网桥 `PUT` 动态更新过滤品类；前端补齐流式切会话 `AbortController`、弹窗 Promise 清理与移动端 `100dvh` 适配

## 0.3.0 (2026-11-20)
- **修复测试设备/场景清理后时光机回滚残留及点击回滚报 `HA 接口返回 400: Resource not found` 的问题**：
  - **一键清除测试沙箱全链路无痕清理**（`sim_tools.py` + `db.py`）：`cleanup_test_devices` 清理虚拟测试设备、测试场景与测试自动化（含结合 `sun.sun` 与虚拟传感器的纯测试联动）时，同步清理 SQLite `changes`（时光机变更记录）、`drafts` 与 `snapshots` 中的纯测试记录，同时完整保留真实物理设备的变更记录
  - **幂等容错回滚**（`client.py` + `gate.py`）：回滚新建场景/自动化/脚本或已卸载设备的批量整理时，若目标已在 HA 侧被提前删除（HA 返回 `400: Resource not found` 或 `404`），自动按幂等删除成功处理并标记为已回滚，不再抛错卡死
  - **时光机面板新增清理控件**（`server.py` + `index.html` + `app.js`）：新增 `🧹 清理失效记录`（一键清除已回滚及目标已删除的残留项）、`🗑 清空` 与单条记录右侧 `✕` 移除按钮

## 0.2.9 (2026-11-20)
- **最终轮全面审查收口加固**：
  - **场景 L3 门禁彻底对齐与防 500**：`gate.py` 将 `assess_scene_risk` 与 `apply_entities_live` 统一复用 `_entity_touches_high_risk`（封堵借场景重放停用 `automation.*` 或触发 `script.*`/`group.*` 绕过 L3 门禁），兼容手写 `scenes.yaml` 字符串简写，并将 `confirm_token` 的 `secrets.compare_digest` 升级为 UTF-8 字节对比以消除非 ASCII 字符 500
  - **配置容错与跨生态缓存收口**：`config.py` 提前 `reload()` 的非 dict 节规范化与 `provider` 字符串校验，并修复 `base_url: null` 误清 `api_key`；`ecosystem_bridge.py` 校验 `_last_working_ing_prefix` 必须属于当前会话有效候选前缀且在 `json.loads` 成功后再落缓存
  - **工具与运行时细节完善**：`device_tools.py` 前置域白名单校验并为停用安防实体保护补齐实体注册表 `device_class` 回退；`scene_tools.py` 的 `capture_scene_from_current` 补齐 `area`/`domains` 类型校验；`net.py` 捕获非法 IPv6 URL 的 `urlparse` 异常；`engine.py` 防御非序列实体能力属性切片；`main.py` 在 `ha.close()` 后补取消防抖刷新任务；`installer.py` 动态引用 `__version__`
  - **前端最终细节收口**：`app.js` 补齐 `renderDraftCard` 对 `create_script` 的互斥判定、拒绝 `_canRepresent*InVb` 中非 plain object 的模板 `data`/`target`、`addVbTriggerRow`/`addVbConditionRow` 按过滤后首实体匹配状态下拉、补齐 `#flowModal`/`#dialogModal` 代际防串台与会话/设置异步异常捕获；`styles.css` 修正浅色主题 3 处文本对比度

## 0.2.8 (2026-11-20)
- **第 4 轮全面核查收口加固与回归修复**：
  - **封堵 L3 草稿降级与权限门禁残留绕过**：
    - `scene_tools.py`：`test_scene` 禁止修改 `delete` 场景草稿与 `L3` 高危场景草稿、禁止降级已有 `L3` 风险等级，并对返回给模型的 `updated_draft` 统一剥离敏感确认令牌
    - `gate.py`：`homeassistant.turn_off`/`toggle` 指向 `automation.*`（含经 `group.*` 间接包含）及非字典模板 `target`/`data`/`data_template` 一律升级为 `L3`
    - `device_tools.py`：`call_service` 拦截非 UI 通道通过 `script.turn_on/off/toggle` 传入 `group.*` 等非 `script.*` 实体绕过逐个脚本扫描
    - `config.py`：封堵 `custom` 服务商先清空 `base_url` 再切换新地址分两步绕过自动清空旧 API Key 的漏洞，并校验 `/settings` 字段类型防配置损坏
    - `orchestrator.py`：`custom` 服务商未填 `base_url` 时直接阻断提示配置错误，避免将自定义密钥发往通义千问默认地址
  - **修复 3 处 v0.2.7 回归与边界健壮性**：
    - `zigbee.py`：修复 ZHA 发现流（`discovery_flow_id` 且无 `port_hint`）因空 `port` 误报 `INVALID_PARAMS` 的回归，并在诊断读取损坏 `configuration.yaml` 时安全容错
    - `ecosystem_bridge.py`：缓存首个成功的 Ingress API 前缀 `_last_working_ing_prefix`，修复 `POST` 建桥未走工作前缀导致 404 的回归；`location_ecosystem_tools.py` 同步校验 `comm.qrCode` / `bridge.qrCode` 必须符合 `MT:` 格式
    - `server.py` / `engine.py` / `db.py` / `main.py`：校验 `session_id` 字符串类型、统一 `apply_draft_handler` 使用 `_read_json_dict`、优化设备实体索引签名为 $O(1)$ 采样、清理退出时防抖刷新任务并避免吞掉 `CancelledError`
  - **前端可视化编辑器与交互细节收口**：
    - `app.js`：`renderDraftCard` 改为优先依据 `payload.kind`/`tool_name` 互斥识别卡片类型（修复名称含“场景”的自动化误判）；收紧 `_canRepresentSceneActInVb`/`_canRepresentDeviceActInVb` 顶层键白名单、服务域与实体域一致及空调参数完整性（防止 `homeassistant.turn_off` 对 `group.*`、未知场景或带 `enabled: false` 的动作失真）；修复 `applyVbQuickTemplate` 重置 `extraMeta`、空 `binEid` 回归与非 `light.*` 附加亮度问题；修复延迟字符串拼接与负数输入、关闭 L2 二次确认时的 UI 直达反馈、跨生态弹窗竞态防护、中文输入法 IME 回车防护与异步点击异常捕获

## 0.2.7 (2026-11-19)
- **第 3 轮对抗性深度审查全量加固**：
  - **封堵密钥回灌与配对码泄露**：修复 [config.py](app/config.py) 在 Web UI 切换服务商/接口地址或显式清除密钥后 `reload()` 被 `options.json`/环境变量旧密钥回填覆盖的漏洞；`get_ecosystem_bridges_status` / `setup_apple_home_bridge` / `setup_huawei_bridge` 对非 UI 通道全面脱敏 HomeKit PIN 与 Matter 配对码并禁止 AI 桥接门锁/安防设备；`submit_or_apply`、`orchestrator.py` 与 `cloud/connector.py` 彻底剥离发往 LLM、云端和聊天表的 `confirm_token`
  - **封堵 L3 门禁高级绕过与单轮自批**：`SafetyGate` 全面拦截 `scene.apply`/`scene.create` 模板 `entities` 与 `snapshot_entities`、`data`/`data_template` 广域目标、`entity_id: "all"`、`event` 发射动作、`zha`/`zwave_js`/`matter`/`recorder`/`pyscript` 等底层高危域、`automation.turn_off`/`toggle`/`reload`，并对 `scene.*`/`group.*` 执行忽略大小写递归展开与 Fail-Closed 校验；`orchestrator.py` 禁止单轮对话内自批刚生成的草稿；`call_service` 封堵 `entity_id` + `area_id` 并集目标绕过；`delete_automation`/`delete_scene`/`update_*` 同步审查原配置 (`before`) 风险，`delete_area` 与 `configure_zigbee_gateway` 限制为受信任人工 UI 操作，禁止 AI 停用安防实体或关闭高危自动化
  - **HA / Zigbee / 安装器 / 跨生态与基础层加固**：`zigbee.py` 封堵 `skip_tcp_check=True`、十六进制 IP（`0x...`）、公网域名、非 RFC1918 保留段与 DNS Rebinding（落盘直写已校验 IP），校验本地串口白名单与 `discovery_flow_id` 必须为 `zha`，修复 Z2M 2.x 写回覆盖 `!include`、空选项覆盖与 `_YamlTaggedScalar` JSON 序列化 500；`installer.py` 启用逐跳 HTTPS+可信域名白名单重定向校验、校验 `manifest.json` 的 `domain` 一致性并将目录计入条目上限防 inode 炸弹；`ecosystem_bridge.py` 加固 `pairingqr` 路径与禁重定向、升级 `sync_huawei_bridge_cache` 为 `owner` + `MT:` 格式校验、避免非幂等 `POST` 重复建桥、脱离请求 `ContextVar` 启动后台拉镜像任务并兼容 Supervisor 2026 `/apps`；`client.py` 强制 WS 握手 `auth_required`；`location.py` 钳位对跖点计算避免 `ValueError` 500；`sim_component` 支持 `EFFECT_OFF` 与数值型 `binary_sensor`
  - **事务一致性与并发稳定**：`db.py` 合并 `complete_draft_apply` 单事务提交、`claim_draft_applying` 原子返回最新草稿消解 TOCTOU、统一守卫 `expire_draft_if_pending` 与过滤过期 `list_drafts`；`engine.py` 在 `refresh_all` 窗口保留实时 `state_changed` 事件、加锁防抖设备注册表更新并全面防御脏 HA 实体属性；`ids.py` 线程安全化 `new_ulid()`、修复 `safe_int`/`safe_float` 的 `Infinity`/`bool` 边界并统一 `safe_str`/`safe_str_list` 防参数 500；`server.py` 统一校验 JSON 请求体并限制后台 SSE 队列上限；`main.py` 退出时先等待后台任务取消再关闭数据库
- **前端严重交互与编辑器保真修复**：
  - 提升 `#dialogModal` 层级（`z-index: 100` 并移至弹窗最末），彻底解决可视化编排保存 L3 自动化与苹果家庭重置时二次确认框被遮挡死锁的问题
  - 为自动化可视化编排器补全 trigger/condition/delay/scene 的严格无损可表达性校验（不再反转白天 `sun` 条件、不再把秒级/模板 `delay` 改成 5 分钟、保留顶层 `variables`/`max`/`description`、支持 `button.press` 与 `valve.*` 控件），修复 `update_automation` 草稿缺失 `automation_id` 与设置页未配密钥误报红色告警回归
  - 强化 `safeHref`/`safeImageSrc` 拦截 `/\` 与控制字符 WHATWG 协议相对绕过，优化设备筛选互斥、重命名保留筛选、华为轮询串行化与弹窗代际防串台、SSE 断线重连刷新会话与中文 IME 回车防护

## 0.2.6 (2026-11-19)
- **回归修复与对抗性安全加固（Fail-Closed 深度防御）**：
  - **修复外网报错回归缺陷**：修复 `orchestrator.py` 在大模型外网异常分支调用 `diagnose_wan_client_error` 时参数顺序颠倒且缺失 `await` 的严重回归，并按当前会话过滤待确认草稿提示、避免工具长输出被截断为非法 JSON
  - **全链路通道/角色默认拒绝 (Fail-Closed)**：统一 `TRUSTED_UI_CHANNELS = {"local_ui"}` 白名单，`ToolRegistry.call()` 对空串/大小写变形/未知通道一律拒绝调用 `expose_to_llm=False` 工具，缺失 `role` 统一降级为 `"guest"` 并下传至处理函数（封堵 `get_ecosystem_bridge_status` 未带角色时泄漏 HomeKit/Matter 配对码、非 UI 重置苹果配对、非 UI 回滚高危变更及非 UI 删除虚拟组件驱动等绕过）
  - **封堵 L3 安全门禁变形绕过**：在 `SafetyGate` 风险扫描前先做动作/触发归一化并保留 Jinja 模板原大小写，独立扫描 `action`/`service`/`service_template`、识别 `{%` 控制块及 `mqtt`/`hassio`/`shell_command`/`rest_command`/`python_script`/`script`/`automation.trigger`/`homeassistant.restart|stop` 与按 `area_id`/`floor_id`/`label_id`/`device_id` 广播控制；`test_scene` 在写库和推送 SSE 前拦截 L3 实体；`call_service`/`run_script`/`trigger_automation` 对非 UI 通道执行失败默认拦截
  - **消除安装器、Zigbee SSRF 与跨生态桥接风险**：`installer.py` 改为按实际解压写入字节流式校验并拒绝符号链接与非 HTTPS 重定向降级；`zigbee.py` 解包 `::ffff:*` IPv4-mapped IPv6、拦截 `supervisor.`/`core-*`/短数字 IP/公网 IP 并对主机名先解析校验再直连已校验 IP 防止 DNS Rebinding；收窄 `!secret` 去引号正则并保护顶层 `!include` 段；`ecosystem_bridge.py` 默认 HomeKit 桥接剔除 `lock` 门锁、仅管理 `bridge` 模式条目并修复重置删除失败时重复建桥的问题，Matter 本地插件默认 `allow_local_access: false`
- **稳定性、并发与前端体验修复**：
  - 数据库启动自动恢复崩溃遗留的 `applying` 草稿与半回滚记录，`apply_draft`/`rollback_change`/`discard_draft` 全面原子化并清理 `chat_messages` 历史上限；`ContextEngine` 引入 `device_id -> entities` 索引消除 $O(N^2)$ 扫描并防止高频事件防抖丢刷新；`config.py` 修复 `https -> http` 降级未清旧密钥与 `options.json` 空串覆盖 UI 密钥问题；`net.py` 改用 `secrets` 生成 DNS 事务 ID、循环读取完整 DoH 响应并限制 DNS 缓存上限
  - 前端修复 `safeHref`/`safeImageSrc` 拦截 `//` 协议相对链接及 `qrImg.src` 校验、弹窗样式类 `.modal-wide`、`.tool-trace-bar` 样式拼写、切换服务商清空旧密钥提示、Tab2 自动化动作测试拉取完整配置校验高危、可视化编辑器严格字段白名单保护、手动定位默认值及华为安装进度轮询定时器泄漏

## 0.2.5 (2026-11-19)
- **全模块安全加固（HA Ingress 专属隔离与人机权限分离）**：
  - **强制 HA 内部运行隔离**：在 HAOS 环境下优先仅监听 `hassio` 内部网桥地址（`172.30.32.1`），并由最外层中间件强制校验请求来源必须为 HA Supervisor Ingress（`172.30.32.2`），彻底封堵局域网外部直连 `:8099`；本地开发模式默认仅监听 `127.0.0.1` 回环；`ingress_session` 升级为单请求 `ContextVar` 隔离
  - **封堵 AI 自确认与高危绕过**：废除固定确认口令，升级为每份 L3 草稿独立签发一次性加密令牌且禁止大模型通道提交确认；`ToolRegistry` 强制拦截 `expose_to_llm=False` 工具调用与未知角色；补全 Device Action、`homeassistant.*`、模板服务与场景高危实体的 L3 风险识别；拦截 `install_custom_component` 自定义仓库越权安装并新增解压炸弹防护
  - **防止密钥外泄与隐私落盘**：切换大模型服务商或修改接口域名但未重填密钥时自动清空旧密钥；审计日志自动递归脱敏密码、令牌与验证码
- **数据保护与核心功能缺陷修复**：
  - 修复 Zigbee2MQTT `configuration.yaml` 含 `!secret` 自定义标签时重写丢失 `network_key` 与已配对子设备的问题（支持自定义标签原样保留、损坏中止保护、`.bak` 自动备份与原子落盘），并修正 SONOFF Dongle-E (`Dongle_Plus_V2`) 驱动识别与 `config_entries/disable` WebSocket 命令名
  - 修复前端定位手动校准经纬度参数反传、可视化自动化编辑器回存覆写复杂动作（新增 `vacuum.stop` 选项并对超范围动作自动切换原样保留）、二维码/外部链接安全协议白名单及弹窗关闭挂起问题
  - 开启容器 `init: true` 进程回收并恢复构建阶段 PyPI HTTPS 证书校验

## 0.2.4 (2026-11-19)
- 修复 HA Core 日志报告 `Failed to load services.yaml for integration: qing_sim_lab` 的错误：为内置虚拟测试沙箱组件补全标准 `services.yaml` 服务描述定义、`strings.json` 与 `translations/zh-Hans.json` / `en.json` 多语言元数据，并升级 `sync_sim_component_files` 递归同步 `.yaml` 与翻译子目录

## 0.2.3 (2026-11-17)
- 将「快速配网」页面及配置弹窗中的苹果「家庭」与华为「智慧生活」水果/花朵 Emoji 图标升级为高清官方品牌矢量 SVG Logo（适配深浅色双主题玻璃质感与底部按钮右对齐）

## 0.2.2 (2026-11-17)
- 修复 Apple 苹果「家庭 (Home)」配对弹窗在 HA Core `2026.x` 下误显示「已绑定成功」占位框的问题：
  - 新增解析并内联拉取 HA Core 官方受保护接口 `/api/homekit/pairingqr?<entry_id>-<secret>` 生成的原生 HomeKit 配对矢量二维码（转为离线 `data:image/svg+xml;base64,...`），并兼容 `homekit.<entry_id>.state` 裸字典状态与 `options.filter.include_domains` 结构
  - 当配对通知曾被关闭时自动重载 HomeKit 条目恢复二维码，前端仅在真实 `paired=true` 时才显示「已绑定成功」

## 0.2.1 (2026-11-17)
- 新增 **全主机出厂级国内零 GitHub 依赖 + 多源容器镜像加速引擎**（彻底根治新主机在国内网络环境下部署华为 Matter 网桥卡顿/超时问题）：
  - 挂载本地 `/addons` 目录并在启动时自动生成内置本地插件 `local_qing_matter_hub`（零 `github.com` `git clone` 依赖，即便外网不通 GitHub 也可秒级识别）
  - 内置 **南京大学官方国内高速镜像源 (`ghcr.nju.edu.cn`) → 国内毫秒镜像源 (`ghcr.1ms.run`) → GitHub 官方源 (`ghcr.io`)** 三级自动容灾切换，彻底绕开海外 `ghcr.io` 在国内无 Docker Hub 镜像加速导致的下载停滞问题，并实时刷新下载百分比
  - 新增后端 HA `ingress_session` 会话自动透传与前端同源 Ingress 双重通道，无论在图形弹窗还是对话聊天中均可无感穿越 HAMH `172.30.32.2` IP 白名单一键建桥并生成二维码

## 0.2.0 (2026-11-17)
- 修复华为「智慧生活」Matter 跨生态桥接首次部署时阻塞等待镜像拉取导致页面卡住的问题：升级为后台异步安装与 Supervisor 实时下载百分比轮询，自动开启 `allow_local_access` 与宿主机本地回环直连通道，消除多余的全局仓库重载阻塞，秒级创建网桥并渲染 `MT:...` 扫码二维码与 11 位数字配对码

## 0.1.9 (2026-11-17)
- 新增 **中国地理定位校准与精准日出日落引擎**（`LocationSunManager` + `get_location_sun_status` / `calibrate_location`）：自动检测 HA 海外出厂默认坐标（阿姆斯特丹 `52.37°N, 4.89°E`）与时区偏差，内置全国 100+ 省市标准 WGS-84 经纬度与海拔离线秒选库、高德/腾讯火星坐标 (`GCJ-02`) 与百度坐标 (`BD-09`) 自动纠偏转换、国内 IP 智能探测防代理污染保护，以及本地 NOAA 天文日出/日落/建议亮灯时间实时计算；同时在可视化自动化工作台新增「处于日落后天黑期间（含提前偏移）」条件
- 新增 **Apple 苹果「家庭 (Home)」App & 华为「智慧生活」App 跨生态一键智能桥接中心**（`EcosystemBridgeManager` + `setup_apple_home_bridge` / `setup_huawei_bridge` + 离线高清矢量二维码引擎 `qrcode_svg`）：
  - **苹果「家庭」与 Siri**：基于 HA 原生 `HomeKit Bridge` 一键配置勾选品类，自动从通知或 `.storage` 提取 `pincode` 与 `X-HM://` 载荷并离线生成高清配对二维码（支持随时找回与一键重置配对）
  - **华为「智慧生活」与小艺**：基于 Supervisor 自动挂载并启动 `Home Assistant Matter Hub` 跨生态网桥引擎，自动剔除 `diagnostic/config` 冗余噪音实体，一键生成标准 `MT:...` Matter 二维码与 11 位数字配对码供华为智慧生活扫码同步

## 0.1.8 (2026-11-17)
- 修复 HA Core 2025/2026 WebSocket `validate_config` 接口复数键名规范（`triggers` / `conditions` / `actions`，并兼容旧版单数键名回退），彻底解决 AI 创建自动化时因 `INVALID_FORMAT` 误报错导致的反复重试卡顿循环
- 修复阿里云百炼 MaaS / 代码模型流式工具调用中 `function.arguments` 参数截断或拼接导致次轮触发 `The "function.arguments" parameter of the code model must be in JSON format.` 的报错，新增参数 JSON 净化保障与 `data:` 流式错误解析
- 修复切换 Home Assistant 侧边栏/窗口后对话回复与草稿卡片丢失的问题：`chat_sse_handler` 升级为后台独立协程继续执行并实时增量落盘，完整还原历史工具调用轨迹、诊断报告与草稿卡片，自动找回未挂载的待确认草稿并自动更新「新对话」标题

## 0.1.7 (2026-11-17)
- 修复多模彩光灯具（同时支持色温 `color_temp_kelvin` 与全彩 `rgb_color` 的灯带/彩光灯）在「恢复试前状态 (`restore_snapshot`)」及直接服务调用时触发 HA Voluptuous `two or more values in the same group of exclusion 'Color descriptors'` 的冲突报错：快照按 `color_mode` 精准记录单一活动色彩模式，并在 `apply_entities_live` 与 `normalize_light_color_temp` 实施全链路互斥清洗（兼容旧快照无缝恢复）

## 0.1.6 (2026-11-17)
- 优化品牌接入向导完成弹窗与全局对话框 UI：采用自适应换行的 `.flow-result-card` 替换单行胶囊，彻底消除长文案裁剪与横向滚动条，清理双层括号冗余标题，并新增「前往全屋设备分房间」一键跳转按钮；同时优化全屋设备表格操作按钮单行紧凑排布
- 智能识别扫地机器人配套自清洁基站（`Dock`）：自动标注「配套基站」角标，支持给扫地机主机分配房间时自动同步归入配套基站，并在 AI 批量改名中支持将 `xxx Dock` 自动规范为 `xxx 自清洁基站`

## 0.1.5 (2026-11-17)
- 顶栏品牌区与系统配置页实时显示 **轻主机 AI 助手当前版本号 (`v0.1.5`)**，方便直观确认线上生效版本
- 修复虚拟测试沙箱 `qing_sim_lab` 配置流提交字段与 HA Core Voluptuous Schema (`devices: str`) 的严格类型对齐问题，完成全模块合并与回归校验

## 0.1.4 (2026-11-17)
- 新增 **🧪 虚拟测试设备沙箱**（`qing_sim_lab` 内置模拟集成 + `provision_test_devices` / `set_sim_sensor_state` / `cleanup_test_devices` 工具）：支持一键在 HA 中生成真实可控的**客厅吸顶主灯、氛围灯带(RGB)、防眩射灯、人在存在传感器(含光照度 lx)、温湿度计、智能窗帘、玄关门窗传感器与筒灯、主卧吸顶灯**，支持在全屋设备页一键模拟“有人/无人、开门/关门、暗光/明亮、高温/低温”真实触发自动化联动，并在测试结束后**一键无痕卸载清理**（可选连同纯测试场景/自动化一并删除）

## 0.1.3 (2026-11-17)
- 新增 **品牌扩展组件一键自动下载安装与平滑重启闭环**（`install_custom_component` / `restart_homeassistant`），内置米家官方 `xiaomi_home`、社区 `xiaomi_miot`、美的 `midea_ac_lan`、海尔 `haier`、追觅 `dreame_vacuum`、本地涂鸦 `localtuya` 多源国内加速通道下载、ZIP 安全解压校验、一键平滑重启 HA Core 并在恢复在线后自动接续打开品牌配网向导
- 全新升级 **自动化可视化编排工作台** 与 **可视化联动流程图卡片**：管理中心每条自动化直接展示「触发 WHEN ➔ 条件 IF ➔ 动作 THEN」中文流程图胶囊；新增无代码可视化新建/编辑自动化弹窗（支持常用联动一键模板、按房间选真实设备、空调温控/灯光调光滑块、窗帘/扫地机动作、时间段限制与实时自然语言逻辑预览）

## 0.1.2 (2026-11-17)
- 新增 **Zigbee 网关智能配置向导**（`configure_zigbee_gateway` / `test_zigbee_network_coordinator`），支持本地 USB 协调器自动匹配与局域网 TCP 网络网关（如涂鸦刷机有线网关 `:8888`、SLZB-06 `:6638`）测速直连，完美兼容 Zigbee2MQTT 2.x (`version: 5` / `onboarding` 引导态识别与清除) 及 ZHA 原生网关
- 升级品牌集成 **Config Flow 全流程深度汉化**，支持石头/米家/涂鸦等二维码提取渲染、多选家庭/设备列表、表单输入保留与去空格防呆，并自动过滤泛蓝牙信标噪音（`ibeacon` / `private_ble_device`）
- 新增房间区域的**编辑（改名 + 口语别名）**与**删除**能力（注册 `update_area`、`delete_area` 工具，全屋设备胶囊快捷编辑/删除 +「房间管理」集中弹窗）
- 优化草稿预览全中文设备名与状态呈现（`entity_names` 实时同步）及大模型接口异常（401/402/429/超时）中文可操作提示

## 0.1.1 (2026-11-16)
- 自动隐藏 HA 系统内置虚拟服务与硬件适配器（如 `Sun`、`Home Assistant Core/Supervisor/Host/OS`、`Backup`、`Matter Server` 等 Add-on 容器、宿主机蓝牙 `hci0`、语音 TTS 服务及无实体空壳项），净化全屋设备统计与 AI 上下文
- 优化大家电多子实体降噪：空调面板灯（`panel_light`）、指示灯、蜂鸣器等配置/附属开关不再混入「主控实体」，同时保留按需口语检索与设备级辅控能力关联
- 增强无型号编码设备（如格力局域网编码设备）的 AI 批量中文命名识别（自动结合关联实体域与品牌生成规范中文名）
- 全屋设备页面新增手动「隐藏 / 恢复显示」按钮与「显示已隐藏项」筛选开关，并注册 `set_item_hidden` 工具支持对话隐藏

## 0.1.0 (2026-11-15)
- 首发 V1 本地闭环版本
- 默认集成通义千问（Qwen）并支持任意 OpenAI 兼容接口
- 实现 HA 全品牌通用实体能力自省与物理设备级聚合降噪（支持米家、格力空调、石头扫地机、美的、涂鸦、HomeKit 等全生态设备）
- 实现场景创建、现场试光/试运行（带快照一键恢复）、实景抓拍建场景
- 实现自动化创建、手动触发测试、基于 HA Trace 的智能排错诊断
- 实现 Zigbee 全协调器硬件探测与 ZHA / Zigbee2MQTT 双栈兼容入网
- 实现局域网设备发现与全品牌 Config Flow 动态表单接入向导
- 实现草稿预览确认、历史快照一键回滚与审计日志
