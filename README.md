## 接入方式

| 客户端 / 接入方式 | 
| --- | --- | --- |
| **Clash Verge Rev** | ✅ Available | 
| **3X-UI 全局路由规则 → Mihomo** | ✅ Available | 
| **Shadowrocket** | ✅ Available | 
| **v2rayN** | 🧪 Beta | 直连 / 代理分流；可选用同名策略组让 AI、金融、流媒体走固定出口 |


## 安装

### Clash Verge Rev

在目标订阅中打开 **Subscription Extension Script / 订阅扩展脚本**，复制对应 JS 的完整内容，粘贴、保存并重新更新订阅。

- **标准版 Standard：** [打开 / 复制 JS]()
- **精细版 Fine-grained：*https://raw.githubusercontent.com/Mjdjz/V-rules/refs/heads/main/mihomo/editions/vrules-strict.js* [打开 / 复制 JS]()

标准版适合大多数用户；精细版进一步拆分 Apple / iCloud、银行、证券 / 券商、支付 / 跨境金融、虚拟货币等出口。


### 3X-UI 全局路由规则

**标准版 Standard**
```text

```

**精细版 Fine-grained**
```text

```

把对应 Raw URL 填入 3X-UI 的 **全局路由规则**。


### Shadowrocket

使用完整远程配置：

```text

```

导入后关闭 **简单模式**。当前提供海外应用、流媒体、AI 服务、金融服务、中国大陆 / 私有网络 DIRECT，以及原生 `FINAL,PROXY` 兜底。


### v2rayN（Beta）

路由规则集：

```text

```

在 v2rayN 中打开 **设置 → 路由设置 → 添加规则集**，别名填 `Vrules`，点 **从订阅 Url 中导入规则** 并粘贴上面的地址，确定后在主界面底部路由下拉框选择 `Vrules`。

默认所有代理场景都走当前选中的节点。如果想让某类场景走固定出口，在 **配置项 → 添加策略组** 里建一个备注为 `Vrules-AI`、`Vrules-金融` 或 `Vrules-流媒体` 的策略组即可；没有建组的场景会自动回落到当前节点，不会变成直连。


## 场景怎么选？

### 标准版 Standard

`🌐 海外应用 → 📺 流媒体 → 🤖 AI 服务 → 💳 金融服务 → 🚀 漏网之鱼`

适合希望界面简单、只需要控制主要业务出口的用户。

### 精细版 Fine-grained

在海外应用、流媒体和 AI 服务之外，进一步独立：

`🍎 Apple / iCloud → 🏦 银行服务 → 📈 证券 / 券商 → 💳 支付 / 跨境金融 → 💰 虚拟货币`

适合需要分别固定不同敏感业务出口的用户。

> Shadowrocket 当前使用单一配置，不区分 Standard / Fine-grained。


---


