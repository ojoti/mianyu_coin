# 平台币插件 (MianyuCoin)用户QQ群:1078449311

**插件标识: `MianyuCoin`（目录 `mianyu_coin`，命名空间 `addon\mianyu_coin`，数据表前缀 `addon_mianyu_coin_`）。**

适用于 IDCSmart/魔方财务 V10 的平台币插件。**兼容官方主题组件**（会员中心 finance 平台币 Tab、商品页 coinActive 活动组件、支付弹窗 payDialog 平台币抵扣），核心订单页自动识别。

平台币以**额度包**（代金券式）为载体：按活动场景自动发放（充值/累计消费/单笔消费/订购/注册/等级/定向/标准领取），每笔发放带独立有效期、使用范围与周期限制；订单支付时按"先到期先扣"抵扣，退款按比例退还。

## 标识与兼容机制（重要）

主题与核心对平台币的对接是按**官方插件名 `Coin`** 硬编码的（`havePlugin("Coin")`、`v-plugin="'Coin'"`、`class_exists('addon\coin\model\CoinConfigModel')`、订单项类型 `addon_coin_coupon`）。本插件标识改为 `MianyuCoin` 后，通过以下**零主题改动**方式保持全兼容：

| 对接点 | 处理方式 |
|---|---|
| 主题 `havePlugin("Coin")` / `v-plugin` 门禁 | 注入钩子（`clientarea_view_append` + `cart_view_append`）在页面给 `#addons_js` 补一条 `Coin` 别名，主题原生 Tab/弹窗/组件照常渲染 |
| 主题硬编码接口 `/console/v1/coin/*` | 路由**保留 `/coin/*`**（官方契约路径），控制器指向本插件 |
| 核心 `addon\coin\model\CoinConfigModel` | `common.php` 注册兼容自动加载器，从 `compat/model/` 提供该类 |
| 核心订单项类型 `addon_coin_coupon` | 保持原值不变 |

> 因此**不要**删除 `compat/` 目录与 `common.php` 中的兼容加载器；主题侧无需任何修改。

## 功能总览

### 八类活动（后台"活动管理"维护）
| 类型 | 触发方式 | 说明 |
|---|---|---|
| 标准送 default | 用户在平台币页手动领取 / 管理员发放 | 可设每人限领次数、领取时间窗 |
| 充值送 recharge | 充值订单支付后自动 | 梯度(满X送Y)或比例(按充值额%)，受"单笔赠送上限"约束 |
| 用户属性送 property | 新注册一次性/周期性；指定等级周期性 | 周期发放由每日定时任务执行 |
| 累计消费送 total_consume | 累计消费(不含充值单)达标 | total 达标一次 / stage 每满X送Y可多次 |
| 单笔消费送 single_consume | 单笔消费订单支付后 | 金额梯度，可限定指定商品 |
| 订购送 order | 购买指定商品后 | 按商品组配置赠送，可设同商品同单仅一次 |
| 每满送 full_gift | 新购/续费/升级场景 | 每满X元送Y，可设每客户限领次数、商品范围 |
| 定向送 directed | 管理员后台手动发放 | 可仅用于指定商品/产品 |

所有活动通用配置：生效日期（立即/发放N天后生效）、有效期（不限/限期）、使用范围（订购/续费/升级/按需转包月）、可用商品、周期限制（月/季/半年/1/2/3年）。

### 全局设置（对照官方后台）
平台币名称/描述、退款按比例退还、会员中心侧栏展示活动、购物车展示折扣、代理使用平台币、单笔充值赠送上限、用户余额上限、同类活动叠加、实名后才可使用、可与活动促销/优惠码/代金券/等级折扣同用、单次抵扣限制（固定额度/比例 + 最大比例% + 最多张数）。

### 订单抵扣（官方 /coin/pay 契约）
- `POST console/v1/coin/pay` 分配/释放抵扣：写 `addon_coin_coupon` 订单项并扣减订单金额；未支付订单可反复改选；已取消订单由定时任务自动释放占用。
- 订单支付成功后实际扣减额度包并记账（幂等）；退款按比例退还平台币（全局开关）。
- 跨订单防超卖：分配时扣除其他未支付订单的占用。
- 全局单次抵扣限制（比例模式按订单金额封顶、张数上限）。

### 保留 v1 能力
统一账本流水（全部变动含额度包级联记录）、每日签到（连签奖励）、用户转账（手续费/限额/黑名单）、余额兑换平台币、平台币提现到系统余额（审核制）、管理员发放/扣除/冻结/解冻（额度包承载）、事件任务奖励、多币种、每日对账、CSV 流水导出、审计日志。

## 安装

1. 将 `coin` 目录放入 `public/plugins/addon/`（插件标识必须为 `coin`，主题与核心按 `Coin` 识别）。
2. 后台 → 插件管理 → 安装"平台币"。安装自动建表（14 张）、默认币种(代码 COIN)、通知动作与钩子。
3. 后台 → 平台币 → 设置 中开启功能与全局限制；"活动管理"新建活动并配置发放规则。
4. 客户端无需模板：官方主题自动渲染（finance 页平台币 Tab、商品页活动、支付弹窗抵扣）。

## 官方契约接口（客户端 `/console/v1/coin`，需登录）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/client/coupon` | 平台币概览: name/leave_amount/available_coin/home_show_coin_activity 等 |
| GET | `/recharge` | 平台币页详情(名称/总额度/兑换比例/描述) |
| GET | `/wait_get` | 可领取活动列表(标准送) |
| POST | `/{id}/get` | 领取活动平台币 |
| GET | `/coupon?status=active\|used_up\|expired&page=&limit=` | 我的额度包列表(含使用规则快照) |
| GET | `/coupon/{id}/use_detail` | 额度包逐笔使用明细(抵扣额+抵扣后剩余) |
| GET | `/rules?product_id=&host_id=` | 活动规则列表(coinActive 组件渲染) |
| GET | `/pay?order_id=` | 支付页可用额度包(id/name/leave_amount/有效期) |
| POST | `/pay` | 应用/释放抵扣 `{order_id,use,auto,coin_coupon_ids}` → `{coin_amount,coin_coupons_count,coin_coupons,amount}` |

核心对接：核心 `OrderModel` 通过 `class_exists('addon\coin\model\CoinConfigModel')` 探测，本插件由 `compat/model/CoinConfigModel.php` 提供该类（命名空间保留 `addon\coin\model`），返回平台币名称等配置（订单页"网关+平台币"标识）；上游代理走同一 `POST /coin/pay`（auto=1）。

## 后台接口（`/{后台目录}/v1/coin`）

- 设置 `GET/PUT settings`；币种 CRUD；钱包列表/搜索；发放扣除 `POST adjust`；冻结/解冻（额度包级实际扣减与返还）
- 活动管理：`GET activities`、`GET activities/:id`、`POST activities`、`PUT activities/:id/revoke`、`DELETE activities/:id`
- 发放管理：`GET grants`、`POST grants`(手动/定向发放)、`PUT grants/revoke`(单个/批量撤销)
- 流水：`GET ledger`、`GET ledger/export`(CSV)；签到/转账/提现审核；黑名单；任务规则
- 对账：`GET dashboard`、`POST recon/run`、`GET recon/snapshots`；审计 `GET admin_logs`；自检 `GET schema/check`

## 内部服务（供其他插件调用）

```php
use addon\mianyu_coin\logic\CoinService;
use addon\mianyu_coin\logic\GrantLogic;

CoinService::balance($clientId, $currencyId);            // 钱包余额
CoinService::consume($clientId, $cid, '10.00', $bizNo);  // 通用消费(额度包FIFO,幂等)
CoinService::reward($clientId, $cid, '5.00', $bizNo);    // 通用奖励(独立额度包)
GrantLogic::issue([...]);                                // 自定义发放(带有效期/使用范围)
GrantLogic::consumeFIFO(...);                            // 自定义消费(可过滤场景/商品)
```

失败统一抛出 `addon\mianyu_coin\logic\CoinException`。

## 定时任务（minute_cron 钩子，每日一次）

1. 额度包过期销毁（剩余额度扣减并记账）
2. 活动周期性发放（用户属性送 register-cycle / level）
3. 已取消订单释放平台币占用
4. 每日对账快照（钱包合计 = 流水净额，不平写系统告警）

## 数据表（前缀 `addon_mianyu_coin_`）

currency 币种 / wallet 钱包 / ledger 流水(统一账本) / grant 额度包 / activity 活动 / order_consume 订单抵扣 / sign_log 签到 / transfer 转账 / withdraw 提现 / blacklist 黑名单 / admin_log 审计 / rule 任务规则 / recon 对账 / lot(v1批次,兼容保留)

## 注意事项

- v1 → v2 升级自动执行：ledger 补 `grant_id` 列；存量钱包余额幂等迁移为"存量余额"额度包。
- **额度包撤销**：剩余额度回收销毁；已消费部分不追回。
- 活动撤销不影响已发放额度包；删除活动要求无发放记录。
- 卸载插件会删除全部平台币数据表，请先导出流水备份。
- 建议先在测试环境验证活动发放与支付抵扣流程后再上线。
