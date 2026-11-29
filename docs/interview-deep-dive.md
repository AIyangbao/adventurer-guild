# 冒险家委托平台 · 面试深挖卡

> 用途：技术面被问到项目时，按"一句话定位 → 挑亮点 → STAR 展开 → 证据锚点"的节奏讲。
> 原则：只讲真的。每个数字、行号、提交都能在本仓库核到；核不到的别说。
> 数据基准：46 次提交 / 后端 3037 行 / 前端 1861 行 / 244 个用例全绿（2026-11-29）。

---

## 0. 30 秒电梯陈述（先把项目立住）

> 我做一个游戏委托撮合平台，玩家发单、支付，冒险家抢单、交付，平台担保结算，做完可以评价。
> 技术上是 FastAPI + SQLAlchemy 异步 + MySQL + Redis，Vue3 前端，Docker 部署在服务器上。
> 我没有照搬外卖教程，重点做了三块：**订单状态机（9 态 16 条合法转移全覆盖测试）、单语句 CAS 抢单（并发下只有一个人成功）、支付回调幂等**。
> 后面又补了评价读侧、冒险家审核闸门、可解释派单推荐、经营看板、头像上传，全链路 244 个测试。

**为什么这么讲**：先说业务（别人听得懂），再说技术栈（定位），最后抛三个钩子——状态机 / CAS / 幂等。面试官想深挖哪块会自己挑，你不用铺开全部。

---

## 1. 核心亮点卡（按可深挖程度排）

### 亮点 A：单语句 CAS 抢单 —— 最硬的并发证据

**一句话**：抢单不用"先查后改"，用一条带条件 UPDATE + rowcount 判断，并发下只有一个人成功。

**代码锚点**：`app/services/commission_state.py:58-75`，`accept_order()`

```python
update(Commission)
    .where(Commission.id == order_id, Commission.status == PENDING_ACCEPT)
    .values(status=IN_PROGRESS, adventurer_id=adventurer_id, ...)
# rowcount == 0 → 被别人抢先
```

**讲解三层**：
- 为什么不用 `先 select 再 update`？两步之间有窗口，并发下两个人都读到"待接单"，都改成自己 → 超卖。
- 为什么一条语句就安全？`UPDATE ... WHERE status=待接单` 在数据库层原子执行，第一个人改完状态变了，第二个人的 WHERE 命中 0 行。
- `rowcount==0` 之后干嘛？再查一次订单：不存在 → 404；存在 → 说明被抢先，返回业务错误，而不是直接 500。

**常见追问**：
- Q：行锁还是表锁？→ InnoDB 的 UPDATE 命中索引走行锁；`Commission.id` 是主键。这里更准确说是**条件更新 + 数据库原子性**，不依赖显式 `SELECT ... FOR UPDATE`。
- Q：怎么验证真的只有一个人成功？→ `docs/bench_three_rulers.md` 有压测记录；测试里有并发用例。

---

### 亮点 B：支付回调幂等 —— 三层防护

**一句话**：第三方支付会重复回调，我做了三层幂等，重复请求不会二次推进状态。

**代码锚点**：`app/services/payment_service.py:55-93`，`handle_callback()`

三层含义（面试时按这个顺序讲）：
1. 订单状态校验：`order.status != "待支付"` 直接返回。
2. 支付单已 `success` → 幂等返回（第三方重试不炸）。
3. 用 `UPDATE ... WHERE status='pending'` 做 CAS 占坑；`rowcount==0` = 并发回调抢先，同样幂等返回。

**加分点**：占坑成功后推进订单在**同一个事务**里——如果状态机 transition 失败，payment 的 success 一起回滚，不会出现"钱收了但订单没动"。

**常见追问**：
- Q：验签在哪做？→ 路由层，service 只管幂等/金额校验/状态推进（分层边界，别混）。
- Q：如果金额对不上？→ 校验失败拒绝，不推进状态。

---

### 亮点 C：订单状态机 —— 把规则抽成数据表

**一句话**：9 个状态、16 条合法转移写成一张 `TRANSITIONS` 表，参数化测试把 135 种组合全跑一遍（合法 + 非法）。

**代码锚点**：`app/core/state_machine.py:13-45`，`ALL_STATES` / `TRANSITIONS` / `EVENTS`

**讲解三层**：
- 为什么抽成表而不是散落的 if？加新状态只改一张表，不用翻遍代码找判断。
- 非法转移怎么处理？`TRANSITIONS.get((current, event))` 拿不到 → 拒绝，并留 `CommissionLog` 记录 from/to/event/operator。
- 每次转移后做什么？`cache_delete_prefix(HALL_CACHE_PREFIX)` 精确清大厅缓存（见 `commission_state.py:55`）。

**常见追问**：
- Q：9 个状态是哪 9 个？→ 打开 `app/core/state_machine.py:13` 的 ALL_STATES 念一遍，别背错。
- Q：日志表有什么用？→ 追溯 + 对账，谁在什么时候把状态从 A 推到 B 全留痕。

---

### 亮点 D：经营看板的口径 —— 体现工程判断力

**一句话**：一个接口聚合 4 个 KPI + 近 N 日趋势 + 状态/服务器分布 + Top5；口径写死在文件头，避免"看起来对其实错"。

**代码锚点**：`app/services/stats_service.py` 文件头 + `app/routers/admin.py` 的 `/admin/stats/overview`

**三个口径**（这是最值得讲的部分）：
1. 营业额只算 `Payment.status='success'`，不算所有订单。
2. 趋势按 `paid_at`（实际支付时间），不按 `created_at`——否则跨天订单算错日子。
3. 无评价返回 `avg_rating=None`，不返回 0 或默认 5.00；趋势缺的天补 0，不让折线跨空档说谎。

**常见追问**：
- Q：为什么这些口径重要？→ 统计口径错了，图表越漂亮误导越大。我把口径写进文件头和注释，测试和前端都按这个来。

---

### 亮点 E：派单推荐 —— 可解释打分，不替代抢单

**一句话**：只读推荐 Top N，按同服/在线/评分/经验/负载打分，分数拆解 `reasons` 返回给前端；推荐只排序，不破坏并发抢单语义。

**代码锚点**：`app/services/recommend_service.py` 的 `score_one()`；路由 `GET /commissions/{id}/recommendations`

权重：同服 +40、在线 +20、评分基准 3 分每分 +10、经验每单 +2（封顶 10 单）、负载每在途单 -8；`review_count=0` 不加评分分；同分按 id 升序。

**边界感（加分话术）**："AI 不替代判定，只压缩人的阅读成本"——推荐只是排序，最终还是冒险家自己抢单。这个边界讲出来，比堆技术名词值钱。

---

### 亮点 F：审核闸门 —— 一个业务规则守两处

**一句话**：冒险家必须审核通过才能接单；闸门放在 `accept_order` 业务层，不是只靠前端藏按钮。

**代码锚点**：`app/services/commission_state.py:60` 的 `await require_approved(db, adventurer_id)`；`app/services/audit_service.py`

**为什么重要**：前端拦截是体验层，后端闸门才是真校验。未过审接单返回 403 `ADVENTURER_NOT_APPROVED`。

---

## 2. 完整度账本（被问"做完了吗"时诚实答）

| 维度 | 数字 / 状态 |
|---|---|
| 提交 | 46 次，2026-10-20 → 2026-11-29 |
| 代码 | 后端 3037 行（不含测试）、前端 1861 行 |
| 测试 | 14 个文件、244 用例全绿（~5s） |
| 部署 | 阿里云 ECS + Docker Compose + Nginx + Alembic 自动迁移 + 定时备份 |
| 路由页 | 前端 9 个视图，按角色对称显隐 |
| 计划内未完成 | WebSocket 广播、对账脚本/争议仲裁、结算单导出、争议摘要 |

**"没做完的部分怎么答"**（别硬撑）：
> 最初设计里的 WebSocket 广播、对账脚本这些我没做——当时把精力放在主链路的正确性和测试覆盖上。我判断对一个实习生项目，把状态机、并发、幂等这几块做扎实，比多铺两个模块更有价值。如果继续做，我会优先补 WebSocket，因为它和已有的大厅缓存、压测数据能串起来。

---

## 3. 反问环节可以问的（准备 2 个就够）

- "这个项目我做了完整的并发验证，想了解下贵团队日常怎么处理并发场景的测试？"
- "我在项目里用了 Redis 旁路缓存，想问问这边缓存一致性一般怎么设计？"

---

## 4. 上场前 10 分钟核对清单

- [ ] `app/core/state_machine.py` 的 9 态名称过一遍
- [ ] `app/services/commission_state.py:58` CAS 抢单代码看一眼
- [ ] `app/services/payment_service.py:55` 幂等三层能说出顺序
- [ ] `docs/bench_three_rulers.md` 的 QPS/p50 数字和三层判据扫一眼
- [ ] `app/services/stats_service.py` 的三个口径能复述
- [ ] 244 passed 这个数字记得住（别说到 226 那种旧数）

> 最后提醒：所有话术是**框架不是台词**。用你自己的话讲，卡壳就回到"现象 → 原因 → 我怎么做的 → 怎么验证的"这条主线。
