# Changelog

## Unreleased

+ [新增] 图片存储设置新增「保留期到期后同时删除 R2 上的图片」开关（`image_storage.s3_delete_expired`，默认关，仅 R2 / 本地 + R2 模式生效）：开启后自动清理对到期图片改为本地、R2、索引一并删除（含仅在 R2 的图片）；打开开关时先统计现有过期图片，有 R2 副本则需确认，确认后保存即立即清理。新增 `POST /api/settings/image-remote-cleanup/preview`；磁盘空间不足触发的清理仍只删本地副本。
+ [新增] 网页图片模型新增 `gpt-image-2.6-flare` 与 `gpt-image-2.6-sunburst`：`/v1/models`、控制台模型目录与图片接口统一接受这组名称，且 2.5 / 2.6 的 `-flare` / `-sunburst` 在网页图片请求中原样透传上游真实 slug，能真正选中型号（free 网页账号实测可出图）；`gpt-image-2` 与本地兼容别名 `gpt-image-2.5` / `gpt-image-2.6` 仍发 `auto`。
+ [新增] 账号导入 API（`POST /api/accounts/import-api`）支持 `update_existing`：外部系统刷新 AT 后可按邮箱原地更新已有账号的凭证，不再因新 AT 生成重复账号；响应新增 `updated` 计数，默认仍为只新增、重复跳过。
+ [新增] 新增 `deploy/update.sh`：在部署机上一条命令完成 git 同步（默认只允许快进，`--reset` 用于上游历史被重写）、构建本地主服务镜像并写回 `CHATGPT2API_IMAGE`、重建 `chatgpt2api-runtime` 运行时卷、`docker compose up -d --build`（含 `sentinel-solver`）；缺少 `SENTINEL_SOLVER_KEY` 时自动生成。
+ [新增] `v*` 标签发布会额外构建并推送求解服务镜像 `ghcr.io/<owner>/chatgpt2api-sentinel-solver`（构建上下文 `sentinel_solver/`，Chromium 在容器首次启动时下载，建议挂载 `/ms-playwright` 持久卷）；`docker-compose.yml` 的 `sentinel-solver` 默认拉取该镜像，可用 `SENTINEL_SOLVER_IMAGE` 覆盖，本地改了求解器代码时用 `up -d --build` 重新构建。
+ [新增] 新增常驻 Chromium 的 Sentinel 求解服务 `sentinel_solver/`（FastAPI + Playwright）与客户端 `services/sentinel_solver_client.py`，移植自 PR #418（`vm.js` 来源 MEIZU16/chatgpt2api，MIT）：优先调用 chatgpt.com 页面自带的 Turnstile 模块，回退内置 VM；`docker-compose.yml` / `docker-compose.local.yml` 接入 `sentinel-solver`，主服务与 solver 共用 `SENTINEL_SOLVER_KEY`（`Authorization: Bearer`）。solver 只接收挑战参数，不接收账号 token、Cookie 或 prompt。未配置或求解失败时主服务直接报错，不再发送空 token。
+ [优化] 生图提速：上游 SSE 发出终态事件后立即断开读取，不再等上游空闲约 10 秒才关连接（curl 句柄改由读取线程收尾时释放，也修复超时中止时在读取线程运行中关闭句柄的隐患）；生成成功后隐藏会话的请求改为后台执行（`image_remove_conversation_after_result` 开启时），不再阻塞约 5 秒返回结果，后台队列满时退回同步执行。
+ [优化] 生图结果轮询：会话里图片消息已标记 `finished_successfully` 时直接取结果，不再固定多等一轮 settle（约 5 秒）再确认；未完成或 `finished_partial_completion` 时仍走原二次确认。`image_poll_hit_pending_settle` 日志新增 `record_statuses` 便于排查。
+ [优化] 图生图多张参考图改为并行上传（最多 5 路，共用同一会话与出口，结果按原顺序）：多参考图请求上传阶段从逐张累加降到约一张的耗时；单张参考图行为不变。
+ [优化] Studio 图片任务状态轮询间隔从 4 秒缩短为 1.5 秒（仅在有未完成任务且页面可见时轮询），生成完成后更快显示结果；PPT/PSD 文件任务仍为 4 秒。
+ [优化] 图片存储与响应按文件头识别真实格式（PNG / JPEG / WebP / GIF / SVG），不再一律命名为 `.png` 并以 `image/png` 返回；WebDAV / S3 上传与聊天 markdown 的 data URI 使用识别出的 MIME。
+ [优化] `GET /api/image-tasks` 不带 `ids` 时返回服务端分页（`page` / `page_size`，默认 50、上限 200）与 `total` / `page_count`；按 `ids` 的轮询查询不变。
+ [优化] 默认客户端身份统一为 Chrome 146（curl_cffi `chrome146`、User-Agent、`Sec-Ch-Ua-Full-Version(-List)`），此前为 `chrome110` + Edge 143；请求头自称 Edge 148 但 TLS 指纹是 Chrome 146 会被上游判为可疑。
+ [优化] 网页生图请求体对齐 2026-10 网页端：`model=auto`、`@创建图像` 提及、`client-created-root`、prepare 与对话共用 `X-Oai-Turn-Trace-Id`，图片请求头补齐 Turnstile / SO token。
+ [优化] 求解页面的 User-Agent 用于生成 requirements / proof token，保持与算 Turnstile 的页面一致；finalize 之后清掉受限 `oai-sc` Cookie。
+ [优化] 求解服务自动对齐出口：主服务调用时带上该请求实际使用的代理和出口时区，求解服务按「代理 + 时区」各开一个页面（`SENTINEL_SOLVER_MAX_PAGES`，默认 8），改代理组不再需要同步 `.env` 或重启；`SENTINEL_SOLVER_PROXY` / `SENTINEL_SOLVER_TIMEZONE` 只作为默认值。
+ [优化] 求解服务镜像在构建阶段安装 Chromium 的系统依赖，入口脚本不再每次启动都 `apt` 安装；此前每次重建容器都有约一分钟求解服务不可用，期间所有生图请求连接被拒。
+ [优化] 主服务请求体里的时区（`timezone` / `timezone_offset_min`）不再写死 `Asia/Shanghai` / `-480`，改为按代理出口 IP 查询（失败回退 `Asia/Shanghai`，缓存 6 小时）。
+ [优化] 账号导入 API（`POST /api/accounts/import-api`）保存后后台自动同步一次本次新增账号的额度与账号信息；重复推送的已有账号不重复请求上游，推送响应仍只表示本地保存结果。
+ [修复] 概览统计（`AccountService.get_stats`）改用与账号列表一致的有效状态投影 `account_status_category`：`AT` 失效且无可用 `RT` 的账号不再被计入正常/限流账号或汇总到总剩余额度；账号列表的中英文状态筛选也统一走同一口径。
+ [修复] 控制台创建图片任务（`POST /api/image-tasks/generations`、`/edits`）不再返回 500：任务视图已输出 `partial_failures`，但响应契约 `ImageTaskRow` 未声明该字段，导致任务在后台照常执行而页面报错；契约补齐该字段。
+ [修复] 图片下载遇到对象存储 429 / 5xx / 连接中断时按 1 / 2 / 4 秒退避重试（最多 4 次，`Retry-After` 上限 10 秒）；404 等客户端错误不重试，避免图片已生成、额度已扣却整单失败。
+ [修复] 求解服务页面卡住后不再需要重启才能恢复：`page.evaluate` 与就绪检查加超时（30 秒 / 5 秒），超时即作废并重开页面；`invalidate()` 不再依赖被卡住的页面锁；同一页面的 SDK 求解串行，避免并发改写 `WeakMap.prototype.get` 互相还原。`/v1/turnstile` 整体限 55 秒（低于主服务 60 秒超时）；连续 3 次求解失败则进程退出，由容器 `restart: unless-stopped` 拉起，覆盖重开页面卡死、浏览器或驱动失联等页面级超时无法恢复的情况。
+ [修复] 出口代理整体不可用（如代理池全部节点被熔断，`CONNECT` 返回 503）时，生图选号预检在主出口连接失败后改用已配置的备用出口重试一次，不再把所有账号判为不可用并报 `no image account available after 20 attempts`，也不必重启容器才能恢复；未配置备用出口时行为不变。
+ [修复] Sentinel PoW 按当前 sentinel SDK 重写：校验改为 FNV-1a-32（替换 SHA3-512），命中答案带 `~S` 后缀，失败答案带 `errorPrefix`，25 项指纹按 `getConfig()` 取值，时间串改为本地时区（此前固定 EST 时区 + `en-US`）。
+ [修复] 去掉会话默认的 `Cache-Control: no-cache` 与 `Pragma: no-cache`：实测带这两个头的请求会被 Cloudflare 挑战，`/backend-api/sentinel/chat-requirements/prepare` 等 POST 直接返回 403 挑战页且重试无效；去掉后同一出口返回 200。
+ [修复] 求解服务不再把令牌种子 `p` 当 Turnstile token 返回：只给 sentinel SDK 的密钥映射注入 `p`，不再劫持 turnstile 模块自己的 `tokenCache`（此前 token 与 `p` 逐字节相同，上游据此返回伪装的 404 `Model not found`）；求解结果等于 `p` 时主服务与求解服务都按失败处理。
+ [修复] 求解服务同时计算会话观察者（SO）token，主服务填入 `OpenAI-Sentinel-SO-Token`。
+ [修复] 握手里的时区保持一致：PoW 指纹中的 `Date` 字符串也按出口时区生成（此前用容器本地时区，与请求体、求解页面的出口时区同时出现会导致上游返回 404 `Model not found`）。
+ [修复] 求解服务的 `SENTINEL_SOLVER_PROXY` 支持 `http://user:pass@host:port`：账号密码拆给 Playwright 单独传递，此前带认证的代理 URL 浏览器无法使用，求解页面只能直连，与主服务出口不一致。
+ [修复] 账号刷新（`/backend-api/me`、`/backend-api/conversation/init`、`/backend-api/accounts/check`）仅对 Cloudflare 挑战页 403 最多尝试三次（间隔 1.5 秒、3 秒），JSON 403 授权拒绝不重试。
+ [修复] 图片对话返回精确的 `404 {"detail":"Model not found"}` 时，账号在当前进程内暂避 10 分钟，不修改额度、账号状态或代理健康。
+ [修复] `bootstrap`、`chat-requirements` `prepare` / `finalize`、图片 `f/conversation/prepare`、图片 `f/conversation`、参考图上传遇到 Cloudflare 挑战（`cf-mitigated: challenge` 或 HTML 403）时清掉 `__cf_bm` / `_cfuvid` 等 Cookie，并按 1.5 / 3 / 4.5 秒退避重试（最多 3 次）；生图遇到挑战页最多换新会话再重试 2 次（5 / 10 秒），失败码 `upstream_cloudflare_challenge` 不计入账号健康。
+ [修复] `chat-requirements/finalize` 请求体改用服务端字段名 `proofofwork` / `turnstile`，此前发送 `proof_token` / `turnstile_token`。
+ [修复] `ensure_ok` 在 `stream=True` 响应上先读出 body 再解析，调用日志不再出现空的 `body=`，`f/conversation` 的真实 404 body（`{"detail":"Model not found"}`）可见。

## 3.2.10 - 2026-11-17

+ [修复] 同步账号信息时保存上游 `account_id`，使未在访问令牌声明中携带账号 ID 的账号也能使用记忆管理功能。

## 3.2.9 - 2026-11-09

+ [新增] 账号管理支持记忆状态查询与组合筛选，以及单个和批量开启、关闭记忆；复用现有菜单与进度组件，修改后回读确认并区分成功、待验证和失败。记忆状态独立展示，未确认使用中性色。
+ [新增] 账号管理支持单个和批量清空已保存记忆，执行前提示不可恢复；清空结果在记忆详情中展示，保留最近尝试和成功时间。清空后回读验证，待验证结果可通过刷新状态再次确认，不会重复清空或切换记忆开关。

## 3.2.8 - 2026-11-09

+ [优化] Studio 选择 GIF 后保持参数面板打开，帧数、帧间隔和图片数量输入统一使用项目控件样式。
+ [优化] 对话画图的数量面板提供自定义输入并显示配置上限；输入结束后校验数量，支持设置范围内超过 4 张的请求。

## 3.2.7 - 2026-11-08

+ [新增] 图片请求的 `n` 上限改为设置项 `image_max_n`，默认 4、最小 1；Studio 数量控件和图片任务投影同步支持配置值。

## 3.2.6 - 2026-11-08

+ [新增] 对话画图参数面板支持输出格式选择，并在选择 GIF 时填写帧数和帧间隔。

## 3.2.5 - 2026-11-08

+ [新增] 图片接口支持静态 SVG 生成：复用逐模型 GIF 设置，使用文字模型生成并校验安全 SVG XML，保留 SVG 原始字节并复用 URL、Base64、图库和 WebDAV 存储。

## 3.2.4 - 2026-11-06

+ [新增] 图片接口注册 `gpt-image-2.6` 系列模型，设置页支持按模型控制 GIF；生成、编辑、聊天和 Responses 图片入口接入 GIF 参数并保留原始 GIF 字节。
+ [新增] `output_format` 支持 `gif`、`png`、`jpg/jpeg` 和 `webp`，非 GIF 格式会在共享图片结果链路中转换后返回。

## 3.2.3 - 2026-09-09

+ [新增] Python 图片接口和共享模型列表支持 `gpt-image-2.5`、`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst`，通过 ChatGPT Web 的 `auto` 路由兼容。
+ [优化] 默认聊天模型精简为 `gpt-5.6` 和 `auto`，保留现有图片模型；`/v1/models` 与控制台共用模型目录，不再追加上游实时发现的其他模型。
+ [优化] 图片调用日志补齐实际出图分辨率与数量，覆盖普通响应、SSE 和 Studio 异步任务；列表直接展示实际分辨率，请求尺寸、质量和返回格式放在详情中，终端完成日志增加实际宽高，复用已解析的图片信息。
+ [优化] 控制台页面切换增加延迟显示的加载进度与淡入效果，保留侧边栏原有样式。
+ [修复] 手机端侧边栏展开时不再沿用桌面端折叠状态。

## 3.2.2 - 2026-08-11

+ [新增] 设置页新增控制台请求超时、图片首次轮询等待和图片轮询间隔，默认分别为 600 秒、5 秒和 5 秒。
+ [优化] 日志、图片、账号和设置等控制台请求共用可配置的等待上限，登录状态检查保留 8 秒；联网搜索固定使用 10 分钟总时限并额外预留 30 秒返回最终响应，可编辑文件任务固定使用 20 分钟总时限。
+ [优化] 管理员登录或刷新控制台时检查一次新版本；发现更新后 Header 与版本弹窗统一以黄色提示，打开版本弹窗不再重复检查。
+ [优化] 对话画图的参考来源在宽屏中停靠并挤压对话区，窄屏复用统一抽屉；来源列表独立滚动并保留引用高亮。
+ [优化] 概览中心统一使用 12px 卡片圆角，并将模型请求分布的统计口径说明贴近标题展示。
+ [修复] 概览中心调用活跃度在当前统计周期没有请求时展示空态提示。

## 3.2.1 - 2026-08-10

+ [优化] 模型请求分布补充统计口径说明，仅统计成功及部分成功请求。
+ [修复] Dashboard 只在小时聚合表结构不兼容时重建完整投影；仅状态表变化时保留兼容的 30 天历史并重新建立 Call Record 检查点。
+ [修复] 用户删除调用日志后不再触发 Dashboard 全量重建，避免较短的日志保留周期使 7 天和 30 天统计随之收缩。

## 3.2.0 - 2026-08-10

+ [新增] 概览中心新增运行环境面板，展示运行方式、应用版本、实例与系统信息、CPU 与内存占用、数据盘、服务运行时间及网络速率。
+ [新增] 设置页新增概览中心偏好，可设置默认统计周期和 5–300 秒自动刷新间隔；默认使用 24 小时和 10 秒，并保存在当前浏览器。
+ [优化] 概览中心重新组织账号、调用与运行环境信息，保留模型请求分布，并提供调用结果、调用活跃度、成功耗时和模型耗时视图，各图表可独立切换 24 小时、7 天和 30 天。
+ [优化] 概览数据统一由后端生成单次快照；进入页面立即请求一次，页面可见时按设置间隔串行刷新，页面隐藏后停止，后台刷新保留最近一次可用数据。
+ [优化] 在线更新在执行前显示目标版本、预计耗时和自动重启提示，确认后才开始安装。
+ [优化] 统一代码许可证、中英文文档标识和项目元数据为 AGPL-3.0，并保留上游 MIT 版权与许可声明。
+ [优化] Python 依赖恢复使用官方 PyPI，移除项目内固定的第三方镜像源。
+ [修复] 修改概览中心默认周期后，返回已缓存的概览页面会立即应用新设置，不影响页面内各图表的独立切换。
+ [修复] 调用活跃度恢复格子悬浮详情，并在首次进入和切换统计周期时播放进入动画。

## 3.1.1 - 2026-08-08

+ [优化] 概览指标改用增量持久化投影，成功率、成功耗时、模型成功请求分布和当前并发使用统一的数据契约。
+ [修复] GenBox 推送仅接受已登记在 Gallery 索引中的有效图片，推送时携带生成元数据并保留源图片；未登记、外部来源或无效内容不会进入推送队列。
+ [修复] Studio 自动推送在 `CHATGPT2API_BASE_URL` 为空、按当前请求生成图片地址时仍可正常识别来源，同时继续执行来源校验与 Gallery 读取门控。
+ [修复] 更新中心稳定读取 GitHub 的远程 CHANGELOG；远程日志不可用时回退到 Release 内容，版本条目可正常解析展示。
+ [修复] 可滚动弹层在桌面和窄屏视口保持统一高度，最小化的任务与请求详情面板支持拖拽定位。
+ [修复] 发布验证流程不再引用被仓库忽略的本地测试源码，tag 发布可从干净检出完整执行。

## 3.1.0 - 2026-08-07

+ [新增] 管理控制台支持检查 GitHub Release，并在受管 Docker 运行时中执行持久化在线更新；后端统一拥有下载、校验、安装、回滚与重启任务，页面刷新后可继续查看进度。
+ [新增] 手动添加与编辑账号支持填写 AT 和 RT；编辑凭据时使用稳定管理 ID，留空不会覆盖已有凭据。
+ [新增] 账号导入支持选择目标账号组；CPA 与 Sub2API 远程导入全局只运行一个任务，Sub2API 测试连接后直接展示远程分组。
+ [新增] 账号管理支持导入本地 Sub2API JSON 文件，兼容常见导出结构与嵌套凭据字段。
+ [新增] 账号批量处理支持跨分页全选当前筛选结果。
+ [新增] 图片管理支持按配置手动推送到 GenBox，Studio 可在生成成功后通过有界队列自动推送。
+ [优化] 设置页的远程 CPA 与 Sub2API 导入统一使用账号批量操作抽屉展示进度，并支持离开页面后恢复进行中的任务。
+ [优化] 图片与调用日志自动清理统一使用小时保留周期，默认保留 24 小时；日志按精确时间滚动清理。

## 3.0.0 - 2026-08-05

+ [新增] 账号、用户密钥、设置、调用日志和指标统一使用 Application Database，支持 SQLite 与 PostgreSQL 18。
+ [新增] 一键安装支持 SQLite、本地 PostgreSQL 18 容器和已有 PostgreSQL URL，并提供可叠加的 PostgreSQL Compose 配置。
+ [新增] 提供 Chat Completions、Responses、Messages、搜索、图片生成、图片编辑和 PPT / PSD 可编辑文件任务接口。
+ [新增] Vue 3 管理控制台覆盖概览、账号、代理、日志、实时监控、图片管理、对话画图和系统设置。
+ [新增] 账号管理支持 OAuth、Access Token、Session JSON、CPA、远程 CPA 和 Sub2API 导入，以及指定账号的文本与图片测试。
+ [新增] 对话画图支持文本、搜索、文生图、图生图、多图参考、局部编辑、Markdown、任务恢复和本地提示词库。
+ [新增] 提示词库支持从 [yukkcat/image-prompts](https://github.com/yukkcat/image-prompts) 更新本地快照，Studio 按本地快照检索并在滚动时增量加载。
+ [新增] 图片管理支持本地与 WebDAV 存储、标签、下载、压缩、清理和存储状态查看。
+ [新增] 代理管理支持账号代理、账号组代理、多出口代理组、节点图片并发、默认出口和备用出口。
+ [优化] 账号状态、代理关系、失败分类、日志详情和监控详情统一由后端输出业务投影，前端负责交互与展示。
+ [优化] 批量刷新、同步、导入和账号核验共用账号处理并发设置，批量进度按账号或资源实时展示。
+ [优化] 图片请求统一记录账号、出口、上游错误和各阶段耗时，实时监控与持久化日志复用同一条诊断链路。
+ [优化] 桌面端与移动端统一表格、列表、分页、加载、空状态、菜单、抽屉和滚动规则，列表支持固定视口与随页面展开。
+ [优化] 概览指标采用缓冲写入并保留最近 30 天；调用卡片直接使用汇总与切号统计，调用结果、成功率、成功耗时和切号明细统一按时间展示。
+ [优化] 后端同步工作线程默认并发容量调整为 120，不设置人为最高值。
+ [优化] R2 备份覆盖 Application Database，并可按设置包含图片、图片任务与生成文件。
+ [优化] Application Database 直接按 3.0 当前模型初始化，不保留旧版 schema 版本表或数据迁移分支。
+ [优化] 设置页将无限画布归入“外部服务”，统一用户密钥、CPA 与 Sub2API 的页面容器、圆角和响应式宽度。
+ [优化] 删除已停用注册机遗留的 WARP、Privoxy 与 FlareSolverr Compose 部署入口，安装脚本只保留当前支持的运行方式。
+ [修复] AT 失效时使用有效 RT 刷新；AT 失效且没有可用 RT 的账号不会继续显示为正常或参与调度。
+ [修复] 图片失败统一决定公开错误、重试、账号处置和诊断信息，减少不同接口之间的行为漂移。
+ [修复] Studio 可恢复的图片任务继续轮询原任务，避免重复创建任务或裁剪对话历史。
+ [修复] 文件任务按 API Key 隔离创建、查询和删除，成功产物可通过随机公开链接下载。
+ [修复] 提示词更新请求允许较慢的远端下载，提示词弹窗滚动到底部后可继续加载后续内容。
+ [修复] 一键安装脚本支持通过 `curl | bash` 从标准输入执行，不再因缺少 `BASH_SOURCE[0]` 提前退出。
