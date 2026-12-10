# DP Hub Admin · Cross Sell Management

[打开 GitHub Pages 原型](https://lkbdesigner.github.io/dp-hub-admin/cross-sell/)

Cross Sell Management 是管理订单详情页品类推荐关系的交互原型，涵盖 3.8 映射列表和 3.9 新增品类映射。

## 使用方式

- 线上打开 GitHub Pages，或在浏览器中直接打开 [index.html](./index.html)。HTML 已内嵌运行依赖，可以离线使用。
- 通过 **Shopee** 和 **Shoppepay** 两个页签切换平台。市场、环境和平台分别参与配置隔离。
- 用源订单品类精确筛选映射。列表显示当前生效目标、映射类型及相应的编辑、恢复默认或删除操作。
- 点击 **Add Category**。源品类分为 `Available to select` 和 `Already configured`，后者置灰。空组显示说明。选定源品类和单个目标后，可预览生效关系再确认保存。
- 在 **TH / UAT** 下可试用两条预置的本地新增映射及其删除操作。
- 在页面地址末尾加上 `?mode=readonly` 可预览只读状态。

原型使用示例数据，配置保存在当前浏览器。品类能力、账号权限及保存操作均为本地演示。
