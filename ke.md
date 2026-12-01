**2026-12-02 00:24 · ke**

**Weibo_remove_ads.js**（无变化） · +0 / -0

**Bilibili_proto_response_kokoryh.js**（无变化） · +0 / -0

**Bilibili_proto_request_kokoryh.js**（无变化） · +0 / -0

**12306_remove_ads.js**（无变化） · +0 / -0

**AppStoreAPI.js**（无变化） · +0 / -0

**IPATool.Installer.js**（无变化） · +0 / -0

**IThome_remove_ads.js**（无变化） · +0 / -0

**YouTube_remove_ads_response.js**（无变化） · +0 / -0

**Soul_remove_ads.js**（无变化） · +0 / -0

**BaiduSearchHomePage_remove_ads.js**（无变化） · +0 / -0

**NodeLinkCheck.js**（无变化） · +0 / -0

**Amap_remove_ads.lpx**（无变化） · +0 / -0

**NetworkEntryAndExitQueries.js**（无变化） · +0 / -0

**LocationDetection.js**（无变化） · +0 / -0

**SodaMusic_remove_ads.js**（无变化） · +0 / -0

**Taobao_remove_ads.js**（无变化） · +0 / -0

**NeteaseCloudMusic_remove_ads.js**（无变化） · +0 / -0

**RedPaper_remove_ads.js**（无变化） · +0 / -0

**Zhihu_remove_ads.js**（无变化） · +0 / -0

记录数量：19
**2026-11-30 13:09 · ke**

**Weibo_remove_ads.js**（修改） · +4 / -1

<details>
<summary>展开差异（+4 / -1）</summary>

```diff
@@ -5,7 +5,10 @@
 
 const url = $request.url;
 if (!$response) $done({});
+if (!$response.body) $done({});
+let body = $response.body;
+
+// 微博详情页菜单配置
-if (!$response.body) $done({});// 微博详情页菜单配置
 const itemMenusConfig = {
   creatortypeask: false, // 转发任务
   mblog_menus_apeal: true, // 申诉
```
</details>

更新数量：1
**2026-11-30 12:50 · ke**

**Zhihu_remove_ads.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -1,7 +1,7 @@
 /*
 引用地址https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/zhihu.js
 */
+// 2024-10-28 01:35
-// 
 
 if (!$response.body) $done({});
 const url = $request.url;
```
</details>

更新数量：1
**2026-11-30 12:40 · ke**

**12306_remove_ads.js**（修改） · +2 / -1

<details>
<summary>展开差异（+2 / -1）</summary>

```diff
@@ -1,5 +1,6 @@
 /*
+引用地址https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/header.js
+*/
-
 // 2024-11-24 18:15
 
 const url = $request.url;
```
</details>

更新数量：1
**2026-11-30 12:23 · ke**

**Weibo_remove_ads.js**（无变化） · +0 / -0

**Bilibili_proto_response_kokoryh.js**（无变化） · +0 / -0

**Bilibili_proto_request_kokoryh.js**（无变化） · +0 / -0

**12306_remove_ads.js**（无变化） · +0 / -0

**AppStoreAPI.js**（无变化） · +0 / -0

**IPATool.Installer.js**（无变化） · +0 / -0

**IThome_remove_ads.js**（无变化） · +0 / -0

**YouTube_remove_ads_response.js**（无变化） · +0 / -0

**Soul_remove_ads.js**（无变化） · +0 / -0

**BaiduSearchHomePage_remove_ads.js**（无变化） · +0 / -0

**NodeLinkCheck.js**（无变化） · +0 / -0

**Amap_remove_ads.lpx**（无变化） · +0 / -0

**NetworkEntryAndExitQueries.js**（无变化） · +0 / -0

**LocationDetection.js**（无变化） · +0 / -0

**SodaMusic_remove_ads.js**（无变化） · +0 / -0

**Taobao_remove_ads.js**（无变化） · +0 / -0

**NeteaseCloudMusic_remove_ads.js**（无变化） · +0 / -0

**RedPaper_remove_ads.js**（无变化） · +0 / -0

**Zhihu_remove_ads.js**（无变化） · +0 / -0

记录数量：19
**2026-11-30 07:52 · ke**

**Weibo_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**Bilibili_proto_response_kokoryh.js**（无变化） · +0 / -0（历史记录无差异数据）

**Bilibili_proto_request_kokoryh.js**（无变化） · +0 / -0（历史记录无差异数据）

**12306_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**AppStoreAPI.js**（无变化） · +0 / -0（历史记录无差异数据）

**IPATool.Installer.js**（无变化） · +0 / -0（历史记录无差异数据）

**IThome_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**YouTube_remove_ads_response.js**（无变化） · +0 / -0（历史记录无差异数据）

**Soul_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**BaiduSearchHomePage_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**NodeLinkCheck.js**（无变化） · +0 / -0（历史记录无差异数据）

**Amap_remove_ads.lpx**（无变化） · +0 / -0（历史记录无差异数据）

**NetworkEntryAndExitQueries.js**（无变化） · +0 / -0（历史记录无差异数据）

**LocationDetection.js**（无变化） · +0 / -0（历史记录无差异数据）

**SodaMusic_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**Taobao_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**NeteaseCloudMusic_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**RedPaper_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

**Zhihu_remove_ads.js**（无变化） · +0 / -0（历史记录无差异数据）

记录数量：19
