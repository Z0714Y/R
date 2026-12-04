**2026-12-04 12:42 · ko**

**resource-parser.js**（修改） · +123 / -38

<details>
<summary>展开差异（+123 / -38）</summary>

```diff
@@ -1,5 +1,5 @@
 /** 
+☑️ 资源解析器 ©𝐒𝐡𝐚𝐰𝐧  ⟦2026-12-04 09:44⟧
-☑️ 资源解析器 ©𝐒𝐡𝐚𝐰𝐧  ⟦2026-12-03 14:34⟧
 ----------------------------------------------------------
 🛠 发现 𝐁𝐔𝐆 请反馈: https://t.me/ShawnKOP_Parser_Bot
 ⛳️ 关注 🆃🅶 相关频道: https://t.me/QuanX_API
@@ -1230,6 +1230,7 @@
   ssocks: "SOCKS"
 }
 const nodeSkipped = new Map()
+const hy2TLSAdjustments = new Map()
 const preparedNodeSources = []
 const noticeExampleLimit = 3
 const noticeDetailNumbers = ["1️⃣", "2️⃣", "3️⃣"]
@@ -1846,6 +1847,14 @@
     }
     if (nodes.length && Psfilter) nodes = FilterScript(nodes, Psfilter)
     nodeCounts.filtered = converted - nodes.length
+    var adjustmentGroups = new Map()
+    if (hy2TLSAdjustments.size && !PRelay) {
+      for (var row of new Set(nodes)) {
+        for (var source of hy2TLSAdjustments.get(row) || []) {
+          RecordNodeReason(adjustmentGroups, "hysteria2", source.hy2TLSAdjustment, true, source)
+        }
+      }
+    }
 
     if (nodes.length) {
       if (Prrname) {
@@ -1882,7 +1891,7 @@
         expire_date: 1854193966
       }
     }
+    NotifyNodeResult(nodes.length, "", "", nodeContent, [...adjustmentGroups.values()])
-    NotifyNodeResult(nodes.length, "", "", nodeContent)
     var allFiltered = converted > 0 && nodeCounts.filtered == converted
     if (!output && !allFiltered) {
       if (loonRemote?.count) return ""
@@ -1966,14 +1975,15 @@
   return details
 }
 
+function NotifyNodeResult(kept, title = "", nextStep = "", nodeContent = "", adjustments = []) {
-function NotifyNodeResult(kept, title = "", nextStep = "", nodeContent = "") {
   var reasons = Array.from(nodeSkipped.values())
+  var adjusted = adjustments.reduce((sum, group) => sum + group.count, 0)
   var providerCount = clashProviderEntries.size
   var action = providerCount && !(version && version < 670) ?
     AddResourceURL({
       server_remote: [...clashProviderEntries.values()]
     }) : LoonRemoteAction()
+  var critical = adjusted > 0 || reasons.some(item => item.critical) || nodeIssues.length > 0 || providerCount > 0 ||
-  var critical = reasons.some(item => item.critical) || nodeIssues.length > 0 || providerCount > 0 ||
     !!(loonRemote?.count || loonRemote?.skipped)
   var showSummary = Pntf0 == 1
   var showNodes = Pcnt && nodeContent != ""
@@ -1989,6 +1999,7 @@
     else if (!PNS && loonRemote?.count && !filteredOut) title = "ℹ️ 检测到 Loon 远程资源"
     else if (!kept) title = filteredOut ? "⚠️ 筛选后无节点" : "❌ 未导入节点"
     else if (PNS) title = "⚠️ " + PNS + " 条节点未导入"
+    else if (adjusted) title = "⚠️ 节点校验设置已调整"
     else if (critical) title = "⚠️ 节点处理需检查"
     else if (showNodes) title = "ℹ️ 节点解析明细"
     else title = showSummary ? "✅ 节点解析完成" : "ℹ️ 订阅流量"
@@ -2002,6 +2013,7 @@
     ]) {
     if (!(label == "跳过" && skipInTitle) && (count || showAllCounts)) counts.push(label + " " + count + " 条")
   }
+  if (adjusted) counts.push("校验调整 " + adjusted + " 条")
 
   var details = []
   if (nextStep) details.push(nextStep)
@@ -2014,7 +2026,7 @@
   details.push(...LoonRemoteDetails(action))
 
   var limit = noticeDetailLimit - Number(!!nodeFlow)
+  details.push(...NoticeFailureDetails(reasons.concat(adjustments), PNS + adjusted, limit - details.length))
-  details.push(...NoticeFailureDetails(reasons, PNS, limit - details.length))
   details.push(...nodeIssues.slice(0, limit - details.length))
   if (showSummary) {
     if (nodeCounts.unnamed) details.push("补全 " + nodeCounts.unnamed + " 个空节点名。")
@@ -3962,7 +3974,14 @@
     }
     if (hy2Kind) {
       node = HY2Convert(hy2Kind, list0[i], source)
+      if (node) {
+        QXlist.push(node)
+        if (source.hy2TLSAdjustment) {
+          var adjustedSources = hy2TLSAdjustments.get(node) || []
+          adjustedSources.push(source)
+          hy2TLSAdjustments.set(node, adjustedSources)
+        }
+      }
-      if (node) QXlist.push(node)
       continue
     }
     var mieruKind = MieruLineKind(row)
@@ -4762,13 +4781,11 @@
   })
 }
 
+function RecordNodeReason(groups, protocol, reason, critical, source) {
-function NodeSkip(protocol, reason, critical = false, source = {
-  format: "QuanX 结果"
-}) {
   var key = typeof protocol == "string" ? protocol.toLowerCase() : ""
   var label = Object.prototype.hasOwnProperty.call(nodeProtocolLabels, key) ? nodeProtocolLabels[key] : "节点"
   var group = label + "\n" + source.format + "\n" + reason
+  var item = groups.get(group)
-  var item = nodeSkipped.get(group)
   if (!item) {
     item = {
       label,
@@ -4777,7 +4794,7 @@
       critical: false,
       samples: []
     }
+    groups.set(group, item)
-    nodeSkipped.set(group, item)
   }
   item.count++
   item.critical ||= critical
@@ -4785,6 +4802,12 @@
     var sample = source.raw + (source.fields ? "\n（节点字段）" : "")
     if (!item.samples.includes(sample)) item.samples.push(sample)
   }
+}
+
+function NodeSkip(protocol, reason, critical = false, source = {
+  format: "QuanX 结果"
+}) {
+  RecordNodeReason(nodeSkipped, protocol, reason, critical, source)
   PNS++
   return ""
 }
@@ -4875,8 +4898,8 @@
   if (at < 1 || !address) NodeInvalid("缺少服务器或认证密码")
   var params = NodeQuery(match[2])
   if (params.ech || params.alpn && params.alpn != "h3") NodeInvalid("当前目标格式无法等价保留 URI 连接参数")
+  var allowInsecure = NodeBool(params.allowinsecure)
+  var insecure = NodeBool(params.insecure, allowInsecure ?? false)
-  if (params.insecure !== undefined && params.allowinsecure !== undefined &&
-    NodeBool(params.insecure) != NodeBool(params.allowinsecure)) NodeInvalid("URI 证书校验开关冲突")
   var ports = address[2] || "443"
   var gecko = /^gecko$/i.test(params.obfs || "")
   var geckoKey = params["gecko-password"]
@@ -4884,14 +4907,17 @@
     (geckoKey !== undefined && params["obfs-password"] !== undefined && geckoKey !== params["obfs-password"])) {
     NodeInvalid("混淆模式与密钥字段冲突")
   }
+  var certPin = params.pinsha256
+  // QuanX 开启验证并指定证书指纹时，只核对指纹，跳过常规证书校验。
   return {
     host: address[1],
     port: ports.split(/[,-]/)[0],
     auth: decodeURIComponent(match[1].slice(0, at)),
     name: params.tag || decodeURIComponent(match[3] || ""),
     sni: params.sni || params.peer,
+    verification: insecure && !certPin ? "false" : "true",
+    insecureConflict: allowInsecure !== undefined && insecure !== allowInsecure ? insecure : undefined,
+    certPin,
-    verification: NodeBool(params.insecure, NodeBool(params.allowinsecure, false)) ? "false" : "true",
-    certPin: params.pinsha256,
     udp: params.udp,
     obfs: params.obfs,
     key: params.obfs ? params["obfs-password"] || params[gecko ? "gecko-password" : "salamander-password"] : params["salamander-password"],
@@ -5077,7 +5103,74 @@
     !/[,\x00-\x1f\x7f\u0085\u2028\u2029]/.test(value)
 }
 
+function HY2TLS(node, adjustments) {
+  var verification = node.verification
+  if (verification !== undefined && !/^(?:true|false)$/i.test(verification)) verification = NodeVerifyName(verification)
+  else if (verification !== undefined) verification = verification.toLowerCase()
+  var certPin = NodePin(node.certPin)
+  var keyPin = NodePin(node.keyPin)
+  var verifyOverride = TLSCertDomainValue(Pcert0)
+  var verifyByName = verifyOverride && verifyOverride != "true" && verifyOverride != "false"
+  var certOverride = Pcsha256 && NodePin(decodeURIComponent(Pcsha256))
+  var keyOverride = Ppsha256 && NodePin(decodeURIComponent(Ppsha256))
+  var hasPinOverride = certOverride || keyOverride
+  var sourceDisabled = verification == "false"
+  // 来源的指纹方式须能等价转换，或由明确指定的校验方式替代。
+  if ((node.pinOnly || (!node.native && sourceDisabled && (certPin || keyPin))) &&
+    !hasPinOverride && verifyOverride != "false" && !verifyByName) {
+    NodeInvalid("当前目标格式无法等价保留仅凭指纹验证的设置")
+  }
+  verification = verifyOverride || verification
+
+  if (verifyOverride == "false" || (verification == "false" && !hasPinOverride)) {
+    if (certPin || keyPin || hasPinOverride) {
+      adjustments.push("校验开关优先，已按" + (verifyOverride ? "资源参数 " + certKey : "来源 tls-verification") +
+        " 关闭证书校验，忽略 SHA-256 指纹")
+    }
+    return {
+      verification,
+      certPin: "",
+      keyPin: ""
+    }
+  }
+  if (hasPinOverride) {
+    var conflict = keyOverride ? certOverride || certPin || (keyPin && keyPin != keyOverride) :
+      keyPin || (certPin && certPin != certOverride)
+    if (conflict || node.pinOnly || (verification && verification != "true")) {
+      adjustments.push("校验参数冲突，已采用资源参数 " +
+        (keyOverride ? "psha 指定的公钥指纹" : "csha 指定的证书指纹"))
+    }
+    return {
+      verification: "true",
+      certPin: keyOverride ? "" : certOverride,
+      keyPin: keyOverride
+    }
+  }
+  if (verifyByName && (certPin || keyPin)) {
+    adjustments.push("已采用资源参数 " + certKey + " 指定的校验域名，忽略来源指纹")
+    return {
+      verification,
+      certPin: "",
+      keyPin: ""
+    }
+  }
+  if (certPin && keyPin) {
+    adjustments.push("同时设置了证书和公钥指纹，已采用公钥指纹")
+    certPin = ""
+  }
+  if (certPin || keyPin) {
+    if (sourceDisabled) adjustments.push("已按资源参数 " + certKey + " 开启校验并启用来源指纹")
+    else if (verification && verification != "true") adjustments.push("指纹校验优先，忽略来源校验域名")
+    verification = "true"
+  }
+  return {
+    verification,
+    certPin,
+    keyPin
+  }
+}
+
+function HY2Serialize(node, adjustments) {
-function HY2Serialize(node) {
   var host = NodeHost(node.host)
   if (node.native) host = node.host // 保留原生地址的方括号写法或无括号写法。
   if (!NodeSafeValue(node.auth)) NodeInvalid("认证密码缺失或含 QuanX 无法安全表示的字符")
@@ -5104,26 +5197,15 @@
       NodeInvalid((gecko ? "Gecko" : "Salamander") + " 密钥缺失、少于 4 字节或无法安全表示")
     }
   }
+  var {
+    verification,
+    certPin,
+    keyPin
+  } = HY2TLS(node, adjustments)
+  if (node.insecureConflict !== undefined) {
+    var method = verification == "false" ? "关闭证书校验" : keyPin ? "核对公钥指纹" :
+      certPin ? "核对证书指纹" : "使用常规证书校验"
+    adjustments.unshift("URI 校验开关冲突，优先读取 insecure=" + Number(node.insecureConflict) + "。最终" + method)
-  var verification = node.verification
-  if (verification !== undefined && !/^(?:true|false)$/i.test(verification)) verification = NodeVerifyName(verification)
-  else if (verification !== undefined) verification = verification.toLowerCase()
-  var certPin = NodePin(node.certPin)
-  var keyPin = NodePin(node.keyPin)
-  // QuanX 忽略关闭验证时的指纹；Surge/Mihomo 另有替代常规验证的指纹模式。
-  if (node.pinOnly || (verification == "false" && (certPin || keyPin))) {
-    NodeInvalid("当前目标格式无法等价保留仅凭指纹验证的设置")
-  }
-  verification = TLSCertDomainValue(Pcert0) || verification
-  var certOverride = Pcsha256 && NodePin(decodeURIComponent(Pcsha256))
-  var keyOverride = Ppsha256 && NodePin(decodeURIComponent(Ppsha256))
-  if ((certPin && certOverride && certPin != certOverride) ||
-    (keyPin && keyOverride && keyPin != keyOverride) ||
-    (certPin && !keyPin && keyOverride)) NodeInvalid("资源参数与来源指纹冲突")
-  certPin = certPin || certOverride
-  keyPin = keyPin || keyOverride
-  if (certPin || keyPin) {
-    if (verification == "false") NodeInvalid("关闭证书验证会使 SHA-256 指纹失效")
-    verification = verification || "true"
   }
   var udp = NodeBool(node.udp, node.native ? undefined : true)
   if (Pudp0 == 1 || Pudp0 == -1) udp = Pudp0 == 1
@@ -5167,8 +5249,11 @@
   if (!HY2Supported) return NodeSkip("hysteria2", "需要 Quantumult X build 965+", true, source)
   try {
     var line = kind == "clash" ? "" : input.trim()
+    var adjustments = []
+    var row = HY2Serialize(kind == "uri" ? HY2URI(line) : kind == "surge" ? HY2Surge(line) :
+      kind == "loon" ? HY2Loon(line) : kind == "quanx" ? HY2QuanX(line) : HY2Clash(input), adjustments)
+    if (adjustments.length) source.hy2TLSAdjustment ??= adjustments.join("。")
+    return row
-    return HY2Serialize(kind == "uri" ? HY2URI(line) : kind == "surge" ? HY2Surge(line) :
-      kind == "loon" ? HY2Loon(line) : kind == "quanx" ? HY2QuanX(line) : HY2Clash(input))
   } catch (err) {
     return NodeSkip("hysteria2", err.nodeReason || "无法安全读取节点字段", !!err.nodeReason, source)
   }
```
</details>

更新数量：1
**2026-12-04 04:57 · ko**

**resource-parser.js**（修改） · +1140 / -196

<details>
<summary>展开差异（+1140 / -196）</summary>

```diff
@@ -1,5 +1,5 @@
 /** 
+☑️ 资源解析器 ©𝐒𝐡𝐚𝐰𝐧  ⟦2026-12-03 14:34⟧
-☑️ 资源解析器 ©𝐒𝐡𝐚𝐰𝐧  ⟦2026-12-02 13:47⟧
 ----------------------------------------------------------
 🛠 发现 𝐁𝐔𝐆 请反馈: https://t.me/ShawnKOP_Parser_Bot
 ⛳️ 关注 🆃🅶 相关频道: https://t.me/QuanX_API
@@ -69,6 +69,7 @@
   ❖ 说明: https://github.com/KOP-XIAO/QuantumultX/pull/9
 
 2⃣️ ⟦𝐫𝐞𝐰𝐫𝐢𝐭𝐞 重写⟧/⟦𝐟𝐢𝐥𝐭𝐞𝐫 分流⟧ ➠ 参数说明:
+⦿ 分流资源可直接读取 𝐕2𝐫𝐚𝐲𝐍 路由规则 JSON 数组，支持域名及 IP 段。
 ⦿ in, out, 根据关键词 保留/禁用 相关分流、重写规则;
 ⦿ inhn, outhn, “保留/删除”主机名(𝒉𝒐𝒔𝒕𝒏𝒂𝒎𝒆);
   ❖ 示范: 禁用 "淘宝比价" 及 "weibo" 的 js 同主机名
@@ -94,6 +95,7 @@
 3⃣️ 其他参数
 ⦿ build 921+ 的远程 HTTP(S) 资源可用 UA=1，以 Shadowrocket 的 User-Agent 重拉一次
   ❖ user-agent=ExampleClient%2F1.0，指定自定义 User-Agent，有值时优先使用
+  ❖ 远程节点订阅默认用 Quantumult X，首轮无法导入且符合条件时换 UA 重试一次。链接参数 UA=0 关闭自动重试
   ❖ 面板「UA 替换」可选 Shadowrocket、Surge iOS、Stash、Loon iOS、Mihomo 或 Clash Verge Rev
 ⦿ 通知参数 ntf=0/1，每次刷新最多显示一条解析结果
   ❖ 𝘀𝗲𝗿𝘃𝗲𝗿/𝗿𝗲𝘄𝗿𝗶𝘁𝗲/𝗳𝗶𝗹𝘁𝗲𝗿 默认提示跳过及异常。ntf=0 仅关键提醒，ntf=1 显示结果汇总
@@ -277,6 +279,7 @@
     if ((build > 0 && build < 921) ||
       (typeof link === "string" && link && !/^https?:\/\//i.test(link))) return [];
 
+    var automatic = resourceType === "server";
     var presets = [{
         label: "Surge iOS",
         agent: "Surge iOS/3618"
@@ -302,9 +305,10 @@
       type: "select",
       key: "UA",
       label: "UA 替换",
+      description: (automatic ? "默认先用 Quantumult X。节点订阅无法导入且符合条件时自动换 UA 重取一次。" : "") +
+        "build 921+ 的远程 HTTP(S) 资源可用所选 UA 重取一次。Shadowrocket 对应 UA=1，自定义使用 user-agent。",
-      description: "build 921+ 的远程 HTTP(S) 资源可用所选 UA 重取一次。Shadowrocket 对应 UA=1，自定义使用 user-agent。",
       options: [{
+          label: automatic ? "自动重试（默认）" : "Quantumult X 默认",
-          label: "Quantumult X 默认",
           value: ""
         },
         {
@@ -822,7 +826,9 @@
 
   // 单选项携带对应的 UA 参数，保留旧链接中预设与自定义值的组合。
   if (values.UA !== undefined) {
+    var defaultUA = values.UA === "0" &&
+      (typeof $resource === "undefined" || String($resource?.type || "").toLowerCase() !== "server");
+    values.UA = values.UA && !defaultUA ? "UA=" + values.UA : "";
-    values.UA = values.UA === "" || values.UA === "0" ? "" : "UA=" + values.UA;
   }
   if (customUserAgent !== undefined) {
     try {
@@ -855,7 +861,8 @@
         if (!clone.options.some(function(option) {
             return option.value === clone.value;
           })) {
+          var label = "保留现有值（" + clone.value + "）";
+          if (it.key === "UA") label = clone.value === "UA=0" ? "已关闭自动重试" : "保留现有 UA";
-          var label = it.key === "UA" ? "保留现有 UA" : "保留现有值（" + clone.value + "）";
           clone.options.push({
             label: label,
             value: clone.value
@@ -1229,6 +1236,7 @@
 const noticeDetailLimit = noticeDetailNumbers.length
 const nodeIssues = []
 const clashProviderEntries = new Map()
+var loonProfile, loonRemote
 if (nodeTarget && !useLinkParameters && (resourceParams.get("sfilter") || resourceParams.get("srename"))) {
   nodeIssues.push("脚本参数需在资源链接或路径的 #参数 中设置。")
 }
@@ -1243,9 +1251,13 @@
 const unsupportedProtocolMessage = "Quantumult X 版本暂未支持此协议"
 var nodeFlow = ""
 
+function ProfileSelection() {
+  return PProfile == 0 ? "111" : PProfile == 1 ? "001" : PProfile == 8 ? "010" :
-function ProfileRemoteResources(body) {
-  var selection = PProfile == 0 ? "111" : PProfile == 1 ? "001" : PProfile == 8 ? "010" :
     PProfile == 9 ? "011" : String(PProfile)
+}
+
+function ProfileRemoteResources(body) {
+  var selection = ProfileSelection()
   var sections = body.split(/^[ \t]*\[([\w-]+)\][ \t]*\r?$/m)
   var resources = {}
   var fields = [Field.server, Field.filter, Field.rewrite]
@@ -1259,6 +1271,143 @@
   return resources
 }
 
+function ReadLoonProfile(body) {
+  if (!/^(?:[ \t]*(?:(?:[#;]|\/\/)[^\r\n]*)?\r?\n)*[ \t]*\[[a-z][a-z -]*\][ \t]*(?:\r?\n|$)/i.test(body)) return
+  var parts = body.split(/^[ \t]*\[([a-z][a-z -]*)\][ \t]*\r?$/im)
+  var sections = Object.create(null)
+  for (var i = 1; i + 1 < parts.length; i += 2) {
+    var key = parts[i].toLowerCase()
+    sections[key] = (sections[key] ?? "") + parts[i + 1]
+  }
+  if (["remote proxy", "remote rule", "remote rewrite", "proxy chain"].some(key => key in sections) ||
+    IsLoonPlugin() && sections.rule !== undefined ||
+    sections.proxy !== undefined && (sections.dns !== undefined || sections.proxy.split("\n").some(row => IsLoonNode(row)))) {
+    return sections
+  }
+}
+
+function SelectLoonProfile() {
+  var kind = Pdst === "filter" || Pdst === "rewrite" ? Pdst : nodeTarget ? "server" : typeQ
+  if (kind == "server" && IsLoonPlugin() && loonProfile.proxy === undefined) {
+    typec = "rewrite-loon"
+    return "wrong-field"
+  }
+  loonRemote = LoonRemoteResources(loonProfile, kind == "server" && !PRelay ? ["server", "filter", "rewrite"] : [kind])
+  if (kind == "server") {
+    typec = "server-loon"
+    content0 = loonProfile.proxy ?? ""
+    nodeCounts.emptyList = content0.split("\n").every(IsRuleMetadata)
+    return "Subs"
+  }
+  if (kind == "rewrite") {
+    typec = "rewrite-loon"
+    content0 = Object.keys(loonProfile).filter(section => ["rule", "rewrite", "url rewrite", "script", "mitm"].includes(section))
+      .map(section => "[" + section + "]\n" + loonProfile[section]).join("\n")
+    return "sgmodule"
+  }
+  typec = "filter-loon"
+  content0 = loonProfile.rule ?? ""
+  return "Rule"
+}
+
+function LoonRemoteResources(sections, kinds) {
+  var result = {
+    resources: {},
+    count: 0,
+    skipped: 0
+  }
+  for (var kind of kinds) {
+    var section = {
+      "server": "remote proxy",
+      "filter": "remote rule",
+      "rewrite": "remote rewrite"
+    } [kind]
+    var entries = new Set()
+    for (var row of (sections[section] ?? "").split("\n")) {
+      if (IsRuleMetadata(row)) continue
+      try {
+        var entry = LoonRemoteEntry(row.trim(), kind)
+        entries.add(entry)
+      } catch (err) {
+        result.skipped++
+      }
+    }
+    if (entries.size) {
+      result.resources[Field[kind]] = [...entries]
+      result.count += entries.size
+    }
+  }
+  return result
+}
+
+function LoonRemoteEntry(row, kind) {
+  var parts = SplitLoonFields(row)
+  var url = parts.shift()
+  var name = ""
+  var label = !/^(?:https?:\/\/|")/i.test(url) && /^([^=]+)=\s*(.+)$/.exec(url)
+  if (label) {
+    name = label[1].trim()
+    url = label[2]
+  }
+  url = LoonUnquote(url).split("#", 1)[0]
+  var address = /^https?:\/\/(\[[a-f\d:.]+\]|[a-z\d.-]+)(?::(\d{1,5}))?(?=[/?]|$)/i.exec(url)
+  if (!address || url == link0.split("#", 1)[0]) NodeInvalid("Loon 远程资源地址无效")
+  NodeHost(address[1])
+  if (address[2]) NodePort(address[2])
+  var options = ReadLoonOptions(parts)
+  var booleanParams = {
+    "udp": "udp",
+    "fast-open": "tfo",
+    "vmess-aead": "aead",
+    "skip-cert-verify": "cert"
+  }
+  if (Object.keys(options).some(key => !/^(?:tag|enable|enabled|policy|interval|update-interval|img-url)$/.test(key) &&
+      !(kind == "server" && (/^(?:parser-enabled?|block-quic|flexible-sni)$/.test(key) ||
+        Object.prototype.hasOwnProperty.call(booleanParams, key))))) {
+    NodeInvalid("Loon 远程资源含无法等价保留的选项")
+  }
+  if (NodeBool(options["flexible-sni"], false) ||
+    NodeBool(options["block-quic"], false) && options.udp !== "false") NodeInvalid("Loon 远程资源含无法等价保留的连接选项")
+  var parameters = []
+  if (kind == "server") {
+    for (var [key, parameter] of Object.entries(booleanParams)) {
+      var value = options[key]
+      if (value !== undefined && value !== "default") {
+        var enabled = NodeBool(value)
+        parameters.push(parameter + "=" + ((key == "skip-cert-verify" ? !enabled : enabled) ? "1" : "-1"))
+      }
+    }
+  }
+  name = options.tag || name || "Loon 远程资源"
+  if (!ValidPolicy(name)) NodeInvalid("Loon 远程资源名称无效")
+  var entry = ResourceRemoteEntry(url + (parameters.length ? "#" + parameters.join("&") : ""), name)
+  if (!entry) NodeInvalid("Loon 远程资源地址无效")
+  var enabled = NodeBool(options.enabled ?? options.enable, undefined)
+  if (enabled !== undefined) entry += ", enabled=" + enabled
+  var interval = options["update-interval"] ?? options.interval
+  if (interval !== undefined) {
+    if (!/^-?\d+$/.test(interval) || !Number.isSafeInteger(Number(interval))) NodeInvalid("Loon 远程资源间隔无效")
+    entry += ", update-interval=" + Number(interval)
+  }
+  if (options.policy) {
+    if (kind != "filter" || !ValidPolicy(options.policy)) NodeInvalid("Loon 远程资源策略无法等价保留")
+    entry += ", force-policy=" + NormalizeRulePolicy(options.policy)
+  }
+  return entry
+}
+
+function LoonRemoteAction() {
+  return loonRemote?.count && !(version && version < 670) ? AddResourceURL(loonRemote.resources) : undefined
+}
+
+function LoonRemoteDetails(action) {
+  var details = []
+  if (loonRemote?.count) details.push("发现 " + loonRemote.count + " 条 Loon 远程资源。" +
+    (action ? "点按通知，在资源添加页确认。" : "请从源配置复制地址后手动添加。"))
+  if (loonRemote?.skipped) details.push(loonRemote.skipped + " 条 Loon 远程资源需手动处理，涉及地址或附加设置。")
+  return details
+}
+
 //
 //流量信息
 //{bytes_used: 1073741824, bytes_remaining: 2147483648, expire_date: 1653193966}}
@@ -1355,6 +1504,10 @@
 var flag = 1
 var resourceError = ""
 var subscriptionURL = SubscriptionURL(content0)
+const autoRetryEligible = remoteResource && version >= 921 && !inRetry && typeQ === "server" &&
+  !PRelay && PProfile == 0 && Pdst !== "filter" && Pdst !== "rewrite" &&
+  !resourceParams.get("UA") && !retryUserAgent
+var autoRetryAgent = ""
 
 // 订阅二维码先引导添加资源，URL 的 #参数留给添加后的订阅解析。
 if (subscriptionURL) {
@@ -1370,7 +1523,12 @@
   })
 } else {
   total = Parser()
+  if (autoRetryAgent) $done({
+    retry: {
+      user_agent: autoRetryAgent
+    }
+  })
+  else $done(resourceError ? {
-  $done(resourceError ? {
     error: resourceError
   } : {
     content: total,
@@ -1396,23 +1554,44 @@
     if (/^https?:\/\/(?:www\.)?github\.com\//i.test(link0) && IsHTML(content0)) {
       content0 = ToRaw(content0)
     }
+    var loonLink = /^(?:https?:\/\/(?:www\.)?nsloon\.com\/openloon\/|loon:\/\/)import\?(plugin|nodelist|rules|sub)=(.+)$/i.exec(link0)
-    var loonLink = /^https?:\/\/nsloon\.com\/openloon\/import\?plugin=(.+)$/i.exec(link0)
     if (loonLink) {
+      var url = /^https?%3a/i.test(loonLink[2]) ? DecodeParameter(loonLink[2]) : loonLink[2]
+      var section = {
+        plugin: Field.rewrite,
+        nodelist: Field.server,
+        rules: Field.filter,
+        sub: Field.server
+      } [loonLink[1].toLowerCase()]
+      var action = ResourceAddAction(url, section, "Loon 资源")
-      var url = /^https?%3a/i.test(loonLink[1]) ? DecodeParameter(loonLink[1]) : loonLink[1]
-      var action = ResourceAddAction(url, Field[typeQ] || Field.rewrite, "Loon 资源")
       NotifyResource("⚠️ 请添加 Loon 原始资源",
+        [action ? "点按通知，在资源添加页确认原始链接。" : "请复制资源的原始链接后手动添加。"], "", action)
-        [action ? "点按通知，在资源添加页确认原始链接。" : "请复制插件的原始链接后手动添加。"], "", action)
       return ""
     }
     var body = content0.trim()
+    if (!body) return FailInput("订阅返回空内容", "请检查订阅地址和提供方的返回内容。", body)
-    if (!body) return FailInput("订阅返回空内容", "请检查订阅地址和提供方的返回内容。")
     if (body.toLowerCase() == "wrong-link") return FailInput("资源链接无效", "请检查资源地址。")
+    if (IsErrorResponse(body)) return FailInput("订阅返回错误信息", "请检查订阅地址、服务状态或 User-Agent。", body)
-    if (IsErrorResponse(body)) return FailInput("订阅返回错误信息", "请检查订阅地址、服务状态或 User-Agent。")
     // 有可添加条目的配置段优先识别，避免将远程链接当成节点 URI。
     var detectProfile = (!typeU || typeU == "X") && Pdst !== "filter" && Pdst !== "rewrite" && !PRelay &&
       /^(?:[ \t]*(?:[#;][^\r\n]*)?\r?\n)*[ \t]*\[[a-z][\w-]*\][ \t]*(?:\r?\n|$)/i.test(body)
     var profileResources = PProfile != 0 || detectProfile ? ProfileRemoteResources(body) : null
+    if ((!profileResources || !Object.keys(profileResources).length) &&
+      (!typeU || ["X", "nodes", "list", "rule", "module"].includes(typeU))) loonProfile = ReadLoonProfile(body)
+    if (PProfile != 0 && loonProfile) {
+      var selection = ProfileSelection()
+      profileResources = LoonRemoteResources(loonProfile,
+        ["server", "filter", "rewrite"].filter((kind, index) => selection[index] == "1")).resources
+    }
+    var isProfile = PProfile != 0 || (profileResources && Object.keys(profileResources).length)
+    var routingRules = isProfile ? undefined : ReadV2rayNRules(body)
+    if (routingRules !== undefined) {
+      typec = "filter-v2rayn"
+      type0 = typeQ == "filter" || typeQ == "unsupported" ? "Rule" : "wrong-field"
+      if (type0 == "Rule" && routingRules === null) {
+        return FailInput("v2rayN 分流 JSON 无效", "请检查规则数组中的括号、引号和逗号。")
+      }
+    } else type0 = isProfile ? "profile" : loonProfile ? SelectLoonProfile() : Type_Check(content0)
-    type0 = PProfile != 0 || (profileResources && Object.keys(profileResources).length) ? "profile" : Type_Check(content0)
     if (type0 == "wrong-field") {
       var kind = typec.split("-")[0]
       var category = {
@@ -1431,7 +1610,7 @@
       var web = type0 == "web"
       var title = web ? "订阅返回网页" : "资源内容为 JavaScript"
       var step = web ? "请检查订阅是否有效，或确认提供方要求的 User-Agent。" : "请使用节点订阅或相应的重写资源链接。"
+      return FailInput(title, step, web ? body : undefined)
-      return FailInput(title, step)
     }
     if (type0 == "profile") {
       var resources = profileResources || ProfileRemoteResources(body)
@@ -1448,7 +1627,7 @@
       return ""
     }
 
+    return ResourceParse(body, routingRules)
-    return ResourceParse()
   } catch (err) {
     var kind = flag == 2 || typeQ == "rewrite" ? "重写" : flag == 3 || typeQ == "filter" ? "分流" : "节点"
     var title = kind + "解析中断"
@@ -1484,6 +1663,54 @@
   }
 }
 
+function RequestNodeUARetry(body) {
+  if (!autoRetryEligible || body === undefined) return false
+  if (body && (/^\[\s*\]$/.test(body) || body.split("\n").every(IsRuleMetadata))) return false
+  // 没有节点时，筛选正则尚未编译。
+  try {
+    if (Preg) new RegExp(Preg, "i")
+    if (Pregout) new RegExp(Pregout, "i")
+  } catch (err) {
+    return false
+  }
+
+  var message = body.slice(0, 4096)
+  if (message.startsWith("{") && message.length === body.length) {
+    try {
+      var response = JSON.parse(message)
+      var error = response.error
+      message = [response.status, response.code, response.message, response.msg, error, error?.code, error?.message]
+        .filter(value => typeof value == "number" || typeof value == "string")
+        .map(value => String(value).trim()).join("\n")
+    } catch (err) {}
+  } else if (IsHTML(message)) {
+    var headings = [...message.matchAll(/<(title|h1)\b[^>]*>([^<]*)<\/\1\s*>/gi)]
+    message = headings.length ? headings.map(match => match[2].trim()).join("\n") :
+      message.replace(/<!--[\s\S]*?-->|<[^>]*>/g, " ").trim()
+  }
+
+  message = message.replace(/_/g, " ")
+  if (/^(?:HTTP\/[\d.]+[ \t]+)?(?:401|429|5\d\d)(?=[:\s.]|$)/im.test(message) ||
+    /\b(?:too many requests|rate limit(?:ed| exceeded)|internal server error|bad gateway|service unavailable|gateway timeout)\b/i.test(message)) return false
+  if (/^(?:expired|login|log in|sign in)(?:[.!]?$|[ \t]+[-–|][ \t]+)/im.test(message) ||
+    /\b(?:unauthorized|(?:subscription|account|link|token) (?:has |is )?expired|(?:invalid|expired) (?:credentials|subscription|token)|(?:please|must) (?:log in|sign in)|login required)\b/i.test(message) ||
+    /(?:订阅|訂閱|套餐|令牌|账号|帳號)(?:链接|連結)?(?:已经|已經|已)?(?:过期|過期|到期|失效|无效|無效)|(?:请|請)(?:先|重新)?(?:登录|登入)|请求过多|請求過多|服务不可用|服務不可用/.test(message)) return false
+
+  // 仅从明确的客户端要求选择内置 UA。
+  var hint = /(?:\b(?:please use|must use|requires?|only supports?)\s+|(?:请使用|請使用|请改用|請改用|仅支持|僅支援|只支持|只支援|必须使用|必須使用)\s*)(shadowrocket|surge|stash|loon|mihomo|clash\.meta|clash verge rev)(?![\w-]|\.\w)/i.exec(message)
+  var presets = {
+    shadowrocket: UA_Retry,
+    surge: "Surge iOS/3618",
+    stash: "Stash",
+    loon: "Loon/991 CFNetwork/3896.100.1.1.1 Darwin/27.0.0",
+    mihomo: "clash.meta",
+    "clash.meta": "clash.meta",
+    "clash verge rev": "clash-verge/v2.5.10"
+  }
+  autoRetryAgent = hint ? presets[hint[1].toLowerCase()] : UA_Retry
+  return true
+}
+
 function ResourceAddAction(url, field, tag) {
   if (!field || version && version < 670) return
   var entry = ResourceRemoteEntry(url, tag)
@@ -1503,13 +1730,14 @@
   }
 }
 
+function FailInput(title, step, body) {
+  if (RequestNodeUARetry(body)) return ""
-function FailInput(title, step) {
   if (nodeTarget) NotifyNodeResult(0, "❌ " + title, step)
   else NotifyResource("❌ " + title, [step])
   return FailResource(title + "。" + step)
 }
 
+function ResourceParse(body, routingRules) {
-function ResourceParse() {
   var ruleReport = {
     failures: [],
     hostnameFailures: [],
@@ -1532,20 +1760,32 @@
     total = Subs2QX(normalized.join("\n"), Pudp0, Ptfo0, Pcert0, PTls13, normalizedSources);
   } else if (type0 == "sgmodule" || type0 == "rewrite") {
     flag = 2
+    ruleReport.surgeBodyRows = new Set()
     total = Rewrite_Filter(isQuanXRewrite(content0.split("\n"), ruleReport), Pin0, Pout0, ruleReport)
     if (Preplace.length) {
       var before = total.length
       total = CarryRuleChanges(total, ReplaceReg(total, Preplace), ruleReport).filter(Boolean)
+      ruleReport.surgeBodyRows = new Set(ReplaceReg([...ruleReport.surgeBodyRows], Preplace))
       ruleReport.filtered += before - total.length
     }
+    var unique = []
+    var seen = new Set()
+    for (var row of total) {
+      // Surge 正文替换按顺序执行，重复条目仍可能改变上一步的结果。
+      if (ruleReport.surgeBodyRows.has(row) || !seen.has(row)) unique.push(row)
+      seen.add(row)
+    }
-    var unique = Array.from(new Set(total))
     ruleReport.duplicates = total.length - unique.length
     if (Pcdn) unique = CarryRuleChanges(unique, CDN(unique), ruleReport)
     ruleReport.warnings = RetainedRuleChanges(unique, ruleReport)
     total = unique.join("\n")
   } else if (type0 == "Rule") {
     flag = 3
+    var sourceRows = routingRules ? V2rayNRuleRows(routingRules, ruleReport) : content0.split("\n")
+    if (typec == "filter-loon" || IsLoonPlugin() || /\.lsr(?:[?#]|$)/i.test(link0)) {
+      sourceRows = sourceRows.flatMap(row => LoonDomainOR(row) || [row])
+    }
+    total = Rule_Handle(sourceRows, Pout0, Pin0, ruleReport)
-    total = Rule_Handle(content0.split("\n"), Pout0, Pin0, ruleReport)
     if (Preg || Pregout) {
       var active = total.filter(row => !RuleNoteBody(row).startsWith("-")).length
       total = FilterRuleRegex(total)
@@ -1577,13 +1817,15 @@
       return ""
     }
     return FailInput(nodeTarget ? "无法识别节点内容" : "无法识别资源内容",
+      "请核对资源地址、返回格式和解析参数。", body)
-      "请核对资源地址、返回格式和解析参数。")
   }
 
   if (flag == 1) {
     var nodes = isQuanX(total.filter(Boolean).join("\n")).filter(Boolean)
     if (Pinfo && !nodeFlow) nodeFlow = manualFlowSummary || FlowCheck(nodes)
     var converted = nodes.length
+    if (!converted && !PNS && !nodeCounts.emptyList && !clashProviderEntries.size && !loonRemote?.count &&
+      RequestNodeUARetry(body)) return ""
     if (nodes.length && (Pin0 || Pout0)) nodes = Filter(nodes, Pin0, Pout0)
     var filterParameter = "regex"
     try {
@@ -1643,6 +1885,7 @@
     NotifyNodeResult(nodes.length, "", "", nodeContent)
     var allFiltered = converted > 0 && nodeCounts.filtered == converted
     if (!output && !allFiltered) {
+      if (loonRemote?.count) return ""
       if (PNS) return FailResource("未能导入节点，共跳过 " + PNS + " 条。请查看解析通知。")
       if (type0 == "Clash" && (clashProviderEntries.size || nodeIssues.length)) {
         return FailResource("Clash 资源没有可直接导入的节点。请查看解析通知。")
@@ -1654,7 +1897,8 @@
   // 说明先随规则完成转换和筛选，输出到不支持说明的客户端时才降级。
   var rows = total.split("\n").map(RuleNoteOutput)
   var empty = !rows.some(row => row.trim())
+  var emptyList = empty && (routingRules ? !ruleReport.failures.length && !ruleReport.filtered :
+    content0.split("\n").every(IsRuleMetadata))
-  var emptyList = empty && content0.split("\n").every(IsRuleMetadata)
   if (empty && ruleReport.ignoredRegex && !ruleReport.failures.length && !ruleReport.hostnameFailures.length &&
     !ruleReport.filtered && !ruleReport.hostnameFiltered) {
     return ruleReport.rewriteRequired ? FailResource("拒绝正则请通过重写资源导入。") : ""
@@ -1665,7 +1909,7 @@
       return FailResource("未能导入规则，共跳过 " + ruleReport.failures.length + " 条。请查看解析通知。")
     }
     if (ruleReport.hostnameFailures.length) return FailResource("未能导入主机名。请查看解析通知。")
+    if (!emptyList && !loonRemote?.count) return FailResource("资源中没有可导入的规则。")
-    if (!emptyList) return FailResource("资源中没有可导入的规则。")
   }
   return rows.join("\n")
 }
@@ -1677,6 +1921,9 @@
   name = name.replace(/[\x00-\x1f\x7f\u0085\u2028\u2029\u202a-\u202e\u2066-\u2069]/g, " ").trim()
   name = Array.from(name).slice(0, 40).join("") || "资源"
   var body = details.slice(0, noticeDetailLimit).map((detail, index) => noticeDetailNumbers[index] + " " + detail).join("\n")
+  if (remoteResource && version >= 921 && inRetry && /^(?:❌|⚠️) /.test(title) && !title.startsWith("⚠️ 筛选后无")) {
+    body += (body ? "\n" : "") + (currentUA === UA_Retry ? "已使用 Shadowrocket 的 UA 重试。" : "已使用替换后的 UA 重试。")
+  }
   if (listing) body = body ? body + "\n\n" + listing : listing
   var subtitle = counts ? name + noticeSeparator + counts : name
   if (action) $notify(title, subtitle, body, action)
@@ -1725,8 +1972,9 @@
   var action = providerCount && !(version && version < 670) ?
     AddResourceURL({
       server_remote: [...clashProviderEntries.values()]
+    }) : LoonRemoteAction()
+  var critical = reasons.some(item => item.critical) || nodeIssues.length > 0 || providerCount > 0 ||
+    !!(loonRemote?.count || loonRemote?.skipped)
-    }) : undefined
-  var critical = reasons.some(item => item.critical) || nodeIssues.length > 0 || providerCount > 0
   var showSummary = Pntf0 == 1
   var showNodes = Pcnt && nodeContent != ""
   var filteredOut = !kept && nodeCounts.filtered > 0
@@ -1738,6 +1986,7 @@
   if (!title) {
     if (emptyList) title = "ℹ️ 节点列表为空"
     else if (!kept && providerCount && !PNS && !filteredOut) title = "ℹ️ 检测到 Clash 子订阅"
+    else if (!PNS && loonRemote?.count && !filteredOut) title = "ℹ️ 检测到 Loon 远程资源"
     else if (!kept) title = filteredOut ? "⚠️ 筛选后无节点" : "❌ 未导入节点"
     else if (PNS) title = "⚠️ " + PNS + " 条节点未导入"
     else if (critical) title = "⚠️ 节点处理需检查"
@@ -1762,6 +2011,7 @@
   if (providerCount) details.push(["发现 " + providerCount + " 个 Clash HTTP 子订阅。",
     action ? "点按通知，在节点资源中确认添加。" : "请从源配置复制子订阅地址，添加为节点资源。"
   ].join(""))
+  details.push(...LoonRemoteDetails(action))
 
   var limit = noticeDetailLimit - Number(!!nodeFlow)
   details.push(...NoticeFailureDetails(reasons, PNS, limit - details.length))
@@ -1777,7 +2027,7 @@
       Clash: "Clash",
       Surge: "Surge"
     }
+    if (formats[type0]) details.push("识别格式" + noticeSeparator + (typec == "server-loon" ? "Loon" : formats[type0]))
-    if (formats[type0]) details.push("识别格式" + noticeSeparator + formats[type0])
   }
   details = details.slice(0, limit)
   if (nodeFlow) details.push(nodeFlow)
@@ -1970,6 +2220,9 @@
   var SurgeK = ["=ss,", "=vmess,", "=trojan,", "=http,", "=custom,", "=https,", "=shadowsocks", "=shadowsocksr", "=sock5", "=sock5-tls", "=anytls", "=wireguard,", "=tuic,"];
   var clashDocument = /^[ \t]*(?:(?:proxy-providers|proxies)|"(?:proxy-providers|proxies)"|'(?:proxy-providers|proxies)')[ \t]*:/m.test(subs) ||
     /^\s*\{/.test(subs) && /"(?:proxies|proxy-providers)"\s*:/.test(subs)
+  var stashGroupURLs = (/^[ \t]*(?:proxy-groups|"proxy-groups"|'proxy-groups')[ \t]*:/m.test(subs) ||
+      /^\s*\{/.test(subs) && /"proxy-groups"\s*:/.test(subs)) &&
+    /(?:^[ \t]*(?:-[ \t]+)?|[,{][ \t]*)(?:use-url|"use-url"|'use-url')[ \t]*:/m.test(subs)
   var RewriteK = [" url 302", " url 307", " url reject", " url script", " url req", " url res", " url echo", " url-and-header 302", " url-and-header 307", " url-and-header reject", " url-and-header script", " url-and-header req", " url-and-header res", " url-and-header echo", " url jsonjq", " url-and-header jsonjq"] // quantumult X 类型 rewrite
   var JsonJQK = [" response-body-json-jq ", " request-body-json-jq ", " response-body-json-del ", " response-body-json-replace ", " http-response-jq ", " http-request-jq "] // 需要转换成 QuanX jsonjq 的 rewrite
   // 新协议 URI 与旧节点共用订阅入口，逐条检查 build。
@@ -1986,15 +2239,26 @@
   const ProfileCheck = (item) => subs.indexOf(item) != -1; //是否为quanx配置文件
   var subsn = subs.split("\n")
   var rewriteRegex = typeQ == "rewrite" && subsn.some(row => ruleRegexLine.test(row.trim()))
+  var surgeResponseBody = (typeQ == "rewrite" || typeQ == "unsupported") &&
+    (/^[ \t]*\[body rewrite\][ \t]*\r?$/im.test(subs) ||
+      BeginsSurgeResponseBody(RuleNoteBody(subsn.find(row => !IsRuleMetadata(row)) || "").trim()))
+  var loonSection = /^[ \t]*\[rewrite\][ \t]*\r?$/im.test(subs) ? "[rewrite]" : ""
+  var loonRewrite = (typeQ == "rewrite" || typeQ == "unsupported") &&
+    subsn.some(row => LoonRewriteKind(RuleNoteBody(row).trim(), loonSection))
   var standaloneFinal = /^final[ \t]*,[^,\r\n]+$/i.test(subs.trim())
   var allowNodeExtensions = ["server", "uri", "unsupported"].indexOf(String(typeQ).toLowerCase()) != -1
   var extendedClash = ExtendedClashSnippet(subs)
   var extendedLines = subsn.some(ExtendedNodeLine)
+  var vmessRecords
   var decodedSubscription
   var encodedPayload
   if (IsHTML(subs)) {
     type = "web";
+  } else if ((vmessRecords = ReadVMessShareJSON(subs))) {
+    typec = "server-v2rayn-json"
+    type = allowNodeExtensions ? "Subs" : "wrong-field"
+    if (type == "Subs") content0 = VMessShareURLs(vmessRecords)
+  } else if (extendedClash || clashDocument || stashGroupURLs || typeU == "clash") { // Clash / Stash 节点转换
-  } else if (extendedClash || clashDocument || typeU == "clash") { // Clash 类型节点转换
     type = (extendedClash && allowNodeExtensions || typeQ == "unsupported" || typeQ == "server") ? "Clash" : "wrong-field";
     typec = "server"
     if (type == "Clash") {
@@ -2005,7 +2269,7 @@
         throw err
       }
     }
+  } else if ((((ModuleK.some(RewriteCheck) || subsn.some(IsMapLocalInline) || rewriteRegex || loonRewrite || surgeResponseBody || Pdst === "rewrite") && (Pdst !== "filter") && subs.indexOf("[Proxy]") == -1) || typeU == "module") && typeU != "nodes" && typeU != "rule" && typeQ != "filter") { // 模块、插件与混合重写
-  } else if ((((ModuleK.some(RewriteCheck) || subsn.some(IsMapLocalInline) || rewriteRegex || Pdst === "rewrite") && (Pdst !== "filter") && subs.indexOf("[Proxy]") == -1) || typeU == "module") && typeU != "nodes" && typeU != "rule" && typeQ != "filter") { // Surge 类型 module /rule-set(含url-regex) 类型
     typec = "rewrite"
     type = (typeQ == "unsupported" || typeQ == "rewrite") ? "sgmodule" : "wrong-field"
   } else if ((/(?:^|\n)hostname\s*=/i.test(subi) || RewriteK.some(RewriteCheck) || JsonJQK.some(JsonJQCheck) ||
@@ -2035,7 +2299,7 @@
     typec = "server-surge"
     type = (typeQ == "unsupported" || typeQ == "server" || typeQ == "uri") ? "Surge" : "wrong-field"; // Surge Profiles
     if (type == "Surge") content0 = Surge2QX(content0, preparedNodeSources).join("\n");
+  } else if (extendedLines || subsn.some(row => IsLoonNode(row))) {
-  } else if (extendedLines || subsn.some(IsLoonNode)) {
     typec = "server"
     type = allowNodeExtensions ? "Subs" : "wrong-field"
   } else if ((SurgeK.some(NodeCheck) && !/\[(Proxy|filter_local)\]/.test(subs)) || typeU == "list") {
@@ -2051,9 +2315,13 @@
     if (type == "Subs") content0 = SIP2QuanX(content0, preparedNodeSources)
   } else if ((encodedPayload = NodeSubscriptionPayload(subs)) &&
     (decodedSubscription = DecodeNodeSubscription(encodedPayload))) {
+    var jsonNodes = Array.isArray(decodedSubscription)
+    typec = jsonNodes ? "server-v2rayn-json" : "server-b64"
-    typec = "server-b64"
     type = allowNodeExtensions ? "Subs" : "wrong-field"
+    if (type == "Subs") {
+      if (!jsonNodes && (loonProfile = ReadLoonProfile(decodedSubscription))) return SelectLoonProfile()
+      content0 = jsonNodes ? VMessShareURLs(decodedSubscription) : decodedSubscription
+    }
-    if (type == "Subs") content0 = decodedSubscription
   } else if (typeU == "nodes" && typeQ == "server") {
     type = "Subs"
   } else if (typeQ == "filter") {
@@ -2914,6 +3182,146 @@
   return /^("(?:\\.|[^"\\])+"|'(?:\\.|[^'\\])+'|\S+)[ \t]+-[ \t]+(reject(?:-[\w-]+)?)(?:\s+(?:#|;|\/\/).*)?\s*$/i.exec(row.trim())
 }
 
+function IsLoonPlugin() {
+  return /\.(?:lpx|plugin)(?:[?#]|$)/i.test(link0)
+}
+
+function LoonRewriteKind(row, section = "", loonModule = false) {
+  if (/^(?:request|response)\s+if\s+/i.test(row)) return "modern"
+  if (/^(?:"[^"]+"|'[^']+'|\S+)\s+30[27]\s+https?:\/\/\S+(?:\s+(?:#|;).*)?$/i.test(row)) return "redirect"
+  if (section == "[rewrite]" || loonModule && section == "[url rewrite]") {
+    if (/^\S+\s+reject(?:-200|-img|-dict|-array)?\s*$/i.test(row)) return "reject"
+    if (/^\S+\s+(?:(?:request-|response-)?header(?:-[a-z-]+)?|(?:request-|response-)?body-replace-regex|mock-(?:request|response)-body)\s+/i.test(row)) {
+      return "unsupported"
+    }
+  }
+  if (loonModule && section == "[script]") {
+    if (/^http-(?:request|response)\s+/i.test(row) && /\bscript-path\s*=/i.test(row)) return "script"
+    if (/^(?:cron|network-changed|generic)\b/i.test(row)) return "unsupported"
+  }
+  return ""
+}
+
+function LoonRewritePattern(pattern, ignoreCase) {
+  pattern = pattern.replace(/^(['"])(.*)\1$/, "$2").replace(/\\\//g, "/")
+  if (!pattern || /[\s\x00-\x1f\x7f]|\$\{/.test(pattern)) NodeInvalid("Loon 重写正则无法安全表示")
+  return (ignoreCase ? "(?i)" : "") + pattern
+}
+
+function LoonRewriteURL(url) {
+  if (!/^https?:\/\/[^/?#]+/i.test(url) || /[\s\x00-\x1f\x7f<>"\\]|\$\{/.test(url)) {
+    NodeInvalid("Loon 重写或脚本地址无法安全表示")
+  }
+  return url
+}
+
+function LoonScriptRewrite(phase, pattern, url, options) {
+  if (!NodeBool(options.enable ?? options.enabled, true)) return ""
+  if (Object.keys(options).some(key => !/^(?:enable|enabled|tag|img[-_]url|script-path|requires[-_]body|binary[-_]body[-_]mode|debug)$/.test(key)) ||
+    NodeBool(options["binary-body-mode"] ?? options.binary_body_mode, false) || NodeBool(options.debug, false)) {
+    NodeInvalid("无法等价保留 Loon 脚本参数或运行选项")
+  }
+  var stage = NodeBool(options["requires-body"] ?? options.requires_body, false) ? "body" : "header"
+  return pattern + " url script-" + phase + "-" + stage + " " + LoonRewriteURL(url)
+}
+
+function LoonRewrite2QX(row, kind) {
+  if (kind == "redirect") {
+    var match = /^("[^"]+"|'[^']+'|\S+)\s+(30[27])\s+(https?:\/\/\S+)/i.exec(row)
+    return LoonRewritePattern(match[1], true) + " url " + match[2] + " " + LoonRewriteURL(match[3])
+  }
+  if (kind == "reject") {
+    var [pattern, action] = row.split(/\s+/)
+    if (action.toLowerCase() == "reject") NodeInvalid("Loon reject 会关闭连接，无法等价转换")
+    return LoonRewritePattern(pattern, true) + " url " + action.toLowerCase()
+  }
+  if (kind == "script") {
+    var match = /^http-(request|response)\s+("[^"]+"|'[^']+'|\S+)\s+(.+)$/i.exec(row)
+    if (!match) NodeInvalid("Loon 脚本缺少 URL 匹配条件")
+    var options = ReadLoonOptions(SplitLoonFields(match[3]))
+    return LoonScriptRewrite(match[1].toLowerCase(), LoonRewritePattern(match[2], true), options["script-path"], options)
+  }
+  if (kind != "modern") NodeInvalid("无法等价转换此 Loon 重写或脚本动作")
+  var match = /^(request|response)\s+if\s+\$\{url\}\s*~=\s*\/((?:\\.|[^/\\])+)\/(i?)\s+then\s+(.+)$/i.exec(row)
+  if (!match) NodeInvalid("无法等价保留 Loon 的复合匹配条件或插件变量")
+  var phase = match[1].toLowerCase()
+  var pattern = LoonRewritePattern(match[2], !!match[3])
+  var script = /^script\(("(?:\\.|[^"\\])*")\)(?:\s+with\s+(.+))?$/.exec(match[4])
+  if (script) {
+    return LoonScriptRewrite(phase, pattern, LoonUnquote(script[1]), ReadLoonOptions(SplitLoonFields(script[2] ?? "")))
+  }
+  var action = /^([a-z][\w.]*)\((.*)\)$/.exec(match[4])
+  if (!action) NodeInvalid("无法等价保留 Loon 的多动作、脚本参数或插件变量")
+  var args = SplitLoonFields(action[2])
+  if (phase == "request") {
+    if (action[1] == "redirect" && args.length == 2 && /^30[27]$/.test(args[0])) {
+      return pattern + " url " + args[0] + " " + LoonRewriteURL(LoonUnquote(args[1]))
+    }
+    if (/^(?:reject|reject_img|reject_dict|reject_array)$/.test(action[1]) && args.length == 1 && args[0] == "200") {
+      return pattern + " url " + (action[1] == "reject" ? "reject-200" : action[1].replace("_", "-"))
+    }
+  }
+  var json = new RegExp("^" + phase + "\\.json\\.(jq|delete|replace)$").exec(action[1])
+  if (!json || !(version >= 845)) NodeInvalid(json ? "jsonjq 需要 Quantumult X build 845+" : "无法等价转换此 Loon 重写动作")
+  if (json[1] == "jq" && args.length == 1 && args[0].startsWith('"')) {
+    var expression = LoonUnquote(args[0])
+    if (!expression.trim() || /[\x00-\x1f\x7f]|\$\{/.test(expression)) NodeInvalid("Loon jq 表达式无法安全表示")
+    return JsonJQRewrite2QX(pattern + " " + phase + "-body-json-jq '" + expression + "'")
+  }
+  var path = LoonUnquote(args[0])
+  if (!/^[a-z_]\w*(?:\.[a-z_]\w*|\[\d+\])*$/i.test(path)) NodeInvalid("Loon JSON 路径无法等价表示")
+  var jq = ""
+  if (json[1] == "delete" && args.length == 1) {
+    jq = JsonJQRewrite2QX(pattern + " response-body-json-del " + path)
+  } else if (json[1] == "replace" && args.length == 2 && !/\$\{/.test(args[1])) {
+    var value
+    try {
+      value = JSON.parse(args[1])
+    } catch (err) {
+      NodeInvalid("Loon JSON 替换值必须是字面量")
+    }
+    jq = JsonJQRewrite2QX(pattern + " response-body-json-replace " + JSON.stringify({
+      [path]: value
+    }))
+  }
+  if (!jq) NodeInvalid("Loon JSON 重写参数无法等价转换")
+  return phase == "request" ? jq.replace(" url jsonjq-response-body ", " url jsonjq-request-body ") : jq
+}
+
+// 无标题的正文重写片段以 HTTP URL 正则起始，避开 [Script] 的旧式 script-path 行。
+function BeginsSurgeResponseBody(row) {
+  return /^http-response[ \t]+"?(?:\(\?[a-z-]+\))?\^?https?[^ \t]*[ \t]+\S/i.test(row) &&
+    !/[ \t,]script-path[ \t]*=/i.test(row)
+}
+
+function SurgeResponseBody2QX(row) {
+  // Surge 以空白分隔替换对，行内注释从引号外的字段边界开始。
+  var fields = []
+  var token = /[ \t]+(?:"((?:\\.|[^"\\])*)"(?=[ \t]|$)|([^ \t]+))/gy
+  token.lastIndex = "http-response".length
+  while (token.lastIndex < row.length) {
+    var match = token.exec(row)
+    if (!match) return []
+    var [, quoted, plain] = match
+    if (plain && /^(?:#|;|\/\/)/.test(plain)) break
+    if (plain?.startsWith('"') && !/^"(?:\\.|[^"\\])*"/.test(plain)) return []
+    fields.push(plain ?? quoted.replace(/\\(["\\])/g, "$1"))
+  }
+  var [pattern, ...pairs] = fields
+  if (!pattern || /\s/.test(pattern) || !pairs.length || pairs.length % 2 ||
+    fields.some(field => !field || field != field.trim() || /[\x00-\x1f\x7f\u0085\u2028\u2029]/.test(field) ||
+      / (?:url|url-and-header|response-body) /i.test(" " + field + " "))) return []
+
+  var rewrites = []
+  for (var i = 0; i < pairs.length; i += 2) {
+    var expression = pairs[i]
+    // Surge 的正文锚点默认按行匹配。
+    if (/[$^]/.test(expression)) expression = "(?m)" + expression
+    rewrites.push(pattern + " url response-body " + expression + " response-body " + pairs[i + 1])
+  }
+  return rewrites
+}
+
 function SCP2QX(subs, failures, raw) {
   var nrw = []
   var rw = ""
@@ -3163,6 +3571,94 @@
   } //无参数
 }
 
+function ReadV2rayNRules(body) {
+  body = body.replace(/^(?:(?:#|;|\/\/)[^\n]*\n\s*)+/, "")
+  // outboundTag 或与域名/IP 一起出现的 v2rayN 组字段区分于普通 JSON 数组。
+  if (!body.startsWith("[")) return
+  var hasOutbound = /"outboundTag"\s*:/.test(body)
+  var hasMatchAndMetadata = /"(?:domain|ip)"\s*:/.test(body) && /"(?:enabled|remarks|ruleType)"\s*:/.test(body)
+  if (!hasOutbound && !hasMatchAndMetadata) return
+  try {
+    var rules = JSON.parse(body)
+    if (Array.isArray(rules) && rules.some(item => item && typeof item == "object" &&
+        ("outboundTag" in item || (("domain" in item || "ip" in item) &&
+          ("enabled" in item || "ruleType" in item || "remarks" in item))))) return rules
+  } catch (err) {
+    if (/^\[\s*\{/.test(body)) return null
+  }
+}
+
+function V2rayNRuleRows(rules, report) {
+  var rows = []
+  var supported = new Set(["id", "type", "remarks", "enabled", "ruleType", "outboundTag", "domain", "ip", "process"])
+  var domainKinds = {
+    domain: "host-suffix",
+    full: "host",
+    keyword: "host-keyword"
+  }
+
+  function skip(value, reason, compatibility = false) {
+    report.failures.push({
+      rule: JSON.stringify(value),
+      reason,
+      compatibility
+    })
+  }
+
+  for (var item of rules) {
+    if (!item || typeof item != "object" || Array.isArray(item) ||
+      ("enabled" in item && typeof item.enabled != "boolean")) {
+      skip(item, "v2rayN 规则对象或启用状态无效")
+      continue
+    }
+    // v2rayN 将 ruleType=2 用于 DNS 规则。
+    if (item.enabled === false || item.ruleType === 2 ||
+      (typeof item.ruleType == "string" && /^(?:2|dns)$/i.test(item.ruleType))) continue
+    var policy = item.outboundTag ?? "proxy"
+    if (typeof policy != "string" || !ValidPolicy(policy) || /^["']|(?:^|\s)(?:#|\/\/)/.test(policy.trim())) {
+      skip(item, "v2rayN 策略名称无效")
+      continue
+    }
+    policy = policy.trim() || "proxy"
+    if (policy == "block") policy = "reject"
+
+    if (Object.keys(item).some(key => !supported.has(key) && item[key] != null && item[key] !== "" &&
+        !(Array.isArray(item[key]) && item[key].length == 0))) {
+      skip(item, "v2rayN 规则含端口、网络或其他无法等价保留的附加条件")
+      continue
+    }
+    if (["domain", "ip", "process"].some(key => item[key] != null && !Array.isArray(item[key]))) {
+      skip(item, "v2rayN 域名、IP 和进程字段须为数组")
+      continue
+    }
+
+    // v2rayN 依次把 domain、ip、process 展开为独立的路由规则。
+    for (var value of item.domain ?? []) {
+      if (typeof value == "string" && value.startsWith("#")) continue
+      var match = typeof value == "string" && value === value.trim() && /^(?:(domain|full|keyword):)?([^:]+)$/.exec(value)
+      var kind = match && (match[1] || "keyword")
+      var host = match && match[2]
+      if (match && (kind == "keyword" ? /^[\p{L}\p{N}\p{M}_.-]+$/u.test(host) :
+          IsRuleHostname(host) && !/[*?]/.test(host))) {
+        rows.push(domainKinds[kind] + ", " + host + ", " + policy)
+      } else skip(value, "v2rayN 域名匹配无效或无法等价转换")
+    }
+    var ips = item.ip ?? []
+    if (ips.some(value => typeof value == "string" && value.startsWith("!"))) {
+      skip(ips, "v2rayN 反向 IP 匹配无法等价转换")
+    } else {
+      for (var value of ips) {
+        var converted = typeof value == "string" && value === value.trim() &&
+          /^[0-9a-f:./]+$/i.test(value) && RuleListEntry(value, false, policy)
+        if (converted && /^ip6?-cidr,/.test(converted)) rows.push(converted)
+        else skip(value, "v2rayN IP 地址或 CIDR 无效，或引用了外部 IP 数据集")
+      }
+    }
+    if (item.process?.length) skip(item.process, "v2rayN 进程匹配无法转换", true)
+  }
+  return rows
+}
+
 //分流规则转换及过滤(in&out)，可用于 surge 及 quanx 的 rule-list
 function Rule_Handle(subs, Pout, Pin, report) {
   var active = []
@@ -3204,6 +3700,18 @@
   return CarryRuleChanges(nlist, converted, report)
 }
 
+// 同策略的域名 OR 可按原顺序展开。遇到附加条件时保留原规则交给现有拒转逻辑。
+function LoonDomainOR(row) {
+  var parts = RuleNoteSplit(row.trim())
+  var group = /^OR\s*,\s*\(\s*(\([^()]+\)(?:\s*,\s*\([^()]+\))+)\s*\)\s*(?:,\s*([^,()]+))?$/i.exec(parts.body)
+  if (!group || group[2] && !ValidPolicy(group[2])) return
+  var children = [...group[1].matchAll(/\(([^()]+)\)/g)].map(child => SplitRuleFields(child[1]))
+  if (!children.every(fields => fields && fields.length == 2 &&
+      /^(?:DOMAIN|DOMAIN-SUFFIX|DOMAIN-KEYWORD)$/i.test(fields[0]) &&
+      IsRuleHostname(UnquoteRuleField(fields[1])) && !/[*?]/.test(fields[1]))) return
+  return children.map(fields => RuleNoteJoin(parts.note, fields.join(", ") + (group[2] ? ", " + group[2].trim() : "")))
+}
+
 function SplitRuleFields(row) {
   var fields = [],
     start = 0,
@@ -3314,7 +3822,8 @@
   var modifier = /^(?:no-resolve|pre-matching|extended-matching|extend-matching|extend-matchig)$/i
   var tail = fields.slice(2).filter(part => !modifier.test(part))
   // URL-REGEX 单独作为重写规则集时沿用既有的缺省拒绝动作。
+  var policy = tail.length ? UnquoteRuleField(tail[0]) : IsLoonPlugin() ? "DIRECT" :
+    urlRegex && flag == 2 ? "REJECT" : "Shawn"
-  var policy = tail.length ? UnquoteRuleField(tail[0]) : urlRegex && flag == 2 ? "REJECT" : "Shawn"
   var options = tail.slice(1)
   if (!match || !policy) return skip("分流缺少匹配内容或有效策略")
   if ((!urlRegex && !domainRegex && match.includes(",")) || policy.includes(",")) return skip("含逗号的分流字段无法安全转换", true)
@@ -3349,14 +3858,13 @@
   return domain.length <= 254 && /^(?:[\p{L}\p{N}\p{M}_*?-]{1,63}\.)*[\p{L}\p{N}\p{M}_*?-]{1,63}\.?$/u.test(domain)
 }
 
+function RuleListEntry(field, exactDomain, policy = Ppolicy || "Shawn") {
-function RuleListEntry(field, exactDomain) {
   var quoted = /^['"]/.test(field)
   var value = quoted ? UnquoteRuleField(field) : field.split("#", 1)[0].trim()
   var address = value.split("/")
   var ip = address[0].replace(/^\[([^\]]+)\]$/, "$1")
   var ipv6 = ip.includes(":") && IsBareIPv6(ip)
   var ipv4 = ip == address[0] && IsIPv4(ip)
-  var policy = Ppolicy || "Shawn"
   if (ipv4 || ipv6) {
     var bits = ipv6 ? 128 : 32
     var prefix = address[1] ?? String(bits)
@@ -3446,7 +3954,8 @@
     if (row.length <= 3 || /^[;\/#\[]/.test(row)) continue
     var uri = /^([a-z][\w+.-]*):\/\//i.exec(row)
     var hy2Kind = HY2LineKind(row)
+    var loon = !uri && IsLoonNode(row, typec == "server-loon")
+    var format = uri ? "URI" : convertedFormat || (loon ? "Loon" : hy2Kind == "surge" ? "Surge" : "QuanX")
-    var format = uri ? "URI" : convertedFormat || (hy2Kind == "surge" ? "Surge" : "QuanX")
     var source = sources[i] || {
       format,
       raw
@@ -3472,9 +3981,12 @@
       const NodeCheck = (item) => listi.toLowerCase().indexOf(item) != -1;
       const NodeCheck1 = (item) => listi.toLowerCase().indexOf(item) == 0;
       try {
+        if (loon) {
+          node = Loon2QX(row, source)
+          if (node && PTls13 == 1) node = QX_TLS(node, Pcert0, PTls13)
+        } else if (type == "vmess" && (list0[i].indexOf("remark=") == -1 && list0[i].indexOf("remarks=") == -1) && !/(obfs|alterId|type|\@)\=/.test(list0[i])) {
-        if (type == "vmess" && (list0[i].indexOf("remark=") == -1 && list0[i].indexOf("remarks=") == -1) && !/(obfs|alterId|type|\@)\=/.test(list0[i])) {
           var bnode = Base64.decode(list0[i].split("vmess://")[1])
+          if (/^\s*\{/.test(bnode) || bnode.indexOf("over-tls=") == -1) { //v2rayN
-          if (bnode.indexOf("over-tls=") == -1) { //v2rayN
             node = V2QX(list0[i], Pudp, Ptfo, Pcert0, PTls13, source)
           } else { //quantumult 类型
             node = VQ2QX(list0[i], Pudp, Ptfo, Pcert0, PTls13)
@@ -3496,8 +4008,8 @@
           node = SSR2QX(list0[i], Pudp, Ptfo)
           node = tag0 != "" ? URI_TAG(node, tag0) : node
         } else if (type == "ss") {
+          node = SS2QX(list0[i], Pudp, Ptfo, source)
+          if (node && tag0) node = URI_TAG(node, tag0)
-          node = SS2QX(list0[i], Pudp, Ptfo)
-          node = tag0 != "" ? URI_TAG(node, tag0) : node
         } else if (type == "ssd") {
           node = SSD2QX(list0[i], Pudp, Ptfo)
         } else if (type == "trojan") {
@@ -3526,9 +4038,6 @@
         } else if (QuanXK.some(NodeCheck1)) { // QuanX type 
           var native = isQuanX(list0[i], source)[0]
           if (native) node = QX_TLS(native, Pcert0, PTls13, source.format == "QuanX")
-        } else if (IsLoonNode(row)) { // Loon type
-          if (!uri) source.format = "Loon"
-          node = Loon2QX(list0[i], source)
         } else if (SurgeK.some(NodeCheck)) { // Surge type, 第2为端口号
           if (!uri) source.format = "Surge"
           var surge = Surge2QX(list0[i], undefined, raw)[0]
@@ -3858,7 +4367,12 @@
     ss = JSON.parse(server);
     ip = "vmess=" + ss.add + ":" + ss.port;
     pwd = "password=" + ss.id;
+    var cipher = ss.scy ?? ""
+    if (cipher === "" || cipher === "auto") cipher = "aes-128-gcm"
+    if (!["none", "aes-128-gcm", "chacha20-poly1305", "chacha20-ietf-poly1305"].includes(cipher)) {
+      NodeInvalid("v2rayN VMess 加密方式无法等价转换")
+    }
+    mtd = "method=" + cipher
-    mtd = "method=aes-128-gcm"
     try {
       tag = "tag=" + decodeURIComponent(ss.ps);
     } catch (e) {
@@ -3884,45 +4398,67 @@
 function Fobfs(jsonl, Pcert0, PTls13) {
   var obfsi = [];
   var cert = Pcert0;
+  var tls = jsonl.tls == "tls"
+  var network = jsonl.net === "raw" ? "tcp" : jsonl.net || "tcp"
+  if (jsonl.tls && jsonl.tls != "none" && !tls) NodeInvalid("v2rayN VMess 安全层无法等价转换")
+  if (tls && jsonl.pcs) NodeInvalid("v2rayN 证书链指纹无法等价转换为 Quantumult X 叶证书指纹")
+  tcert = TLSCertParam(cert, TLSFromSkipVerify(jsonl.allowInsecure ?? jsonl.insecure, tls ? jsonl.vcn : undefined));
+  var alpn = tls ? VMessShareALPN(jsonl.alpn) : ""
+  if (alpn) tcert += ", tls-alpn=" + alpn
+  var sni = tls && jsonl.sni ? TLSHostValue(jsonl.sni) : ""
+  if (sni && (!NodeHostname(sni) || sni.toLowerCase() == "off")) NodeInvalid("v2rayN VMess SNI 无效或无法等价转换")
-  tcert = TLSCertParam(cert, TLSFromSkipVerify(jsonl.allowInsecure ?? jsonl.insecure));
   tls13 = PTls13 == 1 ? "tls13=true" : "tls13=false"
+  if (network == "ws" && tls) {
-  if (jsonl.net == "ws" && jsonl.tls == "tls") {
     obfs0 = "obfs=wss, " + tcert + ", " + tls13 + ", ";
     uri0 = jsonl.path && jsonl.path != "" ? "obfs-uri=" + jsonl.path : "obfs-uri=/";
     uri0 = uri0.indexOf("uri=/") != -1 ? uri0 : uri0.replace("uri=", "uri=/")
+    var wsHost = sni ? TLSWebSocketHost(sni, jsonl.host) : jsonl.host
+    host0 = wsHost ? "obfs-host=" + wsHost + ", " : "";
-    host0 = jsonl.host && jsonl.host != "" ? "obfs-host=" + jsonl.host + ", " : "";
     obfsi.push(obfs0 + host0 + uri0)
     return obfsi.join(", ")
+  } else if (network == "ws") {
-  } else if (jsonl.net == "ws") {
     obfs0 = "obfs=ws";
     uri0 = jsonl.path && jsonl.path != "" ? "obfs-uri=" + jsonl.path : "obfs-uri=/";
     uri0 = uri0.indexOf("uri=/") != -1 ? uri0 : uri0.replace("uri=", "uri=/")
     host0 = jsonl.host && jsonl.host != "" ? "obfs-host=" + jsonl.host + ", " : "";
     obfsi.push(obfs0, host0 + uri0);
     return obfsi.join(", ")
+  } else if (tls && (network == "tcp" || network == "none")) { // 过滤掉 h2/http 等类型
-  } else if (jsonl.tls == "tls" && (jsonl.net == "tcp" || jsonl.net == "none")) { // 过滤掉 h2/http 等类型 
     obfs0 = "obfs=over-tls, " + tcert + ", " + tls13;
     uri0 = jsonl.path && jsonl.path != "" ? "obfs-uri=" + jsonl.path : "";
     uri0 = uri0.indexOf("uri=/") != -1 ? uri0 : uri0.replace("uri=", "uri=/")
+    var handshakeHost = sni || jsonl.host
+    host0 = handshakeHost ? ", obfs-host=" + handshakeHost : "";
-    host0 = jsonl.host && jsonl.host != "" ? ", obfs-host=" + jsonl.host : "";
     obfsi.push(obfs0 + host0)
     return obfsi.join(", ")
+  } else if ((network == "tcp" || network == "none") && jsonl.type == "http") {
-  } else if ((jsonl.net == "tcp" || jsonl.net == "none") && jsonl.type == "http") {
     obfs0 = "obfs=http";
     uri0 = jsonl.path && jsonl.path != "" ? "obfs-uri=" + jsonl.path : "obfs-uri=/";
     uri0 = uri0.indexOf("uri=/") != -1 ? uri0 : uri0.replace("uri=", "uri=/")
     host0 = jsonl.host && jsonl.host != "" ? "obfs-host=" + jsonl.host + ", " : "";
     obfsi.push(obfs0, host0 + uri0);
     return obfsi.join(", ")
+  } else if (network != "tcp" && network != "none") { // 过滤掉 h2/http 等类型
-  } else if (jsonl.net != "tcp" && jsonl.net != "none" && jsonl.net != undefined) { // 过滤掉 h2/http 等类型
     return "NOT-SUPPORTTED"
+  } else if (jsonl.type != undefined && jsonl.type != "none" && jsonl.type != "" && jsonl.type != "vmess") {
-  } else if ((jsonl.net == "tcp" || jsonl.net == "none") && jsonl.type != undefined && jsonl.type != "none" && jsonl.type != "" && jsonl.type != "vmess") {
     return "NOT-SUPPORTTED"
   } else {
     return ""
   }
 }
 
+function VMessShareALPN(value) {
+  if (value === undefined || value === "") return ""
+  if (version < 712) NodeInvalid("ALPN 需要 Quantumult X build 712+")
+  if (typeof value != "string") NodeInvalid("v2rayN VMess ALPN 格式无效")
+  return value.split(",").map(part => {
+    var protocol = part.trim()
+    if (!/^[\x21-\x7e]{1,255}$/.test(protocol)) NodeInvalid("v2rayN VMess ALPN 格式无效")
+    return protocol.length.toString(16).padStart(2, "0") +
+      Array.from(protocol, char => char.charCodeAt(0).toString(16)).join("")
+  }).join("")
+}
+
 //对.的特殊处理(in/out & rename中)
 function Dot2(cnt) {
   cnt = cnt ? cnt.replace(/\\\./g, "这是个点") : ""
@@ -4031,13 +4567,14 @@
   var line = row.trim()
   if (/^(?:hysteria2|hy2):\/\//i.test(line)) return "uri"
   if (/^(?:[a-z][\w+.-]*:\/\/|[#;\[])/i.test(line)) return ""
+  if (/^[^=\r\n]+=\s*hysteria2\s*,\s*[^,\s]+\s*,/i.test(line)) return IsLoonNode(line) ? "loon" : "surge"
-  if (/^[^=\r\n]+=\s*hysteria2\s*,\s*[^,\s]+\s*,/i.test(line)) return "surge"
   return /^hysteria2\s*=/i.test(line) ? "quanx" : ""
 }
 
 function MieruLineKind(row) {
   var line = row.trim()
   if (/^mierus?:\/\//i.test(line)) return "uri"
+  if (/^(?![#;\/\[])[^=\r\n]+=\s*mieru\s*,/i.test(line)) return "loon"
   return /^mieru\s*=/i.test(line) ? "quanx" : ""
 }
 
@@ -4060,15 +4597,71 @@
   return /^[A-Za-z0-9+/_-]+={0,2}$/.test(compact) && compact.replace(/=+$/, "").length % 4 != 1 ? compact : ""
 }
 
+function IsVMessShareRecord(item) {
+  return item && typeof item == "object" && !Array.isArray(item) &&
+    "add" in item && "port" in item && "id" in item &&
+    (item.v === 2 || item.v === "2" || "ps" in item && "net" in item)
+}
+
+function ReadVMessShareJSON(content) {
+  var text = content.trim().replace(/^(?:(?:#|;|\/\/)[^\n]*\n\s*)+/, "")
+  if (!/^[\[{]/.test(text) || !/"add"\s*:/.test(text)) return null
+  try {
+    var input = JSON.parse(text)
+    var records = Array.isArray(input) ? input : [input]
+    return records.some(IsVMessShareRecord) ? records : null
+  } catch (err) {
+    return null
+  }
+}
+
+function VMessShareURLs(records) {
+  var urls = []
+  for (var item of records) {
+    var source = {
+      format: "v2rayN JSON",
+      raw: JSON.stringify(item)
+    }
+    try {
+      if (!IsVMessShareRecord(item) || typeof item.id != "string" || item.id.length != 36 ||
+        !/^[\da-f]{8}(?:-[\da-f]{4}){3}-[\da-f]{12}$/i.test(item.id)) NodeInvalid("v2rayN VMess 节点字段或 UUID 无效")
+      var ps = item.ps ?? ""
+      if (typeof ps != "string" || /[\x00-\x1f\x7f\u0085\u2028\u2029]/.test(getValue(() => decodeURIComponent(ps), ps))) {
+        NodeInvalid("v2rayN VMess 节点名无法安全表示")
+      }
+      if (["host", "path"].some(key => item[key] != null && item[key] !== "" && !NodeSafeValue(item[key]))) {
+        NodeInvalid("v2rayN VMess Host 或路径无法安全表示")
+      }
+      if (item.tls == "tls" && item.type == "http" && /^(?:tcp|raw|none)$/.test(item.net || "tcp")) {
+        NodeInvalid("当前目标格式无法同时保留 VMess HTTP 混淆和 TLS")
+      }
+      var node = {
+        ...item,
+        ps,
+        add: NodeHost(item.add),
+        port: NodePort(item.port)
+      }
+      urls.push("vmess://" + Base64.encode(JSON.stringify(node)))
+      preparedNodeSources.push(source)
+    } catch (err) {
+      NodeSkip("vmess", err.nodeReason || "无法读取 v2rayN VMess 节点", true, source)
+    }
+  }
+  return urls.join("\n")
+}
+
 function DecodeNodeSubscription(payload) {
+  var content = Base64.decode(payload, true)
+  var vmessRecords = ReadVMessShareJSON(content)
+  if (vmessRecords) return vmessRecords
+  var rows = content.split("\n")
-  var rows = Base64.decode(payload, true).split("\n")
   var hasNode = rows.some(row => {
     row = row.trim()
     return ExtendedNodeLine(row) || /^[a-z][\w+.-]*:\/\//i.test(row) ||
       /^(?:shadowsocks|vmess|vless|trojan|anytls|http|socks5|wireguard|tuic)\s*=/i.test(row) ||
       isSurge(row) || IsLoonNode(row)
   })
+  return hasNode || ReadLoonProfile(content) ? rows.join("\n") : ""
-  return hasNode ? rows.join("\n") : ""
 }
 
 function ExtendedClashSnippet(content) {
@@ -4366,6 +4959,48 @@
   }
 }
 
+function HY2Loon(line) {
+  var {
+    name,
+    host,
+    port,
+    auth,
+    options
+  } = ReadLoonNode(line)
+  var udp = NodeBool(options.udp, true)
+  LoonConnectionOptions(options, udp)
+  if (options["public-key"] || options["short-id"] !== undefined || options.alpn && options.alpn != "h3") {
+    NodeInvalid("无法等价保留 Loon Hysteria2 的 TLS 参数")
+  }
+  var salamander = options["salamander-password"]
+  var gecko = options["gecko-password"]
+  var encoded = options["gecko-password-base64"]
+  if (salamander !== undefined && (gecko !== undefined || encoded !== undefined) ||
+    gecko !== undefined && encoded !== undefined) NodeInvalid("Loon 混淆密钥配置冲突")
+  if (encoded !== undefined) {
+    if (!/^(?:[a-z0-9+/]{4})*(?:[a-z0-9+/]{2}==|[a-z0-9+/]{3}=)?$/i.test(encoded)) {
+      NodeInvalid("Loon Gecko Base64 密钥无效")
+    }
+    gecko = Base64.decode(encoded, true)
+  }
+  return {
+    name,
+    host,
+    port,
+    auth: auth[0],
+    sni: LoonSNI(options) || undefined,
+    udp,
+    verification: LoonVerification(options),
+    certPin: options["tls-cert-sha256"],
+    keyPin: options["tls-pubkey-sha256"],
+    obfs: gecko === undefined ? undefined : "gecko",
+    key: gecko ?? salamander,
+    ports: options["server-ports"]?.replace(/:/g, "-"),
+    interval: options["hop-interval"],
+    down: options["download-bandwidth"]
+  }
+}
+
 function IsBareIPv6(host) {
   var tail = host.slice(host.lastIndexOf(":") + 1)
   if (tail.includes(".")) {
@@ -4533,7 +5168,7 @@
   try {
     var line = kind == "clash" ? "" : input.trim()
     return HY2Serialize(kind == "uri" ? HY2URI(line) : kind == "surge" ? HY2Surge(line) :
+      kind == "loon" ? HY2Loon(line) : kind == "quanx" ? HY2QuanX(line) : HY2Clash(input))
-      kind == "quanx" ? HY2QuanX(line) : HY2Clash(input))
   } catch (err) {
     return NodeSkip("hysteria2", err.nodeReason || "无法安全读取节点字段", !!err.nodeReason, source)
   }
@@ -4589,6 +5224,31 @@
   }
 }
 
+function MieruLoon(line) {
+  var {
+    name,
+    host,
+    port,
+    auth,
+    options
+  } = ReadLoonNode(line)
+  var udp = NodeBool(options.udp, false)
+  LoonConnectionOptions(options, udp)
+  if (options["traffic-pattern"] || options["public-key"] || options["over-tls"] || options.sni ||
+    options["tls-cert-sha256"] || options["tls-pubkey-sha256"]) {
+    NodeInvalid("无法等价保留 Loon mieru 的附加连接参数")
+  }
+  return {
+    host,
+    port,
+    username: auth[0],
+    password: auth[1],
+    tag: name,
+    "udp-relay": udp,
+    "fast-open": options["fast-open"]
+  }
+}
+
 function MieruQuanX(line) {
   var match = line.match(/^mieru\s*=\s*(\[[0-9a-f:.]+\]|[^:,\s]+):(\d+)\s*,\s*(.*)$/i)
   if (!match) NodeInvalid("原生 QuanX 地址或字段无效")
@@ -4677,7 +5337,7 @@
   if (!MieruSupported) return NodeSkip("mieru", "需要 Quantumult X build 968+", true, source)
   try {
     var fields = kind == "clash" ? MieruClash(input) :
+      kind == "uri" ? MieruURI(input.trim()) : kind == "loon" ? MieruLoon(input.trim()) : MieruQuanX(input.trim())
-      kind == "uri" ? MieruURI(input.trim()) : MieruQuanX(input.trim())
     return MieruSerialize(fields, kind == "quanx" && source.format == "QuanX")
   } catch (err) {
     return NodeSkip("mieru", err.nodeReason || "无法安全读取节点字段", !!err.nodeReason, source)
@@ -4845,10 +5505,25 @@
 }
 
 //SS 类型 URI 转换 quanx 格式
+function SS2QX(subs, Pudp, Ptfo, source) {
-function SS2QX(subs, Pudp, Ptfo) {
   var nssr = []
   var cnt = subs.split("ss://")[1]
   QX = ""
+  var query = /^[^?#]*\?([^#]*)/.exec(cnt)?.[1]
+  if (query) {
+    for (var option of query.split("&")) {
+      // SIP002 的插件名位于第一个分号前，分号也可能经过 URL 编码。
+      var plugin
+      try {
+        plugin = NodeQuery(option.split(/;|%3b/i, 1)[0]).plugin
+      } catch (err) {
+        continue
+      }
+      if (plugin && /^shadow-?tls$/i.test(plugin.trim())) {
+        return NodeSkip("ss", "无法等价转换 ShadowTLS 插件", true, source)
+      }
+    }
+  }
   // 计数排除服务器 IPv6 地址中的冒号，避免误拒双密码的 SS 2022 链接。
   var ipv6Endpoint = /^[^@?#]+@\[([a-f\d:.]+)\]:\d{1,5}(?=[/?#]|\s*$)/i.exec(cnt)
   var ipv6Colons = ipv6Endpoint && IsBareIPv6(ipv6Endpoint[1]) ? ipv6Endpoint[1].split(":").length - 1 : 0
@@ -5112,7 +5787,10 @@
   var hostnameFailures = report.hostnameFailures
   var hostnameIssues = hostnameFailures.length
   var hostnameFilteredOut = report.hostnameEmpty && (Pntf0 != 0 || Pcnt)
+  var action = LoonRemoteAction()
+  var remoteDetails = LoonRemoteDetails(action)
+  var critical = changed > 0 || hostnameIssues > 0 || hostnameFilteredOut || failures.some(item => item.critical) ||
+    remoteDetails.length > 0
-  var critical = changed > 0 || hostnameIssues > 0 || hostnameFilteredOut || failures.some(item => item.critical)
   if (!ShouldNotifyResult(hasResult, skipped, critical, showPreview || (Pcnt && filteredOut))) return
 
   var skipInTitle = hasOutput && skipped > 0
@@ -5127,18 +5805,21 @@
   if (hostnameIssues) counts.push("主机名问题 " + hostnameIssues + " 项")
 
   var guidance = hostnameFilteredOut ? "主机名筛选后无匹配项，请检查 inhn/outhn 或正则。" :
+    filteredOut ? "请检查筛选参数。" : !hasResult && !skipped && !hostnameIssues && !remoteDetails.length ?
+    "未识别到可导入的规则。" : ""
+  var details = remoteDetails.concat(NoticeFailureDetails(RuleFailureGroups(failures.concat(hostnameFailures, report.warnings, compatibility)),
+    changed + skipped + hostnameIssues + compatibility.length, noticeDetailLimit - Number(!!guidance) - remoteDetails.length))
-    filteredOut ? "请检查筛选参数。" : !hasResult && !skipped && !hostnameIssues ? "未识别到可导入的规则。" : ""
-  var details = NoticeFailureDetails(RuleFailureGroups(failures.concat(hostnameFailures, report.warnings, compatibility)),
-    changed + skipped + hostnameIssues + compatibility.length, noticeDetailLimit - Number(!!guidance))
   if (guidance) details.push(guidance)
   if (Pntf0 != 0 && (Pdbg || typeU == "X")) {
+    var format = typec == "filter-v2rayn" ? "v2rayN JSON" :
+      type0 == "sgmodule" ? "Surge 模块" : type0 == "rewrite" ? "重写" : "分流"
-    var format = type0 == "sgmodule" ? "Surge 模块" : type0 == "rewrite" ? "重写" : "分流"
     details.push("识别格式" + noticeSeparator + format)
   }
   var listing = preview.length ? "规则预览\n" + preview.join("\n") : ""
   if (preview.length && nonEmptyRows > preview.length) listing += "\n另 " + (nonEmptyRows - preview.length) + " 条未展开"
   var title
   if (filteredOut) title = "⚠️ 筛选后无" + kind + "规则"
+  else if (!skipped && !hostnameIssues && loonRemote?.count) title = "ℹ️ 检测到 Loon 远程资源"
   else if (emptyList) title = "ℹ️ " + kind + "列表为空"
   else if (!hasOutput) title = hostnameIssues && !skipped ? "❌ 未导入主机名" : "❌ 未导入" + kind + "规则"
   else if (skipInTitle) title = "⚠️ " + skipped + " 条" + kind + "规则未导入"
@@ -5147,7 +5828,7 @@
   else if (listing) title = "ℹ️ " + kind + "解析明细"
   else if (compatibility.length) title = "ℹ️ " + kind + "解析汇总"
   else title = "✅ " + kind + "解析完成"
+  NotifyResource(title, details, counts.join(noticeSeparator), action, listing)
-  NotifyResource(title, details, counts.join(noticeSeparator), undefined, listing)
 }
 
 function RuleFailureGroups(failures) {
@@ -5178,6 +5859,7 @@
   var section = "",
     inComment = false,
     sectionInComment = false
+  var loonModule = typec == "rewrite-loon" || IsLoonPlugin()
   for (var i = 0; i < cnt.length; i++) {
     if (cnt[i]) {
       var originalRewrite = cnt[i].replace(/\r$/, "")
@@ -5212,6 +5894,36 @@
         cnt0.push(originalRewrite)
         continue
       }
+      if ((section == "[body rewrite]" && /^http-response(?:[ \t]|$)/i.test(cnti)) ||
+        (!section && !inComment && BeginsSurgeResponseBody(cnti))) {
+        var bodyRules = SurgeResponseBody2QX(cnti)
+        if (!bodyRules.length) {
+          failures.push({
+            rule: originalRewrite,
+            reason: "Surge 正文重写缺少 URL 或完整替换对，或字段无法等价转换"
+          })
+        }
+        for (var bodyRule of bodyRules) {
+          var annotated = RuleNoteJoin(noteParts.note, bodyRule)
+          report.surgeBodyRows.add(annotated)
+          cnt0.push(annotated)
+        }
+        continue
+      }
+      var loonKind = LoonRewriteKind(cnti, section, loonModule)
+      if (loonKind) {
+        try {
+          var convertedLoon = LoonRewrite2QX(cnti, loonKind)
+          if (convertedLoon) cnt0.push(RuleNoteJoin(noteParts.note, convertedLoon))
+        } catch (err) {
+          failures.push({
+            rule: originalRewrite,
+            reason: err.nodeReason || "Loon 重写参数无法读取",
+            critical: true
+          })
+        }
+        continue
+      }
       if (ruleRegexLine.test(cnti)) {
         var regexRule = Rule_Policy(noteParts.note + cnti, report, originalRewrite)
         if (!regexRule) continue
@@ -5286,6 +5998,11 @@
       } else if (/\surl(?:-and-header)?\s+jsonjq-(?:request|response)-body\s/i.test(cnti)) {
         // 原生 jq 已是目标格式，保留其匹配表达式和正文。
       } else if (filterRule && /^(?:AND|OR|NOT)\s*,/i.test(cnti)) {
+        var children = Pmix && loonModule && LoonDomainOR(noteParts.note + cnti)
+        if (children) {
+          cnt0.push(...children.map(rule => Rule_Policy(rule, report, originalRewrite)).filter(Boolean))
+          continue
+        }
         failures.push({
           rule: originalRewrite,
           reason: "逻辑组合规则无法直接转换，拆开会改变匹配条件",
@@ -5723,17 +6440,19 @@
   var nodes = []
   for (var index = 0; index < rows.length; index++) {
     var row = rows[index]
+    var hy2Kind = HY2LineKind(row)
+    var isHy2 = hy2Kind == "surge" || hy2Kind == "loon"
+    var isMieru = MieruLineKind(row) == "loon"
-    var isHy2 = HY2LineKind(row) == "surge"
     var isLoon = IsLoonNode(row)
+    if (!isHy2 && !isMieru && !isLoon && !isSurge(row)) continue
-    if (!isHy2 && !isLoon && !isSurge(row)) continue
     var source = {
       format: isLoon ? "Loon" : "Surge",
       raw: rawLine ?? row.replace(/\r$/, "")
     }
+    if (isHy2 || isMieru) {
+      var extended = isHy2 ? HY2Convert(hy2Kind, row, source) : MieruConvert("loon", row, source)
+      if (extended) {
+        nodes.push(extended)
-    if (isHy2) {
-      var hy2 = HY2Convert("surge", row, source)
-      if (hy2) {
-        nodes.push(hy2)
         if (sources) sources.push(source)
       }
       continue
@@ -5950,112 +6669,288 @@
   return nserver
 }
 
+function IsLoonNode(row, inProfile = false) {
+  var match = /^(?![#;\/\[])[^=\r\n]+=\s*([a-z][\w-]*)\s*,(.*)$/i.exec(row.trim())
+  if (!match) return false
+  var type = match[1].toLowerCase()
+  if (["shadowsocks", "shadowsocksr", "vless", "mieru", "snell"].includes(type)) return true
+  if (inProfile && ["wireguard", "tailscale", "custom"].includes(type)) return true
+  var address = /^[^,]+,[^,]+(?:,(.*))?$/.exec(match[2])
+  if (!address) return false
+  var tail = (address[1] ?? "").trim()
+  var positional = tail && !/^[a-z][\w-]*\s*=/i.test(tail)
+  if (["vmess", "trojan", "anytls", "hysteria2"].includes(type)) return !!positional
+  if (["http", "https", "socks5"].includes(type)) {
+    return inProfile || !!positional || match[1] != type ||
+      type == "socks5" && (!tail || /(?:^|,)\s*over-tls\s*=/i.test(tail))
+  }
+  return false
+}
+
+// 引号内的逗号和 SSR 的旧式花括号参数属于原字段。
+function SplitLoonFields(text) {
+  text = text.replace(/("(?:\\.|[^"\\])*"|\{[^{}]*\})|[ \t]+(?:#|;|\/\/).*$/g, (_, value) => value || "").trim()
+  var result = []
+  var field = /((?:"(?:\\.|[^"\\])*"|\{[^{}\r\n]*\}|[^",{}\r\n])*)(,|$)/gy
+  do {
+    var match = field.exec(text)
+    if (!match) NodeInvalid("Loon 字段引号或分隔符无效")
+    result.push(match[1].trim())
+  } while (match[2])
+  return result
-function IsLoonNode(row) {
-  return /^(?![#;\/\[])[^=\r\n]+=\s*(?:ShadowsocksR?|Trojan|VLESS|AnyTLS)\s*,/.test(row.trim())
 }
 
+function LoonUnquote(value) {
+  if (!value.startsWith('"')) return value
+  try {
+    return JSON.parse(value)
+  } catch (err) {
+    NodeInvalid("Loon 字段引号或转义无效")
-function Loon2QX(cnt, source) {
-  var type = cnt.split("=")[1].split(",")[0].trim()
-  var node = ""
-  if (type == "Shadowsocks") { //ss 类型
-    node = LoonSS2QX(cnt)
-  } else if (type == "ShadowsocksR") { //ssr 类型
-    node = LoonSSR2QX(cnt)
-  } else if (type == "Trojan") { // trojan 类型
-    node = LoonTJ2QX(cnt)
-  } else if (type == "VLESS") { // vless 类型
-    node = LoonVL2QX(cnt, source)
-  } else if (type == "AnyTLS") {
-    node = version > 913 ? LoonTLS2QX(cnt, source) : NodeSkip("anytls", "需要 Quantumult X build 914+", true, source)
   }
-  return node
 }
 
+function ReadLoonOptions(parts) {
+  var options = Object.create(null)
+  for (var part of parts) {
+    if (!part) continue
+    var pair = /^([a-z][\w-]*)\s*[:=]\s*(.*)$/i.exec(part)
+    if (!pair || pair[1].toLowerCase() in options) NodeInvalid("Loon 参数无效或重复")
+    options[pair[1].toLowerCase()] = LoonUnquote(pair[2])
+  }
+  return options
+}
+
+function ReadLoonNode(line) {
+  var equal = line.indexOf("=")
+  var name = line.slice(0, equal).trim()
+  var parts = SplitLoonFields(line.slice(equal + 1))
+  var [protocol, server, port] = parts.splice(0, 3)
+  var type = protocol.toLowerCase()
+  var optionPattern = /^[a-z][\w-]*\s*[:=]/i
+  var optionalAuth = ["http", "https", "socks5"].includes(type)
+  var authLength = optionalAuth ? parts.length && !optionPattern.test(parts[0]) ? 2 : 0 : ["shadowsocks", "shadowsocksr", "vmess", "mieru"].includes(type) ? 2 : 1
+  var auth = parts.splice(0, authLength).map(LoonUnquote)
+  if (auth.length != authLength || auth.some(value => !NodeSafeValue(value))) {
+    NodeInvalid("Loon 认证字段缺失或无法安全表示")
+  }
+  var rest = parts.findIndex(part => optionPattern.test(part))
+  var legacy = parts.splice(0, rest < 0 ? parts.length : rest)
+  var options = ReadLoonOptions(parts)
+  if (optionalAuth && (options.username !== undefined || options.password !== undefined)) {
+    if (auth.length || !NodeSafeValue(options.username) || !NodeSafeValue(options.password)) {
+      NodeInvalid("Loon 认证字段缺失、冲突或无法安全表示")
+    }
+    auth = [options.username, options.password]
+  }
+  if (legacy.length) {
+    var keys = type == "shadowsocks" ? ["obfs-name", "obfs-host"] :
+      type == "shadowsocksr" ? ["protocol", "protocol-param", "obfs", "obfs-param"] : []
+    if (keys.length != legacy.length || keys.some(key => options[key] !== undefined)) {
+      NodeInvalid("Loon 位置字段无效或与命名参数冲突")
+    }
+    for (var i = 0; i < keys.length; i++) options[keys[i]] = LoonUnquote(legacy[i]).replace(/^\{(.*)\}$/, "$1")
+  }
+  var host = NodeHost(server)
+  if (loonProfile && !host.startsWith("[") && !IsIPv4(host)) {
+    var dns = (loonProfile.dns ?? "").split("\n").some(row => !IsRuleMetadata(row))
+    var override = (loonProfile.host ?? "").split("\n").some(row => {
+      var name = /^[ \t]*([\w.*?-]+)[ \t]*=/.exec(row)?.[1]
+      return name && new RegExp("^" + escapeRegExp(name).replace(/\\\*/g, ".*").replace(/\\\?/g, ".") + "$", "i").test(host)
+    })
+    if (dns || override) NodeInvalid("无法在节点资源中保留此 Loon 配置的 Host 或 DNS")
+  }
+  return {
+    type,
+    name,
+    host,
+    port: NodePort(port),
+    auth,
+    options
+  }
-// Loon Trojan 转换修复说明 ⟦2026-08-11 14:25:35 +08⟧
-// Loon 的 Trojan 密码位于第 4 个逗号字段，不能复用 Surge 的 password= 取值逻辑。
-function LoonTJ2QX(cnt) {
-  var tag = "tag=" + cnt.split("=")[0].trim();
-  var ipport = [cnt.split(",")[1].trim(), cnt.split(",")[2].trim()].join(":");
-  var pwd = "password=" + cnt.split(",")[3].trim().replace(/^\"|\"$/g, "");
-  var sni = ProxyTLSHost(cnt)
-  var phost = sni ? "tls-host=" + sni : ""
-  var pverify = TLSCertParam(Pcert0, TLSFromProxyLine(cnt));
-  var pudp = paraCheck(cnt, "udp") == "true" ? "udp-relay=true" : "udp-relay=false";
-  return "trojan=" + [ipport, pwd, "over-tls=true", pverify, phost, pudp, tag].filter(Boolean).join(", ");
 }
 
+function LoonConnectionOptions(options, udp) {
+  if (Object.keys(options).some(key => key.startsWith("shadow-tls-")) ||
+    options["script-path"] || options["underlying-proxy"] || options["udp-port"]) {
+    NodeInvalid("无法等价保留 Loon 节点的 ShadowTLS、上游代理或独立 UDP 端口")
+  }
+  if (options["server-dns"] || options["ip-mode"] && !/^(?:auto|dual)$/i.test(options["ip-mode"])) {
+    NodeInvalid("无法等价保留 Loon 节点的专用 DNS 或地址族")
+  }
+  if ((Pudp0 == 1 || udp && Pudp0 != -1) && NodeBool(options["block-quic"], false)) {
+    NodeInvalid("无法等价保留 Loon 节点的 QUIC 阻止开关")
+  }
+  if (options["tls-profile"] && !/^(?:global|default)$/i.test(options["tls-profile"])) {
+    NodeInvalid("无法等价保留 Loon 节点的指定 TLS 指纹")
+  }
-//Loon 的 ss 部分
-function LoonSS2QX(cnt) {
-  var node = "shadowsocks="
-  var ip = [cnt.split(",")[1].trim(), cnt.split(",")[2].trim()].join(":")
-  var mtd = "method=" + cnt.split(",")[3].trim()
-  var pwd = "password=" + cnt.split(",")[4].trim().split("\"")[1]
-  var obfs = cnt.split(",").length == 7 ? ", " + ["obfs=" + cnt.split(",")[5].trim(), "obfs-host=" + cnt.split(",")[6].trim()].join(",") : ""
-  var tag = ", tag=" + cnt.split("=")[0].trim()
-  node = node + [ip, mtd, pwd].join(", ") + obfs + tag
-  return node
 }
 
+function LoonSNI(options) {
+  if (options.sni && options["tls-name"] && options.sni.toLowerCase() != options["tls-name"].toLowerCase()) {
+    NodeInvalid("Loon SNI 与 tls-name 设置冲突")
+  }
+  var sni = options.sni || options["tls-name"]
+  if (sni && sni.toLowerCase() == "off") NodeInvalid("当前目标格式无法保留禁用 SNI 的设置")
+  return TLSHostValue(sni)
-//Loon 的 ssr 部分
-//# SSR 格式：名称=协议类型,地址,端口,加密方式,密码,协议类型,{协议参数},混淆类型,{混淆参数}
-//3 = ShadowsocksR, 1.2.3.4, 443, aes-256-cfb,"password",auth_aes128_md5,{},tls1.2_ticket_auth,{}
-function LoonSSR2QX(cnt) {
-  var node = "shadowsocks="
-  var ip = [cnt.split(",")[1].trim(), cnt.split(",")[2].trim()].join(":")
-  var mtd = "method=" + cnt.split(",")[3].trim()
-  var pwd = "password=" + cnt.split(",")[4].trim().split("\"")[1]
-  var ssrp = "ssr-protocol=" + cnt.split(",")[5].trim()
-  var ssrpara = "ssr-protocol-param=" + cnt.split(",")[6].replace(/\{|\}/g, "").trim()
-  var obfs = "obfs=" + cnt.split(",")[7].trim()
-  var obfshost = "obfs-host=" + cnt.split(",")[8].replace(/\{|\}/g, "").trim()
-  var tag = ", tag=" + cnt.split("=")[0].trim()
-  node = node + [ip, mtd, pwd, ssrp, ssrpara, obfs, obfshost].join(", ") + tag
-  return node
 }
 
+function LoonVerification(options) {
+  return TLSFromSkipVerify(options["skip-cert-verify"], options["server-cert-verify-name"])
+}
+
+function LoonTLSFields(options, tls, server, sni, fields) {
+  var certPin = NodePin(options["tls-cert-sha256"])
+  var keyPin = NodePin(options["tls-pubkey-sha256"])
+  if (!tls) {
+    if (certPin || keyPin || sni || options["public-key"] || options["short-id"] !== undefined || options.alpn) {
+      NodeInvalid("Loon TLS 字段要求启用 TLS")
+    }
+    return sni
+  }
+  if (options["public-key"] || options["short-id"] !== undefined) {
+    if (certPin || keyPin || NodeBool(options["skip-cert-verify"], false) ||
+      options["server-cert-verify-name"] || options.alpn) NodeInvalid("无法等价保留 Loon REALITY 的附加 TLS 参数")
+    var reality = ClashReality({
+      server,
+      servername: sni,
+      "reality-opts": {
+        "public-key": options["public-key"],
+        "short-id": options["short-id"]
+      }
+    }, "Loon")
+    fields.push(reality.fields)
+    return reality.sni
+  }
+  var verification = LoonVerification(options)
+  if (certPin || keyPin) {
+    if (!(version >= 646)) NodeInvalid("SHA-256 指纹需要 Quantumult X build 646+")
+    if (verification == "false" || TLSCertDomainValue(Pcert0) == "false") {
+      NodeInvalid("关闭证书验证会使 SHA-256 指纹失效")
+    }
+    if (certPin) fields.push("tls-cert-sha256=" + certPin)
+    if (keyPin) fields.push("tls-pubkey-sha256=" + keyPin)
+  }
+  fields.push(TLSCertParam(Pcert0, verification))
+  if (options.alpn) {
+    if (!(version >= 712)) NodeInvalid("ALPN 需要 Quantumult X build 712+")
+    var alpn = options.alpn.split(",").map(part => {
+      var value = part.trim()
+      if (!/^(?:h2|http\/1\.1)$/.test(value)) NodeInvalid("无法等价保留 Loon 节点的 ALPN")
+      return ALPNValue(value)
+    }).join("")
+    fields.push("tls-alpn=" + alpn)
+  }
+  return sni
+}
+
+function Loon2QX(line, source) {
+  var protocol = /^[^=]+=\s*([\w-]+)/.exec(line)?.[1].toLowerCase()
+  if (["wireguard", "tailscale", "snell", "custom"].includes(protocol)) {
+    return NodeSkip(protocol, "无法等价转换此 Loon 节点协议", true, source)
+  }
+  var {
+    type,
+    name,
+    host,
+    port,
+    auth,
+    options
+  } = ReadLoonNode(line)
+  if (type == "anytls" && !(version >= 914)) return NodeSkip(type, "需要 Quantumult X build 914+", true, source)
+  if (type == "vless" && !(version >= 821)) return NodeSkip(type, "需要 Quantumult X build 821+", true, source)
+  var udp = NodeBool(options.udp, undefined)
+  LoonConnectionOptions(options, udp)
+  var fields = [host + ":" + port]
+  var kind = type
+  if (type == "shadowsocks" || type == "shadowsocksr") {
+    kind = "shadowsocks"
+    fields.push("method=" + auth[0], "password=" + auth[1])
+    var obfs = options["obfs-name"] || options.obfs
+    if (type == "shadowsocksr") {
+      if (!NodeSafeValue(options.protocol) || !NodeSafeValue(obfs)) NodeInvalid("SSR 协议或混淆方式缺失或无效")
+      fields.push("ssr-protocol=" + options.protocol)
+      if (options["protocol-param"]) fields.push("ssr-protocol-param=" + LoonSafeOption(options["protocol-param"]))
+    } else if (obfs && !["none", "plain", "http", "tls"].includes(obfs)) {
+      return NodeSkip(type, "无法等价转换 Loon SS 的混淆方式", true, source)
+    }
+    if (obfs && !["none", "plain"].includes(obfs)) fields.push("obfs=" + obfs)
+    var obfsHost = options["obfs-host"] || options["obfs-param"]
+    if (obfsHost) fields.push("obfs-host=" + LoonSafeOption(obfsHost))
+    if (options["obfs-uri"]) fields.push("obfs-uri=" + LoonSafeOption(options["obfs-uri"]))
+    if (NodeBool(options["udp-over-tcp"], false)) NodeInvalid("无法确认 Loon Shadowsocks 的 UDP over TCP 版本")
+  } else if (["http", "https", "socks5"].includes(type)) {
+    kind = type == "socks5" ? type : "http"
+    if (udp) NodeInvalid("无法在 Quantumult X 节点中保留此代理的 UDP 中继")
+    if (NodeBool(options["always-use-connect"], false)) NodeInvalid("无法等价保留 Loon 的强制 HTTP CONNECT")
+    if (auth.length) fields.push("username=" + auth[0], "password=" + auth[1])
+    var tls = NodeBool(options["over-tls"], type == "https")
+    if (type == "https" && !tls) NodeInvalid("HTTPS 与关闭 TLS 的参数冲突")
+    var sni = LoonTLSFields(options, tls, host, LoonSNI(options), fields)
+    if (tls) fields.push("over-tls=true")
+    if (sni) fields.push("tls-host=" + sni)
+  } else {
+    var tls = NodeBool(options["over-tls"], type == "trojan" || type == "anytls")
+    var network = (options.transport || (NodeBool(options.ws, false) ? "ws" : "tcp")).toLowerCase()
+    if (network == "http" && type == "trojan") network = "ws"
+    if (!["tcp", "ws", "http"].includes(network) || type == "anytls" && network != "tcp") {
+      return NodeTransportSkip(type, network, source)
+    }
+    if (network == "http" && tls) NodeInvalid("无法等价保留 HTTP 传输的 TLS")
+    if (!tls && (type == "trojan" || type == "anytls")) NodeInvalid("当前目标格式要求此节点启用 TLS")
+    if (type == "vless" && options["encryption-mode"] && options["encryption-mode"] != "none") {
+      NodeInvalid("无法等价保留 Loon VLESS 的 Encryption 设置")
+    }
+    var obfs = network == "ws" ? tls ? "wss" : "ws" : network == "http" ? "http" : ""
+    if (!obfs && tls) fields.push(type == "vmess" || type == "vless" ? "obfs=over-tls" : "over-tls=true")
+    if (obfs) fields.push("obfs=" + obfs)
+    var sni = LoonTLSFields(options, tls, host, LoonSNI(options), fields)
+    var legacyHost = (options["ws-headers"] ?? "").match(/^Host:\s*([^,]+)$/i)?.[1]
+    if (options["ws-headers"] && (!legacyHost || options.host && options.host != legacyHost)) {
+      NodeInvalid("无法等价保留 Loon WebSocket 请求头")
+    }
+    var wsHost = options.host || legacyHost
+    var overHost = obfs == "wss" ? TLSWebSocketHost(sni, wsHost) : TLSHostValue(sni || wsHost)
+    if (overHost) fields.push((obfs || type == "vmess" || type == "vless" ? "obfs-host=" : "tls-host=") + overHost)
+    if (options.path && options["ws-path"] && options.path != options["ws-path"]) {
+      NodeInvalid("Loon 传输路径设置冲突")
+    }
+    var path = options.path || options["ws-path"]
+    if (path && obfs) fields.push("obfs-uri=" + LoonSafeOption(path))
+    if (type == "vmess") {
+      var method = {
+        auto: "aes-128-gcm",
+        "chacha20-ietf-poly1305": "chacha20-poly1305"
+      } [auth[0]] || auth[0]
+      if (!["none", "aes-128-gcm", "chacha20-poly1305"].includes(method)) NodeInvalid("无法等价保留 Loon VMess 加密方式")
+      fields.push("method=" + method)
+      if (options.alterid !== undefined) {
+        if (!/^\d+$/.test(options.alterid)) NodeInvalid("VMess alterId 无效")
+        fields.push("aead=" + (Number(options.alterid) == 0))
+      }
+    }
+    if (type == "vless") {
+      fields.push("method=none")
+      if (options.flow) {
+        if (options.flow != "xtls-rprx-vision" || network != "tcp" || !tls) {
+          NodeInvalid("无法等价保留 Loon VLESS 的 flow")
+        }
+        fields.push("vless-flow=xtls-rprx-vision")
+      }
+    }
+    var password = auth[auth.length - 1]
+    if (["vmess", "vless"].includes(type) &&
+      !/^[a-f\d]{8}(?:-[a-f\d]{4}){3}-[a-f\d]{12}$/i.test(password)) NodeInvalid("VMess/VLESS UUID 无效")
+    fields.push("password=" + password)
+  }
+  if (udp !== undefined) fields.push("udp-relay=" + udp)
+  if (options["fast-open"] !== undefined) fields.push("fast-open=" + NodeBool(options["fast-open"]))
+  if (options["test-url"]) fields.push("server_check_url=" + LoonSafeOption(options["test-url"]))
+  return kind + "=" + [...fields, "tag=" + name].join(", ")
+}
+
+function LoonSafeOption(value) {
+  if (!NodeSafeValue(value)) NodeInvalid("Loon 参数值无法安全表示")
+  return value
-// Loon VLESS 的位置字段与可选传输字段分别解析。
-function LoonVL2QX(line, source) {
-  var parts = line.split(",")
-  var endpoint = NodeHost(parts[1].trim()) + ":" + NodePort(parts[2].trim())
-  var auth = parts[3].trim().replace(/^"(.*)"$/, "$1")
-  if (!LegacyNodeValue(auth)) NodeInvalid("VLESS 认证字段缺失或无效")
-  var fields = NodeFields(parts.slice(4).join(","), true)
-  var transport = fields.transport || "tcp"
-  var tls = NodeBool(fields["over-tls"], false)
-  if (!["tcp", "http", "ws"].includes(transport)) return NodeTransportSkip("vless", transport, source)
-  if (transport == "http" && tls) return NodeSkip("vless", "无法等价保留 HTTP 传输的 TLS", true, source)
-  var obfs = transport == "ws" ? tls ? "wss" : "ws" : transport == "http" ? "http" : tls ? "over-tls" : ""
-  var sni = fields["tls-name"] || fields.sni
-  var host = obfs == "wss" ? TLSWebSocketHost(sni, fields.host) : tls ? TLSHostValue(sni || fields.host) : fields.host
-  var verification = tls && !fields["public-key"] ?
-    TLSCertParam(Pcert0, TLSFromSkipVerify(fields["skip-cert-verify"])) : ""
-  return "vless=" + [
-    endpoint, "method=none", "password=" + auth, obfs ? "obfs=" + obfs : "",
-    host ? "obfs-host=" + host : "", fields.path ? "obfs-uri=" + fields.path : "", verification,
-    fields.flow ? "vless-flow=" + fields.flow : "",
-    fields["public-key"] ? "reality-base64-pubkey=" + fields["public-key"] : "",
-    fields["short-id"] !== undefined ? "reality-hex-shortid=" + fields["short-id"] : "",
-    "tag=" + parts[0].split("=")[0].trim()
-  ].filter(Boolean).join(", ")
-}
-
-// loon anytls
-//loon-tls = AnyTLS,1.1.1.1,443,"jdjdhd",sni=abc.com,skip-cert-verify=true,udp=true,block-quic=false
-function LoonTLS2QX(content, source) {
-  var fields = /^[^,]+,\s*([^,]+),\s*([^,]+),\s*(?:"([^"]*)"|([^,"]*))\s*(?=,|$)/.exec(content)
-  if (!fields) return NodeSkip("anytls", "无法读取 Loon 节点字段", false, source)
-  var auth = fields[3] === undefined ? fields[4].trim() : fields[3]
-  if (!NodeSafeValue(auth)) return NodeSkip("anytls", "认证密码缺失或无法安全表示", false, source)
-  var options = content.slice(fields[0].length)
-  var sni = ProxyTLSHost(options)
-  var verify = TLSFromProxyLine(options)
-  var tag = "tag=" + content.split("=")[0].trim()
-  var endpoint = fields[1].trim() + ":" + fields[2].trim()
-  var udp = Pudp0 == -1 ? "udp-relay=false" : "udp-relay=true"
-  return "anytls= " + [
-    endpoint, "password=" + auth, "over-tls=true", TLSCertParam(Pcert0, verify),
-    sni ? "tls-host=" + sni : "", udp, tag
-  ].filter(Boolean).join(", ")
 }
 
 ////////////////////
@@ -6110,43 +7005,84 @@
 }
 
 // Clash parser
+function ClashProviderNodes(providers, urlGroups) {
-function ClashProviderNodes(providers) {
   var nodes = []
   var issues = new Map()
 
   function skipped(reason) {
     issues.set(reason, (issues.get(reason) || 0) + 1)
   }
+
+  function hasOptions(settings, keys) {
+    return keys.some(key => settings[key] && (typeof settings[key] != "object" || Object.keys(settings[key]).length))
+  }
+
+  function addRemote(address, parameters = "") {
+    // HTTP 请求不使用源 fragment，避免把它误当成 QuanX 解析参数。
+    var url = typeof address == "string" ? address.split("#", 1)[0] : ""
+    var endpoint = /^https?:\/\/(\[[a-f\d:.]+\]|[a-z\d.-]+)(?::(\d{1,5}))?(?=[/?]|$)/i.exec(url)
+    var host = endpoint && endpoint[1]
+    if (!host || !(NodeHostname(host) || host.startsWith("[") && IsBareIPv6(host.slice(1, -1))) ||
+      endpoint[2] && (Number(endpoint[2]) < 1 || Number(endpoint[2]) > 65535) ||
+      url == link0.split("#", 1)[0]) {
+      return skipped("HTTP 地址无效或指向当前资源")
+    }
+    var target = url + parameters
+    if (clashProviderEntries.has(target)) return
+    var entry = ResourceRemoteEntry(target, "Clash 子订阅 " + (clashProviderEntries.size + 1))
+    if (entry) clashProviderEntries.set(target, entry)
+    else skipped("HTTP 地址无法用于添加资源")
+  }
+  for (var provider of Object.values(providers || {})) {
+    // Stash 的远程代理集可省略 type。
+    var type = provider?.type
+    if (type === undefined && typeof provider?.url == "string") type = "http"
+    if (!provider || typeof provider != "object" || !["inline", "http"].includes(type)) {
-  for (var provider of Object.values(providers)) {
-    if (!provider || typeof provider != "object" || !["inline", "http"].includes(provider.type)) {
       skipped("需要手动导入 file 或未知类型")
       continue
     }
+    if (hasOptions(provider, ["filter", "exclude-filter", "exclude-type", "override", "dialer-proxy", "proxy", "header"])) {
-    if (["filter", "exclude-filter", "exclude-type", "override", "dialer-proxy", "proxy", "header"]
-      .some(key => provider[key] && (typeof provider[key] != "object" || Object.keys(provider[key]).length))) {
       skipped("含需要手动保留的筛选、覆盖或请求设置")
       continue
     }
+    var parameters = ""
+    var headers = provider.headers
+    if (headers != null) {
+      var keys = typeof headers == "object" && !Array.isArray(headers) ? Object.keys(headers) : null
+      if (!keys || keys.length && (type != "http" || keys.length != 1 || keys[0].toLowerCase() != "user-agent")) {
+        skipped("含无法保留的请求头")
+        continue
+      }
+      if (keys.length) {
+        var agent = headers[keys[0]]
+        if (Array.isArray(agent) && agent.length == 1) agent = agent[0]
+        if (typeof agent != "string" || !agent.trim() || /[\x00-\x1f\x7f-\x9f\u2028\u2029]/.test(agent)) {
+          skipped("User-Agent 无效或含多个值")
+          continue
+        }
+        if (!(version >= 921)) {
+          skipped("保留 User-Agent 需要 Quantumult X build 921+")
+          continue
+        }
+        try {
+          parameters = "#user-agent=" + encodeURIComponent(agent.trim())
+        } catch (err) {
+          skipped("User-Agent 无效或含多个值")
+          continue
+        }
+      }
+    }
+    if (type == "inline") {
-    if (provider.type == "inline") {
       if (Array.isArray(provider.payload)) {
         for (var node of provider.payload) nodes.push(node)
       } else skipped("inline 缺少有效的 payload 列表")
+    } else addRemote(provider.url, parameters)
+  }
+  for (var group of urlGroups) {
+    if (!Array.isArray(group["use-url"])) skipped("use-url 必须是 URL 列表")
+    else if (hasOptions(group, ["filter", "exclude-filter", "exclude-type"])) skipped("use-url 所在代理组含需手动保留的筛选")
+    else
+      for (var url of group["use-url"]) addRemote(url)
-      continue
-    }
-    // HTTP 请求不使用 fragment，避免把它误当成 QuanX 解析参数。
-    var url = typeof provider.url == "string" ? provider.url.split("#", 1)[0] : ""
-    var address = /^https?:\/\/(\[[a-f\d:.]+\]|[a-z\d.-]+)(?::(\d{1,5}))?(?=[/?]|$)/i.exec(url)
-    var host = address && address[1]
-    if (!host || !(NodeHostname(host) || host.startsWith("[") && IsBareIPv6(host.slice(1, -1))) ||
-      address[2] && (Number(address[2]) < 1 || Number(address[2]) > 65535) ||
-      url == link0.split("#", 1)[0]) {
-      skipped("HTTP 地址无效或指向当前资源")
-      continue
-    }
-    var entry = ResourceRemoteEntry(url, "Clash 子订阅 " + (clashProviderEntries.size + 1))
-    if (entry) {
-      if (!clashProviderEntries.has(url)) clashProviderEntries.set(url, entry)
-    } else skipped("HTTP 地址无法用于添加资源")
   }
   for (var [reason, count] of issues) nodeIssues.push("Clash provider " + count + " 个未导入" + noticeSeparator + reason + "。")
   return nodes
@@ -6172,14 +7108,16 @@
     nodeIssues.push("Clash 的 proxy-providers 必须是映射。")
     providers = {}
   }
+  var groups = config && config["proxy-groups"]
+  var urlGroups = Array.isArray(groups) ? groups.filter(group => group && group["use-url"] !== undefined) : []
   var bb = typeU == "clash" && Array.isArray(config) ? config : config && config.proxies
   if (!Array.isArray(bb)) {
+    if (!providers && !urlGroups.length) throw new Error("Clash proxies must be a list")
-    if (!providers) throw new Error("Clash proxies must be a list")
     if (bb !== undefined) nodeIssues.push("Clash 的 proxies 必须是列表。")
     bb = []
   }
   var directCount = bb.length
+  if (providers || urlGroups.length) bb = bb.concat(ClashProviderNodes(providers, urlGroups))
-  if (providers) bb = bb.concat(ClashProviderNodes(providers))
   nodeCounts.emptyList = bb.length == 0
   records ||= ClashSourceRecords(sourceText, sourceText != cnt)
   var nodelist = []
@@ -6195,6 +7133,10 @@
     try {
       var node = bb[i]
       typecc = node && node.type
+      if (node?.["dialer-proxy"]) {
+        NodeSkip(typecc, "无法保留 dialer-proxy 指定的上游代理", true, source)
+        continue
+      }
       if (typeof typecc == "string" && /^mieru$/i.test(typecc)) {
         node = MieruConvert("clash", node, source)
         if (node) {
@@ -6290,30 +7232,30 @@
     });
 }
 
+function ClashReality(node, format = "Clash") {
-function ClashReality(node) {
   var reality = node["reality-opts"]
   if (reality === undefined || reality && typeof reality == "object" &&
     !Array.isArray(reality) && !Object.keys(reality).length) return null
   if (!Number.isInteger(version) || version < 887) NodeInvalid("REALITY 需要 Quantumult X build 887+")
+  if (!reality || typeof reality != "object" || Array.isArray(reality)) NodeInvalid(format + " REALITY 参数无效")
-  if (!reality || typeof reality != "object" || Array.isArray(reality)) NodeInvalid("Clash REALITY 参数无效")
   if (node.type == "vmess" && !node.tls || node.type == "trojan" && node.tls === false) {
     NodeInvalid("REALITY 需要启用 TLS 传输")
   }
   if (Object.keys(reality).some(key => !["public-key", "short-id", "support-x25519mlkem768"].includes(key)) ||
     NodeBool(reality["support-x25519mlkem768"], false) || ["fingerprint", "certificate", "private-key", "ca", "ca-str", "name-cert-verify"].some(key => node[key]) ||
     node["ech-opts"] && NodeBool(node["ech-opts"].enable, false)) {
+    NodeInvalid("当前目标格式无法等价保留此 " + format + " REALITY 的 TLS 扩展")
-    NodeInvalid("当前目标格式无法等价保留此 Clash REALITY 的 TLS 扩展")
   }
   var key = reality["public-key"]
   var shortId = reality["short-id"]
   if (typeof key != "string" || !/^(?:[A-Za-z0-9+/]{43}|[A-Za-z0-9_-]{43})=?$/.test(key) ||
     shortId !== undefined && (typeof shortId != "string" || !/^(?:[a-f\d]{2}){0,8}$/i.test(shortId))) {
+    NodeInvalid(format + " REALITY 公钥或 Short ID 格式无效")
-    NodeInvalid("Clash REALITY 公钥或 Short ID 格式无效")
   }
   var sni = node.type == "trojan" ? node.sni : node.servername
   if (!sni && node.type == "vmess" && node.network == "ws") sni = ClashWebSocketHost(node)
   if (sni === undefined || sni === "") sni = node.server
+  if (!NodeHostname(sni) || IsIPv4(sni)) NodeInvalid(format + " REALITY 需要有效的 SNI 域名")
-  if (!NodeHostname(sni) || IsIPv4(sni)) NodeInvalid("Clash REALITY 需要有效的 SNI 域名")
   var fields = "reality-base64-pubkey=" + key
   if (shortId !== undefined) fields += ", reality-hex-shortid=" + shortId
   return {
@@ -7236,9 +8178,11 @@
       itemText = anchor ? anchor.value : itemText;
       var item;
       var pair = parseKeyValue(itemText);
+      // Stash 的 MitM 列表中，host:* 是带通配端口的标量。
+      var plainAddress = /^(?:[a-z][a-z0-9+.-]*:\/\/|[a-z\d-]+(?:\.[a-z\d-]+)+:\*$)/i.test(itemText);
       if (itemText == "") {
         item = cursor < lines.length && countIndent(lines[cursor]) > lineIndent ? parseBlock(countIndent(lines[cursor])) : null;
+      } else if (pair && !plainAddress) {
-      } else if (pair && !/^[a-z][a-z0-9+.-]*:\/\//i.test(itemText)) {
         item = Object.create(null);
         var fieldIndent = lineIndent + (/^-[ \t]+/.exec(trimmed)?.[0].length ?? 2);
         var value = parseNestedValue(fieldIndent, pair.value, pair.key);
```
</details>

更新数量：1
