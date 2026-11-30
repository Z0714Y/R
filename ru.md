**2026-11-30 12:50 · ru**

**weibo.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -3,7 +3,7 @@
 const url = $request.url;
 if (!$response) $done({});
 if (!$response.body) $done({});
+let body = $response.body;
-
 
 // 微博详情页菜单配置
 const itemMenusConfig = {
```
</details>

**zhihu.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -1,7 +1,7 @@
 // 2024-10-28 01:35
 
 if (!$response.body) $done({});
+const url = $request.url;
-const url =
 let obj = JSON.parse($response.body);
 
 if (url.includes("/answers/v2/") || url.includes("/articles/v2/")) {
```
</details>

更新数量：2
**2026-11-30 12:40 · ru**

**amap.lpx**（修改） · +2 / -1

<details>
<summary>展开差异（+2 / -1）</summary>

```diff
@@ -1,5 +1,6 @@
 #!name=高德地图
+#!desc=缺德地图有治了。
+#!author=RuCu6[https://github.com/RuCu6], kokoryh[https://github.com/kokoryh]
-#!desc=缺德地图有治了。hor=RuCu6[https://github.com/RuCu6], kokoryh[https://github.com/kokoryh]
 #!icon=https://rucu6.pages.dev/Icons/app/amap.png
 #!date=2026-08-30 10:10
 #!loon_version=3.5.1(978)
```
</details>

**bilibili.json.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -1,4 +1,4 @@
+// 2026-06-19 16:00
-
 
 const url = $request.url;
 if (!$response.body) $done({});
```
</details>

更新数量：2
**2026-11-30 12:23 · ru**

**youtube_gholts.lpx**（无变化） · +0 / -0

**request_gholts.js**（无变化） · +0 / -0

**response_gholts.js**（无变化） · +0 / -0

**key_gholts.js**（无变化） · +0 / -0

**ump_gholts.js**（无变化） · +0 / -0

**bilibili.lpx**（无变化） · +0 / -0

**weibo.lpx**（无变化） · +0 / -0

**amap.lpx**（无变化） · +0 / -0

**xiaohongshu.lpx**（无变化） · +0 / -0

**zhihu.lpx**（无变化） · +0 / -0

**cainiao.lpx**（无变化） · +0 / -0

**caiyun.lpx**（无变化） · +0 / -0

**cloudmusic.lpx**（无变化） · +0 / -0

**myblockads.lpx**（无变化） · +0 / -0

**webpage.lpx**（无变化） · +0 / -0

**amap.js**（无变化） · +0 / -0

**bilibili.json.js**（无变化） · +0 / -0

**cainiao.js**（无变化） · +0 / -0

**break.caiyun.js**（无变化） · +0 / -0

**music163.js**（无变化） · +0 / -0

**weibo.js**（无变化） · +0 / -0

**xiaohongshu.js**（无变化） · +0 / -0

**zhihu.js**（无变化） · +0 / -0

**pornhub.js**（无变化） · +0 / -0

记录数量：24
**2026-11-30 07:52 · ru**

**youtube_gholts.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**request_gholts.js**（无变化） · +0 / -0（历史记录无差异数据）

**response_gholts.js**（无变化） · +0 / -0（历史记录无差异数据）

**key_gholts.js**（无变化） · +0 / -0（历史记录无差异数据）

**ump_gholts.js**（无变化） · +0 / -0（历史记录无差异数据）

**bilibili.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**weibo.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**amap.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**xiaohongshu.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**zhihu.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**cainiao.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**caiyun.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**cloudmusic.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**myblockads.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**webpage.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**amap.js**（无变化） · +0 / -0（历史记录无差异数据）

**bilibili.json.js**（无变化） · +0 / -0（历史记录无差异数据）

**cainiao.js**（无变化） · +0 / -0（历史记录无差异数据）

**break.caiyun.js**（无变化） · +0 / -0（历史记录无差异数据）

**music163.js**（无变化） · +0 / -0（历史记录无差异数据）

**weibo.js**（无变化） · +0 / -0（历史记录无差异数据）

**xiaohongshu.js**（无变化） · +0 / -0（历史记录无差异数据）

**zhihu.js**（无变化） · +0 / -0（历史记录无差异数据）

**pornhub.js**（无变化） · +0 / -0（历史记录无差异数据）

记录数量：24
