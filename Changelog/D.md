# 更新记录

**2026-11-29 19:25 · D**

**test.js**（修改） · 新增 2 行 / 删除 2 行

```diff
--- 旧版
+++ 新版
@@ -32,8 +32,8 @@
   delete t.related_queries;
   //投票横幅
   delete t.topic;
-  //送礼物
+  //送礼物 👌👌👌
   delete t.gift_reward_info;
-  //谢邀  右边的Tips
+  //谢邀 右边的Tips
   o.endorsement && (o.endorsement = o.endorsement.filter((e) => (delete e.za, e.background_color?.group !== "MapHighlight")));
 }
```

更新数量：1
**2026-11-29 19:16 · D**

**test.js**（修改） · 新增 1 行 / 删除 1 行

```diff
--- 旧版
+++ 新版
@@ -34,6 +34,6 @@
   delete t.topic;
   //送礼物
   delete t.gift_reward_info;
-  //谢邀 右边的Tips
+  //谢邀  右边的Tips
   o.endorsement && (o.endorsement = o.endorsement.filter((e) => (delete e.za, e.background_color?.group !== "MapHighlight")));
 }
```
更新数量：1

**2026-11-29 19:00 · D**

**test.js**（修改） · 新增 38 行 / 删除 5 行

```diff
--- 旧版
+++ 新版
@@ -1,6 +1,39 @@
-123456789 test
-const a = b;
-for (const i of o.items) {
-  i.data = {};
-  b.data = {};
+if (/(?:answers|articles|pins)\/v\d\//.test(url)) {
+  //回答页 /answers/v2/
+  //回答页 /articles/v2/
+  //回答页 /pins/v2/
+  //允许复制
+  o.can_copy = true;
+  //徽章
+  clMs(o);
+  o.third_business?.comment?.result?.forEach(clMs);
+  //赞赏
+  delete o.reward_info;
+  //搜索框预置词
+  delete o.search_word;
+  //搜索词条浮窗
+  delete o.float_search_word;
+  //评论权限
+  if (o.comment_config) o.comment_config.can_reply = true;
+  //评论预置词
+  if (o.comment_config) o.comment_config.place_holder = "写评论";
+  //评论预置词
+  o.interaction_bar_plugins?.forEach((i) => i.comment && (i.comment.placeholder = "写评论"));
+  //送礼物
+  o.structured_content?.segments?.forEach((s) => !["link-card", "matrix-image-card"].includes(s.card?.card_type) && delete s.card);
+  const t = o.third_business || {};
+  //评论预置词
+  if (t.comment) t.comment.place_holder = "写评论";
+  //相关圈子
+  delete t.ring;
+  //相关圈子
+  delete t.ring_pin_info;
+  //相关提问
+  delete t.related_queries;
+  //投票横幅
+  delete t.topic;
+  //送礼物
+  delete t.gift_reward_info;
+  //谢邀 右边的Tips
+  o.endorsement && (o.endorsement = o.endorsement.filter((e) => (delete e.za, e.background_color?.group !== "MapHighlight")));
 }
```
更新数量：1
