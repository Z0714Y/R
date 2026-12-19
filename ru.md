**2026-12-19 19:00 · ru**

| 文件名 | 状态 | 差异 |
| --- | --- | --- |
| config/amap.lpx | 修改 | +4 / -4 |
| config/myblockads.lpx | 修改 | +21 / -17 |
| config/xiaohongshu.lpx | 修改 | +5 / -5 |
| config/zhihu.lpx | 修改 | +4 / -4 |

<details>
<summary>config/amap.lpx · 展开差异（+4 / -4）</summary>

~~~diff
@@ -2,7 +2,7 @@
 #!desc=缺德地图有治了。
 #!author=RuCu6[https://github.com/RuCu6], kokoryh[https://github.com/kokoryh]
 #!icon=https://rucu6.pages.dev/Icons/app/amap.png
-#!date=2026-08-30 10:10
+#!date=2026-12-19 15:57
 #!loon_version=3.5.1(978)
 
 [Rule]
@@ -18,8 +18,8 @@
 request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/faas\/amap-navigation\/card-service-(?:car-end|route-plan)/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_poi\/tips_adv\?/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/oss\.amap\.com\/ws\/banner\/lists\/\?/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_business\/process\/marketingOperationStructured\?/i then response.json.delete(["data.commonMaterial", "data.tipsOperationLocation", "data.resourcePlacement"])
-response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_poi\/homepage\?/i then response.json.delete("history_tags")
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_business\/process\/marketingOperationStructured\?/i then response.json.delete([`data.commonMaterial`, `data.tipsOperationLocation`, `data.resourcePlacement`])
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_poi\/homepage\?/i then response.json.delete(`history_tags`)
 
 # 首页 - 推广卡片、红点角标、右上角动图、搜索框热词、左下角天气、消息横幅
 request if ${url} ~= /^https:\/\/ai\.amap\.com\/v1\/ai_rec\//i then reject_dict(200)
@@ -34,7 +34,7 @@
 request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/c3frontend\/af-comment\/contentNearbyCard\?/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/(?:order\/car\/(?:feedback\/get_card_questions|feedback\/viptips|king_toolbox_car_bubble|remark\/satisfactionConf|rights_information)|tips\/onscene_visual_optimization)/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/(?:pay\/web\/paySuccess\/info\/request|transportation\/diversion\/resource\/driving)/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/sharedtrip\/taxi\/order_detail_car_tips\?/i then response.json.delete("data.carTips.data.popupInfo")
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/sharedtrip\/taxi\/order_detail_car_tips\?/i then response.json.delete(`data.carTips.data.popupInfo`)
 
 [Script]
 response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/aos\/perception\/publicTravel\/beforeNavi\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除路线规划推广", requires_body=true
~~~
</details>

<details>
<summary>config/myblockads.lpx · 展开差异（+21 / -17）</summary>

~~~diff
@@ -2,7 +2,7 @@
 #!desc=Walalala 自用去广告大合集。
 #!author=RuCu6[https://github.com/RuCu6]
 #!icon=https://rucu6.pages.dev/Icons/app/walalala.png
-#!date=2026-12-18 17:17
+#!date=2026-12-19 15:57
 #!loon_version=3.5.1(978)
 
 [Rule]
@@ -367,33 +367,33 @@
 request if ${url} ~= /^https:\/\/member\.alipan\.com\/v2\/activity\/sign_in_luckyBottle/i then reject_dict(200)
 
 # 阿里巴巴 //acs.m.taobao.com, heic.alicdn.com, guide-acs.m.taobao.com, poplayer.template.alibaba.com
-request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.fliggy\.crm\.screen\.(?:allresource|predict)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/(?:gw|heic)\.alicdn\.com\/imgextra\/i\d\/\d*\/?[\w!]+-\d-(?:octopus|tps)-(?:1080|1125)-\d{4}\.(?:jpg|png)_(?:1\d{3}|9\d{2})x(?:\d|1\d{3}|9\d{2})q[59]0/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alibaba\.advertisementservice\.getadv/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alimama\.etao\.config\.query\/.+?etao_advertise/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alimusic\.common\.mobileservice\.startinit/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.etao\.noah\.query\/.+tao_splash/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.film\.mtopadvertiseapi\.queryadvertise/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.fliggy\.crm\.screen\.(?:allresource|predict)/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.o2o\.ad\.gateway\.get/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.trip\.activity\.querytmsresources/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.cainiao\.adx\.flyad\.getad/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.relationrecommend\.pailitaorecommend\.recommend/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.taobao\.(?:volvo\.secondfloor\.getconfig|shot\.resources\.load|wireless\.home\.(newface|splash)\.awesome\.get)/i then reject_dict(200)
-request if ${url} ~= /^https:\/\/(?:gw|heic)\.alicdn\.com\/imgextra\/i\d\/\d*\/?[\w!]+-\d-(?:octopus|tps)-(?:1080|1125)-\d{4}\.(?:jpg|png)_(?:1\d{3}|9\d{2})x(?:\d|1\d{3}|9\d{2})q[59]0/i then reject_dict(200)
 
 # 百度云 //pan.baidu.com
 request if ${url} ~= /^https:\/\/pan\.baidu\.com\/(?:act\/|aipic\/|aisearch\/|api\/getsyscfg\?|buy\/adx?\/|rest\/)/i then reject_dict(200)
 
 # 昌原云充 五代十路 //www.washpayer.com
-response if ${url} ~= /^http:\/\/ad\.5tao5ai\.com\/common\/getReceipt\?/i then response.json.delete("payload.adInfo")
 request if ${url} ~= /^https:\/\/www\.washpayer\.com\/(?:ad\/getBannerAd|ad\/user-adword|user\/getBannerList)/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/www\.washpayer\.com\/common\/getReceipt/i then response.json.delete("payload.adInfo")
+response if ${url} ~= /^http:\/\/ad\.5tao5ai\.com\/common\/getReceipt\?/i then response.json.delete(`payload.adInfo`)
+response if ${url} ~= /^https:\/\/www\.washpayer\.com\/common\/getReceipt/i then response.json.delete(`payload.adInfo`)
 
 # 东风日产 //oneapph5.dongfeng-nissan.com.cn
 request if ${url} ~= /^https:\/\/oneapph5\.dongfeng-nissan\.com\.cn\/mb-gw\/(?:dndc-gateway\/nissan\/platform\/api\/advertisement\/app\/ad-content|ly-mp-iov-forwarding-service\/iov\/login\/advertapp\/listByCarSeries)/i then reject_dict(200)
 
 # 豆瓣 //api.douban.com, img3.doubanio.com, qnmob3.doubanio.com
-request if ${url} ~= /^https:\/\/api\.douban\.com\/v2\/app_ads\/splash\w+/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/(?:img|qnmob)3\.doubanio\.com\/view\/dale-online\/dale_ad\/public\/\w+/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.douban\.com\/v2\/app_ads\/splash\w+/i then reject_dict(200)
 
 # 工商银行 //image.mybank.icbc.com.cn
 
@@ -413,12 +413,12 @@
 request if ${url} ~= /^https:\/\/api\.coolapk\.com\/v6\/search\?.*type=hotSearch/i then reject_dict(200)
 
 # 猫眼 //p0.pipi.cn
-request if ${url} ~= /^https:\/\/p0\.pipi\.cn\/(?:adAdmin|mediaplus\/maoyantong_ads_fe)\/\w+\.jpe?g\?imageMogr2\/quality\//i then reject_dict(200)
 request if ${url} ~= /^https:\/\/p0\.pipi\.cn\/(?:adAdmin|mediaplus\/maoyantong_ads_fe)\/\w+\.(?:jpe?g|png)\?imageMogr2\/thumbnail\/(?:860x0|880x0|!165x165|!1049x1169)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/p0\.pipi\.cn\/(?:adAdmin|mediaplus\/maoyantong_ads_fe)\/\w+\.jpe?g\?imageMogr2\/quality\//i then reject_dict(200)
 
 # 墨迹天气 //mme.api.moji.com, sns.api.moji.com
-response if ${url} ~= /^https:\/\/mme\.api\.moji\.com\/json\/entrance\/list$/i then response.json.jq("del(.entrance_region_res_list[] | select(.region_name == \"皇冠区域\" or .region_name == \"banner区\")) | .entrance_region_res_list[].entrance_res_list |= if . then map(select(.entrance_name | . != \"墨迹钱包\" and . != \"墨圈\")) else . end")
 request if ${url} ~= /^https:\/\/sns\.api\.moji\.com\/(?:forum|user\/dynamic_v[89]\/json)\//i then reject_dict(200)
+response if ${url} ~= /^https:\/\/mme\.api\.moji\.com\/json\/entrance\/list$/i then response.json.jq(`del(.entrance_region_res_list[] | select(.region_name == "皇冠区域" or .region_name == "banner区")) | .entrance_region_res_list[].entrance_res_list |= if . then map(select(.entrance_name | . != "墨迹钱包" and . != "墨圈")) else . end`)
 
 # 每日万年历
 request if ${url} ~= /^http:\/\/app-cdn\.2q10\.com\/app\/ical\/honored\?/i then reject_dict(200)
@@ -435,7 +435,7 @@
 request if ${url} ~= /^https:\/\/home\.mi\.com\/cgi-op\/api\/v1\/recommendation\/(?:banner|carousel\/banners|myTab|openingBanner)/i then reject_dict(200)
 
 # Reddit //gql.reddit.com, gql-fed.reddit.com
-response if ${url} ~= /^https:\/\/gql(-fed)?\.reddit\.com/i then response.json.jq("jq-path=https://rucu6.pages.dev/JQLang/reddit.jq")
+response if ${url} ~= /^https:\/\/gql(-fed)?\.reddit\.com/i then response.json.jq(`jq-path=https://rucu6.pages.dev/JQLang/reddit.jq`)
 
 # 太平洋寿险 //a.cpiccdn.com
 request if ${url} ~= /^https:\/\/a\.cpiccdn\.com\/config-center\/api\/configfile\/images\/\d{8}\/\d{13}_(?:(?:630|945|1035)_\d{2,4}|123_48|136_136|207_210|408_408|750_750|1125_\d{4})\.(gif|jpg|png)$/i then reject_dict(200)
@@ -445,7 +445,7 @@
 
 # 下厨房 //api.xiachufang.com
 request if ${url} ~= /^https:\/\/api\.xiachufang\.com\/v2\/ad\//i then reject_dict(200)
-response if ${url} ~= /^https:\/\/api\.xiachufang\.com\/v2\/homepage\/paged_waterfall_recommendations\.json/i then response.json.jq(".multiplex_cells |= map(select(.recommendation_cell.label != \"广告\"))")
+response if ${url} ~= /^https:\/\/api\.xiachufang\.com\/v2\/homepage\/paged_waterfall_recommendations\.json/i then response.json.jq(`.multiplex_cells |= map(select(.recommendation_cell.label != "广告"))`)
 
 # 微信 //mp.weixin.qq.com
 request if ${url} ~= /^https:\/\/mp\.weixin\.qq\.com\/mp\/(?:cps_product_info|getappmsgad|getbizbanner|jsmonitor|masonryfeed|relatedarticle|relatedsearchword)/i then reject_dict(200)
@@ -454,16 +454,20 @@
 request if ${url} ~= /^https:\/\/marketing-aibox\.v\.mitvos\.com\/(?:advertise|payGuide\/halfScreenMulti)\//i then reject_dict(200)
 
 # 小米商城 //api.m.mi.com, shop-api.retail.mi.com, xiaomishop.retail.mi.com
-response if ${url} ~= /^https:\/\/api\.m\.mi\.com\/v1\/order\/expressView/i then response.json.delete("data.bottom.ad_info")
 request if ${url} ~= /^https:\/\/api\.m\.mi\.com\/(?:v1\/(?:app\/popup_info|home\/page_feed|home\/recommendBlank|misearch\/search_input|product\/recommendv2)|v2\/search\/search_default)/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/mainSearch/i then response.json.replace("data.recProductList", `[]`)
-response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/home\/v1\/index/i then response.json.delete(["data.floors[0].data.left_icon_config", "data.floors[0].data.right_icon_config"])
-response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/usercenter\/personalHome/i then response.json.delete("data.carouselAD")
 request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/(?:cart|home|personal)\/recommend/i then reject_dict(200)
-request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/(?:act\/mishopSearch\/searchInput|mf\/home\/v1\/feed)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/home\/v1\/feed/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/navi\/(?:rec\/merge\/|skywheel\/(?:homePage\/bottomFloatLayer|mishop\/splash|shop\/resourceAms|ucenter\/pendant|ucenter\/popup))/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/xiaomishop\.retail\.mi\.com\/mtop\/xiaomishop\/product\/compose/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/xiaomishop\.retail\.mi\.com\/mtop\/xiaomishop\/product\/info/i then response.json.delete(["data.carouselAdInfo", "data.product.floatWindow"])
+response if ${url} ~= /^https:\/\/api\.m\.mi\.com\/v1\/order\/expressView/i then response.json.delete(`data.bottom.ad_info`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/(?:discovery|getBeforePageBanners)/i then response.json.jq(`.data = []`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/getHotSearchRank/i then response.json.jq(`.data.tabs = []`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/getSearchBeforePageConfig/i then response.json.jq(`.data = {aiSearchNewStyle: false, aiSearchTabEnable: false}`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/mainSearch/i then response.json.jq(`.data.recProductList = []`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/searchInput/i then response.json.jq(`.data = [{jumpType: 5, width: 0, cornerMarker: "", params: {shadingWordId: "0"}, searchTitle: "", jumpUrl: "", height: 0}]`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/home\/v1\/index/i then response.json.delete([`data.floors[0].data.left_icon_config`, `data.floors[0].data.right_icon_config`])
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/usercenter\/personalHome/i then response.json.delete(`data.carouselAD`)
+response if ${url} ~= /^https:\/\/xiaomishop\.retail\.mi\.com\/mtop\/xiaomishop\/product\/info/i then response.json.delete([`data.carouselAdInfo`, `data.product.floatWindow`])
 
 # 星星充电 //gateway.sccncdn.com, gateway.starcharge.com
 request if ${url} ~= /^https:\/\/gateway\.sccncdn\.com\/app\/v2\/apiV2\/advertisement\/marke\/list\//i then reject_dict(200)
@@ -471,7 +475,7 @@
 
 # 迅雷 //api-shoulei-ssl.xunlei.com, conf-m-ssl.xunlei.com
 request if ${url} ~= /^https:\/\/api-shoulei-ssl\.xunlei\.com\/flowhub\/v1\/slots:batchGet/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/conf-m-ssl\.xunlei\.com\/external\/[0-9-a-z]+\?/i then response.json.delete("values.me_config.common_service_list")
+response if ${url} ~= /^https:\/\/conf-m-ssl\.xunlei\.com\/external\/[0-9-a-z]+\?/i then response.json.delete(`values.me_config.common_service_list`)
 
 # 邮储银行 //login-service.mobile-bank.psbc.com
 request if ${url} ~= /^https:\/\/login-service\.mobile-bank\.psbc\.com\/sn10\/api\/public\/v1\/(?:getStartUpAdvPicture|qryPopInfo)\//i then reject_dict(200)
~~~
</details>

<details>
<summary>config/xiaohongshu.lpx · 展开差异（+5 / -5）</summary>

~~~diff
@@ -2,7 +2,7 @@
 #!desc=集美们都在这里当女菩萨。
 #!author=RuCu6[https://github.com/RuCu6], fmz200[https://github.com/fmz200]
 #!icon=https://rucu6.pages.dev/Icons/app/xiaohongshu.png
-#!date=2026-09-14 11:00
+#!date=2026-12-19 15:43
 #!loon_version=3.5.1(978)
 
 [Rule]
@@ -25,10 +25,10 @@
 request if ${url} ~= /^https:\/\/www\.xiaohongshu\.com\/api\/sns\/(?:v1\/ads\/resource|v2\/hey\/\w+\/hey_gallery)/i then reject_dict(200)
 
 # 搜索页
-response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/search\/banner_list$/i then response.json.replace("data", `{}`)
-response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/search\/hot_list$/i then response.json.replace("data.items", `[]`)
-response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/search\/hint/i then response.json.replace("data.hint_words", `[]`)
-response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/search\/trending\?/i then response.json.replace(["data.queries", "data.hint_word"], [`[]`, `{}`])
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/search\/banner_list$/i then response.json.jq(`.data = {}`)
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/search\/hot_list$/i then response.json.jq(`.data.items = []`)
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/search\/hint/i then response.json.jq(`.data.hint_words = []`)
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/search\/trending\?/i then response.json.jq(`.data.queries = [] | .data.hint_word = {}`)
 
 [Script]
 response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/note\/(?:imagefeed|live_photo\/save)/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除图片和实况照片水印", requires_body=true
~~~
</details>

<details>
<summary>config/zhihu.lpx · 展开差异（+4 / -4）</summary>

~~~diff
@@ -2,7 +2,7 @@
 #!desc=上逼乎, 与世界分享你的装逼故事。
 #!author=RuCu6[https://github.com/RuCu6], blackmatrix7[https://github.com/blackmatrix7]
 #!icon=https://rucu6.pages.dev/Icons/app/zhihu.png
-#!date=2026-08-30 10:10
+#!date=2026-12-19 15:57
 #!loon_version=3.5.1(978)
 
 [Rule]
@@ -28,7 +28,7 @@
 
 # 会员页面 - 弹窗、悬浮动图
 request if ${url} ~= /^https:\/\/api\.zhihu\.com\/(?:bazaar\/float_window|market\/popovers_v2)/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/api\.zhihu\.com\/bazaar\/vip_tab\/header\?/i then response.json.delete(["activity_banner", "activity_window", "vip_tip"])
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/bazaar\/vip_tab\/header\?/i then response.json.delete([`activity_banner`, `activity_window`, `vip_tip`])
 
 # 我的页面 - 项目列表、会员卡片
 request if ${url} ~= /^https:\/\/api\.zhihu\.com\/me\/guides/i then reject_dict(200)
@@ -47,8 +47,8 @@
 request if ${url} ~= /^https:\/\/api\.zhihu\.com\/prague\/related_suggestion_native\/feed\?/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/api\.zhihu\.com\/related_recommend\/feed\/waterfall\?/i then reject_dict(200)
 request if ${url} ~= /^https:\/\/api\.zhihu\.com\/v5\.1\/topics\/answer\/\d+\/relation/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/api\.zhihu\.com\/comment_v5\/(pins\/)?\d+\/root_comment\?/i then response.json.delete("atmosphere_voting_config")
-response if ${url} ~= /^https:\/\/api\.zhihu\.com\/questions\/\d+(?:\/answers|\/feeds|\?include=)/i then response.json.jq("del(.ad_info, .data.ad_info?, .query_info) | if (.data | type) == \"array\" then .data |= map(select(.target?.answer_type? // \"\" | tostring | contains(\"paid\") | not)) else . end")
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/comment_v5\/(pins\/)?\d+\/root_comment\?/i then response.json.delete(`atmosphere_voting_config`)
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/questions\/\d+(?:\/answers|\/feeds|\?include=)/i then response.json.jq(`del(.ad_info, .data.ad_info?, .query_info) | if (.data | type) == "array" then .data |= map(select(.target?.answer_type? // "" | tostring | contains("paid") | not)) else . end`)
 
 # 其他 - 服务器推送配置
 request if ${url} ~= /^https:\/\/api\.zhihu\.com\/ab\/api\/v1\/products\/zhihu\/platforms\/ios\/config/i then reject_dict(200)
~~~
</details>

更新数量：4
