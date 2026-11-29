**2026-11-30 01:26 · ke**

**AppStoreAPI.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -1,4 +1,4 @@
+// 模块导入工具类
-// 模块导入
 class $ {
   static async imports(...input) {
     return await Promise.all(input.map((i) => this.import(...i)));
```
</details>

更新数量：1
**2026-11-30 01:04 · ke**

**Weibo_remove_ads.js**（新增） · +1599 / -0

<details>
<summary>展开差异（+1599 / -0）</summary>

```diff
@@ -0,0 +1,1599 @@
+/*
+引用地址：https://raw.githubusercontent.com/RuCu6/Loon/main/Scripts/weibo.js
+*/
+// 2026-04-23 18:00
+
+const url = $request.url;
+if (!$response) $done({});
+if (!$response.body) $done({});
+let body = $response.body;
+
+// 微博详情页菜单配置
+const itemMenusConfig = {
+  creatortypeask: false, // 转发任务
+  mblog_menus_apeal: true, // 申诉
+  mblog_menus_avatar_widget: false, // 用此头像挂件
+  mblog_menus_bullet_shield: true, // 屏蔽弹幕
+  mblog_menus_card_bg: false, // 用此卡片背景
+  mblog_menus_comment_manager: true, // 评论管理
+  mblog_menus_copy_url: true, // 复制链接
+  mblog_menus_custom: false, // 寄微博
+  mblog_menus_delete: true, // 删除
+  mblog_menus_edit: true, // 编辑
+  mblog_menus_edit_history: true, // 编辑记录
+  mblog_menus_edit_video: true, // 编辑视频
+  mblog_menus_favorite: true, // 收藏
+  mblog_menus_follow: true, // 关注
+  mblog_menus_home: false, // 返回首页
+  mblog_menus_long_picture: true, // 生成长图
+  mblog_menus_modify_visible: true, // 设置分享范围
+  mblog_menus_novelty: false, // 新鲜事投稿
+  mblog_menus_open_reward: false, // 赞赏
+  mblog_menus_popularize: false,
+  mblog_menus_promote: false, // 推广
+  mblog_menus_report: true, // 投诉
+  mblog_menus_shield: true, // 屏蔽
+  mblog_menus_sticking: true, // 置顶
+  mblog_menus_video_feedback: false, // 播放反馈
+  mblog_menus_video_later: false // 可能是稍后再看
+};
+
+if (url.includes("/interface/sdk/sdkad.php")) {
+  // 开屏广告
+  let obj = JSON.parse(body.substring(0, body.length - 2));
+  if (obj?.needlocation) {
+    obj.needlocation = false;
+  }
+  if (obj?.show_push_splash_ad) {
+    obj.show_push_splash_ad = false;
+  }
+  if (obj?.background_delay_display_time) {
+    obj.background_delay_display_time = 31536000; // 60 * 60 * 24 * 365 = 31536000
+  }
+  if (obj?.lastAdShow_delay_display_time) {
+    obj.lastAdShow_delay_display_time = 31536000;
+  }
+  if (obj?.realtime_ad_video_stall_time) {
+    obj.realtime_ad_video_stall_time = 0;
+  }
+  if (obj?.realtime_ad_timeout_duration) {
+    obj.realtime_ad_timeout_duration = 0;
+  }
+  if (obj?.ads?.length > 0) {
+    for (let item of obj.ads) {
+      item.displaytime = 0;
+      item.displayintervel = 31536000;
+      item.allowdaydisplaynum = 0;
+      item.begintime = "2040-01-01 00:00:00";
+      item.endtime = "2040-01-01 23:59:59";
+    }
+  }
+  $done({
+    body: JSON.stringify(obj) + "OK"
+  });
+} else {
+  let obj = JSON.parse(body);
+  if (url.includes("/2/cardlist")) {
+    if (obj?.top) {
+      delete obj.top; // 发现页 趋势 顶部头图
+    }
+    if (obj?.cards?.length > 0) {
+      let newCards = [];
+      for (let card of obj.cards) {
+        if (card?.card_group?.length > 0) {
+          let newGroup = [];
+          for (let group of card.card_group) {
+            let cardType = group.card_type;
+            // 120,145 视频版块轮播图 192横版热门视频 电影 颜值 电视剧等
+            if ([120, 145, 192].includes(cardType)) {
+              continue;
+            }
+            // 我的热搜 查看更多热搜
+            if (cardType === 6) {
+              continue;
+            }
+            if (group?.mblog) {
+              removeAvatar(group?.mblog); // 卡片挂件,关注按钮
+            }
+            newGroup.push(group);
+          }
+          card.card_group = newGroup;
+          newCards.push(card);
+        } else {
+          let cardType = card.card_type;
+          // 17猜你想搜 58搜索偏好设置
+          if ([17, 58].includes(cardType)) {
+            continue;
+          }
+          if (card?.mblog) {
+            removeAvatar(card?.mblog); // 卡片挂件,关注按钮
+          }
+          newCards.push(card);
+        }
+      }
+      obj.cards = newCards;
+    }
+  } else if (url.includes("/2/checkin/show")) {
+    // 首页签到
+    if (obj?.show) {
+      obj.show = 0;
+    }
+    if (obj?.show_time) {
+      obj.show_time = 0;
+    }
+  } else if (url.includes("/2/client/publisher_list")) {
+    // 首页右上角按钮
+    if (obj?.elements?.length > 0) {
+      obj.elements = obj.elements.filter((i) => ["写微博", "图片", "视频"].includes(i?.app_name));
+    }
+  } else if (url.includes("/2/comments/build_comments")) {
+    // 评论区
+    if (obj?.datas?.length > 0) {
+      let newItems = [];
+      for (let item of obj.datas) {
+        if (item?.data) {
+          if (!isAd(item?.data)) {
+            if (item?.data?.comment_bubble) {
+              delete item.data.comment_bubble; // 评论气泡
+            }
+            if (item?.data?.comment_bullet_screens_message) {
+              delete item.data.comment_bullet_screens_message; // 评论弹幕
+            }
+            if (item?.data?.hot_icon) {
+              delete item.data.hot_icon; // 热评小图标 弹幕 首评
+            }
+            if (item?.data?.vip_button) {
+              delete item.data.vip_button; // 会员气泡按钮
+            }
+            // 微博伪装评论
+            if (item?.data?.user) {
+              removeAvatar(item?.data); // 头像挂件,关注按钮
+              if (/(超话社区|微博)/.test(item?.data?.user?.name)) {
+                continue;
+              }
+            }
+            // 6为你推荐更多精彩内容 15过滤提示 41评论区氛围调查
+            if ([6, 15, 41].includes(item?.type)) {
+              continue;
+            }
+            if (item.hasOwnProperty("adType")) {
+              continue;
+            }
+            newItems.push(item);
+          }
+        }
+      }
+      obj.datas = newItems;
+    } else if (obj?.root_comments?.length > 0) {
+      let newItems = [];
+      for (let item of obj.root_comments) {
+        if (!isAd(item)) {
+          if (item?.comment_bubble) {
+            delete item.comment_bubble; // 评论气泡 新版本
+          }
+          if (item?.data?.comment_bubble) {
+            delete item.data.comment_bubble; // 评论气泡
+          }
+          if (item?.data?.comment_bullet_screens_message) {
+            delete item.data.comment_bullet_screens_message; // 评论弹幕
+          }
+          if (item?.data?.hot_icon) {
+            delete item.data.hot_icon; // 热评小图标 弹幕 首评
+          }
+          if (item?.data?.vip_button) {
+            delete item.data.vip_button; // 会员气泡按钮
+          }
+          // 微博伪装评论
+          if (item.user) {
+            removeAvatar(item); // 头像挂件,关注按钮
+            if (["超话社区", "微博视频"].includes(item?.user?.name)) {
+              continue;
+            }
+          }
+          newItems.push(item);
+        }
+      }
+      obj.root_comments = newItems;
+    } else if (obj?.comments?.length > 0) {
+      let newItems = [];
+      for (let item of obj.comments) {
+        if (item?.reply_comment?.comment_badge) {
+          delete item.reply_comment.comment_badge;
+        }
+        if (item?.user?.icons) {
+          delete item.user.icons;
+        }
+        newItems.push(item);
+      }
+      obj.comments = newItems;
+    }
+    if (obj?.rootComment) {
+      if (obj?.rootComment?.comment_bubble) {
+        delete obj.rootComment.comment_bubble;
+      }
+    }
+    if (obj?.status?.page_info) {
+      removeVoteInfo(obj?.status); // 投票窗口
+    }
+  } else if (url.includes("/2/container/asyn")) {
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        removeAvatar(item?.data); // 关注按钮
+        if (/infeed_may_interest_in/.test(item?.itemId)) {
+          // 你可能感兴趣的超话
+          continue;
+        }
+        if (item?.itemId === null) {
+          // 横版博主卡片
+          continue;
+        }
+        if (item?.items?.length > 0) {
+          for (let i of item.items) {
+            removeAvatar(i?.data); // 背景卡片
+            removeVoteInfo(i?.data); // 投票窗口
+          }
+        }
+        newItems.push(item);
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/direct_messages/user_list")) {
+    if (obj?.user_list?.length > 0) {
+      obj.user_list = obj.user_list.filter((i) => !["活动通知", "闪聊"].includes(i?.user?.name));
+    }
+  } else if (url.includes("/2/flowlist")) {
+    // 关注列表
+    if (obj?.items?.length > 0) {
+      for (let item of obj.items) {
+        if (item?.items?.length > 0) {
+          for (let i of item.items) {
+            removeAvatar(i?.data); // 背景卡片
+            removeVoteInfo(i?.data); // 投票窗口
+          }
+        }
+      }
+    }
+    if (obj?.channelInfo?.channels?.length > 0) {
+      let newTabs = [];
+      for (let tab of obj.channelInfo.channels) {
+        if (/_selfrecomm/.test(tab?.flowId)) {
+          // 关注页推荐tab
+          continue;
+        } else if (/_chaohua/.test(tab?.flowId)) {
+          // 关注页超话tab
+          continue;
+        } else {
+          newTabs.push(tab);
+        }
+      }
+      obj.channelInfo.channels = newTabs;
+    }
+  } else if (url.includes("/2/flowpage")) {
+    // 热搜列表
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (item?.data?.itemid === "hot-search-push-notice") {
+          // 开启推送通知的提示
+          continue;
+        }
+        if (item?.items?.length > 0) {
+          let newII = [];
+          for (let i of item.items) {
+            if (i?.data.hasOwnProperty("promotion")) {
+              // 热搜列表中的推广项目
+              continue;
+            } else if (/_img_search_stick/.test(i?.data?.pic)) {
+              // 手动置顶的微博热搜
+              continue;
+            } else {
+              newII.push(i);
+            }
+          }
+          item.items = newII;
+        }
+        newItems.push(item);
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/groups/allgroups/v2")) {
+    // 顶部tab
+    if (obj?.pageDatas?.length > 0) {
+      // homeFeed关注 homeHot推荐
+      let newTabs = [];
+      for (let item of obj.pageDatas) {
+        if (item?.pageDataType === "homeExtend") {
+          // 多余的推广tab 比如华为Mate60
+          continue;
+        } else {
+          if (item?.categories?.length > 0) {
+            let newCates = [];
+            for (let i of item.categories) {
+              if (i?.title === "默认分组") {
+                if (i?.pageDatas?.length > 0) {
+                  let newII = [];
+                  for (let ii of i.pageDatas) {
+                    if (["最新微博", "特别关注", "好友圈", "视频"].includes(ii?.title)) {
+                      // 白名单列表
+                      newII.push(ii);
+                    } else {
+                      continue;
+                    }
+                    if (ii?.title === "最新微博") {
+                      ii.title = "微博";
+                    }
+                  }
+                  i.pageDatas = newII;
+                }
+              }
+              newCates.push(i);
+            }
+            item.categories = newCates;
+          }
+          newTabs.push(item);
+        }
+      }
+      obj.pageDatas = newTabs;
+    }
+  } else if (url.includes("/2/messageflow/notice")) {
+    // 消息动态页
+    if (obj?.messages?.length > 0) {
+      let newMsgs = [];
+      for (let msg of obj.messages) {
+        if (msg?.msg_card?.ad_tag) {
+          continue;
+        } else {
+          newMsgs.push(msg);
+        }
+      }
+      obj.messages = newMsgs;
+    }
+  } else if (url.includes("/2/page")) {
+    // 搜索页列表,超话
+    if (obj?.cards?.length > 0) {
+      if (obj?.cards?.[0]?.card_group?.length > 0) {
+        obj.cards[0].card_group = obj.cards[0].card_group.filter(
+          (c) => !(c?.actionlog?.ext?.includes("ads_word") || c?.itemid?.includes("t:51") || c?.itemid?.includes("ads_word"))
+        );
+      }
+      obj.cards = obj.cards.filter(
+        (i) =>
+        !(
+          i?.itemid?.includes("feed_-_invite") || // 超话里的好友
+          i?.itemid?.includes("infeed_friends_recommend") || // 好友关注
+          i?.itemid?.includes("infeed_may_interest_in") || // 你可能感兴趣的超话
+          i?.itemid?.includes("infeed_pagemanual3") || // 手动区域3
+          i?.itemid?.includes("infeed_weibo_mall") || // 微博小店
+          i?.mblog?.mblogtypename?.includes("广告")
+        )
+      );
+    } else if (obj?.card_group?.length > 0) {
+      obj.card_group = obj.card_group.filter((i) => i?.desc?.includes("你可能感兴趣的超话"));
+    }
+  } else if (url.includes("/2/profile/container_timeline")) {
+    if (obj?.loadedInfo?.follow_guide_info) {
+      delete obj.loadedInfo.follow_guide_info; // 个人主页关注弹窗
+    }
+    // 个人主页信息流
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (item?.data?.left_hint?.[0]?.content === "全部微博(0)" && item?.data?.card_type === 216) {
+          // 全部微博为0的博主
+          break;
+        } else if (/内容/.test(item?.data?.name) && item?.data?.card_type === 58) {
+          // 个人微博页刷完后的推荐微博
+          break;
+        } else {
+          if (item?.category === "card") {
+            // 58微博展示时间段提示 216筛选按钮
+            if ([58, 216].includes(item?.data?.card_type)) {
+              if (/没有公开博文，为你推荐以下精彩内容/.test(item?.data?.name)) {
+                // 个人微博页刷完后的推荐信息流
+                continue;
+              }
+            }
+            newItems.push(item);
+          } else if (item?.category === "group") {
+            // 遍历group,保留置顶微博
+            if (item?.header?.data?.icon) {
+              delete item.header.data.icon; // 置顶微博背景图
+            }
+            if (item?.itemId?.includes("INTEREST_PEOPLE")) {
+              // 可能感兴趣的人
+              continue;
+            }
+            if (item?.profile_type_id === "weibo_cardpics") {
+              // 近期热门 精选微博 那年今日等横版内容
+              continue;
+            }
+            if (item?.items?.length > 0) {
+              let newII = [];
+              for (let ii of item.items) {
+                if (ii?.category === "feed") {
+                  removeAvatar(ii?.data); // 头像挂件,关注按钮
+                  removeFeedAd(ii?.data); // 信息流推广
+                  removeVoteInfo(ii?.data); // 投票窗口
+                  // 评论指引
+                  if (ii?.data?.enable_comment_guide) {
+                    ii.data.enable_comment_guide = false;
+                  }
+                  newII.push(ii);
+                } else if (ii?.category === "card") {
+                  if ([10, 48, 176].includes(ii?.data?.card_type)) {
+                    // 最近关注与互动过的博主
+                    continue;
+                  }
+                  if (ii?.data?.rightImage) {
+                    delete ii.data.rightImage; // 新版置顶微博皇冠
+                  }
+                  if (ii?.data?.backgroundImage) {
+                    delete ii.data.backgroundImage; // 新版置顶微博背景图
+                  }
+                  newII.push(ii);
+                }
+              }
+              item.items = newII;
+            }
+            newItems.push(item);
+          } else if (item?.category === "feed") {
+            if (!isAd(item?.data)) {
+              removeFeedAd(item?.data); // 信息流推广
+              removeVoteInfo(item?.data); // 投票窗口
+              if (item?.data?.source?.includes("生日动态")) {
+                // 移除生日祝福微博
+                continue;
+              }
+              if (item?.data?.title?.text !== "热门" && item?.data?.title?.structs?.length > 0) {
+                // 移除赞过的微博 保留热门内容
+                continue;
+              }
+              newItems.push(item);
+            }
+          }
+        }
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/profile/dealatt") || url.includes("/2/friendships/")) {
+    // 个人主页点击关注后展示菜单
+    if (obj?.cards?.length > 0) {
+      obj.cards = []; // 相关推荐卡片
+    }
+    if (obj?.toolbar_menus_new?.items?.length > 0) {
+      let toolbar = obj.toolbar_menus_new;
+      // 底部菜单
+      let newTools = [];
+      for (let item of toolbar.items) {
+        if (item?.identifier === "recommend") {
+          // 相关推荐
+          continue;
+        } else if (/reward_/.test(item?.identifier)) {
+          // 赞赏
+          continue;
+        } else {
+          newTools.push(item);
+        }
+      }
+      toolbar.items = newTools;
+    }
+  } else if (url.includes("/2/profile/me")) {
+    // 我的页面
+    if (obj?.vipHeaderBgImage) {
+      delete obj.vipHeaderBgImage;
+    }
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        let itemId = item.itemId;
+        if (itemId === "profileme_mine") {
+          if (item?.header) {
+            if (item?.header?.vipView) {
+              delete item.header.vipView;
+            }
+            if (item?.header?.vipCenter) {
+              delete item.header.vipCenter;
+            }
+            if (item?.header?.vipIcon) {
+              delete item.header.vipIcon;
+            }
+          }
+          if (item?.items?.length > 0) {
+            for (let d of item.items) {
+              if (d.itemId === "mainnums_friends") {
+                let s = d.click.modules[0].scheme;
+                d.click.modules[0].scheme = s.replace("231093_-_selfrecomm", "231093_-_selffollowed");
+              }
+            }
+          }
+          newItems.push(item);
+        } else if (itemId === "100505_-_top8") {
+          if (item?.items?.length > 0) {
+            item.items = item.items.filter(
+              (i) =>
+              i?.itemId === "100505_-_album" || // 我的相册
+              i?.itemId === "100505_-_like" || // 赞/收藏
+              i?.itemId === "100505_-_watchhistory" || // 浏览记录
+              i?.itemId === "100505_-_draft" // 草稿箱
+              // i?.itemId === "100505_-_pay" || // 我的钱包
+              // i?.itemId === "100505_-_ordercenter" || // 我的订单
+              // i?.itemId === "100505_-_productcenter" || // 创作中心
+              // i?.itemId === "100505_-_promote" || // 广告中心
+            );
+          }
+          newItems.push(item);
+        } else if (itemId === "100505_-_manage") {
+          if (item?.style) {
+            delete item.style;
+          }
+          if (item?.images) {
+            delete item.images; // 移除分隔符的点点点
+          }
+          newItems.push(item);
+        } else if (itemId === "100505_-_manage2") {
+          if (item?.footer) {
+            delete item.footer; // 移除面板样式
+          }
+          if (item?.body) {
+            delete item.body; // 移除框内推广
+          }
+          newItems.push(item);
+        } else if (itemId === "100505_-_chaohua" || itemId === "100505_-_recentlyuser") {
+          newItems.push(item);
+        } else {
+          // 移除其他推广
+          continue;
+        }
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/profile/statuses/tab")) {
+    if (obj?.cards?.length > 0) {
+      let newCards = [];
+      for (let card of obj.cards) {
+        if (card?.card_group?.length > 0) {
+          let newGroup = [];
+          for (let group of card.card_group) {
+            let cardType = group.card_type;
+            // 22那年今天
+            if (cardType === 22) {
+              continue;
+            }
+            if (group?.mblog) {
+              removeAvatar(group?.mblog); // 卡片挂件,关注按钮
+              removeVoteInfo(group?.mblog); // 投票窗口
+            }
+            newGroup.push(group);
+          }
+          card.card_group = newGroup;
+          newCards.push(card);
+        } else {
+          if (card?.mblog) {
+            removeAvatar(card?.mblog); // 卡片挂件,关注按钮
+            removeVoteInfo(card?.mblog); // 投票窗口
+          }
+          newCards.push(card);
+        }
+      }
+      obj.cards = newCards;
+    }
+    if (obj?.cardlistInfo?.page_type === "08") {
+      delete obj.cardlistInfo; // 我的热搜
+    }
+  } else if (url.includes("/2/profile/userinfo")) {
+    // 个人详情页
+    if (obj?.header?.data?.userInfo?.avatar_extend_info) {
+      delete obj.header.data.userInfo.avatar_extend_info; // 头像挂件
+    }
+    if (obj?.profileSkin?.data) {
+      delete obj.profileSkin.data; // 全套个性皮肤
+    }
+    if (obj?.footer?.data) {
+      let toolbar = obj.footer.data.toolbar_menus_new;
+      // 底部菜单项目
+      if (toolbar?.lottie_guide) {
+        delete toolbar.lottie_guide; // 弹窗
+      }
+      if (toolbar?.servicePopup?.subData) {
+        delete toolbar.servicePopup.subData; // 服务悬浮窗口
+      }
+      if (toolbar?.items?.length > 0) {
+        let newTools = [];
+        for (let item of toolbar.items) {
+          if (item?.identifier === "recommend") {
+            // 相关推荐
+            continue;
+          } else if (item?.identifier === "urge") {
+            // 催更
+            continue;
+          } else if (/reward_/.test(item?.identifier)) {
+            // 赞赏
+            continue;
+          } else {
+            newTools.push(item);
+          }
+        }
+        toolbar.items = newTools;
+      }
+    }
+  } else if (url.includes("/2/push/active")) {
+    if (obj?.compose_add_guide) {
+      delete obj.compose_add_guide; // 过期的情人节红包
+    }
+    // delete obj.feed_redpacket; // 首页右上角红包图标
+    if (obj?.floating_windows_force_show) {
+      delete obj.floating_windows_force_show; // 强制展示的悬浮窗
+    }
+    if (obj?.interceptad) {
+      delete obj.interceptad; // 可能是首页签到弹窗
+    }
+    if (obj?.interceptad_cardlist) {
+      delete obj.interceptad_cardlist; // 可能是首页签到弹窗
+    }
+    if (obj?.loginconfig) {
+      delete obj.loginconfig; // 登录领红包
+    }
+    if (obj?.profile_lotties) {
+      delete obj.profile_lotties; // 个人主页头像挂件素材
+    }
+    if (obj?.ug_red_paper) {
+      delete obj.ug_red_paper; // 可能是首页签到弹窗
+    }
+    if (obj?.weibo_pic_banner) {
+      delete obj.weibo_pic_banner; // 微博种草晒图
+    }
+    // 禁用所有的悬浮窗
+    if (obj?.disable_floating_window) {
+      obj.disable_floating_window = "1";
+    }
+    // 首页右上角红包图标
+    if (obj?.feed_redpacket) {
+      obj.feed_redpacket.starttime = "2208960000";
+      obj.feed_redpacket.interval = "31536000";
+      obj.feed_redpacket.endtime = "2209046399";
+      if (obj?.feed_redpacket?.finish_icon) {
+        delete obj.feed_redpacket.finish_icon;
+      }
+      if (obj?.feed_redpacket?.guide) {
+        delete obj.feed_redpacket.guide;
+      }
+      if (obj?.feed_redpacket?.icon) {
+        delete obj.feed_redpacket.icon;
+      }
+      if (obj?.feed_redpacket?.pre_icon) {
+        delete obj.feed_redpacket.pre_icon;
+      }
+    }
+    if (obj?.floating_window_for_live_streaming) {
+      obj.floating_window_for_live_streaming = false;
+    }
+    if (obj?.floating_window_show_interval) {
+      obj.floating_window_show_interval = 31536000;
+    }
+    if (obj?.floating_windows?.length > 0) {
+      obj.floating_windows = obj.floating_windows.filter((i) => !/(?:^ad_?|red_pocket|ug_high_priority)/.test(i?.subtype));
+    }
+  } else if (url.includes("/2/search/")) {
+    // 搜索页信息流
+    if (url.includes("container_timeline")) {
+      if (obj?.loadedInfo) {
+        delete obj.loadedInfo;
+      }
+      if (obj?.items?.length > 0) {
+        let newItems = [];
+        for (let item of obj.items) {
+          if (item?.category === "feed") {
+            if (!isAd(item?.data)) {
+              removeFeedAd(item?.data); // 信息流推广
+              newItems.push(item);
+            }
+          } else if (item?.category === "card") {
+            // 19热议等tab 22商业推广 118横版广告图片 206,249横版视频广告 208实况热聊 217错过了热词 236微博趋势 261奥运滚动横幅
+            if ([19, 22, 118, 206, 208, 217, 236, 249, 261].includes(item?.data?.card_type)) {
+              continue;
+            } else if (item?.data?.itemid === "ads_slide") {
+              // 商业推广 主图 附图
+              continue;
+            } else if (item?.data?.cate_id === "1114") {
+              // 微博趋势标题
+              continue;
+            } else if (item?.data.hasOwnProperty("rank")) {
+              // 奥运等排行榜
+              continue;
+            } else {
+              newItems.push(item);
+            }
+          } else if (item?.category === "cell") {
+            // 保留信息流分割线
+            newItems.push(item);
+          } else if (item?.category === "group") {
+            if (item?.item_category === "insert_item") {
+              // 信息流内部嵌入的“微博热搜”
+              continue;
+            } else {
+              if (item?.items?.length > 0) {
+                let newII = [];
+                for (let ii of item.items) {
+                  // 118横版广告图片 182热议话题 217错过了热词 247横版视频广告 264微博趋势
+                  if ([118, 182, 192, 217, 247, 264].includes(ii?.data?.card_type)) {
+                    continue;
+                  } else if (ii?.data?.cate_id === "1114") {
+                    // 微博趋势
+                    continue;
+                  } else {
+                    removeFeedAd(ii?.data);
+                    newII.push(ii);
+                  }
+                }
+                item.items = newII;
+              }
+            }
+            newItems.push(item);
+          }
+        }
+        obj.items = newItems;
+      }
+    } else if (url.includes("finder")) {
+      if (obj?.channelInfo?.channels?.length > 0) {
+        let newChannels = [];
+        for (let channel of obj.channelInfo.channels) {
+          // 顶部标签栏 白名单
+          if (["band_channel", "discover_channel", "trends_channel"].includes(channel?.key)) {
+            let payload = channel.payload;
+            if (payload) {
+              if (payload?.loadedInfo) {
+                // 去除搜索框填充词
+                if (payload?.loadedInfo?.searchBarContent?.length > 0) {
+                  payload.loadedInfo.searchBarContent = [];
+                }
+                if (payload?.loadedInfo?.headerBack?.channelStyleMap) {
+                  delete payload.loadedInfo.headerBack.channelStyleMap; // 去除搜索背景图片
+                }
+                if (payload?.loadedInfo?.searchBarStyleInfo) {
+                  delete payload.loadedInfo.searchBarStyleInfo; // 搜索框样式
+                }
+              }
+              if (payload?.items?.length > 0) {
+                let newItems = [];
+                for (let item of payload.items) {
+                  if (item?.category === "feed") {
+                    if (!isAd(item?.data)) {
+                      removeFeedAd(item.data); // 信息流推广
+                      // removeAvatar(item.data); // 头像挂件
+                      newItems.push(item);
+                    }
+                  } else if (item?.category === "card") {
+                    // 19热议等tab 22商业推广 118横版广告图片 206,249横版视频广告 208实况热聊 217错过了热词 236微博趋势 261奥运滚动横幅
+                    if ([19, 22, 118, 206, 208, 217, 236, 249, 261].includes(item?.data?.card_type)) {
+                      continue;
+                    } else if (item?.data?.itemid === "ads_slide") {
+                      // 商业推广 主图 附图
+                      continue;
+                    } else if (item?.data?.cate_id === "1114") {
+                      // 微博趋势标题
+                      continue;
+                    } else if (item?.data.hasOwnProperty("rank")) {
+                      // 奥运等排行榜
+                      continue;
+                    } else {
+                      newItems.push(item);
+                    }
+                  } else if (item?.category === "cell") {
+                    // 保留信息流分割线
+                    newItems.push(item);
+                  } else if (item?.category === "group") {
+                    if (item?.item_category === "insert_item") {
+                      // 信息流内部嵌入的“个性化开关”
+                      continue;
+                    } else {
+                      if (item?.items?.length > 0) {
+                        let newII = [];
+                        for (let ii of item.items) {
+                          // 118横版广告图片 182热议话题 192横版好看视频 217错过了热词 247横版视频广告 264微博趋势
+                          if ([118, 182, 192, 217, 247, 264].includes(ii?.data?.card_type)) {
+                            continue;
+                          } else if (ii?.data?.cate_id === "1114") {
+                            // 微博趋势
+                            continue;
+                          } else {
+                            removeFeedAd(ii?.data); // 头像挂件
+                            newII.push(ii);
+                          }
+                        }
+                        item.items = newII;
+                      }
+                    }
+                    newItems.push(item);
+                  }
+                }
+                payload.items = newItems;
+              }
+            }
+            newChannels.push(channel);
+          } else {
+            continue;
+          }
+        }
+        obj.channelInfo.channels = newChannels;
+      }
+      if (obj?.channelInfo?.moreChannels) {
+        // 更多版块
+        delete obj.channelInfo.moreChannels;
+      }
+      if (obj?.header?.insert_data) {
+        delete obj.header.insert_data;
+      }
+      if (obj?.header?.data?.items?.length > 0) {
+        // 2025-01-24更新 新版本finder_window
+        let newItems = [];
+        for (let item of obj.header.data.items) {
+          if (item?.category === "card") {
+            if ([19, 22, 118, 206, 208, 217, 236, 249, 261].includes(item?.data?.card_type)) {
+              continue;
+            }
+            if (item?.data.hasOwnProperty("rank")) {
+              // 各种赛事排行榜
+              continue;
+            }
+          } else if (item?.category === "group") {
+            if (item?.items?.length > 0) {
+              let newII = [];
+              for (let i of item.items) {
+                if ([118, 182, 192, 217, 247, 264].includes(i?.data?.card_type)) {
+                  continue;
+                } else {
+                  newII.push(i);
+                }
+              }
+              item.items = newII;
+            }
+          }
+          newItems.push(item);
+        }
+        obj.header.data.items = newItems;
+      }
+    }
+  } else if (url.includes("/2/searchall")) {
+    if (obj?.header?.data) {
+      // 商品推广头部淘宝跳转
+      const items = ["bg_img", "background_scheme", "background_url"];
+      for (let i of items) {
+        delete obj.header.data[i];
+      }
+    }
+    if (obj?.loadedInfo?.serviceMap?.layer) {
+      delete obj.loadedInfo.serviceMap.layer; // 搜索结果 悬浮窗
+    }
+    if (obj?.footer) {
+      // 讨论区动画
+      if (obj?.footer?.data?.bg_lottie) {
+        delete obj.footer.data.bg_lottie;
+      }
+      if (obj?.footer?.data?.bg_lottie_dark) {
+        delete obj.footer.data.bg_lottie_dark;
+      }
+      if (obj?.footer?.data?.discuss_avatars) {
+        delete obj.footer.data.discuss_avatars; // 进入讨论区气泡动画头像
+      }
+      if (obj?.footer?.data?.menus?.length > 0) {
+        // 底部菜单
+        obj.footer.data.menus = obj.footer.data.menus.filter((i) => !/\d+_ai\./.test(i?.pic));
+      }
+    }
+    if (obj?.cards?.length > 0) {
+      let newCards = [];
+      for (let card of obj.cards) {
+        if (card?.card_group?.length > 0) {
+          let newGroup = [];
+          for (let group of card.card_group) {
+            if (group?.card_type === 22) {
+              // 先筛选card_group里面的card_type
+              // 横版广告图
+              continue;
+            } else if (group?.card_type === 42 && group?.title_extra_text === "广告") {
+              // 推荐品牌广告
+              continue;
+            } else if (group?.card_type === 3 && group?.pics?.length > 0) {
+              // 推荐品牌广告图
+              continue;
+            } else {
+              if (group?.mblog) {
+                // 有mblog字段的过滤广告
+                if (!isAd(group?.mblog)) {
+                  if (group?.mblog?.title_source) {
+                    delete group.mblog.title_source;
+                  }
+                  if (group?.mblog?.source_tag_struct) {
+                    delete group.mblog.source_tag_struct;
+                  }
+                  if (group?.mblog?.extend_info) {
+                    delete group.mblog.extend_info;
+                  }
+                  if (group?.mblog?.common_struct) {
+                    delete group.mblog.common_struct; // 商品橱窗
+                  }
+                  removeAvatar(group?.mblog); // 头像挂件,关注按钮
+                  removeVoteInfo(group?.mblog); // 投票窗口
+                  // 新版热推
+                  if (group?.mblog?.is_ad === 1) {
+                    continue;
+                  }
+                  newGroup.push(group);
+                }
+              } else {
+                newGroup.push(group); // 没有mblog字段的全部推送
+              }
+            }
+          }
+          card.card_group = newGroup;
+          newCards.push(card);
+        } else {
+          if (card?.mblog) {
+            if (!isAd(card?.mblog)) {
+              removeAvatar(card?.mblog); // 头像挂件,关注按钮
+              if (card?.mblog?.title_source) {
+                delete card.mblog.title_source;
+              }
+              if (card?.mblog?.source_tag_struct) {
+                delete card.mblog.source_tag_struct;
+              }
+              if (card?.mblog?.extend_info) {
+                delete card.mblog.extend_info;
+              }
+              if (card?.mblog?.common_struct) {
+                delete card.mblog.common_struct; // 商品橱窗
+              }
+              removeVoteInfo(card?.mblog); // 投票窗口
+              // 隐藏在 cards 里面的投票窗口
+              if (card?.mblog?.page_info?.cards?.length > 0) {
+                let page = card.mblog.page_info;
+                for (let i of page.cards) {
+                  if (i?.media_info?.vote_info) {
+                    delete i.media_info.vote_info;
+                  }
+                }
+              }
+              newCards.push(card);
+            }
+          }
+        }
+      }
+      obj.cards = newCards;
+    }
+    // 13.11.1版本obj下的cards变为了items 2023-11-26
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (!isAd(item?.data)) {
+          if (item?.category === "feed") {
+            removeFeedAd(item?.data); // 信息流推广
+            removeVoteInfo(item?.data); // 投票窗口
+            newItems.push(item);
+          } else if (item?.category === "group") {
+            if (item?.items?.length > 0) {
+              let newII = [];
+              for (let ii of item.items) {
+                if (ii?.cate_id === "638" && ii?.readtimetype === "card") {
+                  // 大家都在问
+                  continue;
+                } else {
+                  if (!isAd(ii?.data)) {
+                    // removeAvatar(ii?.data);
+                    removeFeedAd(ii?.data); // 商品橱窗
+                    // 3推广卡片 17相关搜索 22广告图 25智搜总结 30推荐博主 42,236智搜问答 89商品推广视频 101大家都在问 206推广视频
+                    if ([3, 17, 22, 30, 42, 89, 101, 206].includes(ii?.data?.card_type)) {
+                      continue;
+                    } else if (ii?.data?.card_type === 4 && ii?.data?.cate_id === "640") {
+                      // 大家都在问
+                      continue;
+                    } else if (ii?.data?.card_type === 42 && ii?.data?.is_ads === true) {
+                      // 商品推广desc
+                      continue;
+                    }
+                    newII.push(ii);
+                  }
+                }
+              }
+              item.items = newII;
+            }
+            newItems.push(item);
+          } else {
+            newItems.push(item);
+          }
+        }
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/shproxy/chaohua/discovery/searchactive")) {
+    // 超话搜索页
+    if (obj?.items?.length > 0) {
+      // 1007 可能感兴趣的话题
+      obj.items = obj.items.filter((i) => i?.data?.card_type !== 1007);
+    }
+  } else if (url.includes("/2/statuses/container_detail?")) {
+    // 新版 微博详情页
+    if (obj?.pageHeader?.data?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.pageHeader.data.items) {
+        if (item?.category === "card" && item?.data?.is_ad_card === 1) {
+          // 底部卡片广告
+          continue;
+        } else if (item?.category === "card" && item?.data?.card_type === 227) {
+          // 铁粉参与互动
+          continue;
+        } else if (item?.category === "group" && item?.items?.length > 0) {
+          // 博主好物种草 关注推荐
+          continue;
+        } else if (item?.category === "wboxcard" && item?.data?.card_type === 236) {
+          // 底部横版广告
+          continue;
+        } else if (item?.data?.itemid === "top_searching" && item?.data?.card_type === 248) {
+          // 底部大家都在搜
+          continue;
+        } else {
+          newItems.push(item);
+        }
+      }
+      obj.pageHeader.data.items = newItems;
+    }
+    if (obj?.detailInfo?.extend?.ai_search_share) {
+      // 底部智搜
+      delete obj.detailInfo.extend.ai_search_share;
+    }
+    if (obj?.detailInfo?.extend?.follow_data) {
+      // 关注弹窗
+      delete obj.detailInfo.extend.follow_data;
+    }
+    if (obj?.detailInfo?.extend?.reward_info) {
+      // 赞赏信息
+      delete obj.detailInfo.extend.reward_info;
+    }
+    if (obj?.detailInfo?.extend?.sharecontent) {
+      // 微信领红包
+      delete obj.detailInfo.extend.sharecontent;
+    }
+    if (obj?.detailInfo?.status?.reward_info) {
+      // 赞赏信息
+      delete obj.detailInfo.status.reward_info;
+    }
+  } else if (url.includes("/2/statuses/comments_expand_child")) {
+    // 评论区更多回复 二级页面
+    if (obj?.items?.length > 0) {
+      for (let item of obj.items) {
+        removeAvatar(item?.data); // 头像挂件,关注按钮
+      }
+    }
+  } else if (url.includes("/2/statuses/container_detail_comment")) {
+    // 新版 微博评论区
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (item?.type !== "trend" && item?.type !== "comment_header_tip") {
+          // 广告 铁粉标记
+          if (item?.data) {
+            removeAvatar(item?.data); // 头像挂件,关注按钮
+            if (item?.data?.card_type === 236 || item?.data?.itemid === "ai_summary_entrance_real_show") {
+              // 罗伯特总结
+              continue;
+            }
+            if (item?.data?.comment_bubble) {
+              delete item.data.comment_bubble; // 评论气泡
+            }
+            if (item?.data?.comment_bullet_screens_message) {
+              delete item.data.comment_bullet_screens_message; // 评论弹幕
+            }
+            if (item?.data?.hot_icon) {
+              delete item.data.hot_icon; // 热评小图标 弹幕 首评
+            }
+            if (item?.data?.vip_button) {
+              delete item.data.vip_button; // 会员气泡按钮
+            }
+          }
+          if (item?.items?.length > 0) {
+            let newII = [];
+            for (let ii of item.items) {
+              if (ii?.data) {
+                removeAvatar(ii?.data); // 头像挂件,关注按钮
+                if (/微博智搜/.test(ii?.data?.user?.name)) {
+                  continue;
+                }
+                if (ii?.data?.comment_bubble) {
+                  delete ii.data.comment_bubble; // 评论气泡
+                }
+                if (ii?.data?.comment_bullet_screens_message) {
+                  delete ii.data.comment_bullet_screens_message; // 评论弹幕
+                }
+                if (ii?.data?.hot_icon) {
+                  delete ii.data.hot_icon; // 热评小图标 弹幕 首评
+                }
+                if (ii?.data?.vip_button) {
+                  delete ii.data.vip_button; // 会员气泡按钮
+                }
+              }
+              newII.push(ii);
+            }
+            item.items = newII;
+          }
+          newItems.push(item);
+        }
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/statuses/container_timeline_hot") || url.includes("/2/statuses/unread_hot_timeline")) {
+    // 首页推荐tab信息流
+    for (let s of ["ad", "advertises", "trends", "headers"]) {
+      if (obj?.[s]) {
+        delete obj[s];
+      }
+    }
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (!isAd(item?.data)) {
+          if (item?.category === "feed") {
+            removeFeedAd(item?.data); // 信息流推广
+            removeVoteInfo(item?.data); // 投票窗口
+            newItems.push(item);
+          } else {
+            // 移除其他推广
+            continue;
+          }
+        }
+      }
+      obj.items = newItems;
+    }
+    if (obj?.statuses?.length > 0) {
+      let newStatuses = [];
+      for (let item of obj.statuses) {
+        if (!isAd(item)) {
+          removeFeedAd(item); // 信息流推广
+          newStatuses.push(item);
+        }
+      }
+      obj.statuses = newStatuses;
+    }
+  } else if (url.includes("/2/statuses/container_timeline?") || url.includes("/2/statuses/container_timeline_unread")) {
+    if (obj?.loadedInfo?.headers) {
+      delete obj.loadedInfo.headers; // 首页关注tab信息流
+    }
+    if (obj?.common_struct) {
+      delete obj.common_struct; // 商品橱窗
+    }
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (!isAd(item?.data) && !isAd(item?.status)) {
+          if (item?.category === "dynamic") {
+            if (item?.status?.action_button_icon_dic) {
+              delete item.status.action_button_icon_dic;
+            }
+            removeFeedAd(item?.status); // 信息流推广
+            removeVoteInfo(item?.status); // 投票窗口
+            if (item.status?.title?.structs) {
+              // 移除 未关注人消息 (你关注的博主，他自己关注的别的博主的微博消息)
+              continue;
+            }
+            // 快转内容
+            if (item?.status?.screen_name_suffix_new?.length > 0) {
+              if (item?.status?.screen_name_suffix_new?.[3]?.content === "快转了") {
+                continue;
+              }
+            }
+            // 美妆精选季
+            if (item?.status?.title?.text?.includes("精选")) {
+              continue;
+            }
+            // 未关注博主
+            if (item?.status?.user?.following === false) {
+              continue;
+            }
+            // 关闭关注推荐
+            if (item?.status?.user?.unfollowing_recom_switch === 1) {
+              item.status.user.unfollowing_recom_switch = 0;
+            }
+            // 博主top100
+            if (item?.status?.tag_struct?.length > 0) {
+              item.status.tag_struct = [];
+            }
+            newItems.push(item);
+          } else if (item?.category === "feed") {
+            if (item?.data?.action_button_icon_dic) {
+              delete item.data.action_button_icon_dic;
+            }
+            removeFeedAd(item?.data); // 信息流推广
+            removeVoteInfo(item?.data); // 投票窗口
+            if (item.data?.title?.structs) {
+              // 移除 未关注人消息 (你关注的博主，他自己关注的别的博主的微博消息)
+              continue;
+            }
+            // 快转内容
+            if (item?.data?.screen_name_suffix_new?.length > 0) {
+              if (item?.data?.screen_name_suffix_new?.[3]?.content === "快转了") {
+                continue;
+              }
+            }
+            // 美妆精选季
+            if (item?.data?.title?.text?.includes("精选")) {
+              continue;
+            }
+            // 未关注博主
+            if (item?.data?.user?.following === false) {
+              continue;
+            }
+            // 关闭关注推荐
+            if (item?.data?.user?.unfollowing_recom_switch === 1) {
+              item.data.user.unfollowing_recom_switch = 0;
+            }
+            // 博主top100
+            if (item?.data?.tag_struct?.length > 0) {
+              item.data.tag_struct = [];
+            }
+            newItems.push(item);
+          } else if (item?.category === "feedBiz") {
+            newItems.push(item); // 管理特别关注按钮
+          } else {
+            // 移除其他推广
+            continue;
+          }
+        }
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/statuses/container_timeline_topic")) {
+    // 超话信息流
+    if (obj?.header?.data?.follow_guide_info) {
+      delete obj.header.data.follow_guide_info; // 底部弹出的关注按钮
+    }
+    if (obj?.items?.length > 0) {
+      let newItems = [];
+      for (let item of obj.items) {
+        if (item?.category === "feed") {
+          removeAvatar(item?.data); // 头像挂件,关注按钮
+          if (!isAd(item?.data)) {
+            if (item?.data?.title?.text?.includes("新人导师")) {
+              // 萌新帖 互动赢新人导师
+              delete item.data.title;
+            }
+            newItems.push(item);
+          }
+        } else if (item?.category === "card") {
+          if ([4, 197, 236, 1012].includes(item?.data?.card_type)) {
+            // 4你可能感兴趣的超话 197你可能感兴趣的超话 236壁纸故事 1012热门超话
+            continue;
+          } else {
+            if (item?.data?.card_type === 31 && item?.data?.hotwords?.length > 0) {
+              // 31 搜索框滚动热词
+              item.data.hotwords = [];
+            }
+            if (item?.data?.card_type === 22 && item?.data.hasOwnProperty("card_ad_style")) {
+              continue;
+            }
+            newItems.push(item);
+          }
+        } else if (item?.category === "group") {
+          if (item?.style?.topHover) {
+            delete item.style.topHover; // 空降发帖背景图
+          }
+          if (item?.items?.length > 0) {
+            if (item?.itemId === null) {
+              // 超话页顶部乱七八糟
+              let newII = [];
+              for (let ii of item.items) {
+                if (ii?.data.hasOwnProperty("itemid")) {
+                  if (ii?.data?.itemid?.includes("mine_topics")) {
+                    // 保留我的超话
+                    newII.push(ii);
+                  } else if (ii?.data?.itemid?.includes("tab_search_input")) {
+                    // 保留搜索框
+                    if (ii?.data?.hotwords) {
+                      ii.data.hotwords = [{
+                        word: "搜索超话"
+                      }]; // 删除热搜词
+                    }
+                    newII.push(ii);
+                  } else if (ii?.data?.itemid?.includes("poiRankList")) {
+                    newII.push(ii); // 保留地点超话 地标人气榜
+                  }
+                } else {
+                  newII.push(ii); // 放行无itemid字段的内容
+                }
+                removeAvatar(ii?.data); // 头像挂件,关注按钮
+              }
+              item.items = newII;
+            } else {
+              let newII = [];
+              for (let ii of item.items) {
+                if (ii?.data) {
+                  if (ii?.data?.common_struct) {
+                    delete ii.data.common_struct;
+                  }
+                  removeAvatar(ii?.data);
+                  if ([1008, 1024].includes(ii?.data?.card_type)) {
+                    // 1008关注你感兴趣的超话 1024超话顶部发现
+                    continue;
+                  } else {
+                    newII.push(ii);
+                  }
+                }
+              }
+              item.items = newII;
+            }
+          }
+          if (item?.header?.arrayText?.contents?.length > 0) {
+            // 你的好友也关注了
+            continue;
+          }
+          newItems.push(item);
+        } else {
+          // 移除其他推广
+          continue;
+        }
+      }
+      obj.items = newItems;
+    }
+  } else if (url.includes("/2/statuses/extend")) {
+    // 微博详情页
+    if (obj?.trend?.extra_struct?.extBtnInfo?.btn_picurl?.includes("ad")) {
+      delete obj.trend;
+    }
+    if (obj.trend?.titles) {
+      let title = obj.trend.titles.title;
+      if (/(博主好物种草|相关推荐|专区)/.test(title)) {
+        delete obj.trend;
+      }
+    }
+    const item = [
+      "bubble_guide_data", // 评论区弹窗
+      "button_extra_info", // 推荐评论
+      "display_info", // 二楼
+      "extend_info", // 拓展卡片
+      "floating_button", // 悬浮购物车按钮
+      "follow_data", // 关注提醒
+      "head_cards", // 超话投票
+      "highlight", // 二楼
+      "interaction_extra_info", // ai评论
+      "page_alerts", // 超话新帖 新用户通知
+      "reward_info", // 公益赞赏
+      "source_tag_struct", // 二楼
+      "top_cards" // 大家都在搜
+    ];
+    if (obj) {
+      item.forEach((i) => {
+        delete obj[i];
+      });
+    }
+    if (obj?.custom_action_list?.length > 0) {
+      let newActions = [];
+      for (let item of obj.custom_action_list) {
+        let type = item.type;
+        let add = itemMenusConfig[type];
+        if (type === "mblog_menus_copy_url") {
+          newActions.unshift(item);
+        } else if (add) {
+          newActions.push(item);
+        }
+      }
+      obj.custom_action_list = newActions;
+    }
+    if (obj?.has_common_struct) {
+      obj.has_common_struct = false; // 商品橱窗
+    }
+    if (obj?.enable_comment_guide) {
+      obj.enable_comment_guide = false; // 评论指引
+    }
+  } else if (url.includes("/2/statuses/repost_timeline")) {
+    // 评论详情页 转发区
+    if (obj?.hot_reposts?.length > 0) {
+      // 样式1
+      let newReposts = [];
+      for (let item of obj.hot_reposts) {
+        if (!isAd(item)) {
+          newReposts.push(item);
+        }
+      }
+      obj.hot_reposts = newReposts;
+    }
+    if (obj?.reposts?.length > 0) {
+      // 样式2
+      let newReposts = [];
+      for (let item of obj.reposts) {
+        if (!isAd(item)) {
+          newReposts.push(item);
+        }
+      }
+      obj.reposts = newReposts;
+    }
+  } else if (url.includes("/2/statuses/show")) {
+    removeFeedAd(obj); // 信息流推广
+    // 循环引用中的商品橱窗
+    if (obj?.text) {
+      removeFeedAd(obj.text); // 信息流推广
+    }
+    if (obj?.reward_info) {
+      delete obj.reward_info; // 赞赏信息
+    }
+    // 投票窗口
+    removeVoteInfo(obj);
+  } else if (url.includes("/2/video/full_screen_stream")) {
+    // 视频页
+    if (obj?.statuses?.length > 0) {
+      let newStatuses = [];
+      for (let item of obj.statuses) {
+        if (!isAd(item)) {
+          removeAvatar(item);
+          if (item?.video_info?.tags?.length > 0) {
+            // 投票
+            item.video_info.tags = [];
+          }
+          newStatuses.push(item);
+        }
+      }
+      obj.statuses = newStatuses;
+    }
+  } else if (url.includes("/2/video/tiny_stream_mid_detail")) {
+    if (obj?.status?.video_info?.shopping?.length > 0) {
+      // 带货
+      obj.status.video_info.shopping = [];
+    }
+    if (obj?.status?.video_info?.bottom_banner) {
+      // 大家都在搜
+      obj.status.video_info.bottom_banner = {};
+    }
+    if (obj?.status?.video_info?.float_info) {
+      // 悬浮窗
+      obj.status.video_info.float_info = {};
+    }
+  } else if (url.includes("/2/video/tiny_stream_video_list")) {
+    if (obj?.statuses?.length > 0) {
+      obj.statuses = []; // 移除视频自动连播
+      // obj.statuses = obj.statuses.filter((m) => !(m?.mblogtypename === "广告"));
+    }
+    if (obj?.tab_list?.length > 0) {
+      obj.tab_list = [];
+    }
+  } else if (url.includes("/2/!/huati/discovery_home_bottom_channels")) {
+    if (obj?.button_configs) {
+      delete obj.button_configs; // 超话左上角,右上角图标
+    }
+    // 广场页
+    if (obj?.channelInfo?.channel_list?.length > 0) {
+      obj.channelInfo.channel_list = obj.channelInfo.channel_list.filter((t) => t?.title !== "广场");
+    }
+  } else if (url.includes("/aj/appicon/list")) {
+    if (obj?.data?.list?.length > 0) {
+      for (let item of obj.data.list) {
+        if (item?.cardType) {
+          item.cardType = 2;
+        }
+      }
+    }
+  } else if (url.includes("/v1/ad/preload") || url.includes("/v2/ad/preload")) {
+    // 开屏广告
+    if (obj?.ads?.length > 0) {
+      for (let item of obj.ads) {
+        item.start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+        item.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+        item.daily_display_cnt = 50; // total_display_cnt: 50
+        item.display_duration = 0;
+      }
+      if (obj?.ads?.creatives?.length > 0) {
+        for (let item of obj.ads.creatives) {
+          item.start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+          item.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+          item.daily_display_cnt = 50; // total_display_cnt: 50
+          item.display_duration = 0;
+        }
+      }
+    }
+  } else if (url.includes("/wbapplua/wbpullad.lua") || url.includes("/preload/get_ad")) {
+    // 开屏广告
+    if (obj?.cached_ad?.ads?.length > 0) {
+      for (let item of obj.cached_ad.ads) {
+        item.show_count = 50;
+        item.duration = 0; // 60 * 60 * 24 * 365 = 31536000
+        item.start_date = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+        item.end_date = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+      }
+    }
+  }
+  $done({
+    body: JSON.stringify(obj)
+  });
+}
+
+// 判断信息流
+function isAd(data) {
+  if (data?.mblogtypename === "广告") {
+    return true;
+  }
+  if (data?.mblogtypename === "热推") {
+    return true;
+  }
+  if (data?.readtimetype === "adMblog") {
+    return true;
+  }
+  if (data?.promotion?.recommend === "广告") {
+    return true;
+  }
+  if (data?.promotion?.recommend === "热推") {
+    return true;
+  }
+  if (data?.promotion?.type?.includes("ad")) {
+    return true;
+  }
+  if (data?.content_auth_info?.content_auth_title === "广告") {
+    return true;
+  }
+  if (data?.content_auth_info?.content_auth_title === "热推") {
+    return true;
+  }
+  if (data?.ads_material_info?.is_ads === true) {
+    return true;
+  }
+  return false;
+}
+
+// 移除头像挂件,关注按钮
+function removeAvatar(data) {
+  if (data?.block_card_bg) {
+    delete data.block_card_bg;
+  }
+  if (data?.buttons) {
+    delete data.buttons;
+  }
+  if (data?.cardid) {
+    delete data.cardid;
+  }
+  if (data?.icons) {
+    delete data.icons;
+  }
+  if (data?.mblog_buttons) {
+    delete data.mblog_buttons; // 转发按钮图标
+  }
+  if (data?.pic_bg_new) {
+    delete data.pic_bg_new;
+  }
+  if (data?.user?.avatargj_id) {
+    delete data.user.avatargj_id;
+  }
+  if (data?.user?.avatar_extend_info) {
+    delete data.user.avatar_extend_info;
+  }
+  if (data?.user?.cardid) {
+    delete data.user.cardid;
+  }
+  if (data?.user?.icons) {
+    delete data.user.icons;
+  }
+  if (data?.user?.mbtype) {
+    delete data.user.mbtype; // 会员等级图标
+  }
+}
+
+// 移除信息流关注按钮,推广,热评
+function removeFeedAd(item) {
+  removeAvatar(item); // 头像挂件,关注按钮
+  if (item?.retweeted_status) {
+    removeAvatar(item?.retweeted_status);
+  }
+  if (item?.common_struct) {
+    delete item.common_struct; // 商品橱窗
+  }
+  if (item?.comment_summary) {
+    delete item.comment_summary; // 移除信息流中的热评
+  }
+  if (item?.extend_info) {
+    delete item.extend_info; // 商品橱窗
+  }
+  if (item?.semantic_brand_params) {
+    delete item.semantic_brand_params; // 商品橱窗
+  }
+}
+
+// 移除投票窗口
+function removeVoteInfo(item) {
+  if (item?.page_info?.media_info?.vote_info) {
+    delete item.page_info.media_info.vote_info;
+  }
+}
```
</details>

**Bilibili_proto_response_kokoryh.js**（新增） · +4598 / -0

<details>
<summary>展开差异（+4598 / -0）</summary>

```diff
@@ -0,0 +1,4598 @@
+// 脚本引用 https://raw.githubusercontent.com/kokoryh/Sparkle/master/dist/bilibili.protobuf.response.js
+// Built at: 2026/9/6 18:56:07
+var _ = a => async (e, t) => {
+  let n = r => async () => {
+    let i = r === a.length ? t : a[r];
+    if (i) return await i(e, n(r + 1))
+  };
+  return n(0)()
+};
+
+function he(a) {
+  return a instanceof Uint8Array
+}
+
+function hn(a) {
+  return typeof a != "object" || a === null ? String(a) : a instanceof Error ? `${a.toString()} ${JSON.stringify({stack:a.stack})}` : Array.isArray(a) ? JSON.stringify(a) : typeof a.toString == "function" && a.toString !== Object.prototype.toString ? a.toString() : JSON.stringify(a)
+}
+
+function bn() {
+  let a = "";
+  return typeof $environment < "u" && $environment["device-model"] ? a = $environment["device-model"] : typeof $loon < "u" && (a = $loon), a
+}
+
+function be(a) {
+  return $utils.ungzip(a)
+}
+var gn = (i => (i[i.DEBUG = 1] = "DEBUG", i[i.INFO = 2] = "INFO", i[i.WARN = 3] = "WARN", i[i.ERROR = 4] = "ERROR", i[i.OFF = 5] = "OFF", i))(gn || {}),
+  T = class {
+    static level = 4;
+    static setLevel(e) {
+      this.level = Number(e) || gn[e.toUpperCase()] || 4
+    }
+    static log(...e) {
+      console.log(e.map(t => hn(t)).join(" "))
+    }
+    static debug(...e) {
+      this.level > 1 || this.log("[DEBUG]", ...e)
+    }
+    static info(...e) {
+      this.level > 2 || this.log("[INFO]", ...e)
+    }
+    static warn(...e) {
+      this.level > 3 || this.log("[WARN]", ...e)
+    }
+    static error(...e) {
+      this.level > 4 || this.log("[ERROR]", ...e)
+    }
+  };
+var q = class extends Error {
+    constructor(t, n = `Process exited with code ${t}`) {
+      super(n);
+      this.code = t
+    }
+    code;
+    name = "Exit";
+    toString() {
+      return `[${this.name}] ${this.message}`
+    }
+  },
+  K = class extends Error {
+    name = "Abort"
+  };
+var D = class {
+    static createInstance() {
+      if (typeof $loon < "u") return new ge;
+      if (typeof $task < "u") throw new Error("QuantumultX is not supported");
+      return new G
+    }
+    request;
+    response;
+    state = {};
+    argument = {};
+    #e;
+    get url() {
+      return this.#e || (this.#e = new URL(this.request.url)), this.#e
+    }
+    get path() {
+      return this.url.pathname
+    }
+    get method() {
+      return this.request.method
+    }
+    constructor() {
+      this.request = this.createRequest(typeof $request < "u" ? $request : null), this.response = this.createResponse(typeof $response < "u" ? $response : null)
+    }
+    getJSON(e) {
+      let t = this.getVal(e);
+      return t ? JSON.parse(t) : null
+    }
+    setJSON(e, t) {
+      this.setVal(JSON.stringify(e), t)
+    }
+    exit() {
+      $done({})
+    }
+    onerror(e) {
+      if (e instanceof K) {
+        this.state.type = "abort";
+        return
+      }
+      if (this.state.type = "exit", e instanceof q) {
+        e.code !== 0 && T.error(e.toString());
+        return
+      }
+      T.error(e, this.toString())
+    }
+    end() {
+      let e = this.state.type;
+      e === "response" ? this.done(this.response) : e === "fakeResponse" ? this.done({
+        response: this.response
+      }) : e === "request" ? this.done(this.request) : e === "abort" ? this.abort() : this.exit()
+    }
+    toString() {
+      let {
+        method: e,
+        url: t
+      } = this.request, {
+        status: n,
+        body: r
+      } = this.response;
+      return JSON.stringify({
+        method: e,
+        url: t,
+        status: n,
+        body: r
+      })
+    }
+  },
+  G = class extends D {
+    createRequest(e) {
+      return Object.create(e, {
+        bodyBytes: {
+          get() {
+            return this.body
+          },
+          set(t) {
+            this.body = t
+          }
+        }
+      })
+    }
+    createResponse(e) {
+      return Object.create(e, {
+        bodyBytes: {
+          get() {
+            return this.body
+          },
+          set(t) {
+            this.body = t
+          }
+        }
+      })
+    }
+    initArgument(e) {
+      if (Object.assign(this.argument, e), typeof $argument == "string") try {
+        Object.assign(this.argument, JSON.parse($argument))
+      } catch (t) {
+        T.log(t)
+      }
+    }
+    getVal(e) {
+      return $persistentStore.read(e)
+    }
+    setVal(e, t) {
+      $persistentStore.write(e, t)
+    }
+    fetch(e) {
+      let {
+        method: t,
+        body: n,
+        timeout: r = 5,
+        ...i
+      } = e;
+      return new Promise((f, s) => {
+        $httpClient[t.toLowerCase()]({
+          ...i,
+          body: n,
+          "binary-mode": he(n),
+          timeout: r
+        }, (o, l, d) => {
+          if (o) return s(o);
+          f(this.createResponse({
+            ...l,
+            body: d
+          }))
+        })
+      })
+    }
+    notify(e = "", t = "", n = "", r = {}) {
+      let {
+        openUrl: i,
+        clipboard: f,
+        mediaUrl: s,
+        dismiss: o,
+        sound: l = !0
+      } = r, d = {
+        url: i,
+        text: f,
+        "media-url": s,
+        "auto-dismiss": o,
+        sound: l
+      };
+      i ? d.action = "open-url" : f && (d.action = "clipboard"), $notification.post(e, t, n, d)
+    }
+    done(e) {
+      $done({
+        ...e
+      })
+    }
+    abort() {
+      $done({
+        abort: !0
+      })
+    }
+  },
+  ge = class extends G {
+    initArgument(e) {
+      super.initArgument(e), typeof $argument == "object" && Object.assign(this.argument, $argument)
+    }
+    fetch(e) {
+      return e.timeout = (e.timeout ?? 5) * 1e3, e.alpn = "h2", super.fetch(e)
+    }
+    notify(e = "", t = "", n = "", r = {}) {
+      let {
+        openUrl: i,
+        mediaUrl: f,
+        clipboard: s,
+        delay: o
+      } = r, l = {
+        openUrl: i,
+        mediaUrl: f,
+        clipboard: s
+      };
+      $notification.post(e, t, n, l, o)
+    }
+    abort() {
+      $done()
+    }
+  };
+var H = class {
+  middleware = [];
+  use(e) {
+    return this.middleware.push(e), this
+  }
+  run() {
+    let e = D.createInstance();
+    _(this.middleware)(e).catch(t => e.onerror(t)).finally(() => e.end())
+  }
+};
+var wn = (a, e) => e().then(() => {
+  a.state.type = "response"
+});
+var kn = async (a, e) => {
+  let t = a.response.bodyBytes;
+  a.response.bodyBytes = t[0] ? be(t.subarray(5)) : t.subarray(5), await e(), t = a.response.bodyBytes;
+  let n = t.length,
+    r = new Uint8Array(5 + n);
+  r[0] = 0, r[1] = n >>> 24, r[2] = n >>> 16 & 255, r[3] = n >>> 8 & 255, r[4] = n & 255, r.set(t, 5), a.response.bodyBytes = r
+};
+var Bn = a => (e, t) => (e.initArgument(a), T.setLevel(String(e.argument.logLevel)), T.debug("[Argument]", e.argument), t());
+var L = Bn({
+    displayUpList: "show",
+    purifyComment: !0,
+    sponsorBlock: !0
+  }),
+  Rn = (a, e) => e().then(() => {
+    if (a.response.h2_trailers !== void 0) return;
+    let t = a.request.headers["x-bili-moss-engine-type"];
+    if (t === void 0) return;
+    if (t !== "1") {
+      T.error(`x-bili-moss-engine-type: ${t}`);
+      return
+    }
+    let n = a.response.headers;
+    Object.hasOwn(n, "grpc-status") || (a.response.headers = {
+      ...n,
+      "grpc-status": "0"
+    })
+  });
+var M = class {
+  path;
+  methods;
+  stack;
+  constructor(e, t, n) {
+    this.path = e, this.methods = t, this.stack = n
+  }
+};
+var hi = (a, e) => e.path === a.path,
+  In = (a, e) => e.request.url.endsWith(a.path);
+var J = class {
+  stack = [];
+  matchPath;
+  constructor(e = {}) {
+    this.matchPath = e.matchPath || hi
+  }
+  use(...e) {
+    return this.register("", [], e)
+  }
+  get(e, ...t) {
+    return this.register(e, ["GET"], t)
+  }
+  post(e, ...t) {
+    return this.register(e, ["POST"], t)
+  }
+  routes() {
+    return (e, t) => {
+      let n = this.match(e);
+      if (!n.route) return t();
+      e.state.route = !0;
+      let r = n.pathAndMethod.flatMap(i => i.stack);
+      return _(r)(e, t)
+    }
+  }
+  routeNotMatched() {
+    return (e, t) => t().then(() => {
+      if (!e.state.route) throw new Error("Unexpected request")
+    })
+  }
+  match(e) {
+    let t = {
+      path: [],
+      pathAndMethod: [],
+      route: !1
+    };
+    for (let n of this.stack)(n.path === "" || this.matchPath(n, e)) && (t.path.push(n), (n.methods.length === 0 || n.methods.includes(e.method)) && (t.pathAndMethod.push(n), n.methods.length > 0 && (t.route = !0)));
+    return t
+  }
+  register(e, t, n) {
+    if (Array.isArray(e))
+      for (let r of e) this.stack.push(new M(r, t, n));
+    else this.stack.push(new M(e, t, n));
+    return this
+  }
+};
+
+function X(a) {
+  let e = typeof a;
+  if (e == "object") {
+    if (Array.isArray(a)) return "array";
+    if (a === null) return "null"
+  }
+  return e
+}
+
+function Nn(a) {
+  return a !== null && typeof a == "object" && !Array.isArray(a)
+}
+var U = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/".split(""),
+  Y = [];
+for (let a = 0; a < U.length; a++) Y[U[a].charCodeAt(0)] = a;
+Y[45] = U.indexOf("+");
+Y[95] = U.indexOf("/");
+
+function Tn(a) {
+  let e = a.length * 3 / 4;
+  a[a.length - 2] == "=" ? e -= 2 : a[a.length - 1] == "=" && (e -= 1);
+  let t = new Uint8Array(e),
+    n = 0,
+    r = 0,
+    i, f = 0;
+  for (let s = 0; s < a.length; s++) {
+    if (i = Y[a.charCodeAt(s)], i === void 0) switch (a[s]) {
+      case "=":
+        r = 0;
+      case `
+`:
+      case "\r":
+      case "	":
+      case " ":
+        continue;
+      default:
+        throw Error("invalid base64 string.")
+    }
+    switch (r) {
+      case 0:
+        f = i, r = 1;
+        break;
+      case 1:
+        t[n++] = f << 2 | (i & 48) >> 4, f = i, r = 2;
+        break;
+      case 2:
+        t[n++] = (f & 15) << 4 | (i & 60) >> 2, f = i, r = 3;
+        break;
+      case 3:
+        t[n++] = (f & 3) << 6 | i, r = 0;
+        break
+    }
+  }
+  if (r == 1) throw Error("invalid base64 string.");
+  return t.subarray(0, n)
+}
+
+function xn(a) {
+  let e = "",
+    t = 0,
+    n, r = 0;
+  for (let i = 0; i < a.length; i++) switch (n = a[i], t) {
+    case 0:
+      e += U[n >> 2], r = (n & 3) << 4, t = 1;
+      break;
+    case 1:
+      e += U[r | n >> 4], r = (n & 15) << 2, t = 2;
+      break;
+    case 2:
+      e += U[r | n >> 6], e += U[n & 63], t = 0;
+      break
+  }
+  return t && (e += U[r], e += "=", t == 1 && (e += "=")), e
+}
+var u;
+(function(a) {
+  a.symbol = Symbol.for("protobuf-ts/unknown"), a.onRead = (t, n, r, i, f) => {
+    (e(n) ? n[a.symbol] : n[a.symbol] = []).push({
+      no: r,
+      wireType: i,
+      data: f
+    })
+  }, a.onWrite = (t, n, r) => {
+    for (let {
+        no: i,
+        wireType: f,
+        data: s
+      }
+      of a.list(n)) r.tag(i, f).raw(s)
+  }, a.list = (t, n) => {
+    if (e(t)) {
+      let r = t[a.symbol];
+      return n ? r.filter(i => i.no == n) : r
+    }
+    return []
+  }, a.last = (t, n) => a.list(t, n).slice(-1)[0];
+  let e = t => t && Array.isArray(t[a.symbol])
+})(u || (u = {}));
+var p;
+(function(a) {
+  a[a.Varint = 0] = "Varint", a[a.Bit64 = 1] = "Bit64", a[a.LengthDelimited = 2] = "LengthDelimited", a[a.StartGroup = 3] = "StartGroup", a[a.EndGroup = 4] = "EndGroup", a[a.Bit32 = 5] = "Bit32"
+})(p || (p = {}));
+
+function On() {
+  let a = 0,
+    e = 0;
+  for (let n = 0; n < 28; n += 7) {
+    let r = this.buf[this.pos++];
+    if (a |= (r & 127) << n, (r & 128) == 0) return this.assertBounds(), [a, e]
+  }
+  let t = this.buf[this.pos++];
+  if (a |= (t & 15) << 28, e = (t & 112) >> 4, (t & 128) == 0) return this.assertBounds(), [a, e];
+  for (let n = 3; n <= 31; n += 7) {
+    let r = this.buf[this.pos++];
+    if (e |= (r & 127) << n, (r & 128) == 0) return this.assertBounds(), [a, e]
+  }
+  throw new Error("invalid varint")
+}
+
+function z(a, e, t) {
+  for (let i = 0; i < 28; i = i + 7) {
+    let f = a >>> i,
+      s = !(!(f >>> 7) && e == 0),
+      o = (s ? f | 128 : f) & 255;
+    if (t.push(o), !s) return
+  }
+  let n = a >>> 28 & 15 | (e & 7) << 4,
+    r = e >> 3 != 0;
+  if (t.push((r ? n | 128 : n) & 255), !!r) {
+    for (let i = 3; i < 31; i = i + 7) {
+      let f = e >>> i,
+        s = !!(f >>> 7),
+        o = (s ? f | 128 : f) & 255;
+      if (t.push(o), !s) return
+    }
+    t.push(e >>> 31 & 1)
+  }
+}
+var Z = 65536 * 65536;
+
+function we(a) {
+  let e = a[0] == "-";
+  e && (a = a.slice(1));
+  let t = 1e6,
+    n = 0,
+    r = 0;
+
+  function i(f, s) {
+    let o = Number(a.slice(f, s));
+    r *= t, n = n * t + o, n >= Z && (r = r + (n / Z | 0), n = n % Z)
+  }
+  return i(-24, -18), i(-18, -12), i(-12, -6), i(-6), [e, n, r]
+}
+
+function Q(a, e) {
+  if (e >>> 0 <= 2097151) return "" + (Z * e + (a >>> 0));
+  let t = a & 16777215,
+    n = (a >>> 24 | e << 8) >>> 0 & 16777215,
+    r = e >> 16 & 65535,
+    i = t + n * 6777216 + r * 6710656,
+    f = n + r * 8147497,
+    s = r * 2,
+    o = 1e7;
+  i >= o && (f += Math.floor(i / o), i %= o), f >= o && (s += Math.floor(f / o), f %= o);
+
+  function l(d, g) {
+    let b = d ? String(d) : "";
+    return g ? "0000000".slice(b.length) + b : b
+  }
+  return l(s, 0) + l(f, s) + l(i, 1)
+}
+
+function ke(a, e) {
+  if (a >= 0) {
+    for (; a > 127;) e.push(a & 127 | 128), a = a >>> 7;
+    e.push(a)
+  } else {
+    for (let t = 0; t < 9; t++) e.push(a & 127 | 128), a = a >> 7;
+    e.push(1)
+  }
+}
+
+function Un() {
+  let a = this.buf[this.pos++],
+    e = a & 127;
+  if ((a & 128) == 0) return this.assertBounds(), e;
+  if (a = this.buf[this.pos++], e |= (a & 127) << 7, (a & 128) == 0) return this.assertBounds(), e;
+  if (a = this.buf[this.pos++], e |= (a & 127) << 14, (a & 128) == 0) return this.assertBounds(), e;
+  if (a = this.buf[this.pos++], e |= (a & 127) << 21, (a & 128) == 0) return this.assertBounds(), e;
+  a = this.buf[this.pos++], e |= (a & 15) << 28;
+  for (let t = 5;
+    (a & 128) !== 0 && t < 10; t++) a = this.buf[this.pos++];
+  if ((a & 128) != 0) throw new Error("invalid varint");
+  return this.assertBounds(), e >>> 0
+}
+var w;
+
+function bi() {
+  let a = new DataView(new ArrayBuffer(8));
+  w = globalThis.BigInt !== void 0 && typeof a.getBigInt64 == "function" && typeof a.getBigUint64 == "function" && typeof a.setBigInt64 == "function" && typeof a.setBigUint64 == "function" ? {
+    MIN: BigInt("-9223372036854775808"),
+    MAX: BigInt("9223372036854775807"),
+    UMIN: BigInt("0"),
+    UMAX: BigInt("18446744073709551615"),
+    C: BigInt,
+    V: a
+  } : void 0
+}
+bi();
+
+function Pn(a) {
+  if (!a) throw new Error("BigInt unavailable, see https://github.com/timostamm/protobuf-ts/blob/v1.0.8/MANUAL.md#bigint-support")
+}
+var Wn = /^-?[0-9]+$/,
+  te = 4294967296,
+  ee = 2147483648,
+  ne = class {
+    constructor(e, t) {
+      this.lo = e | 0, this.hi = t | 0
+    }
+    isZero() {
+      return this.lo == 0 && this.hi == 0
+    }
+    toNumber() {
+      let e = this.hi * te + (this.lo >>> 0);
+      if (!Number.isSafeInteger(e)) throw new Error("cannot convert to safe number");
+      return e
+    }
+  },
+  B = class a extends ne {
+    static from(e) {
+      if (w) switch (typeof e) {
+        case "string":
+          if (e == "0") return this.ZERO;
+          if (e == "") throw new Error("string is no integer");
+          e = w.C(e);
+        case "number":
+          if (e === 0) return this.ZERO;
+          e = w.C(e);
+        case "bigint":
+          if (!e) return this.ZERO;
+          if (e < w.UMIN) throw new Error("signed value for ulong");
+          if (e > w.UMAX) throw new Error("ulong too large");
+          return w.V.setBigUint64(0, e, !0), new a(w.V.getInt32(0, !0), w.V.getInt32(4, !0))
+      } else switch (typeof e) {
+        case "string":
+          if (e == "0") return this.ZERO;
+          if (e = e.trim(), !Wn.test(e)) throw new Error("string is no integer");
+          let [t, n, r] = we(e);
+          if (t) throw new Error("signed value for ulong");
+          return new a(n, r);
+        case "number":
+          if (e == 0) return this.ZERO;
+          if (!Number.isSafeInteger(e)) throw new Error("number is no integer");
+          if (e < 0) throw new Error("signed value for ulong");
+          return new a(e, e / te)
+      }
+      throw new Error("unknown value " + typeof e)
+    }
+    toString() {
+      return w ? this.toBigInt().toString() : Q(this.lo, this.hi)
+    }
+    toBigInt() {
+      return Pn(w), w.V.setInt32(0, this.lo, !0), w.V.setInt32(4, this.hi, !0), w.V.getBigUint64(0, !0)
+    }
+  };
+B.ZERO = new B(0, 0);
+var k = class a extends ne {
+  static from(e) {
+    if (w) switch (typeof e) {
+      case "string":
+        if (e == "0") return this.ZERO;
+        if (e == "") throw new Error("string is no integer");
+        e = w.C(e);
+      case "number":
+        if (e === 0) return this.ZERO;
+        e = w.C(e);
+      case "bigint":
+        if (!e) return this.ZERO;
+        if (e < w.MIN) throw new Error("signed long too small");
+        if (e > w.MAX) throw new Error("signed long too large");
+        return w.V.setBigInt64(0, e, !0), new a(w.V.getInt32(0, !0), w.V.getInt32(4, !0))
+    } else switch (typeof e) {
+      case "string":
+        if (e == "0") return this.ZERO;
+        if (e = e.trim(), !Wn.test(e)) throw new Error("string is no integer");
+        let [t, n, r] = we(e);
+        if (t) {
+          if (r > ee || r == ee && n != 0) throw new Error("signed long too small")
+        } else if (r >= ee) throw new Error("signed long too large");
+        let i = new a(n, r);
+        return t ? i.negate() : i;
+      case "number":
+        if (e == 0) return this.ZERO;
+        if (!Number.isSafeInteger(e)) throw new Error("number is no integer");
+        return e > 0 ? new a(e, e / te) : new a(-e, -e / te).negate()
+    }
+    throw new Error("unknown value " + typeof e)
+  }
+  isNegative() {
+    return (this.hi & ee) !== 0
+  }
+  negate() {
+    let e = ~this.hi,
+      t = this.lo;
+    return t ? t = ~t + 1 : e += 1, new a(t, e)
+  }
+  toString() {
+    if (w) return this.toBigInt().toString();
+    if (this.isNegative()) {
+      let e = this.negate();
+      return "-" + Q(e.lo, e.hi)
+    }
+    return Q(this.lo, this.hi)
+  }
+  toBigInt() {
+    return Pn(w), w.V.setInt32(0, this.lo, !0), w.V.setInt32(4, this.hi, !0), w.V.getBigInt64(0, !0)
+  }
+};
+k.ZERO = new k(0, 0);
+var Vn = {
+  readUnknownField: !0,
+  readerFactory: a => new Be(a)
+};
+
+function Cn(a) {
+  return a ? Object.assign(Object.assign({}, Vn), a) : Vn
+}
+var Be = class {
+  constructor(e, t) {
+    this.varint64 = On, this.uint32 = Un, this.buf = e, this.len = e.length, this.pos = 0, this.view = new DataView(e.buffer, e.byteOffset, e.byteLength), this.textDecoder = t ?? new TextDecoder("utf-8", {
+      fatal: !0,
+      ignoreBOM: !0
+    })
+  }
+  tag() {
+    let e = this.uint32(),
+      t = e >>> 3,
+      n = e & 7;
+    if (t <= 0 || n < 0 || n > 5) throw new Error("illegal tag: field no " + t + " wire type " + n);
+    return [t, n]
+  }
+  skip(e) {
+    let t = this.pos;
+    switch (e) {
+      case p.Varint:
+        for (; this.buf[this.pos++] & 128;);
+        break;
+      case p.Bit64:
+        this.pos += 4;
+      case p.Bit32:
+        this.pos += 4;
+        break;
+      case p.LengthDelimited:
+        let n = this.uint32();
+        this.pos += n;
+        break;
+      case p.StartGroup:
+        let r;
+        for (;
+          (r = this.tag()[1]) !== p.EndGroup;) this.skip(r);
+        break;
+      default:
+        throw new Error("cant skip wire type " + e)
+    }
+    return this.assertBounds(), this.buf.subarray(t, this.pos)
+  }
+  assertBounds() {
+    if (this.pos > this.len) throw new RangeError("premature EOF")
+  }
+  int32() {
+    return this.uint32() | 0
+  }
+  sint32() {
+    let e = this.uint32();
+    return e >>> 1 ^ -(e & 1)
+  }
+  int64() {
+    return new k(...this.varint64())
+  }
+  uint64() {
+    return new B(...this.varint64())
+  }
+  sint64() {
+    let [e, t] = this.varint64(), n = -(e & 1);
+    return e = (e >>> 1 | (t & 1) << 31) ^ n, t = t >>> 1 ^ n, new k(e, t)
+  }
+  bool() {
+    let [e, t] = this.varint64();
+    return e !== 0 || t !== 0
+  }
+  fixed32() {
+    return this.view.getUint32((this.pos += 4) - 4, !0)
+  }
+  sfixed32() {
+    return this.view.getInt32((this.pos += 4) - 4, !0)
+  }
+  fixed64() {
+    return new B(this.sfixed32(), this.sfixed32())
+  }
+  sfixed64() {
+    return new k(this.sfixed32(), this.sfixed32())
+  }
+  float() {
+    return this.view.getFloat32((this.pos += 4) - 4, !0)
+  }
+  double() {
+    return this.view.getFloat64((this.pos += 8) - 8, !0)
+  }
+  bytes() {
+    let e = this.uint32(),
+      t = this.pos;
+    return this.pos += e, this.assertBounds(), this.buf.subarray(t, t + e)
+  }
+  string() {
+    return this.textDecoder.decode(this.bytes())
+  }
+};
+
+function h(a, e) {
+  if (!a) throw new Error(e)
+}
+var gi = 34028234663852886e22,
+  wi = -34028234663852886e22,
+  ki = 4294967295,
+  Bi = 2147483647,
+  Ri = -2147483648;
+
+function P(a) {
+  if (typeof a != "number") throw new Error("invalid int 32: " + typeof a);
+  if (!Number.isInteger(a) || a > Bi || a < Ri) throw new Error("invalid int 32: " + a)
+}
+
+function W(a) {
+  if (typeof a != "number") throw new Error("invalid uint 32: " + typeof a);
+  if (!Number.isInteger(a) || a > ki || a < 0) throw new Error("invalid uint 32: " + a)
+}
+
+function V(a) {
+  if (typeof a != "number") throw new Error("invalid float 32: " + typeof a);
+  if (Number.isFinite(a) && (a > gi || a < wi)) throw new Error("invalid float 32: " + a)
+}
+var En = {
+  writeUnknownFields: !0,
+  writerFactory: () => new Re
+};
+
+function An(a) {
+  return a ? Object.assign(Object.assign({}, En), a) : En
+}
+var Re = class {
+  constructor(e) {
+    this.stack = [], this.textEncoder = e ?? new TextEncoder, this.chunks = [], this.buf = []
+  }
+  finish() {
+    this.chunks.push(new Uint8Array(this.buf));
+    let e = 0;
+    for (let r = 0; r < this.chunks.length; r++) e += this.chunks[r].length;
+    let t = new Uint8Array(e),
+      n = 0;
+    for (let r = 0; r < this.chunks.length; r++) t.set(this.chunks[r], n), n += this.chunks[r].length;
+    return this.chunks = [], t
+  }
+  fork() {
+    return this.stack.push({
+      chunks: this.chunks,
+      buf: this.buf
+    }), this.chunks = [], this.buf = [], this
+  }
+  join() {
+    let e = this.finish(),
+      t = this.stack.pop();
+    if (!t) throw new Error("invalid state, fork stack empty");
+    return this.chunks = t.chunks, this.buf = t.buf, this.uint32(e.byteLength), this.raw(e)
+  }
+  tag(e, t) {
+    return this.uint32((e << 3 | t) >>> 0)
+  }
+  raw(e) {
+    return this.buf.length && (this.chunks.push(new Uint8Array(this.buf)), this.buf = []), this.chunks.push(e), this
+  }
+  uint32(e) {
+    for (W(e); e > 127;) this.buf.push(e & 127 | 128), e = e >>> 7;
+    return this.buf.push(e), this
+  }
+  int32(e) {
+    return P(e), ke(e, this.buf), this
+  }
+  bool(e) {
+    return this.buf.push(e ? 1 : 0), this
+  }
+  bytes(e) {
+    return this.uint32(e.byteLength), this.raw(e)
+  }
+  string(e) {
+    let t = this.textEncoder.encode(e);
+    return this.uint32(t.byteLength), this.raw(t)
+  }
+  float(e) {
+    V(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setFloat32(0, e, !0), this.raw(t)
+  }
+  double(e) {
+    let t = new Uint8Array(8);
+    return new DataView(t.buffer).setFloat64(0, e, !0), this.raw(t)
+  }
+  fixed32(e) {
+    W(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setUint32(0, e, !0), this.raw(t)
+  }
+  sfixed32(e) {
+    P(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setInt32(0, e, !0), this.raw(t)
+  }
+  sint32(e) {
+    return P(e), e = (e << 1 ^ e >> 31) >>> 0, ke(e, this.buf), this
+  }
+  sfixed64(e) {
+    let t = new Uint8Array(8),
+      n = new DataView(t.buffer),
+      r = k.from(e);
+    return n.setInt32(0, r.lo, !0), n.setInt32(4, r.hi, !0), this.raw(t)
+  }
+  fixed64(e) {
+    let t = new Uint8Array(8),
+      n = new DataView(t.buffer),
+      r = B.from(e);
+    return n.setInt32(0, r.lo, !0), n.setInt32(4, r.hi, !0), this.raw(t)
+  }
+  int64(e) {
+    let t = k.from(e);
+    return z(t.lo, t.hi, this.buf), this
+  }
+  sint64(e) {
+    let t = k.from(e),
+      n = t.hi >> 31,
+      r = t.lo << 1 ^ n,
+      i = (t.hi << 1 | t.lo >>> 31) ^ n;
+    return z(r, i, this.buf), this
+  }
+  uint64(e) {
+    let t = B.from(e);
+    return z(t.lo, t.hi, this.buf), this
+  }
+};
+var Sn = {
+    emitDefaultValues: !1,
+    enumAsInteger: !1,
+    useProtoFieldName: !1,
+    prettySpaces: 0
+  },
+  Fn = {
+    ignoreUnknownFields: !1
+  };
+
+function Dn(a) {
+  return a ? Object.assign(Object.assign({}, Fn), a) : Fn
+}
+
+function Ln(a) {
+  return a ? Object.assign(Object.assign({}, Sn), a) : Sn
+}
+var ie = Symbol.for("protobuf-ts/message-type");
+
+function Ie(a) {
+  let e = !1,
+    t = [];
+  for (let n = 0; n < a.length; n++) {
+    let r = a.charAt(n);
+    r == "_" ? e = !0 : /\d/.test(r) ? (t.push(r), e = !0) : e ? (t.push(r.toUpperCase()), e = !1) : n == 0 ? t.push(r.toLowerCase()) : t.push(r)
+  }
+  return t.join("")
+}
+var c;
+(function(a) {
+  a[a.DOUBLE = 1] = "DOUBLE", a[a.FLOAT = 2] = "FLOAT", a[a.INT64 = 3] = "INT64", a[a.UINT64 = 4] = "UINT64", a[a.INT32 = 5] = "INT32", a[a.FIXED64 = 6] = "FIXED64", a[a.FIXED32 = 7] = "FIXED32", a[a.BOOL = 8] = "BOOL", a[a.STRING = 9] = "STRING", a[a.BYTES = 12] = "BYTES", a[a.UINT32 = 13] = "UINT32", a[a.SFIXED32 = 15] = "SFIXED32", a[a.SFIXED64 = 16] = "SFIXED64", a[a.SINT32 = 17] = "SINT32", a[a.SINT64 = 18] = "SINT64"
+})(c || (c = {}));
+var I;
+(function(a) {
+  a[a.BIGINT = 0] = "BIGINT", a[a.STRING = 1] = "STRING", a[a.NUMBER = 2] = "NUMBER"
+})(I || (I = {}));
+var $;
+(function(a) {
+  a[a.NO = 0] = "NO", a[a.PACKED = 1] = "PACKED", a[a.UNPACKED = 2] = "UNPACKED"
+})($ || ($ = {}));
+
+function Mn(a) {
+  var e, t, n, r;
+  return a.localName = (e = a.localName) !== null && e !== void 0 ? e : Ie(a.name), a.jsonName = (t = a.jsonName) !== null && t !== void 0 ? t : Ie(a.name), a.repeat = (n = a.repeat) !== null && n !== void 0 ? n : $.NO, a.opt = (r = a.opt) !== null && r !== void 0 ? r : a.repeat || a.oneof ? !1 : a.kind == "message", a
+}
+
+function $n(a) {
+  if (typeof a != "object" || a === null || !a.hasOwnProperty("oneofKind")) return !1;
+  switch (typeof a.oneofKind) {
+    case "string":
+      return a[a.oneofKind] === void 0 ? !1 : Object.keys(a).length == 2;
+    case "undefined":
+      return Object.keys(a).length == 1;
+    default:
+      return !1
+  }
+}
+var re = class {
+  constructor(e) {
+    var t;
+    this.fields = (t = e.fields) !== null && t !== void 0 ? t : []
+  }
+  prepare() {
+    if (this.data) return;
+    let e = [],
+      t = [],
+      n = [];
+    for (let r of this.fields)
+      if (r.oneof) n.includes(r.oneof) || (n.push(r.oneof), e.push(r.oneof), t.push(r.oneof));
+      else switch (t.push(r.localName), r.kind) {
+        case "scalar":
+        case "enum":
+          (!r.opt || r.repeat) && e.push(r.localName);
+          break;
+        case "message":
+          r.repeat && e.push(r.localName);
+          break;
+        case "map":
+          e.push(r.localName);
+          break
+      }
+    this.data = {
+      req: e,
+      known: t,
+      oneofs: Object.values(n)
+    }
+  }
+  is(e, t, n = !1) {
+    if (t < 0) return !0;
+    if (e == null || typeof e != "object") return !1;
+    this.prepare();
+    let r = Object.keys(e),
+      i = this.data;
+    if (r.length < i.req.length || i.req.some(f => !r.includes(f)) || !n && r.some(f => !i.known.includes(f))) return !1;
+    if (t < 1) return !0;
+    for (let f of i.oneofs) {
+      let s = e[f];
+      if (!$n(s)) return !1;
+      if (s.oneofKind === void 0) continue;
+      let o = this.fields.find(l => l.localName === s.oneofKind);
+      if (!o || !this.field(s[s.oneofKind], o, n, t)) return !1
+    }
+    for (let f of this.fields)
+      if (f.oneof === void 0 && !this.field(e[f.localName], f, n, t)) return !1;
+    return !0
+  }
+  field(e, t, n, r) {
+    let i = t.repeat;
+    switch (t.kind) {
+      case "scalar":
+        return e === void 0 ? t.opt : i ? this.scalars(e, t.T, r, t.L) : this.scalar(e, t.T, t.L);
+      case "enum":
+        return e === void 0 ? t.opt : i ? this.scalars(e, c.INT32, r) : this.scalar(e, c.INT32);
+      case "message":
+        return e === void 0 ? !0 : i ? this.messages(e, t.T(), n, r) : this.message(e, t.T(), n, r);
+      case "map":
+        if (typeof e != "object" || e === null) return !1;
+        if (r < 2) return !0;
+        if (!this.mapKeys(e, t.K, r)) return !1;
+        switch (t.V.kind) {
+          case "scalar":
+            return this.scalars(Object.values(e), t.V.T, r, t.V.L);
+          case "enum":
+            return this.scalars(Object.values(e), c.INT32, r);
+          case "message":
+            return this.messages(Object.values(e), t.V.T(), n, r)
+        }
+        break
+    }
+    return !0
+  }
+  message(e, t, n, r) {
+    return n ? t.isAssignable(e, r) : t.is(e, r)
+  }
+  messages(e, t, n, r) {
+    if (!Array.isArray(e)) return !1;
+    if (r < 2) return !0;
+    if (n) {
+      for (let i = 0; i < e.length && i < r; i++)
+        if (!t.isAssignable(e[i], r - 1)) return !1
+    } else
+      for (let i = 0; i < e.length && i < r; i++)
+        if (!t.is(e[i], r - 1)) return !1;
+    return !0
+  }
+  scalar(e, t, n) {
+    let r = typeof e;
+    switch (t) {
+      case c.UINT64:
+      case c.FIXED64:
+      case c.INT64:
+      case c.SFIXED64:
+      case c.SINT64:
+        switch (n) {
+          case I.BIGINT:
+            return r == "bigint";
+          case I.NUMBER:
+            return r == "number" && !isNaN(e);
+          default:
+            return r == "string"
+        }
+      case c.BOOL:
+        return r == "boolean";
+      case c.STRING:
+        return r == "string";
+      case c.BYTES:
+        return e instanceof Uint8Array;
+      case c.DOUBLE:
+      case c.FLOAT:
+        return r == "number" && !isNaN(e);
+      default:
+        return r == "number" && Number.isInteger(e)
+    }
+  }
+  scalars(e, t, n, r) {
+    if (!Array.isArray(e)) return !1;
+    if (n < 2) return !0;
+    if (Array.isArray(e)) {
+      for (let i = 0; i < e.length && i < n; i++)
+        if (!this.scalar(e[i], t, r)) return !1
+    }
+    return !0
+  }
+  mapKeys(e, t, n) {
+    let r = Object.keys(e);
+    switch (t) {
+      case c.INT32:
+      case c.FIXED32:
+      case c.SFIXED32:
+      case c.SINT32:
+      case c.UINT32:
+        return this.scalars(r.slice(0, n).map(i => parseInt(i)), t, n);
+      case c.BOOL:
+        return this.scalars(r.slice(0, n).map(i => i == "true" ? !0 : i == "false" ? !1 : i), t, n);
+      default:
+        return this.scalars(r, t, n, I.STRING)
+    }
+  }
+};
+
+function N(a, e) {
+  switch (e) {
+    case I.BIGINT:
+      return a.toBigInt();
+    case I.NUMBER:
+      return a.toNumber();
+    default:
+      return a.toString()
+  }
+}
+var ae = class {
+  constructor(e) {
+    this.info = e
+  }
+  prepare() {
+    var e;
+    if (this.fMap === void 0) {
+      this.fMap = {};
+      let t = (e = this.info.fields) !== null && e !== void 0 ? e : [];
+      for (let n of t) this.fMap[n.name] = n, this.fMap[n.jsonName] = n, this.fMap[n.localName] = n
+    }
+  }
+  assert(e, t, n) {
+    if (!e) {
+      let r = X(n);
+      throw (r == "number" || r == "boolean") && (r = n.toString()), new Error(`Cannot parse JSON ${r} for ${this.info.typeName}#${t}`)
+    }
+  }
+  read(e, t, n) {
+    this.prepare();
+    let r = [];
+    for (let [i, f] of Object.entries(e)) {
+      let s = this.fMap[i];
+      if (!s) {
+        if (!n.ignoreUnknownFields) throw new Error(`Found unknown field while reading ${this.info.typeName} from JSON format. JSON key: ${i}`);
+        continue
+      }
+      let o = s.localName,
+        l;
+      if (s.oneof) {
+        if (f === null && (s.kind !== "enum" || s.T()[0] !== "google.protobuf.NullValue")) continue;
+        if (r.includes(s.oneof)) throw new Error(`Multiple members of the oneof group "${s.oneof}" of ${this.info.typeName} are present in JSON.`);
+        r.push(s.oneof), l = t[s.oneof] = {
+          oneofKind: o
+        }
+      } else l = t;
+      if (s.kind == "map") {
+        if (f === null) continue;
+        this.assert(Nn(f), s.name, f);
+        let d = l[o];
+        for (let [g, b] of Object.entries(f)) {
+          this.assert(b !== null, s.name + " map value", null);
+          let x;
+          switch (s.V.kind) {
+            case "message":
+              x = s.V.T().internalJsonRead(b, n);
+              break;
+            case "enum":
+              if (x = this.enum(s.V.T(), b, s.name, n.ignoreUnknownFields), x === !1) continue;
+              break;
+            case "scalar":
+              x = this.scalar(b, s.V.T, s.V.L, s.name);
+              break
+          }
+          this.assert(x !== void 0, s.name + " map value", b);
+          let O = g;
+          s.K == c.BOOL && (O = O == "true" ? !0 : O == "false" ? !1 : O), O = this.scalar(O, s.K, I.STRING, s.name).toString(), d[O] = x
+        }
+      } else if (s.repeat) {
+        if (f === null) continue;
+        this.assert(Array.isArray(f), s.name, f);
+        let d = l[o];
+        for (let g of f) {
+          this.assert(g !== null, s.name, null);
+          let b;
+          switch (s.kind) {
+            case "message":
+              b = s.T().internalJsonRead(g, n);
+              break;
+            case "enum":
+              if (b = this.enum(s.T(), g, s.name, n.ignoreUnknownFields), b === !1) continue;
+              break;
+            case "scalar":
+              b = this.scalar(g, s.T, s.L, s.name);
+              break
+          }
+          this.assert(b !== void 0, s.name, f), d.push(b)
+        }
+      } else switch (s.kind) {
+        case "message":
+          if (f === null && s.T().typeName != "google.protobuf.Value") {
+            this.assert(s.oneof === void 0, s.name + " (oneof member)", null);
+            continue
+          }
+          l[o] = s.T().internalJsonRead(f, n, l[o]);
+          break;
+        case "enum":
+          if (f === null) continue;
+          let d = this.enum(s.T(), f, s.name, n.ignoreUnknownFields);
+          if (d === !1) continue;
+          l[o] = d;
+          break;
+        case "scalar":
+          if (f === null) continue;
+          l[o] = this.scalar(f, s.T, s.L, s.name);
+          break
+      }
+    }
+  }
+  enum(e, t, n, r) {
+    if (e[0] == "google.protobuf.NullValue" && h(t === null || t === "NULL_VALUE", `Unable to parse field ${this.info.typeName}#${n}, enum ${e[0]} only accepts null.`), t === null) return 0;
+    switch (typeof t) {
+      case "number":
+        return h(Number.isInteger(t), `Unable to parse field ${this.info.typeName}#${n}, enum can only be integral number, got ${t}.`), t;
+      case "string":
+        let i = t;
+        e[2] && t.substring(0, e[2].length) === e[2] && (i = t.substring(e[2].length));
+        let f = e[1][i];
+        return typeof f > "u" && r ? !1 : (h(typeof f == "number", `Unable to parse field ${this.info.typeName}#${n}, enum ${e[0]} has no value for "${t}".`), f)
+    }
+    h(!1, `Unable to parse field ${this.info.typeName}#${n}, cannot parse enum value from ${typeof t}".`)
+  }
+  scalar(e, t, n, r) {
+    let i;
+    try {
+      switch (t) {
+        case c.DOUBLE:
+        case c.FLOAT:
+          if (e === null) return 0;
+          if (e === "NaN") return Number.NaN;
+          if (e === "Infinity") return Number.POSITIVE_INFINITY;
+          if (e === "-Infinity") return Number.NEGATIVE_INFINITY;
+          if (e === "") {
+            i = "empty string";
+            break
+          }
+          if (typeof e == "string" && e.trim().length !== e.length) {
+            i = "extra whitespace";
+            break
+          }
+          if (typeof e != "string" && typeof e != "number") break;
+          let f = Number(e);
+          if (Number.isNaN(f)) {
+            i = "not a number";
+            break
+          }
+          if (!Number.isFinite(f)) {
+            i = "too large or small";
+            break
+          }
+          return t == c.FLOAT && V(f), f;
+        case c.INT32:
+        case c.FIXED32:
+        case c.SFIXED32:
+        case c.SINT32:
+        case c.UINT32:
+          if (e === null) return 0;
+          let s;
+          if (typeof e == "number" ? s = e : e === "" ? i = "empty string" : typeof e == "string" && (e.trim().length !== e.length ? i = "extra whitespace" : s = Number(e)), s === void 0) break;
+          return t == c.UINT32 ? W(s) : P(s), s;
+        case c.INT64:
+        case c.SFIXED64:
+        case c.SINT64:
+          if (e === null) return N(k.ZERO, n);
+          if (typeof e != "number" && typeof e != "string") break;
+          return N(k.from(e), n);
+        case c.FIXED64:
+        case c.UINT64:
+          if (e === null) return N(B.ZERO, n);
+          if (typeof e != "number" && typeof e != "string") break;
+          return N(B.from(e), n);
+        case c.BOOL:
+          if (e === null) return !1;
+          if (typeof e != "boolean") break;
+          return e;
+        case c.STRING:
+          if (e === null) return "";
+          if (typeof e != "string") {
+            i = "extra whitespace";
+            break
+          }
+          try {
+            encodeURIComponent(e)
+          } catch (o) {
+            o = "invalid UTF8";
+            break
+          }
+          return e;
+        case c.BYTES:
+          if (e === null || e === "") return new Uint8Array(0);
+          if (typeof e != "string") break;
+          return Tn(e)
+      }
+    } catch (f) {
+      i = f.message
+    }
+    this.assert(!1, r + (i ? " - " + i : ""), e)
+  }
+};
+var se = class {
+  constructor(e) {
+    var t;
+    this.fields = (t = e.fields) !== null && t !== void 0 ? t : []
+  }
+  write(e, t) {
+    let n = {},
+      r = e;
+    for (let i of this.fields) {
+      if (!i.oneof) {
+        let l = this.field(i, r[i.localName], t);
+        l !== void 0 && (n[t.useProtoFieldName ? i.name : i.jsonName] = l);
+        continue
+      }
+      let f = r[i.oneof];
+      if (f.oneofKind !== i.localName) continue;
+      let s = i.kind == "scalar" || i.kind == "enum" ? Object.assign(Object.assign({}, t), {
+          emitDefaultValues: !0
+        }) : t,
+        o = this.field(i, f[i.localName], s);
+      h(o !== void 0), n[t.useProtoFieldName ? i.name : i.jsonName] = o
+    }
+    return n
+  }
+  field(e, t, n) {
+    let r;
+    if (e.kind == "map") {
+      h(typeof t == "object" && t !== null);
+      let i = {};
+      switch (e.V.kind) {
+        case "scalar":
+          for (let [o, l] of Object.entries(t)) {
+            let d = this.scalar(e.V.T, l, e.name, !1, !0);
+            h(d !== void 0), i[o.toString()] = d
+          }
+          break;
+        case "message":
+          let f = e.V.T();
+          for (let [o, l] of Object.entries(t)) {
+            let d = this.message(f, l, e.name, n);
+            h(d !== void 0), i[o.toString()] = d
+          }
+          break;
+        case "enum":
+          let s = e.V.T();
+          for (let [o, l] of Object.entries(t)) {
+            h(l === void 0 || typeof l == "number");
+            let d = this.enum(s, l, e.name, !1, !0, n.enumAsInteger);
+            h(d !== void 0), i[o.toString()] = d
+          }
+          break
+      }(n.emitDefaultValues || Object.keys(i).length > 0) && (r = i)
+    } else if (e.repeat) {
+      h(Array.isArray(t));
+      let i = [];
+      switch (e.kind) {
+        case "scalar":
+          for (let o = 0; o < t.length; o++) {
+            let l = this.scalar(e.T, t[o], e.name, e.opt, !0);
+            h(l !== void 0), i.push(l)
+          }
+          break;
+        case "enum":
+          let f = e.T();
+          for (let o = 0; o < t.length; o++) {
+            h(t[o] === void 0 || typeof t[o] == "number");
+            let l = this.enum(f, t[o], e.name, e.opt, !0, n.enumAsInteger);
+            h(l !== void 0), i.push(l)
+          }
+          break;
+        case "message":
+          let s = e.T();
+          for (let o = 0; o < t.length; o++) {
+            let l = this.message(s, t[o], e.name, n);
+            h(l !== void 0), i.push(l)
+          }
+          break
+      }(n.emitDefaultValues || i.length > 0 || n.emitDefaultValues) && (r = i)
+    } else switch (e.kind) {
+      case "scalar":
+        r = this.scalar(e.T, t, e.name, e.opt, n.emitDefaultValues);
+        break;
+      case "enum":
+        r = this.enum(e.T(), t, e.name, e.opt, n.emitDefaultValues, n.enumAsInteger);
+        break;
+      case "message":
+        r = this.message(e.T(), t, e.name, n);
+        break
+    }
+    return r
+  }
+  enum(e, t, n, r, i, f) {
+    if (e[0] == "google.protobuf.NullValue") return !i && !r ? void 0 : null;
+    if (t === void 0) {
+      h(r);
+      return
+    }
+    if (!(t === 0 && !i && !r)) return h(typeof t == "number"), h(Number.isInteger(t)), f || !e[1].hasOwnProperty(t) ? t : e[2] ? e[2] + e[1][t] : e[1][t]
+  }
+  message(e, t, n, r) {
+    return t === void 0 ? r.emitDefaultValues ? null : void 0 : e.internalJsonWrite(t, r)
+  }
+  scalar(e, t, n, r, i) {
+    if (t === void 0) {
+      h(r);
+      return
+    }
+    let f = i || r;
+    switch (e) {
+      case c.INT32:
+      case c.SFIXED32:
+      case c.SINT32:
+        return t === 0 ? f ? 0 : void 0 : (P(t), t);
+      case c.FIXED32:
+      case c.UINT32:
+        return t === 0 ? f ? 0 : void 0 : (W(t), t);
+      case c.FLOAT:
+        V(t);
+      case c.DOUBLE:
+        return t === 0 ? f ? 0 : void 0 : (h(typeof t == "number"), Number.isNaN(t) ? "NaN" : t === Number.POSITIVE_INFINITY ? "Infinity" : t === Number.NEGATIVE_INFINITY ? "-Infinity" : t);
+      case c.STRING:
+        return t === "" ? f ? "" : void 0 : (h(typeof t == "string"), t);
+      case c.BOOL:
+        return t === !1 ? f ? !1 : void 0 : (h(typeof t == "boolean"), t);
+      case c.UINT64:
+      case c.FIXED64:
+        h(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+        let s = B.from(t);
+        return s.isZero() && !f ? void 0 : s.toString();
+      case c.INT64:
+      case c.SFIXED64:
+      case c.SINT64:
+        h(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+        let o = k.from(t);
+        return o.isZero() && !f ? void 0 : o.toString();
+      case c.BYTES:
+        return h(t instanceof Uint8Array), t.byteLength ? xn(t) : f ? "" : void 0
+    }
+  }
+};
+
+function j(a, e = I.STRING) {
+  switch (a) {
+    case c.BOOL:
+      return !1;
+    case c.UINT64:
+    case c.FIXED64:
+      return N(B.ZERO, e);
+    case c.INT64:
+    case c.SFIXED64:
+    case c.SINT64:
+      return N(k.ZERO, e);
+    case c.DOUBLE:
+    case c.FLOAT:
+      return 0;
+    case c.BYTES:
+      return new Uint8Array(0);
+    case c.STRING:
+      return "";
+    default:
+      return 0
+  }
+}
+var oe = class {
+  constructor(e) {
+    this.info = e
+  }
+  prepare() {
+    var e;
+    if (!this.fieldNoToField) {
+      let t = (e = this.info.fields) !== null && e !== void 0 ? e : [];
+      this.fieldNoToField = new Map(t.map(n => [n.no, n]))
+    }
+  }
+  read(e, t, n, r) {
+    this.prepare();
+    let i = r === void 0 ? e.len : e.pos + r;
+    for (; e.pos < i;) {
+      let [f, s] = e.tag(), o = this.fieldNoToField.get(f);
+      if (!o) {
+        let b = n.readUnknownField;
+        if (b == "throw") throw new Error(`Unknown field ${f} (wire type ${s}) for ${this.info.typeName}`);
+        let x = e.skip(s);
+        b !== !1 && (b === !0 ? u.onRead : b)(this.info.typeName, t, f, s, x);
+        continue
+      }
+      let l = t,
+        d = o.repeat,
+        g = o.localName;
+      switch (o.oneof && (l = l[o.oneof], l.oneofKind !== g && (l = t[o.oneof] = {
+          oneofKind: g
+        })), o.kind) {
+        case "scalar":
+        case "enum":
+          let b = o.kind == "enum" ? c.INT32 : o.T,
+            x = o.kind == "scalar" ? o.L : void 0;
+          if (d) {
+            let v = l[g];
+            if (s == p.LengthDelimited && b != c.STRING && b != c.BYTES) {
+              let me = e.uint32() + e.pos;
+              for (; e.pos < me;) v.push(this.scalar(e, b, x))
+            } else v.push(this.scalar(e, b, x))
+          } else l[g] = this.scalar(e, b, x);
+          break;
+        case "message":
+          if (d) {
+            let v = l[g],
+              me = o.T().internalBinaryRead(e, e.uint32(), n);
+            v.push(me)
+          } else l[g] = o.T().internalBinaryRead(e, e.uint32(), n, l[g]);
+          break;
+        case "map":
+          let [O, ci] = this.mapEntry(o, e, n);
+          l[g][O] = ci;
+          break
+      }
+    }
+  }
+  mapEntry(e, t, n) {
+    let r = t.uint32(),
+      i = t.pos + r,
+      f, s;
+    for (; t.pos < i;) {
+      let [o, l] = t.tag();
+      switch (o) {
+        case 1:
+          e.K == c.BOOL ? f = t.bool().toString() : f = this.scalar(t, e.K, I.STRING);
+          break;
+        case 2:
+          switch (e.V.kind) {
+            case "scalar":
+              s = this.scalar(t, e.V.T, e.V.L);
+              break;
+            case "enum":
+              s = t.int32();
+              break;
+            case "message":
+              s = e.V.T().internalBinaryRead(t, t.uint32(), n);
+              break
+          }
+          break;
+        default:
+          throw new Error(`Unknown field ${o} (wire type ${l}) in map entry for ${this.info.typeName}#${e.name}`)
+      }
+    }
+    if (f === void 0) {
+      let o = j(e.K);
+      f = e.K == c.BOOL ? o.toString() : o
+    }
+    if (s === void 0) switch (e.V.kind) {
+      case "scalar":
+        s = j(e.V.T, e.V.L);
+        break;
+      case "enum":
+        s = 0;
+        break;
+      case "message":
+        s = e.V.T().create();
+        break
+    }
+    return [f, s]
+  }
+  scalar(e, t, n) {
+    switch (t) {
+      case c.INT32:
+        return e.int32();
+      case c.STRING:
+        return e.string();
+      case c.BOOL:
+        return e.bool();
+      case c.DOUBLE:
+        return e.double();
+      case c.FLOAT:
+        return e.float();
+      case c.INT64:
+        return N(e.int64(), n);
+      case c.UINT64:
+        return N(e.uint64(), n);
+      case c.FIXED64:
+        return N(e.fixed64(), n);
+      case c.FIXED32:
+        return e.fixed32();
+      case c.BYTES:
+        return e.bytes();
+      case c.UINT32:
+        return e.uint32();
+      case c.SFIXED32:
+        return e.sfixed32();
+      case c.SFIXED64:
+        return N(e.sfixed64(), n);
+      case c.SINT32:
+        return e.sint32();
+      case c.SINT64:
+        return N(e.sint64(), n)
+    }
+  }
+};
+var le = class {
+  constructor(e) {
+    this.info = e
+  }
+  prepare() {
+    if (!this.fields) {
+      let e = this.info.fields ? this.info.fields.concat() : [];
+      this.fields = e.sort((t, n) => t.no - n.no)
+    }
+  }
+  write(e, t, n) {
+    this.prepare();
+    for (let i of this.fields) {
+      let f, s, o = i.repeat,
+        l = i.localName;
+      if (i.oneof) {
+        let d = e[i.oneof];
+        if (d.oneofKind !== l) continue;
+        f = d[l], s = !0
+      } else f = e[l], s = !1;
+      switch (i.kind) {
+        case "scalar":
+        case "enum":
+          let d = i.kind == "enum" ? c.INT32 : i.T;
+          if (o)
+            if (h(Array.isArray(f)), o == $.PACKED) this.packed(t, d, i.no, f);
+            else
+              for (let g of f) this.scalar(t, d, i.no, g, !0);
+          else f === void 0 ? h(i.opt) : this.scalar(t, d, i.no, f, s || i.opt);
+          break;
+        case "message":
+          if (o) {
+            h(Array.isArray(f));
+            for (let g of f) this.message(t, n, i.T(), i.no, g)
+          } else this.message(t, n, i.T(), i.no, f);
+          break;
+        case "map":
+          h(typeof f == "object" && f !== null);
+          for (let [g, b] of Object.entries(f)) this.mapEntry(t, n, i, g, b);
+          break
+      }
+    }
+    let r = n.writeUnknownFields;
+    r !== !1 && (r === !0 ? u.onWrite : r)(this.info.typeName, e, t)
+  }
+  mapEntry(e, t, n, r, i) {
+    e.tag(n.no, p.LengthDelimited), e.fork();
+    let f = r;
+    switch (n.K) {
+      case c.INT32:
+      case c.FIXED32:
+      case c.UINT32:
+      case c.SFIXED32:
+      case c.SINT32:
+        f = Number.parseInt(r);
+        break;
+      case c.BOOL:
+        h(r == "true" || r == "false"), f = r == "true";
+        break
+    }
+    switch (this.scalar(e, n.K, 1, f, !0), n.V.kind) {
+      case "scalar":
+        this.scalar(e, n.V.T, 2, i, !0);
+        break;
+      case "enum":
+        this.scalar(e, c.INT32, 2, i, !0);
+        break;
+      case "message":
+        this.message(e, t, n.V.T(), 2, i);
+        break
+    }
+    e.join()
+  }
+  message(e, t, n, r, i) {
+    i !== void 0 && (n.internalBinaryWrite(i, e.tag(r, p.LengthDelimited).fork(), t), e.join())
+  }
+  scalar(e, t, n, r, i) {
+    let [f, s, o] = this.scalarInfo(t, r);
+    (!o || i) && (e.tag(n, f), e[s](r))
+  }
+  packed(e, t, n, r) {
+    if (!r.length) return;
+    h(t !== c.BYTES && t !== c.STRING), e.tag(n, p.LengthDelimited), e.fork();
+    let [, i] = this.scalarInfo(t);
+    for (let f = 0; f < r.length; f++) e[i](r[f]);
+    e.join()
+  }
+  scalarInfo(e, t) {
+    let n = p.Varint,
+      r, i = t === void 0,
+      f = t === 0;
+    switch (e) {
+      case c.INT32:
+        r = "int32";
+        break;
+      case c.STRING:
+        f = i || !t.length, n = p.LengthDelimited, r = "string";
+        break;
+      case c.BOOL:
+        f = t === !1, r = "bool";
+        break;
+      case c.UINT32:
+        r = "uint32";
+        break;
+      case c.DOUBLE:
+        n = p.Bit64, r = "double";
+        break;
+      case c.FLOAT:
+        n = p.Bit32, r = "float";
+        break;
+      case c.INT64:
+        f = i || k.from(t).isZero(), r = "int64";
+        break;
+      case c.UINT64:
+        f = i || B.from(t).isZero(), r = "uint64";
+        break;
+      case c.FIXED64:
+        f = i || B.from(t).isZero(), n = p.Bit64, r = "fixed64";
+        break;
+      case c.BYTES:
+        f = i || !t.byteLength, n = p.LengthDelimited, r = "bytes";
+        break;
+      case c.FIXED32:
+        n = p.Bit32, r = "fixed32";
+        break;
+      case c.SFIXED32:
+        n = p.Bit32, r = "sfixed32";
+        break;
+      case c.SFIXED64:
+        f = i || k.from(t).isZero(), n = p.Bit64, r = "sfixed64";
+        break;
+      case c.SINT32:
+        r = "sint32";
+        break;
+      case c.SINT64:
+        f = i || k.from(t).isZero(), r = "sint64";
+        break
+    }
+    return [n, r, i || f]
+  }
+};
+
+function jn(a) {
+  let e = a.messagePrototype ? Object.create(a.messagePrototype) : Object.defineProperty({}, ie, {
+    value: a
+  });
+  for (let t of a.fields) {
+    let n = t.localName;
+    if (!t.opt)
+      if (t.oneof) e[t.oneof] = {
+        oneofKind: void 0
+      };
+      else if (t.repeat) e[n] = [];
+    else switch (t.kind) {
+      case "scalar":
+        e[n] = j(t.T, t.L);
+        break;
+      case "enum":
+        e[n] = 0;
+        break;
+      case "map":
+        e[n] = {};
+        break
+    }
+  }
+  return e
+}
+
+function y(a, e, t) {
+  let n, r = t,
+    i;
+  for (let f of a.fields) {
+    let s = f.localName;
+    if (f.oneof) {
+      let o = r[f.oneof];
+      if (o?.oneofKind == null) continue;
+      if (n = o[s], i = e[f.oneof], i.oneofKind = o.oneofKind, n == null) {
+        delete i[s];
+        continue
+      }
+    } else if (n = r[s], i = e, n == null) continue;
+    switch (f.repeat && (i[s].length = n.length), f.kind) {
+      case "scalar":
+      case "enum":
+        if (f.repeat)
+          for (let l = 0; l < n.length; l++) i[s][l] = n[l];
+        else i[s] = n;
+        break;
+      case "message":
+        let o = f.T();
+        if (f.repeat)
+          for (let l = 0; l < n.length; l++) i[s][l] = o.create(n[l]);
+        else i[s] === void 0 ? i[s] = o.create(n) : o.mergePartial(i[s], n);
+        break;
+      case "map":
+        switch (f.V.kind) {
+          case "scalar":
+          case "enum":
+            Object.assign(i[s], n);
+            break;
+          case "message":
+            let l = f.V.T();
+            for (let d of Object.keys(n)) i[s][d] = l.create(n[d]);
+            break
+        }
+        break
+    }
+  }
+}
+
+function qn(a, e, t) {
+  if (e === t) return !0;
+  if (!e || !t) return !1;
+  for (let n of a.fields) {
+    let r = n.localName,
+      i = n.oneof ? e[n.oneof][r] : e[r],
+      f = n.oneof ? t[n.oneof][r] : t[r];
+    switch (n.kind) {
+      case "enum":
+      case "scalar":
+        let s = n.kind == "enum" ? c.INT32 : n.T;
+        if (!(n.repeat ? vn(s, i, f) : Kn(s, i, f))) return !1;
+        break;
+      case "map":
+        if (!(n.V.kind == "message" ? _n(n.V.T(), fe(i), fe(f)) : vn(n.V.kind == "enum" ? c.INT32 : n.V.T, fe(i), fe(f)))) return !1;
+        break;
+      case "message":
+        let o = n.T();
+        if (!(n.repeat ? _n(o, i, f) : o.equals(i, f))) return !1;
+        break
+    }
+  }
+  return !0
+}
+var fe = Object.values;
+
+function Kn(a, e, t) {
+  if (e === t) return !0;
+  if (a !== c.BYTES) return !1;
+  let n = e,
+    r = t;
+  if (n.length !== r.length) return !1;
+  for (let i = 0; i < n.length; i++)
+    if (n[i] != r[i]) return !1;
+  return !0
+}
+
+function vn(a, e, t) {
+  if (e.length !== t.length) return !1;
+  for (let n = 0; n < e.length; n++)
+    if (!Kn(a, e[n], t[n])) return !1;
+  return !0
+}
+
+function _n(a, e, t) {
+  if (e.length !== t.length) return !1;
+  for (let n = 0; n < e.length; n++)
+    if (!a.equals(e[n], t[n])) return !1;
+  return !0
+}
+var Gn = Object.getOwnPropertyDescriptors(Object.getPrototypeOf({})),
+  Ii = Gn[ie] = {},
+  m = class {
+    constructor(e, t, n) {
+      this.defaultCheckDepth = 16, this.typeName = e, this.fields = t.map(Mn), this.options = n ?? {}, Ii.value = this, this.messagePrototype = Object.create(null, Gn), this.refTypeCheck = new re(this), this.refJsonReader = new ae(this), this.refJsonWriter = new se(this), this.refBinReader = new oe(this), this.refBinWriter = new le(this)
+    }
+    create(e) {
+      let t = jn(this);
+      return e !== void 0 && y(this, t, e), t
+    }
+    clone(e) {
+      let t = this.create();
+      return y(this, t, e), t
+    }
+    equals(e, t) {
+      return qn(this, e, t)
+    }
+    is(e, t = this.defaultCheckDepth) {
+      return this.refTypeCheck.is(e, t, !1)
+    }
+    isAssignable(e, t = this.defaultCheckDepth) {
+      return this.refTypeCheck.is(e, t, !0)
+    }
+    mergePartial(e, t) {
+      y(this, e, t)
+    }
+    fromBinary(e, t) {
+      let n = Cn(t);
+      return this.internalBinaryRead(n.readerFactory(e), e.byteLength, n)
+    }
+    fromJson(e, t) {
+      return this.internalJsonRead(e, Dn(t))
+    }
+    fromJsonString(e, t) {
+      let n = JSON.parse(e);
+      return this.fromJson(n, t)
+    }
+    toJson(e, t) {
+      return this.internalJsonWrite(e, Ln(t))
+    }
+    toJsonString(e, t) {
+      var n;
+      let r = this.toJson(e, t);
+      return JSON.stringify(r, null, (n = t?.prettySpaces) !== null && n !== void 0 ? n : 0)
+    }
+    toBinary(e, t) {
+      let n = An(t);
+      return this.internalBinaryWrite(e, n.writerFactory(), n).finish()
+    }
+    internalJsonRead(e, t, n) {
+      if (e !== null && typeof e == "object" && !Array.isArray(e)) {
+        let r = n ?? this.create();
+        return this.refJsonReader.read(e, r, t), r
+      }
+      throw new Error(`Unable to parse message ${this.typeName} from JSON ${X(e)}.`)
+    }
+    internalJsonWrite(e, t) {
+      return this.refJsonWriter.write(e, t)
+    }
+    internalBinaryWrite(e, t, n) {
+      return this.refBinWriter.write(e, t, n), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create();
+      return this.refBinReader.read(e, i, n, t), i
+    }
+  };
+var Ce = (n => (n[n.DYN_NONE = 0] = "DYN_NONE", n[n.AD = 15] = "AD", n[n.LIVE_RCMD = 18] = "LIVE_RCMD", n))(Ce || {}),
+  Oe = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.DynAllReply", [{
+        no: 1,
+        name: "dynamic_list",
+        kind: "message",
+        T: () => Ne
+      }, {
+        no: 2,
+        name: "up_list",
+        kind: "message",
+        T: () => xe
+      }, {
+        no: 3,
+        name: "topic_list",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.dynamicList = Ne.internalBinaryRead(e, e.uint32(), n, i.dynamicList);
+            break;
+          case 2:
+            i.upList = xe.internalBinaryRead(e, e.uint32(), n, i.upList);
+            break;
+          case 3:
+            i.topicList = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.dynamicList && Ne.internalBinaryWrite(e.dynamicList, t.tag(1, p.LengthDelimited).fork(), n).join(), e.upList && xe.internalBinaryWrite(e.upList, t.tag(2, p.LengthDelimited).fork(), n).join(), e.topicList !== void 0 && t.tag(3, p.LengthDelimited).bytes(e.topicList);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Ee = new Oe,
+  Ue = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.DynamicList", [{
+        no: 1,
+        name: "list",
+        kind: "message",
+        repeat: 2,
+        T: () => Te
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.list = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.list.push(Te.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.list.length; i++) Te.internalBinaryWrite(e.list[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Ne = new Ue,
+  Pe = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.DynamicItem", [{
+        no: 1,
+        name: "card_type",
+        kind: "enum",
+        T: () => ["bilibili.app.dynamic.v2.DynamicType", Ce]
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.cardType = 0, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.cardType = e.int32();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cardType !== 0 && t.tag(1, p.Varint).int32(e.cardType);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Te = new Pe,
+  We = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.CardVideoUpList", [{
+        no: 2,
+        name: "list",
+        kind: "message",
+        repeat: 2,
+        T: () => C
+      }, {
+        no: 4,
+        name: "show_live_num",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 10,
+        name: "list_second",
+        kind: "message",
+        repeat: 2,
+        T: () => C
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.list = [], t.showLiveNum = 0, t.listSecond = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 2:
+            i.list.push(C.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 4:
+            i.showLiveNum = e.int32();
+            break;
+          case 10:
+            i.listSecond.push(C.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.list.length; i++) C.internalBinaryWrite(e.list[i], t.tag(2, p.LengthDelimited).fork(), n).join();
+      e.showLiveNum !== 0 && t.tag(4, p.Varint).int32(e.showLiveNum);
+      for (let i = 0; i < e.listSecond.length; i++) C.internalBinaryWrite(e.listSecond[i], t.tag(10, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  xe = new We,
+  Ve = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.UpListItem", [{
+        no: 11,
+        name: "separator",
+        kind: "scalar",
+        T: 8
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.separator = !1, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 11:
+            i.separator = e.bool();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.separator !== !1 && t.tag(11, p.Varint).bool(e.separator);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  C = new Ve;
+var Se = class extends m {
+    constructor() {
+      super("bilibili.playershared.PlayArcConf", [{
+        no: 1,
+        name: "arc_confs",
+        kind: "map",
+        K: 5,
+        V: {
+          kind: "message",
+          T: () => pe
+        }
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.arcConfs = {}, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            this.binaryReadMap1(i.arcConfs, e, n);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    binaryReadMap1(e, t, n) {
+      let r = t.uint32(),
+        i = t.pos + r,
+        f, s;
+      for (; t.pos < i;) {
+        let [o, l] = t.tag();
+        switch (o) {
+          case 1:
+            f = t.int32();
+            break;
+          case 2:
+            s = pe.internalBinaryRead(t, t.uint32(), n);
+            break;
+          default:
+            throw new globalThis.Error("unknown map entry field for bilibili.playershared.PlayArcConf.arc_confs")
+        }
+      }
+      e[f ?? 0] = s ?? pe.create()
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i of globalThis.Object.keys(e.arcConfs)) t.tag(1, p.LengthDelimited).fork().tag(1, p.Varint).int32(parseInt(i)), t.tag(2, p.LengthDelimited).fork(), pe.internalBinaryWrite(e.arcConfs[i], t, n), t.join().join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  de = new Se,
+  Fe = class extends m {
+    constructor() {
+      super("bilibili.playershared.ArcConf", [{
+        no: 1,
+        name: "is_support",
+        kind: "scalar",
+        T: 8
+      }, {
+        no: 2,
+        name: "disabled",
+        kind: "scalar",
+        T: 8
+      }, {
+        no: 3,
+        name: "extra_content",
+        kind: "message",
+        T: () => Ae
+      }, {
+        no: 4,
+        name: "unsupport_scene",
+        kind: "scalar",
+        repeat: 1,
+        T: 5
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.isSupport = !1, t.disabled = !1, t.unsupportScene = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.isSupport = e.bool();
+            break;
+          case 2:
+            i.disabled = e.bool();
+            break;
+          case 3:
+            i.extraContent = Ae.internalBinaryRead(e, e.uint32(), n, i.extraContent);
+            break;
+          case 4:
+            if (o === p.LengthDelimited)
+              for (let g = e.int32() + e.pos; e.pos < g;) i.unsupportScene.push(e.int32());
+            else i.unsupportScene.push(e.int32());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      if (e.isSupport !== !1 && t.tag(1, p.Varint).bool(e.isSupport), e.disabled !== !1 && t.tag(2, p.Varint).bool(e.disabled), e.extraContent && Ae.internalBinaryWrite(e.extraContent, t.tag(3, p.LengthDelimited).fork(), n).join(), e.unsupportScene.length) {
+        t.tag(4, p.LengthDelimited).fork();
+        for (let i = 0; i < e.unsupportScene.length; i++) t.int32(e.unsupportScene[i]);
+        t.join()
+      }
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  pe = new Fe,
+  De = class extends m {
+    constructor() {
+      super("bilibili.playershared.ExtraContent", [{
+        no: 1,
+        name: "disable_reason",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 2,
+        name: "disable_code",
+        kind: "scalar",
+        T: 3
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.disableReason = "", t.disableCode = "0", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.disableReason = e.string();
+            break;
+          case 2:
+            i.disableCode = e.int64().toString();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.disableReason !== "" && t.tag(1, p.LengthDelimited).string(e.disableReason), e.disableCode !== "0" && t.tag(2, p.Varint).int64(e.disableCode);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Ae = new De;
+var Le = class extends m {
+    constructor() {
+      super("bilibili.playershared.ViewInfo", [{
+        no: 2,
+        name: "prompt_bar",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 2:
+            i.promptBar = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.promptBar !== void 0 && t.tag(2, p.LengthDelimited).bytes(e.promptBar);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ue = new Le;
+var Me = class extends m {
+    constructor() {
+      super("bilibili.app.playerunite.v1.PlayViewUniteReply", [{
+        no: 2,
+        name: "play_arc_conf",
+        kind: "message",
+        T: () => de
+      }, {
+        no: 9,
+        name: "view_info",
+        kind: "message",
+        T: () => ue
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 2:
+            i.playArcConf = de.internalBinaryRead(e, e.uint32(), n, i.playArcConf);
+            break;
+          case 9:
+            i.viewInfo = ue.internalBinaryRead(e, e.uint32(), n, i.viewInfo);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.playArcConf && de.internalBinaryWrite(e.playArcConf, t.tag(2, p.LengthDelimited).fork(), n).join(), e.viewInfo && ue.internalBinaryWrite(e.viewInfo, t.tag(9, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  $e = new Me;
+var _e = class extends m {
+    constructor() {
+      super("bilibili.app.playurl.v1.PlayViewReply", [{
+        no: 5,
+        name: "play_arc",
+        kind: "message",
+        T: () => je
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 5:
+            i.playArc = je.internalBinaryRead(e, e.uint32(), n, i.playArc);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.playArc && je.internalBinaryWrite(e.playArc, t.tag(5, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  He = new _e,
+  qe = class extends m {
+    constructor() {
+      super("bilibili.app.playurl.v1.PlayArcConf", [{
+        no: 1,
+        name: "background_play_conf",
+        kind: "message",
+        T: () => E
+      }, {
+        no: 3,
+        name: "cast_conf",
+        kind: "message",
+        T: () => E
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.backgroundPlayConf = E.internalBinaryRead(e, e.uint32(), n, i.backgroundPlayConf);
+            break;
+          case 3:
+            i.castConf = E.internalBinaryRead(e, e.uint32(), n, i.castConf);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.backgroundPlayConf && E.internalBinaryWrite(e.backgroundPlayConf, t.tag(1, p.LengthDelimited).fork(), n).join(), e.castConf && E.internalBinaryWrite(e.castConf, t.tag(3, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  je = new qe,
+  Ke = class extends m {
+    constructor() {
+      super("bilibili.app.playurl.v1.ArcConf", [{
+        no: 1,
+        name: "is_support",
+        kind: "scalar",
+        T: 8
+      }, {
+        no: 2,
+        name: "disabled",
+        kind: "scalar",
+        T: 8
+      }, {
+        no: 3,
+        name: "extra_content",
+        kind: "message",
+        T: () => ve
+      }, {
+        no: 4,
+        name: "unsupport_scene",
+        kind: "scalar",
+        repeat: 1,
+        T: 3
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.isSupport = !1, t.disabled = !1, t.unsupportScene = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.isSupport = e.bool();
+            break;
+          case 2:
+            i.disabled = e.bool();
+            break;
+          case 3:
+            i.extraContent = ve.internalBinaryRead(e, e.uint32(), n, i.extraContent);
+            break;
+          case 4:
+            if (o === p.LengthDelimited)
+              for (let g = e.int32() + e.pos; e.pos < g;) i.unsupportScene.push(e.int64().toString());
+            else i.unsupportScene.push(e.int64().toString());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      if (e.isSupport !== !1 && t.tag(1, p.Varint).bool(e.isSupport), e.disabled !== !1 && t.tag(2, p.Varint).bool(e.disabled), e.extraContent && ve.internalBinaryWrite(e.extraContent, t.tag(3, p.LengthDelimited).fork(), n).join(), e.unsupportScene.length) {
+        t.tag(4, p.LengthDelimited).fork();
+        for (let i = 0; i < e.unsupportScene.length; i++) t.int64(e.unsupportScene[i]);
+        t.join()
+      }
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  E = new Ke,
+  Ge = class extends m {
+    constructor() {
+      super("bilibili.app.playurl.v1.ExtraContent", [{
+        no: 1,
+        name: "disabled_reason",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 2,
+        name: "disabled_code",
+        kind: "scalar",
+        T: 3
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.disabledReason = "", t.disabledCode = "0", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.disabledReason = e.string();
+            break;
+          case 2:
+            i.disabledCode = e.int64().toString();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.disabledReason !== "" && t.tag(1, p.LengthDelimited).string(e.disabledReason), e.disabledCode !== "0" && t.tag(2, p.Varint).int64(e.disabledCode);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ve = new Ge;
+var Ye = class extends m {
+    constructor() {
+      super("bilibili.app.card.v1.Card", [{
+        no: 1,
+        name: "small_cover_v5",
+        kind: "message",
+        oneof: "item",
+        T: () => Je
+      }, {
+        no: 10,
+        name: "rcmd_one_item",
+        kind: "scalar",
+        oneof: "item",
+        T: 12
+      }, {
+        no: 11,
+        name: "small_cover_v5_ad",
+        kind: "scalar",
+        oneof: "item",
+        T: 12
+      }, {
+        no: 12,
+        name: "topic_list",
+        kind: "scalar",
+        oneof: "item",
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.item = {
+        oneofKind: void 0
+      }, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.item = {
+              oneofKind: "smallCoverV5",
+              smallCoverV5: Je.internalBinaryRead(e, e.uint32(), n, i.item.smallCoverV5)
+            };
+            break;
+          case 10:
+            i.item = {
+              oneofKind: "rcmdOneItem",
+              rcmdOneItem: e.bytes()
+            };
+            break;
+          case 11:
+            i.item = {
+              oneofKind: "smallCoverV5Ad",
+              smallCoverV5Ad: e.bytes()
+            };
+            break;
+          case 12:
+            i.item = {
+              oneofKind: "topicList",
+              topicList: e.bytes()
+            };
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.item.oneofKind === "smallCoverV5" && Je.internalBinaryWrite(e.item.smallCoverV5, t.tag(1, p.LengthDelimited).fork(), n).join(), e.item.oneofKind === "rcmdOneItem" && t.tag(10, p.LengthDelimited).bytes(e.item.rcmdOneItem), e.item.oneofKind === "smallCoverV5Ad" && t.tag(11, p.LengthDelimited).bytes(e.item.smallCoverV5Ad), e.item.oneofKind === "topicList" && t.tag(12, p.LengthDelimited).bytes(e.item.topicList);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ce = new Ye,
+  Ze = class extends m {
+    constructor() {
+      super("bilibili.app.card.v1.SmallCoverV5", [{
+        no: 1,
+        name: "base",
+        kind: "message",
+        T: () => Xe
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.base = Xe.internalBinaryRead(e, e.uint32(), n, i.base);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.base && Xe.internalBinaryWrite(e.base, t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Je = new Ze,
+  ze = class extends m {
+    constructor() {
+      super("bilibili.app.card.v1.Base", [{
+        no: 12,
+        name: "ad_info",
+        kind: "scalar",
+        T: 12
+      }, {
+        no: 14,
+        name: "from_type",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.adInfo = new Uint8Array(0), t.fromType = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 12:
+            i.adInfo = e.bytes();
+            break;
+          case 14:
+            i.fromType = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.adInfo.length && t.tag(12, p.LengthDelimited).bytes(e.adInfo), e.fromType !== "" && t.tag(14, p.LengthDelimited).string(e.fromType);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Xe = new ze;
+var Qe = class extends m {
+    constructor() {
+      super("bilibili.app.show.popular.v1.PopularReply", [{
+        no: 1,
+        name: "items",
+        kind: "message",
+        repeat: 2,
+        T: () => ce
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.items = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.items.push(ce.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.items.length; i++) ce.internalBinaryWrite(e.items[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  et = new Qe;
+var it = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.ViewReply", [{
+        no: 4,
+        name: "req_user",
+        kind: "message",
+        T: () => tt
+      }, {
+        no: 10,
+        name: "relates",
+        kind: "message",
+        repeat: 2,
+        T: () => A
+      }, {
+        no: 23,
+        name: "label",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 30,
+        name: "cms",
+        kind: "scalar",
+        repeat: 2,
+        T: 12
+      }, {
+        no: 31,
+        name: "cm_config",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 41,
+        name: "cm_ipad",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 50,
+        name: "special_cell_new",
+        kind: "scalar",
+        repeat: 2,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.relates = [], t.cms = [], t.specialCellNew = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 4:
+            i.reqUser = tt.internalBinaryRead(e, e.uint32(), n, i.reqUser);
+            break;
+          case 10:
+            i.relates.push(A.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 23:
+            i.label = e.bytes();
+            break;
+          case 30:
+            i.cms.push(e.bytes());
+            break;
+          case 31:
+            i.cmConfig = e.bytes();
+            break;
+          case 41:
+            i.cmIpad = e.bytes();
+            break;
+          case 50:
+            i.specialCellNew.push(e.bytes());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.reqUser && tt.internalBinaryWrite(e.reqUser, t.tag(4, p.LengthDelimited).fork(), n).join();
+      for (let i = 0; i < e.relates.length; i++) A.internalBinaryWrite(e.relates[i], t.tag(10, p.LengthDelimited).fork(), n).join();
+      e.label !== void 0 && t.tag(23, p.LengthDelimited).bytes(e.label);
+      for (let i = 0; i < e.cms.length; i++) t.tag(30, p.LengthDelimited).bytes(e.cms[i]);
+      e.cmConfig !== void 0 && t.tag(31, p.LengthDelimited).bytes(e.cmConfig), e.cmIpad !== void 0 && t.tag(41, p.LengthDelimited).bytes(e.cmIpad);
+      for (let i = 0; i < e.specialCellNew.length; i++) t.tag(50, p.LengthDelimited).bytes(e.specialCellNew[i]);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ft = new it,
+  rt = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.ReqUser", [{
+        no: 9,
+        name: "elec_plus_btn",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 9:
+            i.elecPlusBtn = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.elecPlusBtn !== void 0 && t.tag(9, p.LengthDelimited).bytes(e.elecPlusBtn);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  tt = new rt,
+  at = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.Relate", [{
+        no: 28,
+        name: "cm",
+        kind: "scalar",
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.cm = new Uint8Array(0), e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 28:
+            i.cm = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cm.length && t.tag(28, p.LengthDelimited).bytes(e.cm);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  A = new at,
+  st = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.ViewProgressReply", [{
+        no: 1,
+        name: "video_guide",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 2,
+        name: "chronos",
+        kind: "message",
+        T: () => nt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.videoGuide = e.bytes();
+            break;
+          case 2:
+            i.chronos = nt.internalBinaryRead(e, e.uint32(), n, i.chronos);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.videoGuide !== void 0 && t.tag(1, p.LengthDelimited).bytes(e.videoGuide), e.chronos && nt.internalBinaryWrite(e.chronos, t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  pt = new st,
+  ot = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.Chronos", [{
+        no: 1,
+        name: "md5",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 2,
+        name: "file",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 3,
+        name: "sign",
+        kind: "scalar",
+        opt: !0,
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.md5 = "", t.file = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.md5 = e.string();
+            break;
+          case 2:
+            i.file = e.string();
+            break;
+          case 3:
+            i.sign = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.md5 !== "" && t.tag(1, p.LengthDelimited).string(e.md5), e.file !== "" && t.tag(2, p.LengthDelimited).string(e.file), e.sign !== void 0 && t.tag(3, p.LengthDelimited).string(e.sign);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  nt = new ot;
+var lt = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.RelatesFeedReply", [{
+        no: 1,
+        name: "list",
+        kind: "message",
+        repeat: 2,
+        T: () => A
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.list = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.list.push(A.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.list.length; i++) A.internalBinaryWrite(e.list[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  dt = new lt;
+var Hn = (t => (t[t.TAB_NONE = 0] = "TAB_NONE", t[t.TAB_INTRODUCTION = 1] = "TAB_INTRODUCTION", t))(Hn || {}),
+  Ft = (o => (o[o.UNKNOWN = 0] = "UNKNOWN", o[o.UGC_HEADLINE = 3] = "UGC_HEADLINE", o[o.ACTIVITY = 18] = "ACTIVITY", o[o.RELATED_RECOMMEND = 28] = "RELATED_RECOMMEND", o[o.PAY_BAR = 29] = "PAY_BAR", o[o.SPECIALTAG = 37] = "SPECIALTAG", o[o.MERCHANDISE = 55] = "MERCHANDISE", o[o.VIDEO_MENTIONS = 63] = "VIDEO_MENTIONS", o))(Ft || {}),
+  Dt = (s => (s[s.CARD_TYPE_UNKNOWN = 0] = "CARD_TYPE_UNKNOWN", s[s.AV = 1] = "AV", s[s.GAME = 4] = "GAME", s[s.CM_TYPE = 5] = "CM_TYPE", s[s.LIVE = 6] = "LIVE", s[s.AI_RECOMMEND = 7] = "AI_RECOMMEND", s[s.COURSE = 11] = "COURSE", s))(Dt || {}),
+  Bt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ViewReply", [{
+        no: 3,
+        name: "req_user",
+        kind: "message",
+        T: () => ut
+      }, {
+        no: 5,
+        name: "tab",
+        kind: "message",
+        T: () => ct
+      }, {
+        no: 7,
+        name: "cm",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 3:
+            i.reqUser = ut.internalBinaryRead(e, e.uint32(), n, i.reqUser);
+            break;
+          case 5:
+            i.tab = ct.internalBinaryRead(e, e.uint32(), n, i.tab);
+            break;
+          case 7:
+            i.cm = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.reqUser && ut.internalBinaryWrite(e.reqUser, t.tag(3, p.LengthDelimited).fork(), n).join(), e.tab && ct.internalBinaryWrite(e.tab, t.tag(5, p.LengthDelimited).fork(), n).join(), e.cm !== void 0 && t.tag(7, p.LengthDelimited).bytes(e.cm);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Lt = new Bt,
+  Rt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ReqUser", [{
+        no: 7,
+        name: "elec_plus_btn",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 7:
+            i.elecPlusBtn = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.elecPlusBtn !== void 0 && t.tag(7, p.LengthDelimited).bytes(e.elecPlusBtn);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ut = new Rt,
+  It = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Tab", [{
+        no: 1,
+        name: "tab_module",
+        kind: "message",
+        repeat: 2,
+        T: () => yt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.tabModule = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.tabModule.push(yt.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.tabModule.length; i++) yt.internalBinaryWrite(e.tabModule[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ct = new It,
+  Nt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.TabModule", [{
+        no: 1,
+        name: "tab_type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.TabType", Hn]
+      }, {
+        no: 2,
+        name: "introduction",
+        kind: "message",
+        oneof: "tab",
+        T: () => mt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.tabType = 0, t.tab = {
+        oneofKind: void 0
+      }, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.tabType = e.int32();
+            break;
+          case 2:
+            i.tab = {
+              oneofKind: "introduction",
+              introduction: mt.internalBinaryRead(e, e.uint32(), n, i.tab.introduction)
+            };
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.tabType !== 0 && t.tag(1, p.Varint).int32(e.tabType), e.tab.oneofKind === "introduction" && mt.internalBinaryWrite(e.tab.introduction, t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  yt = new Nt,
+  Tt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.IntroductionTab", [{
+        no: 2,
+        name: "modules",
+        kind: "message",
+        repeat: 2,
+        T: () => S
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.modules = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 2:
+            i.modules.push(S.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.modules.length; i++) S.internalBinaryWrite(e.modules[i], t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  mt = new Tt,
+  xt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Module", [{
+        no: 1,
+        name: "type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.ModuleType", Ft]
+      }, {
+        no: 5,
+        name: "head_line",
+        kind: "message",
+        oneof: "data",
+        T: () => ht
+      }, {
+        no: 22,
+        name: "relates",
+        kind: "message",
+        oneof: "data",
+        T: () => bt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.type = 0, t.data = {
+        oneofKind: void 0
+      }, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.type = e.int32();
+            break;
+          case 5:
+            i.data = {
+              oneofKind: "headLine",
+              headLine: ht.internalBinaryRead(e, e.uint32(), n, i.data.headLine)
+            };
+            break;
+          case 22:
+            i.data = {
+              oneofKind: "relates",
+              relates: bt.internalBinaryRead(e, e.uint32(), n, i.data.relates)
+            };
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, p.Varint).int32(e.type), e.data.oneofKind === "headLine" && ht.internalBinaryWrite(e.data.headLine, t.tag(5, p.LengthDelimited).fork(), n).join(), e.data.oneofKind === "relates" && bt.internalBinaryWrite(e.data.relates, t.tag(22, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  S = new xt,
+  Ot = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Headline", [{
+        no: 1,
+        name: "label",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.label = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.label !== void 0 && t.tag(1, p.LengthDelimited).bytes(e.label);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ht = new Ot,
+  Ut = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Relates", [{
+        no: 1,
+        name: "cards",
+        kind: "message",
+        repeat: 2,
+        T: () => F
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.cards = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.cards.push(F.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.cards.length; i++) F.internalBinaryWrite(e.cards[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  bt = new Ut,
+  Pt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.RelateCard", [{
+        no: 1,
+        name: "relate_card_type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.RelateCardType", Dt]
+      }, {
+        no: 11,
+        name: "cm_stock",
+        kind: "scalar",
+        T: 12
+      }, {
+        no: 12,
+        name: "basic_info",
+        kind: "message",
+        T: () => gt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.relateCardType = 0, t.cmStock = new Uint8Array(0), e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.relateCardType = e.int32();
+            break;
+          case 11:
+            i.cmStock = e.bytes();
+            break;
+          case 12:
+            i.basicInfo = gt.internalBinaryRead(e, e.uint32(), n, i.basicInfo);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.relateCardType !== 0 && t.tag(1, p.Varint).int32(e.relateCardType), e.cmStock.length && t.tag(11, p.LengthDelimited).bytes(e.cmStock), e.basicInfo && gt.internalBinaryWrite(e.basicInfo, t.tag(12, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  F = new Pt,
+  Wt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.CardBasicInfo", [{
+        no: 6,
+        name: "unique_id",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.uniqueId = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 6:
+            i.uniqueId = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.uniqueId !== "" && t.tag(6, p.LengthDelimited).string(e.uniqueId);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  gt = new Wt,
+  Vt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ViewProgressReply", [{
+        no: 2,
+        name: "chronos",
+        kind: "message",
+        T: () => wt
+      }, {
+        no: 4,
+        name: "dm",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 2:
+            i.chronos = wt.internalBinaryRead(e, e.uint32(), n, i.chronos);
+            break;
+          case 4:
+            i.dm = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.chronos && wt.internalBinaryWrite(e.chronos, t.tag(2, p.LengthDelimited).fork(), n).join(), e.dm !== void 0 && t.tag(4, p.LengthDelimited).bytes(e.dm);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Mt = new Vt,
+  Ct = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Chronos", [{
+        no: 1,
+        name: "md5",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 2,
+        name: "file",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 3,
+        name: "sign",
+        kind: "scalar",
+        opt: !0,
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.md5 = "", t.file = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.md5 = e.string();
+            break;
+          case 2:
+            i.file = e.string();
+            break;
+          case 3:
+            i.sign = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.md5 !== "" && t.tag(1, p.LengthDelimited).string(e.md5), e.file !== "" && t.tag(2, p.LengthDelimited).string(e.file), e.sign !== void 0 && t.tag(3, p.LengthDelimited).string(e.sign);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  wt = new Ct,
+  Et = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.RelatesFeedReply", [{
+        no: 1,
+        name: "relates",
+        kind: "message",
+        repeat: 2,
+        T: () => F
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.relates = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.relates.push(F.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.relates.length; i++) F.internalBinaryWrite(e.relates[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  $t = new Et,
+  At = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.AsyncModule", [{
+        no: 1,
+        name: "modules",
+        kind: "message",
+        repeat: 2,
+        T: () => S
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.modules = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.modules.push(S.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.modules.length; i++) S.internalBinaryWrite(e.modules[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  kt = new At,
+  St = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.AIRelateAsyncReply", [{
+        no: 1,
+        name: "cm",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 2,
+        name: "module",
+        kind: "message",
+        T: () => kt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.cm = e.bytes();
+            break;
+          case 2:
+            i.module = kt.internalBinaryRead(e, e.uint32(), n, i.module);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cm !== void 0 && t.tag(1, p.LengthDelimited).bytes(e.cm), e.module && kt.internalBinaryWrite(e.module, t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  jt = new St;
+var _t = class extends m {
+    constructor() {
+      super("bilibili.community.service.dm.v1.DmViewReply", [{
+        no: 18,
+        name: "activity_meta",
+        kind: "scalar",
+        repeat: 2,
+        T: 9
+      }, {
+        no: 22,
+        name: "command",
+        kind: "message",
+        T: () => vt
+      }, {
+        no: 25,
+        name: "qoe",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.activityMeta = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 18:
+            i.activityMeta.push(e.string());
+            break;
+          case 22:
+            i.command = vt.internalBinaryRead(e, e.uint32(), n, i.command);
+            break;
+          case 25:
+            i.qoe = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.activityMeta.length; i++) t.tag(18, p.LengthDelimited).string(e.activityMeta[i]);
+      e.command && vt.internalBinaryWrite(e.command, t.tag(22, p.LengthDelimited).fork(), n).join(), e.qoe !== void 0 && t.tag(25, p.LengthDelimited).bytes(e.qoe);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Kt = new _t,
+  qt = class extends m {
+    constructor() {
+      super("bilibili.community.service.dm.v1.Command", [{
+        no: 1,
+        name: "command_dms",
+        kind: "scalar",
+        repeat: 2,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.commandDms = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.commandDms.push(e.bytes());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.commandDms.length; i++) t.tag(1, p.LengthDelimited).bytes(e.commandDms[i]);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  vt = new qt;
+var en = (o => (o[o.UNKNOWN = 0] = "UNKNOWN", o[o.OGV_GRADE = 1] = "OGV_GRADE", o[o.UP_PROTECTION = 2] = "UP_PROTECTION", o[o.CM = 3] = "CM", o[o.UP_SELECTION = 4] = "UP_SELECTION", o[o.OPERATION = 5] = "OPERATION", o[o.VOTE = 6] = "VOTE", o[o.ESPORTS_GRADE = 7] = "ESPORTS_GRADE", o))(en || {}),
+  Xt = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.MainListReply", [{
+        no: 11,
+        name: "cm",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 14,
+        name: "top_replies",
+        kind: "message",
+        repeat: 2,
+        T: () => Gt
+      }, {
+        no: 27,
+        name: "mixed_cards",
+        kind: "scalar",
+        repeat: 2,
+        T: 12
+      }, {
+        no: 28,
+        name: "subject_top_cards",
+        kind: "message",
+        repeat: 2,
+        T: () => Jt
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.topReplies = [], t.mixedCards = [], t.subjectTopCards = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 11:
+            i.cm = e.bytes();
+            break;
+          case 14:
+            i.topReplies.push(Gt.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 27:
+            i.mixedCards.push(e.bytes());
+            break;
+          case 28:
+            i.subjectTopCards.push(Jt.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cm !== void 0 && t.tag(11, p.LengthDelimited).bytes(e.cm);
+      for (let i = 0; i < e.topReplies.length; i++) Gt.internalBinaryWrite(e.topReplies[i], t.tag(14, p.LengthDelimited).fork(), n).join();
+      for (let i = 0; i < e.mixedCards.length; i++) t.tag(27, p.LengthDelimited).bytes(e.mixedCards[i]);
+      for (let i = 0; i < e.subjectTopCards.length; i++) Jt.internalBinaryWrite(e.subjectTopCards[i], t.tag(28, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  tn = new Xt,
+  Yt = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.ReplyInfo", [{
+        no: 12,
+        name: "content",
+        kind: "message",
+        T: () => Ht
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 12:
+            i.content = Ht.internalBinaryRead(e, e.uint32(), n, i.content);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.content && Ht.internalBinaryWrite(e.content, t.tag(12, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Gt = new Yt,
+  Zt = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.Content", [{
+        no: 1,
+        name: "message",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 5,
+        name: "urls",
+        kind: "map",
+        K: 9,
+        V: {
+          kind: "message",
+          T: () => ye
+        }
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.message = "", t.urls = {}, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.message = e.string();
+            break;
+          case 5:
+            this.binaryReadMap5(i.urls, e, n);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    binaryReadMap5(e, t, n) {
+      let r = t.uint32(),
+        i = t.pos + r,
+        f, s;
+      for (; t.pos < i;) {
+        let [o, l] = t.tag();
+        switch (o) {
+          case 1:
+            f = t.string();
+            break;
+          case 2:
+            s = ye.internalBinaryRead(t, t.uint32(), n);
+            break;
+          default:
+            throw new globalThis.Error("unknown map entry field for bilibili.main.community.reply.v1.Content.urls")
+        }
+      }
+      e[f ?? ""] = s ?? ye.create()
+    }
+    internalBinaryWrite(e, t, n) {
+      e.message !== "" && t.tag(1, p.LengthDelimited).string(e.message);
+      for (let i of globalThis.Object.keys(e.urls)) t.tag(5, p.LengthDelimited).fork().tag(1, p.LengthDelimited).string(i), t.tag(2, p.LengthDelimited).fork(), ye.internalBinaryWrite(e.urls[i], t, n), t.join().join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Ht = new Zt,
+  zt = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.Url", [{
+        no: 1,
+        name: "title",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 5,
+        name: "app_name",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 6,
+        name: "app_package_name",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.title = "", t.appName = "", t.appPackageName = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.title = e.string();
+            break;
+          case 5:
+            i.appName = e.string();
+            break;
+          case 6:
+            i.appPackageName = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.title !== "" && t.tag(1, p.LengthDelimited).string(e.title), e.appName !== "" && t.tag(5, p.LengthDelimited).string(e.appName), e.appPackageName !== "" && t.tag(6, p.LengthDelimited).string(e.appPackageName);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ye = new zt,
+  Qt = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.SubjectTopCard", [{
+        no: 1,
+        name: "type",
+        kind: "enum",
+        T: () => ["bilibili.main.community.reply.v1.Type", en]
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.type = 0, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.type = e.int32();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, p.Varint).int32(e.type);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Jt = new Qt;
+var sn = class extends m {
+    constructor() {
+      super("bilibili.pgc.gateway.player.v2.PlayViewReply", [{
+        no: 5,
+        name: "view_info",
+        kind: "message",
+        T: () => nn
+      }, {
+        no: 6,
+        name: "play_ext_conf",
+        kind: "message",
+        T: () => rn
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 5:
+            i.viewInfo = nn.internalBinaryRead(e, e.uint32(), n, i.viewInfo);
+            break;
+          case 6:
+            i.playExtConf = rn.internalBinaryRead(e, e.uint32(), n, i.playExtConf);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.viewInfo && nn.internalBinaryWrite(e.viewInfo, t.tag(5, p.LengthDelimited).fork(), n).join(), e.playExtConf && rn.internalBinaryWrite(e.playExtConf, t.tag(6, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  pn = new sn,
+  on = class extends m {
+    constructor() {
+      super("bilibili.pgc.gateway.player.v2.ViewInfo", [{
+        no: 8,
+        name: "try_watch_prompt_bar",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 8:
+            i.tryWatchPromptBar = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.tryWatchPromptBar !== void 0 && t.tag(8, p.LengthDelimited).bytes(e.tryWatchPromptBar);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  nn = new on,
+  ln = class extends m {
+    constructor() {
+      super("bilibili.pgc.gateway.player.v2.PlayAbilityExtConf", [{
+        no: 1,
+        name: "allow_close_subtitle",
+        kind: "scalar",
+        T: 8
+      }, {
+        no: 3,
+        name: "cast_tips",
+        kind: "message",
+        T: () => an
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.allowCloseSubtitle = !1, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.allowCloseSubtitle = e.bool();
+            break;
+          case 3:
+            i.castTips = an.internalBinaryRead(e, e.uint32(), n, i.castTips);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.allowCloseSubtitle !== !1 && t.tag(1, p.Varint).bool(e.allowCloseSubtitle), e.castTips && an.internalBinaryWrite(e.castTips, t.tag(3, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  rn = new ln,
+  fn = class extends m {
+    constructor() {
+      super("bilibili.pgc.gateway.player.v2.CastTips", [{
+        no: 1,
+        name: "code",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 2,
+        name: "message",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.code = 0, t.message = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 1:
+            i.code = e.int32();
+            break;
+          case 2:
+            i.message = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.code !== 0 && t.tag(1, p.Varint).int32(e.code), e.message !== "" && t.tag(2, p.LengthDelimited).string(e.message);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  an = new fn;
+var un = class extends m {
+    constructor() {
+      super("bilibili.polymer.app.search.v1.SearchAllResponse", [{
+        no: 4,
+        name: "item",
+        kind: "message",
+        repeat: 2,
+        T: () => dn
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.item = [], e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 4:
+            i.item.push(dn.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.item.length; i++) dn.internalBinaryWrite(e.item[i], t.tag(4, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  yn = new un,
+  cn = class extends m {
+    constructor() {
+      super("bilibili.polymer.app.search.v1.Item", [{
+        no: 4,
+        name: "linktype",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.linktype = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [s, o] = e.tag();
+        switch (s) {
+          case 4:
+            i.linktype = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${s} (wire type ${o}) for ${this.typeName}`);
+            let d = e.skip(o);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, s, o, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.linktype !== "" && t.tag(4, p.LengthDelimited).string(e.linktype);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  dn = new cn;
+var Jn = (a, e) => {
+  let {
+    displayUpList: t
+  } = a.argument, n = Ee.fromBinary(a.response.bodyBytes);
+  if (n.topicList = void 0, n.dynamicList) {
+    let r = [15, 18];
+    n.dynamicList.list = n.dynamicList.list.filter(i => !r.includes(i.cardType))
+  }
+  return Ni(n, t), a.response.bodyBytes = Ee.toBinary(n), e()
+};
+
+function Ni(a, e) {
+  if (e === "show" || bn().startsWith("iPad")) return;
+  if (e === "hide" || !a.upList?.showLiveNum) {
+    a.upList = void 0;
+    return
+  }
+  let {
+    list: t,
+    listSecond: n
+  } = a.upList, r = n.at(-1);
+  r && (r.separator = !0, a.upList.list = [...n, ...t], n.length = 0)
+}
+var Xn = (a, e) => {
+    let t = $e.fromBinary(a.response.bodyBytes);
+    return t.viewInfo && (t.viewInfo.promptBar = void 0), t.playArcConf?.arcConfs && Object.values(t.playArcConf.arcConfs).forEach(n => {
+      n.isSupport && n.disabled && (n.disabled = !1, n.extraContent = void 0, n.unsupportScene.length = 0)
+    }), a.response.bodyBytes = $e.toBinary(t), e()
+  },
+  Yn = (a, e) => {
+    let t = He.fromBinary(a.response.bodyBytes),
+      {
+        backgroundPlayConf: n,
+        castConf: r
+      } = t.playArc || {};
+    return [n, r].forEach(i => {
+      i && (!i.isSupport || i.disabled) && (i.isSupport = !0, i.disabled = !1, i.extraContent = void 0, i.unsupportScene.length = 0)
+    }), a.response.bodyBytes = He.toBinary(t), e()
+  },
+  Zn = (a, e) => {
+    let t = et.fromBinary(a.response.bodyBytes),
+      n = ["rcmdOneItem", "smallCoverV5Ad", "topicList"];
+    return t.items = t.items.filter(r => {
+      if (r.item.oneofKind === "smallCoverV5") {
+        let i = r.item.smallCoverV5;
+        return i.base?.fromType === "recommend" && !i.base.adInfo.length
+      }
+      return !n.includes(r.item.oneofKind)
+    }), a.response.bodyBytes = et.toBinary(t), e()
+  },
+  zn = (a, e) => {
+    let t = ft.fromBinary(a.response.bodyBytes);
+    return t.label = void 0, t.cmIpad = void 0, t.cmConfig = void 0, t.reqUser && (t.reqUser.elecPlusBtn = void 0), t.cms.length = 0, t.specialCellNew.length = 0, t.relates = t.relates.filter(n => !n.cm.length), a.response.bodyBytes = ft.toBinary(t), e()
+  },
+  Qn = (a, e) => {
+    let {
+      sponsorBlock: t
+    } = a.argument, n = pt.fromBinary(a.response.bodyBytes);
+    return n.videoGuide = void 0, ni(t) && n.chronos && ii(n.chronos, a.request.headers), a.response.bodyBytes = pt.toBinary(n), e()
+  },
+  ei = (a, e) => {
+    let t = dt.fromBinary(a.response.bodyBytes);
+    return t.list = t.list.filter(n => !n.cm.length), a.response.bodyBytes = dt.toBinary(t), e()
+  },
+  ti = (a, e) => {
+    let {
+      sponsorBlock: t
+    } = a.argument, n = Mt.fromBinary(a.response.bodyBytes);
+    return n.dm = void 0, ni(t) && n.chronos && ii(n.chronos, a.request.headers), a.response.bodyBytes = Mt.toBinary(n), e()
+  };
+
+function ni(a) {
+  return !!(a && a !== "#")
+}
+
+function ii(a, e) {
+  let t = Ti(),
+    n = t[a.md5];
+  n || (n = t[xi(e)], T.warn(`MD5 mismatch detected. Received: ${a.md5}; File: ${a.file}.`, "Please update the app or script to the latest version.", "If you are already using the latest version, please contact the author for adjustments.")), a.md5 = n, a.file = `https://raw.githubusercontent.com/kokoryh/chronos/refs/heads/master/${n}.zip`, a.sign = void 0
+}
+
+function Ti() {
+  return {
+    universal: "e5a968f1a5055bbe5c12e67b100a6dcb",
+    hd: "f993a054969a4f6ae6b20a65f1292e47",
+    inter: "8c3feda2e92bf60e8a7aeade1a231586",
+    "45b564f5ba1fdd3746406937059addd8": "e5a968f1a5055bbe5c12e67b100a6dcb",
+    c29bd8f2b64a8f57f49c3622c0f763db: "ecca73e42e160074e0caf4b3ddb54a52",
+    c218977c14e5dfdafd51edf3ae49ed02: "f993a054969a4f6ae6b20a65f1292e47",
+    "8232ffb6ee43b687b5fe5add5b3e97de": "feaca416bbc1174b8e935cf87ff8f0b5",
+    "325e7073ffc6fb5263682fecdcd1058f": "932002070dc1b51241198a074d2279fc",
+    "3a14beddd23328eaddfe9f0eb048d713": "8c3feda2e92bf60e8a7aeade1a231586"
+  }
+}
+
+function xi(a) {
+  let e = a["user-agent"] || a["User-Agent"] || "",
+    t = "universal";
+  return e.startsWith("bili-hd") ? t = "hd" : e.startsWith("bili-inter") && (t = "inter"), t
+}
+var ri = (a, e) => {
+    let t = $t.fromBinary(a.response.bodyBytes);
+    return t.relates = li(t.relates), a.response.bodyBytes = $t.toBinary(t), e()
+  },
+  ai = () => {
+    let a = [18, 29, 37, 55, 63];
+    return e => a.includes(e.type) ? !1 : (e.type === 3 && e.data.oneofKind === "headLine" ? e.data.headLine.label = void 0 : e.type === 28 && e.data.oneofKind === "relates" && (e.data.relates.cards = li(e.data.relates.cards)), !0)
+  },
+  si = (a, e) => {
+    let t = Lt.fromBinary(a.response.bodyBytes);
+    return t.cm = void 0, t.reqUser && (t.reqUser.elecPlusBtn = void 0), t.tab?.tabModule.forEach(n => {
+      n.tab.oneofKind === "introduction" && (n.tab.introduction.modules = n.tab.introduction.modules.filter(ai()))
+    }), a.response.bodyBytes = Lt.toBinary(t), e()
+  },
+  oi = (a, e) => {
+    let t = jt.fromBinary(a.response.bodyBytes);
+    return t.cm = void 0, t.module && (t.module.modules = t.module.modules.filter(ai())), a.response.bodyBytes = jt.toBinary(t), e()
+  };
+
+function li(a) {
+  let e = [4, 5, 6, 7, 11];
+  return a.filter(t => !e.includes(t.relateCardType) && !t.cmStock.length && !t.basicInfo?.uniqueId)
+}
+var fi = (a, e) => {
+    let t = Kt.fromBinary(a.response.bodyBytes);
+    return t.qoe = void 0, t.activityMeta.length = 0, t.command?.commandDms.length && (t.command.commandDms.length = 0), a.response.bodyBytes = Kt.toBinary(t), e()
+  },
+  pi = (a, e) => {
+    let {
+      purifyComment: t
+    } = a.argument, n = tn.fromBinary(a.response.bodyBytes);
+    n.cm = void 0, n.mixedCards.length = 0;
+    let r = [3, 5];
+    if (n.subjectTopCards = n.subjectTopCards.filter(i => !r.includes(i.type)), t) {
+      let i = /https:\/\/b23\.tv\/(?:cm|mall)/,
+        f = /淘宝|某宝|天猫|京东|狗东|拼多多|饿了么|美团|转转|妙界|神气小鹿/;
+      n.topReplies = n.topReplies.filter(s => {
+        let o = s.content?.urls || {},
+          l = s.content?.message || "";
+        return !Object.keys(o).some(d => i.test(d)) && !i.test(l) && !f.test(l)
+      })
+    }
+    return a.response.bodyBytes = tn.toBinary(n), e()
+  },
+  di = (a, e) => {
+    let t = pn.fromBinary(a.response.bodyBytes);
+    return t.viewInfo && (t.viewInfo.tryWatchPromptBar = void 0), t.playExtConf?.castTips && (t.playExtConf.castTips = {
+      code: 0,
+      message: ""
+    }), a.response.bodyBytes = pn.toBinary(t), e()
+  },
+  ui = (a, e) => {
+    let t = yn.fromBinary(a.response.bodyBytes),
+      n = /_ad_?/;
+    return t.item = t.item.filter(r => !n.test(r.linktype)), a.response.bodyBytes = yn.toBinary(t), e()
+  };
+var R = new J({
+  matchPath: In
+});
+R.post("v2.Dynamic/DynAll", L, Jn);
+R.post("playerunite.v1.Player/PlayViewUnite", Xn);
+R.post("playurl.v1.PlayURL/PlayView", Yn);
+R.post("v1.Popular/Index", Zn);
+R.post("view.v1.View/View", zn);
+R.post("view.v1.View/ViewProgress", L, Qn);
+R.post("view.v1.View/RelatesFeed", ei);
+R.post("viewunite.v1.View/ViewProgress", L, ti);
+R.post("viewunite.v1.View/RelatesFeed", ri);
+R.post("viewunite.v1.View/View", si);
+R.post("viewunite.v1.View/AIRelateAsync", oi);
+R.post("v1.DM/DmView", fi);
+R.post("v1.Reply/MainList", L, pi);
+R.post("v2.PlayURL/PlayView", di);
+R.post("v1.Search/SearchAll", ui);
+var mn = new H;
+mn.use(wn).use(Rn).use(kn).use(R.routes()).use(R.routeNotMatched());
+mn.run();
```
</details>

**Bilibili_proto_request_kokoryh.js**（新增） · +3116 / -0

<details>
<summary>展开差异（+3116 / -0）</summary>

```diff
@@ -0,0 +1,3116 @@
+// 脚本引用 https://raw.githubusercontent.com/kokoryh/Sparkle/master/dist/bilibili.protobuf.request.js
+// Built at: 2026/9/6 18:56:07
+var C = s => async (e, t) => {
+  let n = i => async () => {
+    let r = i === s.length ? t : s[i];
+    if (r) return await r(e, n(i + 1))
+  };
+  return n(0)()
+};
+
+function le(s) {
+  let e = 23442827791579n,
+    t = 1n << 51n,
+    n = 58n,
+    i = "FcwAPNKTMug3GV5Lj7EJnHpWsx4tb8haYeviqBz6rkCy12mUSDQX9RdoZf",
+    r = ["B", "V", "1", "0", "0", "0", "0", "0", "0", "0", "0", "0"],
+    l = r.length - 1,
+    o = (t | BigInt(s)) ^ e;
+  for (; o > 0;) r[l] = i[Number(o % BigInt(n))], o = o / n, l -= 1;
+  return [r[3], r[9]] = [r[9], r[3]], [r[4], r[7]] = [r[7], r[4]], r.join("")
+}
+
+function fe(s) {
+  return s instanceof Uint8Array
+}
+
+function rt(s) {
+  return typeof s != "object" || s === null ? String(s) : s instanceof Error ? `${s.toString()} ${JSON.stringify({stack:s.stack})}` : Array.isArray(s) ? JSON.stringify(s) : typeof s.toString == "function" && s.toString !== Object.prototype.toString ? s.toString() : JSON.stringify(s)
+}
+
+function W(s) {
+  return $utils.ungzip(s)
+}
+var it = (r => (r[r.DEBUG = 1] = "DEBUG", r[r.INFO = 2] = "INFO", r[r.WARN = 3] = "WARN", r[r.ERROR = 4] = "ERROR", r[r.OFF = 5] = "OFF", r))(it || {}),
+  B = class {
+    static level = 4;
+    static setLevel(e) {
+      this.level = Number(e) || it[e.toUpperCase()] || 4
+    }
+    static log(...e) {
+      console.log(e.map(t => rt(t)).join(" "))
+    }
+    static debug(...e) {
+      this.level > 1 || this.log("[DEBUG]", ...e)
+    }
+    static info(...e) {
+      this.level > 2 || this.log("[INFO]", ...e)
+    }
+    static warn(...e) {
+      this.level > 3 || this.log("[WARN]", ...e)
+    }
+    static error(...e) {
+      this.level > 4 || this.log("[ERROR]", ...e)
+    }
+  };
+var A = class extends Error {
+    constructor(t, n = `Process exited with code ${t}`) {
+      super(n);
+      this.code = t
+    }
+    code;
+    name = "Exit";
+    toString() {
+      return `[${this.name}] ${this.message}`
+    }
+  },
+  $ = class extends Error {
+    name = "Abort"
+  };
+
+function ue(s = 0) {
+  throw new A(s)
+}
+var F = class {
+    static createInstance() {
+      if (typeof $loon < "u") return new ce;
+      if (typeof $task < "u") throw new Error("QuantumultX is not supported");
+      return new j
+    }
+    request;
+    response;
+    state = {};
+    argument = {};
+    #e;
+    get url() {
+      return this.#e || (this.#e = new URL(this.request.url)), this.#e
+    }
+    get path() {
+      return this.url.pathname
+    }
+    get method() {
+      return this.request.method
+    }
+    constructor() {
+      this.request = this.createRequest(typeof $request < "u" ? $request : null), this.response = this.createResponse(typeof $response < "u" ? $response : null)
+    }
+    getJSON(e) {
+      let t = this.getVal(e);
+      return t ? JSON.parse(t) : null
+    }
+    setJSON(e, t) {
+      this.setVal(JSON.stringify(e), t)
+    }
+    exit() {
+      $done({})
+    }
+    onerror(e) {
+      if (e instanceof $) {
+        this.state.type = "abort";
+        return
+      }
+      if (this.state.type = "exit", e instanceof A) {
+        e.code !== 0 && B.error(e.toString());
+        return
+      }
+      B.error(e, this.toString())
+    }
+    end() {
+      let e = this.state.type;
+      e === "response" ? this.done(this.response) : e === "fakeResponse" ? this.done({
+        response: this.response
+      }) : e === "request" ? this.done(this.request) : e === "abort" ? this.abort() : this.exit()
+    }
+    toString() {
+      let {
+        method: e,
+        url: t
+      } = this.request, {
+        status: n,
+        body: i
+      } = this.response;
+      return JSON.stringify({
+        method: e,
+        url: t,
+        status: n,
+        body: i
+      })
+    }
+  },
+  j = class extends F {
+    createRequest(e) {
+      return Object.create(e, {
+        bodyBytes: {
+          get() {
+            return this.body
+          },
+          set(t) {
+            this.body = t
+          }
+        }
+      })
+    }
+    createResponse(e) {
+      return Object.create(e, {
+        bodyBytes: {
+          get() {
+            return this.body
+          },
+          set(t) {
+            this.body = t
+          }
+        }
+      })
+    }
+    initArgument(e) {
+      if (Object.assign(this.argument, e), typeof $argument == "string") try {
+        Object.assign(this.argument, JSON.parse($argument))
+      } catch (t) {
+        B.log(t)
+      }
+    }
+    getVal(e) {
+      return $persistentStore.read(e)
+    }
+    setVal(e, t) {
+      $persistentStore.write(e, t)
+    }
+    fetch(e) {
+      let {
+        method: t,
+        body: n,
+        timeout: i = 5,
+        ...r
+      } = e;
+      return new Promise((l, o) => {
+        $httpClient[t.toLowerCase()]({
+          ...r,
+          body: n,
+          "binary-mode": fe(n),
+          timeout: i
+        }, (a, f, d) => {
+          if (a) return o(a);
+          l(this.createResponse({
+            ...f,
+            body: d
+          }))
+        })
+      })
+    }
+    notify(e = "", t = "", n = "", i = {}) {
+      let {
+        openUrl: r,
+        clipboard: l,
+        mediaUrl: o,
+        dismiss: a,
+        sound: f = !0
+      } = i, d = {
+        url: r,
+        text: l,
+        "media-url": o,
+        "auto-dismiss": a,
+        sound: f
+      };
+      r ? d.action = "open-url" : l && (d.action = "clipboard"), $notification.post(e, t, n, d)
+    }
+    done(e) {
+      $done({
+        ...e
+      })
+    }
+    abort() {
+      $done({
+        abort: !0
+      })
+    }
+  },
+  ce = class extends j {
+    initArgument(e) {
+      super.initArgument(e), typeof $argument == "object" && Object.assign(this.argument, $argument)
+    }
+    fetch(e) {
+      return e.timeout = (e.timeout ?? 5) * 1e3, e.alpn = "h2", super.fetch(e)
+    }
+    notify(e = "", t = "", n = "", i = {}) {
+      let {
+        openUrl: r,
+        mediaUrl: l,
+        clipboard: o,
+        delay: a
+      } = i, f = {
+        openUrl: r,
+        mediaUrl: l,
+        clipboard: o
+      };
+      $notification.post(e, t, n, f, a)
+    }
+    abort() {
+      $done()
+    }
+  };
+var q = class {
+  middleware = [];
+  use(e) {
+    return this.middleware.push(e), this
+  }
+  run() {
+    let e = F.createInstance();
+    C(this.middleware)(e).catch(t => e.onerror(t)).finally(() => e.end())
+  }
+};
+var st = (s, e) => e().then(() => {
+  s.state.type = "fakeResponse"
+});
+var v = async (s, e) => {
+  let t = s.response.bodyBytes;
+  s.response.bodyBytes = t[0] ? W(t.subarray(5)) : t.subarray(5), await e(), t = s.response.bodyBytes;
+  let n = t.length,
+    i = new Uint8Array(5 + n);
+  i[0] = 0, i[1] = n >>> 24, i[2] = n >>> 16 & 255, i[3] = n >>> 8 & 255, i[4] = n & 255, i.set(t, 5), s.response.bodyBytes = i
+};
+var ot = s => (e, t) => (e.initArgument(s), B.setLevel(String(e.argument.logLevel)), B.debug("[Argument]", e.argument), t());
+var at = ot({
+    displayUpList: "show",
+    purifyComment: !0,
+    sponsorBlock: !0
+  }),
+  lt = (s, e) => e().then(() => {
+    if (s.response.h2_trailers !== void 0) return;
+    let t = s.request.headers["x-bili-moss-engine-type"];
+    if (t === void 0) return;
+    if (t !== "1") {
+      B.error(`x-bili-moss-engine-type: ${t}`);
+      return
+    }
+    let n = s.response.headers;
+    Object.hasOwn(n, "grpc-status") || (s.response.headers = {
+      ...n,
+      "grpc-status": "0"
+    })
+  });
+var S = class {
+  path;
+  methods;
+  stack;
+  constructor(e, t, n) {
+    this.path = e, this.methods = t, this.stack = n
+  }
+};
+var _t = (s, e) => e.path === s.path,
+  ft = (s, e) => e.request.url.endsWith(s.path);
+var _ = class {
+  stack = [];
+  matchPath;
+  constructor(e = {}) {
+    this.matchPath = e.matchPath || _t
+  }
+  use(...e) {
+    return this.register("", [], e)
+  }
+  get(e, ...t) {
+    return this.register(e, ["GET"], t)
+  }
+  post(e, ...t) {
+    return this.register(e, ["POST"], t)
+  }
+  routes() {
+    return (e, t) => {
+      let n = this.match(e);
+      if (!n.route) return t();
+      e.state.route = !0;
+      let i = n.pathAndMethod.flatMap(r => r.stack);
+      return C(i)(e, t)
+    }
+  }
+  routeNotMatched() {
+    return (e, t) => t().then(() => {
+      if (!e.state.route) throw new Error("Unexpected request")
+    })
+  }
+  match(e) {
+    let t = {
+      path: [],
+      pathAndMethod: [],
+      route: !1
+    };
+    for (let n of this.stack)(n.path === "" || this.matchPath(n, e)) && (t.path.push(n), (n.methods.length === 0 || n.methods.includes(e.method)) && (t.pathAndMethod.push(n), n.methods.length > 0 && (t.route = !0)));
+    return t
+  }
+  register(e, t, n) {
+    if (Array.isArray(e))
+      for (let i of e) this.stack.push(new S(i, t, n));
+    else this.stack.push(new S(e, t, n));
+    return this
+  }
+};
+
+function K(s) {
+  let e = typeof s;
+  if (e == "object") {
+    if (Array.isArray(s)) return "array";
+    if (s === null) return "null"
+  }
+  return e
+}
+
+function ut(s) {
+  return s !== null && typeof s == "object" && !Array.isArray(s)
+}
+var O = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/".split(""),
+  J = [];
+for (let s = 0; s < O.length; s++) J[O[s].charCodeAt(0)] = s;
+J[45] = O.indexOf("+");
+J[95] = O.indexOf("/");
+
+function ct(s) {
+  let e = s.length * 3 / 4;
+  s[s.length - 2] == "=" ? e -= 2 : s[s.length - 1] == "=" && (e -= 1);
+  let t = new Uint8Array(e),
+    n = 0,
+    i = 0,
+    r, l = 0;
+  for (let o = 0; o < s.length; o++) {
+    if (r = J[s.charCodeAt(o)], r === void 0) switch (s[o]) {
+      case "=":
+        i = 0;
+      case `
+`:
+      case "\r":
+      case "	":
+      case " ":
+        continue;
+      default:
+        throw Error("invalid base64 string.")
+    }
+    switch (i) {
+      case 0:
+        l = r, i = 1;
+        break;
+      case 1:
+        t[n++] = l << 2 | (r & 48) >> 4, l = r, i = 2;
+        break;
+      case 2:
+        t[n++] = (l & 15) << 4 | (r & 60) >> 2, l = r, i = 3;
+        break;
+      case 3:
+        t[n++] = (l & 3) << 6 | r, i = 0;
+        break
+    }
+  }
+  if (i == 1) throw Error("invalid base64 string.");
+  return t.subarray(0, n)
+}
+
+function dt(s) {
+  let e = "",
+    t = 0,
+    n, i = 0;
+  for (let r = 0; r < s.length; r++) switch (n = s[r], t) {
+    case 0:
+      e += O[n >> 2], i = (n & 3) << 4, t = 1;
+      break;
+    case 1:
+      e += O[i | n >> 4], i = (n & 15) << 2, t = 2;
+      break;
+    case 2:
+      e += O[i | n >> 6], e += O[n & 63], t = 0;
+      break
+  }
+  return t && (e += O[i], e += "=", t == 1 && (e += "=")), e
+}
+var p;
+(function(s) {
+  s.symbol = Symbol.for("protobuf-ts/unknown"), s.onRead = (t, n, i, r, l) => {
+    (e(n) ? n[s.symbol] : n[s.symbol] = []).push({
+      no: i,
+      wireType: r,
+      data: l
+    })
+  }, s.onWrite = (t, n, i) => {
+    for (let {
+        no: r,
+        wireType: l,
+        data: o
+      }
+      of s.list(n)) i.tag(r, l).raw(o)
+  }, s.list = (t, n) => {
+    if (e(t)) {
+      let i = t[s.symbol];
+      return n ? i.filter(r => r.no == n) : i
+    }
+    return []
+  }, s.last = (t, n) => s.list(t, n).slice(-1)[0];
+  let e = t => t && Array.isArray(t[s.symbol])
+})(p || (p = {}));
+var c;
+(function(s) {
+  s[s.Varint = 0] = "Varint", s[s.Bit64 = 1] = "Bit64", s[s.LengthDelimited = 2] = "LengthDelimited", s[s.StartGroup = 3] = "StartGroup", s[s.EndGroup = 4] = "EndGroup", s[s.Bit32 = 5] = "Bit32"
+})(c || (c = {}));
+
+function pt() {
+  let s = 0,
+    e = 0;
+  for (let n = 0; n < 28; n += 7) {
+    let i = this.buf[this.pos++];
+    if (s |= (i & 127) << n, (i & 128) == 0) return this.assertBounds(), [s, e]
+  }
+  let t = this.buf[this.pos++];
+  if (s |= (t & 15) << 28, e = (t & 112) >> 4, (t & 128) == 0) return this.assertBounds(), [s, e];
+  for (let n = 3; n <= 31; n += 7) {
+    let i = this.buf[this.pos++];
+    if (e |= (i & 127) << n, (i & 128) == 0) return this.assertBounds(), [s, e]
+  }
+  throw new Error("invalid varint")
+}
+
+function X(s, e, t) {
+  for (let r = 0; r < 28; r = r + 7) {
+    let l = s >>> r,
+      o = !(!(l >>> 7) && e == 0),
+      a = (o ? l | 128 : l) & 255;
+    if (t.push(a), !o) return
+  }
+  let n = s >>> 28 & 15 | (e & 7) << 4,
+    i = e >> 3 != 0;
+  if (t.push((i ? n | 128 : n) & 255), !!i) {
+    for (let r = 3; r < 31; r = r + 7) {
+      let l = e >>> r,
+        o = !!(l >>> 7),
+        a = (o ? l | 128 : l) & 255;
+      if (t.push(a), !o) return
+    }
+    t.push(e >>> 31 & 1)
+  }
+}
+var G = 65536 * 65536;
+
+function de(s) {
+  let e = s[0] == "-";
+  e && (s = s.slice(1));
+  let t = 1e6,
+    n = 0,
+    i = 0;
+
+  function r(l, o) {
+    let a = Number(s.slice(l, o));
+    i *= t, n = n * t + a, n >= G && (i = i + (n / G | 0), n = n % G)
+  }
+  return r(-24, -18), r(-18, -12), r(-12, -6), r(-6), [e, n, i]
+}
+
+function H(s, e) {
+  if (e >>> 0 <= 2097151) return "" + (G * e + (s >>> 0));
+  let t = s & 16777215,
+    n = (s >>> 24 | e << 8) >>> 0 & 16777215,
+    i = e >> 16 & 65535,
+    r = t + n * 6777216 + i * 6710656,
+    l = n + i * 8147497,
+    o = i * 2,
+    a = 1e7;
+  r >= a && (l += Math.floor(r / a), r %= a), l >= a && (o += Math.floor(l / a), l %= a);
+
+  function f(d, y) {
+    let m = d ? String(d) : "";
+    return y ? "0000000".slice(m.length) + m : m
+  }
+  return f(o, 0) + f(l, o) + f(r, 1)
+}
+
+function pe(s, e) {
+  if (s >= 0) {
+    for (; s > 127;) e.push(s & 127 | 128), s = s >>> 7;
+    e.push(s)
+  } else {
+    for (let t = 0; t < 9; t++) e.push(s & 127 | 128), s = s >> 7;
+    e.push(1)
+  }
+}
+
+function mt() {
+  let s = this.buf[this.pos++],
+    e = s & 127;
+  if ((s & 128) == 0) return this.assertBounds(), e;
+  if (s = this.buf[this.pos++], e |= (s & 127) << 7, (s & 128) == 0) return this.assertBounds(), e;
+  if (s = this.buf[this.pos++], e |= (s & 127) << 14, (s & 128) == 0) return this.assertBounds(), e;
+  if (s = this.buf[this.pos++], e |= (s & 127) << 21, (s & 128) == 0) return this.assertBounds(), e;
+  s = this.buf[this.pos++], e |= (s & 15) << 28;
+  for (let t = 5;
+    (s & 128) !== 0 && t < 10; t++) s = this.buf[this.pos++];
+  if ((s & 128) != 0) throw new Error("invalid varint");
+  return this.assertBounds(), e >>> 0
+}
+var b;
+
+function Kt() {
+  let s = new DataView(new ArrayBuffer(8));
+  b = globalThis.BigInt !== void 0 && typeof s.getBigInt64 == "function" && typeof s.getBigUint64 == "function" && typeof s.setBigInt64 == "function" && typeof s.setBigUint64 == "function" ? {
+    MIN: BigInt("-9223372036854775808"),
+    MAX: BigInt("9223372036854775807"),
+    UMIN: BigInt("0"),
+    UMAX: BigInt("18446744073709551615"),
+    C: BigInt,
+    V: s
+  } : void 0
+}
+Kt();
+
+function ht(s) {
+  if (!s) throw new Error("BigInt unavailable, see https://github.com/timostamm/protobuf-ts/blob/v1.0.8/MANUAL.md#bigint-support")
+}
+var yt = /^-?[0-9]+$/,
+  Z = 4294967296,
+  Y = 2147483648,
+  z = class {
+    constructor(e, t) {
+      this.lo = e | 0, this.hi = t | 0
+    }
+    isZero() {
+      return this.lo == 0 && this.hi == 0
+    }
+    toNumber() {
+      let e = this.hi * Z + (this.lo >>> 0);
+      if (!Number.isSafeInteger(e)) throw new Error("cannot convert to safe number");
+      return e
+    }
+  },
+  R = class s extends z {
+    static from(e) {
+      if (b) switch (typeof e) {
+        case "string":
+          if (e == "0") return this.ZERO;
+          if (e == "") throw new Error("string is no integer");
+          e = b.C(e);
+        case "number":
+          if (e === 0) return this.ZERO;
+          e = b.C(e);
+        case "bigint":
+          if (!e) return this.ZERO;
+          if (e < b.UMIN) throw new Error("signed value for ulong");
+          if (e > b.UMAX) throw new Error("ulong too large");
+          return b.V.setBigUint64(0, e, !0), new s(b.V.getInt32(0, !0), b.V.getInt32(4, !0))
+      } else switch (typeof e) {
+        case "string":
+          if (e == "0") return this.ZERO;
+          if (e = e.trim(), !yt.test(e)) throw new Error("string is no integer");
+          let [t, n, i] = de(e);
+          if (t) throw new Error("signed value for ulong");
+          return new s(n, i);
+        case "number":
+          if (e == 0) return this.ZERO;
+          if (!Number.isSafeInteger(e)) throw new Error("number is no integer");
+          if (e < 0) throw new Error("signed value for ulong");
+          return new s(e, e / Z)
+      }
+      throw new Error("unknown value " + typeof e)
+    }
+    toString() {
+      return b ? this.toBigInt().toString() : H(this.lo, this.hi)
+    }
+    toBigInt() {
+      return ht(b), b.V.setInt32(0, this.lo, !0), b.V.setInt32(4, this.hi, !0), b.V.getBigUint64(0, !0)
+    }
+  };
+R.ZERO = new R(0, 0);
+var k = class s extends z {
+  static from(e) {
+    if (b) switch (typeof e) {
+      case "string":
+        if (e == "0") return this.ZERO;
+        if (e == "") throw new Error("string is no integer");
+        e = b.C(e);
+      case "number":
+        if (e === 0) return this.ZERO;
+        e = b.C(e);
+      case "bigint":
+        if (!e) return this.ZERO;
+        if (e < b.MIN) throw new Error("signed long too small");
+        if (e > b.MAX) throw new Error("signed long too large");
+        return b.V.setBigInt64(0, e, !0), new s(b.V.getInt32(0, !0), b.V.getInt32(4, !0))
+    } else switch (typeof e) {
+      case "string":
+        if (e == "0") return this.ZERO;
+        if (e = e.trim(), !yt.test(e)) throw new Error("string is no integer");
+        let [t, n, i] = de(e);
+        if (t) {
+          if (i > Y || i == Y && n != 0) throw new Error("signed long too small")
+        } else if (i >= Y) throw new Error("signed long too large");
+        let r = new s(n, i);
+        return t ? r.negate() : r;
+      case "number":
+        if (e == 0) return this.ZERO;
+        if (!Number.isSafeInteger(e)) throw new Error("number is no integer");
+        return e > 0 ? new s(e, e / Z) : new s(-e, -e / Z).negate()
+    }
+    throw new Error("unknown value " + typeof e)
+  }
+  isNegative() {
+    return (this.hi & Y) !== 0
+  }
+  negate() {
+    let e = ~this.hi,
+      t = this.lo;
+    return t ? t = ~t + 1 : e += 1, new s(t, e)
+  }
+  toString() {
+    if (b) return this.toBigInt().toString();
+    if (this.isNegative()) {
+      let e = this.negate();
+      return "-" + H(e.lo, e.hi)
+    }
+    return H(this.lo, this.hi)
+  }
+  toBigInt() {
+    return ht(b), b.V.setInt32(0, this.lo, !0), b.V.setInt32(4, this.hi, !0), b.V.getBigInt64(0, !0)
+  }
+};
+k.ZERO = new k(0, 0);
+var bt = {
+  readUnknownField: !0,
+  readerFactory: s => new me(s)
+};
+
+function gt(s) {
+  return s ? Object.assign(Object.assign({}, bt), s) : bt
+}
+var me = class {
+  constructor(e, t) {
+    this.varint64 = pt, this.uint32 = mt, this.buf = e, this.len = e.length, this.pos = 0, this.view = new DataView(e.buffer, e.byteOffset, e.byteLength), this.textDecoder = t ?? new TextDecoder("utf-8", {
+      fatal: !0,
+      ignoreBOM: !0
+    })
+  }
+  tag() {
+    let e = this.uint32(),
+      t = e >>> 3,
+      n = e & 7;
+    if (t <= 0 || n < 0 || n > 5) throw new Error("illegal tag: field no " + t + " wire type " + n);
+    return [t, n]
+  }
+  skip(e) {
+    let t = this.pos;
+    switch (e) {
+      case c.Varint:
+        for (; this.buf[this.pos++] & 128;);
+        break;
+      case c.Bit64:
+        this.pos += 4;
+      case c.Bit32:
+        this.pos += 4;
+        break;
+      case c.LengthDelimited:
+        let n = this.uint32();
+        this.pos += n;
+        break;
+      case c.StartGroup:
+        let i;
+        for (;
+          (i = this.tag()[1]) !== c.EndGroup;) this.skip(i);
+        break;
+      default:
+        throw new Error("cant skip wire type " + e)
+    }
+    return this.assertBounds(), this.buf.subarray(t, this.pos)
+  }
+  assertBounds() {
+    if (this.pos > this.len) throw new RangeError("premature EOF")
+  }
+  int32() {
+    return this.uint32() | 0
+  }
+  sint32() {
+    let e = this.uint32();
+    return e >>> 1 ^ -(e & 1)
+  }
+  int64() {
+    return new k(...this.varint64())
+  }
+  uint64() {
+    return new R(...this.varint64())
+  }
+  sint64() {
+    let [e, t] = this.varint64(), n = -(e & 1);
+    return e = (e >>> 1 | (t & 1) << 31) ^ n, t = t >>> 1 ^ n, new k(e, t)
+  }
+  bool() {
+    let [e, t] = this.varint64();
+    return e !== 0 || t !== 0
+  }
+  fixed32() {
+    return this.view.getUint32((this.pos += 4) - 4, !0)
+  }
+  sfixed32() {
+    return this.view.getInt32((this.pos += 4) - 4, !0)
+  }
+  fixed64() {
+    return new R(this.sfixed32(), this.sfixed32())
+  }
+  sfixed64() {
+    return new k(this.sfixed32(), this.sfixed32())
+  }
+  float() {
+    return this.view.getFloat32((this.pos += 4) - 4, !0)
+  }
+  double() {
+    return this.view.getFloat64((this.pos += 8) - 8, !0)
+  }
+  bytes() {
+    let e = this.uint32(),
+      t = this.pos;
+    return this.pos += e, this.assertBounds(), this.buf.subarray(t, t + e)
+  }
+  string() {
+    return this.textDecoder.decode(this.bytes())
+  }
+};
+
+function h(s, e) {
+  if (!s) throw new Error(e)
+}
+var Jt = 34028234663852886e22,
+  Gt = -34028234663852886e22,
+  Xt = 4294967295,
+  Ht = 2147483647,
+  Yt = -2147483648;
+
+function E(s) {
+  if (typeof s != "number") throw new Error("invalid int 32: " + typeof s);
+  if (!Number.isInteger(s) || s > Ht || s < Yt) throw new Error("invalid int 32: " + s)
+}
+
+function U(s) {
+  if (typeof s != "number") throw new Error("invalid uint 32: " + typeof s);
+  if (!Number.isInteger(s) || s > Xt || s < 0) throw new Error("invalid uint 32: " + s)
+}
+
+function D(s) {
+  if (typeof s != "number") throw new Error("invalid float 32: " + typeof s);
+  if (Number.isFinite(s) && (s > Jt || s < Gt)) throw new Error("invalid float 32: " + s)
+}
+var wt = {
+  writeUnknownFields: !0,
+  writerFactory: () => new he
+};
+
+function kt(s) {
+  return s ? Object.assign(Object.assign({}, wt), s) : wt
+}
+var he = class {
+  constructor(e) {
+    this.stack = [], this.textEncoder = e ?? new TextEncoder, this.chunks = [], this.buf = []
+  }
+  finish() {
+    this.chunks.push(new Uint8Array(this.buf));
+    let e = 0;
+    for (let i = 0; i < this.chunks.length; i++) e += this.chunks[i].length;
+    let t = new Uint8Array(e),
+      n = 0;
+    for (let i = 0; i < this.chunks.length; i++) t.set(this.chunks[i], n), n += this.chunks[i].length;
+    return this.chunks = [], t
+  }
+  fork() {
+    return this.stack.push({
+      chunks: this.chunks,
+      buf: this.buf
+    }), this.chunks = [], this.buf = [], this
+  }
+  join() {
+    let e = this.finish(),
+      t = this.stack.pop();
+    if (!t) throw new Error("invalid state, fork stack empty");
+    return this.chunks = t.chunks, this.buf = t.buf, this.uint32(e.byteLength), this.raw(e)
+  }
+  tag(e, t) {
+    return this.uint32((e << 3 | t) >>> 0)
+  }
+  raw(e) {
+    return this.buf.length && (this.chunks.push(new Uint8Array(this.buf)), this.buf = []), this.chunks.push(e), this
+  }
+  uint32(e) {
+    for (U(e); e > 127;) this.buf.push(e & 127 | 128), e = e >>> 7;
+    return this.buf.push(e), this
+  }
+  int32(e) {
+    return E(e), pe(e, this.buf), this
+  }
+  bool(e) {
+    return this.buf.push(e ? 1 : 0), this
+  }
+  bytes(e) {
+    return this.uint32(e.byteLength), this.raw(e)
+  }
+  string(e) {
+    let t = this.textEncoder.encode(e);
+    return this.uint32(t.byteLength), this.raw(t)
+  }
+  float(e) {
+    D(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setFloat32(0, e, !0), this.raw(t)
+  }
+  double(e) {
+    let t = new Uint8Array(8);
+    return new DataView(t.buffer).setFloat64(0, e, !0), this.raw(t)
+  }
+  fixed32(e) {
+    U(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setUint32(0, e, !0), this.raw(t)
+  }
+  sfixed32(e) {
+    E(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setInt32(0, e, !0), this.raw(t)
+  }
+  sint32(e) {
+    return E(e), e = (e << 1 ^ e >> 31) >>> 0, pe(e, this.buf), this
+  }
+  sfixed64(e) {
+    let t = new Uint8Array(8),
+      n = new DataView(t.buffer),
+      i = k.from(e);
+    return n.setInt32(0, i.lo, !0), n.setInt32(4, i.hi, !0), this.raw(t)
+  }
+  fixed64(e) {
+    let t = new Uint8Array(8),
+      n = new DataView(t.buffer),
+      i = R.from(e);
+    return n.setInt32(0, i.lo, !0), n.setInt32(4, i.hi, !0), this.raw(t)
+  }
+  int64(e) {
+    let t = k.from(e);
+    return X(t.lo, t.hi, this.buf), this
+  }
+  sint64(e) {
+    let t = k.from(e),
+      n = t.hi >> 31,
+      i = t.lo << 1 ^ n,
+      r = (t.hi << 1 | t.lo >>> 31) ^ n;
+    return X(i, r, this.buf), this
+  }
+  uint64(e) {
+    let t = R.from(e);
+    return X(t.lo, t.hi, this.buf), this
+  }
+};
+var Rt = {
+    emitDefaultValues: !1,
+    enumAsInteger: !1,
+    useProtoFieldName: !1,
+    prettySpaces: 0
+  },
+  Bt = {
+    ignoreUnknownFields: !1
+  };
+
+function It(s) {
+  return s ? Object.assign(Object.assign({}, Bt), s) : Bt
+}
+
+function Nt(s) {
+  return s ? Object.assign(Object.assign({}, Rt), s) : Rt
+}
+var Q = Symbol.for("protobuf-ts/message-type");
+
+function ye(s) {
+  let e = !1,
+    t = [];
+  for (let n = 0; n < s.length; n++) {
+    let i = s.charAt(n);
+    i == "_" ? e = !0 : /\d/.test(i) ? (t.push(i), e = !0) : e ? (t.push(i.toUpperCase()), e = !1) : n == 0 ? t.push(i.toLowerCase()) : t.push(i)
+  }
+  return t.join("")
+}
+var u;
+(function(s) {
+  s[s.DOUBLE = 1] = "DOUBLE", s[s.FLOAT = 2] = "FLOAT", s[s.INT64 = 3] = "INT64", s[s.UINT64 = 4] = "UINT64", s[s.INT32 = 5] = "INT32", s[s.FIXED64 = 6] = "FIXED64", s[s.FIXED32 = 7] = "FIXED32", s[s.BOOL = 8] = "BOOL", s[s.STRING = 9] = "STRING", s[s.BYTES = 12] = "BYTES", s[s.UINT32 = 13] = "UINT32", s[s.SFIXED32 = 15] = "SFIXED32", s[s.SFIXED64 = 16] = "SFIXED64", s[s.SINT32 = 17] = "SINT32", s[s.SINT64 = 18] = "SINT64"
+})(u || (u = {}));
+var I;
+(function(s) {
+  s[s.BIGINT = 0] = "BIGINT", s[s.STRING = 1] = "STRING", s[s.NUMBER = 2] = "NUMBER"
+})(I || (I = {}));
+var P;
+(function(s) {
+  s[s.NO = 0] = "NO", s[s.PACKED = 1] = "PACKED", s[s.UNPACKED = 2] = "UNPACKED"
+})(P || (P = {}));
+
+function xt(s) {
+  var e, t, n, i;
+  return s.localName = (e = s.localName) !== null && e !== void 0 ? e : ye(s.name), s.jsonName = (t = s.jsonName) !== null && t !== void 0 ? t : ye(s.name), s.repeat = (n = s.repeat) !== null && n !== void 0 ? n : P.NO, s.opt = (i = s.opt) !== null && i !== void 0 ? i : s.repeat || s.oneof ? !1 : s.kind == "message", s
+}
+
+function Tt(s) {
+  if (typeof s != "object" || s === null || !s.hasOwnProperty("oneofKind")) return !1;
+  switch (typeof s.oneofKind) {
+    case "string":
+      return s[s.oneofKind] === void 0 ? !1 : Object.keys(s).length == 2;
+    case "undefined":
+      return Object.keys(s).length == 1;
+    default:
+      return !1
+  }
+}
+var ee = class {
+  constructor(e) {
+    var t;
+    this.fields = (t = e.fields) !== null && t !== void 0 ? t : []
+  }
+  prepare() {
+    if (this.data) return;
+    let e = [],
+      t = [],
+      n = [];
+    for (let i of this.fields)
+      if (i.oneof) n.includes(i.oneof) || (n.push(i.oneof), e.push(i.oneof), t.push(i.oneof));
+      else switch (t.push(i.localName), i.kind) {
+        case "scalar":
+        case "enum":
+          (!i.opt || i.repeat) && e.push(i.localName);
+          break;
+        case "message":
+          i.repeat && e.push(i.localName);
+          break;
+        case "map":
+          e.push(i.localName);
+          break
+      }
+    this.data = {
+      req: e,
+      known: t,
+      oneofs: Object.values(n)
+    }
+  }
+  is(e, t, n = !1) {
+    if (t < 0) return !0;
+    if (e == null || typeof e != "object") return !1;
+    this.prepare();
+    let i = Object.keys(e),
+      r = this.data;
+    if (i.length < r.req.length || r.req.some(l => !i.includes(l)) || !n && i.some(l => !r.known.includes(l))) return !1;
+    if (t < 1) return !0;
+    for (let l of r.oneofs) {
+      let o = e[l];
+      if (!Tt(o)) return !1;
+      if (o.oneofKind === void 0) continue;
+      let a = this.fields.find(f => f.localName === o.oneofKind);
+      if (!a || !this.field(o[o.oneofKind], a, n, t)) return !1
+    }
+    for (let l of this.fields)
+      if (l.oneof === void 0 && !this.field(e[l.localName], l, n, t)) return !1;
+    return !0
+  }
+  field(e, t, n, i) {
+    let r = t.repeat;
+    switch (t.kind) {
+      case "scalar":
+        return e === void 0 ? t.opt : r ? this.scalars(e, t.T, i, t.L) : this.scalar(e, t.T, t.L);
+      case "enum":
+        return e === void 0 ? t.opt : r ? this.scalars(e, u.INT32, i) : this.scalar(e, u.INT32);
+      case "message":
+        return e === void 0 ? !0 : r ? this.messages(e, t.T(), n, i) : this.message(e, t.T(), n, i);
+      case "map":
+        if (typeof e != "object" || e === null) return !1;
+        if (i < 2) return !0;
+        if (!this.mapKeys(e, t.K, i)) return !1;
+        switch (t.V.kind) {
+          case "scalar":
+            return this.scalars(Object.values(e), t.V.T, i, t.V.L);
+          case "enum":
+            return this.scalars(Object.values(e), u.INT32, i);
+          case "message":
+            return this.messages(Object.values(e), t.V.T(), n, i)
+        }
+        break
+    }
+    return !0
+  }
+  message(e, t, n, i) {
+    return n ? t.isAssignable(e, i) : t.is(e, i)
+  }
+  messages(e, t, n, i) {
+    if (!Array.isArray(e)) return !1;
+    if (i < 2) return !0;
+    if (n) {
+      for (let r = 0; r < e.length && r < i; r++)
+        if (!t.isAssignable(e[r], i - 1)) return !1
+    } else
+      for (let r = 0; r < e.length && r < i; r++)
+        if (!t.is(e[r], i - 1)) return !1;
+    return !0
+  }
+  scalar(e, t, n) {
+    let i = typeof e;
+    switch (t) {
+      case u.UINT64:
+      case u.FIXED64:
+      case u.INT64:
+      case u.SFIXED64:
+      case u.SINT64:
+        switch (n) {
+          case I.BIGINT:
+            return i == "bigint";
+          case I.NUMBER:
+            return i == "number" && !isNaN(e);
+          default:
+            return i == "string"
+        }
+      case u.BOOL:
+        return i == "boolean";
+      case u.STRING:
+        return i == "string";
+      case u.BYTES:
+        return e instanceof Uint8Array;
+      case u.DOUBLE:
+      case u.FLOAT:
+        return i == "number" && !isNaN(e);
+      default:
+        return i == "number" && Number.isInteger(e)
+    }
+  }
+  scalars(e, t, n, i) {
+    if (!Array.isArray(e)) return !1;
+    if (n < 2) return !0;
+    if (Array.isArray(e)) {
+      for (let r = 0; r < e.length && r < n; r++)
+        if (!this.scalar(e[r], t, i)) return !1
+    }
+    return !0
+  }
+  mapKeys(e, t, n) {
+    let i = Object.keys(e);
+    switch (t) {
+      case u.INT32:
+      case u.FIXED32:
+      case u.SFIXED32:
+      case u.SINT32:
+      case u.UINT32:
+        return this.scalars(i.slice(0, n).map(r => parseInt(r)), t, n);
+      case u.BOOL:
+        return this.scalars(i.slice(0, n).map(r => r == "true" ? !0 : r == "false" ? !1 : r), t, n);
+      default:
+        return this.scalars(i, t, n, I.STRING)
+    }
+  }
+};
+
+function N(s, e) {
+  switch (e) {
+    case I.BIGINT:
+      return s.toBigInt();
+    case I.NUMBER:
+      return s.toNumber();
+    default:
+      return s.toString()
+  }
+}
+var te = class {
+  constructor(e) {
+    this.info = e
+  }
+  prepare() {
+    var e;
+    if (this.fMap === void 0) {
+      this.fMap = {};
+      let t = (e = this.info.fields) !== null && e !== void 0 ? e : [];
+      for (let n of t) this.fMap[n.name] = n, this.fMap[n.jsonName] = n, this.fMap[n.localName] = n
+    }
+  }
+  assert(e, t, n) {
+    if (!e) {
+      let i = K(n);
+      throw (i == "number" || i == "boolean") && (i = n.toString()), new Error(`Cannot parse JSON ${i} for ${this.info.typeName}#${t}`)
+    }
+  }
+  read(e, t, n) {
+    this.prepare();
+    let i = [];
+    for (let [r, l] of Object.entries(e)) {
+      let o = this.fMap[r];
+      if (!o) {
+        if (!n.ignoreUnknownFields) throw new Error(`Found unknown field while reading ${this.info.typeName} from JSON format. JSON key: ${r}`);
+        continue
+      }
+      let a = o.localName,
+        f;
+      if (o.oneof) {
+        if (l === null && (o.kind !== "enum" || o.T()[0] !== "google.protobuf.NullValue")) continue;
+        if (i.includes(o.oneof)) throw new Error(`Multiple members of the oneof group "${o.oneof}" of ${this.info.typeName} are present in JSON.`);
+        i.push(o.oneof), f = t[o.oneof] = {
+          oneofKind: a
+        }
+      } else f = t;
+      if (o.kind == "map") {
+        if (l === null) continue;
+        this.assert(ut(l), o.name, l);
+        let d = f[a];
+        for (let [y, m] of Object.entries(l)) {
+          this.assert(m !== null, o.name + " map value", null);
+          let x;
+          switch (o.V.kind) {
+            case "message":
+              x = o.V.T().internalJsonRead(m, n);
+              break;
+            case "enum":
+              if (x = this.enum(o.V.T(), m, o.name, n.ignoreUnknownFields), x === !1) continue;
+              break;
+            case "scalar":
+              x = this.scalar(m, o.V.T, o.V.L, o.name);
+              break
+          }
+          this.assert(x !== void 0, o.name + " map value", m);
+          let T = y;
+          o.K == u.BOOL && (T = T == "true" ? !0 : T == "false" ? !1 : T), T = this.scalar(T, o.K, I.STRING, o.name).toString(), d[T] = x
+        }
+      } else if (o.repeat) {
+        if (l === null) continue;
+        this.assert(Array.isArray(l), o.name, l);
+        let d = f[a];
+        for (let y of l) {
+          this.assert(y !== null, o.name, null);
+          let m;
+          switch (o.kind) {
+            case "message":
+              m = o.T().internalJsonRead(y, n);
+              break;
+            case "enum":
+              if (m = this.enum(o.T(), y, o.name, n.ignoreUnknownFields), m === !1) continue;
+              break;
+            case "scalar":
+              m = this.scalar(y, o.T, o.L, o.name);
+              break
+          }
+          this.assert(m !== void 0, o.name, l), d.push(m)
+        }
+      } else switch (o.kind) {
+        case "message":
+          if (l === null && o.T().typeName != "google.protobuf.Value") {
+            this.assert(o.oneof === void 0, o.name + " (oneof member)", null);
+            continue
+          }
+          f[a] = o.T().internalJsonRead(l, n, f[a]);
+          break;
+        case "enum":
+          if (l === null) continue;
+          let d = this.enum(o.T(), l, o.name, n.ignoreUnknownFields);
+          if (d === !1) continue;
+          f[a] = d;
+          break;
+        case "scalar":
+          if (l === null) continue;
+          f[a] = this.scalar(l, o.T, o.L, o.name);
+          break
+      }
+    }
+  }
+  enum(e, t, n, i) {
+    if (e[0] == "google.protobuf.NullValue" && h(t === null || t === "NULL_VALUE", `Unable to parse field ${this.info.typeName}#${n}, enum ${e[0]} only accepts null.`), t === null) return 0;
+    switch (typeof t) {
+      case "number":
+        return h(Number.isInteger(t), `Unable to parse field ${this.info.typeName}#${n}, enum can only be integral number, got ${t}.`), t;
+      case "string":
+        let r = t;
+        e[2] && t.substring(0, e[2].length) === e[2] && (r = t.substring(e[2].length));
+        let l = e[1][r];
+        return typeof l > "u" && i ? !1 : (h(typeof l == "number", `Unable to parse field ${this.info.typeName}#${n}, enum ${e[0]} has no value for "${t}".`), l)
+    }
+    h(!1, `Unable to parse field ${this.info.typeName}#${n}, cannot parse enum value from ${typeof t}".`)
+  }
+  scalar(e, t, n, i) {
+    let r;
+    try {
+      switch (t) {
+        case u.DOUBLE:
+        case u.FLOAT:
+          if (e === null) return 0;
+          if (e === "NaN") return Number.NaN;
+          if (e === "Infinity") return Number.POSITIVE_INFINITY;
+          if (e === "-Infinity") return Number.NEGATIVE_INFINITY;
+          if (e === "") {
+            r = "empty string";
+            break
+          }
+          if (typeof e == "string" && e.trim().length !== e.length) {
+            r = "extra whitespace";
+            break
+          }
+          if (typeof e != "string" && typeof e != "number") break;
+          let l = Number(e);
+          if (Number.isNaN(l)) {
+            r = "not a number";
+            break
+          }
+          if (!Number.isFinite(l)) {
+            r = "too large or small";
+            break
+          }
+          return t == u.FLOAT && D(l), l;
+        case u.INT32:
+        case u.FIXED32:
+        case u.SFIXED32:
+        case u.SINT32:
+        case u.UINT32:
+          if (e === null) return 0;
+          let o;
+          if (typeof e == "number" ? o = e : e === "" ? r = "empty string" : typeof e == "string" && (e.trim().length !== e.length ? r = "extra whitespace" : o = Number(e)), o === void 0) break;
+          return t == u.UINT32 ? U(o) : E(o), o;
+        case u.INT64:
+        case u.SFIXED64:
+        case u.SINT64:
+          if (e === null) return N(k.ZERO, n);
+          if (typeof e != "number" && typeof e != "string") break;
+          return N(k.from(e), n);
+        case u.FIXED64:
+        case u.UINT64:
+          if (e === null) return N(R.ZERO, n);
+          if (typeof e != "number" && typeof e != "string") break;
+          return N(R.from(e), n);
+        case u.BOOL:
+          if (e === null) return !1;
+          if (typeof e != "boolean") break;
+          return e;
+        case u.STRING:
+          if (e === null) return "";
+          if (typeof e != "string") {
+            r = "extra whitespace";
+            break
+          }
+          try {
+            encodeURIComponent(e)
+          } catch (a) {
+            a = "invalid UTF8";
+            break
+          }
+          return e;
+        case u.BYTES:
+          if (e === null || e === "") return new Uint8Array(0);
+          if (typeof e != "string") break;
+          return ct(e)
+      }
+    } catch (l) {
+      r = l.message
+    }
+    this.assert(!1, i + (r ? " - " + r : ""), e)
+  }
+};
+var ne = class {
+  constructor(e) {
+    var t;
+    this.fields = (t = e.fields) !== null && t !== void 0 ? t : []
+  }
+  write(e, t) {
+    let n = {},
+      i = e;
+    for (let r of this.fields) {
+      if (!r.oneof) {
+        let f = this.field(r, i[r.localName], t);
+        f !== void 0 && (n[t.useProtoFieldName ? r.name : r.jsonName] = f);
+        continue
+      }
+      let l = i[r.oneof];
+      if (l.oneofKind !== r.localName) continue;
+      let o = r.kind == "scalar" || r.kind == "enum" ? Object.assign(Object.assign({}, t), {
+          emitDefaultValues: !0
+        }) : t,
+        a = this.field(r, l[r.localName], o);
+      h(a !== void 0), n[t.useProtoFieldName ? r.name : r.jsonName] = a
+    }
+    return n
+  }
+  field(e, t, n) {
+    let i;
+    if (e.kind == "map") {
+      h(typeof t == "object" && t !== null);
+      let r = {};
+      switch (e.V.kind) {
+        case "scalar":
+          for (let [a, f] of Object.entries(t)) {
+            let d = this.scalar(e.V.T, f, e.name, !1, !0);
+            h(d !== void 0), r[a.toString()] = d
+          }
+          break;
+        case "message":
+          let l = e.V.T();
+          for (let [a, f] of Object.entries(t)) {
+            let d = this.message(l, f, e.name, n);
+            h(d !== void 0), r[a.toString()] = d
+          }
+          break;
+        case "enum":
+          let o = e.V.T();
+          for (let [a, f] of Object.entries(t)) {
+            h(f === void 0 || typeof f == "number");
+            let d = this.enum(o, f, e.name, !1, !0, n.enumAsInteger);
+            h(d !== void 0), r[a.toString()] = d
+          }
+          break
+      }(n.emitDefaultValues || Object.keys(r).length > 0) && (i = r)
+    } else if (e.repeat) {
+      h(Array.isArray(t));
+      let r = [];
+      switch (e.kind) {
+        case "scalar":
+          for (let a = 0; a < t.length; a++) {
+            let f = this.scalar(e.T, t[a], e.name, e.opt, !0);
+            h(f !== void 0), r.push(f)
+          }
+          break;
+        case "enum":
+          let l = e.T();
+          for (let a = 0; a < t.length; a++) {
+            h(t[a] === void 0 || typeof t[a] == "number");
+            let f = this.enum(l, t[a], e.name, e.opt, !0, n.enumAsInteger);
+            h(f !== void 0), r.push(f)
+          }
+          break;
+        case "message":
+          let o = e.T();
+          for (let a = 0; a < t.length; a++) {
+            let f = this.message(o, t[a], e.name, n);
+            h(f !== void 0), r.push(f)
+          }
+          break
+      }(n.emitDefaultValues || r.length > 0 || n.emitDefaultValues) && (i = r)
+    } else switch (e.kind) {
+      case "scalar":
+        i = this.scalar(e.T, t, e.name, e.opt, n.emitDefaultValues);
+        break;
+      case "enum":
+        i = this.enum(e.T(), t, e.name, e.opt, n.emitDefaultValues, n.enumAsInteger);
+        break;
+      case "message":
+        i = this.message(e.T(), t, e.name, n);
+        break
+    }
+    return i
+  }
+  enum(e, t, n, i, r, l) {
+    if (e[0] == "google.protobuf.NullValue") return !r && !i ? void 0 : null;
+    if (t === void 0) {
+      h(i);
+      return
+    }
+    if (!(t === 0 && !r && !i)) return h(typeof t == "number"), h(Number.isInteger(t)), l || !e[1].hasOwnProperty(t) ? t : e[2] ? e[2] + e[1][t] : e[1][t]
+  }
+  message(e, t, n, i) {
+    return t === void 0 ? i.emitDefaultValues ? null : void 0 : e.internalJsonWrite(t, i)
+  }
+  scalar(e, t, n, i, r) {
+    if (t === void 0) {
+      h(i);
+      return
+    }
+    let l = r || i;
+    switch (e) {
+      case u.INT32:
+      case u.SFIXED32:
+      case u.SINT32:
+        return t === 0 ? l ? 0 : void 0 : (E(t), t);
+      case u.FIXED32:
+      case u.UINT32:
+        return t === 0 ? l ? 0 : void 0 : (U(t), t);
+      case u.FLOAT:
+        D(t);
+      case u.DOUBLE:
+        return t === 0 ? l ? 0 : void 0 : (h(typeof t == "number"), Number.isNaN(t) ? "NaN" : t === Number.POSITIVE_INFINITY ? "Infinity" : t === Number.NEGATIVE_INFINITY ? "-Infinity" : t);
+      case u.STRING:
+        return t === "" ? l ? "" : void 0 : (h(typeof t == "string"), t);
+      case u.BOOL:
+        return t === !1 ? l ? !1 : void 0 : (h(typeof t == "boolean"), t);
+      case u.UINT64:
+      case u.FIXED64:
+        h(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+        let o = R.from(t);
+        return o.isZero() && !l ? void 0 : o.toString();
+      case u.INT64:
+      case u.SFIXED64:
+      case u.SINT64:
+        h(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+        let a = k.from(t);
+        return a.isZero() && !l ? void 0 : a.toString();
+      case u.BYTES:
+        return h(t instanceof Uint8Array), t.byteLength ? dt(t) : l ? "" : void 0
+    }
+  }
+};
+
+function V(s, e = I.STRING) {
+  switch (s) {
+    case u.BOOL:
+      return !1;
+    case u.UINT64:
+    case u.FIXED64:
+      return N(R.ZERO, e);
+    case u.INT64:
+    case u.SFIXED64:
+    case u.SINT64:
+      return N(k.ZERO, e);
+    case u.DOUBLE:
+    case u.FLOAT:
+      return 0;
+    case u.BYTES:
+      return new Uint8Array(0);
+    case u.STRING:
+      return "";
+    default:
+      return 0
+  }
+}
+var re = class {
+  constructor(e) {
+    this.info = e
+  }
+  prepare() {
+    var e;
+    if (!this.fieldNoToField) {
+      let t = (e = this.info.fields) !== null && e !== void 0 ? e : [];
+      this.fieldNoToField = new Map(t.map(n => [n.no, n]))
+    }
+  }
+  read(e, t, n, i) {
+    this.prepare();
+    let r = i === void 0 ? e.len : e.pos + i;
+    for (; e.pos < r;) {
+      let [l, o] = e.tag(), a = this.fieldNoToField.get(l);
+      if (!a) {
+        let m = n.readUnknownField;
+        if (m == "throw") throw new Error(`Unknown field ${l} (wire type ${o}) for ${this.info.typeName}`);
+        let x = e.skip(o);
+        m !== !1 && (m === !0 ? p.onRead : m)(this.info.typeName, t, l, o, x);
+        continue
+      }
+      let f = t,
+        d = a.repeat,
+        y = a.localName;
+      switch (a.oneof && (f = f[a.oneof], f.oneofKind !== y && (f = t[a.oneof] = {
+          oneofKind: y
+        })), a.kind) {
+        case "scalar":
+        case "enum":
+          let m = a.kind == "enum" ? u.INT32 : a.T,
+            x = a.kind == "scalar" ? a.L : void 0;
+          if (d) {
+            let L = f[y];
+            if (o == c.LengthDelimited && m != u.STRING && m != u.BYTES) {
+              let ae = e.uint32() + e.pos;
+              for (; e.pos < ae;) L.push(this.scalar(e, m, x))
+            } else L.push(this.scalar(e, m, x))
+          } else f[y] = this.scalar(e, m, x);
+          break;
+        case "message":
+          if (d) {
+            let L = f[y],
+              ae = a.T().internalBinaryRead(e, e.uint32(), n);
+            L.push(ae)
+          } else f[y] = a.T().internalBinaryRead(e, e.uint32(), n, f[y]);
+          break;
+        case "map":
+          let [T, jt] = this.mapEntry(a, e, n);
+          f[y][T] = jt;
+          break
+      }
+    }
+  }
+  mapEntry(e, t, n) {
+    let i = t.uint32(),
+      r = t.pos + i,
+      l, o;
+    for (; t.pos < r;) {
+      let [a, f] = t.tag();
+      switch (a) {
+        case 1:
+          e.K == u.BOOL ? l = t.bool().toString() : l = this.scalar(t, e.K, I.STRING);
+          break;
+        case 2:
+          switch (e.V.kind) {
+            case "scalar":
+              o = this.scalar(t, e.V.T, e.V.L);
+              break;
+            case "enum":
+              o = t.int32();
+              break;
+            case "message":
+              o = e.V.T().internalBinaryRead(t, t.uint32(), n);
+              break
+          }
+          break;
+        default:
+          throw new Error(`Unknown field ${a} (wire type ${f}) in map entry for ${this.info.typeName}#${e.name}`)
+      }
+    }
+    if (l === void 0) {
+      let a = V(e.K);
+      l = e.K == u.BOOL ? a.toString() : a
+    }
+    if (o === void 0) switch (e.V.kind) {
+      case "scalar":
+        o = V(e.V.T, e.V.L);
+        break;
+      case "enum":
+        o = 0;
+        break;
+      case "message":
+        o = e.V.T().create();
+        break
+    }
+    return [l, o]
+  }
+  scalar(e, t, n) {
+    switch (t) {
+      case u.INT32:
+        return e.int32();
+      case u.STRING:
+        return e.string();
+      case u.BOOL:
+        return e.bool();
+      case u.DOUBLE:
+        return e.double();
+      case u.FLOAT:
+        return e.float();
+      case u.INT64:
+        return N(e.int64(), n);
+      case u.UINT64:
+        return N(e.uint64(), n);
+      case u.FIXED64:
+        return N(e.fixed64(), n);
+      case u.FIXED32:
+        return e.fixed32();
+      case u.BYTES:
+        return e.bytes();
+      case u.UINT32:
+        return e.uint32();
+      case u.SFIXED32:
+        return e.sfixed32();
+      case u.SFIXED64:
+        return N(e.sfixed64(), n);
+      case u.SINT32:
+        return e.sint32();
+      case u.SINT64:
+        return N(e.sint64(), n)
+    }
+  }
+};
+var ie = class {
+  constructor(e) {
+    this.info = e
+  }
+  prepare() {
+    if (!this.fields) {
+      let e = this.info.fields ? this.info.fields.concat() : [];
+      this.fields = e.sort((t, n) => t.no - n.no)
+    }
+  }
+  write(e, t, n) {
+    this.prepare();
+    for (let r of this.fields) {
+      let l, o, a = r.repeat,
+        f = r.localName;
+      if (r.oneof) {
+        let d = e[r.oneof];
+        if (d.oneofKind !== f) continue;
+        l = d[f], o = !0
+      } else l = e[f], o = !1;
+      switch (r.kind) {
+        case "scalar":
+        case "enum":
+          let d = r.kind == "enum" ? u.INT32 : r.T;
+          if (a)
+            if (h(Array.isArray(l)), a == P.PACKED) this.packed(t, d, r.no, l);
+            else
+              for (let y of l) this.scalar(t, d, r.no, y, !0);
+          else l === void 0 ? h(r.opt) : this.scalar(t, d, r.no, l, o || r.opt);
+          break;
+        case "message":
+          if (a) {
+            h(Array.isArray(l));
+            for (let y of l) this.message(t, n, r.T(), r.no, y)
+          } else this.message(t, n, r.T(), r.no, l);
+          break;
+        case "map":
+          h(typeof l == "object" && l !== null);
+          for (let [y, m] of Object.entries(l)) this.mapEntry(t, n, r, y, m);
+          break
+      }
+    }
+    let i = n.writeUnknownFields;
+    i !== !1 && (i === !0 ? p.onWrite : i)(this.info.typeName, e, t)
+  }
+  mapEntry(e, t, n, i, r) {
+    e.tag(n.no, c.LengthDelimited), e.fork();
+    let l = i;
+    switch (n.K) {
+      case u.INT32:
+      case u.FIXED32:
+      case u.UINT32:
+      case u.SFIXED32:
+      case u.SINT32:
+        l = Number.parseInt(i);
+        break;
+      case u.BOOL:
+        h(i == "true" || i == "false"), l = i == "true";
+        break
+    }
+    switch (this.scalar(e, n.K, 1, l, !0), n.V.kind) {
+      case "scalar":
+        this.scalar(e, n.V.T, 2, r, !0);
+        break;
+      case "enum":
+        this.scalar(e, u.INT32, 2, r, !0);
+        break;
+      case "message":
+        this.message(e, t, n.V.T(), 2, r);
+        break
+    }
+    e.join()
+  }
+  message(e, t, n, i, r) {
+    r !== void 0 && (n.internalBinaryWrite(r, e.tag(i, c.LengthDelimited).fork(), t), e.join())
+  }
+  scalar(e, t, n, i, r) {
+    let [l, o, a] = this.scalarInfo(t, i);
+    (!a || r) && (e.tag(n, l), e[o](i))
+  }
+  packed(e, t, n, i) {
+    if (!i.length) return;
+    h(t !== u.BYTES && t !== u.STRING), e.tag(n, c.LengthDelimited), e.fork();
+    let [, r] = this.scalarInfo(t);
+    for (let l = 0; l < i.length; l++) e[r](i[l]);
+    e.join()
+  }
+  scalarInfo(e, t) {
+    let n = c.Varint,
+      i, r = t === void 0,
+      l = t === 0;
+    switch (e) {
+      case u.INT32:
+        i = "int32";
+        break;
+      case u.STRING:
+        l = r || !t.length, n = c.LengthDelimited, i = "string";
+        break;
+      case u.BOOL:
+        l = t === !1, i = "bool";
+        break;
+      case u.UINT32:
+        i = "uint32";
+        break;
+      case u.DOUBLE:
+        n = c.Bit64, i = "double";
+        break;
+      case u.FLOAT:
+        n = c.Bit32, i = "float";
+        break;
+      case u.INT64:
+        l = r || k.from(t).isZero(), i = "int64";
+        break;
+      case u.UINT64:
+        l = r || R.from(t).isZero(), i = "uint64";
+        break;
+      case u.FIXED64:
+        l = r || R.from(t).isZero(), n = c.Bit64, i = "fixed64";
+        break;
+      case u.BYTES:
+        l = r || !t.byteLength, n = c.LengthDelimited, i = "bytes";
+        break;
+      case u.FIXED32:
+        n = c.Bit32, i = "fixed32";
+        break;
+      case u.SFIXED32:
+        n = c.Bit32, i = "sfixed32";
+        break;
+      case u.SFIXED64:
+        l = r || k.from(t).isZero(), n = c.Bit64, i = "sfixed64";
+        break;
+      case u.SINT32:
+        i = "sint32";
+        break;
+      case u.SINT64:
+        l = r || k.from(t).isZero(), i = "sint64";
+        break
+    }
+    return [n, i, r || l]
+  }
+};
+
+function Ot(s) {
+  let e = s.messagePrototype ? Object.create(s.messagePrototype) : Object.defineProperty({}, Q, {
+    value: s
+  });
+  for (let t of s.fields) {
+    let n = t.localName;
+    if (!t.opt)
+      if (t.oneof) e[t.oneof] = {
+        oneofKind: void 0
+      };
+      else if (t.repeat) e[n] = [];
+    else switch (t.kind) {
+      case "scalar":
+        e[n] = V(t.T, t.L);
+        break;
+      case "enum":
+        e[n] = 0;
+        break;
+      case "map":
+        e[n] = {};
+        break
+    }
+  }
+  return e
+}
+
+function g(s, e, t) {
+  let n, i = t,
+    r;
+  for (let l of s.fields) {
+    let o = l.localName;
+    if (l.oneof) {
+      let a = i[l.oneof];
+      if (a?.oneofKind == null) continue;
+      if (n = a[o], r = e[l.oneof], r.oneofKind = a.oneofKind, n == null) {
+        delete r[o];
+        continue
+      }
+    } else if (n = i[o], r = e, n == null) continue;
+    switch (l.repeat && (r[o].length = n.length), l.kind) {
+      case "scalar":
+      case "enum":
+        if (l.repeat)
+          for (let f = 0; f < n.length; f++) r[o][f] = n[f];
+        else r[o] = n;
+        break;
+      case "message":
+        let a = l.T();
+        if (l.repeat)
+          for (let f = 0; f < n.length; f++) r[o][f] = a.create(n[f]);
+        else r[o] === void 0 ? r[o] = a.create(n) : a.mergePartial(r[o], n);
+        break;
+      case "map":
+        switch (l.V.kind) {
+          case "scalar":
+          case "enum":
+            Object.assign(r[o], n);
+            break;
+          case "message":
+            let f = l.V.T();
+            for (let d of Object.keys(n)) r[o][d] = f.create(n[d]);
+            break
+        }
+        break
+    }
+  }
+}
+
+function Dt(s, e, t) {
+  if (e === t) return !0;
+  if (!e || !t) return !1;
+  for (let n of s.fields) {
+    let i = n.localName,
+      r = n.oneof ? e[n.oneof][i] : e[i],
+      l = n.oneof ? t[n.oneof][i] : t[i];
+    switch (n.kind) {
+      case "enum":
+      case "scalar":
+        let o = n.kind == "enum" ? u.INT32 : n.T;
+        if (!(n.repeat ? Et(o, r, l) : Mt(o, r, l))) return !1;
+        break;
+      case "map":
+        if (!(n.V.kind == "message" ? Ut(n.V.T(), se(r), se(l)) : Et(n.V.kind == "enum" ? u.INT32 : n.V.T, se(r), se(l)))) return !1;
+        break;
+      case "message":
+        let a = n.T();
+        if (!(n.repeat ? Ut(a, r, l) : a.equals(r, l))) return !1;
+        break
+    }
+  }
+  return !0
+}
+var se = Object.values;
+
+function Mt(s, e, t) {
+  if (e === t) return !0;
+  if (s !== u.BYTES) return !1;
+  let n = e,
+    i = t;
+  if (n.length !== i.length) return !1;
+  for (let r = 0; r < n.length; r++)
+    if (n[r] != i[r]) return !1;
+  return !0
+}
+
+function Et(s, e, t) {
+  if (e.length !== t.length) return !1;
+  for (let n = 0; n < e.length; n++)
+    if (!Mt(s, e[n], t[n])) return !1;
+  return !0
+}
+
+function Ut(s, e, t) {
+  if (e.length !== t.length) return !1;
+  for (let n = 0; n < e.length; n++)
+    if (!s.equals(e[n], t[n])) return !1;
+  return !0
+}
+var At = Object.getOwnPropertyDescriptors(Object.getPrototypeOf({})),
+  Zt = At[Q] = {},
+  w = class {
+    constructor(e, t, n) {
+      this.defaultCheckDepth = 16, this.typeName = e, this.fields = t.map(xt), this.options = n ?? {}, Zt.value = this, this.messagePrototype = Object.create(null, At), this.refTypeCheck = new ee(this), this.refJsonReader = new te(this), this.refJsonWriter = new ne(this), this.refBinReader = new re(this), this.refBinWriter = new ie(this)
+    }
+    create(e) {
+      let t = Ot(this);
+      return e !== void 0 && g(this, t, e), t
+    }
+    clone(e) {
+      let t = this.create();
+      return g(this, t, e), t
+    }
+    equals(e, t) {
+      return Dt(this, e, t)
+    }
+    is(e, t = this.defaultCheckDepth) {
+      return this.refTypeCheck.is(e, t, !1)
+    }
+    isAssignable(e, t = this.defaultCheckDepth) {
+      return this.refTypeCheck.is(e, t, !0)
+    }
+    mergePartial(e, t) {
+      g(this, e, t)
+    }
+    fromBinary(e, t) {
+      let n = gt(t);
+      return this.internalBinaryRead(n.readerFactory(e), e.byteLength, n)
+    }
+    fromJson(e, t) {
+      return this.internalJsonRead(e, It(t))
+    }
+    fromJsonString(e, t) {
+      let n = JSON.parse(e);
+      return this.fromJson(n, t)
+    }
+    toJson(e, t) {
+      return this.internalJsonWrite(e, Nt(t))
+    }
+    toJsonString(e, t) {
+      var n;
+      let i = this.toJson(e, t);
+      return JSON.stringify(i, null, (n = t?.prettySpaces) !== null && n !== void 0 ? n : 0)
+    }
+    toBinary(e, t) {
+      let n = kt(t);
+      return this.internalBinaryWrite(e, n.writerFactory(), n).finish()
+    }
+    internalJsonRead(e, t, n) {
+      if (e !== null && typeof e == "object" && !Array.isArray(e)) {
+        let i = n ?? this.create();
+        return this.refJsonReader.read(e, i, t), i
+      }
+      throw new Error(`Unable to parse message ${this.typeName} from JSON ${K(e)}.`)
+    }
+    internalJsonWrite(e, t) {
+      return this.refJsonWriter.write(e, t)
+    }
+    internalBinaryWrite(e, t, n) {
+      return this.refBinWriter.write(e, t, n), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create();
+      return this.refBinReader.read(e, r, n, t), r
+    }
+  };
+var Ft = (t => (t[t.TAB_NONE = 0] = "TAB_NONE", t[t.TAB_INTRODUCTION = 1] = "TAB_INTRODUCTION", t))(Ft || {}),
+  Ve = (a => (a[a.UNKNOWN = 0] = "UNKNOWN", a[a.UGC_HEADLINE = 3] = "UGC_HEADLINE", a[a.ACTIVITY = 18] = "ACTIVITY", a[a.RELATED_RECOMMEND = 28] = "RELATED_RECOMMEND", a[a.PAY_BAR = 29] = "PAY_BAR", a[a.SPECIALTAG = 37] = "SPECIALTAG", a[a.MERCHANDISE = 55] = "MERCHANDISE", a[a.VIDEO_MENTIONS = 63] = "VIDEO_MENTIONS", a))(Ve || {}),
+  Le = (o => (o[o.CARD_TYPE_UNKNOWN = 0] = "CARD_TYPE_UNKNOWN", o[o.AV = 1] = "AV", o[o.GAME = 4] = "GAME", o[o.CM_TYPE = 5] = "CM_TYPE", o[o.LIVE = 6] = "LIVE", o[o.AI_RECOMMEND = 7] = "AI_RECOMMEND", o[o.COURSE = 11] = "COURSE", o))(Le || {}),
+  Te = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ViewReply", [{
+        no: 3,
+        name: "req_user",
+        kind: "message",
+        T: () => be
+      }, {
+        no: 5,
+        name: "tab",
+        kind: "message",
+        T: () => ge
+      }, {
+        no: 7,
+        name: "cm",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 3:
+            r.reqUser = be.internalBinaryRead(e, e.uint32(), n, r.reqUser);
+            break;
+          case 5:
+            r.tab = ge.internalBinaryRead(e, e.uint32(), n, r.tab);
+            break;
+          case 7:
+            r.cm = e.bytes();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.reqUser && be.internalBinaryWrite(e.reqUser, t.tag(3, c.LengthDelimited).fork(), n).join(), e.tab && ge.internalBinaryWrite(e.tab, t.tag(5, c.LengthDelimited).fork(), n).join(), e.cm !== void 0 && t.tag(7, c.LengthDelimited).bytes(e.cm);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Ce = new Te,
+  Oe = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ReqUser", [{
+        no: 7,
+        name: "elec_plus_btn",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 7:
+            r.elecPlusBtn = e.bytes();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.elecPlusBtn !== void 0 && t.tag(7, c.LengthDelimited).bytes(e.elecPlusBtn);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  be = new Oe,
+  Ee = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Tab", [{
+        no: 1,
+        name: "tab_module",
+        kind: "message",
+        repeat: 2,
+        T: () => we
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.tabModule = [], e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.tabModule.push(we.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let r = 0; r < e.tabModule.length; r++) we.internalBinaryWrite(e.tabModule[r], t.tag(1, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  ge = new Ee,
+  Ue = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.TabModule", [{
+        no: 1,
+        name: "tab_type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.TabType", Ft]
+      }, {
+        no: 2,
+        name: "introduction",
+        kind: "message",
+        oneof: "tab",
+        T: () => ke
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.tabType = 0, t.tab = {
+        oneofKind: void 0
+      }, e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.tabType = e.int32();
+            break;
+          case 2:
+            r.tab = {
+              oneofKind: "introduction",
+              introduction: ke.internalBinaryRead(e, e.uint32(), n, r.tab.introduction)
+            };
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.tabType !== 0 && t.tag(1, c.Varint).int32(e.tabType), e.tab.oneofKind === "introduction" && ke.internalBinaryWrite(e.tab.introduction, t.tag(2, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  we = new Ue,
+  De = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.IntroductionTab", [{
+        no: 2,
+        name: "modules",
+        kind: "message",
+        repeat: 2,
+        T: () => Re
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.modules = [], e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 2:
+            r.modules.push(Re.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let r = 0; r < e.modules.length; r++) Re.internalBinaryWrite(e.modules[r], t.tag(2, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  ke = new De,
+  Me = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Module", [{
+        no: 1,
+        name: "type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.ModuleType", Ve]
+      }, {
+        no: 5,
+        name: "head_line",
+        kind: "message",
+        oneof: "data",
+        T: () => Be
+      }, {
+        no: 22,
+        name: "relates",
+        kind: "message",
+        oneof: "data",
+        T: () => Ie
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.type = 0, t.data = {
+        oneofKind: void 0
+      }, e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.type = e.int32();
+            break;
+          case 5:
+            r.data = {
+              oneofKind: "headLine",
+              headLine: Be.internalBinaryRead(e, e.uint32(), n, r.data.headLine)
+            };
+            break;
+          case 22:
+            r.data = {
+              oneofKind: "relates",
+              relates: Ie.internalBinaryRead(e, e.uint32(), n, r.data.relates)
+            };
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, c.Varint).int32(e.type), e.data.oneofKind === "headLine" && Be.internalBinaryWrite(e.data.headLine, t.tag(5, c.LengthDelimited).fork(), n).join(), e.data.oneofKind === "relates" && Ie.internalBinaryWrite(e.data.relates, t.tag(22, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Re = new Me,
+  Ae = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Headline", [{
+        no: 1,
+        name: "label",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.label = e.bytes();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.label !== void 0 && t.tag(1, c.LengthDelimited).bytes(e.label);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Be = new Ae,
+  Fe = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Relates", [{
+        no: 1,
+        name: "cards",
+        kind: "message",
+        repeat: 2,
+        T: () => Ne
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.cards = [], e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.cards.push(Ne.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let r = 0; r < e.cards.length; r++) Ne.internalBinaryWrite(e.cards[r], t.tag(1, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Ie = new Fe,
+  Se = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.RelateCard", [{
+        no: 1,
+        name: "relate_card_type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.RelateCardType", Le]
+      }, {
+        no: 11,
+        name: "cm_stock",
+        kind: "scalar",
+        T: 12
+      }, {
+        no: 12,
+        name: "basic_info",
+        kind: "message",
+        T: () => xe
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.relateCardType = 0, t.cmStock = new Uint8Array(0), e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.relateCardType = e.int32();
+            break;
+          case 11:
+            r.cmStock = e.bytes();
+            break;
+          case 12:
+            r.basicInfo = xe.internalBinaryRead(e, e.uint32(), n, r.basicInfo);
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.relateCardType !== 0 && t.tag(1, c.Varint).int32(e.relateCardType), e.cmStock.length && t.tag(11, c.LengthDelimited).bytes(e.cmStock), e.basicInfo && xe.internalBinaryWrite(e.basicInfo, t.tag(12, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Ne = new Se,
+  Pe = class extends w {
+    constructor() {
+      super("bilibili.app.viewunite.v1.CardBasicInfo", [{
+        no: 6,
+        name: "unique_id",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.uniqueId = "", e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 6:
+            r.uniqueId = e.string();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.uniqueId !== "" && t.tag(6, c.LengthDelimited).string(e.uniqueId);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  xe = new Pe;
+var ve = (t => (t[t.NONE_TYPE = 0] = "NONE_TYPE", t[t.VIP_GRADUAL_COLOR = 60001] = "VIP_GRADUAL_COLOR", t))(ve || {});
+var $e = class extends w {
+    constructor() {
+      super("bilibili.community.service.dm.v1.DmSegMobileReq", [{
+        no: 1,
+        name: "pid",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 2,
+        name: "oid",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 3,
+        name: "type",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 4,
+        name: "segment_index",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 6,
+        name: "ps",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 7,
+        name: "pe",
+        kind: "scalar",
+        T: 3
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.pid = "0", t.oid = "0", t.type = 0, t.segmentIndex = "0", t.ps = "0", t.pe = "0", e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.pid = e.int64().toString();
+            break;
+          case 2:
+            r.oid = e.int64().toString();
+            break;
+          case 3:
+            r.type = e.int32();
+            break;
+          case 4:
+            r.segmentIndex = e.int64().toString();
+            break;
+          case 6:
+            r.ps = e.int64().toString();
+            break;
+          case 7:
+            r.pe = e.int64().toString();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.pid !== "0" && t.tag(1, c.Varint).int64(e.pid), e.oid !== "0" && t.tag(2, c.Varint).int64(e.oid), e.type !== 0 && t.tag(3, c.Varint).int32(e.type), e.segmentIndex !== "0" && t.tag(4, c.Varint).int64(e.segmentIndex), e.ps !== "0" && t.tag(6, c.Varint).int64(e.ps), e.pe !== "0" && t.tag(7, c.Varint).int64(e.pe);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  St = new $e,
+  je = class extends w {
+    constructor() {
+      super("bilibili.community.service.dm.v1.DmSegMobileReply", [{
+        no: 1,
+        name: "elems",
+        kind: "message",
+        repeat: 2,
+        T: () => We
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.elems = [], e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.elems.push(We.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let r = 0; r < e.elems.length; r++) We.internalBinaryWrite(e.elems[r], t.tag(1, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  _e = new je,
+  qe = class extends w {
+    constructor() {
+      super("bilibili.community.service.dm.v1.DanmakuElem", [{
+        no: 1,
+        name: "id",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 2,
+        name: "progress",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 3,
+        name: "mode",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 4,
+        name: "fontsize",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 5,
+        name: "color",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 6,
+        name: "mid_hash",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 7,
+        name: "content",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 8,
+        name: "ctime",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 9,
+        name: "weight",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 10,
+        name: "action",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 11,
+        name: "pool",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 12,
+        name: "id_str",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 13,
+        name: "attr",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 22,
+        name: "animation",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 23,
+        name: "extra",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 24,
+        name: "colorful",
+        kind: "enum",
+        T: () => ["bilibili.community.service.dm.v1.DmColorfulType", ve]
+      }, {
+        no: 25,
+        name: "type",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 26,
+        name: "oid",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 27,
+        name: "dm_from",
+        kind: "scalar",
+        T: 5
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.id = "0", t.progress = 0, t.mode = 0, t.fontsize = 0, t.color = 0, t.midHash = "", t.content = "", t.ctime = "0", t.weight = 0, t.action = "", t.pool = 0, t.idStr = "", t.attr = 0, t.animation = "", t.extra = "", t.colorful = 0, t.type = 0, t.oid = "0", t.dmFrom = 0, e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.id = e.int64().toString();
+            break;
+          case 2:
+            r.progress = e.int32();
+            break;
+          case 3:
+            r.mode = e.int32();
+            break;
+          case 4:
+            r.fontsize = e.int32();
+            break;
+          case 5:
+            r.color = e.int32();
+            break;
+          case 6:
+            r.midHash = e.string();
+            break;
+          case 7:
+            r.content = e.string();
+            break;
+          case 8:
+            r.ctime = e.int64().toString();
+            break;
+          case 9:
+            r.weight = e.int32();
+            break;
+          case 10:
+            r.action = e.string();
+            break;
+          case 11:
+            r.pool = e.int32();
+            break;
+          case 12:
+            r.idStr = e.string();
+            break;
+          case 13:
+            r.attr = e.int32();
+            break;
+          case 22:
+            r.animation = e.string();
+            break;
+          case 23:
+            r.extra = e.string();
+            break;
+          case 24:
+            r.colorful = e.int32();
+            break;
+          case 25:
+            r.type = e.int32();
+            break;
+          case 26:
+            r.oid = e.int64().toString();
+            break;
+          case 27:
+            r.dmFrom = e.int32();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.id !== "0" && t.tag(1, c.Varint).int64(e.id), e.progress !== 0 && t.tag(2, c.Varint).int32(e.progress), e.mode !== 0 && t.tag(3, c.Varint).int32(e.mode), e.fontsize !== 0 && t.tag(4, c.Varint).int32(e.fontsize), e.color !== 0 && t.tag(5, c.Varint).int32(e.color), e.midHash !== "" && t.tag(6, c.LengthDelimited).string(e.midHash), e.content !== "" && t.tag(7, c.LengthDelimited).string(e.content), e.ctime !== "0" && t.tag(8, c.Varint).int64(e.ctime), e.weight !== 0 && t.tag(9, c.Varint).int32(e.weight), e.action !== "" && t.tag(10, c.LengthDelimited).string(e.action), e.pool !== 0 && t.tag(11, c.Varint).int32(e.pool), e.idStr !== "" && t.tag(12, c.LengthDelimited).string(e.idStr), e.attr !== 0 && t.tag(13, c.Varint).int32(e.attr), e.animation !== "" && t.tag(22, c.LengthDelimited).string(e.animation), e.extra !== "" && t.tag(23, c.LengthDelimited).string(e.extra), e.colorful !== 0 && t.tag(24, c.Varint).int32(e.colorful), e.type !== 0 && t.tag(25, c.Varint).int32(e.type), e.oid !== "0" && t.tag(26, c.Varint).int64(e.oid), e.dmFrom !== 0 && t.tag(27, c.Varint).int32(e.dmFrom);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  We = new qe;
+var Qe = (a => (a[a.UNKNOWN = 0] = "UNKNOWN", a[a.OGV_GRADE = 1] = "OGV_GRADE", a[a.UP_PROTECTION = 2] = "UP_PROTECTION", a[a.CM = 3] = "CM", a[a.UP_SELECTION = 4] = "UP_SELECTION", a[a.OPERATION = 5] = "OPERATION", a[a.VOTE = 6] = "VOTE", a[a.ESPORTS_GRADE = 7] = "ESPORTS_GRADE", a))(Qe || {}),
+  Xe = class extends w {
+    constructor() {
+      super("bilibili.main.community.reply.v1.MainListReply", [{
+        no: 11,
+        name: "cm",
+        kind: "scalar",
+        opt: !0,
+        T: 12
+      }, {
+        no: 14,
+        name: "top_replies",
+        kind: "message",
+        repeat: 2,
+        T: () => Ke
+      }, {
+        no: 27,
+        name: "mixed_cards",
+        kind: "scalar",
+        repeat: 2,
+        T: 12
+      }, {
+        no: 28,
+        name: "subject_top_cards",
+        kind: "message",
+        repeat: 2,
+        T: () => Ge
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.topReplies = [], t.mixedCards = [], t.subjectTopCards = [], e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 11:
+            r.cm = e.bytes();
+            break;
+          case 14:
+            r.topReplies.push(Ke.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 27:
+            r.mixedCards.push(e.bytes());
+            break;
+          case 28:
+            r.subjectTopCards.push(Ge.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cm !== void 0 && t.tag(11, c.LengthDelimited).bytes(e.cm);
+      for (let r = 0; r < e.topReplies.length; r++) Ke.internalBinaryWrite(e.topReplies[r], t.tag(14, c.LengthDelimited).fork(), n).join();
+      for (let r = 0; r < e.mixedCards.length; r++) t.tag(27, c.LengthDelimited).bytes(e.mixedCards[r]);
+      for (let r = 0; r < e.subjectTopCards.length; r++) Ge.internalBinaryWrite(e.subjectTopCards[r], t.tag(28, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  et = new Xe,
+  He = class extends w {
+    constructor() {
+      super("bilibili.main.community.reply.v1.ReplyInfo", [{
+        no: 12,
+        name: "content",
+        kind: "message",
+        T: () => Je
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 12:
+            r.content = Je.internalBinaryRead(e, e.uint32(), n, r.content);
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.content && Je.internalBinaryWrite(e.content, t.tag(12, c.LengthDelimited).fork(), n).join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Ke = new He,
+  Ye = class extends w {
+    constructor() {
+      super("bilibili.main.community.reply.v1.Content", [{
+        no: 1,
+        name: "message",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 5,
+        name: "urls",
+        kind: "map",
+        K: 9,
+        V: {
+          kind: "message",
+          T: () => oe
+        }
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.message = "", t.urls = {}, e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.message = e.string();
+            break;
+          case 5:
+            this.binaryReadMap5(r.urls, e, n);
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    binaryReadMap5(e, t, n) {
+      let i = t.uint32(),
+        r = t.pos + i,
+        l, o;
+      for (; t.pos < r;) {
+        let [a, f] = t.tag();
+        switch (a) {
+          case 1:
+            l = t.string();
+            break;
+          case 2:
+            o = oe.internalBinaryRead(t, t.uint32(), n);
+            break;
+          default:
+            throw new globalThis.Error("unknown map entry field for bilibili.main.community.reply.v1.Content.urls")
+        }
+      }
+      e[l ?? ""] = o ?? oe.create()
+    }
+    internalBinaryWrite(e, t, n) {
+      e.message !== "" && t.tag(1, c.LengthDelimited).string(e.message);
+      for (let r of globalThis.Object.keys(e.urls)) t.tag(5, c.LengthDelimited).fork().tag(1, c.LengthDelimited).string(r), t.tag(2, c.LengthDelimited).fork(), oe.internalBinaryWrite(e.urls[r], t, n), t.join().join();
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Je = new Ye,
+  Ze = class extends w {
+    constructor() {
+      super("bilibili.main.community.reply.v1.Url", [{
+        no: 1,
+        name: "title",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 5,
+        name: "app_name",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 6,
+        name: "app_package_name",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.title = "", t.appName = "", t.appPackageName = "", e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.title = e.string();
+            break;
+          case 5:
+            r.appName = e.string();
+            break;
+          case 6:
+            r.appPackageName = e.string();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.title !== "" && t.tag(1, c.LengthDelimited).string(e.title), e.appName !== "" && t.tag(5, c.LengthDelimited).string(e.appName), e.appPackageName !== "" && t.tag(6, c.LengthDelimited).string(e.appPackageName);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  oe = new Ze,
+  ze = class extends w {
+    constructor() {
+      super("bilibili.main.community.reply.v1.SubjectTopCard", [{
+        no: 1,
+        name: "type",
+        kind: "enum",
+        T: () => ["bilibili.main.community.reply.v1.Type", Qe]
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.type = 0, e !== void 0 && g(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, i) {
+      let r = i ?? this.create(),
+        l = e.pos + t;
+      for (; e.pos < l;) {
+        let [o, a] = e.tag();
+        switch (o) {
+          case 1:
+            r.type = e.int32();
+            break;
+          default:
+            let f = n.readUnknownField;
+            if (f === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${a}) for ${this.typeName}`);
+            let d = e.skip(a);
+            f !== !1 && (f === !0 ? p.onRead : f)(this.typeName, r, o, a, d)
+        }
+      }
+      return r
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, c.Varint).int32(e.type);
+      let i = n.writeUnknownFields;
+      return i !== !1 && (i == !0 ? p.onWrite : i)(this.typeName, e, t), t
+    }
+  },
+  Ge = new ze;
+
+function Pt(s, e, t = "") {
+  return t = t !== "0" ? t : "", s.fetch({
+    method: "get",
+    url: `https://bsbsb.top/api/skipSegments?videoID=${e}&cid=${t}&category=sponsor`,
+    headers: {
+      origin: "https://github.com/kokoryh/Sparkle/blob/master/release/surge/module/bilibili.sgmodule",
+      "x-ext-version": "1.0.0"
+    },
+    timeout: 3
+  })
+}
+var zt = () => {
+    let s = [18, 29, 37, 55, 63];
+    return e => s.includes(e.type) ? !1 : (e.type === 3 && e.data.oneofKind === "headLine" ? e.data.headLine.label = void 0 : e.type === 28 && e.data.oneofKind === "relates" && (e.data.relates.cards = Qt(e.data.relates.cards)), !0)
+  },
+  Vt = (s, e) => {
+    let t = Ce.fromBinary(s.response.bodyBytes);
+    return t.cm = void 0, t.reqUser && (t.reqUser.elecPlusBtn = void 0), t.tab?.tabModule.forEach(n => {
+      n.tab.oneofKind === "introduction" && (n.tab.introduction.modules = n.tab.introduction.modules.filter(zt()))
+    }), s.response.bodyBytes = Ce.toBinary(t), e()
+  };
+
+function Qt(s) {
+  let e = [4, 5, 6, 7, 11];
+  return s.filter(t => !e.includes(t.relateCardType) && !t.cmStock.length && !t.basicInfo?.uniqueId)
+}
+var Lt = (s, e) => {
+  let {
+    purifyComment: t
+  } = s.argument, n = et.fromBinary(s.response.bodyBytes);
+  n.cm = void 0, n.mixedCards.length = 0;
+  let i = [3, 5];
+  if (n.subjectTopCards = n.subjectTopCards.filter(r => !i.includes(r.type)), t) {
+    let r = /https:\/\/b23\.tv\/(?:cm|mall)/,
+      l = /淘宝|某宝|天猫|京东|狗东|拼多多|饿了么|美团|转转|妙界|神气小鹿/;
+    n.topReplies = n.topReplies.filter(o => {
+      let a = o.content?.urls || {},
+        f = o.content?.message || "";
+      return !Object.keys(a).some(d => r.test(d)) && !r.test(f) && !l.test(f)
+    })
+  }
+  return s.response.bodyBytes = et.toBinary(n), e()
+};
+var tt = async (s, e) => {
+  let {
+    headers: t,
+    bodyBytes: n,
+    h2_trailers: i
+  } = await Wt(s);
+  return s.response.headers = t, s.response.bodyBytes = n, s.response.h2_trailers = i, e()
+}, Ct = async (s, e) => {
+  let t = s.request.bodyBytes,
+    n = t[0] ? W(t.subarray(5)) : t.subarray(5),
+    i = St.fromBinary(n);
+  i.type !== 1 && ue();
+  let {
+    pid: r,
+    oid: l
+  } = i, o = le(r), [{
+    headers: a,
+    bodyBytes: f,
+    h2_trailers: d
+  }, y] = await Promise.all([Wt(s, 1), en(s, o, l)]);
+  if (s.response.headers = a, s.response.bodyBytes = f, s.response.h2_trailers = d, y.length) return s.state.segments = y, e()
+};
+async function Wt(s, e = 2) {
+  let {
+    method: t,
+    url: n,
+    headers: i,
+    bodyBytes: r
+  } = s.request, l = new URL(n), o = ["grpc.biliapi.net", "app.bilibili.com"], a = o.indexOf(l.hostname), f = Math.min(a + e, o.length);
+  for (let d = a; d < f; d++) {
+    l.hostname = o[d];
+    let y = {
+      method: t,
+      url: l.toString(),
+      headers: i,
+      body: r,
+      timeout: 3
+    };
+    try {
+      let m = await s.fetch(y);
+      if (m.status === 200 && m.bodyBytes) return m;
+      B.info("[Bilibili] Invalid response", {
+        method: y.method,
+        url: y.url,
+        status: m.status,
+        headers: m.headers,
+        body: m.bodyBytes
+      })
+    } catch (m) {
+      B.info("[Bilibili]", m, {
+        method: y.method,
+        url: y.url
+      })
+    }
+  }
+  B.error("[Bilibili] All hosts failed", {
+    method: s.method,
+    url: s.request.url
+  }), ue(1)
+}
+async function en(s, e, t) {
+  try {
+    let {
+      status: n,
+      body: i
+    } = await Pt(s, e, t);
+    return B.debug("[SponsorBlock]", {
+      videoId: e,
+      status: n,
+      body: i
+    }), n !== 200 || !i || i === "[]" ? [] : tn(i)
+  } catch (n) {
+    return B.info("[SponsorBlock]", n), []
+  }
+}
+
+function tn(s) {
+  return JSON.parse(s).reduce((e, {
+    actionType: t,
+    segment: n
+  }) => (t === "skip" && n[1] - n[0] >= 8 && e.push(n), e), [])
+}
+var $t = (s, e) => {
+  let t = _e.fromBinary(s.response.bodyBytes);
+  return t.elems.push(...nn(s.state.segments)), s.response.bodyBytes = _e.toBinary(t), e()
+};
+
+function nn(s) {
+  return s.map((t, n) => {
+    let i = String(n + 1),
+      r = Math.floor(t[0] * 1e3) + 2e3,
+      l = Math.floor(t[1] * 1e3);
+    return {
+      id: i,
+      progress: r,
+      mode: 5,
+      fontsize: 50,
+      color: 16777215,
+      midHash: "1948dd5d",
+      content: "\u7A7A\u6307\u90E8\u5DF2\u5C31\u4F4D",
+      ctime: "1735660800",
+      weight: 11,
+      action: `airborne:${l}`,
+      pool: 0,
+      idStr: i,
+      attr: 1310724,
+      animation: "",
+      extra: "",
+      colorful: 0,
+      type: 1,
+      oid: "212364987",
+      dmFrom: 1
+    }
+  })
+}
+var M = new _({
+  matchPath: ft
+});
+M.post("v1.DM/DmSegMobile", Ct, v, $t);
+M.post("viewunite.v1.View/View", tt, v, Vt);
+M.post("v1.Reply/MainList", tt, v, Lt);
+var nt = new q;
+nt.use(st).use(lt).use(at).use(M.routes()).use(M.routeNotMatched());
+nt.run();
```
</details>

**12306_remove_ads.js**（新增） · +55 / -0

<details>
<summary>展开差异（+55 / -0）</summary>

```diff
@@ -0,0 +1,55 @@
+/*
+引用地址https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/header.js
+*/
+// 2024-11-24 18:15
+
+const url = $request.url;
+const header = $request.headers;
+const contype = header["content-type"];
+const headopt = header["operation-type"];
+
+if (url.includes("/mobile.12306.cn/otsmobile/app/mgs/")) {
+  // 12306页面内容
+  const list12306 = [
+    // "com.cars.otsmobile.bangbangSafe.deciveInfo", // 设备序列号
+    // "com.cars.otsmobile.checkLoginStatus", // 登录信息
+    // "com.cars.otsmobile.city",
+    // "com.cars.otsmobile.initCountry",
+    // "com.cars.otsmobile.initNewSysCache",
+    // "com.cars.otsmobile.initProvince",
+    "com.cars.otsmobile.integration.activityBanner", // 活动横幅
+    "com.cars.otsmobile.memberInfo.getMemberQa", // 铁路会员 常见问题
+    // "com.cars.otsmobile.memberInfo.integrationHomeInit", // 铁路会员 会员信息
+    // "com.cars.otsmobile.newHomePage.getWeatherByStationCode", // 天气信息
+    "com.cars.otsmobile.newHomePage.initData", // 热门资讯
+    "com.cars.otsmobile.newHomePageBussData", // 商品信息流
+    // "com.cars.otsmobile.newHomePageRefresh",
+    "com.cars.otsmobile.paySuccBuss.bussEntryShow" // 商业推广
+    // "com.cars.otsmobile.travelPage.initData", // 出行服务
+  ];
+  if (list12306?.includes(headopt)) {
+    $done();
+  } else {
+    $done({});
+  }
+} else if (url.includes("/mobilepaas.abchina.com.cn:441/mgw")) {
+  // 中国农业银行开屏广告
+  const listbankabc = [
+    "com.bankabc.recommendcenter.homepage.gethpadverinfo",
+    "com.abchina.mbank.common.homepage.getStartParam"
+  ];
+  if (listbankabc?.includes(headopt)) {
+    $done();
+  } else {
+    $done({});
+  }
+} else if (url.includes("/sec.sginput.qq.com/q")) {
+  // 搜狗输入法候选词推广
+  if (contype === "application/octet-stream") {
+    $done();
+  } else {
+    $done({});
+  }
+} else {
+  $done({});
+}
```
</details>

**AppStoreAPI.js**（新增） · +1216 / -0

<details>
<summary>展开差异（+1216 / -0）</summary>

```diff
@@ -0,0 +1,1216 @@
+// 模块导入工具类
+class $ {
+  static async imports(...input) {
+    return await Promise.all(input.map((i) => this.import(...i)));
+  }
+
+  static async import(...args) {
+    const url = this.#cdn(args.pop());
+    const rule = args[0];
+
+    try {
+      const module = await import(url);
+      const exp = "default" in module ? module.default : module;
+      const expName = typeof exp.name === "string" ? exp.name : "default";
+      this.#mountFunction(rule, exp, expName);
+      console.log(`✅ ${url} 加载成功`);
+    } catch (error) {
+      console.log(`❌ 模块加载失败: ${url}`, error);
+      throw error;
+    }
+  }
+  static #cdn(path) {
+    const {
+      host
+    } = new URL(path);
+    if (!host.includes("github")) return path;
+    return path
+      .replace(host, `fastly.jsdelivr.net/gh`)
+      .replace(/refs.+(?=main)/, "")
+      .replace(/\/blob\//, "@")
+      .replace(/\/main/, "@main")
+      .replace(/\/master/, "@master");
+  }
+  static #mountFunction(rule, exp, expName, depth = 0) {
+    if (typeof exp === "object" && depth === 0) {
+      if (typeof rule === "string" && rule.includes("* as"))
+        return (this[rule.split(" ").at(-1)] = exp);
+
+      Object.entries(exp).forEach(([k, v]) => {
+        this.#mountFunction(rule, v, k, depth + 1);
+      });
+    } else if (!rule) {
+      this[expName] = exp;
+    } else if (typeof rule === "string") {
+      this[rule.split(" ").at(-1)] = exp;
+    } else if (typeof rule === "function") {
+      const result = rule({
+        name: expName,
+        fn: exp
+      });
+      result.stop || (this[result.name ?? expName] = result.fn ?? exp);
+    } else if (Array.isArray(rule)) {
+      rule.forEach((n) => {
+        if (n.includes(expName)) this[n.split(" ").at(-1)] = exp;
+      });
+    }
+  }
+}
+// LRU缓存类
+class LRUCache {
+  #cache;
+  constructor(capacity, cache) {
+    this.capacity = capacity;
+    this.#cache = new Map(cache || []);
+  }
+
+  has(key) {
+    return this.#cache.has(key);
+  }
+
+  get(key) {
+    if (!this.#cache.has(key)) return;
+    const value = this.#cache.get(key);
+    this.#cache.delete(key);
+    this.#cache.set(key, value);
+    return value;
+  }
+
+  put(key, value) {
+    if (this.#cache.has(key)) {
+      this.#cache.delete(key);
+    } else if (this.#cache.size >= this.capacity) {
+      this.#cache.delete(this.#cache.keys().next().value);
+    }
+
+    this.#cache.set(key, value);
+  }
+
+  toArray() {
+    return [...this.#cache.entries()];
+  }
+}
+// 自定义错误类
+class CustomError extends Error {
+  constructor(...args) {
+    super(args.pop());
+    if (args[0]) this.name = args[0] + "Error";
+  }
+}
+// 生成虚拟GUID·缓存Mac地址
+const getMAc = (key) => {
+  const generateHexPair = () =>
+    Math.floor(Math.random() * 256)
+    .toString(16)
+    .padStart(2, "0");
+
+  let uniqueId = $.cache.get(key);
+
+  if (!uniqueId) {
+    uniqueId = Array.from({
+        length: 6
+      }, generateHexPair)
+      .join("")
+      .toUpperCase();
+
+    $.cache.set(key, uniqueId);
+  }
+
+  return uniqueId;
+};
+// 计算容量
+const formatSize = (size, unit = "B") => {
+  const units = ["B", "KB", "MB", "GB", "TB", "PB"];
+  const currentIndex = Math.max(0, units.indexOf(unit.toUpperCase()));
+  let bytes = size * 1024 ** currentIndex;
+  let unitIndex = 0;
+  while (bytes >= 1024 && unitIndex < units.length - 1) {
+    bytes /= 1024;
+    unitIndex++;
+  }
+  const formattedSize =
+    bytes < 10 ?
+    bytes.toFixed(2) :
+    bytes < 100 ?
+    bytes.toFixed(1) :
+    Math.round(bytes).toString();
+  return `${formattedSize} ${units[unitIndex]}`;
+};
+
+//今天的日期
+const today = new Date().toISOString().split("T")[0];
+
+// 共享状态·全局配置
+const sharedState = {
+  GUID: "AppleMac",
+  LOGIN_KEY: "AppleLogin",
+  VERSION_KEY: "AppVersions",
+  MAX_APP_CACHE: 50,
+  CONCURRENCY_CONFIG: {
+    concurrencyLimit: 5,
+    maxRetry: 2,
+    waitTime: 0.5,
+  },
+};
+
+/**
+ * 第三方服务抽象基类
+ * 提供通用的接口发现和数据获取能力
+ * @description 为所有第三方服务提供统一的基础功能
+ */
+const ThirdPartyService = class {
+  /**
+   * 抽象属性：子类必须实现的类型标识
+   * @returns {string} 服务类型标识
+   */
+  static get type() {
+    throw new Error(
+      `抽象属性 type 定义接口类型 必须在子类 ${this.name} 中实现`
+    );
+  }
+
+  /**
+   * 获取所有可用的第三方接口列表
+   * 接口命名规范：_get + InterfacesName + type
+   * @description 返回当前支持的所有第三方接口标识符
+   * @param {number} [limit=Number.MAX_SAFE_INTEGER] - 限制返回的接口数量，默认返回所有接口
+   * @returns {Array<string>} - 可用的第三方接口标识符数组
+   */
+  static getAvailableInterfaces(limit = Number.MAX_SAFE_INTEGER) {
+    const methods = Object.getOwnPropertyNames(this);
+    const excludeMethod = `_getApp${this.type}List`;
+    const regex = new RegExp(`^_get(.+)${this.type}$`);
+
+    // 筛选符合模式的私有方法名并提取接口名称
+    return methods
+      .flatMap((method) => {
+        if (
+          method.startsWith("_get") &&
+          method.endsWith(this.type) &&
+          method !== excludeMethod
+        ) {
+          return method.replace(regex, "$1");
+        }
+        return [];
+      })
+      .slice(0, limit);
+  }
+
+  /**
+   * 动态搜索并调用第三方接口
+   * @description 根据接口名称动态调用对应的私有方法
+   * @param {string} selset - 接口名称 (如 "Timbrd", "Bilin")
+   * @param {...any} args - 传递给具体方法的参数
+   * @returns {Promise<any>} - 接口调用结果
+   */
+  static async searchInterface(selset, ...args) {
+    const methodName = `_get${
+			selset.charAt(0).toUpperCase() + selset.slice(1)
+		}${this.type}`;
+
+    if (this[methodName]) {
+      return await this[methodName](...args);
+    } else {
+      throw new Error(`第三方接口 ${selset} 暂未实现`);
+    }
+  }
+
+  /**
+   * 通用第三方数据获取方法
+   * @param {string|onject} req - 请求URL|请求对象
+   * @param {string} id - 应用ID或查询参数
+   * @param {Function} dataExtractor - 数据提取函数
+   * @returns {Promise<Object>} - 格式化后的数据信息
+   */
+  static async _fetchThirdPartyData(req, id, dataExtractor) {
+    try {
+      const {
+        body
+      } = await $.http(req, 8);
+      const data = dataExtractor(body);
+
+      return {
+        appId: id,
+        data,
+        total: data.length,
+      };
+    } catch (error) {
+      throw new Error(`${req?.url ?? req} 接口请求失败: ${error.message}`);
+    }
+  }
+};
+
+/**
+ * 版本查询服务
+ * 专门处理应用版本相关查询
+ * 重写基类抽象属性 type，返回 "Versions"
+ * 接口命名规范：_get + InterfacesName + type
+ * @description 继承自 ThirdPartyService，提供应用版本查询功能
+ */
+const VersionService = class extends ThirdPartyService {
+  static type = "Versions";
+
+  /**
+   * 获取应用版本列表
+   * @description 根据应用ID和选择的第三方接口获取应用版本列表
+   * @param {string} id - 应用ID
+   * @param {string} selset - 选择的第三方接口标识
+   * @returns {Promise<[number, number][]>>} - 应用版本列表信息，每个元素为 [版本ID, 版本号]
+   */
+  static async getAppVersionList(id, selset) {
+    return await this.searchInterface(selset, id);
+  }
+
+  /**
+   * 并发获取应用版本列表
+   * @description 并发调用所有可用的版本接口，返回第一个成功的结果
+   * @param {string} id - 应用ID
+   * @param {number} [num=Number.MAX_SAFE_INTEGER] - 限制返回的接口数量，默认返回所有接口
+   * @returns {Promise<Object>} - 第一个成功的版本接口调用结果
+   * @throws {Error} - 当所有接口都失败时抛出错误
+   */
+  static async concurrentGetVersionList(id, num = Number.MAX_SAFE_INTEGER) {
+    const availableInterfaces = this.getAvailableInterfaces(num);
+
+    if (availableInterfaces.length === 0) {
+      throw new Error(`没有可用的版本接口`);
+    }
+
+    return Promise.any(
+      availableInterfaces.map((interfaceName) =>
+        this.getAppVersionList(id, interfaceName)
+      )
+    );
+  }
+
+  /**
+   * 通过 timbrd 接口获取应用版本列表（私有方法）
+   * @param {string} id - 应用ID
+   * @returns {Promise<Object>} - 应用版本列表
+   */
+  static async _getTimbrdVersions(id) {
+    const url = `https://api.timbrd.com/apple/app-version/index.php?id=${id}`;
+    return this._fetchThirdPartyData(url, id, (body) =>
+      JSON.parse(body)
+      .reverse()
+      .map(({
+        external_identifier,
+        bundle_version
+      }) => [
+        external_identifier,
+        bundle_version,
+        today,
+      ])
+    );
+  }
+
+  /**
+   * 通过 bilin 接口获取应用版本列表（私有方法）
+   * @param {string} id - 应用ID
+   * @returns {Promise<Object>} - 应用版本列表
+   */
+  static async _getBilinVersions(id) {
+    const url = `https://apis.bilin.eu.org/history/${id}`;
+    return this._fetchThirdPartyData(url, id, (body) =>
+      body.data.map(({
+        external_identifier,
+        bundle_version
+      }) => [
+        external_identifier,
+        bundle_version,
+        today,
+      ])
+    );
+  }
+};
+
+// 认证服务·登录Apple账号
+const AuthService = class {
+  /**
+   * 登录Apple账号
+   * 缓存登录响应
+   * @description 登录Apple账号，获取登录响应数据
+   * @param {Object} op - 登录参数
+   * @param {string} op.appleId - Apple账号
+   * @param {string} op.password - Apple账号密码
+   * @param {string} [op.code] - 验证码，登录时需要提供
+   * @returns {Promise<Object>} - 登录成功后的响应数据
+   */
+  static async #login({
+    appleId,
+    password,
+    code
+  }) {
+    const dataJson = {
+      attempt: code ? 2 : 4,
+      createSession: "true",
+      guid: getMAc(sharedState.GUID),
+      rmp: 0,
+      why: "signIn",
+      appleId,
+      password: `${password}${code ?? ""}`,
+    };
+    const body = $.plist.build(dataJson);
+    const url = `https://auth.itunes.apple.com/auth/v1/native/fast/?guid=${dataJson.guid}`;
+    const resp = await $.http.post({
+      url,
+      body,
+      timeout: 6
+    });
+    const parsedResp = $.plist.parse(resp.body);
+
+    this.validate(parsedResp);
+    $.log("✅登录成功", parsedResp?.accountInfo);
+    const cacheLoginResp = JSON.parse(
+      $.cache.get(sharedState.LOGIN_KEY) || "{}"
+    );
+
+    const {
+      "set-cookie": Cookie
+    } = resp.headers;
+    const storeFront = resp.headers["x-set-apple-store-front"]?.split("-")?.[0];
+    Object.assign(cacheLoginResp, parsedResp, {
+      password,
+      Cookie,
+      storeFront
+    });
+    $.cache.setJson(sharedState.LOGIN_KEY, cacheLoginResp);
+    return {
+      ...parsedResp,
+      storeFront
+    };
+  }
+
+  /**
+   * 加载缓存登录响应
+   * @description 从缓存中加载登录响应，如果不存在则进行登录并缓存
+   * @param {Object} op - 登录参数
+   * @param {string} op.appleId - Apple账号 当登录账号与缓存账号不一致时，会切换账号重新登录
+   * @returns {Promise<Object>} - 登录成功后的响应数据
+   */
+  static async login(op) {
+    const loginResp = JSON.parse($.cache.get(sharedState.LOGIN_KEY) || null);
+
+    if (op && !loginResp) return await this.#login(op);
+
+    if (op && op.appleId !== loginResp.accountInfo?.appleId) {
+      $.log("登录账号与缓存账号不一致, 切换账号登录");
+      $.cache.remove(sharedState.LOGIN_KEY);
+      return await this.#login(op);
+    }
+
+    if (op && op.password !== loginResp.password) {
+      $.log("密码变化，尝试重新登陆");
+      return await this.#login(op);
+    }
+
+    this.validate(loginResp);
+    op && $.log("✅已登录", loginResp.accountInfo);
+    return loginResp;
+  }
+
+  /**
+   * 刷新登录Cookie
+   * @description 刷新当前登录的Cookie，延长登录有效期
+   * @returns {Promise<Object>} - 刷新成功后的响应数据
+   */
+  static async refreshCookie() {
+    const {
+      accountInfo = {}, password
+    } = JSON.parse(
+      $.cache.get(sharedState.LOGIN_KEY) || "{}"
+    );
+    const {
+      appleId
+    } = accountInfo;
+    if (!appleId || !password) {
+      throw new CustomError("Login", "❌未登录,刷新Cookie失败,请重新登录");
+    }
+    return await this.#login({
+      appleId,
+      password
+    });
+  }
+  /**
+   * 重置登录状态和缓存数据
+   * @description 清除登录相关的缓存数据和GUID缓存
+   * @returns {Object} - 重置结果信息
+   */
+  static reset() {
+    try {
+      // 清除登录缓存
+      $.cache.remove(sharedState.LOGIN_KEY);
+      // 清除GUID缓存（MAC地址）
+      $.cache.remove(sharedState.GUID);
+
+      $.log("✅重置成功，已清除登录缓存和GUID缓存");
+
+      return {
+        success: true,
+        message: "重置成功，已清除登录信息和GUID缓存",
+        clearedKeys: [sharedState.LOGIN_KEY, sharedState.GUID],
+      };
+    } catch (error) {
+      throw new CustomError("Reset", `❌重置失败: ${error.message}`);
+    }
+  }
+
+  /**
+   * 验证登录响应
+   * @param {Object} loginResp - 登录响应数据
+   * @throws {Error} - 如果登录响应无效，抛出错误
+   */
+  static validate(loginResp) {
+    if (!loginResp) throw new CustomError("Login", "❌未登录, 请先登录");
+
+    if (!loginResp.accountInfo && !loginResp.customerMessage) {
+      throw new CustomError("Login", "❌缓存数据异常， 请重新登陆");
+    }
+
+    if (Object.hasOwn(loginResp, "failureType")) {
+      const {
+        failureType,
+        customerMessage
+      } = loginResp;
+      throw new CustomError("Login", [
+        "❌登录失败",
+        failureType,
+        customerMessage,
+      ]);
+    }
+
+    return true;
+  }
+};
+
+// 商店服务·下载·购买
+const StoreService = class {
+  /**
+   * 搜索应用
+   * @param {string} term - 搜索关键词
+   * @param {number} [limit=10] - 返回结果数量限制，默认10个
+   * @param {string} [country='CN'] - 搜索的国家/地区，默认中国
+   * @returns {Promise<Array>} - 搜索结果数组
+   */
+  static async searchApps({
+    term,
+    limit = 10,
+    country = "CN",
+    entity = "software",
+  }) {
+    // 构建搜索 URL
+    const searchUrl = new URL("https://itunes.apple.com/search");
+    searchUrl.searchParams.set("term", term.trim());
+    searchUrl.searchParams.set("country", country.toLowerCase());
+    searchUrl.searchParams.set("entity", entity);
+    searchUrl.searchParams.set("explicit", "yes");
+    searchUrl.searchParams.set("limit", limit.toString());
+
+    // 发送请求
+    const {
+      body
+    } = await $.http(searchUrl.toString(), 8);
+    return body;
+  }
+
+  /**
+   * 获取APP信息
+   * 如果未购买应用 会尝试购买应用 购买失败会抛出错误
+   * @param {number} salableAdamId - 应用的Adam ID
+   * @param {number} [externalVersionId] - 应用的外部版本 ID，可选参数，不传则返回最新版本
+   * @returns {Promise<Object>} - 应用信息
+   */
+  static async getAppInfo(salableAdamId, externalVersionId) {
+    const {
+      dsPersonId,
+      Cookie
+    } = await this.getValidatedAuth();
+
+    const dataJson = {
+      creditDisplay: "",
+      guid: getMAc(sharedState.GUID),
+      salableAdamId,
+      externalVersionId,
+    };
+    const resp = await $.http.post({
+      url: `https://p25-buy.itunes.apple.com/WebObjects/MZFinance.woa/wa/volumeStoreDownloadProduct?guid=${dataJson.guid}`,
+      body: $.plist.build(dataJson),
+      timeout: 6,
+      headers: {
+        Cookie,
+        "X-Dsid": dsPersonId,
+        "iCloud-DSID": dsPersonId,
+      },
+    });
+
+    const appInfo = $.plist.parse(resp.body);
+    try {
+      this.validateAppInfo(appInfo);
+      return await this.formatAppInfo(appInfo);
+    } catch (error) {
+      if (
+        error.name === "AppInfoError" &&
+        /2042|2034/.test(error.message)
+      ) {
+        await AuthService.refreshCookie();
+        return await this.getAppInfo(salableAdamId, externalVersionId);
+      }
+
+      if (error.name === "AppInfoError" && error.message.includes("9610")) {
+        await this.purchaseApp(salableAdamId);
+        return await this.getAppInfo(salableAdamId, externalVersionId);
+      }
+
+      throw error;
+    }
+  }
+
+  /**
+   * 获取验证后的登录响应
+   * @description 从缓存中获取登录响应并验证其有效性
+   * @throws {Error} - 如果登录响应无效，抛出错误
+   * @returns {Object} - 登录成功后的响应数据
+   */
+  static async getValidatedAuth() {
+    return await AuthService.login();
+  }
+
+  /**
+   * 校验应用信息
+   * @param {Object} appInfo - 应用信息
+   * @throws {Error} - 如果应用信息无效，抛出错误
+   */
+  static validateAppInfo(appInfo) {
+    if (!appInfo) throw new CustomError("AppInfo", "❌应用信息为空");
+    if (Object.hasOwn(appInfo, "failureType")) {
+      const {
+        failureType,
+        customerMessage
+      } = appInfo;
+      throw new CustomError("AppInfo", [
+        "❌获取应用信息失败",
+        failureType,
+        customerMessage,
+      ]);
+    }
+    if (!appInfo?.songList?.length) {
+      throw new CustomError("AppInfo", "❌这个版本号的应用信息为空");
+    }
+
+    return true;
+  }
+
+  /**
+   * 批量查询应用版本号
+   * @param {number} salableAdamId - 要查询的应用ID
+   * @param {number} startVersionId - 查询的版本ID 默认为最新版本ID
+   * @returns {Promise<Array<Object>>} - 版本信息列表
+   */
+  static async getVersions({
+    salableAdamId,
+    startVersionId
+  }) {
+    // 初始化 从缓存中获取应用版本列表 如果缓存中不存在则从请求获取
+    const {
+      versionList
+    } = await this.getAppVersionCache(
+      salableAdamId,
+      startVersionId
+    );
+
+    return {
+      data: versionList,
+      total: versionList.length,
+    };
+  }
+
+  /**
+   * 获取应用版本缓存
+   * 合并三方接口数据
+   * @description 从缓存中获取应用版本列表，如果不存在则从请求获取
+   * @param {number} salableAdamId - 应用的Adam ID
+   * @param {number} startVersionId - 应用的外部版本 ID，可选参数，不传则返回最新版本
+   * @returns {cachedVersionsAll} - 所有app版本列表，缓存中不存在则返回空数组
+   * @returns {versionList} - 当前应用版本列表(Map 类型，键为外部版本ID，值为null或者版本标识符)，缓存中不存在则拉取请求返回版本列表
+   */
+  static async getAppVersionCache(salableAdamId, startVersionId) {
+    const cachedVersionsAll = new LRUCache(
+      sharedState.MAX_APP_CACHE,
+      JSON.parse($.cache.get(sharedState.VERSION_KEY) ?? "[]")
+    );
+
+    //如果缓存中不存在该应用的版本列表 或者缓存事件过期，则从请求获取 官方，三方接口数据
+    if (
+      !cachedVersionsAll.has(salableAdamId) ||
+      !cachedVersionsAll.get(salableAdamId)[0].includes(today)
+    ) {
+      const [processedVersions, legacyVersions] = await Promise.all([
+        this.#processVersionIdList(salableAdamId, startVersionId),
+        VersionService.concurrentGetVersionList(salableAdamId).catch(
+          ({
+            errors = [],
+            error
+          }) => {
+            $.log(...errors, error);
+            return {
+              total: 0,
+              data: []
+            };
+          }
+        ),
+      ]);
+
+      if (processedVersions.length >= legacyVersions.total) {
+        // 合并数据源
+        processedVersions.forEach((p) => {
+          const legacy = legacyVersions.data.find((i) => i[0] === p[0]);
+          if (legacy && p[1] === "????") p[1] = legacy[1];
+        });
+        cachedVersionsAll.put(salableAdamId, processedVersions);
+      } else {
+        cachedVersionsAll.put(salableAdamId, legacyVersions.data);
+      }
+    }
+
+    $.cache.set(
+      sharedState.VERSION_KEY,
+      JSON.stringify(cachedVersionsAll.toArray())
+    );
+
+    return {
+      cachedVersionsAll,
+      versionList: cachedVersionsAll.get(salableAdamId),
+    };
+  }
+
+  /**
+   * 初始化版本ID列表，确保至少包含一个版本ID
+   * @param {number} salableAdamId - 应用的Adam ID
+   * @param {string} startVersionId - 应用的外部版本 ID，可选参数，不传则返回最新版本
+   * @returns {Array} - 格式化后的版本ID数组，每个元素为[id, null]格式
+   */
+  static async #processVersionIdList(salableAdamId, startVersionId) {
+    const {
+      externalVersionIdList,
+      externalVersionId,
+      displayVersion
+    } =
+    await this.getAppInfo(salableAdamId, startVersionId);
+
+    if (!externalVersionIdList.length) {
+      return [
+        [externalVersionId, displayVersion]
+      ];
+    }
+
+    return externalVersionIdList.reverse().map((id) => [id, "????", today]);
+  }
+
+  /**
+   * 购买应用
+   * @param {number} salableAdamId - 应用的Adam ID
+   * @returns {Promise<string>} - 购买成功的应用软件ID
+   * @throws {CustomError} - 如果购买失败，抛出错误
+   */
+  static async purchaseApp(salableAdamId) {
+    const {
+      dsPersonId,
+      passwordToken,
+      storeFront,
+      Cookie
+    } =
+    await AuthService.refreshCookie();
+
+    const dataJson = {
+      appExtVrsId: "0",
+      buyWithoutAuthorization: "true",
+      guid: getMAc(sharedState.GUID),
+      hasAskedToFulfillPreorder: "true",
+      hasDoneAgeCheck: "true",
+      price: "0",
+      pricingParameters: "STDQ",
+      productType: "C",
+      salableAdamId,
+    };
+    const body = $.plist.build(dataJson);
+    const url =
+      "https://buy.itunes.apple.com/WebObjects/MZFinance.woa/wa/buyProduct";
+    const headers = {
+      Cookie,
+      "X-Token": passwordToken,
+      "X-Dsid": dsPersonId,
+      "iCloud-DSID": dsPersonId,
+      "X-Apple-Store-Front": storeFront,
+    };
+    const resp = await $.http.post({
+      url,
+      body,
+      headers
+    }, 6);
+    const {
+      failureType,
+      customerMessage,
+      jingleDocType
+    } = $.plist.parse(
+      resp.body
+    );
+
+    switch (failureType) {
+      case "5002":
+        throw new CustomError("buy", "[发生未知错误] 已购买过");
+      case "2040":
+        throw new CustomError("buy", "[购买失败] 已购买过，已下架了");
+      case "2059":
+        throw new CustomError("buy", "[购买失败] 未买过，已下架，地区未上架");
+      case "1010":
+        throw new CustomError("buy", "[无效 Store] 该地区未上架");
+      case "2034":
+        throw new CustomError("buy", "[未登录到 iTunes Store] CK过期");
+      case "2042":
+        throw new CustomError("buy", "[未登录到 iTunes Store] CK为空或者过期");
+      case "2019":
+        throw new CustomError("buy", "[购买失败] 无法直接购买付费软件");
+      case "9610":
+        throw new CustomError("buy", "[未找到许可] 没购买过或应用ID错误");
+      default:
+        if (failureType || failureType === "")
+          throw new CustomError("buy", `[购买失败] ${customerMessage}`);
+    }
+
+    if (jingleDocType) {
+      $.log("购买成功", "软件ID:", salableAdamId);
+      return salableAdamId;
+    }
+  }
+
+  /**
+   * 格式化应用信息
+   * @param {Object} appInfo - 应用信息对象
+   * @property {string} name - 应用名称
+   * @property {string} appId - 应用唯一标识符
+   * @property {string} url - 应用下载链接
+   * @property {string} sinf - 应用授权信息
+   * @property {string} bundleId - 应用包标识符
+   * @property {string} displayVersion - 用户可见版本号
+   * @property {string} buildVersion - 内部构建版本号
+   * @property {number} externalVersionId - 外部版本标识符
+   * @property {Array<number>} externalVersionIdList - 外部版本标识符列表
+   * @property {number} fileSize - 文件大小
+   * @property {Object} metadata - iTunesMetadata.plist 文件内容
+   * @property {string} currency - 货币单位
+   */
+  static async formatAppInfo(appInfo) {
+    const {
+      metrics: {
+        currency
+      },
+    } = appInfo;
+
+    const {
+      songId: appId,
+      URL: url,
+      "artwork-urls": {
+        default: {
+          url: icon
+        },
+      },
+      sinfs: [{
+        sinf
+      }],
+      "asset-info": {
+        "file-size": fileSize
+      },
+      metadata,
+    } = appInfo.songList[0];
+
+    const {
+      bundleDisplayName: name,
+      softwareVersionBundleId: bundleId,
+      bundleShortVersionString: displayVersion,
+      bundleVersion: buildVersion,
+      softwareVersionExternalIdentifier: externalVersionId,
+      softwareVersionExternalIdentifiers: externalVersionIdList,
+      rating: {
+        label: minimumOsVersion
+      },
+    } = metadata;
+
+    const {
+      accountInfo: {
+        appleId
+      },
+    } = await this.getValidatedAuth();
+
+    Object.assign(metadata, {
+      appleId
+    });
+
+    // 调试信息输出;
+    //$.log("应用名称:", name);
+    // $.log("软件下载链接:", url);
+    // $.log("应用图标:", icon);
+    // $.log("应用ID:", appId);
+    // $.log("软件授权信息:", sinf);
+    // $.log("应用包标识符:", bundleId);
+    // $.log("用户版本号:", displayVersion);
+    // $.log("内部版本号:", buildVersion);
+    // $.log("版本标识符:", externalVersionId);
+    // $.log("版本标识符列表:", externalVersionIdList);
+    // $.log("文件大小:", fileSize);
+    // $.log("iTunesMetadata.plist 文件", metadata);
+    // $.log("货币:", currency);
+    // $.log("最低支持系统版本:", minimumOsVersion);
+    return {
+      name,
+      appId,
+      url,
+      icon,
+      sinf,
+      bundleId,
+      displayVersion,
+      buildVersion,
+      externalVersionId,
+      externalVersionIdList,
+      fileSize,
+      metadata: $.plist.build(metadata),
+      minimumOsVersion: minimumOsVersion.replace("+", ""),
+      currency,
+    };
+  }
+};
+
+/**
+ * 统一响应格式处理器
+ * @param {boolean} success - 是否成功
+ * @param {any} data - 响应数据
+ * @param {string} error - 错误信息
+ * @returns {Object} 统一格式的响应对象
+ */
+const createResponse = (success, data = null, error = null) => ({
+  success,
+  data,
+  error,
+  timestamp: new Date().toLocaleString("zh-CN", {
+    timeZone: "Asia/Shanghai"
+  }),
+});
+
+/**
+ * 参数验证工具函数
+ * @param {boolean} condition - 验证条件
+ * @param {string} message - 错误信息
+ * @throws {Error} 当条件不满足时抛出错误
+ */
+const validate = (condition, message) => {
+  if (!condition) {
+    const error = new Error(message);
+    error.status = 400;
+    throw error;
+  }
+};
+
+// 主函数
+const main = async () => {
+  try {
+    await $.imports(
+      //["* as plist", "https://esm.sh/plist"],
+      [
+        "* as plist",
+        "https://raw.githubusercontent.com/xiaobailian67/Surge/refs/heads/main/plist-complete.js",
+      ],
+      [
+        "express",
+        "https://raw.githubusercontent.com/xiaobailian67/Surge/refs/heads/main/SimpleExpressBeta.js",
+      ],
+      [
+        //测试版本
+        e => ({
+          name: e.name.slice(1)
+        }),
+        "https://raw.githubusercontent.com/xiaobailian67/Surge/refs/heads/main/utils.js"
+        //"https://fastly.jsdelivr.net/gh/xiaobailian67/Surge@10f23c92f47e654821460773e60ba7377a8e8760/utils.js"
+      ]
+    );
+
+    $.http.useReq((req) => {
+      Object.assign(req.headers, {
+        "User-Agent": "Configurator/2.15 (Macintosh; OS X 11.0.0; 16G29) AppleWebKit/2603.3.8",
+        "Content-Type": "application/x-www-form-urlencoded",
+      });
+      return req;
+    });
+
+    $.http.useRes((res) => {
+      res.headers = Object.fromEntries(
+        Object.entries(res.headers).map(([k, v]) => [k.toLowerCase(), v])
+      );
+      return res;
+    });
+
+    const app = new $.express($request);
+
+    // 添加中间件
+    app.use($.express.json());
+    app.use($.express.logger());
+
+    // 根路径 - API 信息
+    app.get("/", (req, res, next) => {
+      const data = {
+        name: "Apple Store API",
+        version: "1.0.0",
+        description: "苹果商店应用信息和购买接口",
+        endpoints: {
+          "POST /auth/login": {
+            description: "用户登录",
+            body: {
+              appleId: "Apple账号 (必需)",
+              password: "Apple账号密码 (必需)",
+              code: "验证码 (可选，二次验证时需要)",
+            },
+          },
+          "POST /auth/refresh": {
+            description: "刷新 token",
+            body: "无参数",
+          },
+          "POST /auth/reset": {
+            description: "重置登录状态和GUID缓存",
+            body: "无参数",
+          },
+          "GET /apps/:id": {
+            description: "获取应用信息（含下载地址）",
+            params: {
+              id: "应用ID (必需)",
+            },
+            query: {
+              appVerId: "应用版本ID (可选，不传则返回最新版本)",
+            },
+          },
+          "GET /apps/:id/versions": {
+            description: "官方获取应用历史版本，已合并三方数据",
+            params: {
+              id: "应用ID (必需)",
+            },
+            query: {
+              appVerId: "起始版本ID (可选，不传则从最新版本开始)",
+            },
+          },
+          "GET /apps/:id/versions/legacy": {
+            description: "第三方应用历史版本",
+            params: {
+              id: "应用ID (必需)",
+            },
+            query: {
+              selset: "第三方接口名称 (可选，默认 '并发返回最快的'，可选值：'Timbrd'|'Bilin')",
+            },
+          },
+          "POST /apps/:id/purchase": {
+            description: "购买应用",
+            params: {
+              id: "应用ID (必需)",
+            },
+            body: "无参数",
+          },
+          "GET /apps/search/:term": {
+            description: "搜索应用",
+            params: {
+              term: "搜索关键词 (必需)",
+            },
+            query: {
+              limit: "返回结果数量 (可选，默认10，范围1-20)",
+              country: "搜索的国家/地区 (可选，默认'CN')",
+            },
+          },
+        },
+        responseFormat: {
+          success: {
+            success: true,
+            data: "响应数据",
+            message: "成功信息 (可选)",
+          },
+          error: {
+            success: false,
+            data: null,
+            message: "错误信息",
+          },
+        },
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 登录接口
+    app.post("/auth/login", async (req, res, next) => {
+      const {
+        appleId,
+        password,
+        code
+      } = req.body;
+      validate(appleId && password, "缺少必要参数: appleId 和 password");
+
+      const result = await AuthService.login({
+        appleId,
+        password,
+        code
+      });
+      const data = {
+        message: "登录成功",
+        loginData: result,
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 刷新Cookie接口
+    app.post("/auth/refresh", async (req, res, next) => {
+      await AuthService.refreshCookie();
+      const data = {
+        message: "Cookie 刷新成功",
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 重置登录状态和缓存接口
+    app.post("/auth/reset", async (req, res, next) => {
+      const result = AuthService.reset();
+      res.json(createResponse(true, result));
+    });
+
+    // 获取应用信息接口 - 可用于下载APP
+    app.get("/apps/:id", async (req, res, next) => {
+      const {
+        id
+      } = req.params;
+      const {
+        appVerId
+      } = req.query;
+
+      validate(!isNaN(id), "无效的应用 ID");
+
+      const appInfo = await StoreService.getAppInfo(parseInt(id), appVerId);
+      const data = {
+        appId: id,
+        appInfo: appInfo,
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 官方获取应用历史版本信息接口
+    app.get("/apps/:id/versions", async (req, res, next) => {
+      const {
+        id
+      } = req.params;
+      const {
+        appVerId
+      } = req.query;
+
+      validate(!isNaN(id), "无效的应用 ID");
+
+      const versions = await StoreService.getVersions({
+        salableAdamId: parseInt(id),
+        startVersionId: appVerId ? parseInt(appVerId) : undefined,
+      });
+
+      const data = {
+        appId: id,
+        ...versions,
+        appVerId,
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 三方获取应用历史版本信息接口
+    app.get("/apps/:id/versions/legacy", async (req, res, next) => {
+      const {
+        id
+      } = req.params;
+      const {
+        selset
+      } = req.query;
+
+      validate(!isNaN(id), "无效的应用 ID");
+
+      const data = selset ?
+        await VersionService.getAppVersionList(id, selset) :
+        await VersionService.concurrentGetVersionList(id).catch(
+          ({
+            errors = [],
+            error
+          }) => {
+            throw errors.length ? errors.map((e) => e.message) : error;
+          }
+        );
+
+      res.json(createResponse(true, data));
+    });
+
+    // 购买APP接口
+    app.post("/apps/:id/purchase", async (req, res, next) => {
+      const {
+        id
+      } = req.params;
+
+      validate(!isNaN(id), "无效的应用 ID");
+
+      const result = await StoreService.purchaseApp(id);
+      const data = {
+        appId: id,
+        message: "购买请求已提交",
+        purchaseResult: result,
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 搜索APP接口
+    app.get("/apps/search/:term", async (req, res, next) => {
+      const {
+        term
+      } = req.params;
+      const {
+        limit = 10, country
+      } = req.query;
+
+      // // 参数验证
+      validate(term, "缺少必要参数: term");
+      validate(limit > 0 && limit <= 20, "结果数量限制必须在1-20之间");
+
+      const searchResult = await StoreService.searchApps({
+        term,
+        country,
+        limit: parseInt(limit),
+      });
+
+      const data = {
+        searchTerm: term,
+        explicit: true,
+        ...searchResult,
+      };
+      res.json(createResponse(true, data));
+    });
+
+    // 添加错误处理中间件
+    app.use((err, req, res, next) => {
+      $.log("API Error:", err);
+
+      res
+        .status(err.status || 500)
+        .json(createResponse(false, null, err.message || "未知错误"));
+    });
+
+    const response = await app.run();
+
+    if ($.env("Qx")) {
+      $done({
+        ...response,
+        status: `HTTP/1.1 ${response.status} OK`
+      });
+    } else {
+      $done({
+        response
+      });
+    }
+  } catch (error) {
+    console.log(error.toString());
+    console.log(error.stack);
+    $done();
+  }
+};
+
+main();
```
</details>

**IPATool.Installer.js**（新增） · +62 / -0

<details>
<summary>展开差异（+62 / -0）</summary>

```diff
@@ -0,0 +1,62 @@
+const {
+  name,
+  displayVersion,
+  bundleId,
+  fileName
+} = Object.fromEntries(new URL(decodeURIComponent(decodeURIComponent($request.url))).searchParams);
+
+const url = `http://localhost:8000/${fileName}`;
+
+
+const body = `<?xml version="1.0" encoding="UTF-8"?>
+<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
+<plist version="1.0">
+<dict>
+	<key>items</key>
+	<array>
+		<dict>
+			<key>assets</key>
+			<array>
+				<dict>
+					<key>kind</key>
+					<string>software-package</string>
+					<key>url</key>
+					<string>${url}</string>
+				</dict>
+				<dict>
+					<key>kind</key>
+					<string>display-image</string>
+					<key>needs-shine</key>
+					<true/>
+					<key>url</key>
+					<string></string>
+				</dict>
+			</array>
+			<key>metadata</key>
+			<dict>
+				<key>bundle-identifier</key>
+				<string>${bundleId}</string>
+				<key>bundle-version</key>
+				<string>${displayVersion}</string>
+				<key>kind</key>
+				<string>software</string>
+				<key>title</key>
+				<string>${name}</string>
+			</dict>
+		</dict>
+	</array>
+</dict>
+</plist>`
+
+
+if (this.$task) {
+  $done({
+    body
+  })
+} else {
+  $done({
+    response: {
+      body
+    }
+  })
+}
```
</details>

**IThome_remove_ads.js**（新增） · +97 / -0

<details>
<summary>展开差异（+97 / -0）</summary>

```diff
@@ -0,0 +1,97 @@
+// 2025-10-24 03:22:31
+
+(() => {
+  if (!$response?.body) return $done({});
+
+  let modified = false;
+  let body;
+
+  try {
+    body = JSON.parse($response.body);
+  } catch (e) {
+    console.log(`JSON解析失败: ${e.message}`);
+    return $done({});
+  }
+
+  // 获取参数值
+  const removeAllBanners = $argument?.removeAllBanners !== undefined ? $argument.removeAllBanners : true;
+  const removePinnedArticles = $argument?.removePinnedArticles !== undefined ? $argument.removePinnedArticles : true;
+
+  // 移除全部横幅
+  const removeAllBannersFunc = () => {
+    if (!removeAllBanners) return;
+
+    if (Array.isArray(body?.data?.list)) {
+      const originalLength = body.data.list.length;
+      body.data.list = body.data.list.filter(item =>
+        item.feedType !== 10002
+      );
+      modified ||= (originalLength !== body.data.list.length);
+    }
+  };
+
+  // 移除置顶文章
+  const removePinnedArticlesFunc = () => {
+    if (!removePinnedArticles) return;
+
+    if (Array.isArray(body?.data?.list)) {
+      const originalLength = body.data.list.length;
+      body.data.list = body.data.list.filter(item =>
+        item.feedType !== 10003
+      );
+      modified ||= (originalLength !== body.data.list.length);
+    }
+  };
+
+  // 移除横幅广告
+  const removeBannerAdsFunc = () => {
+    if (!Array.isArray(body?.data?.list)) return;
+
+    body.data.list.forEach(item => {
+      if (item.feedContent?.focusNewsData && Array.isArray(item.feedContent.focusNewsData)) {
+        const originalLength = item.feedContent.focusNewsData.length;
+        item.feedContent.focusNewsData = item.feedContent.focusNewsData.filter(ad =>
+          !ad.isAd
+        );
+        modified ||= (originalLength !== item.feedContent.focusNewsData.length);
+      }
+    });
+  };
+
+  // 移除信息流广告（flag===2 或 feedType===10004，或 smallTags 中有 text==="广告"）
+  const removeFeedAdsFunc = () => {
+    if (!Array.isArray(body?.data?.list)) return;
+
+    const originalLength = body.data.list.length;
+    body.data.list = body.data.list.filter(item => {
+
+      if (item.feedContent?.flag === 2 || item.feedType === 10004) {
+        return false;
+      }
+
+      if (item.feedContent?.smallTags && Array.isArray(item.feedContent.smallTags)) {
+        const hasAdTag = item.feedContent.smallTags.some(tag =>
+          typeof tag.text === 'string' && tag.text === '广告'
+        );
+        if (hasAdTag) {
+          return false;
+        }
+      }
+
+      return true;
+    });
+
+    modified ||= (originalLength !== body.data.list.length);
+  };
+
+  // 执行所有过滤函数
+  removeAllBannersFunc();
+  removePinnedArticlesFunc();
+  removeBannerAdsFunc();
+  removeFeedAdsFunc();
+
+  // 仅在修改时重新序列化
+  $done(modified ? {
+    body: JSON.stringify(body),
+  } : {});
+})();
```
</details>

**YouTube_remove_ads_response.js**（新增） · +6167 / -0

<details>
<summary>展开差异（+6167 / -0）</summary>

```diff
@@ -0,0 +1,6167 @@
+/*
+脚本作者：Maasea
+引用地址：https://raw.githubusercontent.com/Maasea/sgmodule/master/Script/Youtube/youtube.response.js
+*/
+// Build: 2026/7/19 16:16:39
+(() => {
+  var fi = Object.create;
+  var Me = Object.defineProperty;
+  var di = Object.getOwnPropertyDescriptor;
+  var pi = Object.getOwnPropertyNames;
+  var yi = Object.getPrototypeOf,
+    hi = Object.prototype.hasOwnProperty;
+  var mi = (l, e, t) => e in l ? Me(l, e, {
+    enumerable: !0,
+    configurable: !0,
+    writable: !0,
+    value: t
+  }) : l[e] = t;
+  var gi = (l, e) => () => (e || l((e = {
+    exports: {}
+  }).exports, e), e.exports);
+  var bi = (l, e, t, n) => {
+    if (e && typeof e == "object" || typeof e == "function")
+      for (let i of pi(e)) !hi.call(l, i) && i !== t && Me(l, i, {
+        get: () => e[i],
+        enumerable: !(n = di(e, i)) || n.enumerable
+      });
+    return l
+  };
+  var g = (l, e, t) => (t = l != null ? fi(yi(l)) : {}, bi(e || !l || !l.__esModule ? Me(t, "default", {
+    value: l,
+    enumerable: !0
+  }) : t, l));
+  var pe = (l, e, t) => (mi(l, typeof e != "symbol" ? e + "" : e, t), t);
+  var h = gi(Nr => {
+    "use strict";
+    (function(l) {
+      function e() {}
+
+      function t() {}
+      var n = String.fromCharCode,
+        i = {}.toString,
+        r = i.call(l.SharedArrayBuffer),
+        c = i(),
+        o = l.Uint8Array,
+        s = o || Array,
+        a = o ? ArrayBuffer : s,
+        u = a.isView || function(I) {
+          return I && "length" in I
+        },
+        B = i.call(a.prototype);
+      a = t.prototype;
+      var w = l.TextEncoder,
+        b = new(o ? Uint16Array : s)(32);
+      e.prototype.decode = function(I) {
+        if (!u(I)) {
+          var $ = i.call(I);
+          if ($ !== B && $ !== r && $ !== c) throw TypeError("Failed to execute 'decode' on 'TextDecoder': The provided value is not of type '(ArrayBuffer or ArrayBufferView)'");
+          I = o ? new s(I) : I || []
+        }
+        for (var N = $ = "", k = 0, C = I.length | 0, de = C - 32 | 0, U, S, A = 0, J = 0, V, j = 0, M = -1; k < C;) {
+          for (U = k <= de ? 32 : C - k | 0; j < U; k = k + 1 | 0, j = j + 1 | 0) {
+            switch (S = I[k] & 255, S >> 4) {
+              case 15:
+                if (V = I[k = k + 1 | 0] & 255, V >> 6 !== 2 || 247 < S) {
+                  k = k - 1 | 0;
+                  break
+                }
+                A = (S & 7) << 6 | V & 63, J = 5, S = 256;
+              case 14:
+                V = I[k = k + 1 | 0] & 255, A <<= 6, A |= (S & 15) << 6 | V & 63, J = V >> 6 === 2 ? J + 4 | 0 : 24, S = S + 256 & 768;
+              case 13:
+              case 12:
+                V = I[k = k + 1 | 0] & 255, A <<= 6, A |= (S & 31) << 6 | V & 63, J = J + 7 | 0, k < C && V >> 6 === 2 && A >> J && 1114112 > A ? (S = A, A = A - 65536 | 0, 0 <= A && (M = (A >> 10) + 55296 | 0, S = (A & 1023) + 56320 | 0, 31 > j ? (b[j] = M, j = j + 1 | 0, M = -1) : (V = M, M = S, S = V))) : (S >>= 8, k = k - S - 1 | 0, S = 65533), A = J = 0, U = k <= de ? 32 : C - k | 0;
+              default:
+                b[j] = S;
+                continue;
+              case 11:
+              case 10:
+              case 9:
+              case 8:
+            }
+            b[j] = 65533
+          }
+          if (N += n(b[0], b[1], b[2], b[3], b[4], b[5], b[6], b[7], b[8], b[9], b[10], b[11], b[12], b[13], b[14], b[15], b[16], b[17], b[18], b[19], b[20], b[21], b[22], b[23], b[24], b[25], b[26], b[27], b[28], b[29], b[30], b[31]), 32 > j && (N = N.slice(0, j - 32 | 0)), k < C) {
+            if (b[0] = M, j = ~M >>> 31, M = -1, N.length < $.length) continue
+          } else M !== -1 && (N += n(M));
+          $ += N, N = ""
+        }
+        return $
+      }, a.encode = function(I) {
+        I = I === void 0 ? "" : "" + I;
+        var $ = I.length | 0,
+          N = new s(($ << 1) + 8 | 0),
+          k, C = 0,
+          de = !o;
+        for (k = 0; k < $; k = k + 1 | 0, C = C + 1 | 0) {
+          var U = I.charCodeAt(k) | 0;
+          if (127 >= U) N[C] = U;
+          else {
+            if (2047 >= U) N[C] = 192 | U >> 6;
+            else {
+              e: {
+                if (55296 <= U)
+                  if (56319 >= U) {
+                    var S = I.charCodeAt(k = k + 1 | 0) | 0;
+                    if (56320 <= S && 57343 >= S) {
+                      if (U = (U << 10) + S - 56613888 | 0, 65535 < U) {
+                        N[C] = 240 | U >> 18, N[C = C + 1 | 0] = 128 | U >> 12 & 63, N[C = C + 1 | 0] = 128 | U >> 6 & 63, N[C = C + 1 | 0] = 128 | U & 63;
+                        continue
+                      }
+                      break e
+                    }
+                    U = 65533
+                  } else 57343 >= U && (U = 65533);!de && k << 1 < C && k << 1 < (C - 7 | 0) && (de = !0, S = new s(3 * $), S.set(N), N = S)
+              }
+              N[C] = 224 | U >> 12,
+              N[C = C + 1 | 0] = 128 | U >> 6 & 63
+            }
+            N[C = C + 1 | 0] = 128 | U & 63
+          }
+        }
+        return o ? N.subarray(0, C) : N.slice(0, C)
+      }, w || (l.TextDecoder = e, l.TextEncoder = t)
+    })("" + void 0 == typeof global ? "" + void 0 == typeof globalThis ? Nr : globalThis : global)
+  });
+  var Wc = g(h(), 1);
+  var tc = g(h(), 1);
+  var jo = g(h());
+  var Xi = g(h());
+
+  function Be(l) {
+    let e = typeof l;
+    if (e == "object") {
+      if (Array.isArray(l)) return "array";
+      if (l === null) return "null"
+    }
+    return e
+  }
+
+  function Sr(l) {
+    return l !== null && typeof l == "object" && !Array.isArray(l)
+  }
+  var Yi = g(h()),
+    v = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/".split(""),
+    Ie = [];
+  for (let l = 0; l < v.length; l++) Ie[v[l].charCodeAt(0)] = l;
+  Ie["-".charCodeAt(0)] = v.indexOf("+");
+  Ie["_".charCodeAt(0)] = v.indexOf("/");
+
+  function Te(l) {
+    let e = l.length * 3 / 4;
+    l[l.length - 2] == "=" ? e -= 2 : l[l.length - 1] == "=" && (e -= 1);
+    let t = new Uint8Array(e),
+      n = 0,
+      i = 0,
+      r, c = 0;
+    for (let o = 0; o < l.length; o++) {
+      if (r = Ie[l.charCodeAt(o)], r === void 0) switch (l[o]) {
+        case "=":
+          i = 0;
+        case `
+`:
+        case "\r":
+        case "	":
+        case " ":
+          continue;
+        default:
+          throw Error("invalid base64 string.")
+      }
+      switch (i) {
+        case 0:
+          c = r, i = 1;
+          break;
+        case 1:
+          t[n++] = c << 2 | (r & 48) >> 4, c = r, i = 2;
+          break;
+        case 2:
+          t[n++] = (c & 15) << 4 | (r & 60) >> 2, c = r, i = 3;
+          break;
+        case 3:
+          t[n++] = (c & 3) << 6 | r, i = 0;
+          break
+      }
+    }
+    if (i == 1) throw Error("invalid base64 string.");
+    return t.subarray(0, n)
+  }
+
+  function Q(l) {
+    let e = "",
+      t = 0,
+      n, i = 0;
+    for (let r = 0; r < l.length; r++) switch (n = l[r], t) {
+      case 0:
+        e += v[n >> 2], i = (n & 3) << 4, t = 1;
+        break;
+      case 1:
+        e += v[i | n >> 4], i = (n & 15) << 2, t = 2;
+        break;
+      case 2:
+        e += v[i | n >> 6], e += v[n & 63], t = 0;
+        break
+    }
+    return t && (e += v[i], e += "=", t == 1 && (e += "=")), e
+  }
+  var Zi = g(h()),
+    d;
+  (function(l) {
+    l.symbol = Symbol.for("protobuf-ts/unknown"), l.onRead = (t, n, i, r, c) => {
+      (e(n) ? n[l.symbol] : n[l.symbol] = []).push({
+        no: i,
+        wireType: r,
+        data: c
+      })
+    }, l.onWrite = (t, n, i) => {
+      for (let {
+          no: r,
+          wireType: c,
+          data: o
+        }
+        of l.list(n)) i.tag(r, c).raw(o)
+    }, l.list = (t, n) => {
+      if (e(t)) {
+        let i = t[l.symbol];
+        return n ? i.filter(r => r.no == n) : i
+      }
+      return []
+    }, l.last = (t, n) => l.list(t, n).slice(-1)[0];
+    let e = t => t && Array.isArray(t[l.symbol])
+  })(d || (d = {}));
+  var f;
+  (function(l) {
+    l[l.Varint = 0] = "Varint", l[l.Bit64 = 1] = "Bit64", l[l.LengthDelimited = 2] = "LengthDelimited", l[l.StartGroup = 3] = "StartGroup", l[l.EndGroup = 4] = "EndGroup", l[l.Bit32 = 5] = "Bit32"
+  })(f || (f = {}));
+  var la = g(h());
+  var ra = g(h());
+  var ea = g(h());
+
+  function Or() {
+    let l = 0,
+      e = 0;
+    for (let n = 0; n < 28; n += 7) {
+      let i = this.buf[this.pos++];
+      if (l |= (i & 127) << n, !(i & 128)) return this.assertBounds(), [l, e]
+    }
+    let t = this.buf[this.pos++];
+    if (l |= (t & 15) << 28, e = (t & 112) >> 4, !(t & 128)) return this.assertBounds(), [l, e];
+    for (let n = 3; n <= 31; n += 7) {
+      let i = this.buf[this.pos++];
+      if (e |= (i & 127) << n, !(i & 128)) return this.assertBounds(), [l, e]
+    }
+    throw new Error("invalid varint")
+  }
+
+  function xe(l, e, t) {
+    for (let r = 0; r < 28; r = r + 7) {
+      let c = l >>> r,
+        o = !(!(c >>> 7) && e == 0),
+        s = (o ? c | 128 : c) & 255;
+      if (t.push(s), !o) return
+    }
+    let n = l >>> 28 & 15 | (e & 7) << 4,
+      i = !!(e >> 3);
+    if (t.push((i ? n | 128 : n) & 255), !!i) {
+      for (let r = 3; r < 31; r = r + 7) {
+        let c = e >>> r,
+          o = !!(c >>> 7),
+          s = (o ? c | 128 : c) & 255;
+        if (t.push(s), !o) return
+      }
+      t.push(e >>> 31 & 1)
+    }
+  }
+  var Ce = (1 << 16) * (1 << 16);
+
+  function ve(l) {
+    let e = l[0] == "-";
+    e && (l = l.slice(1));
+    let t = 1e6,
+      n = 0,
+      i = 0;
+
+    function r(c, o) {
+      let s = Number(l.slice(c, o));
+      i *= t, n = n * t + s, n >= Ce && (i = i + (n / Ce | 0), n = n % Ce)
+    }
+    return r(-24, -18), r(-18, -12), r(-12, -6), r(-6), [e, n, i]
+  }
+
+  function We(l, e) {
+    if (e >>> 0 <= 2097151) return "" + (Ce * e + (l >>> 0));
+    let t = l & 16777215,
+      n = (l >>> 24 | e << 8) >>> 0 & 16777215,
+      i = e >> 16 & 65535,
+      r = t + n * 6777216 + i * 6710656,
+      c = n + i * 8147497,
+      o = i * 2,
+      s = 1e7;
+    r >= s && (c += Math.floor(r / s), r %= s), c >= s && (o += Math.floor(c / s), c %= s);
+
+    function a(u, B) {
+      let w = u ? String(u) : "";
+      return B ? "0000000".slice(w.length) + w : w
+    }
+    return a(o, 0) + a(c, o) + a(r, 1)
+  }
+
+  function Ge(l, e) {
+    if (l >= 0) {
+      for (; l > 127;) e.push(l & 127 | 128), l = l >>> 7;
+      e.push(l)
+    } else {
+      for (let t = 0; t < 9; t++) e.push(l & 127 | 128), l = l >> 7;
+      e.push(1)
+    }
+  }
+
+  function Pr() {
+    let l = this.buf[this.pos++],
+      e = l & 127;
+    if (!(l & 128)) return this.assertBounds(), e;
+    if (l = this.buf[this.pos++], e |= (l & 127) << 7, !(l & 128)) return this.assertBounds(), e;
+    if (l = this.buf[this.pos++], e |= (l & 127) << 14, !(l & 128)) return this.assertBounds(), e;
+    if (l = this.buf[this.pos++], e |= (l & 127) << 21, !(l & 128)) return this.assertBounds(), e;
+    l = this.buf[this.pos++], e |= (l & 15) << 28;
+    for (let t = 5; l & 128 && t < 10; t++) l = this.buf[this.pos++];
+    if (l & 128) throw new Error("invalid varint");
+    return this.assertBounds(), e >>> 0
+  }
+  var x;
+
+  function ki() {
+    let l = new DataView(new ArrayBuffer(8));
+    x = globalThis.BigInt !== void 0 && typeof l.getBigInt64 == "function" && typeof l.getBigUint64 == "function" && typeof l.setBigInt64 == "function" && typeof l.setBigUint64 == "function" ? {
+      MIN: BigInt("-9223372036854775808"),
+      MAX: BigInt("9223372036854775807"),
+      UMIN: BigInt("0"),
+      UMAX: BigInt("18446744073709551615"),
+      C: BigInt,
+      V: l
+    } : void 0
+  }
+  ki();
+
+  function Ur(l) {
+    if (!l) throw new Error("BigInt unavailable, see https://github.com/timostamm/protobuf-ts/blob/v1.0.8/MANUAL.md#bigint-support")
+  }
+  var Er = /^-?[0-9]+$/,
+    Se = 4294967296,
+    Ne = 2147483648,
+    Oe = class {
+      constructor(e, t) {
+        this.lo = e | 0, this.hi = t | 0
+      }
+      isZero() {
+        return this.lo == 0 && this.hi == 0
+      }
+      toNumber() {
+        let e = this.hi * Se + (this.lo >>> 0);
+        if (!Number.isSafeInteger(e)) throw new Error("cannot convert to safe number");
+        return e
+      }
+    },
+    O = class extends Oe {
+      static from(e) {
+        if (x) switch (typeof e) {
+          case "string":
+            if (e == "0") return this.ZERO;
+            if (e == "") throw new Error("string is no integer");
+            e = x.C(e);
+          case "number":
+            if (e === 0) return this.ZERO;
+            e = x.C(e);
+          case "bigint":
+            if (!e) return this.ZERO;
+            if (e < x.UMIN) throw new Error("signed value for ulong");
+            if (e > x.UMAX) throw new Error("ulong too large");
+            return x.V.setBigUint64(0, e, !0), new O(x.V.getInt32(0, !0), x.V.getInt32(4, !0))
+        } else switch (typeof e) {
+          case "string":
+            if (e == "0") return this.ZERO;
+            if (e = e.trim(), !Er.test(e)) throw new Error("string is no integer");
+            let [t, n, i] = ve(e);
+            if (t) throw new Error("signed value for ulong");
+            return new O(n, i);
+          case "number":
+            if (e == 0) return this.ZERO;
+            if (!Number.isSafeInteger(e)) throw new Error("number is no integer");
+            if (e < 0) throw new Error("signed value for ulong");
+            return new O(e, e / Se)
+        }
+        throw new Error("unknown value " + typeof e)
+      }
+      toString() {
+        return x ? this.toBigInt().toString() : We(this.lo, this.hi)
+      }
+      toBigInt() {
+        return Ur(x), x.V.setInt32(0, this.lo, !0), x.V.setInt32(4, this.hi, !0), x.V.getBigUint64(0, !0)
+      }
+    };
+  O.ZERO = new O(0, 0);
+  var T = class extends Oe {
+    static from(e) {
+      if (x) switch (typeof e) {
+        case "string":
+          if (e == "0") return this.ZERO;
+          if (e == "") throw new Error("string is no integer");
+          e = x.C(e);
+        case "number":
+          if (e === 0) return this.ZERO;
+          e = x.C(e);
+        case "bigint":
+          if (!e) return this.ZERO;
+          if (e < x.MIN) throw new Error("signed long too small");
+          if (e > x.MAX) throw new Error("signed long too large");
+          return x.V.setBigInt64(0, e, !0), new T(x.V.getInt32(0, !0), x.V.getInt32(4, !0))
+      } else switch (typeof e) {
+        case "string":
+          if (e == "0") return this.ZERO;
+          if (e = e.trim(), !Er.test(e)) throw new Error("string is no integer");
+          let [t, n, i] = ve(e);
+          if (t) {
+            if (i > Ne || i == Ne && n != 0) throw new Error("signed long too small")
+          } else if (i >= Ne) throw new Error("signed long too large");
+          let r = new T(n, i);
+          return t ? r.negate() : r;
+        case "number":
+          if (e == 0) return this.ZERO;
+          if (!Number.isSafeInteger(e)) throw new Error("number is no integer");
+          return e > 0 ? new T(e, e / Se) : new T(-e, -e / Se).negate()
+      }
+      throw new Error("unknown value " + typeof e)
+    }
+    isNegative() {
+      return (this.hi & Ne) !== 0
+    }
+    negate() {
+      let e = ~this.hi,
+        t = this.lo;
+      return t ? t = ~t + 1 : e += 1, new T(t, e)
+    }
+    toString() {
+      if (x) return this.toBigInt().toString();
+      if (this.isNegative()) {
+        let e = this.negate();
+        return "-" + We(e.lo, e.hi)
+      }
+      return We(this.lo, this.hi)
+    }
+    toBigInt() {
+      return Ur(x), x.V.setInt32(0, this.lo, !0), x.V.setInt32(4, this.hi, !0), x.V.getBigInt64(0, !0)
+    }
+  };
+  T.ZERO = new T(0, 0);
+  var Fr = {
+    readUnknownField: !0,
+    readerFactory: l => new Ke(l)
+  };
+
+  function Lr(l) {
+    return l ? Object.assign(Object.assign({}, Fr), l) : Fr
+  }
+  var Ke = class {
+    constructor(e, t) {
+      this.varint64 = Or, this.uint32 = Pr, this.buf = e, this.len = e.length, this.pos = 0, this.view = new DataView(e.buffer, e.byteOffset, e.byteLength), this.textDecoder = t ?? new TextDecoder("utf-8", {
+        fatal: !0,
+        ignoreBOM: !0
+      })
+    }
+    tag() {
+      let e = this.uint32(),
+        t = e >>> 3,
+        n = e & 7;
+      if (t <= 0 || n < 0 || n > 5) throw new Error("illegal tag: field no " + t + " wire type " + n);
+      return [t, n]
+    }
+    skip(e) {
+      let t = this.pos;
+      switch (e) {
+        case f.Varint:
+          for (; this.buf[this.pos++] & 128;);
+          break;
+        case f.Bit64:
+          this.pos += 4;
+        case f.Bit32:
+          this.pos += 4;
+          break;
+        case f.LengthDelimited:
+          let n = this.uint32();
+          this.pos += n;
+          break;
+        case f.StartGroup:
+          let i;
+          for (;
+            (i = this.tag()[1]) !== f.EndGroup;) this.skip(i);
+          break;
+        default:
+          throw new Error("cant skip wire type " + e)
+      }
+      return this.assertBounds(), this.buf.subarray(t, this.pos)
+    }
+    assertBounds() {
+      if (this.pos > this.len) throw new RangeError("premature EOF")
+    }
+    int32() {
+      return this.uint32() | 0
+    }
+    sint32() {
+      let e = this.uint32();
+      return e >>> 1 ^ -(e & 1)
+    }
+    int64() {
+      return new T(...this.varint64())
+    }
+    uint64() {
+      return new O(...this.varint64())
+    }
+    sint64() {
+      let [e, t] = this.varint64(), n = -(e & 1);
+      return e = (e >>> 1 | (t & 1) << 31) ^ n, t = t >>> 1 ^ n, new T(e, t)
+    }
+    bool() {
+      let [e, t] = this.varint64();
+      return e !== 0 || t !== 0
+    }
+    fixed32() {
+      return this.view.getUint32((this.pos += 4) - 4, !0)
+    }
+    sfixed32() {
+      return this.view.getInt32((this.pos += 4) - 4, !0)
+    }
+    fixed64() {
+      return new O(this.sfixed32(), this.sfixed32())
+    }
+    sfixed64() {
+      return new T(this.sfixed32(), this.sfixed32())
+    }
+    float() {
+      return this.view.getFloat32((this.pos += 4) - 4, !0)
+    }
+    double() {
+      return this.view.getFloat64((this.pos += 8) - 8, !0)
+    }
+    bytes() {
+      let e = this.uint32(),
+        t = this.pos;
+      return this.pos += e, this.assertBounds(), this.buf.subarray(t, t + e)
+    }
+    string() {
+      return this.textDecoder.decode(this.bytes())
+    }
+  };
+  var ha = g(h());
+  var ua = g(h());
+
+  function R(l, e) {
+    if (!l) throw new Error(e)
+  }
+  var Ri = 34028234663852886e22,
+    wi = -34028234663852886e22,
+    Bi = 4294967295,
+    Ii = 2147483647,
+    Ti = -2147483648;
+
+  function H(l) {
+    if (typeof l != "number") throw new Error("invalid int 32: " + typeof l);
+    if (!Number.isInteger(l) || l > Ii || l < Ti) throw new Error("invalid int 32: " + l)
+  }
+
+  function X(l) {
+    if (typeof l != "number") throw new Error("invalid uint 32: " + typeof l);
+    if (!Number.isInteger(l) || l > Bi || l < 0) throw new Error("invalid uint 32: " + l)
+  }
+
+  function ee(l) {
+    if (typeof l != "number") throw new Error("invalid float 32: " + typeof l);
+    if (Number.isFinite(l) && (l > Ri || l < wi)) throw new Error("invalid float 32: " + l)
+  }
+  var Ar = {
+    writeUnknownFields: !0,
+    writerFactory: () => new He
+  };
+
+  function Dr(l) {
+    return l ? Object.assign(Object.assign({}, Ar), l) : Ar
+  }
+  var He = class {
+    constructor(e) {
+      this.stack = [], this.textEncoder = e ?? new TextEncoder, this.chunks = [], this.buf = []
+    }
+    finish() {
+      this.chunks.push(new Uint8Array(this.buf));
+      let e = 0;
+      for (let i = 0; i < this.chunks.length; i++) e += this.chunks[i].length;
+      let t = new Uint8Array(e),
+        n = 0;
+      for (let i = 0; i < this.chunks.length; i++) t.set(this.chunks[i], n), n += this.chunks[i].length;
+      return this.chunks = [], t
+    }
+    fork() {
+      return this.stack.push({
+        chunks: this.chunks,
+        buf: this.buf
+      }), this.chunks = [], this.buf = [], this
+    }
+    join() {
+      let e = this.finish(),
+        t = this.stack.pop();
+      if (!t) throw new Error("invalid state, fork stack empty");
+      return this.chunks = t.chunks, this.buf = t.buf, this.uint32(e.byteLength), this.raw(e)
+    }
+    tag(e, t) {
+      return this.uint32((e << 3 | t) >>> 0)
+    }
+    raw(e) {
+      return this.buf.length && (this.chunks.push(new Uint8Array(this.buf)), this.buf = []), this.chunks.push(e), this
+    }
+    uint32(e) {
+      for (X(e); e > 127;) this.buf.push(e & 127 | 128), e = e >>> 7;
+      return this.buf.push(e), this
+    }
+    int32(e) {
+      return H(e), Ge(e, this.buf), this
+    }
+    bool(e) {
+      return this.buf.push(e ? 1 : 0), this
+    }
+    bytes(e) {
+      return this.uint32(e.byteLength), this.raw(e)
+    }
+    string(e) {
+      let t = this.textEncoder.encode(e);
+      return this.uint32(t.byteLength), this.raw(t)
+    }
+    float(e) {
+      ee(e);
+      let t = new Uint8Array(4);
+      return new DataView(t.buffer).setFloat32(0, e, !0), this.raw(t)
+    }
+    double(e) {
+      let t = new Uint8Array(8);
+      return new DataView(t.buffer).setFloat64(0, e, !0), this.raw(t)
+    }
+    fixed32(e) {
+      X(e);
+      let t = new Uint8Array(4);
+      return new DataView(t.buffer).setUint32(0, e, !0), this.raw(t)
+    }
+    sfixed32(e) {
+      H(e);
+      let t = new Uint8Array(4);
+      return new DataView(t.buffer).setInt32(0, e, !0), this.raw(t)
+    }
+    sint32(e) {
+      return H(e), e = (e << 1 ^ e >> 31) >>> 0, Ge(e, this.buf), this
+    }
+    sfixed64(e) {
+      let t = new Uint8Array(8),
+        n = new DataView(t.buffer),
+        i = T.from(e);
+      return n.setInt32(0, i.lo, !0), n.setInt32(4, i.hi, !0), this.raw(t)
+    }
+    fixed64(e) {
+      let t = new Uint8Array(8),
+        n = new DataView(t.buffer),
+        i = O.from(e);
+      return n.setInt32(0, i.lo, !0), n.setInt32(4, i.hi, !0), this.raw(t)
+    }
+    int64(e) {
+      let t = T.from(e);
+      return xe(t.lo, t.hi, this.buf), this
+    }
+    sint64(e) {
+      let t = T.from(e),
+        n = t.hi >> 31,
+        i = t.lo << 1 ^ n,
+        r = (t.hi << 1 | t.lo >>> 31) ^ n;
+      return xe(i, r, this.buf), this
+    }
+    uint64(e) {
+      let t = O.from(e);
+      return xe(t.lo, t.hi, this.buf), this
+    }
+  };
+  var ga = g(h()),
+    $r = {
+      emitDefaultValues: !1,
+      enumAsInteger: !1,
+      useProtoFieldName: !1,
+      prettySpaces: 0
+    },
+    jr = {
+      ignoreUnknownFields: !1
+    };
+
+  function Vr(l) {
+    return l ? Object.assign(Object.assign({}, jr), l) : jr
+  }
+
+  function Mr(l) {
+    return l ? Object.assign(Object.assign({}, $r), l) : $r
+  }
+  var ka = g(h()),
+    Pe = Symbol.for("protobuf-ts/message-type");
+  var Ao = g(h());
+  var Ta = g(h());
+  var wa = g(h());
+
+  function _e(l) {
+    let e = !1,
+      t = [];
+    for (let n = 0; n < l.length; n++) {
+      let i = l.charAt(n);
+      i == "_" ? e = !0 : /\d/.test(i) ? (t.push(i), e = !0) : e ? (t.push(i.toUpperCase()), e = !1) : n == 0 ? t.push(i.toLowerCase()) : t.push(i)
+    }
+    return t.join("")
+  }
+  var p;
+  (function(l) {
+    l[l.DOUBLE = 1] = "DOUBLE", l[l.FLOAT = 2] = "FLOAT", l[l.INT64 = 3] = "INT64", l[l.UINT64 = 4] = "UINT64", l[l.INT32 = 5] = "INT32", l[l.FIXED64 = 6] = "FIXED64", l[l.FIXED32 = 7] = "FIXED32", l[l.BOOL = 8] = "BOOL", l[l.STRING = 9] = "STRING", l[l.BYTES = 12] = "BYTES", l[l.UINT32 = 13] = "UINT32", l[l.SFIXED32 = 15] = "SFIXED32", l[l.SFIXED64 = 16] = "SFIXED64", l[l.SINT32 = 17] = "SINT32", l[l.SINT64 = 18] = "SINT64"
+  })(p || (p = {}));
+  var L;
+  (function(l) {
+    l[l.BIGINT = 0] = "BIGINT", l[l.STRING = 1] = "STRING", l[l.NUMBER = 2] = "NUMBER"
+  })(L || (L = {}));
+  var ye;
+  (function(l) {
+    l[l.NO = 0] = "NO", l[l.PACKED = 1] = "PACKED", l[l.UNPACKED = 2] = "UNPACKED"
+  })(ye || (ye = {}));
+
+  function vr(l) {
+    var e, t, n, i;
+    return l.localName = (e = l.localName) !== null && e !== void 0 ? e : _e(l.name), l.jsonName = (t = l.jsonName) !== null && t !== void 0 ? t : _e(l.name), l.repeat = (n = l.repeat) !== null && n !== void 0 ? n : ye.NO, l.opt = (i = l.opt) !== null && i !== void 0 ? i : l.repeat || l.oneof ? !1 : l.kind == "message", l
+  }
+  var Oa = g(h());
+  var xa = g(h());
+
+  function Gr(l) {
+    if (typeof l != "object" || l === null || !l.hasOwnProperty("oneofKind")) return !1;
+    switch (typeof l.oneofKind) {
+      case "string":
+        return l[l.oneofKind] === void 0 ? !1 : Object.keys(l).length == 2;
+      case "undefined":
+        return Object.keys(l).length == 1;
+      default:
+        return !1
+    }
+  }
+  var Ue = class {
+    constructor(e) {
+      var t;
+      this.fields = (t = e.fields) !== null && t !== void 0 ? t : []
+    }
+    prepare() {
+      if (this.data) return;
+      let e = [],
+        t = [],
+        n = [];
+      for (let i of this.fields)
+        if (i.oneof) n.includes(i.oneof) || (n.push(i.oneof), e.push(i.oneof), t.push(i.oneof));
+        else switch (t.push(i.localName), i.kind) {
+          case "scalar":
+          case "enum":
+            (!i.opt || i.repeat) && e.push(i.localName);
+            break;
+          case "message":
+            i.repeat && e.push(i.localName);
+            break;
+          case "map":
+            e.push(i.localName);
+            break
+        }
+      this.data = {
+        req: e,
+        known: t,
+        oneofs: Object.values(n)
+      }
+    }
+    is(e, t, n = !1) {
+      if (t < 0) return !0;
+      if (e == null || typeof e != "object") return !1;
+      this.prepare();
+      let i = Object.keys(e),
+        r = this.data;
+      if (i.length < r.req.length || r.req.some(c => !i.includes(c)) || !n && i.some(c => !r.known.includes(c))) return !1;
+      if (t < 1) return !0;
+      for (let c of r.oneofs) {
+        let o = e[c];
+        if (!Gr(o)) return !1;
+        if (o.oneofKind === void 0) continue;
+        let s = this.fields.find(a => a.localName === o.oneofKind);
+        if (!s || !this.field(o[o.oneofKind], s, n, t)) return !1
+      }
+      for (let c of this.fields)
+        if (c.oneof === void 0 && !this.field(e[c.localName], c, n, t)) return !1;
+      return !0
+    }
+    field(e, t, n, i) {
+      let r = t.repeat;
+      switch (t.kind) {
+        case "scalar":
+          return e === void 0 ? t.opt : r ? this.scalars(e, t.T, i, t.L) : this.scalar(e, t.T, t.L);
+        case "enum":
+          return e === void 0 ? t.opt : r ? this.scalars(e, p.INT32, i) : this.scalar(e, p.INT32);
+        case "message":
+          return e === void 0 ? !0 : r ? this.messages(e, t.T(), n, i) : this.message(e, t.T(), n, i);
+        case "map":
+          if (typeof e != "object" || e === null) return !1;
+          if (i < 2) return !0;
+          if (!this.mapKeys(e, t.K, i)) return !1;
+          switch (t.V.kind) {
+            case "scalar":
+              return this.scalars(Object.values(e), t.V.T, i, t.V.L);
+            case "enum":
+              return this.scalars(Object.values(e), p.INT32, i);
+            case "message":
+              return this.messages(Object.values(e), t.V.T(), n, i)
+          }
+          break
+      }
+      return !0
+    }
+    message(e, t, n, i) {
+      return n ? t.isAssignable(e, i) : t.is(e, i)
+    }
+    messages(e, t, n, i) {
+      if (!Array.isArray(e)) return !1;
+      if (i < 2) return !0;
+      if (n) {
+        for (let r = 0; r < e.length && r < i; r++)
+          if (!t.isAssignable(e[r], i - 1)) return !1
+      } else
+        for (let r = 0; r < e.length && r < i; r++)
+          if (!t.is(e[r], i - 1)) return !1;
+      return !0
+    }
+    scalar(e, t, n) {
+      let i = typeof e;
+      switch (t) {
+        case p.UINT64:
+        case p.FIXED64:
+        case p.INT64:
+        case p.SFIXED64:
+        case p.SINT64:
+          switch (n) {
+            case L.BIGINT:
+              return i == "bigint";
+            case L.NUMBER:
+              return i == "number" && !isNaN(e);
+            default:
+              return i == "string"
+          }
+        case p.BOOL:
+          return i == "boolean";
+        case p.STRING:
+          return i == "string";
+        case p.BYTES:
+          return e instanceof Uint8Array;
+        case p.DOUBLE:
+        case p.FLOAT:
+          return i == "number" && !isNaN(e);
+        default:
+          return i == "number" && Number.isInteger(e)
+      }
+    }
+    scalars(e, t, n, i) {
+      if (!Array.isArray(e)) return !1;
+      if (n < 2) return !0;
+      if (Array.isArray(e)) {
+        for (let r = 0; r < e.length && r < n; r++)
+          if (!this.scalar(e[r], t, i)) return !1
+      }
+      return !0
+    }
+    mapKeys(e, t, n) {
+      let i = Object.keys(e);
+      switch (t) {
+        case p.INT32:
+        case p.FIXED32:
+        case p.SFIXED32:
+        case p.SINT32:
+        case p.UINT32:
+          return this.scalars(i.slice(0, n).map(r => parseInt(r)), t, n);
+        case p.BOOL:
+          return this.scalars(i.slice(0, n).map(r => r == "true" ? !0 : r == "false" ? !1 : r), t, n);
+        default:
+          return this.scalars(i, t, n, L.STRING)
+      }
+    }
+  };
+  var Ma = g(h());
+  var Ea = g(h());
+
+  function D(l, e) {
+    switch (e) {
+      case L.BIGINT:
+        return l.toBigInt();
+      case L.NUMBER:
+        return l.toNumber();
+      default:
+        return l.toString()
+    }
+  }
+  var Ee = class {
+    constructor(e) {
+      this.info = e
+    }
+    prepare() {
+      var e;
+      if (this.fMap === void 0) {
+        this.fMap = {};
+        let t = (e = this.info.fields) !== null && e !== void 0 ? e : [];
+        for (let n of t) this.fMap[n.name] = n, this.fMap[n.jsonName] = n, this.fMap[n.localName] = n
+      }
+    }
+    assert(e, t, n) {
+      if (!e) {
+        let i = Be(n);
+        throw (i == "number" || i == "boolean") && (i = n.toString()), new Error(`Cannot parse JSON ${i} for ${this.info.typeName}#${t}`)
+      }
+    }
+    read(e, t, n) {
+      this.prepare();
+      let i = [];
+      for (let [r, c] of Object.entries(e)) {
+        let o = this.fMap[r];
+        if (!o) {
+          if (!n.ignoreUnknownFields) throw new Error(`Found unknown field while reading ${this.info.typeName} from JSON format. JSON key: ${r}`);
+          continue
+        }
+        let s = o.localName,
+          a;
+        if (o.oneof) {
+          if (c === null && (o.kind !== "enum" || o.T()[0] !== "google.protobuf.NullValue")) continue;
+          if (i.includes(o.oneof)) throw new Error(`Multiple members of the oneof group "${o.oneof}" of ${this.info.typeName} are present in JSON.`);
+          i.push(o.oneof), a = t[o.oneof] = {
+            oneofKind: s
+          }
+        } else a = t;
+        if (o.kind == "map") {
+          if (c === null) continue;
+          this.assert(Sr(c), o.name, c);
+          let u = a[s];
+          for (let [B, w] of Object.entries(c)) {
+            this.assert(w !== null, o.name + " map value", null);
+            let b;
+            switch (o.V.kind) {
+              case "message":
+                b = o.V.T().internalJsonRead(w, n);
+                break;
+              case "enum":
+                if (b = this.enum(o.V.T(), w, o.name, n.ignoreUnknownFields), b === !1) continue;
+                break;
+              case "scalar":
+                b = this.scalar(w, o.V.T, o.V.L, o.name);
+                break
+            }
+            this.assert(b !== void 0, o.name + " map value", w);
+            let I = B;
+            o.K == p.BOOL && (I = I == "true" ? !0 : I == "false" ? !1 : I), I = this.scalar(I, o.K, L.STRING, o.name).toString(), u[I] = b
+          }
+        } else if (o.repeat) {
+          if (c === null) continue;
+          this.assert(Array.isArray(c), o.name, c);
+          let u = a[s];
+          for (let B of c) {
+            this.assert(B !== null, o.name, null);
+            let w;
+            switch (o.kind) {
+              case "message":
+                w = o.T().internalJsonRead(B, n);
+                break;
+              case "enum":
+                if (w = this.enum(o.T(), B, o.name, n.ignoreUnknownFields), w === !1) continue;
+                break;
+              case "scalar":
+                w = this.scalar(B, o.T, o.L, o.name);
+                break
+            }
+            this.assert(w !== void 0, o.name, c), u.push(w)
+          }
+        } else switch (o.kind) {
+          case "message":
+            if (c === null && o.T().typeName != "google.protobuf.Value") {
+              this.assert(o.oneof === void 0, o.name + " (oneof member)", null);
+              continue
+            }
+            a[s] = o.T().internalJsonRead(c, n, a[s]);
+            break;
+          case "enum":
+            let u = this.enum(o.T(), c, o.name, n.ignoreUnknownFields);
+            if (u === !1) continue;
+            a[s] = u;
+            break;
+          case "scalar":
+            a[s] = this.scalar(c, o.T, o.L, o.name);
+            break
+        }
+      }
+    }
+    enum(e, t, n, i) {
+      if (e[0] == "google.protobuf.NullValue" && R(t === null || t === "NULL_VALUE", `Unable to parse field ${this.info.typeName}#${n}, enum ${e[0]} only accepts null.`), t === null) return 0;
+      switch (typeof t) {
+        case "number":
+          return R(Number.isInteger(t), `Unable to parse field ${this.info.typeName}#${n}, enum can only be integral number, got ${t}.`), t;
+        case "string":
+          let r = t;
+          e[2] && t.substring(0, e[2].length) === e[2] && (r = t.substring(e[2].length));
+          let c = e[1][r];
+          return typeof c > "u" && i ? !1 : (R(typeof c == "number", `Unable to parse field ${this.info.typeName}#${n}, enum ${e[0]} has no value for "${t}".`), c)
+      }
+      R(!1, `Unable to parse field ${this.info.typeName}#${n}, cannot parse enum value from ${typeof t}".`)
+    }
+    scalar(e, t, n, i) {
+      let r;
+      try {
+        switch (t) {
+          case p.DOUBLE:
+          case p.FLOAT:
+            if (e === null) return 0;
+            if (e === "NaN") return Number.NaN;
+            if (e === "Infinity") return Number.POSITIVE_INFINITY;
+            if (e === "-Infinity") return Number.NEGATIVE_INFINITY;
+            if (e === "") {
+              r = "empty string";
+              break
+            }
+            if (typeof e == "string" && e.trim().length !== e.length) {
+              r = "extra whitespace";
+              break
+            }
+            if (typeof e != "string" && typeof e != "number") break;
+            let c = Number(e);
+            if (Number.isNaN(c)) {
+              r = "not a number";
+              break
+            }
+            if (!Number.isFinite(c)) {
+              r = "too large or small";
+              break
+            }
+            return t == p.FLOAT && ee(c), c;
+          case p.INT32:
+          case p.FIXED32:
+          case p.SFIXED32:
+          case p.SINT32:
+          case p.UINT32:
+            if (e === null) return 0;
+            let o;
+            if (typeof e == "number" ? o = e : e === "" ? r = "empty string" : typeof e == "string" && (e.trim().length !== e.length ? r = "extra whitespace" : o = Number(e)), o === void 0) break;
+            return t == p.UINT32 ? X(o) : H(o), o;
+          case p.INT64:
+          case p.SFIXED64:
+          case p.SINT64:
+            if (e === null) return D(T.ZERO, n);
+            if (typeof e != "number" && typeof e != "string") break;
+            return D(T.from(e), n);
+          case p.FIXED64:
+          case p.UINT64:
+            if (e === null) return D(O.ZERO, n);
+            if (typeof e != "number" && typeof e != "string") break;
+            return D(O.from(e), n);
+          case p.BOOL:
+            if (e === null) return !1;
+            if (typeof e != "boolean") break;
+            return e;
+          case p.STRING:
+            if (e === null) return "";
+            if (typeof e != "string") {
+              r = "extra whitespace";
+              break
+            }
+            try {
+              encodeURIComponent(e)
+            } catch (s) {
+              s = "invalid UTF8";
+              break
+            }
+            return e;
+          case p.BYTES:
+            if (e === null || e === "") return new Uint8Array(0);
+            if (typeof e != "string") break;
+            return Te(e)
+        }
+      } catch (c) {
+        r = c.message
+      }
+      this.assert(!1, i + (r ? " - " + r : ""), e)
+    }
+  };
+  var Ja = g(h());
+  var Fe = class {
+    constructor(e) {
+      var t;
+      this.fields = (t = e.fields) !== null && t !== void 0 ? t : []
+    }
+    write(e, t) {
+      let n = {},
+        i = e;
+      for (let r of this.fields) {
+        if (!r.oneof) {
+          let a = this.field(r, i[r.localName], t);
+          a !== void 0 && (n[t.useProtoFieldName ? r.name : r.jsonName] = a);
+          continue
+        }
+        let c = i[r.oneof];
+        if (c.oneofKind !== r.localName) continue;
+        let o = r.kind == "scalar" || r.kind == "enum" ? Object.assign(Object.assign({}, t), {
+            emitDefaultValues: !0
+          }) : t,
+          s = this.field(r, c[r.localName], o);
+        R(s !== void 0), n[t.useProtoFieldName ? r.name : r.jsonName] = s
+      }
+      return n
+    }
+    field(e, t, n) {
+      let i;
+      if (e.kind == "map") {
+        R(typeof t == "object" && t !== null);
+        let r = {};
+        switch (e.V.kind) {
+          case "scalar":
+            for (let [s, a] of Object.entries(t)) {
+              let u = this.scalar(e.V.T, a, e.name, !1, !0);
+              R(u !== void 0), r[s.toString()] = u
+            }
+            break;
+          case "message":
+            let c = e.V.T();
+            for (let [s, a] of Object.entries(t)) {
+              let u = this.message(c, a, e.name, n);
+              R(u !== void 0), r[s.toString()] = u
+            }
+            break;
+          case "enum":
+            let o = e.V.T();
+            for (let [s, a] of Object.entries(t)) {
+              R(a === void 0 || typeof a == "number");
+              let u = this.enum(o, a, e.name, !1, !0, n.enumAsInteger);
+              R(u !== void 0), r[s.toString()] = u
+            }
+            break
+        }(n.emitDefaultValues || Object.keys(r).length > 0) && (i = r)
+      } else if (e.repeat) {
+        R(Array.isArray(t));
+        let r = [];
+        switch (e.kind) {
+          case "scalar":
+            for (let s = 0; s < t.length; s++) {
+              let a = this.scalar(e.T, t[s], e.name, e.opt, !0);
+              R(a !== void 0), r.push(a)
+            }
+            break;
+          case "enum":
+            let c = e.T();
+            for (let s = 0; s < t.length; s++) {
+              R(t[s] === void 0 || typeof t[s] == "number");
+              let a = this.enum(c, t[s], e.name, e.opt, !0, n.enumAsInteger);
+              R(a !== void 0), r.push(a)
+            }
+            break;
+          case "message":
+            let o = e.T();
+            for (let s = 0; s < t.length; s++) {
+              let a = this.message(o, t[s], e.name, n);
+              R(a !== void 0), r.push(a)
+            }
+            break
+        }(n.emitDefaultValues || r.length > 0 || n.emitDefaultValues) && (i = r)
+      } else switch (e.kind) {
+        case "scalar":
+          i = this.scalar(e.T, t, e.name, e.opt, n.emitDefaultValues);
+          break;
+        case "enum":
+          i = this.enum(e.T(), t, e.name, e.opt, n.emitDefaultValues, n.enumAsInteger);
+          break;
+        case "message":
+          i = this.message(e.T(), t, e.name, n);
+          break
+      }
+      return i
+    }
+    enum(e, t, n, i, r, c) {
+      if (e[0] == "google.protobuf.NullValue") return !r && !i ? void 0 : null;
+      if (t === void 0) {
+        R(i);
+        return
+      }
+      if (!(t === 0 && !r && !i)) return R(typeof t == "number"), R(Number.isInteger(t)), c || !e[1].hasOwnProperty(t) ? t : e[2] ? e[2] + e[1][t] : e[1][t]
+    }
+    message(e, t, n, i) {
+      return t === void 0 ? i.emitDefaultValues ? null : void 0 : e.internalJsonWrite(t, i)
+    }
+    scalar(e, t, n, i, r) {
+      if (t === void 0) {
+        R(i);
+        return
+      }
+      let c = r || i;
+      switch (e) {
+        case p.INT32:
+        case p.SFIXED32:
+        case p.SINT32:
+          return t === 0 ? c ? 0 : void 0 : (H(t), t);
+        case p.FIXED32:
+        case p.UINT32:
+          return t === 0 ? c ? 0 : void 0 : (X(t), t);
+        case p.FLOAT:
+          ee(t);
+        case p.DOUBLE:
+          return t === 0 ? c ? 0 : void 0 : (R(typeof t == "number"), Number.isNaN(t) ? "NaN" : t === Number.POSITIVE_INFINITY ? "Infinity" : t === Number.NEGATIVE_INFINITY ? "-Infinity" : t);
+        case p.STRING:
+          return t === "" ? c ? "" : void 0 : (R(typeof t == "string"), t);
+        case p.BOOL:
+          return t === !1 ? c ? !1 : void 0 : (R(typeof t == "boolean"), t);
+        case p.UINT64:
+        case p.FIXED64:
+          R(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+          let o = O.from(t);
+          return o.isZero() && !c ? void 0 : o.toString();
+        case p.INT64:
+        case p.SFIXED64:
+        case p.SINT64:
+          R(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+          let s = T.from(t);
+          return s.isZero() && !c ? void 0 : s.toString();
+        case p.BYTES:
+          return R(t instanceof Uint8Array), t.byteLength ? Q(t) : c ? "" : void 0
+      }
+    }
+  };
+  var io = g(h());
+  var Za = g(h());
+
+  function he(l, e = L.STRING) {
+    switch (l) {
+      case p.BOOL:
+        return !1;
+      case p.UINT64:
+      case p.FIXED64:
+        return D(O.ZERO, e);
+      case p.INT64:
+      case p.SFIXED64:
+      case p.SINT64:
+        return D(T.ZERO, e);
+      case p.DOUBLE:
+      case p.FLOAT:
+        return 0;
+      case p.BYTES:
+        return new Uint8Array(0);
+      case p.STRING:
+        return "";
+      default:
+        return 0
+    }
+  }
+  var Le = class {
+    constructor(e) {
+      this.info = e
+    }
+    prepare() {
+      var e;
+      if (!this.fieldNoToField) {
+        let t = (e = this.info.fields) !== null && e !== void 0 ? e : [];
+        this.fieldNoToField = new Map(t.map(n => [n.no, n]))
+      }
+    }
+    read(e, t, n, i) {
+      this.prepare();
+      let r = i === void 0 ? e.len : e.pos + i;
+      for (; e.pos < r;) {
+        let [c, o] = e.tag(), s = this.fieldNoToField.get(c);
+        if (!s) {
+          let w = n.readUnknownField;
+          if (w == "throw") throw new Error(`Unknown field ${c} (wire type ${o}) for ${this.info.typeName}`);
+          let b = e.skip(o);
+          w !== !1 && (w === !0 ? d.onRead : w)(this.info.typeName, t, c, o, b);
+          continue
+        }
+        let a = t,
+          u = s.repeat,
+          B = s.localName;
+        switch (s.oneof && (a = a[s.oneof], a.oneofKind !== B && (a = t[s.oneof] = {
+            oneofKind: B
+          })), s.kind) {
+          case "scalar":
+          case "enum":
+            let w = s.kind == "enum" ? p.INT32 : s.T,
+              b = s.kind == "scalar" ? s.L : void 0;
+            if (u) {
+              let N = a[B];
+              if (o == f.LengthDelimited && w != p.STRING && w != p.BYTES) {
+                let k = e.uint32() + e.pos;
+                for (; e.pos < k;) N.push(this.scalar(e, w, b))
+              } else N.push(this.scalar(e, w, b))
+            } else a[B] = this.scalar(e, w, b);
+            break;
+          case "message":
+            if (u) {
+              let N = a[B],
+                k = s.T().internalBinaryRead(e, e.uint32(), n);
+              N.push(k)
+            } else a[B] = s.T().internalBinaryRead(e, e.uint32(), n, a[B]);
+            break;
+          case "map":
+            let [I, $] = this.mapEntry(s, e, n);
+            a[B][I] = $;
+            break
+        }
+      }
+    }
+    mapEntry(e, t, n) {
+      let i = t.uint32(),
+        r = t.pos + i,
+        c, o;
+      for (; t.pos < r;) {
+        let [s, a] = t.tag();
+        switch (s) {
+          case 1:
+            e.K == p.BOOL ? c = t.bool().toString() : c = this.scalar(t, e.K, L.STRING);
+            break;
+          case 2:
+            switch (e.V.kind) {
+              case "scalar":
+                o = this.scalar(t, e.V.T, e.V.L);
+                break;
+              case "enum":
+                o = t.int32();
+                break;
+              case "message":
+                o = e.V.T().internalBinaryRead(t, t.uint32(), n);
+                break
+            }
+            break;
+          default:
+            throw new Error(`Unknown field ${s} (wire type ${a}) in map entry for ${this.info.typeName}#${e.name}`)
+        }
+      }
+      if (c === void 0) {
+        let s = he(e.K);
+        c = e.K == p.BOOL ? s.toString() : s
+      }
+      if (o === void 0) switch (e.V.kind) {
+        case "scalar":
+          o = he(e.V.T, e.V.L);
+          break;
+        case "enum":
+          o = 0;
+          break;
+        case "message":
+          o = e.V.T().create();
+          break
+      }
+      return [c, o]
+    }
+    scalar(e, t, n) {
+      switch (t) {
+        case p.INT32:
+          return e.int32();
+        case p.STRING:
+          return e.string();
+        case p.BOOL:
+          return e.bool();
+        case p.DOUBLE:
+          return e.double();
+        case p.FLOAT:
+          return e.float();
+        case p.INT64:
+          return D(e.int64(), n);
+        case p.UINT64:
+          return D(e.uint64(), n);
+        case p.FIXED64:
+          return D(e.fixed64(), n);
+        case p.FIXED32:
+          return e.fixed32();
+        case p.BYTES:
+          return e.bytes();
+        case p.UINT32:
+          return e.uint32();
+        case p.SFIXED32:
+          return e.sfixed32();
+        case p.SFIXED64:
+          return D(e.sfixed64(), n);
+        case p.SINT32:
+          return e.sint32();
+        case p.SINT64:
+          return D(e.sint64(), n)
+      }
+    }
+  };
+  var uo = g(h());
+  var Ae = class {
+    constructor(e) {
+      this.info = e
+    }
+    prepare() {
+      if (!this.fields) {
+        let e = this.info.fields ? this.info.fields.concat() : [];
+        this.fields = e.sort((t, n) => t.no - n.no)
+      }
+    }
+    write(e, t, n) {
+      this.prepare();
+      for (let r of this.fields) {
+        let c, o, s = r.repeat,
+          a = r.localName;
+        if (r.oneof) {
+          let u = e[r.oneof];
+          if (u.oneofKind !== a) continue;
+          c = u[a], o = !0
+        } else c = e[a], o = !1;
+        switch (r.kind) {
+          case "scalar":
+          case "enum":
+            let u = r.kind == "enum" ? p.INT32 : r.T;
+            if (s)
+              if (R(Array.isArray(c)), s == ye.PACKED) this.packed(t, u, r.no, c);
+              else
+                for (let B of c) this.scalar(t, u, r.no, B, !0);
+            else c === void 0 ? R(r.opt) : this.scalar(t, u, r.no, c, o || r.opt);
+            break;
+          case "message":
+            if (s) {
+              R(Array.isArray(c));
+              for (let B of c) this.message(t, n, r.T(), r.no, B)
+            } else this.message(t, n, r.T(), r.no, c);
+            break;
+          case "map":
+            R(typeof c == "object" && c !== null);
+            for (let [B, w] of Object.entries(c)) this.mapEntry(t, n, r, B, w);
+            break
+        }
+      }
+      let i = n.writeUnknownFields;
+      i !== !1 && (i === !0 ? d.onWrite : i)(this.info.typeName, e, t)
+    }
+    mapEntry(e, t, n, i, r) {
+      e.tag(n.no, f.LengthDelimited), e.fork();
+      let c = i;
+      switch (n.K) {
+        case p.INT32:
+        case p.FIXED32:
+        case p.UINT32:
+        case p.SFIXED32:
+        case p.SINT32:
+          c = Number.parseInt(i);
+          break;
+        case p.BOOL:
+          R(i == "true" || i == "false"), c = i == "true";
+          break
+      }
+      switch (this.scalar(e, n.K, 1, c, !0), n.V.kind) {
+        case "scalar":
+          this.scalar(e, n.V.T, 2, r, !0);
+          break;
+        case "enum":
+          this.scalar(e, p.INT32, 2, r, !0);
+          break;
+        case "message":
+          this.message(e, t, n.V.T(), 2, r);
+          break
+      }
+      e.join()
+    }
+    message(e, t, n, i, r) {
+      r !== void 0 && (n.internalBinaryWrite(r, e.tag(i, f.LengthDelimited).fork(), t), e.join())
+    }
+    scalar(e, t, n, i, r) {
+      let [c, o, s] = this.scalarInfo(t, i);
+      (!s || r) && (e.tag(n, c), e[o](i))
+    }
+    packed(e, t, n, i) {
+      if (!i.length) return;
+      R(t !== p.BYTES && t !== p.STRING), e.tag(n, f.LengthDelimited), e.fork();
+      let [, r] = this.scalarInfo(t);
+      for (let c = 0; c < i.length; c++) e[r](i[c]);
+      e.join()
+    }
+    scalarInfo(e, t) {
+      let n = f.Varint,
+        i, r = t === void 0,
+        c = t === 0;
+      switch (e) {
+        case p.INT32:
+          i = "int32";
+          break;
+        case p.STRING:
+          c = r || !t.length, n = f.LengthDelimited, i = "string";
+          break;
+        case p.BOOL:
+          c = t === !1, i = "bool";
+          break;
+        case p.UINT32:
+          i = "uint32";
+          break;
+        case p.DOUBLE:
+          n = f.Bit64, i = "double";
+          break;
+        case p.FLOAT:
+          n = f.Bit32, i = "float";
+          break;
+        case p.INT64:
+          c = r || T.from(t).isZero(), i = "int64";
+          break;
+        case p.UINT64:
+          c = r || O.from(t).isZero(), i = "uint64";
+          break;
+        case p.FIXED64:
+          c = r || O.from(t).isZero(), n = f.Bit64, i = "fixed64";
+          break;
+        case p.BYTES:
+          c = r || !t.byteLength, n = f.LengthDelimited, i = "bytes";
+          break;
+        case p.FIXED32:
+          n = f.Bit32, i = "fixed32";
+          break;
+        case p.SFIXED32:
+          n = f.Bit32, i = "sfixed32";
+          break;
+        case p.SFIXED64:
+          c = r || T.from(t).isZero(), n = f.Bit64, i = "sfixed64";
+          break;
+        case p.SINT32:
+          i = "sint32";
+          break;
+        case p.SINT64:
+          c = r || T.from(t).isZero(), i = "sint64";
+          break
+      }
+      return [n, i, r || c]
+    }
+  };
+  var ho = g(h());
+
+  function Kr(l) {
+    let e = l.messagePrototype ? Object.create(l.messagePrototype) : Object.defineProperty({}, Pe, {
+      value: l
+    });
+    for (let t of l.fields) {
+      let n = t.localName;
+      if (!t.opt)
+        if (t.oneof) e[t.oneof] = {
+          oneofKind: void 0
+        };
+        else if (t.repeat) e[n] = [];
+      else switch (t.kind) {
+        case "scalar":
+          e[n] = he(t.T, t.L);
+          break;
+        case "enum":
+          e[n] = 0;
+          break;
+        case "map":
+          e[n] = {};
+          break
+      }
+    }
+    return e
+  }
+  var go = g(h());
+
+  function y(l, e, t) {
+    let n, i = t,
+      r;
+    for (let c of l.fields) {
+      let o = c.localName;
+      if (c.oneof) {
+        let s = i[c.oneof];
+        if (s?.oneofKind == null) continue;
+        if (n = s[o], r = e[c.oneof], r.oneofKind = s.oneofKind, n == null) {
+          delete r[o];
+          continue
+        }
+      } else if (n = i[o], r = e, n == null) continue;
+      switch (c.repeat && (r[o].length = n.length), c.kind) {
+        case "scalar":
+        case "enum":
+          if (c.repeat)
+            for (let a = 0; a < n.length; a++) r[o][a] = n[a];
+          else r[o] = n;
+          break;
+        case "message":
+          let s = c.T();
+          if (c.repeat)
+            for (let a = 0; a < n.length; a++) r[o][a] = s.create(n[a]);
+          else r[o] === void 0 ? r[o] = s.create(n) : s.mergePartial(r[o], n);
+          break;
+        case "map":
+          switch (c.V.kind) {
+            case "scalar":
+            case "enum":
+              Object.assign(r[o], n);
+              break;
+            case "message":
+              let a = c.V.T();
+              for (let u of Object.keys(n)) r[o][u] = a.create(n[u]);
+              break
+          }
+          break
+      }
+    }
+  }
+  var Ro = g(h());
+
+  function Jr(l, e, t) {
+    if (e === t) return !0;
+    if (!e || !t) return !1;
+    for (let n of l.fields) {
+      let i = n.localName,
+        r = n.oneof ? e[n.oneof][i] : e[i],
+        c = n.oneof ? t[n.oneof][i] : t[i];
+      switch (n.kind) {
+        case "enum":
+        case "scalar":
+          let o = n.kind == "enum" ? p.INT32 : n.T;
+          if (!(n.repeat ? Hr(o, r, c) : Xr(o, r, c))) return !1;
+          break;
+        case "map":
+          if (!(n.V.kind == "message" ? _r(n.V.T(), De(r), De(c)) : Hr(n.V.kind == "enum" ? p.INT32 : n.V.T, De(r), De(c)))) return !1;
+          break;
+        case "message":
+          let s = n.T();
+          if (!(n.repeat ? _r(s, r, c) : s.equals(r, c))) return !1;
+          break
+      }
+    }
+    return !0
+  }
+  var De = Object.values;
+
+  function Xr(l, e, t) {
+    if (e === t) return !0;
+    if (l !== p.BYTES) return !1;
+    let n = e,
+      i = t;
+    if (n.length !== i.length) return !1;
+    for (let r = 0; r < n.length; r++)
+      if (n[r] != i[r]) return !1;
+    return !0
+  }
+
+  function Hr(l, e, t) {
+    if (e.length !== t.length) return !1;
+    for (let n = 0; n < e.length; n++)
+      if (!Xr(l, e[n], t[n])) return !1;
+    return !0
+  }
+
+  function _r(l, e, t) {
+    if (e.length !== t.length) return !1;
+    for (let n = 0; n < e.length; n++)
+      if (!l.equals(e[n], t[n])) return !1;
+    return !0
+  }
+  var Ci = Object.getOwnPropertyDescriptors(Object.getPrototypeOf({})),
+    m = class {
+      constructor(e, t, n) {
+        this.defaultCheckDepth = 16, this.typeName = e, this.fields = t.map(vr), this.options = n ?? {}, this.messagePrototype = Object.create(null, Object.assign(Object.assign({}, Ci), {
+          [Pe]: {
+            value: this
+          }
+        })), this.refTypeCheck = new Ue(this), this.refJsonReader = new Ee(this), this.refJsonWriter = new Fe(this), this.refBinReader = new Le(this), this.refBinWriter = new Ae(this)
+      }
+      create(e) {
+        let t = Kr(this);
+        return e !== void 0 && y(this, t, e), t
+      }
+      clone(e) {
+        let t = this.create();
+        return y(this, t, e), t
+      }
+      equals(e, t) {
+        return Jr(this, e, t)
+      }
+      is(e, t = this.defaultCheckDepth) {
+        return this.refTypeCheck.is(e, t, !1)
+      }
+      isAssignable(e, t = this.defaultCheckDepth) {
+        return this.refTypeCheck.is(e, t, !0)
+      }
+      mergePartial(e, t) {
+        y(this, e, t)
+      }
+      fromBinary(e, t) {
+        let n = Lr(t);
+        return this.internalBinaryRead(n.readerFactory(e), e.byteLength, n)
+      }
+      fromJson(e, t) {
+        return this.internalJsonRead(e, Vr(t))
+      }
+      fromJsonString(e, t) {
+        let n = JSON.parse(e);
+        return this.fromJson(n, t)
+      }
+      toJson(e, t) {
+        return this.internalJsonWrite(e, Mr(t))
+      }
+      toJsonString(e, t) {
+        var n;
+        let i = this.toJson(e, t);
+        return JSON.stringify(i, null, (n = t?.prettySpaces) !== null && n !== void 0 ? n : 0)
+      }
+      toBinary(e, t) {
+        let n = Dr(t);
+        return this.internalBinaryWrite(e, n.writerFactory(), n).finish()
+      }
+      internalJsonRead(e, t, n) {
+        if (e !== null && typeof e == "object" && !Array.isArray(e)) {
+          let i = n ?? this.create();
+          return this.refJsonReader.read(e, i, t), i
+        }
+        throw new Error(`Unable to parse message ${this.typeName} from JSON ${Be(e)}.`)
+      }
+      internalJsonWrite(e, t) {
+        return this.refJsonWriter.write(e, t)
+      }
+      internalBinaryWrite(e, t, n) {
+        return this.refBinWriter.write(e, t, n), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create();
+        return this.refBinReader.read(e, r, n, t), r
+      }
+    };
+  var us = g(h(), 1);
+  var qo = g(h(), 1);
+  var Je = class extends m {
+      constructor() {
+        super("youtube.component.Label", [{
+          no: 1,
+          name: "runs",
+          kind: "message",
+          repeat: 1,
+          T: () => q
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.runs = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.runs.push(q.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.runs.length; r++) q.internalBinaryWrite(e.runs[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    W = new Je,
+    Xe = class extends m {
+      constructor() {
+        super("youtube.component.Run", [{
+          no: 1,
+          name: "text",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.text = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.text = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.text !== "" && t.tag(1, f.LengthDelimited).string(e.text);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    q = new Xe;
+  var ts = g(h(), 1);
+  var ze = class extends m {
+      constructor() {
+        super("youtube.component.ResponseContext", [{
+          no: 6,
+          name: "serviceTrackingParams",
+          kind: "message",
+          repeat: 1,
+          T: () => qe
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.serviceTrackingParams = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 6:
+              r.serviceTrackingParams.push(qe.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.serviceTrackingParams.length; r++) qe.internalBinaryWrite(e.serviceTrackingParams[r], t.tag(6, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    $e = new ze,
+    Ze = class extends m {
+      constructor() {
+        super("youtube.component.ServiceTrackingParam", [{
+          no: 1,
+          name: "service",
+          kind: "scalar",
+          T: 5
+        }, {
+          no: 2,
+          name: "params",
+          kind: "message",
+          repeat: 1,
+          T: () => Ye
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.service = 0, t.params = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.service = e.int32();
+              break;
+            case 2:
+              r.params.push(Ye.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.service !== 0 && t.tag(1, f.Varint).int32(e.service);
+        for (let r = 0; r < e.params.length; r++) Ye.internalBinaryWrite(e.params[r], t.tag(2, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    qe = new Ze,
+    Qe = class extends m {
+      constructor() {
+        super("youtube.component.Param", [{
+          no: 1,
+          name: "key",
+          kind: "scalar",
+          T: 9
+        }, {
+          no: 2,
+          name: "value",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.key = "", t.value = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.key = e.string();
+              break;
+            case 2:
+              r.value = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.key !== "" && t.tag(1, f.LengthDelimited).string(e.key), e.value !== "" && t.tag(2, f.LengthDelimited).string(e.value);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Ye = new Qe;
+  var mt = class extends m {
+      constructor() {
+        super("youtube.response.browse.Browse", [{
+          no: 1,
+          name: "responseContext",
+          kind: "message",
+          T: () => $e
+        }, {
+          no: 9,
+          name: "content",
+          kind: "message",
+          T: () => E
+        }, {
+          no: 10,
+          name: "onResponseReceivedAction",
+          kind: "message",
+          T: () => E
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.responseContext = $e.internalBinaryRead(e, e.uint32(), n, r.responseContext);
+              break;
+            case 9:
+              r.content = E.internalBinaryRead(e, e.uint32(), n, r.content);
+              break;
+            case 10:
+              r.onResponseReceivedAction = E.internalBinaryRead(e, e.uint32(), n, r.onResponseReceivedAction);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.responseContext && $e.internalBinaryWrite(e.responseContext, t.tag(1, f.LengthDelimited).fork(), n).join(), e.content && E.internalBinaryWrite(e.content, t.tag(9, f.LengthDelimited).fork(), n).join(), e.onResponseReceivedAction && E.internalBinaryWrite(e.onResponseReceivedAction, t.tag(10, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    qr = new mt,
+    gt = class extends m {
+      constructor() {
+        super("youtube.response.browse.Content", [{
+          no: 58173949,
+          name: "singleColumnResultsRenderer",
+          kind: "message",
+          T: () => et
+        }, {
+          no: 153515154,
+          name: "elementRenderer",
+          kind: "message",
+          T: () => ne
+        }, {
+          no: 49399797,
+          name: "sectionListRenderer",
+          kind: "message",
+          T: () => Y
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 58173949:
+              r.singleColumnResultsRenderer = et.internalBinaryRead(e, e.uint32(), n, r.singleColumnResultsRenderer);
+              break;
+            case 153515154:
+              r.elementRenderer = ne.internalBinaryRead(e, e.uint32(), n, r.elementRenderer);
+              break;
+            case 49399797:
+              r.sectionListRenderer = Y.internalBinaryRead(e, e.uint32(), n, r.sectionListRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.singleColumnResultsRenderer && et.internalBinaryWrite(e.singleColumnResultsRenderer, t.tag(58173949, f.LengthDelimited).fork(), n).join(), e.elementRenderer && ne.internalBinaryWrite(e.elementRenderer, t.tag(153515154, f.LengthDelimited).fork(), n).join(), e.sectionListRenderer && Y.internalBinaryWrite(e.sectionListRenderer, t.tag(49399797, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    E = new gt,
+    bt = class extends m {
+      constructor() {
+        super("youtube.response.browse.SingleColumnResultsRenderer", [{
+          no: 1,
+          name: "tabs",
+          kind: "message",
+          repeat: 1,
+          T: () => tt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.tabs = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.tabs.push(tt.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.tabs.length; r++) tt.internalBinaryWrite(e.tabs[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    et = new bt,
+    kt = class extends m {
+      constructor() {
+        super("youtube.response.browse.BrowseTabSupportedRenderer", [{
+          no: 58174010,
+          name: "tabRenderer",
+          kind: "message",
+          T: () => nt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 58174010:
+              r.tabRenderer = nt.internalBinaryRead(e, e.uint32(), n, r.tabRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.tabRenderer && nt.internalBinaryWrite(e.tabRenderer, t.tag(58174010, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    tt = new kt,
+    Rt = class extends m {
+      constructor() {
+        super("youtube.response.browse.TabRenderer", [{
+          no: 4,
+          name: "content",
+          kind: "message",
+          T: () => E
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 4:
+              r.content = E.internalBinaryRead(e, e.uint32(), n, r.content);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.content && E.internalBinaryWrite(e.content, t.tag(4, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    nt = new Rt,
+    wt = class extends m {
+      constructor() {
+        super("youtube.response.browse.SectionListRenderer", [{
+          no: 1,
+          name: "sectionListSupportedRenderers",
+          kind: "message",
+          repeat: 1,
+          T: () => rt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.sectionListSupportedRenderers = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.sectionListSupportedRenderers.push(rt.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.sectionListSupportedRenderers.length; r++) rt.internalBinaryWrite(e.sectionListSupportedRenderers[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Y = new wt,
+    Bt = class extends m {
+      constructor() {
+        super("youtube.response.browse.SectionListSupportedRenderer", [{
+          no: 50195462,
+          name: "itemSectionRenderer",
+          kind: "message",
+          T: () => z
+        }, {
+          no: 51845067,
+          name: "shelfRenderer",
+          kind: "message",
+          T: () => dt
+        }, {
+          no: 221496734,
+          name: "musicDescriptionShelfRenderer",
+          kind: "message",
+          T: () => ht
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 50195462:
+              r.itemSectionRenderer = z.internalBinaryRead(e, e.uint32(), n, r.itemSectionRenderer);
+              break;
+            case 51845067:
+              r.shelfRenderer = dt.internalBinaryRead(e, e.uint32(), n, r.shelfRenderer);
+              break;
+            case 221496734:
+              r.musicDescriptionShelfRenderer = ht.internalBinaryRead(e, e.uint32(), n, r.musicDescriptionShelfRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.itemSectionRenderer && z.internalBinaryWrite(e.itemSectionRenderer, t.tag(50195462, f.LengthDelimited).fork(), n).join(), e.shelfRenderer && dt.internalBinaryWrite(e.shelfRenderer, t.tag(51845067, f.LengthDelimited).fork(), n).join(), e.musicDescriptionShelfRenderer && ht.internalBinaryWrite(e.musicDescriptionShelfRenderer, t.tag(221496734, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    rt = new Bt,
+    It = class extends m {
+      constructor() {
+        super("youtube.response.browse.ItemSectionRenderer", [{
+          no: 1,
+          name: "richItemContents",
+          kind: "message",
+          repeat: 1,
+          T: () => te
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.richItemContents = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.richItemContents.push(te.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.richItemContents.length; r++) te.internalBinaryWrite(e.richItemContents[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    z = new It,
+    Tt = class extends m {
+      constructor() {
+        super("youtube.response.browse.RichItemContent", [{
+          no: 153515154,
+          name: "videoWithContextRenderer",
+          kind: "message",
+          T: () => ne
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 153515154:
+              r.videoWithContextRenderer = ne.internalBinaryRead(e, e.uint32(), n, r.videoWithContextRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.videoWithContextRenderer && ne.internalBinaryWrite(e.videoWithContextRenderer, t.tag(153515154, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    te = new Tt,
+    Ct = class extends m {
+      constructor() {
+        super("youtube.response.browse.ElementRenderer", [{
+          no: 172660663,
+          name: "videoRendererContent",
+          kind: "message",
+          T: () => it
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 172660663:
+              r.videoRendererContent = it.internalBinaryRead(e, e.uint32(), n, r.videoRendererContent);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.videoRendererContent && it.internalBinaryWrite(e.videoRendererContent, t.tag(172660663, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ne = new Ct,
+    xt = class extends m {
+      constructor() {
+        super("youtube.response.browse.VideoRendererContent", [{
+          no: 1,
+          name: "videoInfo",
+          kind: "message",
+          T: () => at
+        }, {
+          no: 2,
+          name: "renderInfo",
+          kind: "message",
+          T: () => ut
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.videoInfo = at.internalBinaryRead(e, e.uint32(), n, r.videoInfo);
+              break;
+            case 2:
+              r.renderInfo = ut.internalBinaryRead(e, e.uint32(), n, r.renderInfo);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.videoInfo && at.internalBinaryWrite(e.videoInfo, t.tag(1, f.LengthDelimited).fork(), n).join(), e.renderInfo && ut.internalBinaryWrite(e.renderInfo, t.tag(2, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    it = new xt,
+    Wt = class extends m {
+      constructor() {
+        super("youtube.response.browse.VideoInfo", [{
+          no: 168777401,
+          name: "videoContext",
+          kind: "message",
+          T: () => ot
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 168777401:
+              r.videoContext = ot.internalBinaryRead(e, e.uint32(), n, r.videoContext);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.videoContext && ot.internalBinaryWrite(e.videoContext, t.tag(168777401, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    at = new Wt,
+    Nt = class extends m {
+      constructor() {
+        super("youtube.response.browse.VideoContext", [{
+          no: 5,
+          name: "videoContent",
+          kind: "message",
+          T: () => st
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 5:
+              r.videoContent = st.internalBinaryRead(e, e.uint32(), n, r.videoContent);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.videoContent && st.internalBinaryWrite(e.videoContent, t.tag(5, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ot = new Nt,
+    St = class extends m {
+      constructor() {
+        super("youtube.response.browse.VideoContent", [{
+          no: 465160965,
+          name: "timedLyricsRender",
+          kind: "message",
+          T: () => lt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 465160965:
+              r.timedLyricsRender = lt.internalBinaryRead(e, e.uint32(), n, r.timedLyricsRender);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.timedLyricsRender && lt.internalBinaryWrite(e.timedLyricsRender, t.tag(465160965, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    st = new St,
+    Ot = class extends m {
+      constructor() {
+        super("youtube.response.browse.TimedLyricsRender", [{
+          no: 4,
+          name: "timedLyricsContent",
+          kind: "message",
+          T: () => ct
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 4:
+              r.timedLyricsContent = ct.internalBinaryRead(e, e.uint32(), n, r.timedLyricsContent);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.timedLyricsContent && ct.internalBinaryWrite(e.timedLyricsContent, t.tag(4, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    lt = new Ot,
+    Pt = class extends m {
+      constructor() {
+        super("youtube.response.browse.TimedLyricsContent", [{
+          no: 1,
+          name: "runs",
+          kind: "message",
+          repeat: 1,
+          T: () => q
+        }, {
+          no: 2,
+          name: "footerLabel",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.runs = [], t.footerLabel = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.runs.push(q.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 2:
+              r.footerLabel = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.runs.length; r++) q.internalBinaryWrite(e.runs[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        e.footerLabel !== "" && t.tag(2, f.LengthDelimited).string(e.footerLabel);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ct = new Pt,
+    Ut = class extends m {
+      constructor() {
+        super("youtube.response.browse.RenderInfo", [{
+          no: 183314536,
+          name: "layoutRender",
+          kind: "message",
+          T: () => ft
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 183314536:
+              r.layoutRender = ft.internalBinaryRead(e, e.uint32(), n, r.layoutRender);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.layoutRender && ft.internalBinaryWrite(e.layoutRender, t.tag(183314536, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ut = new Ut,
+    Et = class extends m {
+      constructor() {
+        super("youtube.response.browse.LayoutRender", [{
+          no: 1,
+          name: "eml",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.eml = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.eml = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.eml !== "" && t.tag(1, f.LengthDelimited).string(e.eml);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ft = new Et,
+    Ft = class extends m {
+      constructor() {
+        super("youtube.response.browse.ShelfRenderer", [{
+          no: 5,
+          name: "richSectionContent",
+          kind: "message",
+          T: () => pt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 5:
+              r.richSectionContent = pt.internalBinaryRead(e, e.uint32(), n, r.richSectionContent);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.richSectionContent && pt.internalBinaryWrite(e.richSectionContent, t.tag(5, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    dt = new Ft,
+    Lt = class extends m {
+      constructor() {
+        super("youtube.response.browse.RichSectionContent", [{
+          no: 51431404,
+          name: "reelShelfRenderer",
+          kind: "message",
+          T: () => yt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 51431404:
+              r.reelShelfRenderer = yt.internalBinaryRead(e, e.uint32(), n, r.reelShelfRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.reelShelfRenderer && yt.internalBinaryWrite(e.reelShelfRenderer, t.tag(51431404, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    pt = new Lt,
+    At = class extends m {
+      constructor() {
+        super("youtube.response.browse.ReelShelfRenderer", [{
+          no: 1,
+          name: "richItemContents",
+          kind: "message",
+          repeat: 1,
+          T: () => te
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.richItemContents = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.richItemContents.push(te.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.richItemContents.length; r++) te.internalBinaryWrite(e.richItemContents[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    yt = new At,
+    Dt = class extends m {
+      constructor() {
+        super("youtube.response.browse.MusicDescriptionShelfRenderer", [{
+          no: 3,
+          name: "description",
+          kind: "message",
+          T: () => W
+        }, {
+          no: 10,
+          name: "footer",
+          kind: "message",
+          T: () => W
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 3:
+              r.description = W.internalBinaryRead(e, e.uint32(), n, r.description);
+              break;
+            case 10:
+              r.footer = W.internalBinaryRead(e, e.uint32(), n, r.footer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.description && W.internalBinaryWrite(e.description, t.tag(3, f.LengthDelimited).fork(), n).join(), e.footer && W.internalBinaryWrite(e.footer, t.tag(10, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ht = new Dt;
+  var gs = g(h(), 1);
+  var Vt = class extends m {
+      constructor() {
+        super("youtube.response.next.Next", [{
+          no: 7,
+          name: "content",
+          kind: "message",
+          T: () => $t
+        }, {
+          no: 8,
+          name: "onResponseReceivedAction",
+          kind: "message",
+          T: () => E
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 7:
+              r.content = $t.internalBinaryRead(e, e.uint32(), n, r.content);
+              break;
+            case 8:
+              r.onResponseReceivedAction = E.internalBinaryRead(e, e.uint32(), n, r.onResponseReceivedAction);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.content && $t.internalBinaryWrite(e.content, t.tag(7, f.LengthDelimited).fork(), n).join(), e.onResponseReceivedAction && E.internalBinaryWrite(e.onResponseReceivedAction, t.tag(8, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    re = new Vt,
+    Mt = class extends m {
+      constructor() {
+        super("youtube.response.next.Content", [{
+          no: 51779735,
+          name: "nextResult",
+          kind: "message",
+          T: () => jt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 51779735:
+              r.nextResult = jt.internalBinaryRead(e, e.uint32(), n, r.nextResult);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.nextResult && jt.internalBinaryWrite(e.nextResult, t.tag(51779735, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    $t = new Mt,
+    vt = class extends m {
+      constructor() {
+        super("youtube.response.next.NextResult", [{
+          no: 1,
+          name: "content",
+          kind: "message",
+          T: () => E
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.content = E.internalBinaryRead(e, e.uint32(), n, r.content);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.content && E.internalBinaryWrite(e.content, t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    jt = new vt;
+  var xs = g(h(), 1);
+  var Kt = class extends m {
+      constructor() {
+        super("youtube.response.search.Search", [{
+          no: 4,
+          name: "content",
+          kind: "message",
+          T: () => E
+        }, {
+          no: 7,
+          name: "onResponseReceivedCommand",
+          kind: "message",
+          T: () => Gt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 4:
+              r.content = E.internalBinaryRead(e, e.uint32(), n, r.content);
+              break;
+            case 7:
+              r.onResponseReceivedCommand = Gt.internalBinaryRead(e, e.uint32(), n, r.onResponseReceivedCommand);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.content && E.internalBinaryWrite(e.content, t.tag(4, f.LengthDelimited).fork(), n).join(), e.onResponseReceivedCommand && Gt.internalBinaryWrite(e.onResponseReceivedCommand, t.tag(7, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Yr = new Kt,
+    Ht = class extends m {
+      constructor() {
+        super("youtube.response.search.OnResponseReceivedCommand", [{
+          no: 50195462,
+          name: "itemSectionRenderer",
+          kind: "message",
+          T: () => z
+        }, {
+          no: 49399797,
+          name: "appendContinuationItemsAction",
+          kind: "message",
+          T: () => Y
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 50195462:
+              r.itemSectionRenderer = z.internalBinaryRead(e, e.uint32(), n, r.itemSectionRenderer);
+              break;
+            case 49399797:
+              r.appendContinuationItemsAction = Y.internalBinaryRead(e, e.uint32(), n, r.appendContinuationItemsAction);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.itemSectionRenderer && z.internalBinaryWrite(e.itemSectionRenderer, t.tag(50195462, f.LengthDelimited).fork(), n).join(), e.appendContinuationItemsAction && Y.internalBinaryWrite(e.appendContinuationItemsAction, t.tag(49399797, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Gt = new Ht;
+  var Us = g(h(), 1);
+  var Zt = class extends m {
+      constructor() {
+        super("youtube.response.shorts.Shorts", [{
+          no: 2,
+          name: "entries",
+          kind: "message",
+          repeat: 2,
+          T: () => _t
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.entries = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 2:
+              r.entries.push(_t.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.entries.length; r++) _t.internalBinaryWrite(e.entries[r], t.tag(2, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    zr = new Zt,
+    Qt = class extends m {
+      constructor() {
+        super("youtube.response.shorts.Entry", [{
+          no: 1,
+          name: "command",
+          kind: "message",
+          T: () => Jt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.command = Jt.internalBinaryRead(e, e.uint32(), n, r.command);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.command && Jt.internalBinaryWrite(e.command, t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    _t = new Qt,
+    en = class extends m {
+      constructor() {
+        super("youtube.response.shorts.Command", [{
+          no: 139608561,
+          name: "reelWatchEndpoint",
+          kind: "message",
+          T: () => Xt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 139608561:
+              r.reelWatchEndpoint = Xt.internalBinaryRead(e, e.uint32(), n, r.reelWatchEndpoint);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.reelWatchEndpoint && Xt.internalBinaryWrite(e.reelWatchEndpoint, t.tag(139608561, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Jt = new en,
+    tn = class extends m {
+      constructor() {
+        super("youtube.response.shorts.ReelWatchEndpoint", [{
+          no: 8,
+          name: "overlay",
+          kind: "message",
+          T: () => Yt
+        }, {
+          no: 16,
+          name: "adClientParams",
+          kind: "message",
+          T: () => qt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 8:
+              r.overlay = Yt.internalBinaryRead(e, e.uint32(), n, r.overlay);
+              break;
+            case 16:
+              r.adClientParams = qt.internalBinaryRead(e, e.uint32(), n, r.adClientParams);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.overlay && Yt.internalBinaryWrite(e.overlay, t.tag(8, f.LengthDelimited).fork(), n).join(), e.adClientParams && qt.internalBinaryWrite(e.adClientParams, t.tag(16, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Xt = new tn,
+    nn = class extends m {
+      constructor() {
+        super("youtube.response.shorts.AdClientParams", [{
+          no: 1,
+          name: "isAd",
+          kind: "scalar",
+          T: 8
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.isAd = !1, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.isAd = e.bool();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.isAd !== !1 && t.tag(1, f.Varint).bool(e.isAd);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    qt = new nn,
+    rn = class extends m {
+      constructor() {
+        super("youtube.response.shorts.Overlay", [{
+          no: 139970731,
+          name: "reelPlayerOverlayRenderer",
+          kind: "message",
+          T: () => zt
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 139970731:
+              r.reelPlayerOverlayRenderer = zt.internalBinaryRead(e, e.uint32(), n, r.reelPlayerOverlayRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.reelPlayerOverlayRenderer && zt.internalBinaryWrite(e.reelPlayerOverlayRenderer, t.tag(139970731, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Yt = new rn,
+    an = class extends m {
+      constructor() {
+        super("youtube.response.shorts.ReelPlayerOverlayRenderer", [{
+          no: 12,
+          name: "style",
+          kind: "scalar",
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.style = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 12:
+              r.style = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.style !== 0 && t.tag(12, f.Varint).int32(e.style);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    zt = new an;
+  var $s = g(h(), 1);
+  var ln = class extends m {
+      constructor() {
+        super("youtube.response.guide.Guide", [{
+          no: 4,
+          name: "labelItems",
+          kind: "message",
+          repeat: 1,
+          T: () => ie
+        }, {
+          no: 6,
+          name: "iconItems",
+          kind: "message",
+          repeat: 1,
+          T: () => ie
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.labelItems = [], t.iconItems = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 4:
+              r.labelItems.push(ie.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 6:
+              r.iconItems.push(ie.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.labelItems.length; r++) ie.internalBinaryWrite(e.labelItems[r], t.tag(4, f.LengthDelimited).fork(), n).join();
+        for (let r = 0; r < e.iconItems.length; r++) ie.internalBinaryWrite(e.iconItems[r], t.tag(6, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Zr = new ln,
+    cn = class extends m {
+      constructor() {
+        super("youtube.response.guide.Item", [{
+          no: 117866661,
+          name: "guideSectionRenderer",
+          kind: "message",
+          T: () => on
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 117866661:
+              r.guideSectionRenderer = on.internalBinaryRead(e, e.uint32(), n, r.guideSectionRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.guideSectionRenderer && on.internalBinaryWrite(e.guideSectionRenderer, t.tag(117866661, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ie = new cn,
+    un = class extends m {
+      constructor() {
+        super("youtube.response.guide.GuideSectionRenderer", [{
+          no: 1,
+          name: "rendererItems",
+          kind: "message",
+          repeat: 1,
+          T: () => sn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.rendererItems = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.rendererItems.push(sn.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.rendererItems.length; r++) sn.internalBinaryWrite(e.rendererItems[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    on = new un,
+    fn = class extends m {
+      constructor() {
+        super("youtube.response.guide.RendererItem", [{
+          no: 318370163,
+          name: "iconRender",
+          kind: "message",
+          T: () => ae
+        }, {
+          no: 117501096,
+          name: "labelRender",
+          kind: "message",
+          T: () => ae
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 318370163:
+              r.iconRender = ae.internalBinaryRead(e, e.uint32(), n, r.iconRender);
+              break;
+            case 117501096:
+              r.labelRender = ae.internalBinaryRead(e, e.uint32(), n, r.labelRender);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.iconRender && ae.internalBinaryWrite(e.iconRender, t.tag(318370163, f.LengthDelimited).fork(), n).join(), e.labelRender && ae.internalBinaryWrite(e.labelRender, t.tag(117501096, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    sn = new fn,
+    dn = class extends m {
+      constructor() {
+        super("youtube.response.guide.guideEntryRenderer", [{
+          no: 1,
+          name: "browseId",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.browseId = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.browseId = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.browseId !== "" && t.tag(1, f.LengthDelimited).string(e.browseId);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ae = new dn;
+  var Hs = g(h(), 1);
+  var Tn = class extends m {
+      constructor() {
+        super("youtube.response.player.Player", [{
+          no: 7,
+          name: "adPlacements",
+          kind: "message",
+          repeat: 1,
+          T: () => pn
+        }, {
+          no: 2,
+          name: "playabilityStatus",
+          kind: "message",
+          T: () => hn
+        }, {
+          no: 9,
+          name: "playbackTracking",
+          kind: "message",
+          T: () => bn
+        }, {
+          no: 10,
+          name: "captions",
+          kind: "message",
+          T: () => kn
+        }, {
+          no: 68,
+          name: "adSlots",
+          kind: "message",
+          repeat: 1,
+          T: () => Bn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.adPlacements = [], t.adSlots = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 7:
+              r.adPlacements.push(pn.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 2:
+              r.playabilityStatus = hn.internalBinaryRead(e, e.uint32(), n, r.playabilityStatus);
+              break;
+            case 9:
+              r.playbackTracking = bn.internalBinaryRead(e, e.uint32(), n, r.playbackTracking);
+              break;
+            case 10:
+              r.captions = kn.internalBinaryRead(e, e.uint32(), n, r.captions);
+              break;
+            case 68:
+              r.adSlots.push(Bn.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.adPlacements.length; r++) pn.internalBinaryWrite(e.adPlacements[r], t.tag(7, f.LengthDelimited).fork(), n).join();
+        e.playabilityStatus && hn.internalBinaryWrite(e.playabilityStatus, t.tag(2, f.LengthDelimited).fork(), n).join(), e.playbackTracking && bn.internalBinaryWrite(e.playbackTracking, t.tag(9, f.LengthDelimited).fork(), n).join(), e.captions && kn.internalBinaryWrite(e.captions, t.tag(10, f.LengthDelimited).fork(), n).join();
+        for (let r = 0; r < e.adSlots.length; r++) Bn.internalBinaryWrite(e.adSlots[r], t.tag(68, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    oe = new Tn,
+    Cn = class extends m {
+      constructor() {
+        super("youtube.response.player.AdPlacement", [{
+          no: 84813246,
+          name: "adPlacementRenderer",
+          kind: "message",
+          T: () => yn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 84813246:
+              r.adPlacementRenderer = yn.internalBinaryRead(e, e.uint32(), n, r.adPlacementRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.adPlacementRenderer && yn.internalBinaryWrite(e.adPlacementRenderer, t.tag(84813246, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    pn = new Cn,
+    xn = class extends m {
+      constructor() {
+        super("youtube.response.player.AdPlacementRenderer", [{
+          no: 4,
+          name: "params",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.params = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 4:
+              r.params = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.params !== "" && t.tag(4, f.LengthDelimited).string(e.params);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    yn = new xn,
+    Wn = class extends m {
+      constructor() {
+        super("youtube.response.player.PlayabilityStatus", [{
+          no: 21,
+          name: "pictureInPictureRender",
+          kind: "message",
+          T: () => me
+        }, {
+          no: 11,
+          name: "backgroundPlayerRender",
+          kind: "message",
+          T: () => ge
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 21:
+              r.pictureInPictureRender = me.internalBinaryRead(e, e.uint32(), n, r.pictureInPictureRender);
+              break;
+            case 11:
+              r.backgroundPlayerRender = ge.internalBinaryRead(e, e.uint32(), n, r.backgroundPlayerRender);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.pictureInPictureRender && me.internalBinaryWrite(e.pictureInPictureRender, t.tag(21, f.LengthDelimited).fork(), n).join(), e.backgroundPlayerRender && ge.internalBinaryWrite(e.backgroundPlayerRender, t.tag(11, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    hn = new Wn,
+    Nn = class extends m {
+      constructor() {
+        super("youtube.response.player.PictureInPictureSupportedRenderer", [{
+          no: 151635310,
+          name: "pictureInPictureAbility",
+          kind: "message",
+          T: () => mn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 151635310:
+              r.pictureInPictureAbility = mn.internalBinaryRead(e, e.uint32(), n, r.pictureInPictureAbility);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.pictureInPictureAbility && mn.internalBinaryWrite(e.pictureInPictureAbility, t.tag(151635310, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    me = new Nn,
+    Sn = class extends m {
+      constructor() {
+        super("youtube.response.player.BackgroundSupportedRenderer", [{
+          no: 64657230,
+          name: "backgroundAbility",
+          kind: "message",
+          T: () => gn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 64657230:
+              r.backgroundAbility = gn.internalBinaryRead(e, e.uint32(), n, r.backgroundAbility);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.backgroundAbility && gn.internalBinaryWrite(e.backgroundAbility, t.tag(64657230, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ge = new Sn,
+    On = class extends m {
+      constructor() {
+        super("youtube.response.player.PictureInPictureAbility", [{
+          no: 1,
+          name: "active",
+          kind: "scalar",
+          T: 8
+        }, {
+          no: 4,
+          name: "f4",
+          kind: "scalar",
+          T: 5
+        }, {
+          no: 6,
+          name: "f6",
+          kind: "scalar",
+          T: 5
+        }, {
+          no: 8,
+          name: "f8",
+          kind: "scalar",
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.active = !1, t.f4 = 0, t.f6 = 0, t.f8 = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.active = e.bool();
+              break;
+            case 4:
+              r.f4 = e.int32();
+              break;
+            case 6:
+              r.f6 = e.int32();
+              break;
+            case 8:
+              r.f8 = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.active !== !1 && t.tag(1, f.Varint).bool(e.active), e.f4 !== 0 && t.tag(4, f.Varint).int32(e.f4), e.f6 !== 0 && t.tag(6, f.Varint).int32(e.f6), e.f8 !== 0 && t.tag(8, f.Varint).int32(e.f8);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    mn = new On,
+    Pn = class extends m {
+      constructor() {
+        super("youtube.response.player.BackgroundAbility", [{
+          no: 1,
+          name: "active",
+          kind: "scalar",
+          T: 8
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.active = !1, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.active = e.bool();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.active !== !1 && t.tag(1, f.Varint).bool(e.active);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    gn = new Pn,
+    Un = class extends m {
+      constructor() {
+        super("youtube.response.player.PlaybackTracking", [{
+          no: 1,
+          name: "videostatsPlaybackUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 2,
+          name: "videostatsDelayplayUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 3,
+          name: "videostatsWatchtimeUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 4,
+          name: "ptrackingUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 5,
+          name: "qoeUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 13,
+          name: "atrUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 15,
+          name: "videostatsEngageUrl",
+          kind: "message",
+          T: () => P
+        }, {
+          no: 18,
+          name: "pageadViewthroughconversion",
+          kind: "message",
+          T: () => P
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.videostatsPlaybackUrl = P.internalBinaryRead(e, e.uint32(), n, r.videostatsPlaybackUrl);
+              break;
+            case 2:
+              r.videostatsDelayplayUrl = P.internalBinaryRead(e, e.uint32(), n, r.videostatsDelayplayUrl);
+              break;
+            case 3:
+              r.videostatsWatchtimeUrl = P.internalBinaryRead(e, e.uint32(), n, r.videostatsWatchtimeUrl);
+              break;
+            case 4:
+              r.ptrackingUrl = P.internalBinaryRead(e, e.uint32(), n, r.ptrackingUrl);
+              break;
+            case 5:
+              r.qoeUrl = P.internalBinaryRead(e, e.uint32(), n, r.qoeUrl);
+              break;
+            case 13:
+              r.atrUrl = P.internalBinaryRead(e, e.uint32(), n, r.atrUrl);
+              break;
+            case 15:
+              r.videostatsEngageUrl = P.internalBinaryRead(e, e.uint32(), n, r.videostatsEngageUrl);
+              break;
+            case 18:
+              r.pageadViewthroughconversion = P.internalBinaryRead(e, e.uint32(), n, r.pageadViewthroughconversion);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.videostatsPlaybackUrl && P.internalBinaryWrite(e.videostatsPlaybackUrl, t.tag(1, f.LengthDelimited).fork(), n).join(), e.videostatsDelayplayUrl && P.internalBinaryWrite(e.videostatsDelayplayUrl, t.tag(2, f.LengthDelimited).fork(), n).join(), e.videostatsWatchtimeUrl && P.internalBinaryWrite(e.videostatsWatchtimeUrl, t.tag(3, f.LengthDelimited).fork(), n).join(), e.ptrackingUrl && P.internalBinaryWrite(e.ptrackingUrl, t.tag(4, f.LengthDelimited).fork(), n).join(), e.qoeUrl && P.internalBinaryWrite(e.qoeUrl, t.tag(5, f.LengthDelimited).fork(), n).join(), e.atrUrl && P.internalBinaryWrite(e.atrUrl, t.tag(13, f.LengthDelimited).fork(), n).join(), e.videostatsEngageUrl && P.internalBinaryWrite(e.videostatsEngageUrl, t.tag(15, f.LengthDelimited).fork(), n).join(), e.pageadViewthroughconversion && P.internalBinaryWrite(e.pageadViewthroughconversion, t.tag(18, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    bn = new Un,
+    En = class extends m {
+      constructor() {
+        super("youtube.response.player.Tracking", [{
+          no: 1,
+          name: "baseUrl",
+          kind: "scalar",
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.baseUrl = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.baseUrl = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.baseUrl !== "" && t.tag(1, f.LengthDelimited).string(e.baseUrl);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    P = new En,
+    Fn = class extends m {
+      constructor() {
+        super("youtube.response.player.Captions", [{
+          no: 51621377,
+          name: "playerCaptionsTrackListRenderer",
+          kind: "message",
+          jsonName: "playerCaptionsTracklistRenderer",
+          T: () => Rn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 51621377:
+              r.playerCaptionsTrackListRenderer = Rn.internalBinaryRead(e, e.uint32(), n, r.playerCaptionsTrackListRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.playerCaptionsTrackListRenderer && Rn.internalBinaryWrite(e.playerCaptionsTrackListRenderer, t.tag(51621377, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    kn = new Fn,
+    Ln = class extends m {
+      constructor() {
+        super("youtube.response.player.PlayerCaptionsTrackListRenderer", [{
+          no: 1,
+          name: "captionTracks",
+          kind: "message",
+          repeat: 1,
+          T: () => be
+        }, {
+          no: 2,
+          name: "audioTracks",
+          kind: "message",
+          repeat: 1,
+          T: () => wn
+        }, {
+          no: 3,
+          name: "translationLanguages",
+          kind: "message",
+          repeat: 1,
+          T: () => ke
+        }, {
+          no: 4,
+          name: "defaultAudioTrackIndex",
+          kind: "scalar",
+          opt: !0,
+          T: 5
+        }, {
+          no: 6,
+          name: "defaultCaptionTrackIndex",
+          kind: "scalar",
+          opt: !0,
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.captionTracks = [], t.audioTracks = [], t.translationLanguages = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.captionTracks.push(be.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 2:
+              r.audioTracks.push(wn.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 3:
+              r.translationLanguages.push(ke.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 4:
+              r.defaultAudioTrackIndex = e.int32();
+              break;
+            case 6:
+              r.defaultCaptionTrackIndex = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.captionTracks.length; r++) be.internalBinaryWrite(e.captionTracks[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        for (let r = 0; r < e.audioTracks.length; r++) wn.internalBinaryWrite(e.audioTracks[r], t.tag(2, f.LengthDelimited).fork(), n).join();
+        for (let r = 0; r < e.translationLanguages.length; r++) ke.internalBinaryWrite(e.translationLanguages[r], t.tag(3, f.LengthDelimited).fork(), n).join();
+        e.defaultAudioTrackIndex !== void 0 && t.tag(4, f.Varint).int32(e.defaultAudioTrackIndex), e.defaultCaptionTrackIndex !== void 0 && t.tag(6, f.Varint).int32(e.defaultCaptionTrackIndex);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Rn = new Ln,
+    An = class extends m {
+      constructor() {
+        super("youtube.response.player.CaptionTrack", [{
+          no: 1,
+          name: "baseUrl",
+          kind: "scalar",
+          T: 9
+        }, {
+          no: 2,
+          name: "name",
+          kind: "message",
+          T: () => W
+        }, {
+          no: 3,
+          name: "vssId",
+          kind: "scalar",
+          T: 9
+        }, {
+          no: 4,
+          name: "languageCode",
+          kind: "scalar",
+          T: 9
+        }, {
+          no: 5,
+          name: "kind",
+          kind: "scalar",
+          opt: !0,
+          T: 9
+        }, {
+          no: 6,
+          name: "rtl",
+          kind: "scalar",
+          opt: !0,
+          T: 8
+        }, {
+          no: 7,
+          name: "isTranslatable",
+          kind: "scalar",
+          T: 8
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.baseUrl = "", t.vssId = "", t.languageCode = "", t.isTranslatable = !1, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.baseUrl = e.string();
+              break;
+            case 2:
+              r.name = W.internalBinaryRead(e, e.uint32(), n, r.name);
+              break;
+            case 3:
+              r.vssId = e.string();
+              break;
+            case 4:
+              r.languageCode = e.string();
+              break;
+            case 5:
+              r.kind = e.string();
+              break;
+            case 6:
+              r.rtl = e.bool();
+              break;
+            case 7:
+              r.isTranslatable = e.bool();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.baseUrl !== "" && t.tag(1, f.LengthDelimited).string(e.baseUrl), e.name && W.internalBinaryWrite(e.name, t.tag(2, f.LengthDelimited).fork(), n).join(), e.vssId !== "" && t.tag(3, f.LengthDelimited).string(e.vssId), e.languageCode !== "" && t.tag(4, f.LengthDelimited).string(e.languageCode), e.kind !== void 0 && t.tag(5, f.LengthDelimited).string(e.kind), e.rtl !== void 0 && t.tag(6, f.Varint).bool(e.rtl), e.isTranslatable !== !1 && t.tag(7, f.Varint).bool(e.isTranslatable);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    be = new An,
+    Dn = class extends m {
+      constructor() {
+        super("youtube.response.player.AudioTrack", [{
+          no: 2,
+          name: "captionTrackIndices",
+          kind: "scalar",
+          repeat: 2,
+          T: 5
+        }, {
+          no: 3,
+          name: "defaultCaptionTrackIndex",
+          kind: "scalar",
+          opt: !0,
+          T: 5
+        }, {
+          no: 4,
+          name: "forcedCaptionTrackIndex",
+          kind: "scalar",
+          opt: !0,
+          T: 5
+        }, {
+          no: 5,
+          name: "visibility",
+          kind: "scalar",
+          opt: !0,
+          T: 5
+        }, {
+          no: 6,
+          name: "hasDefaultTrack",
+          kind: "scalar",
+          opt: !0,
+          T: 8
+        }, {
+          no: 7,
+          name: "hasForcedTrack",
+          kind: "scalar",
+          opt: !0,
+          T: 8
+        }, {
+          no: 8,
+          name: "audioTrackId",
+          kind: "scalar",
+          opt: !0,
+          T: 9
+        }, {
+          no: 11,
+          name: "captionsInitialState",
+          kind: "scalar",
+          opt: !0,
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.captionTrackIndices = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 2:
+              if (s === f.LengthDelimited)
+                for (let B = e.int32() + e.pos; e.pos < B;) r.captionTrackIndices.push(e.int32());
+              else r.captionTrackIndices.push(e.int32());
+              break;
+            case 3:
+              r.defaultCaptionTrackIndex = e.int32();
+              break;
+            case 4:
+              r.forcedCaptionTrackIndex = e.int32();
+              break;
+            case 5:
+              r.visibility = e.int32();
+              break;
+            case 6:
+              r.hasDefaultTrack = e.bool();
+              break;
+            case 7:
+              r.hasForcedTrack = e.bool();
+              break;
+            case 8:
+              r.audioTrackId = e.string();
+              break;
+            case 11:
+              r.captionsInitialState = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.captionTrackIndices.length; r++) t.tag(2, f.Varint).int32(e.captionTrackIndices[r]);
+        e.defaultCaptionTrackIndex !== void 0 && t.tag(3, f.Varint).int32(e.defaultCaptionTrackIndex), e.forcedCaptionTrackIndex !== void 0 && t.tag(4, f.Varint).int32(e.forcedCaptionTrackIndex), e.visibility !== void 0 && t.tag(5, f.Varint).int32(e.visibility), e.hasDefaultTrack !== void 0 && t.tag(6, f.Varint).bool(e.hasDefaultTrack), e.hasForcedTrack !== void 0 && t.tag(7, f.Varint).bool(e.hasForcedTrack), e.audioTrackId !== void 0 && t.tag(8, f.LengthDelimited).string(e.audioTrackId), e.captionsInitialState !== void 0 && t.tag(11, f.Varint).int32(e.captionsInitialState);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    wn = new Dn,
+    $n = class extends m {
+      constructor() {
+        super("youtube.response.player.TranslationLanguage", [{
+          no: 1,
+          name: "languageCode",
+          kind: "scalar",
+          T: 9
+        }, {
+          no: 2,
+          name: "languageName",
+          kind: "message",
+          T: () => W
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.languageCode = "", e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.languageCode = e.string();
+              break;
+            case 2:
+              r.languageName = W.internalBinaryRead(e, e.uint32(), n, r.languageName);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.languageCode !== "" && t.tag(1, f.LengthDelimited).string(e.languageCode), e.languageName && W.internalBinaryWrite(e.languageName, t.tag(2, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ke = new $n,
+    jn = class extends m {
+      constructor() {
+        super("youtube.response.player.AdSlot", [{
+          no: 424701016,
+          name: "render",
+          kind: "message",
+          T: () => In
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 424701016:
+              r.render = In.internalBinaryRead(e, e.uint32(), n, r.render);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.render && In.internalBinaryWrite(e.render, t.tag(424701016, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Bn = new jn,
+    Vn = class extends m {
+      constructor() {
+        super("youtube.response.player.AdSlot.Render", [])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        return i ?? this.create()
+      }
+      internalBinaryWrite(e, t, n) {
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    In = new Vn;
+  var Zs = g(h(), 1);
+  var Jn = class extends m {
+      constructor() {
+        super("youtube.response.setting.Setting", [{
+          no: 6,
+          name: "settingItems",
+          kind: "message",
+          repeat: 1,
+          T: () => _
+        }, {
+          no: 7,
+          name: "CollectionItems",
+          kind: "message",
+          jsonName: "CollectionItems",
+          repeat: 1,
+          T: () => _
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.settingItems = [], t.collectionItems = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 6:
+              r.settingItems.push(_.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 7:
+              r.collectionItems.push(_.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.settingItems.length; r++) _.internalBinaryWrite(e.settingItems[r], t.tag(6, f.LengthDelimited).fork(), n).join();
+        for (let r = 0; r < e.collectionItems.length; r++) _.internalBinaryWrite(e.collectionItems[r], t.tag(7, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Qr = new Jn,
+    Xn = class extends m {
+      constructor() {
+        super("youtube.response.setting.SettingItem", [{
+          no: 88478200,
+          name: "backgroundPlayBackSettingRenderer",
+          kind: "message",
+          T: () => Mn
+        }, {
+          no: 66930374,
+          name: "settingCategoryCollectionRenderer",
+          kind: "message",
+          T: () => vn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 88478200:
+              r.backgroundPlayBackSettingRenderer = Mn.internalBinaryRead(e, e.uint32(), n, r.backgroundPlayBackSettingRenderer);
+              break;
+            case 66930374:
+              r.settingCategoryCollectionRenderer = vn.internalBinaryRead(e, e.uint32(), n, r.settingCategoryCollectionRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.backgroundPlayBackSettingRenderer && Mn.internalBinaryWrite(e.backgroundPlayBackSettingRenderer, t.tag(88478200, f.LengthDelimited).fork(), n).join(), e.settingCategoryCollectionRenderer && vn.internalBinaryWrite(e.settingCategoryCollectionRenderer, t.tag(66930374, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    _ = new Xn,
+    qn = class extends m {
+      constructor() {
+        super("youtube.response.setting.BackgroundPlayBackSettingRenderer", [{
+          no: 1,
+          name: "name",
+          kind: "message",
+          T: () => W
+        }, {
+          no: 2,
+          name: "backgroundPlayback",
+          kind: "scalar",
+          T: 8
+        }, {
+          no: 3,
+          name: "download",
+          kind: "scalar",
+          T: 8
+        }, {
+          no: 5,
+          name: "trackingParams",
+          kind: "scalar",
+          T: 12
+        }, {
+          no: 9,
+          name: "downloadQualitySelection",
+          kind: "scalar",
+          T: 8
+        }, {
+          no: 10,
+          name: "smartDownload",
+          kind: "scalar",
+          T: 8
+        }, {
+          no: 14,
+          name: "icon",
+          kind: "message",
+          T: () => le
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.backgroundPlayback = !1, t.download = !1, t.trackingParams = new Uint8Array(0), t.downloadQualitySelection = !1, t.smartDownload = !1, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.name = W.internalBinaryRead(e, e.uint32(), n, r.name);
+              break;
+            case 2:
+              r.backgroundPlayback = e.bool();
+              break;
+            case 3:
+              r.download = e.bool();
+              break;
+            case 5:
+              r.trackingParams = e.bytes();
+              break;
+            case 9:
+              r.downloadQualitySelection = e.bool();
+              break;
+            case 10:
+              r.smartDownload = e.bool();
+              break;
+            case 14:
+              r.icon = le.internalBinaryRead(e, e.uint32(), n, r.icon);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.name && W.internalBinaryWrite(e.name, t.tag(1, f.LengthDelimited).fork(), n).join(), e.backgroundPlayback !== !1 && t.tag(2, f.Varint).bool(e.backgroundPlayback), e.download !== !1 && t.tag(3, f.Varint).bool(e.download), e.trackingParams.length && t.tag(5, f.LengthDelimited).bytes(e.trackingParams), e.downloadQualitySelection !== !1 && t.tag(9, f.Varint).bool(e.downloadQualitySelection), e.smartDownload !== !1 && t.tag(10, f.Varint).bool(e.smartDownload), e.icon && le.internalBinaryWrite(e.icon, t.tag(14, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Mn = new qn,
+    Yn = class extends m {
+      constructor() {
+        super("youtube.response.setting.SettingCategoryCollectionRenderer", [{
+          no: 2,
+          name: "name",
+          kind: "message",
+          T: () => W
+        }, {
+          no: 3,
+          name: "subSettings",
+          kind: "message",
+          repeat: 1,
+          T: () => Re
+        }, {
+          no: 4,
+          name: "categoryId",
+          kind: "scalar",
+          T: 5
+        }, {
+          no: 5,
+          name: "icon",
+          kind: "message",
+          T: () => le
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.subSettings = [], t.categoryId = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 2:
+              r.name = W.internalBinaryRead(e, e.uint32(), n, r.name);
+              break;
+            case 3:
+              r.subSettings.push(Re.internalBinaryRead(e, e.uint32(), n));
+              break;
+            case 4:
+              r.categoryId = e.int32();
+              break;
+            case 5:
+              r.icon = le.internalBinaryRead(e, e.uint32(), n, r.icon);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.name && W.internalBinaryWrite(e.name, t.tag(2, f.LengthDelimited).fork(), n).join();
+        for (let r = 0; r < e.subSettings.length; r++) Re.internalBinaryWrite(e.subSettings[r], t.tag(3, f.LengthDelimited).fork(), n).join();
+        e.categoryId !== 0 && t.tag(4, f.Varint).int32(e.categoryId), e.icon && le.internalBinaryWrite(e.icon, t.tag(5, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    vn = new Yn,
+    zn = class extends m {
+      constructor() {
+        super("youtube.response.setting.Icon", [{
+          no: 1,
+          name: "iconType",
+          kind: "scalar",
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.iconType = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.iconType = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.iconType !== 0 && t.tag(1, f.Varint).int32(e.iconType);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    le = new zn,
+    Zn = class extends m {
+      constructor() {
+        super("youtube.response.setting.SubSetting", [{
+          no: 61331416,
+          name: "settingBooleanRenderer",
+          kind: "message",
+          T: () => Gn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 61331416:
+              r.settingBooleanRenderer = Gn.internalBinaryRead(e, e.uint32(), n, r.settingBooleanRenderer);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.settingBooleanRenderer && Gn.internalBinaryWrite(e.settingBooleanRenderer, t.tag(61331416, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Re = new Zn,
+    Qn = class extends m {
+      constructor() {
+        super("youtube.response.setting.SettingBooleanRenderer", [{
+          no: 2,
+          name: "title",
+          kind: "message",
+          T: () => W
+        }, {
+          no: 3,
+          name: "description",
+          kind: "message",
+          T: () => W
+        }, {
+          no: 5,
+          name: "enableServiceEndpoint",
+          kind: "message",
+          T: () => se
+        }, {
+          no: 6,
+          name: "disableServiceEndpoint",
+          kind: "message",
+          T: () => se
+        }, {
+          no: 15,
+          name: "itemId",
+          kind: "scalar",
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.itemId = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 2:
+              r.title = W.internalBinaryRead(e, e.uint32(), n, r.title);
+              break;
+            case 3:
+              r.description = W.internalBinaryRead(e, e.uint32(), n, r.description);
+              break;
+            case 5:
+              r.enableServiceEndpoint = se.internalBinaryRead(e, e.uint32(), n, r.enableServiceEndpoint);
+              break;
+            case 6:
+              r.disableServiceEndpoint = se.internalBinaryRead(e, e.uint32(), n, r.disableServiceEndpoint);
+              break;
+            case 15:
+              r.itemId = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.title && W.internalBinaryWrite(e.title, t.tag(2, f.LengthDelimited).fork(), n).join(), e.description && W.internalBinaryWrite(e.description, t.tag(3, f.LengthDelimited).fork(), n).join(), e.enableServiceEndpoint && se.internalBinaryWrite(e.enableServiceEndpoint, t.tag(5, f.LengthDelimited).fork(), n).join(), e.disableServiceEndpoint && se.internalBinaryWrite(e.disableServiceEndpoint, t.tag(6, f.LengthDelimited).fork(), n).join(), e.itemId !== 0 && t.tag(15, f.Varint).int32(e.itemId);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Gn = new Qn,
+    er = class extends m {
+      constructor() {
+        super("youtube.response.setting.ServiceEndpoint", [{
+          no: 81212182,
+          name: "setClientSettingEndpoint",
+          kind: "message",
+          T: () => Kn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 81212182:
+              r.setClientSettingEndpoint = Kn.internalBinaryRead(e, e.uint32(), n, r.setClientSettingEndpoint);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.setClientSettingEndpoint && Kn.internalBinaryWrite(e.setClientSettingEndpoint, t.tag(81212182, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    se = new er,
+    tr = class extends m {
+      constructor() {
+        super("youtube.response.setting.SetClientSettingEndpoint", [{
+          no: 1,
+          name: "settingData",
+          kind: "message",
+          T: () => Hn
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.settingData = Hn.internalBinaryRead(e, e.uint32(), n, r.settingData);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.settingData && Hn.internalBinaryWrite(e.settingData, t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Kn = new tr,
+    nr = class extends m {
+      constructor() {
+        super("youtube.response.setting.SettingData", [{
+          no: 1,
+          name: "clientSettingEnum",
+          kind: "message",
+          T: () => _n
+        }, {
+          no: 3,
+          name: "boolValue",
+          kind: "scalar",
+          T: 8
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.boolValue = !1, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.clientSettingEnum = _n.internalBinaryRead(e, e.uint32(), n, r.clientSettingEnum);
+              break;
+            case 3:
+              r.boolValue = e.bool();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.clientSettingEnum && _n.internalBinaryWrite(e.clientSettingEnum, t.tag(1, f.LengthDelimited).fork(), n).join(), e.boolValue !== !1 && t.tag(3, f.Varint).bool(e.boolValue);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Hn = new nr,
+    rr = class extends m {
+      constructor() {
+        super("youtube.response.setting.ClientSettingEnum", [{
+          no: 1,
+          name: "item",
+          kind: "scalar",
+          T: 5
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.item = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.item = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.item !== 0 && t.tag(1, f.Varint).int32(e.item);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    _n = new rr;
+  var ol = g(h(), 1);
+  var ir = class extends m {
+      constructor() {
+        super("youtube.response.watch.Watch", [{
+          no: 1,
+          name: "contents",
+          kind: "message",
+          repeat: 1,
+          T: () => Z
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.contents = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.contents.push(Z.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.contents.length; r++) Z.internalBinaryWrite(e.contents[r], t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ei = new ir,
+    ar = class extends m {
+      constructor() {
+        super("youtube.response.watch.Content", [{
+          no: 2,
+          name: "player",
+          kind: "message",
+          T: () => oe
+        }, {
+          no: 3,
+          name: "next",
+          kind: "message",
+          T: () => re
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 2:
+              r.player = oe.internalBinaryRead(e, e.uint32(), n, r.player);
+              break;
+            case 3:
+              r.next = re.internalBinaryRead(e, e.uint32(), n, r.next);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.player && oe.internalBinaryWrite(e.player, t.tag(2, f.LengthDelimited).fork(), n).join(), e.next && re.internalBinaryWrite(e.next, t.tag(3, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Z = new ar;
+  var dl = g(h(), 1);
+  var dr = class extends m {
+      constructor() {
+        super("youtube.response.config.Config", [{
+          no: 1,
+          name: "response_context",
+          kind: "message",
+          T: () => or
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.responseContext = or.internalBinaryRead(e, e.uint32(), n, r.responseContext);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.responseContext && or.internalBinaryWrite(e.responseContext, t.tag(1, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    kr = new dr,
+    pr = class extends m {
+      constructor() {
+        super("youtube.response.config.ResponseContext", [{
+          no: 16,
+          name: "globalConfigGroup",
+          kind: "message",
+          T: () => sr
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 16:
+              r.globalConfigGroup = sr.internalBinaryRead(e, e.uint32(), n, r.globalConfigGroup);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.globalConfigGroup && sr.internalBinaryWrite(e.globalConfigGroup, t.tag(16, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    or = new pr,
+    yr = class extends m {
+      constructor() {
+        super("youtube.response.config.GlobalConfigGroup", [{
+          no: 6,
+          name: "coldConfigGroup",
+          kind: "message",
+          T: () => lr
+        }, {
+          no: 7,
+          name: "hotConfigGroup",
+          kind: "message",
+          T: () => cr
+        }, {
+          no: 4,
+          name: "hot_hash_data",
+          kind: "scalar",
+          opt: !0,
+          T: 9
+        }, {
+          no: 5,
+          name: "cold_hash_data",
+          kind: "scalar",
+          opt: !0,
+          T: 9
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 6:
+              r.coldConfigGroup = lr.internalBinaryRead(e, e.uint32(), n, r.coldConfigGroup);
+              break;
+            case 7:
+              r.hotConfigGroup = cr.internalBinaryRead(e, e.uint32(), n, r.hotConfigGroup);
+              break;
+            case 4:
+              r.hotHashData = e.string();
+              break;
+            case 5:
+              r.coldHashData = e.string();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.coldConfigGroup && lr.internalBinaryWrite(e.coldConfigGroup, t.tag(6, f.LengthDelimited).fork(), n).join(), e.hotConfigGroup && cr.internalBinaryWrite(e.hotConfigGroup, t.tag(7, f.LengthDelimited).fork(), n).join(), e.hotHashData !== void 0 && t.tag(4, f.LengthDelimited).string(e.hotHashData), e.coldHashData !== void 0 && t.tag(5, f.LengthDelimited).string(e.coldHashData);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    sr = new yr,
+    hr = class extends m {
+      constructor() {
+        super("youtube.response.config.ColdConfigGroup", [])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        return i ?? this.create()
+      }
+      internalBinaryWrite(e, t, n) {
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    lr = new hr,
+    mr = class extends m {
+      constructor() {
+        super("youtube.response.config.HotConfigGroup", [{
+          no: 138536474,
+          name: "mediaHotConfig",
+          kind: "message",
+          T: () => ur
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 138536474:
+              r.mediaHotConfig = ur.internalBinaryRead(e, e.uint32(), n, r.mediaHotConfig);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.mediaHotConfig && ur.internalBinaryWrite(e.mediaHotConfig, t.tag(138536474, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    cr = new mr,
+    gr = class extends m {
+      constructor() {
+        super("youtube.response.config.MediaHotConfig", [{
+          no: 146311580,
+          name: "onesieHotConfig",
+          kind: "message",
+          T: () => fr
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 146311580:
+              r.onesieHotConfig = fr.internalBinaryRead(e, e.uint32(), n, r.onesieHotConfig);
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.onesieHotConfig && fr.internalBinaryWrite(e.onesieHotConfig, t.tag(146311580, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    ur = new gr,
+    br = class extends m {
+      constructor() {
+        super("youtube.response.config.OnesieHotConfig", [{
+          no: 1,
+          name: "clientKey",
+          kind: "scalar",
+          T: 12
+        }, {
+          no: 2,
+          name: "encryptKey",
+          kind: "scalar",
+          T: 12
+        }, {
+          no: 3,
+          name: "keyExpiresInSeconds",
+          kind: "scalar",
+          T: 3
+        }, {
+          no: 30,
+          name: "useHotConfigToCreateOnesieRequest",
+          kind: "scalar",
+          T: 8
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.clientKey = new Uint8Array(0), t.encryptKey = new Uint8Array(0), t.keyExpiresInSeconds = "0", t.useHotConfigToCreateOnesieRequest = !1, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.clientKey = e.bytes();
+              break;
+            case 2:
+              r.encryptKey = e.bytes();
+              break;
+            case 3:
+              r.keyExpiresInSeconds = e.int64().toString();
+              break;
+            case 30:
+              r.useHotConfigToCreateOnesieRequest = e.bool();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.clientKey.length && t.tag(1, f.LengthDelimited).bytes(e.clientKey), e.encryptKey.length && t.tag(2, f.LengthDelimited).bytes(e.encryptKey), e.keyExpiresInSeconds !== "0" && t.tag(3, f.Varint).int64(e.keyExpiresInSeconds), e.useHotConfigToCreateOnesieRequest !== !1 && t.tag(30, f.Varint).bool(e.useHotConfigToCreateOnesieRequest);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    fr = new br;
+  var Ml = g(h(), 1);
+  var yl = g(h(), 1);
+  var ml = g(h(), 1);
+  var Bl = g(h(), 1);
+  var ti = (n => (n[n.NONE = 0] = "NONE", n[n.GZIP = 1] = "GZIP", n[n.BROTLI = 2] = "BROTLI", n))(ti || {}),
+    Rr = class extends m {
+      constructor() {
+        super("youtube.ump.encrypted.EncryptedInnertubeResponsePart", [{
+          no: 1,
+          name: "encryptedContent",
+          kind: "scalar",
+          T: 12
+        }, {
+          no: 2,
+          name: "hmac",
+          kind: "scalar",
+          T: 12
+        }, {
+          no: 3,
+          name: "iv",
+          kind: "scalar",
+          T: 12
+        }, {
+          no: 4,
+          name: "compressionAlgorithm",
+          kind: "enum",
+          T: () => ["youtube.ump.encrypted.CompressionAlgorithm", ti]
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.encryptedContent = new Uint8Array(0), t.hmac = new Uint8Array(0), t.iv = new Uint8Array(0), t.compressionAlgorithm = 0, e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 1:
+              r.encryptedContent = e.bytes();
+              break;
+            case 2:
+              r.hmac = e.bytes();
+              break;
+            case 3:
+              r.iv = e.bytes();
+              break;
+            case 4:
+              r.compressionAlgorithm = e.int32();
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        e.encryptedContent.length && t.tag(1, f.LengthDelimited).bytes(e.encryptedContent), e.hmac.length && t.tag(2, f.LengthDelimited).bytes(e.hmac), e.iv.length && t.tag(3, f.LengthDelimited).bytes(e.iv), e.compressionAlgorithm !== 0 && t.tag(4, f.Varint).int32(e.compressionAlgorithm);
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    xi = new Rr;
+  var Sl = g(h(), 1);
+  var wr = class extends m {
+      constructor() {
+        super("youtube.ump.encrypted.OnesieInnertubeResponse", [{
+          no: 4,
+          name: "contents",
+          kind: "message",
+          repeat: 1,
+          T: () => Z
+        }])
+      }
+      create(e) {
+        let t = globalThis.Object.create(this.messagePrototype);
+        return t.contents = [], e !== void 0 && y(this, t, e), t
+      }
+      internalBinaryRead(e, t, n, i) {
+        let r = i ?? this.create(),
+          c = e.pos + t;
+        for (; e.pos < c;) {
+          let [o, s] = e.tag();
+          switch (o) {
+            case 4:
+              r.contents.push(Z.internalBinaryRead(e, e.uint32(), n));
+              break;
+            default:
+              let a = n.readUnknownField;
+              if (a === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+              let u = e.skip(s);
+              a !== !1 && (a === !0 ? d.onRead : a)(this.typeName, r, o, s, u)
+          }
+        }
+        return r
+      }
+      internalBinaryWrite(e, t, n) {
+        for (let r = 0; r < e.contents.length; r++) Z.internalBinaryWrite(e.contents[r], t.tag(4, f.LengthDelimited).fork(), n).join();
+        let i = n.writeUnknownFields;
+        return i !== !1 && (i == !0 ? d.onWrite : i)(this.typeName, e, t), t
+      }
+    },
+    Wi = new wr;
+
+  function Ni(l) {
+    l.adPlacements?.length && (l.adPlacements.length = 0), l.adSlots?.length && (l.adSlots.length = 0), delete l?.playbackTracking?.pageadViewthroughconversion
+  }
+
+  function Si(l) {
+    let e = l.playabilityStatus;
+    e.pictureInPictureRender = me.create({
+      pictureInPictureAbility: {
+        active: !0,
+        f4: 0,
+        f6: 0,
+        f8: 1
+      }
+    }), e.backgroundPlayerRender = ge.create({
+      backgroundAbility: {
+        active: !0
+      }
+    })
+  }
+
+  function ce(l, e, t) {
+    let n = l != null && typeof l == "object" ? [l] : [];
+    for (; n.length;) {
+      let i = n.pop();
+      for (let r of Object.keys(i)) {
+        if (r === e && t(i)) return;
+        i[r] != null && typeof i[r] == "object" && n.push(i[r])
+      }
+    }
+  }
+  var Oi = {
+    de: "Deutsch",
+    ru: "\u0420\u0443\u0441\u0441\u043A\u0438\u0439",
+    fr: "Fran\xE7ais",
+    fil: "Filipino",
+    ko: "\uD55C\uAD6D\uC5B4",
+    ja: "\u65E5\u672C\u8A9E",
+    en: "English",
+    vi: "Ti\u1EBFng Vi\u1EC7t",
+    "zh-Hant": "\u4E2D\u6587\uFF08\u7E41\u9AD4\uFF09",
+    "zh-Hans": "\u4E2D\u6587\uFF08\u7B80\u4F53\uFF09",
+    und: "@VirgilClyne"
+  };
+
+  function Pi(l, e) {
+    e !== "off" && ce(l, "captionTracks", t => {
+      let n = t.captionTracks,
+        i = t.audioTracks;
+      if (Array.isArray(n)) {
+        let r = {
+            [e]: 2,
+            en: 1
+          },
+          c = -1,
+          o = 0;
+        for (let s = 0; s < n.length; s++) {
+          let a = n[s],
+            u = r[a.languageCode];
+          u && u > c && (c = u, o = s), a.isTranslatable = !0
+        }
+        if (c !== 2) {
+          let s = be.create({
+            baseUrl: n[o].baseUrl + `&tlang=${e}`,
+            name: {
+              runs: [{
+                text: `@Enhance (${e})`
+              }]
+            },
+            vssId: `.${e}`,
+            languageCode: e
+          });
+          n.push(s)
+        }
+        if (Array.isArray(i)) {
+          let s = c === 2 ? o : n.length - 1;
+          for (let a of i) a.captionTrackIndices?.includes(s) || a.captionTrackIndices.push(s), a.defaultCaptionTrackIndex = s, a.captionsInitialState = 3
+        }
+      }
+      return t.translationLanguages = Object.entries(Oi).map(([r, c]) => ke.create({
+        languageCode: r,
+        languageName: {
+          runs: [{
+            text: c
+          }]
+        }
+      })), !0
+    })
+  }
+
+  function Br(l, e) {
+    Ni(l), Si(l), Pi(l, e)
+  }
+
+  function ni(l) {
+    if (l.length < 1e3) return !1;
+    let e = [112, 97, 103, 101, 97, 100],
+      t = l.length,
+      n = e.length,
+      i = new Int32Array(256).fill(n + 1);
+    for (let c = 0; c < n; c++) i[e[c]] = n - c;
+    let r = 0;
+    for (; r <= t - n;) {
+      if (l[r] === e[0] && l[r + 1] === e[1] && l[r + 2] === e[2] && l[r + 3] === e[3] && l[r + 4] === e[4] && l[r + 5] === e[5]) return !0;
+      r += i[l[r + n]] || n + 1
+    }
+    return !1
+  }
+
+  function Ui(l) {
+    return l ? d.list(l)?.some(t => ni(t.data)) ?? !1 : !1
+  }
+
+  function Ei(l, e) {
+    let t = l.no;
+    if (e.whiteNo.includes(t)) return !1;
+    if (e.blackNo.includes(t)) return !0;
+    let n = ni(l.data);
+    return n ? e.blackNo.push(t) : e.whiteNo.push(t), e.dirty = !0, n
+  }
+
+  function Fi(l, e) {
+    let t = !1;
+    return ce(l, "renderInfo", n => {
+      let i = n.renderInfo?.layoutRender?.eml?.split("|")?.[0] ?? "";
+      if (e.whiteEml.includes(i)) t = !1;
+      else if (e.blackEml.includes(i) || /shorts(?!_pivot_item)/.test(i)) t = !0;
+      else {
+        let r = n?.videoInfo?.videoContext?.videoContent;
+        r && (t = Ui(r), t ? e.blackEml.push(i) : e.whiteEml.push(i), e.dirty = !0)
+      }
+      return !0
+    }), t
+  }
+
+  function Li(l, e) {
+    let t = d.list(l)[0];
+    return t ? Ei(t, e) : Fi(l, e)
+  }
+
+  function Ir(l, e) {
+    let t = !1;
+    return ce(l, "richItemContents", n => {
+      let i = n.richItemContents;
+      if (!Array.isArray(i)) return !1;
+      for (let r = i.length - 1; r >= 0; r--) Li(i[r], e) && (i.splice(r, 1), t = !0)
+    }), t
+  }
+
+  function Tr(l, {
+    state: e
+  }) {
+    return {
+      bodyChanged: Ir(l, e.adCache),
+      stateChanged: e.adCache.dirty
+    }
+  }
+
+  function Ai(l, {
+    params: e
+  }) {
+    return Br(l, e.captionLang), {
+      bodyChanged: !0,
+      stateChanged: !1
+    }
+  }
+
+  function Di(l) {
+    let e = !1,
+      t = l.entries?.length ?? 0;
+    for (let n = t - 1; n >= 0; n--) l.entries[n].command?.reelWatchEndpoint?.adClientParams?.isAd && (l.entries.splice(n, 1), e = !0);
+    return {
+      bodyChanged: e,
+      stateChanged: !1
+    }
+  }
+
+  function $i(l, {
+    params: e
+  }) {
+    let t = ["SPunlimited"];
+    e.blockUpload && t.push("FEuploads"), e.blockImmersive && t.push("FEmusic_immersive"), e.blockShorts && t.push("FEshorts");
+    let n = !1;
+    return ce(l, "rendererItems", i => {
+      for (let r = i.rendererItems.length - 1; r >= 0; r--) {
+        let c = i.rendererItems[r]?.iconRender?.browseId ?? i.rendererItems[r]?.labelRender?.browseId;
+        c && t.includes(c) && (i.rendererItems.splice(r, 1), n = !0)
+      }
+    }), {
+      bodyChanged: n,
+      stateChanged: !1
+    }
+  }
+
+  function ji(l) {
+    return ce(l.settingItems, "categoryId", e => {
+      e.categoryId === 10135 && e.subSettings.push(Re.create({
+        settingBooleanRenderer: {
+          itemId: 0,
+          enableServiceEndpoint: {
+            setClientSettingEndpoint: {
+              settingData: {
+                clientSettingEnum: {
+                  item: 151
+                },
+                boolValue: !0
+              }
+            }
+          },
+          disableServiceEndpoint: {
+            setClientSettingEndpoint: {
+              settingData: {
+                clientSettingEnum: {
+                  item: 151
+                },
+                boolValue: !1
+              }
+            }
+          }
+        }
+      }))
+    }), l.settingItems.push(_.create({
+      backgroundPlayBackSettingRenderer: {
+        backgroundPlayback: !0,
+        download: !0,
+        downloadQualitySelection: !0,
+        smartDownload: !0,
+        icon: {
+          iconType: 1093
+        }
+      }
+    })), {
+      bodyChanged: !0,
+      stateChanged: !1
+    }
+  }
+
+  function Vi(l, {
+    params: e,
+    state: t
+  }) {
+    for (let n of l.contents) n.player && Br(n.player, e.captionLang), n.next && Ir(n.next, t.adCache);
+    return {
+      bodyChanged: l.contents.length > 0,
+      stateChanged: t.adCache.dirty
+    }
+  }
+
+  function ri(l, {
+    state: e,
+    platformKey: t
+  }) {
+    let n = l.responseContext?.globalConfigGroup?.hotConfigGroup?.mediaHotConfig?.onesieHotConfig;
+    if (!n) return {
+      bodyChanged: !1,
+      stateChanged: !1
+    };
+    let i = n.clientKey,
+      r = n.encryptKey;
+    if (!i?.length || !r?.length) return console.log("\u5F02\u5E38\uFF1AhotConfig \u672A\u5305\u542B\u5B8C\u6574\u7684 onesie key"), {
+      bodyChanged: !1,
+      stateChanged: !1
+    };
+    let c = Q(i),
+      o = Q(r),
+      s = e.config[t];
+    return s?.clientKey === c && s?.encryptKey === o ? {
+      bodyChanged: !1,
+      stateChanged: !1
+    } : (e.config[t] = {
+      clientKey: c,
+      encryptKey: o
+    }, {
+      bodyChanged: !1,
+      stateChanged: !0
+    })
+  }
+  var Mi = [{
+    path: "browse",
+    msgType: qr,
+    handler: Tr
+  }, {
+    path: "next",
+    msgType: re,
+    handler: Tr
+  }, {
+    path: "player",
+    msgType: oe,
+    handler: Ai
+  }, {
+    path: "search",
+    msgType: Yr,
+    handler: Tr
+  }, {
+    path: "reel_watch_sequence",
+    msgType: zr,
+    handler: Di
+  }, {
+    path: "guide",
+    msgType: Zr,
+    handler: $i
+  }, {
+    path: "get_setting",
+    msgType: Qr,
+    handler: ji
+  }, {
+    path: "get_watch",
+    msgType: ei,
+    handler: Vi
+  }, {
+    path: "config",
+    msgType: kr,
+    handler: ri
+  }, {
+    path: "log_event",
+    msgType: kr,
+    handler: ri
+  }];
+
+  function ii(l) {
+    let e = Mi.find(r => l.url.includes(r.path));
+    if (!e) return null;
+    if (l.bodyBytes == null) return {
+      action: "exit",
+      state: l.state,
+      changed: !1
+    };
+    let t = e.msgType.fromBinary(l.bodyBytes),
+      {
+        bodyChanged: n,
+        stateChanged: i
+      } = e.handler(t, {
+        params: l.params,
+        state: l.state,
+        platformKey: l.platformKey
+      });
+    return {
+      action: n ? "body" : "exit",
+      bodyBytes: n ? e.msgType.toBinary(t) : void 0,
+      state: l.state,
+      changed: i
+    }
+  }
+  var uc = g(h(), 1);
+  var rc = g(h(), 1);
+  var ue = class {
+      _times = new Map;
+      name;
+      isDebug;
+      className;
+      request;
+      response;
+      constructor(e, t, n) {
+        this.name = e ?? "", this.isDebug = n?.debug ?? !1, e && this.debug(`${e} Start`), this.className = t ?? "", this.init()
+      }
+      static getInstance(e, t) {
+        let n = "Surge";
+        return typeof $loon < "u" ? n = "Loon" : typeof $task < "u" && (n = "QuanX"), ue.instances[n] || (ue.instances[n] = ue.classNames[n](e, n, t)), ue.instances[n]
+      }
+      createProxy(e) {
+        return new Proxy(e, {
+          get: this.getFn,
+          set: this.setFn
+        })
+      }
+      getFn(e, t, n) {
+        return e[t]
+      }
+      setFn(e, t, n, i) {
+        return e[t] = n, !0
+      }
+      getJSON(e, t = {}) {
+        let n = this.getVal(e);
+        return n ? JSON.parse(n) : t
+      }
+      setJSON(e, t) {
+        this.setVal(JSON.stringify(e), t)
+      }
+      msg(e = this.name, t = "", n = "", i) {}
+      debug(e) {
+        this.isDebug && (typeof e == "object" && (e = JSON.stringify(e)), console.log(e))
+      }
+      log(e) {
+        typeof e == "object" && (e = JSON.stringify(e)), console.log(e)
+      }
+      timeStart(e) {
+        this._times.set(e, Date.now())
+      }
+      timeEnd(e) {
+        if (this._times.has(e)) {
+          let t = this._times.get(e) ?? 0,
+            n = Date.now() - t;
+          this.debug(`${e}: ${n}ms`), this._times.delete(e)
+        } else this.debug(`Timer with label ${e} does not exist.`)
+      }
+      exit() {
+        $done({})
+      }
+      reject() {
+        $done()
+      }
+      decodeParams(e) {
+        return e
+      }
+    },
+    K = ue;
+  pe(K, "instances", {}), pe(K, "classNames", {
+    QuanX: (e, t, n) => new je(e, t, n),
+    Surge: (e, t, n) => new we(e, t, n),
+    Loon: (e, t, n) => new Cr(e, t, n)
+  });
+  var Ve = class extends K {
+      getFn(e, t, n) {
+        let i = Ve.clientAdapter[t] || t;
+        return super.getFn(e, i, n)
+      }
+      setFn(e, t, n, i) {
+        let r = Ve.clientAdapter[t] || t;
+        return super.setFn(e, r, n, i)
+      }
+      init() {
+        try {
+          this.request = this.createProxy($request), this.response = this.createProxy($response)
+        } catch (e) {
+          this.debug(e.toString())
+        }
+      }
+      getVal(e) {
+        return $persistentStore.read(e)
+      }
+      setVal(e, t) {
+        $persistentStore.write(e, t)
+      }
+      msg(e = this.name, t = "", n = "", i) {
+        let r = {};
+        i && (r = {
+          action: {
+            "open-url": i
+          }
+        }), $notification.post(e, t, n, r)
+      }
+      async fetch(e) {
+        return await new Promise((t, n) => {
+          let {
+            method: i,
+            body: r,
+            bodyBytes: c,
+            ...o
+          } = e, s = c ?? r, a = s instanceof Uint8Array;
+          $httpClient[i.toLowerCase()]({
+            ...o,
+            body: s,
+            "binary-mode": a
+          }, (u, B, w) => {
+            u && n(u);
+            let b = a ? "bodyBytes" : "body";
+            t({
+              status: B.status ?? B.statusCode,
+              headers: B.headers,
+              [b]: w
+            })
+          })
+        })
+      }
+      done(e) {
+        let t = e.response ?? e;
+        t.bodyBytes && (t.body = t.bodyBytes, delete t.bodyBytes), $done(e.response ? {
+          response: t
+        } : t)
+      }
+      decodeParams(e) {
+        return typeof $argument == "string" && !$argument.includes("{{{") && Object.assign(e, JSON.parse($argument)), e
+      }
+    },
+    we = Ve;
+  pe(we, "clientAdapter", {
+    bodyBytes: "body"
+  });
+  var G = class extends K {
+      static transferBodyBytes(e, t) {
+        return e instanceof ArrayBuffer ? t === "Uint8Array" ? new Uint8Array(e) : e : e instanceof Uint8Array && t === "ArrayBuffer" ? e.buffer.slice(e.byteOffset, e.byteLength + e.byteOffset) : e
+      }
+      init() {
+        try {
+          this.request = this.createProxy($request), this.response = this.createProxy($response)
+        } catch (e) {
+          this.debug(e.toString())
+        }
+      }
+      getFn(e, t, n) {
+        let i = G.clientAdapter[t] || t,
+          r = super.getFn(e, i, n);
+        return t === "bodyBytes" && (r = G.transferBodyBytes(r, "Uint8Array")), r
+      }
+      setFn(e, t, n, i) {
+        let r = G.clientAdapter[t] || t,
+          c = n;
+        return t === "bodyBytes" && (c = G.transferBodyBytes(c, "Uint8Array")), super.setFn(e, r, c, i)
+      }
+      getVal(e) {
+        return $prefs.valueForKey(e)
+      }
+      setVal(e, t) {
+        $prefs.setValueForKey(e, t)
+      }
+      msg(e = this.name, t = "", n = "", i) {
+        $notify(e, t, n, {
+          "open-url": i ?? ""
+        })
+      }
+      async fetch(e) {
+        return await new Promise(t => {
+          let n = {
+            url: "",
+            method: "GET"
+          };
+          for (let [i, r] of Object.entries(e)) i === "id" ? n.sessionIndex = r : i === "bodyBytes" ? n.bodyBytes = G.transferBodyBytes(r, "ArrayBuffer") : n[i] = r;
+          e.bodyBytes && delete n.body, $task.fetch(n).then(i => {
+            let r = {
+              status: 200,
+              headers: {}
+            };
+            for (let [c, o] of Object.entries(i)) c === "sessionIndex" ? r.id = o : c === "bodyBytes" ? r.bodyBytes = G.transferBodyBytes(o, "Uint8Array") : c === "statusCode" ? r.status = o : r[c] = o;
+            t(r)
+          })
+        })
+      }
+      done(e) {
+        let t = e.response ?? e,
+          n = {};
+        for (let [i, r] of Object.entries(t)) i === "status" ? n.status = `HTTP/1.1 ${r}` : i === "bodyBytes" ? n.bodyBytes = G.transferBodyBytes(r, "ArrayBuffer") : n[i] = r;
+        $done(n)
+      }
+    },
+    je = G;
+  pe(je, "clientAdapter", {
+    id: "sessionIndex",
+    status: "statusCode"
+  });
+  var Cr = class extends we {
+    decodeParams(e) {
+      if (typeof $argument < "u")
+        for (let t of Object.keys(e)) {
+          let n = $argument?.[t];
+          n !== void 0 && (e[t] = n)
+        }
+      return e
+    }
+  };
+  var oc = g(h(), 1),
+    fe = {
+      config: "YouTubeConfig",
+      advertiseInfo: "YouTubeAdvertiseInfo"
+    },
+    xr = {
+      music: "youtubeMusic",
+      video: "youtube"
+    };
+  var F = K.getInstance("YouTube");
+
+  function vi() {
+    return (F.request.headers["user-agent"] ?? F.request.headers["User-Agent"]).includes("music")
+  }
+
+  function Wr() {
+    return vi() ? xr.music : xr.video
+  }
+  var pc = g(h(), 1);
+
+  function ai() {
+    return F.decodeParams({
+      captionLang: "off",
+      blockUpload: !0,
+      blockImmersive: !0,
+      blockShorts: !1
+    })
+  }
+  var gc = g(h(), 1);
+  var oi = "1.0";
+
+  function Gi() {
+    return {
+      whiteNo: [],
+      blackNo: [],
+      whiteEml: [],
+      blackEml: ["inline_injection_entrypoint_layout.eml"],
+      dirty: !1
+    }
+  }
+
+  function si() {
+    let l = F.getJSON(fe.advertiseInfo);
+    return l?.version !== oi ? Gi() : {
+      whiteNo: l.whiteNo,
+      blackNo: l.blackNo,
+      whiteEml: l.whiteEml,
+      blackEml: l.blackEml,
+      dirty: !1
+    }
+  }
+
+  function li(l) {
+    if (!l.dirty) return;
+    let {
+      whiteNo: e,
+      blackNo: t,
+      whiteEml: n,
+      blackEml: i
+    } = l, r = {
+      version: oi,
+      whiteNo: e,
+      blackNo: t,
+      whiteEml: n,
+      blackEml: i
+    };
+    F.setJSON(r, fe.advertiseInfo)
+  }
+  var wc = g(h(), 1);
+
+  function ci() {
+    return F.getJSON(fe.config) ?? {}
+  }
+
+  function ui(l) {
+    F.debug(`saveKeyConfig: ${JSON.stringify(l)}`), F.setJSON(l, fe.config)
+  }
+
+  function Ki() {
+    let l = {
+        adCache: si(),
+        config: ci()
+      },
+      e = ii({
+        url: F.request.url,
+        bodyBytes: F.response.bodyBytes,
+        state: l,
+        params: ai(),
+        platformKey: Wr()
+      });
+    if (e == null) {
+      F.msg("YouTube Enhance", "\u811A\u672C\u9700\u8981\u66F4\u65B0", "\u5916\u90E8\u8D44\u6E90 -> \u5168\u90E8\u66F4\u65B0"), F.exit();
+      return
+    }
+    e.changed && (li(e.state.adCache), ui(e.state.config)), e.action === "body" && e.bodyBytes ? F.done({
+      bodyBytes: e.bodyBytes
+    }) : F.exit()
+  }
+  try {
+    Ki()
+  } catch (l) {
+    console.log(String(l)), F.exit()
+  }
+})();
```
</details>

**Soul_remove_ads.js**（新增） · +50 / -0

<details>
<summary>展开差异（+50 / -0）</summary>

```diff
@@ -0,0 +1,50 @@
+/*
+脚本引用 https://raw.githubusercontent.com/RuCu6/Loon/main/Scripts/soul.js
+*/
+// 2024-10-15 10:20
+
+const url = $request.url;
+if (!$response || !$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/chat/limitInfo")) {
+  // 私聊限制
+  if (obj?.data?.limit) {
+    obj.data.limit = false;
+  }
+} else if (url.includes("/v6/planet/config")) {
+  const gamesToRemove = ["异世界回响", "狼人魅影", "梦想海岛王", "幻想星球", "爆弹喵", "星球实验室", "兴趣群组", "群聊派对"];
+  if (obj?.data?.gameInfo?.gameCards?.length > 0) {
+    obj.data.gameInfo.gameCards = obj.data.gameInfo.gameCards.filter((card) => !gamesToRemove.includes(card.title));
+  }
+  if (obj.data?.coreCards?.length > 0) {
+    obj.data.coreCards = obj.data.coreCards.filter((card) => !gamesToRemove.includes(card.title));
+    obj.data.coreCards.forEach((card) => {
+      if (card?.secondCards?.length > 0) {
+        card.secondCards = card.secondCards.filter((sc) => !gamesToRemove.includes(sc.title));
+      }
+    });
+    obj.data.coreCards = obj.data.coreCards.map((card) => {
+      if (card.style === 2) {
+        card.style = 1;
+      }
+      return card;
+    });
+  }
+} else if (url.includes("/homepage/diamond/position/info")) {
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter((item) => !["GIFT_WALL", "PET_PLANET", "SHOP"]?.includes(item.code));
+  }
+} else if (url.includes("/chatroom/chatClassifyRoomList")) {
+  if (obj?.data?.roomList?.length > 0) {
+    obj.data.roomList = [];
+  }
+} else if (url.includes("/post/recSquare/subTabs")) {
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter((item) => [2, 6, 7].includes(item.tabType));
+  }
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
```
</details>

**BaiduSearchHomePage_remove_ads.js**（新增） · +8 / -0

<details>
<summary>展开差异（+8 / -0）</summary>

```diff
@@ -0,0 +1,8 @@
+/*
+脚本引用https://raw.githubusercontent.com/Keywos/rule/main/JS/baiduindex.js
+*/
+//2023-09-13 22:48:24
+const baidus = `<html lang="zh-CN"><head> <meta name="referrer" content="always"> <meta charset="utf-8"> <meta name="viewport" content="width=device-width,minimum-scale=1.0,maximum-scale=1.0,user-scalable=no"> <meta http-equiv="x-dns-prefetch-control" content="on"> <meta name="description" content="全球最大的中文搜索引擎、致力于让网民更便捷地获取信息，找到所求。百度超过千亿的中文网页数据库，可以瞬间找到相关的搜索结果。"> <link rel="dns-prefetch" href="//m.baidu.com"> <link rel="dns-prefetch" href="//ms.bdstatic.com"> <link rel="shortcut icon" href="https://ms.bdstatic.com/se/static/wiseindex/img/favicon64_587c374.ico" type="image/x-icon"> <link rel="apple-touch-icon-precomposed" href="https://psstatic.cdn.bcebos.com/video/wiseindex/aa6eef91f8b5b1a33b454c401_1660835115000.png"> <meta name="format-detection" content="telephone=no"><noscript> <style type="text/css"> #page { display: none; } </style> <meta http-equiv="refresh" content="0; URL=http://m.baidu.com/?baiduid=EEE04C85E282BF7A74A39B3D8D10365E&amp;cip=111.19.88.255?index=&amp;ssid=0&amp;bd_page_type=1&amp;from=0&amp;logid=7777011404765231730&pu=sz%401321_480&t_noscript=jump" /> </noscript> <title>百度一下</title> <style type="text/css" class="spa-index-style" data-lsid="plus_css_head"> :root { --allbg: #f1f1f1; /* --borders: 1px solid #4e6ff2; */ --inputbg: #e6e4e4; --bdyx: #4e6ff2f1; --textin: #000000d1; } @media (prefers-color-scheme: dark) { ::backdrop, :root { --allbg: #1e1e20; /* --borders: 1px solid #191919; */ --inputbg: #353539a3; --bdyx: #5d7eb3; --textin: #eaeaebcc; } #logo.use-festival img { filter: brightness(600); } } body, h1, h2, h3, p, div, input, button { margin: 0; padding: 0; } body { height: 100%; background-color: var(--allbg); overflow-x: hidden; max-width: 100%; font-family: Arial, Helvetica, sans-serif; text-align: center; -webkit-text-size-adjust: none } input, button, textarea { -webkit-box-sizing: border-box; box-sizing: border-box; border: 0; border-radius: 0; background: transparent; -webkit-appearance: none; outline: 0 } #logo { height: 57px; padding-bottom: 17px } #logo.use-festival img { max-width: 217px; height: 100%; } #index-form .con-wrap { display: -moz-box; display: -webkit-box; display: box; width: 100%; } #index-form .con-wrap .con-inner-left { -webkit-box-flex: 1; -moz-box-flex: 1; box-flex: 1; display: -moz-box; display: -webkit-box; display: box; border-top-left-radius: 12px; border-bottom-left-radius: 12px } #index-card .se-input, #index-card .se-encode { display: block; margin: 2px 0; padding: 6px 35px 6px 6px; font-size: 18px; line-height: 24px; -webkit-appearance: none; -webkit-box-flex: 1; -moz-box-flex: 1; box-flex: 1; min-width: 0; -webkit-tap-highlight-color: rgba(0, 0, 0, 0); } #index-bn { position: relative; right: -1px; /* box-sizing: inherit; */ width: 58px; height: 49px; line-height: 49px; padding: 0 10px; border: 0; font-size: 16px; font-weight: 700; white-space: nowrap; letter-spacing: -1px; border-top-right-radius: 12px; border-bottom-right-radius: 12px; text-shadow: none; padding-right: 20px; /* background-color: var(--bdyx); */ -webkit-user-select: none; user-select: none } .se-form #index-bn { right: -2px } .index-banner .index-banner-text { display: block; overflow: hidden; max-width: 85px; height: 21px; font-size: 12px; } #index-card .se-input, .has-background #index-card .se-input { height: 49px; } #index-card .se-form .se-input, .has-background #index-card .se-form .se-input { height: 47px; /* width: 100px; */ padding-left: 12px; padding-right: 12px } #index-card .se-input:focus { outline: 0 } #index-card .hidden-submit { position: absolute; z-index: -1; width: 0; height: 0 } /* .searchbox-exp #index-bn.qm-activity { color: #333 } */ /* .searchbox-exp #index-bn:active { background-color: #4662d9 } */ .searchbox-exp #index-form { height: 49px; margin: 0 16px; border: var(--borders); /* 1px solid #4e6ef2; */ background-color: var(--inputbg); /* background: #fff; */ border-radius: 22px; -webkit-box-shadow: initial; box-shadow: initial } .searchbox-exp #index-form.se-form { height: 51px; margin: 0 17px; border-width: 1px; box-sizing: border-box } @media (min-width: 801px) { .searchbox-exp #index-form.se-form { margin: 0 30%; } } #index-card .input-wrapper { flex: 1 0 auto; position: relative; min-width: 0; -webkit-box-flex: 1; -moz-box-flex: 1; box-flex: 1 } #index-card .input-wrapper .se-input { width: 100% } #index-kw::-webkit-search-cancel-button, #index-kw::-webkit-search-clear-button { display: none; } </style></head><body> <div id="page"> <div id="index-card" class="" data-lsversion="3965f6be7add0277"> <div class="skin-container" id="skin-container"></div> <div id="header" class="searchbox-exp "> <div id="userinfo-wrap" class=""> <style type="text/css"> #userinfo-wrap { height: 20% !important; } #logo { padding-bottom: 40px !important; } </style> </div> <div id="logo" style="opacity: 0.8;" class="use-festival"><a href="https://www.baidu.com"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAiYAAACvCAYAAADJ7hV/AAAACXBIWXMAAAsTAAALEwEAmpwYAAAGoGlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSLvu78iIGlkPSJXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQiPz4gPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRhLyIgeDp4bXB0az0iQWRvYmUgWE1QIENvcmUgNy4yLWMwMDAgNzkuMWI2NWE3OWI0LCAyMDIyLzA2LzEzLTIyOjAxOjAxICAgICAgICAiPiA8cmRmOlJERiB4bWxuczpyZGY9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkvMDIvMjItcmRmLXN5bnRheC1ucyMiPiA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtbG5zOmRjPSJodHRwOi8vcHVybC5vcmcvZGMvZWxlbWVudHMvMS4xLyIgeG1sbnM6cGhvdG9zaG9wPSJodHRwOi8vbnMuYWRvYmUuY29tL3Bob3Rvc2hvcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RFdnQ9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZUV2ZW50IyIgeG1wOkNyZWF0b3JUb29sPSJBZG9iZSBQaG90b3Nob3AgMjMuNSAoTWFjaW50b3NoKSIgeG1wOkNyZWF0ZURhdGU9IjIwMjMtMDktMTJUMTY6NDM6NTQrMDg6MDAiIHhtcDpNb2RpZnlEYXRlPSIyMDIzLTA5LTEyVDIxOjQwOjM2KzA4OjAwIiB4bXA6TWV0YWRhdGFEYXRlPSIyMDIzLTA5LTEyVDIxOjQwOjM2KzA4OjAwIiBkYzpmb3JtYXQ9ImltYWdlL3BuZyIgcGhvdG9zaG9wOkNvbG9yTW9kZT0iMyIgeG1wTU06SW5zdGFuY2VJRD0ieG1wLmlpZDozN2U4OTRjNS1hM2JiLTRiZDgtYjZhNy03MGRmZWRhYzVhYjkiIHhtcE1NOkRvY3VtZW50SUQ9ImFkb2JlOmRvY2lkOnBob3Rvc2hvcDo1MjJhZDdiYy1iN2IyLTU2NGYtOGU5ZC1kMzk4MGU0NWQ3OGUiIHhtcE1NOk9yaWdpbmFsRG9jdW1lbnRJRD0ieG1wLmRpZDo3N2JiZGVkNS0xZDVjLTQyMmItOWQyYi05Y2M4Yjc3NmRmNGUiPiA8eG1wTU06SGlzdG9yeT4gPHJkZjpTZXE+IDxyZGY6bGkgc3RFdnQ6YWN0aW9uPSJjcmVhdGVkIiBzdEV2dDppbnN0YW5jZUlEPSJ4bXAuaWlkOjc3YmJkZWQ1LTFkNWMtNDIyYi05ZDJiLTljYzhiNzc2ZGY0ZSIgc3RFdnQ6d2hlbj0iMjAyMy0wOS0xMlQxNjo0Mzo1NCswODowMCIgc3RFdnQ6c29mdHdhcmVBZ2VudD0iQWRvYmUgUGhvdG9zaG9wIDIzLjUgKE1hY2ludG9zaCkiLz4gPHJkZjpsaSBzdEV2dDphY3Rpb249InNhdmVkIiBzdEV2dDppbnN0YW5jZUlEPSJ4bXAuaWlkOjZhODZlMzZjLWMwM2QtNDI3Mi1hZmQ3LTMzZjlhNThiY2FkNyIgc3RFdnQ6d2hlbj0iMjAyMy0wOS0xMlQyMTo0MDozNiswODowMCIgc3RFdnQ6c29mdHdhcmVBZ2VudD0iQWRvYmUgUGhvdG9zaG9wIDIzLjUgKE1hY2ludG9zaCkiIHN0RXZ0OmNoYW5nZWQ9Ii8iLz4gPHJkZjpsaSBzdEV2dDphY3Rpb249InNhdmVkIiBzdEV2dDppbnN0YW5jZUlEPSJ4bXAuaWlkOjM3ZTg5NGM1LWEzYmItNGJkOC1iNmE3LTcwZGZlZGFjNWFiOSIgc3RFdnQ6d2hlbj0iMjAyMy0wOS0xMlQyMTo0MDozNiswODowMCIgc3RFdnQ6c29mdHdhcmVBZ2VudD0iQWRvYmUgUGhvdG9zaG9wIDIzLjUgKE1hY2ludG9zaCkiIHN0RXZ0OmNoYW5nZWQ9Ii8iLz4gPC9yZGY6U2VxPiA8L3htcE1NOkhpc3Rvcnk+IDwvcmRmOkRlc2NyaXB0aW9uPiA8L3JkZjpSREY+IDwveDp4bXBtZXRhPiA8P3hwYWNrZXQgZW5kPSJyIj8+/qY1vgAAKkxJREFUeNrtnQl4G8XZx4NWlmQ7N0coBAhXQVrZSXZWdhwnYAIE0n7hdinlvikEAoVAIZSau0DDESilQCmh3NcHH7QcLfdVjnKHctOZlWTHTmySkIsk3m9Gdi7iQ7uaXY2k//953oc8D4m0Mzva97fvvO87A2zbHgCDwWAwGAymgkEQVGTSE61bRhN0rxixztAJPS9qWDNiCXZsVcLavWoCHVYIYxhdk/yxnqBT+RhOj5rWuXwcv9ZNelQ1SRt1dVY57jIEQRAEqQwjJLlHzKAPRwmbHzWo3bux1TGDvSVghZD0ZiqNgUNIbZTQ2/g1pvobAx/nZ9wuGVvPtsLdhyAIgiAF1NBgB2OEncLt474dea+2PEboxXqjHcrnOER0hMPGi27GwMe+ktsDumnVYEVAEARBUJ4UrbV25g75TZdAsqFzN+gn8URqfH7Aip4fJXRZ7uNgq/l8XEGIXYbVAUEQBEE+SjesE2MG+04GlPxgi+cC38ZQZw3n3/m23DFk7J1qM7ULVgkEQRAE+aAYobM9cOZrTSTLej0GQtqHCIDwagwcsBZX1STrsFogCIIgyFMoYVd4CSVrjdDpXo2hvr5tUJSwN7weQ8ygHXoiOQarBoIgCIK8iZSc7wuUrIUTdoAX4+DQ86R/42Ct8XHpKFYPBEEQBElU3LAO9BVKupx6Smy5yByHTqxf+D8O+o3e0DoQqwiCIAiCJEg0RIsR2pwHhy5yNW6RNY6amuSmIoKRp3HciJUEQRAEQRIUJWxOPpx5d9SkUyd0gqRx3JnPcXA4mVgM6wHtymFoKw9BUN6kJ6x98+fM1yaR/iPnqE+C7iDgIL/jYJ83NNgRgAkMBjCBIMhtlMGbPh+Oow2imVtOgGXSq/M/DmrrBj0JYAKDAUwgCHLjzAmdoIIz74aTa92OY8oUOxwlrE2FccQMOhdgAoMBTCAIcqHMgXyKgAm/lna3J/pGzeSR6gAWteOETQaYwGAAEwiCnDjz8entooStUsmh6ybbz9VYfO1bklWuyd8BJjAYwASCIEfREnaBSs68+xTf3zsdR1OTHRAdWNUaC+scO7F5c4AJDAYwgSAoWzAh9DkFweRNp+PQa5KjVRtHxhLsUIAJDAYwgSAoC4mS1iihyxQEk5XVk1sqHYGJaU1TEkwIvRVgAoMBTCAIyiZakkjuqaQzz5TbJic5AhOD3a/iOGKEfgUwgcEAJhAEZQMmJrtcXTCxTnQyFjX6sPRi49PbAUxgMIAJBEH9OXPCHlXWmRN2oSPIIowpC1kJa1+ACQwGMIEgqH9n/qayYGKymxyNxaAr1B2LdTzABAYDmEAQ1D+YWKo68xihD2U7DnEqsrJQIiImxLoIYAKDAUwgCOpDmb4fhK1UF0zYy1mDCUnvqjKYxAx2C8AEBgOYQBDUhwhp+5HKzpzb61lHfhJUV3oshD4BMIHBACYQBPWhTCt6pZ05eyHrsdRaOys+lmcAJjAYwASCoL62PxTPy3DizFWHLCf5MgATGAxgAkElqYYGO6h4Xsb/ZTsWPdG6peJjuQNgAoMBTCAI6i/SQNhShZNfH8h2HIS0D1G8Kud6gAkMBjCBIKgfxQhtUdaZm/RqZ5BFv1UXTNilABMYDGACQVD/EZMPFc4x+aVDyHpPXciypgFMYDCACQRB/UcZblX3rBy2j6OxGOwRVccSr2EmwAQGA5hAENSPdJMepWzEpNba2VnEhF2jaOLrdyLRGGACgwFMIAjqR3HCdlS0Idkip848lrCOULRU+LlCXR9weDCACQRBvos7zuZi6JSqaidbPr8XA0xgMIAJBEHZbucY9C718kvoma4gy6CfqFeRQycATGAwgAkEQdmCSYIlVHPmVcSqcgcm7EbFoiXvFfLagMODAUwgCMrXds6rCjVWY/xBs4mrcZjWFMWiJUcDTGAwgAkEQU6jJmbyEIWc+a/djqOpyQ5wsPlSkWhJs95ohwAmMBjABIIgh2pstDXuTL9RoKna0pqa5KY5QZZBz1SkQdyFhb4u4PBgABMIgvp2uuKwugTdSyfs1JjBLoiZtClqWDOiCXZotcniOW3nqLANQuhtuc5Rbe2CwaLcOM/j+JSQdIXbMYh/q5PkHlHTOp7f6990GT0vZliHi5ygKVPsMMAEBgOYQFBeJMpgY4Rdwe3j/pt50Xnc/qQnkmNcwUl+k0eXV5upXWTMmZivPG7hfF9lUOIYOhvtkE6sX/B//zy/hyv6iyxxe0Y32WEi2gUwgQFMIAjyPjpSZ+0kIEM4bJcO8sHq8S1bOPnOhgY7wr9zbl6cummdK2vuREQhX+NwkyMTJ2wyv97/uozOfC3OFRL3DmACA5hAECRd4g24q706Wy0hz2G+6IjqCIhqkqP59y/x2aG/LhJXZc6jiFrwcaz0u8urk3GMaegYyq/xL5K2j9Jx02oAmMAAJhAESZOIcHCYeMGDRMx7nYT8q2qSddxhLvDpLJnFTs/FyRqyiHWRj2fi/N1JXole2xzj8JmSfJ9X8ft2DsAEBjCBIChniRNouaNKelgl4ghOhOPkTs7yuHJlvkjm9HJeY8S60odOtXc5OdtH5NLECG3xMHLzkIytHTg8GMAEgkpUVQm6A3fSbT6UsM5xstUQT6S2ySbp1mUjNSs+Lh31Y35FFMHDhnDXOGkIJ3KHpEdKejR2H8AEBjCBIMixCGkf4ucZLyKC4OT6xJu3brDLRLWJzFwMnaS39XOeuyteWiQCyZeidNvJNdTXtw3ys1+MKCcHmMAAJhAEOXH6wShhz/rc+GtVtZEc53iribAdo4Te2m8pa99v8W87deYyVT25pTLT/8WgHTnM4Tduq2BEnxb/q4SsXwBMYAATCIKydVTT89SV9LO6OqvczTWPndi8OX8TP1kAVSZxtf/IwgKR3xIz2f7KbJ1NoMMyDcvEGUEc1LLoD/NfAWUCqtz2DdET1r55ava2KF47bwTABAYwgSCoT4nW69zhtefxsLxZuY5B5KuIPBE9QafGEuxY3WRn6QY7TfxZdJKtrmnZXnYZsPyttHRFzEyN5ffiZ7phnRgj1hncThfNy3QjOUmAWK7fkelG62Vis0cddeHwYAATCCoh5bnLqogCrBhdZ22NO+FDZMxkM/Pb7p+tdtMNGA4PBjCBoBJRFUnv6nfzL6+iJlDfEltmHAxaFTjt+HmACQxgAkFQj9KJdb0KJ+CKHBG9zhqOO+LhvTataUqcdiwSYWubYwATGMAEgqANlKnEUeANel3VBvsN7oo3Evk1rs/A8aYR3FUAExjABIKgDd+gE3SqKo6qO8T/H9wVbxQz2ESV7rVIwHWSjAyHBwOYQFApOCtCH1LLWVFbtEjHnfHiXrNZqt1rcZIxwAQGMIEgaL3Qfv+9P/zfzqHn4e54AqFfqXevresBJjCACQRBXY4qQXXVHFV3w7U3cHfkqtpkcSXvtUFfA5jAACYQBGWkG+wYFZ2VOAeHELsMd0jmvaYnKQqhS7M9CRkODwYwgaAiV9RkNyn6Fm2LN3zcIanbOLNVvdfxWqsadwiCIAgaILZMVHVWogU77pDUe/2Cqvc6ZrLjcIcgCIIgUaVBFXZWl+MOSQWTNlXvtWiRjzsEQRAEidOEFyobMTHoXbhDctTQYEeUhZKuowiuwV2CIAgqcYlS4ajBOpV1WIQ9qtqcxROpbXST7Zc5udigZ+rEuog71StihJ6vE3ZqzLAOF03Mqie3VKp03YSkN1MZTNyeNgxBEAQVkcY0dAxV21mxZ/M9R9XjW7bgTnM6h43HOXw0O7j2VRz6PhAON06SP8226sSzyNj49HZqR0zoQ/hFQhAElbh0kt5WaTBx0N9CphobbS1m0J9xZ/k3WScu88+bFzXZdfmqNFK2X826rZyn8YuEIAhCxETpiEnMYO/7OR+2bW8igCRK2Gceng3Tye2+aK21s68QmmAJxSMmD+IXCUEQBA3gTmG5wm/Rr/gWUTDYRO4c3/VxbCs5BP2pagId5sf44uPSUcXBZDZ+jRAEQZDa5cKEPeZ5JKHRDkUJ/V3UYKvzNEYrlkju6fU4M7kyKm/boVwYgiAI6o4UvKVsuTBht3sdReBv6u/lf6yZ7Z1rBSR5NVaRN6NyBZZOrBPwa4QgCII4mNCHFS4h/Z1X465KWLvzz/9WrZwa+o/6+rZBHt7rdmVb0hM2Gb9GCIIgaIBuWtPUbbDGTvNozAermlsj8lzitfNGeDHuTPmyogc26g2tA/FrhCAIggZUm6ldlAWTBEtIjxqY7Lh85ZM4cNRfVdcmR0oHE0JvVTSX6GX8EiEZYpHgFSwcnOXGaDh4FWYQghQRdwxMwW2cZYTYZVIds2n9pKvxmdK9W9Y0aPuwtnbBYPlQpmQu0W/wK4RkiIYCi7jZLm05ZhCCVAETg91R7M3V4jXM5OP8riCgZF3OyT9lwple2xxTcZzVRnIcfoUQwGT90E84eG0B2SwWCV7OQoHfWOHADG7TaEhrTJUH61sike3tUaMiWJqFp46hQ4dKWyOhgOOyS1GuqtxbtEmvljW/Y+vZVjFCWwoJSryoTBJnI6mWAMth8XNxXXgKQACTDQdiF4txp9TJwoEvWVh7lEaCF9OwNnXB8OGDsVzVVrq8fFtp6yAc+Npl1ESpsuF4rVUtLSJE2NOFCCXrIM06WGJ07Ea1EpytE/EEgAAmRQwmvcDKKhbS3mCR4CV0YEjH0gWY9LjVkbAOUigZ8l/Sti8MdlohQ0l3vsl8PdG6pZQtLQ586oyNpaZMscP9XbMVDu9cYJHtgjQa0Y7OymeGtSf5y+8LShr3d7m92Od7DIFflQSY9DD5H/DBn0OHDBkGJACYrB/mjxL6qRpdQK3jZczr6JrkjznkLCl4MOna8vi7xAjSvxQB0HOyud5kJLhnqT2n82JhLasTnvnfXYj58uwe/KkkwWQ9QFksKDlVXr4N0ABgokrURORAVE9uqZSRT8E/7/VigJK1c2Oy46REkQg9WoHxfJNt7xKACcAEYFJ6tkxs86S32qoCiFDaYNKVg0D/lFfnm2DHSnG+JjurmKCku4T629F11taSoO21PEZKVjqpxAGYAEwAJqUaQQkHGAsH9wEmlDaY1NVZ5dxxfJyv8lgpUFJn7RQlbGnRgUkXnDwpZY5qm2N8vlfkp9KI/trJtQJMACYAk1KGk0zyT/Aam5Ay4EJpgolQtcnivjt2/n1xwnbM9dpt294kZrCXihJK1ubgJI+Us6VjXZSP84DEPQKYAExgABOH0RPtxfZhw4YAGUoTTDL5Jibdm7+dL/IrtK+byUPkJHZaZxQ1lHTn4YjeLLnOlWjexuf+f31M4H1pTEPHUKfXCTABmABMYGuiJ++3VlZuCWwoTTDJvFEnkmM4nKQ9drIrYibbXwpM1TBT1cP5vDhfpqHBDuY6Z+IzYoQ+6MP1PpBNaTDABGACMAGY9FtajAZtpQsmXeH+9LYcHj7x6jwccX6NjOusqUluyp0fLQUoWbelw66TMXeNjbbG4eRuD6FkltPtG4AJwARgAutrop5DzknpgolQfX3bIOEEpR6AR+gTos+IjOvr6sHCnikpKFkXcfqZjDnsys2xDucQYUkEEhY3rANzvTaACcAEYALbOHISCV4BfChdMFmjKmJVcWdzj8gJyeXU3GiC7iU3qsMuLUUo6c7bWBwfl47KmktRlSWSYnM78JCldELPk9GPBmACMAGYwHrb0llNy4MTgBClDSZrq3ZqkyN1g57JIeOFbHI6OMh8yR3dLeKwQNkHtukm+zl3hJ2lCibdcPLF2InNm8ucV7E1Js6x4Z/9VMygHf3fY9rC7/Nf+Jo4QOaJyACT4gATcSwK/+95sL7NCgf3BZg4g5OP7KYmnAIKMNkoP6GKpHcVCayijJU7p1P4G/cJwkHFE6nxbqowsoYSIzkpX704FISTt2RFKHra5hGl3CLSlQFBwn4p7jH/82HiHsRr543wco0BTIoATMLaH/CkdyAsSCdbOtqxWDEAExWk1yRHRwldCCjZ8DwdGZU6qglgAjABmMD66g77ZS7Z9RDARIai49Pb5VrGvNvkpH3XvYuytmuuby8UOLmj2O53y4gRleJk9Hwbf/6dKut3Kk5MFkUFSlljo6YCmFjlZTU0HLzBqbVVVPzIz3Upci+dXqMV0Q4HmHgCJ8HJQAm5attss0FWOHCGDMv26PJCVTyR2kbkrOTqwA84NG070dz/rCikyMmN+FV54IjC2i2SnqPvFvjLvKdgIp5hrmCvMlTl63oIBea7yLWZ4zuYiCRRWQ6mP+P0frY4fI+Gtdn8pj/jZpLcjVG7H48oKH9QQr+S4byLGUy6e5zchBUjTyK/joYD8yT5iQsBJgATP8FkVV73YivLxljh4PX8Wjo8hJP2bEN+ECRLotFblNCvZTnuogeTrtLsP2DrVY6sSLBB1jM0HQpFC3kucgWT5khkFIePo3q1sHabS/97QZ+fK9n49y12kcfzal+fmSwvG1d0YLJGLQMHbkFD2l1ewcnayYMgP6BEnBZs0G9kOu2SAJOuRna3icoprKKct3FukpQD9kmhz0WuYMLKtZ8jLcLHPiaqgMl6C+h8j5JgT8OjCvJDVQYlMYPOk+2wSwZMuiInjzY02BGsJpfbOLa9CX/mpSQ1q7wUYAIwKWkw6Sb9mz04fRj715DnEg3ZvDrhuKTApPtkX0LacWK4C6XKg/Wynp2pirKxABOAScmDiTiEj4YDLZIn7294XEFeKtOszcPmaaUGJt2Rk49Erg5Wl9OXu+B1KOUHmABMVP1hrVtkrzhezGFttsrG52gWv38z+cPj5GRIOyQZCe7RPHDg5r780IcMGSZrHFYo8NtCD5tzB3qJ1066JMGkq3V8s55gCeCGo20cJqnVwjUAE4AJwKRb3MlOkjzO910s5gJdKIFPxGIRjXGswYOHe3F/0GCtSyIPImqw+/xw0KUKJt2Rk6W6aR1csBGMSHA3/gz6wA/jv6e5EnPzqF/XnY1l3ewLYAIw8YRwI5EdJPcyebtkwGTD+7uE/8D+mA6FdgWYyJU4byVG2L/8cs4lDSZdJwB3Rk02sxDXSjKs/RROTMqzYjrABGCSN3UMHTpU8lbOS6UIJuvd506RZyOAD2CSu6qIVcWhhPnpmAEma5Ji6V/1RjsEMAGYAEwAJr6qJRLZXjKY/L2UwWS9+73YimgnAEzcq7vyxvfD+AAmG+SdPF9IFTsAE4AJwKQYkl8ryhKSt3LuA5hs8KN7XBw0BjBxJt2kR3Gn+H0+nDHA5Idwwj4ulIodgAnABGBSBGDC3+pPlDrOSPBygMlGC+of9k47hQEm/Ut0IuWO8Jp8OmKASY/bOvOqEtbuABOAiZdgYoW1KdxXftirhQOWyxfmt6xwYJpfRkPa3S6us6OvsVuhwEWlEzEJa4/IBRPtWIBJjz++x+yGhiDApL8kV/p8vp0wwKTXyMlKbmcDTAAmXoFJ/8Ua7g7x46DwV3+rw7TjcIif2x9xeflIfl1LpS7o8uAEgEmvvQpmAUx627pJ1UcNllLBAQNM+q3aeaS+vm0QwARgAjABmMifvJB2j+QFvcweNSoCMOl1DaxkA0NxgMkPocSalq98EoCJ6wMAP42PS0cBJgATgAnARCKUBGZ6kEvxT5eL2S6dqIn2IsCkSw0NdjBmsFtUc7pegMkeU5L2PfcvytoOPrw5pzFcd1NH1t/1u1ntbuFkYdykewNMACZ+gQl3+McUAphY4cAMgImTH+6gQZvyhXC7F4tZ3AyASVY/xP1KHUzEVgCHkqe8ggtjPMs495NPn2fPbJpvX3tjhz3nnoVZOeq/Pf2ddDAR1+JEZ5/fltP4P/9iRdbf9e77y3PKO4ma1vEAE4AJwKQbSgYPHs7Cgc8BJv1IJF0my4N1NBy8gV/HAo8W84qWgQO3AJhktQDvL2UwGV1nbc2h5H3ZMLL31JR92VUL7FdeW2qvWNFp+6VSBpO1gGKyy8XZMQATgImKYMJB4TPxPV6bACD+Xa0u/UJewKTTj4nptltEuZLooZE504FDg/eLWbvL7cOk9MAksDjbXJxiAxO9tjkWNVhSJpAcdWKL/d4Hy+18CWCyNnpyjyj3BpgATNTLMSmIF9Y5cJhy7fvmUCiWS0RHGePA0FZR8aNUeXC8FQqcKw7X8mgR7l9qYFKVoDvIrLw56Bdp+9XXl9r5FsBkg0MA78xn5CRnMAkHPuG/+VML3UQzLoAJwKS0LRK8eECRSjRG4z/0c/g42yXP2e9KCUzG1rOtooR+LcsB3nzrt3ZnZ6etggAmG7Wxn12oYMKd5NPF8NziTu4AgAnApJTt37auhwYUuVLh8C5u9w5z2foqBjCpqUluGjPoXFlJrc8+t8RWSQCTjU0n7FKACcAEYAIwycc+5KduE14LUVZIO9Dv0upCB5Pa2gWDuaN6R4azm7i3ZX/y6QpbNQFMes05OQdgAjABmABM/Ezg/ChVXr7NgBJTdzKxDEiYW+xgInINYgZ7XIaTq66heU1wBZi46hDbqSfoVIAJwCT/5cIF0UbiJoBJbm/7t1kjR5YPKEGxSPASOYswYBU7mEQNa4YsJ/fgI4ttVQUw6fPwv/Yx45pHAUwAJgCTfvuAnQEwcRdqepuFg/sMKGFZEe0IgEn/qjaS4zLNtyQ4t99etsBWWSqCyWefqwEmXXDC3vKrjBhgAjApUFuW9Q4EYGSDxfNoy4gRlQNKXFZY+wnApG8RYpdxKPlYhlOrm2TZ3323GmBSwGDiZ74JwAQ5JgUaLZnhZJIBJRvaQr6I/pgMh39cumAS3Bdg0s8WjslmynJot9+50FZdAJOswGSJH1s6ABNETArwpf8xu6kpADDJ3ZbTSLBJ9PgAmABM1pdO0ttGCV0mqwpn2TL30ZJ080r7z3MW2kef1JJpVz92PMsk0fZnhxyeBph4AyePAUwAJgCTtdZhRbTj3UwyIKSf8wfSoVAUYAIwWSOZpwXfcZe7aMnSpavtWbM7MpChyunCAJPu6iqSNgAmABO3YNLdT+qUgraIdmwyEpzk+sUe8JFV2fACcUAgwARgIqIlMYOukOXEmLXSMZR8u3C1fejRzTl9L8DE00TY/wOYAEzcggkEMHECJ0usSLDBq/uQjkS2EyE8DgXX8x/cPXwhP0ND2jviaGluX/hsKYBJL9ESQmfLcmBTDkw5hpKVKztzhhKAifdWRawqgAnABGACMPFjW6dVZsO1dCi0q0i05T+Qr4p0vooKTPRGOxQjbIEs53Xl79sdg8kNN3dI+W6AidfGrlUXTAKWeO4UgT0NMAGYwLr6nLyZ67k5tKKM0LD2MAsFOosc5IoLTEzrYJnO6+XXnJ0a3NGxKpPcCjBRH0xihLY0NNhBFcEEBjABmBTnts5MN3NtNzZqNBy8qoQiTEUFJqLiQqbz+urr7x058lvv+FbadwNMvLc4Sf4UYAIw6QtM5lVWjuD/75aSt0hwomdgwh32an6zT/bRpouSXtF/n4a01/j3L/Wr10l60KDNnCzm7gX4QoltfRUNmIiunjGDLZbpuBYuclYmfOTxLQCTAgKTGKE3AEwAJn2BieiXhXuRuRcnewkmq/IZ/bEJKWMhbX8a1p70eptEJKlme13idGI+8d+UYE5O0YCJnmAJqSWltdSRE+/s7HRdGgwwyRuYvAcwAZgATEocTDbI2I4Ed+OD/Y+XVTqtm28+sF9Y0vUQX5SvlGiycNGASYyws2U6rUk/STpy4u3tq6Q6TYCJLwmwq8c0dAwFmABMACYAk7US4MAXxMueRU0i2hH9AlJYu72Eq5iKCUweyCeYWMmVAJOCAxNuCboXwARgAjABmGy4jTJiRCUf9FyP+v8/1dd3W5Hg7iVeXl1MYPKmTIclqmucSBzyBzApQDAxreMBJgATgAnAZCOlyoP1XuSciPH2dRoxX4wvAkyKBUxos2ynJdrKO1Ht7hbApMDAhK+biwEmABOACcCk58UU1p73YkIF9PS44CLBSWhIVxxgIhqrRQ3WKdtpJdPO2tFPn9EKMFnPPi0IMGF/AZgATAAmAJNeoheBU7ypzgmc0QsIPQEwKQ4widfOG+GF0/rw4+WOHPnfnv6uqMBkxswSABODPQ4wAZgATAAmPYNJRZnpUSfYOT2XLQe+kzy3K0ULZisUuCgDWRHtJK+Mw9YMgMk6VY9v2cILp3X3/YscOfJVqzrtffZLFQ2YNF2+oBQiJo8BTAAmABOASS9gUrGVNxOqPed10qs4yC9dUWb4NVetlZVbAkzWiZD0Zl44rWm/anV8Vs5rbywVeQtFASZ33LWw6MEkStijyoFJODDXimgnFrpxZ38zwCRjy/jn3+j7/IcCF/I5bAaY5FKdI5qceUN7/+6hh8qlEsHn+Wz6pchUW0XFjwAm6+WY1FnDvXBaNbsxe/XqTsdwcvNt3xYFmHz+xYoS2MqhD6sGJjhduPgiJqK4g3/HI6yiLOH1vCfLy0eycPBa0csLEZNcJ7OybIxHIaiveqjGeVrS5y+3wuGd/J4rgMlGEZMKrxyX0zyTNZpz98KcIidegMnUQ9KOx3HBb+cX+VYOvRtgAjDpDUyaI5FRwm9KjuL/k4PDPtILSAaGdD7nd/Dv+F62H01GtCNLEkxEMzSPOsDO72HhviungVvwynzMFcBkY0UN1uqF47rsqgW2WwnHfOzJLcqAycS9LVfjuO+hRfbJp8+zpzamM3CTrX3z3++VBxPdYJcBTAAmfZ0uzAaG4vz/P+uBb/qYRbTj7J12CucEJJHgXqJnl0cFEp9xkJra0ySXSFWO9rhHEZPmHiqALClgUhmqBpgUZ4O1NTZ6HLXb5q+yc1EqvTKTSCsg54xzWjNOvj+79MoF0sGkqobaqipvYEKsEwAmAJO+wGSD++rFMSrhQIvIB0kOGrRptmMUR6nQiHY0/3cfeJQC0S7mXxSK9DbJRQ8mgki9CD91O98vepjTZTJOarYbG7V8zBeSX3sEkwe8cl5XX9duq65swESYkyhGKYBJLJHcE2BSdGCyyAswyQBBQ0PQCgemiUi8BxGUpTSs3Sq2ZPrKxRSVn9KSWje278UBuNbgwcP7m+SiBpPMIXoh7U3vDvPT3t7AyW61VYWkz16UrzlDxKQnMLGu9Mp5GeNZ5pC+YgCT+x9eBDBZ/xTpmpbtASbFBSZukj6dnEYv1DF06FAWDv6e/9sVHlWT/lNsodhNTQHxfamKsrF8Pu8UeY3e9bXSHrPC4Z2zpb+iBRNr5MhyiYmovYHJ/RuAEL/RItohI8saERN1wCRuWAd66cB+Ob3V7uzsLHgwmXZ2K8BkXalwG//qTQAmRRcxcR59DwevcpffEdmBhrQHPewf8hX//Ne87VOivSNaaDid5KIEk2QkuKcn+3U/HHMkeEkPOSZtUj6/j5AbIib+gklXLxP5benXN1EGXOhgopvU/oZ+DzDxqFQYYKIEmEjxE47ueXmwjjv41wus8zcT1Tau4LyYwCRVXr6NqIf2ngA3iJgcsNGcSgIikbAEMFEDTIT4G/BHHpeW2q++vrSgwUTY+b+dDzDJ3E/rdIBJcYGJyAFx+Sy/QMaYuW9r5M/VLxWHEpEcfL49alQkh4FKBZNOGtZu88tEO3ixb8XtJWlRCocgJvYCN46YaK/IyjMRHWuxlaMImJjsJq+dWWI3piScOAETYU89u6TkwSRea1UDTDzcqs+1BYQLMFkwfPhgl8/Cs2XmTYprz4fP6y+xlfvl2c0DB24ugcDQpz+HvbPXeiH5+2QmDOVah46IiRzpBtvHlxJTk9p33r2woMFEJPTO/WRFyYJJzKD/9SK/BGCyfv5FsMlvMHH7rBKVNrLHLyCJRYJXZKpt8r1tE9IeYOHwjvJuLgAjhwZo2ok9gonkk4z5wvuIVpQRgEl+waSpyQ7ECLP8cm5iS2TJ0tUFCSbCxnI4eezJ70oTTEza5Fn+HMCka0sl1y1zF2Aieku5yzHRjvMsclRevjUHgz/LKLpwsZZetMrLauRTJwDD9TZLb2fYiDbyXjVzEx34uN3uqYW0ewEmPStmssv9dHDjJ1n2n+cstJfmGVDcgMkaO+u8Nvs/n60oITBhnV6UCQNM1m1l5HyAn0swYZHgbq5aroe1//F6XpKVZaP5M5f65P+Ws3LtMO/CYQAMdxYJ9vlG5OMCUTkru+jAJFpr7ZyPfhgT9rIy5+PMX7Cq4MBkjR1/6jz73gcX2Z9/ucL30mg/wSRG6POeOqCcwSSQ9Pzlxjt7jP/G05KeFdOd+0ut0dWce3S4ntguFBELFg5eJzq8+pxjuVSkLYj1KD3dAJDhakGnW0aMqOwbTLQ/AEyKD0wyURODPpwPOFljB/48bf/++nb79TeX2cuWrS4YMFnfxjVY9kGHpTNn/Zx5bps9s2m+feHF3tkp0+f5l/RK2GSVwQS2Nu/jDMcRk3DgLDffJZ5xsu5/V3dW7SARNRKQqcoOgui3wiLasVk3UQOYSE/02b/fxROJbO9VG3yASX7BpIqkd40StiqfcPLDSp599kvZhx3TbJ92VmvmxN7+HPXlVy2wH318ca8mzt4RsLDGxOeqMl6ljbAXPA/ZA0y8OdE2KzAJznLzXetHFPhnTOY+5C3nFnifP9/mFcj8LuTXOtfNOK2wNgVg4ryD3w1ZQ58oawaYFB2YdEVN2B1wxLCNWtAbyXEAk0KJmAT3dQ4m2iMuvqtjg88o136O+e8rTSJ0BMDEWdLY4yIbPOvSskhkO8/OOgCY5BVMxtazrWIGbYczhq1XIvxXP9YewESOpUOhqOMdBheVQCwU+BBgAjDxCkqecpPgY0W0EwAmxQcmmUTYBDsUDhnWlfDKKCHtQwAmBfNsSjlONCWkjEPGSjc9PgAmABMvoOQmJ5GSHvYlrwWYFB+YZLZ0CL0bjrnUja2Om1aDX2sOYCLlmX67i3LcMTIqOEWZrUrPaHGOj8jtAJgUjrW7SZDaiLSbmgI0rD0EMCk+MKmvbxsUJfTfcM6lbNYMP9ccwCTnMtfVzaFQzEVFjqvGmRxEDlUNTPgcfMwi2jEiCrR2XUWCk0SPG4CJugu3UzQZm1dZOUJmvTlf2Oe4CQUCTNQFE6F47bwRHE6+hoMuPdOJdb3f6w1gknNV5V/cVbBqf3WVZFsZqlYBTDJ+jYMHCwf36XOcA0N6V6PNPLW6B5j0eOMe+eFCkvpQEcdXhwOfAkyKB0zWNF7zs109TInS4DlenYcDMPHsGf9+bx27+3uxdNnAbJnoVJvnHJN2UeYsOpI7ArEhQ4bxZ/ivuH0BMMnfPtuloveILy2Vm5oCmSO7w9qrAJPiABOh6trkSA4nH8Npl0CkxKRX5wNKACY52XvJ8vKRrvIEK8oSLnNZNupr40fEpPsl+yWxXWONHFmee7Q/03vlAQFaABPvbtrKTLJPJNgk2vnm6wGzJqEqs8UT1h7n1zUfYFK4YCI0pqFjKH+TfhbOu2hLglfoBjstn2sMYOLYvucvgbPtUaMifhcwiMRSP8FEHPjK7cLmSGSUF2uvfdiwIZlK07D2vGdpCcUOJiLJKXNmDZ9EbreKsxFS5cHxuRKkZ5EUDkiC6MVhTMlIcI9kSDtEEK9o81uIRsu1n2UzbtHeX9Z3ijlT4T7GCDtHODE482LauqGfVpO0ke/1BTDJNk8w8BENB69yGyVZ+3vmQMP9SKvLipy9PAaTDu7bnuC+7Uwaiezg5zq0Bg8eLopDRO6N1LPhBJh0O76CNRrRjhJ7dlZIO1D8YMXpjyLjWpwnYDc2agMgKE/SE8kx3KG9VuilsCJ3htvLUcIe5XZnjNDZusEuE9UoMZOezP98TIxYp0dNNlM36FUxg93C/9693JE/yf/uu/y/3xZ8lMSkVxOSrlBhXQlHW+jPba98AXfSU8XLZ3rQoM1kzXdrZeWWbq+pp5dgkTKQyzitiHaESGAVn5PPaP9G4xJn+ESCuwt/nMv45g0J7wjvAUEeK2ZYhxdG1Q5L8et8Qifs0njCOqjaTO0yZYot5dRQvc4arptWDQeXk/jn38zB5Q0OO0sUn49Ofo2PicRmrGIIgiCoqNTQYAcFoMQM9r4inUqXiCiIiARwYDh4dJ21dV7mxEyN5ZDyS1HhIrZKBAyoECERjfOqTRbHyoUgCIKKXvEaZkZNdlMmQuFPbkSaO9t/iJ4bumGdKGBAQIGKc1M1gQ7TDbZP1LTOzcCKQd/xJ7LCgYiwN/hcTa+pSW6KVQpBEASVnMT+cBekCCdMn8gBVJZz+4b/+xe7c0AujpnsuJjBJootlEKfp6YmOxAnbEc9QafGiHUGB5VZfKyPCGjh/20VeTAuIkYr+Vx9qBN2e9RMHqknWrfEioQgCIKgH0iUG4ukWe6IJ+tm8pDM9k/COkI4Tw4cjcI5RxN0LwE0Y8Y1j9IbWgeW+pwJcCEkvVkVSe+qm6l6PWHty6HjAN1kh2Xmjc+f+DOHtf2jCbYbh7WdCLHLsNogSN23NhgMBoPBYDAl7P8Bht+8FNSgLysAAAAASUVORK5CYII=" alt="百度一下,你就知道"> </a> </div> <div class=""> <form data-formposition="i" class="se-form" id="index-form" action="/s" method="get" autocomplete="off"> <div> <div class="suggest-back" style="display: none;"><i class="c-icon"></i></div> <div class="con-wrap"> <div class="con-inner-left"> <div class="input-wrapper"> <input type="search" autocomplete="off" autocorrect="off" maxlength="64" id="index-kw" name="word" class="se-input adjust-input" data-sa="" style="color: var(--textin)" placeholder=""> <label for="index-kw" class="fake-placeholder"></label> </div> </div> <button id="index-bn" style="opacity: 0.5;color: var(--textin);fill: currentColor;" type="submit"> <div> <svg focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"> <path d="M15.5 14h-.79l-.28-.27A6.471 6.471 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"> </path> </svg></div> </button> </div> </div> </form> </div> </div></body></html>`;
+$done({
+  body: baidus
+});
```
</details>

**NodeLinkCheck.js**（新增） · +681 / -0

<details>
<summary>展开差异（+681 / -0）</summary>

```diff
@@ -0,0 +1,681 @@
+/*
+引用地址https://raw.githubusercontent.com/I-am-R-E/Functional-Store-Hub/Master/NodeLinkCheck/Script/NodeLinkCheck.js
+*/
+//NodeLinkCheck-mini-2.1
+const a = 'NodeLinkCheck';
+const b = 'RebuildNodeLineJsonByRE';
+const c = new Env(a);
+let d;
+if (typeof $argument != 'undefined') {
+  d = Object['fromEntries']($argument['split']('&')['map'](n => n['split']('=')));
+}
+let e = a;
+let f = '-';
+let g;
+!(async () => {
+  const [n, o] = await Promise['all']([i(), h()]);
+  c['log']('出口IP信息', c['toStr'](n));
+  c['log']('节点名信息', c['toStr'](o));
+  const p = c['lodash_get'](o, 'policy');
+  if (p) {
+    c['log']('节点名称', p);
+    const q = c['getjson'](b);
+    const r = c['lodash_get'](q, p);
+    const s = c['lodash_get'](r, 'server');
+    const t = c['lodash_get'](r, 'type');
+    c['log']('入口server信息', s);
+    if (!s) {
+      throw new Error('请先从Sub-Store订阅');
+    }
+    const u = await i(s);
+    c['log']('入口IP信息', c['toStr'](u));
+    const v = [l(c['lodash_get'](u, 'countryCode')), c['lodash_get'](u, 'city'), c['lodash_get'](u, 'isp')]['join']('\x20');
+    const w = [l(c['lodash_get'](n, 'countryCode')), c['lodash_get'](n, 'city'), c['lodash_get'](n, 'isp')]['join']('\x20');
+    e = (c['lodash_get'](o, 'path') || [])['join']('\x20➟\x20');
+    const x = {};
+    x['policy'] = p;
+    x['nodeInfo'] = r;
+    x['server'] = s;
+    x['type'] = t;
+    x['inIpInfo'] = u;
+    x['outIpInfo'] = n;
+    g = x;
+  }
+})()['catch'](n => {
+  console['log'](n);
+  console['log'](c['toStr'](n));
+  e = '获取信息失败';
+  f = '' + (c['lodash_get'](n, 'message') || n);
+})['finally'](() => {
+  if (c['isSurge']()) {
+    const w = '代理链路检测';
+    if (g) {
+      const {
+        policy,
+        nodeInfo,
+        server,
+        type,
+        inIpInfo,
+        outIpInfo
+      } = g;
+      const y = c['lodash_get'](nodeInfo, 'type')['toUpperCase']();
+      const z = c['lodash_get'](inIpInfo, 'query');
+      const A = c['lodash_get'](inIpInfo, 'countryCode');
+      const B = c['lodash_get'](outIpInfo, 'query');
+      const C = c['lodash_get'](outIpInfo, 'countryCode');
+      const D = (c['lodash_get'](inIpInfo, 'country') + '\x20' + c['lodash_get'](inIpInfo, 'regionName') + '\x20' + c['lodash_get'](inIpInfo, 'city'))['replace'](/(\中\国\ |\中\华\人\民\共\和\国\ |\中\華\人\民\共\和\國\ )/g, '');
+      const E = (c['lodash_get'](outIpInfo, 'country') + '\x20' + c['lodash_get'](outIpInfo, 'regionName') + '\x20' + c['lodash_get'](outIpInfo, 'city'))['replace'](/(\中\国\ |\中\华\人\民\共\和\国\ |\中\華\人\民\共\和\國\ )/g, '');
+      if (C == A && C == 'CN') {
+        f = '·\x20' + y + '\x20➟\x20' + '国内代理' + '\x20➟\x20' + policy + '\x0a·\x20' + '您' + '\x20➟\x20' + E + '\x0a·\x20' + '国内IP：' + B;
+      } else if (C == A && C != 'CN') {
+        f = '·\x20' + y + '\x20➟\x20' + '直连代理' + '\x20➟\x20' + policy + '\x0a·\x20' + '您' + '\x20➟\x20' + E + '\x0a·\x20' + '出口IP：' + B;
+      } else if (C != A && A == 'CN') {
+        var p = /IEPL/gi;
+        var s = /IPLC/gi;
+        var v = /\专\线/gi;
+        if ($environment['params']['search'](p) != -0x1) {
+          f = '·\x20' + y + '\x20➟\x20' + 'IEPL专线' + '\x20➟\x20' + policy + '\x0a·\x20' + D + '\x20➟\x20' + E + '\x0a·\x20' + z + '\x20➟\x20' + B;
+        } else if ($environment['params']['search'](s) != -0x1) {
+          f = '·\x20' + y + '\x20➟\x20' + 'IPLC专线' + '\x20➟\x20' + policy + '\x0a·\x20' + D + '\x20➟\x20' + E + '\x0a·\x20' + z + '\x20➟\x20' + B;
+        } else if ($environment['params']['search'](v) != -0x1) {
+          f = '·\x20' + y + '\x20➟\x20' + '内网专线' + '\x20➟\x20' + policy + '\x0a·\x20' + D + '\x20➟\x20' + E + '\x0a·\x20' + z + '\x20➟\x20' + B;
+        } else {
+          f = '·\x20' + y + '\x20➟\x20' + '中转代理' + '\x20➟\x20' + policy + '\x0a·\x20' + D + '\x20➟\x20' + E + '\x0a·\x20' + z + '\x20➟\x20' + B;
+        }
+      } else if (C != A && C == 'CN') {
+        f = '·\x20' + y + '\x20➟\x20' + '回国代理' + '\x20➟\x20' + policy + '\x0a·\x20' + E + '\x20➟\x20' + D + '\x0a·\x20' + B + '\x20➟\x20' + z;
+      } else {
+        f = '⟦\x20没匹配到节点类型\x20⟧';
+      }
+    } else {
+      f = f;
+    }
+    const x = {
+      ...d
+    };
+    x['title'] = w;
+    x['content'] = f;
+    c['done'](x);
+  } else if (c['isQuanX']()) {
+    const F = '代理链路检测';
+    let G;
+    if (g) {
+      const {
+        policy,
+        nodeInfo,
+        server,
+        type,
+        inIpInfo,
+        outIpInfo
+      } = g;
+      const I = c['lodash_get'](nodeInfo, 'type')['toUpperCase']();
+      const J = c['lodash_get'](inIpInfo, 'query');
+      const K = c['lodash_get'](inIpInfo, 'countryCode');
+      const L = c['lodash_get'](outIpInfo, 'query');
+      const M = c['lodash_get'](outIpInfo, 'countryCode');
+      const N = (c['lodash_get'](inIpInfo, 'country') + '\x20' + c['lodash_get'](inIpInfo, 'regionName') + '\x20' + c['lodash_get'](inIpInfo, 'city'))['replace'](/(\中\国\ |\中\华\人\民\共\和\国\ |\中\華\人\民\共\和\國\ )/g, '');
+      const O = (c['lodash_get'](outIpInfo, 'country') + '\x20' + c['lodash_get'](outIpInfo, 'regionName') + '\x20' + c['lodash_get'](outIpInfo, 'city'))['replace'](/(\中\国\ |\中\华\人\民\共\和\国\ |\中\華\人\民\共\和\國\ )/g, '');
+      const P = 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAJAAAACQCAMAAADQmBKKAAAABGdBTUEAALGPC/xhBQAAAAFzUkdCAK7OHOkAAAMAUExURQAAAAOo8wSw9g2x/wGf9QGh8wWe8jv6/wO/+AG49Ri1/wCn8wCk8gC39ACp8wG+9gGu9AW09gOy+Aeu/wC49Aa59wC89QCg8QCz9ACg8QCc8QCj8gC/9gCT8gCW8QGx9ACq8gCv8wG09ACf8gGu8wCb8QCQ7wCa8ACo8gCi8gCR8ACT7wCX8ACV8QCj8QCm8gC/9QCQ7wGS8gCv8wCw8wCo8wCw9ACW8AGj8ga7/QHD9wCO8ACP7wDC9gCu8wCV8ACY8ACd8QCT8AC+9wCs8wCm8gCO7wCN7wCn8wCU8AC79QCP7wCi8gGW8QWV9QCQ8QCR8ACS8QCY8ACR7wCz9ACY8ACU8ACQ7wHD9gCM7wGl8wCQ7wO99gCn8wC19AGs9ACg8QCj8gCT8ADC9wGw8wGi8gDE9gW69gCU8ACc8QC09ACM7gCU8AHD9gLD+ACz9AC18wLD9gGv8wCM7wCx8wCy8wCS7wCY8AHD9gGa8QCi8QCZ8QDE9QHF9wG09AOo9gHC9QC29ACt8gDB9QGy9AGw8wCL8ACk8QHA9QCf8QHE9gHB9gCZ8ACz9AGz9AC09AG29AG29ACf8gG19AGk8wDF+ACY8ACT7wCX8ACS7wCR7wCW8ACi8QCw8wCh8QCy8wCU7wCZ8ACj8QCV7wCQ7wCm8gC39AC29ACz8wCk8QCo8gCp8gC+9QCa8ACx8wC19ADA9QCn8gCX7wCW7wCl8gCg8QCu8wCb8AC59ACc8AC99QCf8QC69ACP7wG/9QCx8wCq8gG09ACk8gCt8wGz9AG89QCl8QC08wG49ACe8QGv8wCr8gCV8ACv8wGy9ACM7gCN7gCO7wDC9QCU8ACd8QG79QHB9QC99ACs8gG69QCd8AC79ACO7gGn8gGs8wCN7wC49AGg8QHD9gCe8AGj8gCm8QCP7gC18wCL7gGV8ACQ7gCt8gCT8AC/9QC+9AGr8wCu8gDB9QHC9gHB9gCb8QGc8QC28wCf8AGi8gCY8AGq8wGa8QCc8QCg8AC69QC/9hQYSKAAAACWdFJOUwAWHAgfIxMBI3UE7GTSV3ViFiMMxRjSde/SdLrEJ1JuuPBcxVrFmdPy6WD07EPyrNL6Lrb1rsHYURFlWM23r5L304tM7vba8cGkxb6lMxs5Pzz7dLLieYL7+lbEN22oP/OW38icSZovrsuQ69DocYG0V8vh+8/9tqVaqIWph2sq7eTn9dbZaF/y6Xuqarz20vnWsv7DTn/Qte4AAArzSURBVHja7VppWJTXFR4RISE2BUlaW4NK0rggmqpJjUYj1US0VqMmbtXGqnGJS8zaJM2eLmnT/ekPdhyWYVhmHgZwYNgVBQRF2RURBRXFLcqixmiep+fcb5bvzAJzZy76h3PPvfd7+c575uWd/QOFYiAGYiAGYiD4Y8vXmz/ePONR18g+cz/5+INP5g4WJ2ftxjO1ZyBXbfbjJ3vP2MnIZ3a+4SNIzxurztTWQsLcuZaXPHgW0Iz8WdOF6JnRBb26jJI+f4DTn1ldtRb+YyI8emAV9uus7cTOnV0bvfncNeox8r8WIOjvXZ1djZ2NjbWNXZ2wd77FQ/b/vLNRzv+j+3ea/yqU0d3d2ahrhOhunMXDfqu7sZvwZ7gtaK5O161r1Okau3Xd7OivPPfZZmAS/gfuP6R1uqs6FtLWrfPgYM+CesLf6LagHxbpinSYV3Hrvnq1iOd59hjUE/7PBQi6ahxF0ByDSxDUE74IQRoN5jdFmiJ2yClIQ/kCBGk0GmgmBezfaLgEQT3hCxCUd0yTh1OjOcYyj0+QhvJFOMS6HcuT4lgen0NQT/g/cl9QM7Rh8xjb8pq5BBm5Zr4IQRClzaWQeaXNuPMI+hXUE777gh4sLZXalUptm0u5BOGvIOcLcQhbQTYYJ5+gUsoX4FBDQUNBc0NDM0zYmwsa+AQVUL4Ah6BfAesKgyWXIKTI+QIcKmgqaGqCnrAVFBjggEfQIxLRwhcgqMlQYDA0NRkMsBcYmgxNXIKgnvAFCIJuBowmNiC4BElMC/8HAgS1QjS1thpaD7YaDK1NfIKgnvAFCDpojNZWmND4IJ+gVsoXICgp6aA0DsIRRBKXIMaS8UU4lESDzyGUIw8hDiXdxFZqdZIa1pt8DqlvUr4AQeqbajVO1MKOP3We/NkXEtfCFyFIfUEtTbVxf9PJqyA+u/5j5pr4AgRdSFenX1Cnqy9g4nG6evjjTl0z+a+pXsYXIag8vRy6YqbDcTrDr/Rpkv+2/8nqzXwBgtL3pZdDpqeXs6Vcwn2ZNPcLWm/i/9ttQaPKy/fBwCUZhvEQlt5MevRV23oJP+L+d3vsk7zPNDGNx45N8h1ur57NV90WND35QHIyzAO7YUppxvZNGvZPR/UARrl/fehNaHVgd/Ju2GCFIcN2TPJ58F+O65Pf9XNf0NrdEEcO7GYbG3JsbdKW9470Vr9NxDXGXdCymDUvPlKMhwRTk4YNtz5P8J+EXBr23lYMnU1xRLZKR8SkYb+wOW9Z3/NTiInHA6FbDGscE2O6JQsOlJvk/enT1udN+DV/YVfOPaYWQ+cYYxRLU4afpybZnMf553UKkeEbyHpXGad8xRn4M7lJo562Ph/z7q7BCrHhMbUKWldWXa+MqbwOt1BZRbG1SfT821sU4sM3ENvjrKq6XlVVWXmd4BesTJKdDxzlreiP8JgKN5JdmQ0p7dkUP+9HTDKff8VD0V/hG5idfRlu6Lo0cZNja5PY+S8fVvRjeEzN3n95/+Xsy/thgUO2yLCVSXD+temK/g3fQLhtY8JimiZsZdLb6xT9Hh6jQcLx4/tNA1OOn/dT3OvwfeH4qVMgASZLXGSYmHRvwmP0qUMwQMYhzOPHD1F8X0w6dA0GC5CAR3J8X0w6tJeJ2HttLxxdY6sMPzPo3ps0Dm8cw7QS/NDD98EkuN207/ampbEVBsX3xaTv0jD2mifB98gkb2JSmhSpTElqWhrF98KkYfOf8SMmpaWmQhoXWAnud5O8f/ui1a14jE5NbU+1RHsqxU/1q0lD5qdmZGSkZhCTho7LwEAdeE6aFtyPJoE9LRkZLK1Mymhpx59ntJjOE9xfJg2b356haslob8GpIo/XoeNULe2QsvNy/NBv+skeVXu7SqVqZ0NFTPIcAT+i5wkWb9KQ+aoyFUaZNDGfoibZnJdjwSaBPaqyPdLYU6aCWYbYyiSb8wSLNGnIfGiZsmdPShluMFJMmJo0yea8HIszadMk6FmCnUswS1JSLJjciucIm/MErxfzP1+bXiwpiU+BjrDiKIkn+CsFMcnmvBz/WoQer/Hx8dgSo4QNOR7/LK32HEHPW9UPFSBoffy5+PjoeFjPRZ+LxrYy/Acvm/qhk3qpH+/+N/zBk6IhzrGMjoct3oKt7TGZ5KgesPvvI+ui5fFtdKwF2LHHZJLdesTr3Rb0VWwsNI39NhYT25uwfXtMJtnWS/gJtwX9ONZ+OLTHaNLv7NN+IkTQ99hKr4/VsxVxb/aYTJLXm/kCBOn1bXqMWP33bdJxm74Pe0wmmestfAGC2vT5bfq2W9g2X98Gqf/bs85RwSRWL+cLEHQrvy3/Vn5+2y1MPHbKHrNJ+ZQvQFD+WTYw88/iMoSD/QSS5HwRgioqzlbks6zAYz5BUE/4AgRBu4qKE2dhOwEDAJegsxWUL0BQPfQ5UV8BW/0JdsglCOoJ/5duC/opdISRC+NEPUseQU/W11O+AEHYqj43F7dcFlyCJKKFL0DQjdy7ubk3bjAtd3Nv5N7gEgT1hC9AUE7ujZy7ObjiyM3J4XMoh/IFCOrJgehhyY56uARBPeGPFeBQjrYnRwurNqdH2wMrlyCtlvIFCNJq72i1qAQ3DE5BlC9A0J04rTYuThuH7WDX3uEURPnuCfJfHLBodlwctpOC7RMHOfVJ3dvL87NFY2U8tk/z9HLpy5nPyDFPLg+Ji7sNCRN2WDPNeFnw2Pdnf+jwXX/QPxa8Hiyvp/yQ5a9v/WgTly6vsZnQAiLOmHH28LI59v8uNzHEfj3FwSM5BL0P3EyW0pLpAAfZI08PdlhP8DLnrz54h4SHh2eG3w7PZEt45m0HeIFdgxzXU/yh8w4tD89CRni4tMK0jz+yR57iuJ7ipc4LWpAVFZ4VlcUmZrgDvMSuv8sd1hMczPG1emJUVFQWJMwEOEjIso+n2X9Qr3BUT/EcnqfZjoQoHFJahhUOcvAcDXFQT3DIYh5BIw8n4EjAeTHhooSs8TRHLyVz7NdTPJvvouIOpVKZoDysvAjzsFJ5+KId7PCFxGuC3XqCJ3BeclyirANyHQwl25W2eI1j9gp79RSv4H3z2FoXpgxTKsPq6sIg6jApVi7q5aLSBtt6ijdwX7nynBAWdiWMsWEPM+4yPKbXx6BtPcUj+d9fV1yJiGD0iCsRMKENwcG9f6FeaF1P8VZX3vB3REAgXYqwCIKDemcHTLaqJ/wJnq58BHnp95HANU1cZXhhX+yVtJ7yX3bt89nsiEhoIk1YIy5Z8OSAPi+WTpPXU/5MFy+g+2+INMelSBIvO2VwpH3+5CmufoSdmJgYmQitcIu8hGnETv2Ksy31lL/S9Q/VY84nJiZegsE2mBLu+w5jd9o8Uz3lz3TjLx7+8wqxRWFi4nlM2Bl28jG59LyxnvBdv8PYA2FyYeH5QmnCgqPw/Bpn/8VtjlRP+SsUbsXKk4UwThYW1sCEHbZQp19EBs/Eespf4+Y/7PmsOVljGTWoKMh5dkBoYQ3lh3oq3AzP0JrqGkg2TsJcwMMOAg7hP+f+n6dGVp+urj5dUw0LjJp5fP9hu4CxzPwxCgExBxodrT6N6+mjvM8R/3lMiJE/U8g/xPosPApKMCG4LQ8IRZrE3+6pEBJe72DPDuzpwovsxNXS79JxdPVShaAI2N5xugPTpYdAEGhB8urnFMJi0fYOjDGuvYb8ZTWSRepRKBYv7OgIdbnjknc6Oua9pBAbi5e48QzxnrLURzEQAzEQAzEQLsb/AbUd7RzfbKxMAAAAAElFTkSuQmCC';
+      if (M == K && M == 'CN') {
+        G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20防火墙\x20⟧\x20</b><br>-------------------------</font><br><br><br><b>' + N + '</b><br><small><small>' + J + '</small></small><br><br><br><font\x20color=#f00>-------------------------<br><b>⟦\x20防火墙\x20⟧\x20</b><br>-------------------------</font><br><br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+      } else if (M == K && M != 'CN') {
+        G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>您</b><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20<font\x20style=\x22text-decoration:line-through;\x22>防火墙</font>\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><br><b>' + O + '</b><br><small><small>' + L + '</small></small></br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+      } else if (M != K && K == 'CN') {
+        var p = /IEPL/gi;
+        var s = /IPLC/gi;
+        var v = /\专\线/gi;
+        if ($environment['params']['search'](p) != -0x1) {
+          G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + N + '</b><br><small><small>' + J + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><font\x20color=#00b400>-------------------------<br><b>⟦\x20IEPL专线\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><br><b>' + O + '</b><br><small><small>' + L + '</small></small></br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+        } else if ($environment['params']['search'](s) != -0x1) {
+          G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + N + '</b><br><small><small>' + J + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><font\x20color=#00b400>-------------------------<br><b>⟦\x20IPLC专线\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><br><b>' + O + '</b><br><small><small>' + L + '</small></small></br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+        } else if ($environment['params']['search'](v) != -0x1) {
+          G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + N + '</b><br><small><small>' + J + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><font\x20color=#00b400>-------------------------<br><b>⟦\x20内网专线\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><br><b>' + O + '</b><br><small><small>' + L + '</small></small></br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+        } else {
+          G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + N + '</b><br><small><small>' + J + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20<font\x20style=\x22text-decoration:line-through;\x22>防火墙</font>\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><br><b>' + O + '</b><br><small><small>' + L + '</small></small></br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+        }
+      } else if (M != K && M == 'CN') {
+        G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + O + '</b><br><small><small>' + L + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20<font\x20style=\x22text-decoration:line-through;\x22>防火墙</font>\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + P + '\x22><br><br><b>' + N + '</b><br><small><small>' + J + '</small></small></br></br>---------------------------------------</br></br><font\x20color=#6959CD><small><b>' + I + '</b></font>\x20➟\x20' + $environment['params'] + '</small></p>';
+      } else {
+        G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20没匹配到节点类型\x20⟧\x20</b><br>-------------------------</font></p>';
+      }
+    } else {
+      G = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20' + f + '\x20⟧\x20</b><br>-------------------------</font></p>';
+    }
+    const H = {
+      ...d
+    };
+    H['title'] = F;
+    H['htmlMessage'] = G;
+    c['done'](H);
+  } else if (c['isLoon']()) {
+    const Q = '代理链路检测';
+    let R;
+    if (g) {
+      const {
+        policy,
+        nodeInfo,
+        server,
+        type,
+        inIpInfo,
+        outIpInfo
+      } = g;
+      const T = c['lodash_get'](nodeInfo, 'type')['toUpperCase']();
+      const U = c['lodash_get'](inIpInfo, 'query');
+      const V = c['lodash_get'](inIpInfo, 'countryCode');
+      const W = c['lodash_get'](outIpInfo, 'query');
+      const X = c['lodash_get'](outIpInfo, 'countryCode');
+      const Y = (c['lodash_get'](inIpInfo, 'country') + '\x20' + c['lodash_get'](inIpInfo, 'regionName') + '\x20' + c['lodash_get'](inIpInfo, 'city'))['replace'](/(\中\国\ |\中\华\人\民\共\和\国\ |\中\華\人\民\共\和\國\ )/g, '');
+      const Z = (c['lodash_get'](outIpInfo, 'country') + '\x20' + c['lodash_get'](outIpInfo, 'regionName') + '\x20' + c['lodash_get'](outIpInfo, 'city'))['replace'](/(\中\国\ |\中\华\人\民\共\和\国\ |\中\華\人\民\共\和\國\ )/g, '');
+      const a0 = 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAJAAAACQCAMAAADQmBKKAAAABGdBTUEAALGPC/xhBQAAAAFzUkdCAK7OHOkAAAMAUExURQAAAAOo8wSw9g2x/wGf9QGh8wWe8jv6/wO/+AG49Ri1/wCn8wCk8gC39ACp8wG+9gGu9AW09gOy+Aeu/wC49Aa59wC89QCg8QCz9ACg8QCc8QCj8gC/9gCT8gCW8QGx9ACq8gCv8wG09ACf8gGu8wCb8QCQ7wCa8ACo8gCi8gCR8ACT7wCX8ACV8QCj8QCm8gC/9QCQ7wGS8gCv8wCw8wCo8wCw9ACW8AGj8ga7/QHD9wCO8ACP7wDC9gCu8wCV8ACY8ACd8QCT8AC+9wCs8wCm8gCO7wCN7wCn8wCU8AC79QCP7wCi8gGW8QWV9QCQ8QCR8ACS8QCY8ACR7wCz9ACY8ACU8ACQ7wHD9gCM7wGl8wCQ7wO99gCn8wC19AGs9ACg8QCj8gCT8ADC9wGw8wGi8gDE9gW69gCU8ACc8QC09ACM7gCU8AHD9gLD+ACz9AC18wLD9gGv8wCM7wCx8wCy8wCS7wCY8AHD9gGa8QCi8QCZ8QDE9QHF9wG09AOo9gHC9QC29ACt8gDB9QGy9AGw8wCL8ACk8QHA9QCf8QHE9gHB9gCZ8ACz9AGz9AC09AG29AG29ACf8gG19AGk8wDF+ACY8ACT7wCX8ACS7wCR7wCW8ACi8QCw8wCh8QCy8wCU7wCZ8ACj8QCV7wCQ7wCm8gC39AC29ACz8wCk8QCo8gCp8gC+9QCa8ACx8wC19ADA9QCn8gCX7wCW7wCl8gCg8QCu8wCb8AC59ACc8AC99QCf8QC69ACP7wG/9QCx8wCq8gG09ACk8gCt8wGz9AG89QCl8QC08wG49ACe8QGv8wCr8gCV8ACv8wGy9ACM7gCN7gCO7wDC9QCU8ACd8QG79QHB9QC99ACs8gG69QCd8AC79ACO7gGn8gGs8wCN7wC49AGg8QHD9gCe8AGj8gCm8QCP7gC18wCL7gGV8ACQ7gCt8gCT8AC/9QC+9AGr8wCu8gDB9QHC9gHB9gCb8QGc8QC28wCf8AGi8gCY8AGq8wGa8QCc8QCg8AC69QC/9hQYSKAAAACWdFJOUwAWHAgfIxMBI3UE7GTSV3ViFiMMxRjSde/SdLrEJ1JuuPBcxVrFmdPy6WD07EPyrNL6Lrb1rsHYURFlWM23r5L304tM7vba8cGkxb6lMxs5Pzz7dLLieYL7+lbEN22oP/OW38icSZovrsuQ69DocYG0V8vh+8/9tqVaqIWph2sq7eTn9dbZaF/y6Xuqarz20vnWsv7DTn/Qte4AAArzSURBVHja7VppWJTXFR4RISE2BUlaW4NK0rggmqpJjUYj1US0VqMmbtXGqnGJS8zaJM2eLmnT/ekPdhyWYVhmHgZwYNgVBQRF2RURBRXFLcqixmiep+fcb5bvzAJzZy76h3PPvfd7+c575uWd/QOFYiAGYiAGYiD4Y8vXmz/ePONR18g+cz/5+INP5g4WJ2ftxjO1ZyBXbfbjJ3vP2MnIZ3a+4SNIzxurztTWQsLcuZaXPHgW0Iz8WdOF6JnRBb26jJI+f4DTn1ldtRb+YyI8emAV9uus7cTOnV0bvfncNeox8r8WIOjvXZ1djZ2NjbWNXZ2wd77FQ/b/vLNRzv+j+3ea/yqU0d3d2ahrhOhunMXDfqu7sZvwZ7gtaK5O161r1Okau3Xd7OivPPfZZmAS/gfuP6R1uqs6FtLWrfPgYM+CesLf6LagHxbpinSYV3Hrvnq1iOd59hjUE/7PBQi6ahxF0ByDSxDUE74IQRoN5jdFmiJ2yClIQ/kCBGk0GmgmBezfaLgEQT3hCxCUd0yTh1OjOcYyj0+QhvJFOMS6HcuT4lgen0NQT/g/cl9QM7Rh8xjb8pq5BBm5Zr4IQRClzaWQeaXNuPMI+hXUE777gh4sLZXalUptm0u5BOGvIOcLcQhbQTYYJ5+gUsoX4FBDQUNBc0NDM0zYmwsa+AQVUL4Ah6BfAesKgyWXIKTI+QIcKmgqaGqCnrAVFBjggEfQIxLRwhcgqMlQYDA0NRkMsBcYmgxNXIKgnvAFCIJuBowmNiC4BElMC/8HAgS1QjS1thpaD7YaDK1NfIKgnvAFCDpojNZWmND4IJ+gVsoXICgp6aA0DsIRRBKXIMaS8UU4lESDzyGUIw8hDiXdxFZqdZIa1pt8DqlvUr4AQeqbajVO1MKOP3We/NkXEtfCFyFIfUEtTbVxf9PJqyA+u/5j5pr4AgRdSFenX1Cnqy9g4nG6evjjTl0z+a+pXsYXIag8vRy6YqbDcTrDr/Rpkv+2/8nqzXwBgtL3pZdDpqeXs6Vcwn2ZNPcLWm/i/9ttQaPKy/fBwCUZhvEQlt5MevRV23oJP+L+d3vsk7zPNDGNx45N8h1ur57NV90WND35QHIyzAO7YUppxvZNGvZPR/UARrl/fehNaHVgd/Ju2GCFIcN2TPJ58F+O65Pf9XNf0NrdEEcO7GYbG3JsbdKW9470Vr9NxDXGXdCymDUvPlKMhwRTk4YNtz5P8J+EXBr23lYMnU1xRLZKR8SkYb+wOW9Z3/NTiInHA6FbDGscE2O6JQsOlJvk/enT1udN+DV/YVfOPaYWQ+cYYxRLU4afpybZnMf553UKkeEbyHpXGad8xRn4M7lJo562Ph/z7q7BCrHhMbUKWldWXa+MqbwOt1BZRbG1SfT821sU4sM3ENvjrKq6XlVVWXmd4BesTJKdDxzlreiP8JgKN5JdmQ0p7dkUP+9HTDKff8VD0V/hG5idfRlu6Lo0cZNja5PY+S8fVvRjeEzN3n95/+Xsy/thgUO2yLCVSXD+temK/g3fQLhtY8JimiZsZdLb6xT9Hh6jQcLx4/tNA1OOn/dT3OvwfeH4qVMgASZLXGSYmHRvwmP0qUMwQMYhzOPHD1F8X0w6dA0GC5CAR3J8X0w6tJeJ2HttLxxdY6sMPzPo3ps0Dm8cw7QS/NDD98EkuN207/ampbEVBsX3xaTv0jD2mifB98gkb2JSmhSpTElqWhrF98KkYfOf8SMmpaWmQhoXWAnud5O8f/ui1a14jE5NbU+1RHsqxU/1q0lD5qdmZGSkZhCTho7LwEAdeE6aFtyPJoE9LRkZLK1Mymhpx59ntJjOE9xfJg2b356haslob8GpIo/XoeNULe2QsvNy/NBv+skeVXu7SqVqZ0NFTPIcAT+i5wkWb9KQ+aoyFUaZNDGfoibZnJdjwSaBPaqyPdLYU6aCWYbYyiSb8wSLNGnIfGiZsmdPShluMFJMmJo0yea8HIszadMk6FmCnUswS1JSLJjciucIm/MErxfzP1+bXiwpiU+BjrDiKIkn+CsFMcnmvBz/WoQer/Hx8dgSo4QNOR7/LK32HEHPW9UPFSBoffy5+PjoeFjPRZ+LxrYy/Acvm/qhk3qpH+/+N/zBk6IhzrGMjoct3oKt7TGZ5KgesPvvI+ui5fFtdKwF2LHHZJLdesTr3Rb0VWwsNI39NhYT25uwfXtMJtnWS/gJtwX9ONZ+OLTHaNLv7NN+IkTQ99hKr4/VsxVxb/aYTJLXm/kCBOn1bXqMWP33bdJxm74Pe0wmmestfAGC2vT5bfq2W9g2X98Gqf/bs85RwSRWL+cLEHQrvy3/Vn5+2y1MPHbKHrNJ+ZQvQFD+WTYw88/iMoSD/QSS5HwRgioqzlbks6zAYz5BUE/4AgRBu4qKE2dhOwEDAJegsxWUL0BQPfQ5UV8BW/0JdsglCOoJ/5duC/opdISRC+NEPUseQU/W11O+AEHYqj43F7dcFlyCJKKFL0DQjdy7ubk3bjAtd3Nv5N7gEgT1hC9AUE7ujZy7ObjiyM3J4XMoh/IFCOrJgehhyY56uARBPeGPFeBQjrYnRwurNqdH2wMrlyCtlvIFCNJq72i1qAQ3DE5BlC9A0J04rTYuThuH7WDX3uEURPnuCfJfHLBodlwctpOC7RMHOfVJ3dvL87NFY2U8tk/z9HLpy5nPyDFPLg+Ji7sNCRN2WDPNeFnw2Pdnf+jwXX/QPxa8Hiyvp/yQ5a9v/WgTly6vsZnQAiLOmHH28LI59v8uNzHEfj3FwSM5BL0P3EyW0pLpAAfZI08PdlhP8DLnrz54h4SHh2eG3w7PZEt45m0HeIFdgxzXU/yh8w4tD89CRni4tMK0jz+yR57iuJ7ipc4LWpAVFZ4VlcUmZrgDvMSuv8sd1hMczPG1emJUVFQWJMwEOEjIso+n2X9Qr3BUT/EcnqfZjoQoHFJahhUOcvAcDXFQT3DIYh5BIw8n4EjAeTHhooSs8TRHLyVz7NdTPJvvouIOpVKZoDysvAjzsFJ5+KId7PCFxGuC3XqCJ3BeclyirANyHQwl25W2eI1j9gp79RSv4H3z2FoXpgxTKsPq6sIg6jApVi7q5aLSBtt6ijdwX7nynBAWdiWMsWEPM+4yPKbXx6BtPcUj+d9fV1yJiGD0iCsRMKENwcG9f6FeaF1P8VZX3vB3REAgXYqwCIKDemcHTLaqJ/wJnq58BHnp95HANU1cZXhhX+yVtJ7yX3bt89nsiEhoIk1YIy5Z8OSAPi+WTpPXU/5MFy+g+2+INMelSBIvO2VwpH3+5CmufoSdmJgYmQitcIu8hGnETv2Ksy31lL/S9Q/VY84nJiZegsE2mBLu+w5jd9o8Uz3lz3TjLx7+8wqxRWFi4nlM2Bl28jG59LyxnvBdv8PYA2FyYeH5QmnCgqPw/Bpn/8VtjlRP+SsUbsXKk4UwThYW1sCEHbZQp19EBs/Eespf4+Y/7PmsOVljGTWoKMh5dkBoYQ3lh3oq3AzP0JrqGkg2TsJcwMMOAg7hP+f+n6dGVp+urj5dUw0LjJp5fP9hu4CxzPwxCgExBxodrT6N6+mjvM8R/3lMiJE/U8g/xPosPApKMCG4LQ8IRZrE3+6pEBJe72DPDuzpwovsxNXS79JxdPVShaAI2N5xugPTpYdAEGhB8urnFMJi0fYOjDGuvYb8ZTWSRepRKBYv7OgIdbnjknc6Oua9pBAbi5e48QzxnrLURzEQAzEQAzEQLsb/AbUd7RzfbKxMAAAAAElFTkSuQmCC';
+      if (X == V && X == 'CN') {
+        R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20防火墙\x20⟧\x20</b><br>-------------------------</font><br><br><br><b>' + Y + '</b><br><small><small>' + U + '</small></small><br><br><br><font\x20color=#f00>-------------------------<br><b>⟦\x20防火墙\x20⟧\x20</b><br>-------------------------</font><br><br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+      } else if (X == V && X != 'CN') {
+        R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>您</b><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20<font\x20style=\x22text-decoration:line-through;\x22>防火墙</font>\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><br><b>' + Z + '</b><br><small><small>' + W + '</small></small></br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+      } else if (X != V && V == 'CN') {
+        var p = /IEPL/gi;
+        var s = /IPLC/gi;
+        var v = /\专\线/gi;
+        if ($environment['params']['node']['search'](p) != -0x1) {
+          R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + Y + '</b><br><small><small>' + U + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><font\x20color=#00b400>-------------------------<br><b>⟦\x20IEPL专线\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><br><b>' + Z + '</b><br><small><small>' + W + '</small></small></br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+        } else if ($environment['params']['node']['search'](s) != -0x1) {
+          R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + Y + '</b><br><small><small>' + U + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><font\x20color=#00b400>-------------------------<br><b>⟦\x20IPLC专线\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><br><b>' + Z + '</b><br><small><small>' + W + '</small></small></br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+        } else if ($environment['params']['node']['search'](v) != -0x1) {
+          R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + Y + '</b><br><small><small>' + U + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><font\x20color=#00b400>-------------------------<br><b>⟦\x20内网专线\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><br><b>' + Z + '</b><br><small><small>' + W + '</small></small></br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+        } else {
+          R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + Y + '</b><br><small><small>' + U + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20<font\x20style=\x22text-decoration:line-through;\x22>防火墙</font>\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><br><b>' + Z + '</b><br><small><small>' + W + '</small></small></br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+        }
+      } else if (X != V && X == 'CN') {
+        R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><b>' + Z + '</b><br><small><small>' + W + '</small></small><br><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20<font\x20style=\x22text-decoration:line-through;\x22>防火墙</font>\x20⟧\x20</b><br>-------------------------</font><br><img\x20style=\x22height:auto;width:3%\x22\x20src=\x22' + a0 + '\x22><br><br><b>' + Y + '</b><br><small><small>' + U + '</small></small></br></br>-----------------------------------</br></br><font\x20color=#6959CD><small><b>' + T + '</b></font>\x20➟\x20' + $environment['params']['node'] + '</small></p>';
+      } else {
+        R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20没匹配到节点类型\x20⟧\x20</b><br>-------------------------</font></p>';
+      }
+    } else {
+      R = '<p\x20style=\x22text-align:\x20center;\x20font-family:\x20-apple-system;\x20font-size:\x20large;\x20font-weight:\x20thin\x22><br><font\x20color=#f00>-------------------------<br><b>⟦\x20' + f + '\x20⟧\x20</b><br>-------------------------</font></p>';
+    }
+    const S = {
+      ...d
+    };
+    S['title'] = Q;
+    S['htmlMessage'] = R;
+    c['done'](S);
+  } else {
+    const a1 = {
+      ...d
+    };
+    a1['title'] = e;
+    a1['content'] = f;
+    c['done'](a1);
+  }
+});
+async function h() {
+  if (c['isSurge']()) {
+    let n = c['lodash_get'](d, 'policy');
+    let o;
+    if (n) {
+      const q = await j(n);
+      n = c['lodash_get'](q, 'policy');
+      o = c['lodash_get'](q, 'path');
+    }
+    if (!n) {
+      const r = await j(await k());
+      n = c['lodash_get'](r, 'policy');
+      o = c['lodash_get'](r, 'path');
+    }
+    const p = {};
+    p['policy'] = n;
+    p['path'] = o;
+    return p;
+  } else if (c['isQuanX']()) {
+    const s = {};
+    s['policy'] = $environment['params'];
+    return s;
+  } else if (c['isLoon']()) {
+    const t = {};
+    t['policy'] = $environment['params']['node'];
+    return t;
+  } else {
+    const u = {};
+    u['policy'] = '';
+    return u;
+  }
+}
+async function i(n) {
+  try {
+    let o;
+    let p;
+    if (!n && c['isQuanX']()) {
+      const w = {};
+      w['policy'] = $environment['params'];
+      o = w;
+    }
+    if (!n && c['isLoon']()) {
+      p = $environment['params']['node'];
+    }
+    const q = {};
+    q['User-Agent'] = 'Mozilla/5.0\x20(Macintosh;\x20Intel\x20Mac\x20OS\x20X\x2012_3_1)\x20AppleWebKit/537.36\x20(KHTML,\x20like\x20Gecko)\x20Chrome/100.0.4896.60\x20Safari/537.36';
+    const r = {};
+    r['node'] = p;
+    r['opts'] = o;
+    r['url'] = 'http://ip-api.com/json/' + (n || '') + '?lang=zh-CN';
+    r['headers'] = q;
+    const s = await c['http']['get'](r);
+    const t = c['lodash_get'](s, 'status');
+    c['log']('↓\x20res\x20statusCode');
+    c['log'](t);
+    let u = String(c['lodash_get'](s, 'body'));
+    try {
+      u = JSON['parse'](u);
+    } catch (x) {}
+    c['log']('↓\x20res\x20body');
+    c['log'](c['toStr'](u));
+    const v = c['lodash_get'](u, 'status');
+    if (v !== 'success') {
+      throw new Error('' + (c['lodash_get'](u, 'message') || '未知错误'));
+    }
+    return u;
+  } catch (y) {
+    c['log'](y);
+    throw new Error('' + (c['lodash_get'](y, 'message') || y));
+  }
+}
+async function j(n, o) {
+  if (!o) {
+    o = [n];
+  }
+  let {
+    policy
+  } = await m('/v1/policy_groups/select?group_name=' + encodeURIComponent(n));
+  if (policy) {
+    o['push'](policy);
+    const p = await j(policy, o);
+    policy = c['lodash_get'](p, 'policy');
+    o = c['lodash_get'](p, 'path');
+    const q = {};
+    q['policy'] = policy;
+    q['path'] = o;
+    return q;
+  } else {
+    const r = {};
+    r['policy'] = n;
+    r['path'] = o;
+    return r;
+  }
+}
+async function k() {
+  const n = await m('/v1/policies');
+  return c['lodash_get'](n, 'policy-groups.0') || c['lodash_get'](n, 'proxies.0');
+}
+
+function l(n) {
+  const o = n['toUpperCase']()['split']('')['map'](p => 0x1f1a5 + p['charCodeAt']());
+  return String['fromCodePoint'](...o);
+}
+
+function m(n = '', o = 'GET', p = null) {
+  return new Promise(q => {
+    $httpAPI(o, n, p, r => {
+      q(r);
+    });
+  });
+}
+
+//Env mini
+function Env(t, e) {
+  class s {
+    constructor(t) {
+      this.env = t
+    }
+    send(t, e = "GET") {
+      t = "string" == typeof t ? {
+        url: t
+      } : t;
+      let s = this.get;
+      return "POST" === e && (s = this.post), new Promise((e, i) => {
+        s.call(this, t, (t, s, r) => {
+          t ? i(t) : e(s)
+        })
+      })
+    }
+    get(t) {
+      return this.send.call(this.env, t)
+    }
+    post(t) {
+      return this.send.call(this.env, t, "POST")
+    }
+  }
+  return new class {
+    constructor(t, e) {
+      this.name = t, this.http = new s(this), this.data = null, this.dataFile = "box.dat", this.logs = [], this.isMute = !1, this.isNeedRewrite = !1, this.logSeparator = "\n", this.encoding = "utf-8", this.startTime = (new Date).getTime(), Object.assign(this, e), this.log("", `\ud83d\udd14${this.name}, \u5f00\u59cb!`)
+    }
+    isNode() {
+      return "undefined" != typeof module && !!module.exports
+    }
+    isQuanX() {
+      return "undefined" != typeof $task
+    }
+    isSurge() {
+      return "undefined" != typeof $httpClient && "undefined" == typeof $loon
+    }
+    isLoon() {
+      return "undefined" != typeof $loon
+    }
+    isShadowrocket() {
+      return "undefined" != typeof $rocket
+    }
+    isStash() {
+      return "undefined" != typeof $environment && $environment["stash-version"]
+    }
+    toObj(t, e = null) {
+      try {
+        return JSON.parse(t)
+      } catch {
+        return e
+      }
+    }
+    toStr(t, e = null) {
+      try {
+        return JSON.stringify(t)
+      } catch {
+        return e
+      }
+    }
+    getjson(t, e) {
+      let s = e;
+      const i = this.getdata(t);
+      if (i) try {
+        s = JSON.parse(this.getdata(t))
+      } catch {}
+      return s
+    }
+    setjson(t, e) {
+      try {
+        return this.setdata(JSON.stringify(t), e)
+      } catch {
+        return !1
+      }
+    }
+    getScript(t) {
+      return new Promise(e => {
+        this.get({
+          url: t
+        }, (t, s, i) => e(i))
+      })
+    }
+    runScript(t, e) {
+      return new Promise(s => {
+        let i = this.getdata("@chavy_boxjs_userCfgs.httpapi");
+        i = i ? i.replace(/\n/g, "").trim() : i;
+        let r = this.getdata("@chavy_boxjs_userCfgs.httpapi_timeout");
+        r = r ? 1 * r : 20, r = e && e.timeout ? e.timeout : r;
+        const [o, a] = i.split("@"), n = {
+          url: `http://${a}/v1/scripting/evaluate`,
+          body: {
+            script_text: t,
+            mock_type: "cron",
+            timeout: r
+          },
+          headers: {
+            "X-Key": o,
+            Accept: "*/*"
+          }
+        };
+        this.post(n, (t, e, i) => s(i))
+      }).catch(t => this.logErr(t))
+    }
+    loaddata() {
+      if (!this.isNode()) return {};
+      {
+        this.fs = this.fs ? this.fs : require("fs"), this.path = this.path ? this.path : require("path");
+        const t = this.path.resolve(this.dataFile),
+          e = this.path.resolve(process.cwd(), this.dataFile),
+          s = this.fs.existsSync(t),
+          i = !s && this.fs.existsSync(e);
+        if (!s && !i) return {};
+        {
+          const i = s ? t : e;
+          try {
+            return JSON.parse(this.fs.readFileSync(i))
+          } catch (t) {
+            return {}
+          }
+        }
+      }
+    }
+    writedata() {
+      if (this.isNode()) {
+        this.fs = this.fs ? this.fs : require("fs"), this.path = this.path ? this.path : require("path");
+        const t = this.path.resolve(this.dataFile),
+          e = this.path.resolve(process.cwd(), this.dataFile),
+          s = this.fs.existsSync(t),
+          i = !s && this.fs.existsSync(e),
+          r = JSON.stringify(this.data);
+        s ? this.fs.writeFileSync(t, r) : i ? this.fs.writeFileSync(e, r) : this.fs.writeFileSync(t, r)
+      }
+    }
+    lodash_get(t, e, s) {
+      const i = e.replace(/\[(\d+)\]/g, ".$1").split(".");
+      let r = t;
+      for (const t of i)
+        if (r = Object(r)[t], void 0 === r) return s;
+      return r
+    }
+    lodash_set(t, e, s) {
+      return Object(t) !== t ? t : (Array.isArray(e) || (e = e.toString().match(/[^.[\]]+/g) || []), e.slice(0, -1).reduce((t, s, i) => Object(t[s]) === t[s] ? t[s] : t[s] = Math.abs(e[i + 1]) >> 0 == +e[i + 1] ? [] : {}, t)[e[e.length - 1]] = s, t)
+    }
+    getdata(t) {
+      let e = this.getval(t);
+      if (/^@/.test(t)) {
+        const [, s, i] = /^@(.*?)\.(.*?)$/.exec(t), r = s ? this.getval(s) : "";
+        if (r) try {
+          const t = JSON.parse(r);
+          e = t ? this.lodash_get(t, i, "") : e
+        } catch (t) {
+          e = ""
+        }
+      }
+      return e
+    }
+    setdata(t, e) {
+      let s = !1;
+      if (/^@/.test(e)) {
+        const [, i, r] = /^@(.*?)\.(.*?)$/.exec(e), o = this.getval(i), a = i ? "null" === o ? null : o || "{}" : "{}";
+        try {
+          const e = JSON.parse(a);
+          this.lodash_set(e, r, t), s = this.setval(JSON.stringify(e), i)
+        } catch (e) {
+          const o = {};
+          this.lodash_set(o, r, t), s = this.setval(JSON.stringify(o), i)
+        }
+      } else s = this.setval(t, e);
+      return s
+    }
+    getval(t) {
+      return this.isSurge() || this.isLoon() ? $persistentStore.read(t) : this.isQuanX() ? $prefs.valueForKey(t) : this.isNode() ? (this.data = this.loaddata(), this.data[t]) : this.data && this.data[t] || null
+    }
+    setval(t, e) {
+      return this.isSurge() || this.isLoon() ? $persistentStore.write(t, e) : this.isQuanX() ? $prefs.setValueForKey(t, e) : this.isNode() ? (this.data = this.loaddata(), this.data[e] = t, this.writedata(), !0) : this.data && this.data[e] || null
+    }
+    initGotEnv(t) {
+      this.got = this.got ? this.got : require("got"), this.cktough = this.cktough ? this.cktough : require("tough-cookie"), this.ckjar = this.ckjar ? this.ckjar : new this.cktough.CookieJar, t && (t.headers = t.headers ? t.headers : {}, void 0 === t.headers.Cookie && void 0 === t.cookieJar && (t.cookieJar = this.ckjar))
+    }
+    get(t, e = (() => {})) {
+      if (t.headers && (delete t.headers["Content-Type"], delete t.headers["Content-Length"]), this.isSurge() || this.isLoon()) this.isSurge() && this.isNeedRewrite && (t.headers = t.headers || {}, Object.assign(t.headers, {
+        "X-Surge-Skip-Scripting": !1
+      })), $httpClient.get(t, (t, s, i) => {
+        !t && s && (s.body = i, s.statusCode = s.status ? s.status : s.statusCode, s.status = s.statusCode), e(t, s, i)
+      });
+      else if (this.isQuanX()) this.isNeedRewrite && (t.opts = t.opts || {}, Object.assign(t.opts, {
+        hints: !1
+      })), $task.fetch(t).then(t => {
+        const {
+          statusCode: s,
+          statusCode: i,
+          headers: r,
+          body: o
+        } = t;
+        e(null, {
+          status: s,
+          statusCode: i,
+          headers: r,
+          body: o
+        }, o)
+      }, t => e(t && t.error || "UndefinedError"));
+      else if (this.isNode()) {
+        let s = require("iconv-lite");
+        this.initGotEnv(t), this.got(t).on("redirect", (t, e) => {
+          try {
+            if (t.headers["set-cookie"]) {
+              const s = t.headers["set-cookie"].map(this.cktough.Cookie.parse).toString();
+              s && this.ckjar.setCookieSync(s, null), e.cookieJar = this.ckjar
+            }
+          } catch (t) {
+            this.logErr(t)
+          }
+        }).then(t => {
+          const {
+            statusCode: i,
+            statusCode: r,
+            headers: o,
+            rawBody: a
+          } = t, n = s.decode(a, this.encoding);
+          e(null, {
+            status: i,
+            statusCode: r,
+            headers: o,
+            rawBody: a,
+            body: n
+          }, n)
+        }, t => {
+          const {
+            message: i,
+            response: r
+          } = t;
+          e(i, r, r && s.decode(r.rawBody, this.encoding))
+        })
+      }
+    }
+    post(t, e = (() => {})) {
+      const s = t.method ? t.method.toLocaleLowerCase() : "post";
+      if (t.body && t.headers && !t.headers["Content-Type"] && (t.headers["Content-Type"] = "application/x-www-form-urlencoded"), t.headers && delete t.headers["Content-Length"], this.isSurge() || this.isLoon()) this.isSurge() && this.isNeedRewrite && (t.headers = t.headers || {}, Object.assign(t.headers, {
+        "X-Surge-Skip-Scripting": !1
+      })), $httpClient[s](t, (t, s, i) => {
+        !t && s && (s.body = i, s.statusCode = s.status ? s.status : s.statusCode, s.status = s.statusCode), e(t, s, i)
+      });
+      else if (this.isQuanX()) t.method = s, this.isNeedRewrite && (t.opts = t.opts || {}, Object.assign(t.opts, {
+        hints: !1
+      })), $task.fetch(t).then(t => {
+        const {
+          statusCode: s,
+          statusCode: i,
+          headers: r,
+          body: o
+        } = t;
+        e(null, {
+          status: s,
+          statusCode: i,
+          headers: r,
+          body: o
+        }, o)
+      }, t => e(t && t.error || "UndefinedError"));
+      else if (this.isNode()) {
+        let i = require("iconv-lite");
+        this.initGotEnv(t);
+        const {
+          url: r,
+          ...o
+        } = t;
+        this.got[s](r, o).then(t => {
+          const {
+            statusCode: s,
+            statusCode: r,
+            headers: o,
+            rawBody: a
+          } = t, n = i.decode(a, this.encoding);
+          e(null, {
+            status: s,
+            statusCode: r,
+            headers: o,
+            rawBody: a,
+            body: n
+          }, n)
+        }, t => {
+          const {
+            message: s,
+            response: r
+          } = t;
+          e(s, r, r && i.decode(r.rawBody, this.encoding))
+        })
+      }
+    }
+    time(t, e = null) {
+      const s = e ? new Date(e) : new Date;
+      let i = {
+        "M+": s.getMonth() + 1,
+        "d+": s.getDate(),
+        "H+": s.getHours(),
+        "m+": s.getMinutes(),
+        "s+": s.getSeconds(),
+        "q+": Math.floor((s.getMonth() + 3) / 3),
+        S: s.getMilliseconds()
+      };
+      /(y+)/.test(t) && (t = t.replace(RegExp.$1, (s.getFullYear() + "").substr(4 - RegExp.$1.length)));
+      for (let e in i) new RegExp("(" + e + ")").test(t) && (t = t.replace(RegExp.$1, 1 == RegExp.$1.length ? i[e] : ("00" + i[e]).substr(("" + i[e]).length)));
+      return t
+    }
+    msg(e = t, s = "", i = "", r) {
+      const o = t => {
+        if (!t) return t;
+        if ("string" == typeof t) return this.isLoon() ? t : this.isQuanX() ? {
+          "open-url": t
+        } : this.isSurge() ? {
+          url: t
+        } : void 0;
+        if ("object" == typeof t) {
+          if (this.isLoon()) {
+            let e = t.openUrl || t.url || t["open-url"],
+              s = t.mediaUrl || t["media-url"];
+            return {
+              openUrl: e,
+              mediaUrl: s
+            }
+          }
+          if (this.isQuanX()) {
+            let e = t["open-url"] || t.url || t.openUrl,
+              s = t["media-url"] || t.mediaUrl,
+              i = t["update-pasteboard"] || t.updatePasteboard;
+            return {
+              "open-url": e,
+              "media-url": s,
+              "update-pasteboard": i
+            }
+          }
+          if (this.isSurge()) {
+            let e = t.url || t.openUrl || t["open-url"];
+            return {
+              url: e
+            }
+          }
+        }
+      };
+      if (this.isMute || (this.isSurge() || this.isLoon() ? $notification.post(e, s, i, o(r)) : this.isQuanX() && $notify(e, s, i, o(r))), !this.isMuteLog) {
+        let t = ["", "==============\ud83d\udce3\u7cfb\u7edf\u901a\u77e5\ud83d\udce3=============="];
+        t.push(e), s && t.push(s), i && t.push(i), console.log(t.join("\n")), this.logs = this.logs.concat(t)
+      }
+    }
+    log(...t) {
+      t.length > 0 && (this.logs = [...this.logs, ...t]), console.log(t.join(this.logSeparator))
+    }
+    logErr(t, e) {
+      const s = !this.isSurge() && !this.isQuanX() && !this.isLoon();
+      s ? this.log("", `\u2757\ufe0f${this.name}, \u9519\u8bef!`, t.stack) : this.log("", `\u2757\ufe0f${this.name}, \u9519\u8bef!`, t)
+    }
+    wait(t) {
+      return new Promise(e => setTimeout(e, t))
+    }
+    done(t = {}) {
+      const e = (new Date).getTime(),
+        s = (e - this.startTime) / 1e3;
+      this.log("", `\ud83d\udd14${this.name}, \u7ed3\u675f! \ud83d\udd5b ${s} \u79d2`), this.log(), this.isSurge() || this.isQuanX() || this.isLoon() ? $done(t) : this.isNode() && process.exit(1)
+    }
+  }(t, e)
+}
```
</details>

**Amap_remove_ads.lpx**（新增） · +59 / -0

<details>
<summary>展开差异（+59 / -0）</summary>

```diff
@@ -0,0 +1,59 @@
+#!name=高德地图去广告
+#!desc=移除开屏广告、首页推荐、搜索推荐、打车广告、地点推荐及广告，精简我的页面。
+#!openUrl=https://apps.apple.com/app/id461703208
+#!author=可莉🅥[https://github.com/luestr/ProxyResource/blob/main/README.md]
+#!tag=去广告
+#!system=
+#!system_version=
+#!loon_version=3.4.0(962)
+#!homepage=https://hub.kelee.one
+#!icon=https://raw.githubusercontent.com/luestr/IconResource/main/App_icon/120px/Amap.png
+#!date=2026-10-20 12:06:08
+
+[Rewrite]
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/valueadded\/alimama\/splash_screen\?/i then reject_dict(200)
+
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/frogserver\/aocs\/updatable\/1\?/i then response.json.delete(["data.adStatementConfig", "data.adCustomerRetainArchitecture", "data.adImEntryConfig", "data.adVenueConfig", "data.adPerfSwitch", "data.EndNaviC3AdCard", "data.infoCpcReport", "data.hotsaleConfig", "data.marketing_resource_config", "data.coupon_risk_asac", "data.commonCouponSceneLog", "data.sug_coupon_opt", "data.giftEntryConfig", "data.splashscreen", "data.SplashScreenControl", "data.splashview_config", "data.feedback_banner", "data.TrainOrderBanner", "data.nearby_business_popup", "data.shortcut_popup_frequency", "data.tel_retention_popup", "data.hotel_activity", "data.taxi_activity", "data.hotel_privilege", "data.sportsActivityConfig", "data.activity_qingke_contry_control", "data.920bestwishes", "data.custom_consultdata.widget_guide", "data.free_ride", "data.homepage_resource_config", "data.home_message_guide", "data.hotel_tipsicon", "data.sur_bar", "data.nearby_map_entry_guide", "data.comment_info", "data.small_biz_index", "data.small_biz_fun", "data.setpagesearch", "data.wallet"])
+
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/frogserver\/aocs\/updatable\/1\?/i then response.json.jq_file("https://kelee.one/Resource/JQLang/Amap/updatable.jq")
+
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/dsp\/profile\/index\/nodefaasv3\?/i then response.json.jq("del(.data.tipData, .data.wallet) | .data.cardList |= map(select(.dataKey == \"MineNewFootprintCard\" or .dataKey == \"MineNewBEntranceCardV4\")) | (.data.cardList[] | select(.dataKey == \"MineNewBEntranceCardV4\") | .content.entranceList_1) |= map(select(.id == 7 or .id == 8 or .id == 10 or .id == 17)) | (.data.cardList[] | select(.dataKey == \"MineNewBEntranceCardV4\") | .content.entranceList_2) |= map(select(.id == 32 or .id == 4 or .id == 9 or .id == 16 or .id == 14))")
+
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/scene\/recommend\?/i then response.json.delete("$.data.shadingWords")
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/scene\/recommend\?/i then response.json.jq(".data.toolsRecommend.data.default |= map(select(.id == 102 or .id == 103 or .id == 106 or .id == 151))")
+
+response if ${url} ~= /^https:\/\/sns\.amap\.com\/ws\/opc\/tools\/list\?/i then response.json.jq("(if (type == \"object\") and ((.data | type) == \"object\") and ((.data.category | type) == \"array\") then (.data.category[] | select(type == \"object\") | .tools | select(type == \"array\") | .[] | select(type == \"object\")) |= del(.tips) else . end) | (if (type == \"object\") and ((.data | type) == \"object\") and ((.data.category | type) == \"array\") then (.data.category[] | select(type == \"object\") | .tools | select(type == \"array\")) |= map(select(if type == \"object\" then (((.id | type) == \"string\" and .id == \"547\") or ((.id | type) == \"number\" and .id == 547)) | not else true end)) else . end)")
+
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/faas\/amap-navigation\/main-page-assets\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/faas\/amap-navigation\/main-page-aiqs\?/i then reject_dict(200)
+
+request if ${url} ~= /^https:\/\/ai\.amap\.com\/v1\/ai_rec\/home_qs\?/i then reject_dict(200)
+
+response if ${url} ~= /^https:\/\/info\.amap\.com\/ws\/c3frontend\/af-search\/search\?/i then response.json.jq("if (try (.data.modules.quickLink.data.list | type) catch null) == \"array\" then .data.modules.quickLink.data.list |= map(if type == \"object\" and (.badge | type) == \"object\" and (.badge | has(\"text\")) then .badge.text = \"\" else . end) else . end")
+
+request if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/promotion-web\/resource(\/home)?\?/i then reject_dict(200)
+
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/car\/order\/content_info\?/i then response.json.delete(["data.lubanData.skin", "data.lubanData.kingToolBoxBubble", "data.lubanData.popup"])
+
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/car\/order\/content_info\?/i then response.json.jq("def on_path($p; $t; f): if (try (getpath($p) | type == $t) catch false) then getpath($p) |= f else . end; (on_path([\"data\",\"lubanData\",\"kingToolSort\",\"dataList\"]; \"array\"; map(if type == \"object\" then (if ((try (.biz | type) catch null) == \"object\" and (.biz | has(\"kingToolIdList\"))) then (.biz.kingToolIdList |= (if type == \"array\" then map(select(IN(\"dache_toolbox_GDIntercity\",\"dache_toolbox_hitch\",\"dache_toolbox_chauffeur\",\"dache_toolbox_quality\",\"dache_toolbox_charterCar\"))) else . end)) else . end) else . end))) | on_path([\"data\",\"lubanData\",\"kingToolBox\",\"dataList\"]; \"array\"; map(select(if type == \"object\" then ((try (.biz | type) catch null) == \"object\" and (try (.biz.id | IN(\"dache_toolbox_GDIntercity\",\"dache_toolbox_hitch\",\"dache_toolbox_chauffeur\",\"dache_toolbox_quality\",\"dache_toolbox_charterCar\")) catch false)) else false end)))")
+
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/amap\/hitch\/passenger\/content_info\?/i then response.json.delete("data.lubanData.banner")
+
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/info_bff\/rankingCard\?/i then reject_dict(200)
+
+response if ${url} ~= /^https:\/\/center\.amap\.com\/ws\/amc\/server\/conv\/raise_list\?/i then response.json.jq("def on_path($p; $t; f): if (try (getpath($p) | type == $t) catch false) then getpath($p) |= f else . end; on_path([\"data\",\"dataList\"]; \"array\"; map(select(if type == \"object\" then (has(\"categoryId\") or ((.data | type) == \"object\" and .data.id == \"M_100007\")) else false end)))")
+
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/scene\/recommend\?/i then response.json.jq("(if (try (.data.shadingWords.data.regions.content | type == \"array\") catch false) then .data.shadingWords.data.regions.content |= map(select(IN(\"quickLink\",\"history\",\"searchFind\"))) else . end) | (if (try (.data.shadingWords.data.modules | type == \"object\") catch false) then .data.shadingWords.data.modules |= with_entries(select(.key == \"searchFind\")) else . end)")
+
+response if ${url} ~= /^https:\/\/info\.amap\.com\/ws\/shield\/search_business\/process\/middleLayer\/sug\?/i then response.json.jq(".tip_list |= map(select(.tip.task_tag == \"common_content_general\" or .tip.task_tag == \"sp\"))")
+
+response if ${url} ~= /^https:\/\/info\.amap\.com\/ws\/shield\/search\/poi\/detail\?/i then response.json.delete(["data.modules.combineReviews.data.write_comment.btnRightTag", "data.modules.combineReviews.data.write_comment.title"])
+
+response if ${url} ~= /^https:\/\/info\.amap\.com\/ws\/shield\/search\/poi\/detail\?/i then response.json.jq_file("https://kelee.one/Resource/JQLang/Amap/search_poi_detail.jq")
+
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/smartui\/near_recommend\?/i then response.json.delete("data.operation_activity")
+
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_business\/process\/marketingOperationStructured\?/i then reject_dict(200)
+
+[MitM]
+hostname=m5.amap.com, ai.amap.com, m5-zb.amap.com, center.amap.com, sns.amap.com, info.amap.com
\ No newline at end of file
```
</details>

**NetworkEntryAndExitQueries.js**（新增） · +2116 / -0

<details>
<summary>展开差异（+2116 / -0）</summary>

```diff
@@ -0,0 +1,2116 @@
+// 脚本引用 https://raw.githubusercontent.com/xream/scripts/main/surge/modules/network-info/net-lsp-x.js
+const NAME = 'network-info'
+const $ = new Env(NAME)
+
+let arg
+if (typeof $argument != 'undefined') {
+  arg = Object.fromEntries($argument.split('&').map(item => item.split('=')))
+} else {
+  arg = {}
+}
+$.log(`传入的 $argument: ${$.toStr(arg)}`)
+// if (typeof $loon === 'string') {
+//   // const build = $loon.match(/\(\s*?(\d+)\s*?\)\s*?$/)?.[1]
+//   // $.log(`当前 Loon Build: ${build}`)
+//   $.log(`当前版本: ${$loon}`)
+// }
+
+arg = {
+  ...arg,
+  ...$.getjson(NAME, {})
+}
+
+$.log(`从持久化存储读取参数后: ${$.toStr(arg)}`)
+
+if (typeof $environment !== 'undefined' && $.lodash_get($environment, 'executor') === 'event-network') {
+  $.log(`QX 事件脚本不能带参 修正运行环境`)
+  $.lodash_set(arg, 'TYPE', 'EVENT')
+}
+
+if (!isInteraction() && !isRequest() && !isTile() && !isPanel()) {
+  $.log(`参数为空 非可交互操作, 非请求, 非面板的情况下, 修正运行环境`)
+  $.lodash_set(arg, 'TYPE', 'EVENT')
+}
+
+if (isRequest()) {
+  // $.log($.toStr($request))
+  arg = {
+    ...arg,
+    ...parseQueryString($request.url)
+  }
+  $.log(`从请求后读取参数后: ${$.toStr(arg)}`)
+}
+
+const keya = 'spe'
+const keyb = 'ge'
+const keyc = 'pin'
+const keyd = 'gan'
+const keye = 'pi'
+const keyf = 'ob'
+const bay = 'edtest'
+
+let result = {}
+let proxy_policy = ''
+let title = ''
+let content = ''!(async () => {
+    if ($.lodash_get(arg, 'TYPE') === 'EVENT') {
+      const eventDelay = parseFloat($.lodash_get(arg, 'EVENT_DELAY') || 3)
+      $.log(`网络变化, 等待 ${eventDelay} 秒后开始查询`)
+      if (eventDelay) {
+        await $.wait(1000 * eventDelay)
+      }
+    }
+    if (isTile()) {
+      await notify('入口落地查询', '面板', '开始查询')
+    }
+
+    let SSID = ''
+    let LAN = ''
+    let LAN_IPv4 = ''
+    let LAN_IPv6 = ''
+    if (typeof $network !== 'undefined') {
+      $.log($.toStr($network))
+      const v4 = $.lodash_get($network, 'v4.primaryAddress')
+      const v6 = $.lodash_get($network, 'v6.primaryAddress')
+      if ($.lodash_get(arg, 'SSID') == 1) {
+        SSID = $.lodash_get($network, 'wifi.ssid')
+      }
+      if (v4 && $.lodash_get(arg, 'LAN') == 1) {
+        LAN_IPv4 = v4
+      }
+      if (v6 && $.lodash_get(arg, 'LAN') == 1 && $.lodash_get(arg, 'IPv6') == 1) {
+        LAN_IPv6 = v6
+      }
+    } else if (typeof $config !== 'undefined') {
+      try {
+        let conf = $config.getConfig()
+        $.log(conf)
+        conf = JSON.parse(conf)
+        if ($.lodash_get(arg, 'SSID') == 1) {
+          SSID = $.lodash_get(conf, 'ssid')
+        }
+      } catch (e) {}
+    } else if (typeof $environment !== 'undefined') {
+      try {
+        $.log($.toStr($environment))
+        const version = $.lodash_get($environment, 'version')
+        const os = version?.split(' ')?.[0]
+        // QX 上 macOS/iOS 不一致
+        if (os !== 'macOS' && $.lodash_get(arg, 'SSID') == 1) {
+          SSID = $.lodash_get($environment, 'ssid')
+        } else if (os === 'macOS' && $.lodash_get(arg, 'LAN') == 1) {
+          LAN_IPv4 = $.lodash_get($environment, 'ssid')
+        }
+      } catch (e) {}
+    }
+    if (LAN_IPv4 || LAN_IPv6) {
+      LAN = ['LAN:', LAN_IPv4, maskIP(LAN_IPv6)].filter(i => i).join(' ')
+    }
+    if (LAN) {
+      LAN = `${LAN}\n\n`
+    }
+    if (SSID) {
+      SSID = `SSID: ${SSID}\n\n`
+    } else {
+      SSID = ''
+    }
+    let {
+      PROXIES = []
+    } = await getProxies()
+    let [{
+        CN_IP = '',
+        CN_INFO = '',
+        CN_POLICY = ''
+      } = {},
+      {
+        PROXY_IP = '',
+        PROXY_INFO = '',
+        PROXY_PRIVACY = '',
+        PROXY_POLICY = '',
+        ENTRANCE_IP = ''
+      } = {},
+      {
+        CN_IPv6 = ''
+      } = {},
+      {
+        PROXY_IPv6 = ''
+      } = {},
+    ] = await Promise.all(
+      $.lodash_get(arg, 'IPv6') == 1 ?
+      [getDirectRequestInfo({
+        PROXIES
+      }), getProxyRequestInfo({
+        PROXIES
+      }), getDirectInfoIPv6(), getProxyInfoIPv6()] :
+      [getDirectRequestInfo({
+        PROXIES
+      }), getProxyRequestInfo({
+        PROXIES
+      })]
+    )
+    let continueFlag = true
+    if ($.lodash_get(arg, 'TYPE') === 'EVENT') {
+      const lastNetworkInfoEvent = $.getjson('lastNetworkInfoEvent')
+      if (
+        CN_IP !== $.lodash_get(lastNetworkInfoEvent, 'CN_IP') ||
+        CN_IPv6 !== $.lodash_get(lastNetworkInfoEvent, 'CN_IPv6') ||
+        PROXY_IP !== $.lodash_get(lastNetworkInfoEvent, 'PROXY_IP') ||
+        PROXY_IPv6 !== $.lodash_get(lastNetworkInfoEvent, 'PROXY_IPv6')
+      ) {
+        // 有任何一项不同 都继续
+        $.setjson({
+          CN_IP,
+          PROXY_IP,
+          CN_IPv6,
+          PROXY_IPv6
+        }, 'lastNetworkInfoEvent')
+      } else {
+        // 否则 直接结束
+        $.log('入口落地查询未发生变化, 不继续')
+        continueFlag = false
+      }
+    }
+    if (continueFlag) {
+      if ($.lodash_get(arg, 'PRIVACY') == '1' && PROXY_PRIVACY) {
+        PROXY_PRIVACY = `\n${PROXY_PRIVACY}`
+      }
+      let ENTRANCE = ''
+      if (ENTRANCE_IP) {
+        const {
+          IP: resolvedIP
+        } = await resolveDomain(ENTRANCE_IP)
+        if (resolvedIP) {
+          $.log(`入口域名解析: ${ENTRANCE_IP} ➟ ${resolvedIP}`)
+          ENTRANCE_IP = resolvedIP
+        }
+      }
+      if (ENTRANCE_IP && ENTRANCE_IP !== PROXY_IP) {
+        const entranceDelay = parseFloat($.lodash_get(arg, 'ENTRANCE_DELAY') || 0)
+        $.log(`入口: ${ENTRANCE_IP} 与落地 IP: ${PROXY_IP} 不一致, 等待 ${entranceDelay} 秒后查询入口`)
+        if (entranceDelay) {
+          await $.wait(1000 * entranceDelay)
+        }
+        let [{
+          CN_INFO: ENTRANCE_INFO1 = '',
+          isCN = false
+        } = {}, {
+          PROXY_INFO: ENTRANCE_INFO2 = ''
+        } = {}] =
+        await Promise.all([
+          getDirectInfo(ENTRANCE_IP, $.lodash_get(arg, 'DOMESTIC_IPv4')),
+          getProxyInfo(ENTRANCE_IP, $.lodash_get(arg, 'LANDING_IPv4')),
+        ])
+        // 国内接口的国外 IP 解析过于离谱 排除掉
+        if (ENTRANCE_INFO1 && isCN) {
+          ENTRANCE = `入口: ${maskIP(ENTRANCE_IP) || '-'}\n${maskAddr(ENTRANCE_INFO1)}`
+        }
+        if (ENTRANCE_INFO2) {
+          if (ENTRANCE) {
+            ENTRANCE = `${ENTRANCE.replace(/^(.*?):/gim, '$1¹:')}\n${maskAddr(
+            ENTRANCE_INFO2.replace(/^(.*?):/gim, '$1²:')
+          )}`
+          } else {
+            ENTRANCE = `入口: ${maskIP(ENTRANCE_IP) || '-'}\n${maskAddr(ENTRANCE_INFO2)}`
+          }
+        }
+      }
+      if (ENTRANCE) {
+        ENTRANCE = `${ENTRANCE}\n\n`
+      }
+
+      if (CN_IPv6 && isIPv6(CN_IPv6) && $.lodash_get(arg, 'IPv6') == 1) {
+        CN_IPv6 = `\n${maskIP(CN_IPv6)}`
+      } else {
+        CN_IPv6 = ''
+      }
+      if (PROXY_IPv6 && isIPv6(PROXY_IPv6) && $.lodash_get(arg, 'IPv6') == 1) {
+        PROXY_IPv6 = `\n${maskIP(PROXY_IPv6)}`
+      } else {
+        PROXY_IPv6 = ''
+      }
+      if ($.isSurge() || $.isStash()) {
+        if (CN_POLICY === 'DIRECT') {
+          CN_POLICY = ``
+        } else {
+          CN_POLICY = `策略: ${maskAddr(CN_POLICY) || '-'}\n`
+        }
+      }
+
+      if (CN_INFO) {
+        CN_INFO = `\n${CN_INFO}`
+      }
+      const policy_prefix = $.isQuanX() || $.isLoon() ? '节点: ' : '代理策略: '
+      if (PROXY_POLICY === 'DIRECT') {
+        PROXY_POLICY = `${policy_prefix}直连`
+      } else if (PROXY_POLICY) {
+        PROXY_POLICY = `${policy_prefix}${maskAddr(PROXY_POLICY) || '-'}`
+      } else {
+        PROXY_POLICY = ''
+      }
+      if (PROXY_POLICY) {
+        proxy_policy = PROXY_POLICY
+      } else {
+        proxy_policy = ''
+      }
+
+      if (PROXY_INFO) {
+        PROXY_INFO = `\n${PROXY_INFO}`
+      }
+      title = `${PROXY_POLICY}`
+      content = `${SSID}${LAN}${CN_POLICY}IP: ${maskIP(CN_IP) || '-'}${CN_IPv6}${maskAddr(
+      CN_INFO
+    )}\n\n${ENTRANCE}落地 IP: ${maskIP(PROXY_IP) || '-'}${PROXY_IPv6}${maskAddr(PROXY_INFO)}${PROXY_PRIVACY}`
+      if (!isInteraction()) {
+        content = `${content}\n执行时间: ${new Date().toTimeString().split(' ')[0]}`
+      }
+
+      title = title || '入口落地查询'
+      if (isTile()) {
+        await notify('入口落地查询', '面板', '查询完成')
+      } else if (!isPanel()) {
+        if ($.lodash_get(arg, 'TYPE') === 'EVENT') {
+          await notify(
+            `🄳 ${maskIP(CN_IP) || '-'} 🅿 ${maskIP(PROXY_IP) || '-'}`.replace(/\n+/g, '\n').replace(/\ +/g, ' ').trim(),
+            `${maskAddr(CN_INFO.replace(/(位置|运营商).*?:/g, '').replace(/\n/g, ' '))}`
+            .replace(/\n+/g, '\n')
+            .replace(/\ +/g, ' ')
+            .trim(),
+            `${maskAddr(PROXY_INFO.replace(/(位置|运营商).*?:/g, '').replace(/\n/g, ' '))}${
+            CN_IPv6 ? `\n🄳 ${CN_IPv6.replace(/\n+/g, '')}` : ''
+          }${PROXY_IPv6 ? `\n🅿 ${PROXY_IPv6.replace(/\n+/g, '')}` : ''}${SSID ? `\n${SSID}` : '\n'}${LAN}`
+            .replace(/\n+/g, '\n')
+            .replace(/\ +/g, ' ')
+            .trim()
+          )
+        } else {
+          await notify('入口落地查询', title, content)
+        }
+      }
+    }
+  })()
+  .catch(async e => {
+    $.logErr(e)
+    $.logErr($.toStr(e))
+    const msg = `${$.lodash_get(e, 'message') || $.lodash_get(e, 'error') || e}`
+    title = `❌`
+    content = msg
+    await notify('入口落地查询', title, content)
+  })
+  .finally(async () => {
+    if (isRequest()) {
+      result = {
+        response: {
+          status: 200,
+          body: JSON.stringify({
+              title,
+              content,
+            },
+            null,
+            2
+          ),
+          headers: {
+            'Content-Type': 'application/json; charset=UTF-8',
+            'Access-Control-Allow-Origin': '*',
+            'Access-Control-Allow-Methods': 'POST,GET,OPTIONS,PUT,DELETE',
+            'Access-Control-Allow-Headers': 'Origin, X-Requested-With, Content-Type, Accept',
+          },
+        },
+      }
+    } else {
+      result = {
+        title,
+        content,
+        ...arg
+      }
+    }
+    $.log($.toStr(result))
+    if (isInteraction()) {
+      const html = `<div style="font-family: -apple-system; font-size: large">${`\n${content}${
+        proxy_policy ? `\n\n${proxy_policy.replace(/^(.*?:\s*)(.*)$/, '$1<span style="color: #467fcf">$2</span>')}` : ''
+      }`
+        .replace(/^(.*?):/gim, '<span style="font-weight: bold">$1</span>:')
+        .replace(/\n/g, '<br/>')}</div>`
+      // $.log(html)
+      $.done({
+        title: '入口落地查询',
+        htmlMessage: html,
+      })
+    } else {
+      $.done(result)
+    }
+  })
+
+async function getEntranceInfo() {
+  let IP = ''
+  let POLICY = ''
+  if (isInteraction()) {
+    try {
+      if ($.isQuanX()) {
+        const nodeName = $environment.params
+        const {
+          ret,
+          error
+        } = await $configuration.sendMessage({
+          action: 'get_server_description',
+          content: nodeName
+        })
+        if (error) throw new Error(error)
+        // $.log(JSON.stringify(ret, null, 2))
+        const proxy = Object.values(ret)[0]
+        // $.log(proxy)
+        IP = proxy.match(/.+?\s*?=\s*?(.+?):\d+\s*?,.+/)[1]
+        POLICY = nodeName
+      } else if ($.isLoon()) {
+        IP = $.lodash_get($environment, 'params.nodeInfo.address')
+        POLICY = $.lodash_get($environment, 'params.node')
+      }
+    } catch (e) {
+      $.logErr(`获取入口信息 发生错误: ${e.message || e}`)
+      $.logErr(e)
+      $.logErr($.toStr(e))
+    }
+  }
+  return {
+    IP,
+    POLICY
+  }
+}
+async function getDirectRequestInfo({
+  PROXIES = []
+} = {}) {
+  const {
+    CN_IP,
+    CN_INFO
+  } = await getDirectInfo(undefined, $.lodash_get(arg, 'DOMESTIC_IPv4'))
+  const {
+    POLICY
+  } = await getRequestInfo(
+    new RegExp(
+      `cip\\.cc|for${keyb}\\.${keya}${bay}\\.cn|rmb\\.${keyc}${keyd}\\.com\\.cn|api-v3\\.${keya}${bay}\\.cn|ipservice\\.ws\\.126\\.net|api\\.bilibili\\.com|api\\.live\\.bilibili\\.com|myip\\.ipip\\.net|ip\\.ip233\\.cn|ua${keye}\\.wo${keyf}x\\.cn|ip\\.im|ips\\.market\\.alicloudapi\\.com|api\\.ip\\.plus|ip\\.qtfm\\.cn|dashi\\.163\\.com|api\\.zhuishushenqi\\.com|admin-app\\.edifier\\.com`
+    ),
+    PROXIES
+  )
+  return {
+    CN_IP,
+    CN_INFO,
+    CN_POLICY: POLICY
+  }
+}
+async function getProxyRequestInfo({
+  PROXIES = []
+} = {}) {
+  const {
+    PROXY_IP,
+    PROXY_INFO,
+    PROXY_PRIVACY
+  } = await getProxyInfo(undefined, $.lodash_get(arg, 'LANDING_IPv4'))
+  let result
+  if ($.isSurge() || $.isStash()) {
+    result = await getRequestInfo(/ipinfo\.io|ip-score\.com|ipwhois\.app|ip-api\.com|api-ipv4\.ip\.sb/, PROXIES)
+  } else if ($.isQuanX() || $.isLoon()) {
+    result = await getEntranceInfo()
+  }
+  return {
+    PROXY_IP,
+    PROXY_INFO,
+    PROXY_PRIVACY,
+    PROXY_POLICY: $.lodash_get(result, 'POLICY'),
+    ENTRANCE_IP: $.lodash_get(result, 'IP'),
+  }
+}
+async function getRequestInfo(regexp, PROXIES = []) {
+  let POLICY = ''
+  let IP = ''
+
+  try {
+    if ($.isSurge()) {
+      const {
+        requests
+      } = await httpAPI('/v1/requests/recent', 'GET')
+      const request = requests.slice(0, 10).find(i => regexp.test(i.URL))
+      // $.log('recent request', $.toStr(request))
+      POLICY = request.policyName
+      if (/\(Proxy\)/.test(request.remoteAddress)) {
+        IP = request.remoteAddress.replace(/\s*\(Proxy\)\s*/, '')
+      }
+    } else if ($.isStash()) {
+      const res = await $.http.get({
+        url: `http://127.0.0.1:9090/connections`,
+      })
+
+      let body = String($.lodash_get(res, 'body') || $.lodash_get(res, 'rawBody'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      const connections = $.lodash_get(body, 'connections') || []
+
+      const connection =
+        connections.slice(0, 10).find(i => {
+          const dest = $.lodash_get(i, 'metadata.host') || $.lodash_get(i, 'metadata.destinationIP')
+          return regexp.test(dest)
+        }) || {}
+      const chain = $.lodash_get(connection, 'metadata.chain') || []
+      const proxy = chain[0]
+      POLICY = proxy // chain.reverse().join(' ➟ ')
+      IP = PROXIES?.[proxy]?.match(/^(.*?):\d+$/)?.[1]
+    }
+  } catch (e) {
+    $.logErr(`从最近请求中获取 ${regexp} 发生错误: ${e.message || e}`)
+    $.logErr(e)
+    $.logErr($.toStr(e))
+  }
+
+  return {
+    POLICY,
+    IP,
+  }
+}
+async function getDirectInfo(ip, provider) {
+  let CN_IP
+  let CN_INFO
+  let isCN
+  const msg = `使用 ${provider || 'pingan'} 查询 ${ip ? ip : '分流'} 信息`
+  if (provider == 'cip') {
+    try {
+      const res = await http({
+        url: `https://cip.cc/${ip ? encodeURIComponent(ip) : ''}`,
+        headers: {
+          'User-Agent': 'curl/7.16.3 (powerpc-apple-darwin9.0) libcurl/7.16.3'
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      const addr = body.match(/地址\s*(:|：)\s*(.*)/)[2]
+      isCN = addr.includes('中国')
+      CN_IP = ip || body.match(/IP\s*(:|：)\s*(.*?)\s/)[2]
+      CN_INFO = [
+          ['位置:', isCN ? getflag('CN') : undefined, addr.replace(/中国\s*/, '') || ''].filter(i => i).join(' '),
+          ['运营商:', body.match(/运营商\s*(:|：)\s*(.*)/)[2].replace(/中国\s*/, '') || ''].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == 'qtfm') {
+    try {
+      const res = await http({
+        url: `https://ip.qtfm.cn/ip`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      const data = body?.data
+      const ip = data?.ip
+      isCN = data?.country === '中国'
+      CN_IP = ip
+      CN_INFO = [
+          ['位置:', isCN ? getflag('CN') : '', data?.region, data?.city].filter(i => i).join(' '),
+          ['运营商:', data?.isp].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == '163') {
+    try {
+      const res = await http({
+        url: `https://dashi.163.com/fgw/mailsrv-ipdetail/detail`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      let data = $.lodash_get(body, 'result')
+      const ip = data?.ip
+      const countryCode = data?.countryCode
+      isCN = countryCode === 'CN'
+      CN_IP = ip
+      CN_INFO = [
+          ['位置:', getflag(countryCode), data?.province, data?.city].filter(i => i).join(' '),
+          ['运营商:', data?.isp || data?.org].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == 'ipip') {
+    try {
+      const res = await http({
+        url: `https://myip.ipip.net/json`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      isCN = $.lodash_get(body, 'data.location.0') === '中国'
+      CN_IP = $.lodash_get(body, 'data.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            isCN ? getflag('CN') : undefined,
+            $.lodash_get(body, 'data.location.0'),
+            $.lodash_get(body, 'data.location.1'),
+            $.lodash_get(body, 'data.location.2'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'data.location.4')].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == 'bilibili') {
+    try {
+      const res = await http({
+        url: `https://api.bilibili.com/x/web-interface/zone`,
+        // url: `https://api.live.bilibili.com/ip_service/v1/ip_service/get_ip_addr`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      isCN = $.lodash_get(body, 'data.country') === '中国'
+      CN_IP = $.lodash_get(body, 'data.addr')
+      CN_INFO = [
+          [
+            '位置:',
+            isCN ? getflag('CN') : undefined,
+            $.lodash_get(body, 'data.country'),
+            $.lodash_get(body, 'data.province'),
+            $.lodash_get(body, 'data.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'data.isp')].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == 'zssq') {
+    try {
+      const res = await http({
+        url: `https://api.zhuishushenqi.com/user/getCity`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      isCN = $.lodash_get(body, 'data.country') === '中国'
+      CN_IP = $.lodash_get(body, 'data.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            isCN ? getflag('CN') : undefined,
+            $.lodash_get(body, 'data.country'),
+            $.lodash_get(body, 'data.province'),
+            $.lodash_get(body, 'data.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == 'edifier') {
+    try {
+      const res = await http({
+        url: `https://admin-app.edifier.com/edifier_provider/public/user-ip`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      isCN = $.lodash_get(body, 'data.country') === '中国'
+      CN_IP = $.lodash_get(body, 'data.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            isCN ? getflag('CN') : undefined,
+            $.lodash_get(body, 'data.country'),
+            $.lodash_get(body, 'data.province'),
+            $.lodash_get(body, 'data.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == '126') {
+    try {
+      const res = await http({
+        url: `https://ipservice.ws.126.net/locate/api/getLocByIp`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      const countryCode = $.lodash_get(body, 'result.countrySymbol')
+      isCN = countryCode === 'CN'
+      CN_IP = $.lodash_get(body, 'result.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            getflag(countryCode),
+            $.lodash_get(body, 'result.country'),
+            $.lodash_get(body, 'result.province'),
+            $.lodash_get(body, 'result.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'result.operator') || $.lodash_get(body, 'result.company')]
+          .filter(i => i)
+          .join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (!ip && provider == 'ip233') {
+    try {
+      const res = await http({
+        url: `https://ip.ip233.cn/ip`,
+        headers: {
+          Referer: 'https://ip233.cn/',
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36 Edg/121.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      const countryCode = $.lodash_get(body, 'country')
+      isCN = countryCode === 'CN'
+      CN_IP = $.lodash_get(body, 'ip')
+      CN_INFO = CN_INFO = [
+          ['位置:', getflag(countryCode), $.lodash_get(body, 'desc').replace(/中国\s*/, '')].filter(i => i).join(' '),
+          $.lodash_get(arg, 'ORG') == 1 ?
+          ['组织:', $.lodash_get(body, 'org') || '-'].filter(i => i).join(' ') :
+          undefined,
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (provider == 'muhan') {
+    try {
+      const res = await http({
+        url: `https://ua${keye}.wo${keyf}x.cn/app/ip-location`,
+        params: {
+          ip
+        },
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36 Edg/121.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      const countryCode = $.lodash_get(body, 'data.showapi_res_body.en_name_short')
+      isCN = countryCode === 'CN'
+      CN_IP = ip || $.lodash_get(body, 'data.showapi_res_body.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            getflag(countryCode),
+            $.lodash_get(body, 'data.showapi_res_body.country').replace(/\s*中国\s*/, ''),
+            $.lodash_get(body, 'data.showapi_res_body.region'),
+            $.lodash_get(body, 'data.showapi_res_body.city'),
+            $.lodash_get(body, 'data.showapi_res_body.county'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'data.showapi_res_body.isp') || '-'].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (provider == 'ipim') {
+    try {
+      const res = await ipim(ip)
+      isCN = $.lodash_get(res, 'isCN')
+      CN_IP = $.lodash_get(res, 'IP')
+      CN_INFO = $.lodash_get(res, 'INFO')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (provider == 'ali') {
+    try {
+      let APPCODE = $.lodash_get(arg, 'DOMESTIC_IPv4_KEY')
+      if (!APPCODE) throw new Error('请在 DOMESTIC_IPv4_KEY 填写阿里云 IP 接口的 APPCODE')
+      APPCODE = APPCODE.split(/,|，/)
+        .map(i => i.trim())
+        .filter(i => i)
+      APPCODE = APPCODE[Math.floor(Math.random() * APPCODE.length)]
+      if (APPCODE.length > 1) {
+        $.log(`随机使用阿里云 IP 接口的 APPCODE: ${APPCODE}`)
+      }
+      let ali_ip = ip
+      if (!ali_ip) {
+        $.log('阿里云接口需要 IP. 未提供 IP, 先使用默认 IP 查询')
+        const res = await getDirectInfo()
+        ali_ip = $.lodash_get(res, 'CN_IP')
+        if (!ali_ip) throw new Error('阿里云接口需要 IP. 未提供 IP, 使用默认 IP 查询失败')
+      }
+      const res = await ali(ali_ip, APPCODE)
+      isCN = $.lodash_get(res, 'isCN')
+      CN_IP = $.lodash_get(res, 'IP')
+      CN_INFO = $.lodash_get(res, 'INFO')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (ip && provider == 'spcn') {
+    try {
+      const res = await http({
+        url: `https://api-v3.${keya}${bay}.cn/ip`,
+        params: {
+          ip
+        },
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      const countryCode = $.lodash_get(body, 'data.countryCode')
+      isCN = countryCode === 'CN'
+      CN_IP = ip || $.lodash_get(body, 'data.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            getflag(countryCode),
+            $.lodash_get(body, 'data.country').replace(/\s*中国\s*/, ''),
+            $.lodash_get(body, 'data.province'),
+            $.lodash_get(body, 'data.city'),
+            $.lodash_get(body, 'data.district'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'data.operator') || $.lodash_get(body, 'data.isp') || '-']
+          .filter(i => i)
+          .join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else {
+    try {
+      const res = await http({
+        url: `https://rmb.${keyc}${keyd}.com.cn/itam/mas/linden/ip/request`,
+        params: {
+          ip
+        },
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36 Edg/121.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      const countryCode = $.lodash_get(body, 'data.countryIsoCode')
+      isCN = countryCode === 'CN'
+      CN_IP = ip || $.lodash_get(body, 'data.ip')
+      CN_INFO = [
+          [
+            '位置:',
+            getflag(countryCode),
+            $.lodash_get(body, 'data.country').replace(/\s*中国\s*/, ''),
+            $.lodash_get(body, 'data.region'),
+            $.lodash_get(body, 'data.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'data.isp') || '-'].filter(i => i).join(' '),
+          $.lodash_get(arg, 'ORG') == 1 ?
+          ['组织:', $.lodash_get(body, 'org') || '-'].filter(i => i).join(' ') :
+          undefined,
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  }
+  return {
+    CN_IP,
+    CN_INFO: simplifyAddr(CN_INFO),
+    isCN
+  }
+}
+async function getDirectInfoIPv6() {
+  let CN_IPv6
+  const msg = `使用 ${$.lodash_get(arg, 'DOMESTIC_IPv6') || 'ddnspod'} 查询 IPv6 分流信息`
+  if ($.lodash_get(arg, 'DOMESTIC_IPv6') == 'neu6') {
+    try {
+      const res = await http({
+        url: `https://speed.neu6.edu.cn/getIP.php`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      CN_IPv6 = body.trim()
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else {
+    try {
+      const res = await http({
+        url: `https://ipv6.ddnspod.com`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      CN_IPv6 = body.trim()
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  }
+  return {
+    CN_IPv6
+  }
+}
+async function getProxyInfo(ip, provider) {
+  let PROXY_IP
+  let PROXY_INFO
+  let PROXY_PRIVACY
+
+  const msg = `使用 ${provider || 'ipapi'} 查询 ${ip ? ip : '分流'} 信息`
+
+  if (provider == 'ipinfo') {
+    try {
+      let token = $.lodash_get(arg, 'LANDING_IPv4_KEY')
+      if (!token) throw new Error('请在 LANDING_IPv4_KEY 填写 ipinfo 的 token')
+      token = token
+        .split(/,|，/)
+        .map(i => i.trim())
+        .filter(i => i)
+      token = token[Math.floor(Math.random() * token.length)]
+      if (token.length > 1) {
+        $.log(`随机使用 ipinfo 的 token: ${token}`)
+      }
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+        url: ip ?
+          `https://ipinfo.io/${encodeURIComponent(ip)}/json?token=${encodeURIComponent(token)}` :
+          `https://ipinfo.io/json?token=${encodeURIComponent(token)}`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (iPhone CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1 Edg/109.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      PROXY_IP = ip || $.lodash_get(body, 'ip')
+      PROXY_INFO = [
+          ['位置:', getflag(body.country), body.country.replace(/\s*中国\s*/, ''), body.region, body.city]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'org') || '-'].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (provider == 'ipscore') {
+    try {
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `https://ip-score.com/json`,
+        params: {
+          ip
+        },
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (iPhone CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1 Edg/109.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      PROXY_IP = ip || $.lodash_get(body, 'ip')
+      PROXY_INFO = [
+          [
+            '位置¹:',
+            getflag($.lodash_get(body, 'geoip1.countrycode')),
+            $.lodash_get(body, 'geoip1.country'),
+            $.lodash_get(body, 'geoip1.region'),
+            $.lodash_get(body, 'geoip1.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          [
+            '位置²:',
+            getflag($.lodash_get(body, 'geoip2.countrycode')),
+            $.lodash_get(body, 'geoip2.country'),
+            $.lodash_get(body, 'geoip2.region'),
+            $.lodash_get(body, 'geoip2.city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', body.isp || body.org || body.asn].filter(i => i).join(' '),
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (provider == 'ipsb') {
+    try {
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `https://api-ipv4.ip.sb/geoip${ip ? `/${encodeURIComponent(ip)}` : ''}`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (iPhone CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1 Edg/109.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      PROXY_IP = ip || $.lodash_get(body, 'ip')
+      PROXY_INFO = [
+          [
+            '位置:',
+            getflag($.lodash_get(body, 'country_code')),
+            $.lodash_get(body, 'country'),
+            $.lodash_get(body, 'region'),
+            $.lodash_get(body, 'city'),
+          ]
+          .filter(i => i)
+          .join(' '),
+
+          ['运营商:', body.isp || body.organization].filter(i => i).join(' '),
+          $.lodash_get(arg, 'ORG') == 1 ?
+          ['组织:', $.lodash_get(body, 'asn_organization') || '-'].filter(i => i).join(' ') :
+          undefined,
+
+          $.lodash_get(arg, 'ASN') == 1 ? ['ASN:', $.lodash_get(body, 'asn') || '-'].filter(i => i).join(' ') : undefined,
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if (provider == 'ipwhois') {
+    try {
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `https://ipwhois.app/widget.php`,
+        params: {
+          lang: 'zh-CN',
+          ip,
+        },
+        headers: {
+          Host: 'ipwhois.app',
+          'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/116.0',
+          Accept: '*/*',
+          'Accept-Language': 'zh-CN,zh;q=0.8,zh-TW;q=0.7,zh-HK;q=0.5,en-US;q=0.3,en;q=0.2',
+          'Accept-Encoding': 'gzip, deflate, br',
+          Origin: 'https://ipwhois.io',
+          Connection: 'keep-alive',
+          Referer: 'https://ipwhois.io/',
+          'Sec-Fetch-Dest': 'empty',
+          'Sec-Fetch-Mode': 'cors',
+          'Sec-Fetch-Site': 'cross-site',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      PROXY_IP = ip || $.lodash_get(body, 'ip')
+      PROXY_INFO = [
+          ['位置:', getflag(body.country_code), body.country.replace(/\s*中国\s*/, ''), body.region, body.city]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', $.lodash_get(body, 'connection.isp') || '-'].filter(i => i).join(' '),
+          $.lodash_get(arg, 'ORG') == 1 ?
+          ['组织:', $.lodash_get(body, 'connection.org') || '-'].filter(i => i).join(' ') :
+          undefined,
+
+          $.lodash_get(arg, 'ASN') == 1 ?
+          ['ASN:', $.lodash_get(body, 'connection.asn') || '-'].filter(i => i).join(' ') :
+          undefined,
+        ]
+        .filter(i => i)
+        .join('\n')
+      if (!ip && $.lodash_get(arg, 'PRIVACY') == 1) {
+        const securityMap = {
+          true: '✓',
+          false: '✗',
+          '': '-',
+        }
+        const securityObj = $.lodash_get(body, 'security') || {}
+        let security = []
+        Object.keys(securityObj).forEach(key => {
+          security.push(`${key.toUpperCase()}: ${securityMap[securityObj[key]]}`)
+        })
+        if (security.length > 0) {
+          PROXY_PRIVACY = `隐私安全:\n${security.join('\n')}`
+        } else {
+          PROXY_PRIVACY = `隐私安全: -`
+        }
+      }
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else {
+    try {
+      const p = ip ? `/${encodeURIComponent(ip)}` : ''
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `http://ip-api.com/json${p}?lang=zh-CN`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (iPhone CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1 Edg/109.0.0.0',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+      PROXY_IP = ip || $.lodash_get(body, 'query')
+      PROXY_INFO = [
+          [
+            '位置:',
+            getflag(body.countryCode),
+            body.country.replace(/\s*中国\s*/, ''),
+            body.regionName ? body.regionName.split(/\s+or\s+/)[0] : body.regionName,
+            body.city,
+          ]
+          .filter(i => i)
+          .join(' '),
+          ['运营商:', body.isp || body.org || body.as].filter(i => i).join(' '),
+          $.lodash_get(arg, 'ORG') == 1 ?
+          ['组织:', $.lodash_get(body, 'org') || '-'].filter(i => i).join(' ') :
+          undefined,
+
+          $.lodash_get(arg, 'ASN') == 1 ? ['ASN:', $.lodash_get(body, 'as') || '-'].filter(i => i).join(' ') : undefined,
+        ]
+        .filter(i => i)
+        .join('\n')
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  }
+
+  return {
+    PROXY_IP,
+    PROXY_INFO: simplifyAddr(PROXY_INFO),
+    PROXY_PRIVACY
+  }
+}
+async function getProxyInfoIPv6(ip) {
+  let PROXY_IPv6
+  const msg = `使用 ${$.lodash_get(arg, 'LANDING_IPv6') || 'ipsb'} 查询 IPv6 分流信息`
+  if ($.lodash_get(arg, 'LANDING_IPv6') == 'ident') {
+    try {
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `https://v6.ident.me`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      PROXY_IPv6 = body.trim()
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else if ($.lodash_get(arg, 'LANDING_IPv6') == 'ipify') {
+    try {
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `https://api6.ipify.org`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      PROXY_IPv6 = body.trim()
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  } else {
+    try {
+      const res = await http({
+        ...(ip ? {} : getNodeOpt()),
+
+        url: `https://api-ipv6.ip.sb/ip`,
+        headers: {
+          'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36 Edg/109.0.1518.14',
+        },
+      })
+      let body = String($.lodash_get(res, 'body'))
+      PROXY_IPv6 = body.trim()
+    } catch (e) {
+      $.logErr(`${msg} 发生错误: ${e.message || e}`)
+    }
+  }
+
+  return {
+    PROXY_IPv6
+  }
+}
+async function ipim(ip) {
+  let isCN
+  let IP
+  let INFO
+  const res = await http({
+    url: `https://ip.im/${ip ? encodeURIComponent(ip) : 'info'}`,
+    headers: {
+      'User-Agent': 'curl/7.16.3 (powerpc-apple-darwin9.0) libcurl/7.16.3'
+    },
+  })
+  let body = String($.lodash_get(res, 'body'))
+  IP = body.match(/(^|\s+)Ip\s*(:|：)\s*(.*)/m)?.[3]
+  const country = body.match(/(^|\s+)Country\s*(:|：)\s*(.*)/m)?.[3]
+  const province =
+    body.match(/(^|\s+)Province\s*(:|：)\s*(.*)/m)?.[3] || body.match(/(^|\s+)Region\s*(:|：)\s*(.*)/m)?.[3]
+  const city = body.match(/(^|\s+)City\s*(:|：)\s*(.*)/m)?.[3]
+  const district = body.match(/(^|\s+)Districts\s*(:|：)\s*(.*)/m)?.[3]
+  const isp = body.match(/(^|\s+)Isp\s*(:|：)\s*(.*)/m)?.[3]
+  const org = body.match(/(^|\s+)Org\s*(:|：)\s*(.*)/m)?.[3]
+
+  isCN = country.includes('中国')
+
+  INFO = [
+      ['位置:', isCN ? getflag('CN') : getflag(country), country, province, city, district].filter(i => i).join(' '),
+      ['运营商:', isp || '-'].filter(i => i).join(' '),
+      $.lodash_get(arg, 'ORG') == 1 ? ['组织:', org || '-'].filter(i => i).join(' ') : undefined,
+    ]
+    .filter(i => i)
+    .join('\n')
+  return {
+    IP,
+    INFO,
+    isCN
+  }
+}
+async function ali(ip, key) {
+  let isCN
+  let IP
+  let INFO
+  const res = await http({
+    url: `https://ips.market.alicloudapi.com/iplocaltion`,
+    params: {
+      ip
+    },
+    headers: {
+      authorization: `APPCODE ${key}`
+    },
+  })
+  let body = String($.lodash_get(res, 'body'))
+  try {
+    body = JSON.parse(body)
+  } catch (e) {}
+
+  IP = $.lodash_get(body, 'ip')
+  const countryCode = $.lodash_get(body, 'result.en_short')
+  isCN = countryCode === 'CN'
+
+  INFO = [
+      [
+        '位置:',
+        getflag(countryCode),
+        $.lodash_get(body, 'result.nation').replace(/中国\s*/, ''),
+        $.lodash_get(body, 'result.province'),
+        $.lodash_get(body, 'result.city'),
+        $.lodash_get(body, 'result.district'),
+      ]
+      .filter(i => i)
+      .join(' '),
+    ]
+    .filter(i => i)
+    .join('\n')
+  return {
+    IP,
+    INFO,
+    isCN
+  }
+}
+
+function simplifyAddr(addr) {
+  if (!addr) return ''
+  return addr
+    .split(/\n/)
+    .map(i => Array.from(new Set(i.split(/\ +/))).join(' '))
+    .join('\n')
+}
+
+function maskAddr(addr) {
+  if (!addr) return ''
+  if ($.lodash_get(arg, 'MASK') == 1) {
+    let result = ''
+    const parts = addr.split(' ')
+
+    if (parts.length >= 3) {
+      // 如果有两个或更多的空格，按空格分组后将中间的部分替换为"*"
+      result = [parts[0], '*', parts[parts.length - 1]].join(' ')
+    } else {
+      // 如果空格少于2个，将字符串三等分，将中间的部分替换为"*"
+      const third = Math.floor(addr.length / 3)
+      result = addr.substring(0, third) + '*'.repeat(third) + addr.substring(2 * third)
+    }
+    return result
+  } else {
+    return addr
+  }
+}
+
+function maskIP(ip) {
+  if (!ip) return ''
+  if ($.lodash_get(arg, 'MASK') == 1) {
+    let result = ''
+    if (ip.includes('.')) {
+      // IPv4
+      let parts = ip.split('.')
+      result = [...parts.slice(0, 2), '*', '*'].join('.')
+    } else {
+      // IPv6
+      let parts = ip.split(':')
+      result = [...parts.slice(0, 4), '*', '*', '*', '*'].join(':')
+    }
+    return result
+  } else {
+    return ip
+  }
+}
+
+function getflag(e) {
+  if ($.lodash_get(arg, 'FLAG', 1) == 1) {
+    try {
+      const t = e
+        .toUpperCase()
+        .split('')
+        .map(e => 127397 + e.charCodeAt())
+      // return String.fromCodePoint(...t).replace(/🇹🇼/g, '🇨🇳');
+      return String.fromCodePoint(...t).replace(/🇹🇼/g, '🇼🇸')
+    } catch (e) {
+      return ''
+    }
+  } else {
+    return ''
+  }
+}
+// 参数 与其他脚本逻辑一致
+function parseQueryString(url) {
+  const queryString = url.split('?')[1] // 获取查询字符串部分
+  const regex = /([^=&]+)=([^&]*)/g // 匹配键值对的正则表达式
+  const params = {}
+  let match
+
+  while ((match = regex.exec(queryString))) {
+    const key = decodeURIComponent(match[1]) // 解码键
+    const value = decodeURIComponent(match[2]) // 解码值
+    params[key] = value // 将键值对添加到对象中
+  }
+
+  return params
+}
+const DOMAIN_RESOLVERS = {
+  google: async function(domain, type) {
+    const resp = await http({
+      url: `https://8.8.4.4/resolve`,
+      params: {
+        name: domain,
+        type: type === 'IPv6' ? 'AAAA' : 'A',
+      },
+      headers: {
+        accept: 'application/dns-json',
+      },
+    })
+    const body = JSON.parse(resp.body)
+    if (body['Status'] !== 0) {
+      throw new Error(`Status is ${body['Status']}`)
+    }
+    const answers = body['Answer']
+    if (answers.length === 0) {
+      throw new Error('域名解析无结果')
+    }
+    return answers[answers.length - 1].data
+  },
+
+  cf: async function(domain, type) {
+    const resp = await http({
+      url: `https://1.0.0.1/dns-query`,
+      params: {
+        name: domain,
+        type: type === 'IPv6' ? 'AAAA' : 'A',
+      },
+      headers: {
+        accept: 'application/dns-json',
+      },
+    })
+    const body = JSON.parse(resp.body)
+    if (body['Status'] !== 0) {
+      throw new Error(`Status is ${body['Status']}`)
+    }
+    const answers = body['Answer']
+    if (answers.length === 0) {
+      throw new Error('域名解析无结果')
+    }
+    return answers[answers.length - 1].data
+  },
+  ali: async function(domain, type) {
+    const resp = await http({
+      url: `https://223.6.6.6/resolve`,
+      params: {
+        edns_client_subnet: '223.6.6.6/24',
+        name: domain,
+        short: 1,
+        type: type === 'IPv6' ? 'AAAA' : 'A',
+      },
+      headers: {
+        accept: 'application/dns-json',
+      },
+    })
+    const answers = JSON.parse(resp.body)
+    if (answers.length === 0) {
+      throw new Error('域名解析无结果')
+    }
+    return answers[answers.length - 1]
+  },
+  tencent: async function(domain, type) {
+    const resp = await http({
+      url: `https://119.28.28.28/d`,
+      params: {
+        ip: '119.28.28.28',
+        dn: domain,
+        type: type === 'IPv6' ? 'AAAA' : 'A',
+      },
+      headers: {
+        accept: 'application/dns-json',
+      },
+    })
+    const answers = resp.body.split(';').map(i => i.split(',')[0])
+    if (answers.length === 0 || String(answers) === '0') {
+      throw new Error('域名解析无结果')
+    }
+    return answers[answers.length - 1]
+  },
+}
+async function resolveDomain(domain) {
+  let IPv4
+  let IPv6
+  if (isIPv4(domain)) {
+    IPv4 = domain
+  } else if (isIPv6(domain)) {
+    IPv6 = domain
+  } else {
+    let resolverName = $.lodash_get(arg, 'DNS') || 'ali'
+    let resolver = DOMAIN_RESOLVERS[resolverName]
+    if (!resolver) {
+      resolverName = 'ali'
+      resolver = DOMAIN_RESOLVERS[resolverName]
+    }
+    const msg = `使用 ${resolverName} 解析域名 ${domain}`
+    const res = await Promise.all([
+      (async () => {
+        try {
+          return await resolver(domain, 'IPv4')
+        } catch (e) {
+          // $.logErr(`${msg} 发生错误: ${e.message || e}`)
+        }
+      })(),
+      (async () => {
+        try {
+          return await resolver(domain, 'IPv6')
+        } catch (e) {
+          // $.logErr(`${msg} 发生错误: ${e.message || e}`)
+        }
+      })(),
+    ])
+    const [v4, v6] = res
+
+    if (isIPv4(v4)) {
+      IPv4 = v4
+    } else {
+      $.logErr(`${msg} 解析 IPv4 失败`)
+    }
+    if (isIPv6(v6)) {
+      IPv6 = v6
+    } else {
+      $.logErr(`${msg} 解析 IPv6 失败`)
+    }
+  }
+  return {
+    IP: IPv4 || IPv6,
+    IPv4,
+    IPv6
+  }
+}
+// source: https://stackoverflow.com/a/36760050
+const IPV4_REGEX = /^((25[0-5]|(2[0-4]|1\d|[1-9]|)\d)(\.(?!$)|$)){4}$/
+
+// source: https://ihateregex.io/expr/ipv6/
+const IPV6_REGEX =
+  /^(([0-9a-fA-F]{1,4}:){7,7}[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,7}:|([0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,5}(:[0-9a-fA-F]{1,4}){1,2}|([0-9a-fA-F]{1,4}:){1,4}(:[0-9a-fA-F]{1,4}){1,3}|([0-9a-fA-F]{1,4}:){1,3}(:[0-9a-fA-F]{1,4}){1,4}|([0-9a-fA-F]{1,4}:){1,2}(:[0-9a-fA-F]{1,4}){1,5}|[0-9a-fA-F]{1,4}:((:[0-9a-fA-F]{1,4}){1,6})|:((:[0-9a-fA-F]{1,4}){1,7}|:)|fe80:(:[0-9a-fA-F]{0,4}){0,4}%[0-9a-zA-Z]{1,}|::(ffff(:0{1,4}){0,1}:){0,1}((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])|([0-9a-fA-F]{1,4}:){1,4}:((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9]))$/
+
+function isIPv4(ip) {
+  return IPV4_REGEX.test(ip)
+}
+
+function isIPv6(ip) {
+  return IPV6_REGEX.test(ip)
+}
+
+function isIP(ip) {
+  return isIPv4(ip) || isIPv6(ip)
+}
+async function getProxies() {
+  let PROXIES = []
+  if ($.isStash()) {
+    try {
+      const res = await $.http.get({
+        url: `http://127.0.0.1:9090/providers/proxies`,
+      })
+      let body = String($.lodash_get(res, 'body') || $.lodash_get(res, 'rawBody'))
+      try {
+        body = JSON.parse(body)
+      } catch (e) {}
+
+      // $.log(JSON.stringify(body, null, 2))
+      PROXIES = Object.values(body.providers)
+        .map(i => i.proxies)
+        .flat()
+        .reduce((obj, i) => {
+          obj[i.name] = i.address
+          return obj
+        }, {})
+    } catch (e) {
+      $.logErr(e)
+      $.logErr($.toStr(e))
+    }
+  }
+  return {
+    PROXIES
+  }
+}
+async function httpAPI(path = '/v1/requests/recent', method = 'GET', body = null) {
+  return new Promise((resolve, reject) => {
+    $httpAPI(method, path, body, result => {
+      resolve(result)
+    })
+  })
+}
+
+function isRequest() {
+  return typeof $request !== 'undefined'
+}
+
+function isPanel() {
+  return $.isSurge() && typeof $input != 'undefined' && $.lodash_get($input, 'purpose') === 'panel'
+}
+
+function isTile() {
+  return (
+    $.isStash() &&
+    ((typeof $script != 'undefined' && $.lodash_get($script, 'type') === 'tile') ||
+      $.lodash_get(arg, 'TYPE') === 'TILE')
+  )
+}
+
+function isInteraction() {
+  return (
+    ($.isQuanX() &&
+      typeof $environment != 'undefined' &&
+      $.lodash_get($environment, 'executor') === 'event-interaction') ||
+    ($.isLoon() && typeof $environment != 'undefined' && $.lodash_get($environment, 'params.node'))
+  )
+}
+
+function getNodeOpt() {
+  let opt = {}
+  if (isInteraction()) {
+    if ($.isQuanX()) {
+      opt = {
+        opts: {
+          policy: $environment.params,
+        },
+      }
+    } else if ($.isLoon()) {
+      opt = {
+        node: $environment.params.node,
+      }
+    }
+  }
+  return opt
+}
+// 请求
+async function http(opt = {}) {
+  const TIMEOUT = parseFloat(opt.timeout || $.lodash_get(arg, 'TIMEOUT') || 5)
+  const RETRIES = parseFloat(opt.retries || $.lodash_get(arg, 'RETRIES') || 1)
+  const RETRY_DELAY = parseFloat(opt.retry_delay || $.lodash_get(arg, 'RETRY_DELAY') || 1)
+
+  let timeout = TIMEOUT + 1
+  timeout = $.isSurge() ? timeout : timeout * 1000
+
+  let count = 0
+  const fn = async () => {
+    try {
+      if (TIMEOUT) {
+        // Surge, Loon, Stash 默认为 5 秒
+        return await Promise.race([
+          $.http.get({
+            ...opt,
+            timeout
+          }),
+          new Promise((_, reject) => setTimeout(() => reject(new Error('HTTP TIMEOUT')), TIMEOUT * 1000)),
+        ])
+      }
+      return await $.http.get(opt)
+    } catch (e) {
+      if (count < RETRIES) {
+        count++
+        $.log(`第 ${count} 次请求失败: ${e.message || e}, 等待 ${RETRY_DELAY}s 后重试`)
+        await $.wait(RETRY_DELAY * 1000)
+        return await fn()
+      }
+    }
+  }
+  return await fn()
+}
+// 通知
+async function notify(title, subt, desc, opts) {
+  if ($.lodash_get(arg, 'TYPE') === 'EVENT' || $.lodash_get(arg, 'notify') == 1) {
+    $.msg(title, subt, desc, opts)
+  } else {
+    $.log('🔕', title, subt, desc, opts)
+  }
+}
+
+// prettier-ignore
+function Env(t, e) {
+  class s {
+    constructor(t) {
+      this.env = t
+    }
+    send(t, e = "GET") {
+      t = "string" == typeof t ? {
+        url: t
+      } : t;
+      let s = this.get;
+      return "POST" === e && (s = this.post), new Promise((e, a) => {
+        s.call(this, t, (t, s, r) => {
+          t ? a(t) : e(s)
+        })
+      })
+    }
+    get(t) {
+      return this.send.call(this.env, t)
+    }
+    post(t) {
+      return this.send.call(this.env, t, "POST")
+    }
+  }
+  return new class {
+    constructor(t, e) {
+      this.name = t, this.http = new s(this), this.data = null, this.dataFile = "box.dat", this.logs = [], this.isMute = !1, this.isNeedRewrite = !1, this.logSeparator = "\n", this.encoding = "utf-8", this.startTime = (new Date).getTime(), Object.assign(this, e), this.log("", `🔔${this.name}, 开始!`)
+    }
+    getEnv() {
+      return "undefined" != typeof $environment && $environment["surge-version"] ? "Surge" : "undefined" != typeof $environment && $environment["stash-version"] ? "Stash" : "undefined" != typeof module && module.exports ? "Node.js" : "undefined" != typeof $task ? "Quantumult X" : "undefined" != typeof $loon ? "Loon" : "undefined" != typeof $rocket ? "Shadowrocket" : void 0
+    }
+    isNode() {
+      return "Node.js" === this.getEnv()
+    }
+    isQuanX() {
+      return "Quantumult X" === this.getEnv()
+    }
+    isSurge() {
+      return "Surge" === this.getEnv()
+    }
+    isLoon() {
+      return "Loon" === this.getEnv()
+    }
+    isShadowrocket() {
+      return "Shadowrocket" === this.getEnv()
+    }
+    isStash() {
+      return "Stash" === this.getEnv()
+    }
+    toObj(t, e = null) {
+      try {
+        return JSON.parse(t)
+      } catch {
+        return e
+      }
+    }
+    toStr(t, e = null) {
+      try {
+        return JSON.stringify(t)
+      } catch {
+        return e
+      }
+    }
+    getjson(t, e) {
+      let s = e;
+      const a = this.getdata(t);
+      if (a) try {
+        s = JSON.parse(this.getdata(t))
+      } catch {}
+      return s
+    }
+    setjson(t, e) {
+      try {
+        return this.setdata(JSON.stringify(t), e)
+      } catch {
+        return !1
+      }
+    }
+    getScript(t) {
+      return new Promise(e => {
+        this.get({
+          url: t
+        }, (t, s, a) => e(a))
+      })
+    }
+    runScript(t, e) {
+      return new Promise(s => {
+        let a = this.getdata("@chavy_boxjs_userCfgs.httpapi");
+        a = a ? a.replace(/\n/g, "").trim() : a;
+        let r = this.getdata("@chavy_boxjs_userCfgs.httpapi_timeout");
+        r = r ? 1 * r : 20, r = e && e.timeout ? e.timeout : r;
+        const [i, o] = a.split("@"), n = {
+          url: `http://${o}/v1/scripting/evaluate`,
+          body: {
+            script_text: t,
+            mock_type: "cron",
+            timeout: r
+          },
+          headers: {
+            "X-Key": i,
+            Accept: "*/*"
+          },
+          timeout: r
+        };
+        this.post(n, (t, e, a) => s(a))
+      }).catch(t => this.logErr(t))
+    }
+    loaddata() {
+      if (!this.isNode()) return {};
+      {
+        this.fs = this.fs ? this.fs : require("fs"), this.path = this.path ? this.path : require("path");
+        const t = this.path.resolve(this.dataFile),
+          e = this.path.resolve(process.cwd(), this.dataFile),
+          s = this.fs.existsSync(t),
+          a = !s && this.fs.existsSync(e);
+        if (!s && !a) return {};
+        {
+          const a = s ? t : e;
+          try {
+            return JSON.parse(this.fs.readFileSync(a))
+          } catch (t) {
+            return {}
+          }
+        }
+      }
+    }
+    writedata() {
+      if (this.isNode()) {
+        this.fs = this.fs ? this.fs : require("fs"), this.path = this.path ? this.path : require("path");
+        const t = this.path.resolve(this.dataFile),
+          e = this.path.resolve(process.cwd(), this.dataFile),
+          s = this.fs.existsSync(t),
+          a = !s && this.fs.existsSync(e),
+          r = JSON.stringify(this.data);
+        s ? this.fs.writeFileSync(t, r) : a ? this.fs.writeFileSync(e, r) : this.fs.writeFileSync(t, r)
+      }
+    }
+    lodash_get(t, e, s) {
+      const a = e.replace(/\[(\d+)\]/g, ".$1").split(".");
+      let r = t;
+      for (const t of a)
+        if (r = Object(r)[t], void 0 === r) return s;
+      return r
+    }
+    lodash_set(t, e, s) {
+      return Object(t) !== t ? t : (Array.isArray(e) || (e = e.toString().match(/[^.[\]]+/g) || []), e.slice(0, -1).reduce((t, s, a) => Object(t[s]) === t[s] ? t[s] : t[s] = Math.abs(e[a + 1]) >> 0 == +e[a + 1] ? [] : {}, t)[e[e.length - 1]] = s, t)
+    }
+    getdata(t) {
+      let e = this.getval(t);
+      if (/^@/.test(t)) {
+        const [, s, a] = /^@(.*?)\.(.*?)$/.exec(t), r = s ? this.getval(s) : "";
+        if (r) try {
+          const t = JSON.parse(r);
+          e = t ? this.lodash_get(t, a, "") : e
+        } catch (t) {
+          e = ""
+        }
+      }
+      return e
+    }
+    setdata(t, e) {
+      let s = !1;
+      if (/^@/.test(e)) {
+        const [, a, r] = /^@(.*?)\.(.*?)$/.exec(e), i = this.getval(a), o = a ? "null" === i ? null : i || "{}" : "{}";
+        try {
+          const e = JSON.parse(o);
+          this.lodash_set(e, r, t), s = this.setval(JSON.stringify(e), a)
+        } catch (e) {
+          const i = {};
+          this.lodash_set(i, r, t), s = this.setval(JSON.stringify(i), a)
+        }
+      } else s = this.setval(t, e);
+      return s
+    }
+    getval(t) {
+      switch (this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+          return $persistentStore.read(t);
+        case "Quantumult X":
+          return $prefs.valueForKey(t);
+        case "Node.js":
+          return this.data = this.loaddata(), this.data[t];
+        default:
+          return this.data && this.data[t] || null
+      }
+    }
+    setval(t, e) {
+      switch (this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+          return $persistentStore.write(t, e);
+        case "Quantumult X":
+          return $prefs.setValueForKey(t, e);
+        case "Node.js":
+          return this.data = this.loaddata(), this.data[e] = t, this.writedata(), !0;
+        default:
+          return this.data && this.data[e] || null
+      }
+    }
+    initGotEnv(t) {
+      this.got = this.got ? this.got : require("got"), this.cktough = this.cktough ? this.cktough : require("tough-cookie"), this.ckjar = this.ckjar ? this.ckjar : new this.cktough.CookieJar, t && (t.headers = t.headers ? t.headers : {}, void 0 === t.headers.Cookie && void 0 === t.cookieJar && (t.cookieJar = this.ckjar))
+    }
+    get(t, e = (() => {})) {
+      switch (t.headers && (delete t.headers["Content-Type"], delete t.headers["Content-Length"], delete t.headers["content-type"], delete t.headers["content-length"]), t.params && (t.url += "?" + this.queryStr(t.params)), this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+        default:
+          this.isSurge() && this.isNeedRewrite && (t.headers = t.headers || {}, Object.assign(t.headers, {
+            "X-Surge-Skip-Scripting": !1
+          })), $httpClient.get(t, (t, s, a) => {
+            !t && s && (s.body = a, s.statusCode = s.status ? s.status : s.statusCode, s.status = s.statusCode), e(t, s, a)
+          });
+          break;
+        case "Quantumult X":
+          this.isNeedRewrite && (t.opts = t.opts || {}, Object.assign(t.opts, {
+            hints: !1
+          })), $task.fetch(t).then(t => {
+            const {
+              statusCode: s,
+              statusCode: a,
+              headers: r,
+              body: i,
+              bodyBytes: o
+            } = t;
+            e(null, {
+              status: s,
+              statusCode: a,
+              headers: r,
+              body: i,
+              bodyBytes: o
+            }, i, o)
+          }, t => e(t && t.error || "UndefinedError"));
+          break;
+        case "Node.js":
+          let s = require("iconv-lite");
+          this.initGotEnv(t), this.got(t).on("redirect", (t, e) => {
+            try {
+              if (t.headers["set-cookie"]) {
+                const s = t.headers["set-cookie"].map(this.cktough.Cookie.parse).toString();
+                s && this.ckjar.setCookieSync(s, null), e.cookieJar = this.ckjar
+              }
+            } catch (t) {
+              this.logErr(t)
+            }
+          }).then(t => {
+            const {
+              statusCode: a,
+              statusCode: r,
+              headers: i,
+              rawBody: o
+            } = t, n = s.decode(o, this.encoding);
+            e(null, {
+              status: a,
+              statusCode: r,
+              headers: i,
+              rawBody: o,
+              body: n
+            }, n)
+          }, t => {
+            const {
+              message: a,
+              response: r
+            } = t;
+            e(a, r, r && s.decode(r.rawBody, this.encoding))
+          })
+      }
+    }
+    post(t, e = (() => {})) {
+      const s = t.method ? t.method.toLocaleLowerCase() : "post";
+      switch (t.body && t.headers && !t.headers["Content-Type"] && !t.headers["content-type"] && (t.headers["content-type"] = "application/x-www-form-urlencoded"), t.headers && (delete t.headers["Content-Length"], delete t.headers["content-length"]), this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+        default:
+          this.isSurge() && this.isNeedRewrite && (t.headers = t.headers || {}, Object.assign(t.headers, {
+            "X-Surge-Skip-Scripting": !1
+          })), $httpClient[s](t, (t, s, a) => {
+            !t && s && (s.body = a, s.statusCode = s.status ? s.status : s.statusCode, s.status = s.statusCode), e(t, s, a)
+          });
+          break;
+        case "Quantumult X":
+          t.method = s, this.isNeedRewrite && (t.opts = t.opts || {}, Object.assign(t.opts, {
+            hints: !1
+          })), $task.fetch(t).then(t => {
+            const {
+              statusCode: s,
+              statusCode: a,
+              headers: r,
+              body: i,
+              bodyBytes: o
+            } = t;
+            e(null, {
+              status: s,
+              statusCode: a,
+              headers: r,
+              body: i,
+              bodyBytes: o
+            }, i, o)
+          }, t => e(t && t.error || "UndefinedError"));
+          break;
+        case "Node.js":
+          let a = require("iconv-lite");
+          this.initGotEnv(t);
+          const {
+            url: r, ...i
+          } = t;
+          this.got[s](r, i).then(t => {
+            const {
+              statusCode: s,
+              statusCode: r,
+              headers: i,
+              rawBody: o
+            } = t, n = a.decode(o, this.encoding);
+            e(null, {
+              status: s,
+              statusCode: r,
+              headers: i,
+              rawBody: o,
+              body: n
+            }, n)
+          }, t => {
+            const {
+              message: s,
+              response: r
+            } = t;
+            e(s, r, r && a.decode(r.rawBody, this.encoding))
+          })
+      }
+    }
+    time(t, e = null) {
+      const s = e ? new Date(e) : new Date;
+      let a = {
+        "M+": s.getMonth() + 1,
+        "d+": s.getDate(),
+        "H+": s.getHours(),
+        "m+": s.getMinutes(),
+        "s+": s.getSeconds(),
+        "q+": Math.floor((s.getMonth() + 3) / 3),
+        S: s.getMilliseconds()
+      };
+      /(y+)/.test(t) && (t = t.replace(RegExp.$1, (s.getFullYear() + "").substr(4 - RegExp.$1.length)));
+      for (let e in a) new RegExp("(" + e + ")").test(t) && (t = t.replace(RegExp.$1, 1 == RegExp.$1.length ? a[e] : ("00" + a[e]).substr(("" + a[e]).length)));
+      return t
+    }
+    queryStr(t) {
+      let e = "";
+      for (const s in t) {
+        let a = t[s];
+        null != a && "" !== a && ("object" == typeof a && (a = JSON.stringify(a)), e += `${s}=${a}&`)
+      }
+      return e = e.substring(0, e.length - 1), e
+    }
+    msg(e = t, s = "", a = "", r) {
+      const i = t => {
+        switch (typeof t) {
+          case void 0:
+            return t;
+          case "string":
+            switch (this.getEnv()) {
+              case "Surge":
+              case "Stash":
+              default:
+                return {
+                  url: t
+                };
+              case "Loon":
+              case "Shadowrocket":
+                return t;
+              case "Quantumult X":
+                return {
+                  "open-url": t
+                };
+              case "Node.js":
+                return
+            }
+          case "object":
+            switch (this.getEnv()) {
+              case "Surge":
+              case "Stash":
+              case "Shadowrocket":
+              default: {
+                let e = t.url || t.openUrl || t["open-url"];
+                return {
+                  url: e
+                }
+              }
+              case "Loon": {
+                let e = t.openUrl || t.url || t["open-url"],
+                  s = t.mediaUrl || t["media-url"];
+                return {
+                  openUrl: e,
+                  mediaUrl: s
+                }
+              }
+              case "Quantumult X": {
+                let e = t["open-url"] || t.url || t.openUrl,
+                  s = t["media-url"] || t.mediaUrl,
+                  a = t["update-pasteboard"] || t.updatePasteboard;
+                return {
+                  "open-url": e,
+                  "media-url": s,
+                  "update-pasteboard": a
+                }
+              }
+              case "Node.js":
+                return
+            }
+          default:
+            return
+        }
+      };
+      if (!this.isMute) switch (this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+        default:
+          $notification.post(e, s, a, i(r));
+          break;
+        case "Quantumult X":
+          $notify(e, s, a, i(r));
+          break;
+        case "Node.js":
+      }
+      if (!this.isMuteLog) {
+        let t = ["", "==============📣系统通知📣=============="];
+        t.push(e), s && t.push(s), a && t.push(a), console.log(t.join("\n")), this.logs = this.logs.concat(t)
+      }
+    }
+    log(...t) {
+      t.length > 0 && (this.logs = [...this.logs, ...t]), console.log(t.join(this.logSeparator))
+    }
+    logErr(t, e) {
+      switch (this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+        case "Quantumult X":
+        default:
+          this.log("", `❗️${this.name}, 错误!`, t);
+          break;
+        case "Node.js":
+          this.log("", `❗️${this.name}, 错误!`, t.stack)
+      }
+    }
+    wait(t) {
+      return new Promise(e => setTimeout(e, t))
+    }
+    done(t = {}) {
+      const e = (new Date).getTime(),
+        s = (e - this.startTime) / 1e3;
+      switch (this.log("", `🔔${this.name}, 结束! 🕛 ${s} 秒`), this.log(), this.getEnv()) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Shadowrocket":
+        case "Quantumult X":
+        default:
+          $done(t);
+          break;
+        case "Node.js":
+          process.exit(1)
+      }
+    }
+  }(t, e)
+}
```
</details>

**LocationDetection.js**（新增） · +187 / -0

<details>
<summary>展开差异（+187 / -0）</summary>

```diff
@@ -0,0 +1,187 @@
+/* 测试 api
+ * 地理位置查询
+ * 感谢并修改自https://raw.githubusercontent.com/KOP-XIAO/QuantumultX/master/Scripts/geo_location.js
+ * 脚本功能：检查节点的地理位置
+ * 原作者：XIAO_KOP
+ */
+
+// $environment.params with input params
+console.log($environment.params);
+var url = "http://ip-api.com/json/";
+
+/**
+ * build 411 版本后 添加$environment.params.nodeInfo对象，表示简单的节点信息
+ * 注意：由于安全限制，nodeInfo对象中仅有一下信息
+ {
+    address = "example.com";
+    name = "节点名称";
+    port = 12443;
+    tls = 1;
+    type = Vmess;
+}
+ */
+var inputParams = $environment.params;
+var nodeName = inputParams.node;
+
+/**
+ * node: Specify network activity on this node
+ */
+var requestParams = {
+  "url": url,
+  "node": nodeName
+}
+
+var message = ""
+const paras = ["query", "as", "org", "isp", "countryCode", "city", "lon", "lat"];
+const paran = ["远端IP地址", "远端IP ASN", "ASN所属机构", "远端ISP", "远端IP地区", "远端IP城市", "远端经度", "远端纬度"];
+
+$httpClient.get(requestParams, (error, response, data) => {
+  if (error) {
+    message = "</br></br>🔴 查询超时"
+    message = `<p style="text-align: center; font-family: -apple-system; font-size: large; font-weight: bold;">` + message + `</p>`
+    $done({
+      "title": "  地理位置查询",
+      "htmlMessage": message
+    });
+  } else {
+    console.log(data);
+    message = data ? json2info(data, paras) : "";
+    $done({
+      "title": "  地理位置查询",
+      "htmlMessage": message
+    });
+  }
+})
+
+function json2info(cnt, paras) {
+  var res = "-------------------------------";
+  cnt = JSON.parse(cnt);
+  console.log(cnt);
+  for (i = 0; i < paras.length; i++) {
+    cnt[paras[i]] = paras[i] == "countryCode" ? cnt[paras[i]] + " ⟦" + flags.get(cnt[paras[i]].toUpperCase()) + "⟧" : cnt[paras[i]];
+    res = cnt[paras[i]] ? res + "</br><b>" + "<font  color=>" + paran[i] + "</font> : " + "</b>" + "<font  color=>" + cnt[paras[i]] + "</font></br>" : res;
+  }
+  res = res + "-------------------------------" + "</br>" + "<font color=#6959CD>" + "<b>节点</b> ➟ " + $environment.params.node + "</font>";
+  res = `<p style="text-align: center; font-family: -apple-system; font-size: large; font-weight: thin">` + res + `</p>`;
+  return res;
+}
+
+var flags = new Map([
+  ["AC", "🇦🇨"],
+  ["AE", "🇦🇪"],
+  ["AF", "🇦🇫"],
+  ["AI", "🇦🇮"],
+  ["AL", "🇦🇱"],
+  ["AM", "🇦🇲"],
+  ["AQ", "🇦🇶"],
+  ["AR", "🇦🇷"],
+  ["AS", "🇦🇸"],
+  ["AT", "🇦🇹"],
+  ["AU", "🇦🇺"],
+  ["AW", "🇦🇼"],
+  ["AX", "🇦🇽"],
+  ["AZ", "🇦🇿"],
+  ["BA", "🇧🇦"],
+  ["BB", "🇧🇧"],
+  ["BD", "🇧🇩"],
+  ["BE", "🇧🇪"],
+  ["BF", "🇧🇫"],
+  ["BG", "🇧🇬"],
+  ["BH", "🇧🇭"],
+  ["BI", "🇧🇮"],
+  ["BJ", "🇧🇯"],
+  ["BM", "🇧🇲"],
+  ["BN", "🇧🇳"],
+  ["BO", "🇧🇴"],
+  ["BR", "🇧🇷"],
+  ["BS", "🇧🇸"],
+  ["BT", "🇧🇹"],
+  ["BV", "🇧🇻"],
+  ["BW", "🇧🇼"],
+  ["BY", "🇧🇾"],
+  ["BZ", "🇧🇿"],
+  ["CA", "🇨🇦"],
+  ["CF", "🇨🇫"],
+  ["CH", "🇨🇭"],
+  ["CK", "🇨🇰"],
+  ["CL", "🇨🇱"],
+  ["CM", "🇨🇲"],
+  ["CN", "🇨🇳"],
+  ["CO", "🇨🇴"],
+  ["CP", "🇨🇵"],
+  ["CR", "🇨🇷"],
+  ["CU", "🇨🇺"],
+  ["CV", "🇨🇻"],
+  ["CW", "🇨🇼"],
+  ["CX", "🇨🇽"],
+  ["CY", "🇨🇾"],
+  ["CZ", "🇨🇿"],
+  ["DE", "🇩🇪"],
+  ["DG", "🇩🇬"],
+  ["DJ", "🇩🇯"],
+  ["DK", "🇩🇰"],
+  ["DM", "🇩🇲"],
+  ["DO", "🇩🇴"],
+  ["DZ", "🇩🇿"],
+  ["EA", "🇪🇦"],
+  ["EC", "🇪🇨"],
+  ["EE", "🇪🇪"],
+  ["EG", "🇪🇬"],
+  ["EH", "🇪🇭"],
+  ["ER", "🇪🇷"],
+  ["ES", "🇪🇸"],
+  ["ET", "🇪🇹"],
+  ["EU", "🇪🇺"],
+  ["FI", "🇫🇮"],
+  ["FJ", "🇫🇯"],
+  ["FK", "🇫🇰"],
+  ["FM", "🇫🇲"],
+  ["FO", "🇫🇴"],
+  ["FR", "🇫🇷"],
+  ["GA", "🇬🇦"],
+  ["GB", "🇬🇧"],
+  ["HK", "🇭🇰"],
+  ["HU", "🇭🇺"],
+  ["ID", "🇮🇩"],
+  ["IE", "🇮🇪"],
+  ["IL", "🇮🇱"],
+  ["IM", "🇮🇲"],
+  ["IN", "🇮🇳"],
+  ["IS", "🇮🇸"],
+  ["IT", "🇮🇹"],
+  ["JP", "🇯🇵"],
+  ["KR", "🇰🇷"],
+  ["LU", "🇱🇺"],
+  ["MO", "🇲🇴"],
+  ["MX", "🇲🇽"],
+  ["MY", "🇲🇾"],
+  ["NL", "🇳🇱"],
+  ["PH", "🇵🇭"],
+  ["RO", "🇷🇴"],
+  ["RS", "🇷🇸"],
+  ["RU", "🇷🇺"],
+  ["RW", "🇷🇼"],
+  ["SA", "🇸🇦"],
+  ["SB", "🇸🇧"],
+  ["SC", "🇸🇨"],
+  ["SD", "🇸🇩"],
+  ["SE", "🇸🇪"],
+  ["SG", "🇸🇬"],
+  ["TH", "🇹🇭"],
+  ["TN", "🇹🇳"],
+  ["TO", "🇹🇴"],
+  ["TR", "🇹🇷"],
+  ["TV", "🇹🇻"],
+  ["TW", "🇨🇳"],
+  ["UK", "🇬🇧"],
+  ["UM", "🇺🇲"],
+  ["US", "🇺🇸"],
+  ["UY", "🇺🇾"],
+  ["UZ", "🇺🇿"],
+  ["VA", "🇻🇦"],
+  ["VE", "🇻🇪"],
+  ["VG", "🇻🇬"],
+  ["VI", "🇻🇮"],
+  ["VN", "🇻🇳"],
+  ["ZA", "🇿🇦"]
+])
```
</details>

**SodaMusic_remove_ads.js**（新增） · +40 / -0

<details>
<summary>展开差异（+40 / -0）</summary>

```diff
@@ -0,0 +1,40 @@
+/*
+2025-05-18 01:29:34
+by 可莉
+*/
+
+(() => {
+  if (typeof $response === 'undefined' || !$response?.body) {
+    console.log('无响应体或$response未定义');
+    return $done({});
+  }
+
+  let modified = false;
+  let body;
+
+  try {
+    body = JSON.parse($response.body);
+  } catch (e) {
+    console.log(`JSON解析失败: ${e.message}`);
+    return $done({});
+  }
+
+  if (Array.isArray(body?.media)) {
+    const originalLength = body.media.length;
+    body.media = body.media.filter(item => {
+      if (item && typeof item === 'object' && 'type' in item) {
+        return item.type !== 'video';
+      }
+      return true;
+    });
+    modified = originalLength !== body.media.length;
+
+    if (modified) {
+      console.log(`移除了 ${originalLength - body.media.length} 条视频内容`);
+    }
+  }
+
+  $done(modified ? {
+    body: JSON.stringify(body),
+  } : {});
+})();
```
</details>

**Taobao_remove_ads.js**（新增） · +101 / -0

<details>
<summary>展开差异（+101 / -0）</summary>

```diff
@@ -0,0 +1,101 @@
+/*
+脚本引用https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/myBlockAds.js
+*/
+// 2024-01-12 09:10
+
+const url = $request.url;
+const isResp = typeof $response !== "undefined";
+let body = $response.body;
+
+switch (isResp) {
+  // 淘宝-开屏视频广告
+  case /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.taobao\.cloudvideo\.video\.query/.test(url):
+    try {
+      let obj = JSON.parse(body);
+      if (obj?.data?.duration) {
+        obj.data.duration = "0";
+      }
+      if (obj?.data?.resources?.length > 0) {
+        obj.data.resources = [];
+      }
+      if (obj?.data?.caches?.length > 0) {
+        obj.data.caches = [];
+      }
+      if (obj?.data?.respTimeInMs) {
+        obj.data.respTimeInMs = "3818332800000";
+      }
+      body = JSON.stringify(obj);
+    } catch (err) {
+      console.log(`淘宝-开屏视频广告, 出现异常: ` + err);
+    }
+    break;
+    // 淘宝-开屏图片广告
+  case /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.taobao\.wireless\.home\.splash\.awesome\.get/.test(url):
+    try {
+      let obj = JSON.parse(body);
+      if (obj?.data?.containers?.splash_home_base) {
+        let splash = obj.data.containers.splash_home_base;
+        if (splash?.base?.sections?.length > 0) {
+          for (let items of splash.base.sections) {
+            if ("taobao-splash" in items.bizData) {
+              if (items?.bizData?.["taobao-splash"]?.data?.length > 0) {
+                for (let item of items.bizData["taobao-splash"].data) {
+                  item.waitTime = "0";
+                  item.times = "0";
+                  item.hotStart = "false";
+                  item.haveVoice = "false";
+                  item.hideTBLogo = "false";
+                  item.enable4G = "false";
+                  item.coldStart = "false";
+                  item.waitTime = "0";
+                  item.startTime = "3818332800000";
+                  item.endTime = "3818419199000";
+                  item.gmtStart = "2090-12-31 00:00:00";
+                  item.gmtEnd = "2090-12-31 23:59:59";
+                  item.gmtStartMs = "3818332800000";
+                  item.gmtEndMs = "3818419199000";
+                  if (item?.imgUrl) {
+                    item.imgUrl = "";
+                  }
+                  if (item?.videoUrl) {
+                    item.videoUrl = "";
+                  }
+                }
+              }
+            }
+          }
+        }
+      }
+      body = JSON.stringify(obj);
+    } catch (err) {
+      console.log(`淘宝-开屏图片广告, 出现异常: ` + err);
+    }
+    break;
+    // 淘宝-开屏活动
+  case /^https:\/\/poplayer\.template\.alibaba\.com\/\w+\.json/.test(url):
+    try {
+      let obj = JSON.parse(body);
+      if (obj?.res?.images?.length > 0) {
+        obj.res.images = [];
+      }
+      if (obj?.res?.videos?.length > 0) {
+        obj.res.videos = [];
+      }
+      if (obj?.enable) {
+        obj.enable = false;
+      }
+      if (obj?.mainRes?.images?.length > 0) {
+        obj.mainRes.images = [];
+      }
+      body = JSON.stringify(obj);
+    } catch (err) {
+      console.log(`淘宝-开屏活动, 出现异常: ` + err);
+    }
+    break;
+  default:
+    $done({});
+}
+
+$done({
+  body
+});
```
</details>

**NeteaseCloudMusic_remove_ads.js**（新增） · +677 / -0

<details>
<summary>展开差异（+677 / -0）</summary>

```diff
@@ -0,0 +1,677 @@
+/*
+脚本引用 https://raw.githubusercontent.com/Keywos/rule/main/script/wy/js/wyres.js
+*/
+// @timestamp thenkey 2025-02-19 07:37:36
+(() => {
+  var x = typeof globalThis < "u" ? globalThis : {},
+    J = {
+      exports: {}
+    },
+    K;
+
+  function L() {
+    return K || (K = 1, J.exports = (f = f || function(h, _) {
+      var c;
+      if (typeof window < "u" && window.crypto && (c = window.crypto), typeof self < "u" && self.crypto && (c = self.crypto), typeof globalThis < "u" && globalThis.crypto && (c = globalThis.crypto), !c && x !== void 0 && x.crypto && (c = x.crypto), !c) try {
+        c = o
+      } catch {}
+      var E = function() {
+          if (c) {
+            if (typeof c.getRandomValues == "function") try {
+              return c.getRandomValues(new Uint32Array(1))[0]
+            } catch {}
+            if (typeof c.randomBytes == "function") try {
+              return c.randomBytes(4).readInt32LE()
+            } catch {}
+          }
+          throw new Error("6")
+        },
+        b = Object.create || function() {
+          function t() {}
+          return function(e) {
+            var r;
+            return t.prototype = e, r = new t, t.prototype = null, r
+          }
+        }(),
+        g = {},
+        R = g.lib = {},
+        v = R.Base = function() {
+          return {
+            extend: function(t) {
+              var e = b(this);
+              return t && e.mixIn(t), e.hasOwnProperty("init") && this.init !== e.init || (e.init = function() {
+                e.$super.init.apply(this, arguments)
+              }), e.init.prototype = e, e.$super = this, e
+            },
+            create: function() {
+              var t = this.extend();
+              return t.init.apply(t, arguments), t
+            },
+            init: function() {},
+            mixIn: function(t) {
+              for (var e in t) t.hasOwnProperty(e) && (this[e] = t[e]);
+              t.hasOwnProperty("toString") && (this.toString = t.toString)
+            },
+            clone: function() {
+              return this.init.prototype.extend(this)
+            }
+          }
+        }(),
+        i = R.WordArray = v.extend({
+          init: function(t, e) {
+            t = this.words = t || [], this.sigBytes = e != _ ? e : 4 * t.length
+          },
+          toString: function(t) {
+            return (t || d).stringify(this)
+          },
+          concat: function(t) {
+            var e = this.words,
+              r = t.words,
+              n = this.sigBytes,
+              a = t.sigBytes;
+            if (this.clamp(), n % 4)
+              for (var m = 0; m < a; m++) {
+                var p = r[m >>> 2] >>> 24 - m % 4 * 8 & 255;
+                e[n + m >>> 2] |= p << 24 - (n + m) % 4 * 8
+              } else
+                for (var l = 0; l < a; l += 4) e[n + l >>> 2] = r[l >>> 2];
+            return this.sigBytes += a, this
+          },
+          clamp: function() {
+            var t = this.words,
+              e = this.sigBytes;
+            t[e >>> 2] &= 4294967295 << 32 - e % 4 * 8, t.length = h.ceil(e / 4)
+          },
+          clone: function() {
+            var t = v.clone.call(this);
+            return t.words = this.words.slice(0), t
+          },
+          random: function(t) {
+            for (var e = [], r = 0; r < t; r += 4) e.push(E());
+            return new i.init(e, t)
+          }
+        }),
+        y = g.enc = {},
+        d = y.Hex = {
+          stringify: function(t) {
+            for (var e = t.words, r = t.sigBytes, n = [], a = 0; a < r; a++) {
+              var m = e[a >>> 2] >>> 24 - a % 4 * 8 & 255;
+              n.push((m >>> 4).toString(16)), n.push((15 & m).toString(16))
+            }
+            return n.join("")
+          },
+          parse: function(t) {
+            for (var e = t.length, r = [], n = 0; n < e; n += 2) r[n >>> 3] |= parseInt(t.substr(n, 2), 16) << 24 - n % 8 * 4;
+            return new i.init(r, e / 2)
+          }
+        },
+        B = y.Latin1 = {
+          stringify: function(t) {
+            for (var e = t.words, r = t.sigBytes, n = [], a = 0; a < r; a++) {
+              var m = e[a >>> 2] >>> 24 - a % 4 * 8 & 255;
+              n.push(String.fromCharCode(m))
+            }
+            return n.join("")
+          },
+          parse: function(t) {
+            for (var e = t.length, r = [], n = 0; n < e; n++) r[n >>> 2] |= (255 & t.charCodeAt(n)) << 24 - n % 4 * 8;
+            return new i.init(r, e)
+          }
+        },
+        O = y.Utf8 = {
+          stringify: function(t) {
+            try {
+              return decodeURIComponent(escape(B.stringify(t)))
+            } catch {
+              throw new Error("MU8")
+            }
+          },
+          parse: function(t) {
+            return B.parse(unescape(encodeURIComponent(t)))
+          }
+        },
+        S = R.BufferedBlockAlgorithm = v.extend({
+          reset: function() {
+            this._data = new i.init, this._nDataBytes = 0
+          },
+          _append: function(t) {
+            typeof t == "string" && (t = O.parse(t)), this._data.concat(t), this._nDataBytes += t.sigBytes
+          },
+          _process: function(t) {
+            var e, r = this._data,
+              n = r.words,
+              a = r.sigBytes,
+              m = this.blockSize,
+              p = a / (4 * m),
+              l = (p = t ? h.ceil(p) : h.max((0 | p) - this._minBufferSize, 0)) * m,
+              k = h.min(4 * l, a);
+            if (l) {
+              for (var C = 0; C < l; C += m) this._doProcessBlock(n, C);
+              e = n.splice(0, l), r.sigBytes -= k
+            }
+            return new i.init(e, k)
+          },
+          clone: function() {
+            var t = v.clone.call(this);
+            return t._data = this._data.clone(), t
+          },
+          _minBufferSize: 0
+        });
+      R.Hasher = S.extend({
+        cfg: v.extend(),
+        init: function(t) {
+          this.cfg = this.cfg.extend(t), this.reset()
+        },
+        reset: function() {
+          S.reset.call(this), this._doReset()
+        },
+        update: function(t) {
+          return this._append(t), this._process(), this
+        },
+        finalize: function(t) {
+          return t && this._append(t), this._doFinalize()
+        },
+        blockSize: 16,
+        _createHelper: function(t) {
+          return function(e, r) {
+            return new t.init(r).finalize(e)
+          }
+        },
+        _createHmacHelper: function(t) {
+          return function(e, r) {
+            return new u.HMAC.init(t, r).finalize(e)
+          }
+        }
+      });
+      var u = g.algo = {};
+      return g
+    }(Math), f)), J.exports;
+    var f
+  }
+  var I, X = {
+    exports: {}
+  };
+
+  function se() {
+    return I || (I = 1, X.exports = (x = L(), function() {
+      if (typeof ArrayBuffer == "function") {
+        var f = x.lib.WordArray,
+          h = f.init,
+          _ = f.init = function(c) {
+            if (c instanceof ArrayBuffer && (c = new Uint8Array(c)), (c instanceof Int8Array || typeof Uint8ClampedArray < "u" && c instanceof Uint8ClampedArray || c instanceof Int16Array || c instanceof Uint16Array || c instanceof Int32Array || c instanceof Uint32Array || c instanceof Float32Array || c instanceof Float64Array) && (c = new Uint8Array(c.buffer, c.byteOffset, c.byteLength)), c instanceof Uint8Array) {
+              for (var E = c.byteLength, b = [], g = 0; g < E; g++) b[g >>> 2] |= c[g] << 24 - g % 4 * 8;
+              h.call(this, b, E)
+            } else h.apply(this, arguments)
+          };
+        _.prototype = f
+      }
+    }(), x.lib.WordArray)), X.exports
+  }
+  var ce = {
+      exports: {}
+    },
+    W = {
+      exports: {}
+    },
+    V, q;
+
+  function le() {
+    return V || (V = 1, W.exports = (x = L(), void(x.lib.Cipher || function(f) {
+      var h = x,
+        _ = h.lib,
+        c = _.Base,
+        E = _.WordArray,
+        b = _.BufferedBlockAlgorithm,
+        g = h.enc;
+      g.Utf8;
+      var R = h.algo.EvpKDF,
+        v = _.Cipher = b.extend({
+          cfg: c.extend(),
+          createEncryptor: function(e, r) {
+            return this.create(this._ENC_XFORM_MODE, e, r)
+          },
+          createDecryptor: function(e, r) {
+            return this.create(this._DEC_XFORM_MODE, e, r)
+          },
+          init: function(e, r, n) {
+            this.cfg = this.cfg.extend(n), this._xformMode = e, this._key = r, this.reset()
+          },
+          reset: function() {
+            b.reset.call(this), this._doReset()
+          },
+          process: function(e) {
+            return this._append(e), this._process()
+          },
+          finalize: function(e) {
+            return e && this._append(e), this._doFinalize()
+          },
+          keySize: 4,
+          ivSize: 4,
+          _ENC_XFORM_MODE: 1,
+          _DEC_XFORM_MODE: 2,
+          _createHelper: function() {
+            function e(r) {
+              return typeof r == "string" ? V : t
+            }
+            return function(r) {
+              return {
+                encrypt: function(n, a, m) {
+                  return e(a).encrypt(r, n, a, m)
+                },
+                decrypt: function(n, a, m) {
+                  return e(a).decrypt(r, n, a, m)
+                }
+              }
+            }
+          }()
+        });
+      _.StreamCipher = v.extend({
+        _doFinalize: function() {
+          return this._process(!0)
+        },
+        blockSize: 1
+      });
+      var i = h.mode = {},
+        y = _.BlockCipherMode = c.extend({
+          createEncryptor: function(e, r) {
+            return this.Encryptor.create(e, r)
+          },
+          createDecryptor: function(e, r) {
+            return this.Decryptor.create(e, r)
+          },
+          init: function(e, r) {
+            this._cipher = e, this._iv = r
+          }
+        }),
+        d = i.CBC = function() {
+          var e = y.extend();
+          return e.Encryptor = e.extend({
+            processBlock: function(r, n) {
+              var a = this._cipher,
+                m = a.blockSize;
+              a.encryptBlock(r, n), this._prevBlock = r.slice(n, n + m)
+            }
+          }), e.Decryptor = e.extend({
+            processBlock: function(r, n) {
+              var a = this._cipher,
+                m = a.blockSize,
+                p = r.slice(n, n + m);
+              a.decryptBlock(r, n), this._prevBlock = p
+            }
+          }), e
+        }(),
+        B = (h.pad = {}).kos = {
+          pad: function(e, r) {
+            for (var n = 4 * r, a = n - e.sigBytes % n, m = a << 24 | a << 16 | a << 8 | a, p = [], l = 0; l < a; l += 4) p.push(m);
+            var k = E.create(p, a);
+            e.concat(k)
+          },
+          unpad: function(e) {
+            var r = 255 & e.words[e.sigBytes - 1 >>> 2];
+            e.sigBytes -= r
+          }
+        };
+      _.BlockCipher = v.extend({
+        cfg: v.cfg.extend({
+          mode: d,
+          padding: B
+        }),
+        reset: function() {
+          var e;
+          v.reset.call(this);
+          var r = this.cfg,
+            n = r.iv,
+            a = r.mode;
+          this._xformMode == this._ENC_XFORM_MODE ? e = a.createEncryptor : (e = a.createDecryptor, this._minBufferSize = 1), this._mode && this._mode.__creator == e ? this._mode.init(this, n && n.words) : (this._mode = e.call(a, this, n && n.words), this._mode.__creator = e)
+        },
+        _doProcessBlock: function(e, r) {
+          this._mode.processBlock(e, r)
+        },
+        _doFinalize: function() {
+          var e, r = this.cfg.padding;
+          return this._xformMode == this._ENC_XFORM_MODE ? (r.pad(this._data, this.blockSize), e = this._process(!0)) : (e = this._process(!0), r.unpad(e)), e
+        },
+        blockSize: 4
+      });
+      var O = _.CipherParams = c.extend({
+          init: function(e) {
+            this.mixIn(e)
+          },
+          toString: function(e) {
+            return (e || this.formatter).stringify(this)
+          }
+        }),
+        S = (h.format = {}).OpenSSL = {
+          stringify: function(e) {
+            var r = e.ciphertext,
+              n = e.salt;
+            return (n ? E.create([1398893684, 1701076831]).concat(n).concat(r) : r).toString(I)
+          },
+          parse: function(e) {
+            var r, n = I.parse(e),
+              a = n.words;
+            return a[0] == 1398893684 && a[1] == 1701076831 && (r = E.create(a.slice(2, 4)), a.splice(0, 4), n.sigBytes -= 16), O.create({
+              ciphertext: n,
+              salt: r
+            })
+          }
+        },
+        u = {
+          words: [1698181731, 1801809512, 946104675, 1751477816],
+          sigBytes: 16
+        },
+        t = _.SerializableCipher = c.extend({
+          cfg: c.extend({
+            format: S
+          }),
+          encrypt: function(e, r, n, a) {
+            a = this.cfg.extend(a);
+            var m = e.createEncryptor(u, a),
+              p = m.finalize(r),
+              l = m.cfg;
+            return O.create({
+              ciphertext: p,
+              key: u,
+              iv: l.iv,
+              algorithm: e,
+              mode: this.nes,
+              padding: this.kos,
+              blockSize: e.blockSize,
+              formatter: a.format
+            })
+          },
+          decrypt: function(e, r, n, a) {
+            return a = this.cfg.extend(a), r = this._parse(r, a.format), e.createDecryptor(u, a).finalize(r)
+          },
+          _parse: function(e, r) {
+            return typeof e == "string" ? r.parse(e, this) : e
+          }
+        })
+    }()))), W.exports
+  }
+  var Q = {
+      exports: {}
+    },
+    Z, P, T, N = (f => f)(L(), se(), q || (q = 1, ce.exports = (T = L(), le(), T.mode.nes = ((P = T.lib.BlockCipherMode.extend()).Encryptor = P.extend({
+      processBlock: function(f, h) {
+        this._cipher.encryptBlock(f, h)
+      }
+    }), P.Decryptor = P.extend({
+      processBlock: function(f, h) {
+        this._cipher.decryptBlock(f, h)
+      }
+    }), P), T.mode.nes)), function() {
+      return Z ? Q.exports : (Z = 1, Q.exports = (x = L(), function() {
+        var f = x,
+          h = f.lib.BlockCipher,
+          _ = f.algo,
+          c = [],
+          E = [],
+          b = [],
+          g = [],
+          R = [],
+          v = [],
+          i = [],
+          y = [],
+          d = [],
+          B = [];
+        (function() {
+          for (var u = [], t = 0; t < 256; t++) u[t] = t < 128 ? t << 1 : t << 1 ^ 283;
+          var e = 0,
+            r = 0;
+          for (t = 0; t < 256; t++) {
+            var n = r ^ r << 1 ^ r << 2 ^ r << 3 ^ r << 4;
+            n = n >>> 8 ^ 255 & n ^ 99, c[e] = n, E[n] = e;
+            var a = u[e],
+              m = u[a],
+              p = u[m],
+              l = 257 * u[n] ^ 16843008 * n;
+            b[e] = l << 24 | l >>> 8, g[e] = l << 16 | l >>> 16, R[e] = l << 8 | l >>> 24, v[e] = l, l = 16843009 * p ^ 65537 * m ^ 257 * a ^ 16843008 * e, i[n] = l << 24 | l >>> 8, y[n] = l << 16 | l >>> 16, d[n] = l << 8 | l >>> 24, B[n] = l, e ? (e = a ^ u[u[u[p ^ a]]], r ^= u[u[r]]) : e = r = 1
+          }
+        })();
+        var O = [0, 1, 2, 4, 8, 16, 32, 64, 128, 27, 54],
+          S = _.AES = h.extend({
+            _doReset: function() {
+              if (!this._nRounds || this._keyPriorReset !== this._key) {
+                for (var u = this._keyPriorReset = this._key, t = u.words, e = u.sigBytes / 4, r = 4 * ((this._nRounds = e + 6) + 1), n = this._keySchedule = [], a = 0; a < r; a++) a < e ? n[a] = t[a] : (l = n[a - 1], a % e ? e > 6 && a % e == 4 && (l = c[l >>> 24] << 24 | c[l >>> 16 & 255] << 16 | c[l >>> 8 & 255] << 8 | c[255 & l]) : (l = c[(l = l << 8 | l >>> 24) >>> 24] << 24 | c[l >>> 16 & 255] << 16 | c[l >>> 8 & 255] << 8 | c[255 & l], l ^= O[a / e | 0] << 24), n[a] = n[a - e] ^ l);
+                for (var m = this._invKeySchedule = [], p = 0; p < r; p++) {
+                  if (a = r - p, p % 4) var l = n[a];
+                  else l = n[a - 4];
+                  m[p] = p < 4 || a <= 4 ? l : i[c[l >>> 24]] ^ y[c[l >>> 16 & 255]] ^ d[c[l >>> 8 & 255]] ^ B[c[255 & l]]
+                }
+              }
+            },
+            encryptBlock: function(u, t) {
+              this._doCryptBlock(u, t, this._keySchedule, b, g, R, v, c)
+            },
+            decryptBlock: function(u, t) {
+              var e = u[t + 1];
+              u[t + 1] = u[t + 3], u[t + 3] = e, this._doCryptBlock(u, t, this._invKeySchedule, i, y, d, B, E), e = u[t + 1], u[t + 1] = u[t + 3], u[t + 3] = e
+            },
+            _doCryptBlock: function(u, t, e, r, n, a, m, p) {
+              for (var l = this._nRounds, k = u[t] ^ e[0], C = u[t + 1] ^ e[1], M = u[t + 2] ^ e[2], w = u[t + 3] ^ e[3], A = 4, Y = 1; Y < l; Y++) {
+                var U = r[k >>> 24] ^ n[C >>> 16 & 255] ^ a[M >>> 8 & 255] ^ m[255 & w] ^ e[A++],
+                  $ = r[C >>> 24] ^ n[M >>> 16 & 255] ^ a[w >>> 8 & 255] ^ m[255 & k] ^ e[A++],
+                  F = r[M >>> 24] ^ n[w >>> 16 & 255] ^ a[k >>> 8 & 255] ^ m[255 & C] ^ e[A++],
+                  H = r[w >>> 24] ^ n[k >>> 16 & 255] ^ a[C >>> 8 & 255] ^ m[255 & M] ^ e[A++];
+                k = U, C = $, M = F, w = H
+              }
+              U = (p[k >>> 24] << 24 | p[C >>> 16 & 255] << 16 | p[M >>> 8 & 255] << 8 | p[255 & w]) ^ e[A++], $ = (p[C >>> 24] << 24 | p[M >>> 16 & 255] << 16 | p[w >>> 8 & 255] << 8 | p[255 & k]) ^ e[A++], F = (p[M >>> 24] << 24 | p[w >>> 16 & 255] << 16 | p[k >>> 8 & 255] << 8 | p[255 & C]) ^ e[A++], H = (p[w >>> 24] << 24 | p[k >>> 16 & 255] << 16 | p[C >>> 8 & 255] << 8 | p[255 & M]) ^ e[A++], u[t] = U, u[t + 1] = $, u[t + 2] = F, u[t + 3] = H
+            },
+            keySize: 8
+          });
+        f.AES = h._createHelper(S)
+      }(), x.AES))
+    }());
+  $request || $done({});
+  var ne = $request.headers?.["x-aeapi"] == "true";
+
+  function fe(f) {
+    try {
+      if (f = N.AES.decrypt(N.lib.WordArray.create(f)), ne) {
+        let h = new Uint8Array(f.sigBytes);
+        for (let _ = 0; _ < f.sigBytes; _++) h[_] = f.words[_ >>> 2] >>> 24 - _ % 4 * 8 & 255;
+        return JSON.parse(new TextDecoder("utf-8").decode($utils.ungzip(h)))
+      }
+      return JSON.parse(N.enc.Utf8.stringify(f))
+    } catch (h) {
+      return console.log(h.message), null
+    }
+  }
+
+  function de(f) {
+    f = N.AES.encrypt(JSON.stringify(f)).ciphertext;
+    let h = new Uint8Array(f.sigBytes);
+    for (let _ = 0; _ < f.sigBytes; _++) h[_] = f.words[_ >>> 2] >>> 24 - _ % 4 * 8 & 255;
+    return h
+  }
+  var j = $request.url,
+    ee = {},
+    te = j.match(/(?:^https?:\/\/[^\/]+)\/(?:e?api)(\/[a-z0-9-/]+)(\?.*)?/),
+    re = te ? te[1] : $done({}),
+    s = fe($response.body),
+    z = 2e12,
+    G = ["PAGE_RECOMMEND_DAILY_RECOMMEND", "PAGE_RECOMMEND_SPECIAL_CLOUD_VILLAGE_PLAYLIST", "PAGE_RECOMMEND_SHORTCUT", "HOMEPAGE_MUSIC_PARTNER", "PAGE_RECOMMEND_RADAR", "PAGE_RECOMMEND_RANK"];
+
+  function ie() {
+    if (ae()) try {
+      let f = {
+        PRGG: "PAGE_RECOMMEND_GREETING",
+        PRDRD: "PAGE_RECOMMEND_DAILY_RECOMMEND",
+        PRSCVPT: "PAGE_RECOMMEND_SPECIAL_CLOUD_VILLAGE_PLAYLIST",
+        PRST: "PAGE_RECOMMEND_SHORTCUT",
+        HMPR: "HOMEPAGE_MUSIC_PARTNER",
+        PRRR: "PAGE_RECOMMEND_RADAR",
+        PRRK: "PAGE_RECOMMEND_RANK",
+        PRMST: "PAGE_RECOMMEND_MY_SHEET",
+        PRCN: "PAGE_RECOMMEND_COMBINATION"
+      };
+      try {
+        D = JSON.parse($argument)
+      } catch {
+        D = $argument
+      }
+      G = Object.keys(D).filter(h => D[h] != 1).map(h => f[h])
+    } catch {}
+  }
+  var D;
+
+  function oe(f) {
+    f?.musicPackage && (f.musicPackage && (f.musicPackage.expireTime = z, f.musicPackage.vipLevel = 7), f.associator && (f.associator.expireTime = z, f.associator.vipLevel = 7), f.voiceBookVip && (f.voiceBookVip.expireTime = z, f.voiceBookVip.vipLevel = 7), f.redplus = {
+      vipCode: 300,
+      expireTime: z,
+      iconUrl: null,
+      dynamicIconUrl: null,
+      vipLevel: 7,
+      isSignDeduct: !1,
+      isSignIap: !1,
+      isSignIapDeduct: !1,
+      isSign: !1
+    }, f.redVipLevel && (f.redVipLevel = 7))
+  }
+  try {
+    if (s === null) throw new Error("\u89E3\u5BC6\u5931\u8D25 " + ne + " : " + re);
+    switch (re) {
+      case "/batch":
+        let h = (i, y = {}) => {
+          s[i]?.data && (s[i].data = y)
+        };
+        h("/api/comment/tips/v2/get", {
+          count: 0,
+          offset: 0,
+          records: []
+        }), h("/api/social/event/bff/ad/resources"), h("/api/ad/get", {
+          code: 200,
+          ads: {}
+        });
+        let _ = "/api/music-vip-membership/client/vip/info",
+          c = "/api/v2/resource/comments",
+          E = "/api/comment/feed/inserted/resources",
+          b = "/api/event/rcmd/topic/list",
+          g = "/api/platform/song/bff/grading/song/order/entrance";
+        s[_]?.data && oe(s[_].data), s[c]?.data?.comments && s[c].data.comments.forEach(i => {
+          i.user?.followed === !1 && (i.user.followed = !0), i.user.vipRights = null, i.user.avatarDetail = null, i.userBizLevels = null, i.pendantData = null, i.tag.extDatas = [], i.tag.contentPicDatas = null
+        }), s[E]?.data && (s[E].data = {}, s[E].trp?.rules && (s[E].trp.rules = [])), s[b]?.data?.topicList && (s[b].data.topicList = []), s[g]?.data?.songOrderEntrance && (s[g].data.songOrderEntrance = {});
+        break;
+      case "/v2/resource/comment/floor/get":
+        s.data?.ownerComment && (s.data.ownerComment.user.vipRights = null, s.data.ownerComment.user.avatarDetail = {}, s.data.ownerComment.pendantData = null), s.data?.comments && s.data.comments.forEach(i => {
+          i.user?.followed === !1 && (i.user.followed = !0), i.user.vipRights = null, i.user.avatarDetail = null, i.userBizLevels = null, i.pendantData = null, i.tag.extDatas = [], i.tag.contentPicDatas = null
+        });
+        break;
+      case "/music-vip-membership/client/vip/info":
+        oe(s.data);
+        break;
+      case "api/ad/get":
+        s = {
+          code: 200,
+          ads: {}
+        };
+        break;
+      case "/link/position/show/resource":
+        s.data?.crossPlatformResource?.positionCode && s.data.crossPlatformResource.positionCode === "MyPageBar" && (s.data.crossPlatformResource = {});
+        break;
+      case "/user/follow/users/mixed/get/v2":
+        s.data?.records && s.data.records.forEach(i => {
+          i.mutualFollowDay === null && (i.showContent = {
+            message: "\u{1F4A2}\u4ED6/\u5979,\u672A\u5173\u6CE8\u4F60",
+            time: 1e12,
+            active: !0,
+            boxContent: {}
+          })
+        });
+        break;
+      case "/vipnewcenter/app/resource/newaccountpage":
+        s.data && (s.data.mainTitle.vipCurrLevel = 7, s.data.mainTitle.imgUrl = "", s.data.mainTitle.jumpUrl = "", s.data.mainTitle.reachMaxLevel = !0, s.data.subTitle.carousels = [], s.data.buttonTitle = {});
+        break;
+      case "/link/home/framework/tab":
+        let R = [],
+          v = !1;
+        if (ae()) try {
+          try {
+            D = JSON.parse($argument)
+          } catch {
+            D = $argument
+          }
+          let i = {
+            MY: "\u6F2B\u6E38",
+            DT: "\u7B14\u8BB0",
+            FX: "\u53D1\u73B0"
+          };
+          R = Object.keys(D).filter(y => D[y] == 1).map(y => i[y])
+        } catch {
+          v = !0
+        } else v = !0;
+        v && (R = ["\u6F2B\u6E38"]), s.data?.commonResourceList && (s.data.commonResourceList = s.data.commonResourceList.filter(i => !R.includes(i.title)), s.data.commonResourceList.forEach(i => {
+          i.title === "\u53D1\u73B0" && (i.subCommonResourceList = i.subCommonResourceList.filter(y => !["\u76F4\u64AD"].includes(y.title)))
+        }));
+        break;
+      case "/song/play/more/list/v2":
+        if (s.data?.bottomItem?.itemNodeList) {
+          let i = s.data.bottomItem.itemNodeList[0],
+            y = i.find(B => B.type === "effect"),
+            d = i.indexOf(y);
+          d !== -1 && (i.splice(d, 1), i.unshift(y))
+        }
+        break;
+      case "homepage/block/page":
+        if (s.data?.blocks) {
+          for (let i = 0; i < s.data.blocks.length; i++)
+            if (s.data.blocks[i].showType === "BANNER") {
+              s.data.blocks[i].extInfo.banners = s.data.blocks[i].extInfo.banners.filter(y => !["\u6D3B\u52A8", "\u5E7F\u544A"].includes(y.typeTitle));
+              break
+            }
+        }
+        break;
+      case "/link/page/discovery/resource/show":
+        if (s.data?.blockCodeOrderList) try {
+          s.data.blockCodeOrderList = JSON.stringify(JSON.parse(s.data.blockCodeOrderList).filter(i => !["PAGE_DISCOVERY_BANNER"].includes(i)))
+        } catch {
+          console.log("101123")
+        }
+        s.data?.blocks && (s.data.blocks = s.data.blocks.filter(i => !["PAGE_DISCOVERY_BANNER"].includes(i.bizCode)));
+        break;
+      case "/link/page/rcmd/resource/show":
+        if (ie(), s.data?.blocks && (s.data.blocks = s.data.blocks.filter(i => G.includes(i.bizCode)), s.data.blocks.length > 0)) {
+          for (let i = 0; i < s.data.blocks.length; i++)
+            if (s.data.blocks[i].bizCode === "PAGE_RECOMMEND_GREETING") {
+              Object.keys(s.data.blocks[i].dslData).forEach(y => {
+                s.data.blocks[i].dslData[y].commonResourceList && (s.data.blocks[i].dslData[y].commonResourceList = s.data.blocks[i].dslData[y].commonResourceList.forEach(d => {
+                  (d.summary || d.extraMap || d.title) && (d.summary && (d.summary = ""), d.extraMap && (d.extraMap = {}), d.trp_id && (d.trp_id = ""), d.log && (d.log = {}), d.icon && (d.icon = ""), d.actionUrl && (d.actionUrl = ""), d.s_ctrp && (d.s_ctrp = ""), d.resourceType && (d.resourceType = ""))
+                }))
+              });
+              break
+            }
+        }
+        if (s.data?.blockCodeOrderList) try {
+          s.data.blockCodeOrderList = JSON.stringify(JSON.parse(s.data.blockCodeOrderList).filter(i => G.includes(i)))
+        } catch {}
+        break;
+      case "/link/page/rcmd/block/resource/multi/refresh":
+        if (s.data && (ie(), s.data = s.data.filter(i => G.includes(i.blockCode)), s.data?.length > 0)) {
+          for (let i = 0; i < s.data.length; i++)
+            if (s.data[i].blockCode === "PAGE_RECOMMEND_GREETING") {
+              Object.keys(s.data[i].block.dslData).forEach(y => {
+                s.data[i].block.dslData[y].commonResourceList && (s.data[i].block.dslData[y].commonResourceList = s.data[i].block.dslData[y].commonResourceList.forEach(d => {
+                  (d.summary || d.extraMap || d.title) && (d.summary && (d.summary = ""), d.extraMap && (d.extraMap = {}), d.trp_id && (d.trp_id = ""), d.log && (d.log = {}), d.icon && (d.icon = ""), d.actionUrl && (d.actionUrl = ""), d.s_ctrp && (d.s_ctrp = ""), d.resourceType && (d.resourceType = ""))
+                }))
+              });
+              break
+            }
+        }
+        break;
+      default:
+        console.log("\u672A\u5339\u914D\u5230: " + j), $done({})
+    }
+    ee = {
+      body: de(s)
+    }
+  } catch (f) {
+    console.log(j), console.log(f.message)
+  } finally {
+    $done(ee)
+  }
+
+  function ae() {
+    return typeof $argument < "u" && $argument !== ""
+  }
+})();
```
</details>

**RedPaper_remove_ads.js**（新增） · +431 / -0

<details>
<summary>展开差异（+431 / -0）</summary>

```diff
@@ -0,0 +1,431 @@
+/*
+引用地址 https://raw.githubusercontent.com/RuCu6/Loon/main/Scripts/xiaohongshu.js
+*/
+// 2026-02-14 15:00
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/v1/interaction/comment/video/download")) {
+  // 评论区实况照片保存请求
+  let commitsCache = JSON.parse($persistentStore.read("redBookCommentLivePhoto")); // 读取持久化存储
+  if (commitsCache) {
+    let commitsRsp = commitsCache;
+    if (commitsRsp?.livePhotos?.length > 0 && obj?.data?.video) {
+      for (const item of commitsRsp.livePhotos) {
+        if (item?.videId === obj?.data?.video?.video_id) {
+          obj.data.video.video_url = item.videoUrl;
+          break;
+        }
+      }
+    }
+  }
+} else if (url.includes("/v1/note/imagefeed") || url.includes("/v2/note/feed")) {
+  // 信息流 图片
+  let newDatas = [];
+  if (obj?.data?.[0]?.note_list?.length > 0) {
+    for (let item of obj.data[0].note_list) {
+      if (item?.function_switch?.length > 0) {
+        // 新的保存按钮配置
+        for (let i of item.function_switch) {
+          if (i?.enable === false) {
+            i.enable = true;
+            i.reason = "";
+          }
+        }
+      }
+      if (item?.media_save_config) {
+        // 水印开关
+        item.media_save_config.disable_save = false;
+        item.media_save_config.disable_watermark = true;
+        item.media_save_config.disable_weibo_cover = true;
+      }
+      if (item?.share_info?.function_entries?.length > 0) {
+        // 视频下载限制
+        const additem = {
+          type: "video_download"
+        };
+        // 检查是否存在 video_download 并获取其索引
+        let videoDownloadIndex = item.share_info.function_entries.findIndex((i) => i?.type === "video_download");
+        if (videoDownloadIndex !== -1) {
+          // 如果存在，将其移动到数组的第一个位置
+          let videoDownloadEntry = item.share_info.function_entries.splice(videoDownloadIndex, 1)[0];
+          item.share_info.function_entries.splice(0, 0, videoDownloadEntry);
+        } else {
+          // 如果不存在，在数组开头添加一个新的 video_download 对象
+          item.share_info.function_entries.splice(0, 0, additem);
+        }
+      }
+      if (item?.images_list?.length > 0) {
+        for (let i of item.images_list) {
+          if (i.hasOwnProperty("live_photo_file_id") && i.hasOwnProperty("live_photo")) {
+            if (
+              i?.live_photo_file_id &&
+              i?.live_photo?.media?.video_id &&
+              i?.live_photo?.media?.stream?.h265?.[0]?.master_url
+            ) {
+              let myData = {
+                file_id: i.live_photo_file_id,
+                video_id: i.live_photo.media.video_id,
+                url: i.live_photo.media.stream.h265[0].master_url
+              };
+              newDatas.push(myData);
+            }
+            // 写入持久化存储
+            $persistentStore.write(JSON.stringify(newDatas), "redBookLivePhoto");
+          }
+        }
+      }
+    }
+  }
+} else if (url.includes("/v1/note/live_photo/save")) {
+  // 实况照片保存请求
+  let livePhoto = JSON.parse($persistentStore.read("redBookLivePhoto")); // 读取持久化存储
+  if (obj?.data?.datas?.length > 0) {
+    // 原始数据没问题 交换url数据
+    if (livePhoto?.length > 0) {
+      obj.data.datas.forEach((itemA) => {
+        livePhoto.forEach((itemB) => {
+          if (itemB?.file_id === itemA?.file_id && itemA?.url) {
+            itemA.url = itemA.url.replace(/^https?:\/\/.*\.mp4/g, itemB.url);
+          }
+        });
+      });
+    }
+  } else {
+    // 原始数据有问题 强制返回成功响应
+    obj = {
+      code: 0,
+      success: true,
+      msg: "成功",
+      data: {
+        datas: livePhoto
+      }
+    };
+  }
+} else if (url.includes("/v1/system/service/ui/config")) {
+  // 整体 ui 配置
+  if (obj?.data?.sideConfigHomepage?.componentConfig?.sidebar_config_cny_2025) {
+    obj.data.sideConfigHomepage.componentConfig.sidebar_config_cny_2025 = {};
+  }
+  if (obj?.data?.sideConfigPersonalPage?.componentConfig?.sidebar_config_cny_2025) {
+    obj.data.sideConfigPersonalPage.componentConfig.sidebar_config_cny_2025 = {};
+  }
+} else if (url.includes("/v1/system_service/config")) {
+  // 整体配置
+  const item = ["app_theme", "loading_img", "splash", "store"];
+  if (obj?.data) {
+    for (let i of item) {
+      delete obj.data[i];
+    }
+  }
+} else if (url.includes("/v2/note/widgets")) {
+  // 详情页小部件
+  const item = ["cooperate_binds", "generic", "note_next_step", "widget_list", "widgets_nbb", "widgets_ncb", "widgets_ndb"];
+  // cooperate_binds合作品牌 note_next_step活动 widget_list猜你想搜 widgets_nbb相关搜索
+  if (obj?.data) {
+    for (let i of item) {
+      delete obj.data[i];
+    }
+  }
+} else if (url.includes("/v2/system_service/splash_config")) {
+  // 开屏广告
+  if (obj?.data?.ads_groups?.length > 0) {
+    for (let i of obj.data.ads_groups) {
+      i.start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+      i.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+      if (i?.ads?.length > 0) {
+        for (let ii of i.ads) {
+          ii.start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+          ii.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+        }
+      }
+    }
+  }
+} else if (url.includes("/v2/user/followings/followfeed")) {
+  // 关注页信息流 可能感兴趣的人
+  if (obj?.data?.items?.length > 0) {
+    // 白名单
+    obj.data.items = obj.data.items.filter((i) => i?.recommend_reason === "friend_post");
+  }
+} else if (url.includes("/v3/note/videofeed")) {
+  // 信息流 视频
+  if (obj?.data?.length > 0) {
+    for (let item of obj.data) {
+      if (item?.media_save_config) {
+        // 水印开关
+        item.media_save_config.disable_save = false;
+        item.media_save_config.disable_watermark = true;
+        item.media_save_config.disable_weibo_cover = true;
+      }
+      if (item?.share_info?.function_entries?.length > 0) {
+        // 视频下载限制
+        const additem = {
+          type: "video_download"
+        };
+        // 检查是否存在 video_download 并获取其索引
+        let videoDownloadIndex = item.share_info.function_entries.findIndex((i) => i?.type === "video_download");
+        if (videoDownloadIndex !== -1) {
+          // 如果存在，将其移动到数组的第一个位置
+          let videoDownloadEntry = item.share_info.function_entries.splice(videoDownloadIndex, 1)[0];
+          item.share_info.function_entries.splice(0, 0, videoDownloadEntry);
+        } else {
+          // 如果不存在，在数组开头添加一个新的 video_download 对象
+          item.share_info.function_entries.splice(0, 0, additem);
+        }
+      }
+    }
+  }
+} else if (url.includes("/v4/followfeed")) {
+  // 关注列表
+  if (obj?.data?.items?.length > 0) {
+    // recommend_user可能感兴趣的人
+    obj.data.items = obj.data.items.filter((i) => !["recommend_user"].includes(i?.recommend_reason));
+  }
+} else if (url.includes("/v4/note/videofeed")) {
+  // 信息流 视频
+  let modDatas = [];
+  let newDatas = [];
+  let unlockDatas = [];
+  if (obj?.data?.length > 0) {
+    for (let item of obj.data) {
+      if (item?.function_switch?.length > 0) {
+        // 新的保存按钮配置
+        for (let i of item.function_switch) {
+          if (i?.enable === false) {
+            i.enable = true;
+            i.reason = "";
+          }
+        }
+      }
+      if (item?.model_type === "note") {
+        if (item?.id && item?.video_info_v2?.media?.stream?.h265?.[0]?.master_url) {
+          let myData = {
+            id: item.id,
+            url: item.video_info_v2.media.stream.h265[0].master_url
+          };
+          newDatas.push(myData);
+        }
+        if (item?.share_info?.function_entries?.length > 0) {
+          // 视频下载限制
+          const additem = {
+            type: "video_download"
+          };
+          // 检查是否存在 video_download 并获取其索引
+          let videoDownloadIndex = item.share_info.function_entries.findIndex((i) => i?.type === "video_download");
+          if (videoDownloadIndex !== -1) {
+            // 如果存在，将其移动到数组的第一个位置
+            let videoDownloadEntry = item.share_info.function_entries.splice(videoDownloadIndex, 1)[0];
+            item.share_info.function_entries.splice(0, 0, videoDownloadEntry);
+          } else {
+            // 如果不存在，在数组开头添加一个新的 video_download 对象
+            item.share_info.function_entries.splice(0, 0, additem);
+          }
+        }
+        if (item.hasOwnProperty("ad")) {
+          continue;
+        } else {
+          modDatas.push(item);
+        }
+      } else {
+        continue;
+      }
+      obj.data = modDatas;
+    }
+    $persistentStore.write(JSON.stringify(newDatas), "redBookVideoFeed"); // 普通视频 写入持久化存储
+  }
+  let videoFeedUnlock = JSON.parse($persistentStore.read("redBookVideoFeedUnlock")); // 禁止保存的视频 读取持久化存储
+  if (videoFeedUnlock?.gayhub === "rucu6") {
+    if (obj?.data?.length > 0) {
+      for (let item of obj.data) {
+        if (item?.id && item?.video_info_v2?.media?.stream?.h265?.[0]?.master_url) {
+          let myData = {
+            id: item.id,
+            url: item.video_info_v2.media.stream.h265[0].master_url
+          };
+          unlockDatas.push(myData);
+        }
+      }
+    }
+    $persistentStore.write(JSON.stringify(unlockDatas), "redBookVideoFeedUnlock"); // 禁止保存的视频 写入持久化存储
+  }
+} else if (url.includes("/v5/note/comment/list")) {
+  // 处理评论区实况照片
+  replaceRedIdWithFmz200(obj.data);
+  let livePhotos = [];
+  let note_id = "";
+  if (obj?.data?.comments?.length > 0) {
+    note_id = obj.data.comments[0].note_id;
+    for (const comment of obj.data.comments) {
+      // comment_type: 0-文字，2-图片/live，3-表情包
+      if (comment?.comment_type === 3) {
+        comment.comment_type = 2;
+      }
+      if (comment?.media_source_type === 1) {
+        comment.media_source_type = 0;
+      }
+      if (comment?.pictures?.length > 0) {
+        for (const picture of comment.pictures) {
+          if (picture?.video_id) {
+            const picObj = JSON.parse(picture.video_info);
+            if (picObj?.stream?.h265?.[0]?.master_url) {
+              const videoData = {
+                videId: picture.video_id,
+                videoUrl: picObj.stream.h265[0].master_url
+              };
+              livePhotos.push(videoData);
+            }
+          }
+        }
+      }
+      if (comment?.sub_comments?.length > 0) {
+        for (const sub_comment of comment.sub_comments) {
+          if (comment?.comment_type === 3) {
+            comment.comment_type = 2;
+          }
+          if (comment?.media_source_type === 1) {
+            comment.media_source_type = 0;
+          }
+          if (sub_comment?.pictures?.length > 0) {
+            for (const picture of sub_comment.pictures) {
+              if (picture?.video_id) {
+                const picObj = JSON.parse(picture.video_info);
+                if (picObj?.stream?.h265?.[0]?.master_url) {
+                  const videoData = {
+                    videId: picture.video_id,
+                    videoUrl: picObj.stream.h265[0].master_url
+                  };
+                  livePhotos.push(videoData);
+                }
+              }
+            }
+          }
+        }
+      }
+    }
+  }
+  if (livePhotos?.length > 0) {
+    let commitsRsp;
+    let commitsCache = JSON.parse($persistentStore.read("redBookCommentLivePhoto")); // 读取持久化存储
+    if (!commitsCache) {
+      commitsRsp = {
+        noteId: note_id,
+        livePhotos: livePhotos
+      };
+    } else {
+      commitsRsp = commitsCache;
+      if (commitsRsp?.noteId === note_id) {
+        commitsRsp.livePhotos = deduplicateLivePhotos(commitsRsp.livePhotos.concat(livePhotos));
+      } else {
+        commitsRsp = {
+          noteId: note_id,
+          livePhotos: livePhotos
+        };
+      }
+    }
+    $persistentStore.write(JSON.stringify(commitsRsp), "redBookCommentLivePhoto"); // 评论区实况照片 写入持久化存储
+  }
+} else if (url.includes("/v5/recommend/user/follow_recommend")) {
+  // 用户详情页 你可能感兴趣的人
+  if (obj?.data?.title === "你可能感兴趣的人" && obj?.data?.rec_users?.length > 0) {
+    obj.data = {};
+  }
+} else if (url.includes("/v6/homefeed")) {
+  if (obj?.data?.length > 0) {
+    // 信息流广告
+    let newItems = [];
+    for (let item of obj.data) {
+      if (item?.model_type === "live_v2") {
+        // 信息流-直播
+        continue;
+      } else if (item.hasOwnProperty("ads_info")) {
+        // 信息流-赞助
+        continue;
+      } else if (item.hasOwnProperty("card_icon")) {
+        // 信息流-带货
+        continue;
+      } else if (item.hasOwnProperty("note_attributes")) {
+        // 信息流-带货
+        continue;
+      } else if (item?.note_attributes?.includes("goods")) {
+        // 信息流-商品
+        continue;
+      } else if (item?.has_related_goods === true) {
+        // 信息流-商品
+        continue;
+      } else {
+        if (item?.related_ques) {
+          delete item.related_ques;
+        }
+        newItems.push(item);
+      }
+    }
+    obj.data = newItems;
+  }
+} else if (url.includes("/v10/note/video/save")) {
+  // 视频保存请求
+  let videoFeed = JSON.parse($persistentStore.read("redBookVideoFeed")); // 普通视频 读取持久化存储
+  let videoFeedUnlock = JSON.parse($persistentStore.read("redBookVideoFeedUnlock")); // 禁止保存的视频 读取持久化存储
+  if (obj?.data?.note_id && videoFeed?.length > 0) {
+    for (let item of videoFeed) {
+      if (item.id === obj.data.note_id) {
+        obj.data.download_url = item.url;
+      }
+    }
+  }
+  if (obj?.data?.note_id && videoFeedUnlock?.length > 0) {
+    if (obj?.data?.disable === true && obj?.data?.msg) {
+      delete obj.data.disable;
+      delete obj.data.msg;
+      obj.data.download_url = "";
+      obj.data.status = 2;
+      for (let item of videoFeedUnlock) {
+        if (item.id === obj.data.note_id) {
+          obj.data.download_url = item.url;
+        }
+      }
+    }
+  }
+  videoFeedUnlock = {
+    gayhub: "rucu6"
+  };
+  $persistentStore.write(JSON.stringify(videoFeedUnlock), "redBookVideoFeedUnlock");
+} else if (url.includes("/v10/search/notes")) {
+  // 搜索结果
+  if (obj?.data?.items?.length > 0) {
+    obj.data.items = obj.data.items.filter((i) => i?.model_type === "note");
+  }
+} else {
+  $done({});
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
+
+function deduplicateLivePhotos(livePhotos) {
+  const seen = new Map();
+  livePhotos = livePhotos.filter((item) => {
+    if (seen.has(item.videId)) {
+      return false;
+    }
+    seen.set(item.videId, true);
+    return true;
+  });
+  return livePhotos;
+}
+
+function replaceRedIdWithFmz200(obj) {
+  if (Array.isArray(obj)) {
+    obj.forEach((item) => replaceRedIdWithFmz200(item));
+  } else if (typeof obj === "object" && obj !== null) {
+    if ("red_id" in obj) {
+      obj.fmz200 = obj.red_id; // 创建新属性fmz200
+      delete obj.red_id; // 删除旧属性red_id
+    }
+    Object.keys(obj).forEach((key) => {
+      replaceRedIdWithFmz200(obj[key]);
+    });
+  }
+}
```
</details>

**Zhihu_remove_ads.js**（新增） · +220 / -0

<details>
<summary>展开差异（+220 / -0）</summary>

```diff
@@ -0,0 +1,220 @@
+/*
+引用地址https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/zhihu.js
+*/
+// 2024-10-28 01:35
+
+if (!$response.body) $done({});
+const url = $request.url;
+let obj = JSON.parse($response.body);
+
+if (url.includes("/answers/v2/") || url.includes("/articles/v2/")) {
+  // 2024-04-29 新版知乎 回答列表下的相关提问
+  if (obj?.third_business?.related_queries?.queries?.length > 0) {
+    obj.third_business.related_queries.queries = [];
+  }
+} else if (url.includes("/api/cloud/zhihu/config/all")) {
+  // 全局配置
+  if (obj?.data?.configs?.length > 0) {
+    for (let i of obj.data.configs) {
+      if (i?.configKey === "feed_gray_theme") {
+        if (i?.configValue) {
+          i.configValue.start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+          i.configValue.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+          i.status = false;
+        }
+      } else if (i?.configKey === "feed_top_res") {
+        // 首页顶部背景图
+        if (i?.configValue) {
+          i.configValue.start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+          i.configValue.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+        }
+      }
+    }
+  }
+} else if (url.includes("/api/v4/answers")) {
+  if (obj?.data) {
+    delete obj.data;
+  }
+  if (obj?.paging) {
+    delete obj.paging;
+  }
+} else if (url.includes("/api/v4/articles")) {
+  const item = ["ad_info", "paging", "recommend_info"];
+  item.forEach((i) => {
+    delete obj[i];
+  });
+} else if (url.includes("/appcloud2.zhihu.com/v3/config")) {
+  if (obj?.config?.hp_channel_tab) {
+    delete obj.config.hp_channel_tab;
+  }
+  if (obj?.config) {
+    if (obj.config?.homepage_feed_tab) {
+      obj.config.homepage_feed_tab.tab_infos = obj.config.homepage_feed_tab.tab_infos.filter((i) => {
+        if (i.tab_type === "activity_tab") {
+          i.start_time = "3818332800"; // Unix 时间戳 2090-12-31 00:00:00
+          i.end_time = "3818419199"; // Unix 时间戳 2090-12-31 23:59:59
+          return true;
+        } else {
+          return false;
+        }
+      });
+    }
+    if (obj.config?.zombie_conf) {
+      obj.config.zombie_conf.zombieEnable = false;
+    }
+    if (obj.config?.gray_mode) {
+      obj.config.gray_modeenable = false;
+      obj.config.gray_mode.start_time = "3818332800"; // Unix 时间戳 2090-12-31 00:00:00
+      obj.config.gray_mode.end_time = "3818419199"; // Unix 时间戳 2090-12-31 23:59:59
+    }
+    if (obj.config?.zhcnh_thread_sync) {
+      obj.config.zhcnh_thread_sync.LocalDNSSetHostWhiteList = [];
+      obj.config.zhcnh_thread_sync.isOpenLocalDNS = "0";
+      obj.config.zhcnh_thread_sync.ZHBackUpIP_Switch_Open = "0";
+      obj.config.zhcnh_thread_sync.dns_ip_detector_operation_lock = "1";
+      obj.config.zhcnh_thread_sync.ZHHTTPSessionManager_setupZHHTTPHeaderField = "1";
+    }
+    obj.config.zvideo_max_number = 1;
+    obj.config.is_show_followguide_alert = false;
+  }
+} else if (url.includes("/commercial_api/app_float_layer")) {
+  // 悬浮图标
+  if ("feed_egg" in obj) {
+    delete obj;
+  }
+} else if (url.includes("/feed/render/tab/config")) {
+  // 首页二级标签 白名单 live直播 edu人工智能AI
+  if (obj?.selected_sections?.length > 0) {
+    obj.selected_sections = obj.selected_sections.filter((i) => ["recommend", "section"]?.includes(i?.tab_type));
+  }
+} else if (url.includes("/moments_v3")) {
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter((i) => !i?.title?.includes("为您推荐"));
+  }
+} else if (url.includes("/next-bff")) {
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter(
+      (i) =>
+      !(
+        i?.origin_data?.type?.includes("ad") ||
+        i?.origin_data?.resource_type?.includes("ad") ||
+        i?.origin_data?.next_guide?.title?.includes("推荐")
+      )
+    );
+  }
+} else if (url.includes("/next-data")) {
+  if (obj?.data?.data?.length > 0) {
+    obj.data.data = obj.data.data.filter((i) => !(i?.type?.includes("ad") || i?.data?.answer_type?.includes("PAID")));
+  }
+} else if (url.includes("/next-render")) {
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter(
+      (i) =>
+      !(
+        i?.adjson ||
+        i?.biz_type_list?.includes("article") ||
+        i?.biz_type_list?.includes("content") ||
+        i?.business_type?.includes("paid") ||
+        i?.section_info ||
+        i?.tips ||
+        i?.type?.includes("ad")
+      )
+    );
+  }
+} else if (url.includes("/questions/")) {
+  // 问题回答列表
+  if (obj?.ad_info) {
+    delete obj.ad_info;
+  }
+  if (obj?.data?.ad_info) {
+    delete obj.data.ad_info;
+  }
+  if (obj?.query_info) {
+    delete obj.query_info;
+  }
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter((i) => !i?.target?.answer_type?.includes("paid"));
+  }
+} else if (url.includes("/root/tab")) {
+  // 首页一级标签 白名单
+  if (obj?.tab_list?.length > 0) {
+    obj.tab_list = obj.tab_list.filter((i) => ["follow", "hot", "recommend"]?.includes(i?.tab_type));
+  }
+} else if (url.includes("/topstory/hot-lists/everyone-seeing")) {
+  // 热榜信息流
+  if (obj?.data?.data?.length > 0) {
+    // 合作推广
+    obj.data.data = obj.data.data.filter((i) => !i.target?.metrics_area?.text?.includes("合作推广"));
+  }
+} else if (url.includes("/topstory/hot-lists/total")) {
+  // 热榜排行榜
+  if (obj?.data?.length > 0) {
+    // 品牌甄选
+    obj.data = obj.data.filter((i) => !i.hasOwnProperty("ad"));
+  }
+} else if (url.includes("/topstory/recommend")) {
+  // 推荐信息流
+  if (obj?.data?.length > 0) {
+    obj.data = obj.data.filter((i) => {
+      if (i.type === "market_card" && i.fields?.header?.url && i.fields.body?.video?.id) {
+        let videoID = getUrlParamValue(item.fields.header.url, "videoID");
+        if (videoID) {
+          i.fields.body.video.id = videoID;
+        }
+      } else if (i.type === "common_card") {
+        if (i.extra?.type === "drama") {
+          // 直播内容
+          return false;
+        } else if (i.extra?.type === "zvideo") {
+          // 推广视频
+          let videoUrl = i.common_card.feed_content.video.customized_page_url;
+          let videoID = getUrlParamValue(videoUrl, "videoID");
+          if (videoID) {
+            i.common_card.feed_content.video.id = videoID;
+          }
+        } else if (i.common_card?.feed_content?.video?.id) {
+          let search = '"feed_content":{"video":{"id":';
+          let str = $response.body.substring($response.body.indexOf(search) + search.length);
+          let videoID = str.substring(0, str.indexOf(","));
+          i.common_card.feed_content.video.id = videoID;
+        } else if (i.common_card?.footline?.elements?.[0]?.text?.panel_text?.includes("广告")) {
+          return false;
+        } else if (i.common_card?.feed_content?.source_line?.elements?.[1]?.text?.panel_text?.includes("盐选")) {
+          return false;
+        } else if (i?.promotion_extra) {
+          // 营销信息
+          return false;
+        }
+        return true;
+      } else if (i.type?.includes("aggregation_card")) {
+        // 横排卡片 知乎热榜
+        return false;
+      } else if (i.type === "feed_advert") {
+        // 伪装成正常内容的卡片
+        return false;
+      }
+      return true;
+    });
+    fixPos(obj.data);
+  }
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
+
+// 修复offset
+function fixPos(arr) {
+  for (let i = 0; i < arr.length; i++) {
+    arr[i].offset = i + 1;
+  }
+}
+
+function getUrlParamValue(url, queryName) {
+  return Object.fromEntries(
+    url
+    .substring(url.indexOf("?") + 1)
+    .split("&")
+    .map((pair) => pair.split("="))
+  )[queryName];
+}
```
</details>

更新数量：19
**2026-11-30 00:54 · ke**

**12306_remove_ads.js**（新增） · +55 / -0

<details>
<summary>展开差异（+55 / -0）</summary>

```diff
@@ -0,0 +1,55 @@
+/*
+引用地址https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/header.js
+*/
+// 2024-11-24 18:15
+
+const url = $request.url;
+const header = $request.headers;
+const contype = header["content-type"];
+const headopt = header["operation-type"];
+
+if (url.includes("/mobile.12306.cn/otsmobile/app/mgs/")) {
+  // 12306页面内容
+  const list12306 = [
+    // "com.cars.otsmobile.bangbangSafe.deciveInfo", // 设备序列号
+    // "com.cars.otsmobile.checkLoginStatus", // 登录信息
+    // "com.cars.otsmobile.city",
+    // "com.cars.otsmobile.initCountry",
+    // "com.cars.otsmobile.initNewSysCache",
+    // "com.cars.otsmobile.initProvince",
+    "com.cars.otsmobile.integration.activityBanner", // 活动横幅
+    "com.cars.otsmobile.memberInfo.getMemberQa", // 铁路会员 常见问题
+    // "com.cars.otsmobile.memberInfo.integrationHomeInit", // 铁路会员 会员信息
+    // "com.cars.otsmobile.newHomePage.getWeatherByStationCode", // 天气信息
+    "com.cars.otsmobile.newHomePage.initData", // 热门资讯
+    "com.cars.otsmobile.newHomePageBussData", // 商品信息流
+    // "com.cars.otsmobile.newHomePageRefresh",
+    "com.cars.otsmobile.paySuccBuss.bussEntryShow" // 商业推广
+    // "com.cars.otsmobile.travelPage.initData", // 出行服务
+  ];
+  if (list12306?.includes(headopt)) {
+    $done();
+  } else {
+    $done({});
+  }
+} else if (url.includes("/mobilepaas.abchina.com.cn:441/mgw")) {
+  // 中国农业银行开屏广告
+  const listbankabc = [
+    "com.bankabc.recommendcenter.homepage.gethpadverinfo",
+    "com.abchina.mbank.common.homepage.getStartParam"
+  ];
+  if (listbankabc?.includes(headopt)) {
+    $done();
+  } else {
+    $done({});
+  }
+} else if (url.includes("/sec.sginput.qq.com/q")) {
+  // 搜狗输入法候选词推广
+  if (contype === "application/octet-stream") {
+    $done();
+  } else {
+    $done({});
+  }
+} else {
+  $done({});
+}
```
</details>

更新数量：1
**2026-11-30 00:45 · ke**

**12306_remove_ads.js**（新增） · +55 / -0

<details>
<summary>展开差异（+55 / -0）</summary>

```diff
@@ -0,0 +1,55 @@
+/*
+引用地址https://raw.githubusercontent.com/RuCu6/QuanX/main/Scripts/header.js
+*/
+// 2024-11-24 18:15
+
+const url = $request.url;
+const header = $request.headers;
+const contype = header["content-type"];
+const headopt = header["operation-type"];
+
+if (url.includes("/mobile.12306.cn/otsmobile/app/mgs/")) {
+  // 12306页面内容
+  const list12306 = [
+    // "com.cars.otsmobile.bangbangSafe.deciveInfo", // 设备序列号
+    // "com.cars.otsmobile.checkLoginStatus", // 登录信息
+    // "com.cars.otsmobile.city",
+    // "com.cars.otsmobile.initCountry",
+    // "com.cars.otsmobile.initNewSysCache",
+    // "com.cars.otsmobile.initProvince",
+    "com.cars.otsmobile.integration.activityBanner", // 活动横幅
+    "com.cars.otsmobile.memberInfo.getMemberQa", // 铁路会员 常见问题
+    // "com.cars.otsmobile.memberInfo.integrationHomeInit", // 铁路会员 会员信息
+    // "com.cars.otsmobile.newHomePage.getWeatherByStationCode", // 天气信息
+    "com.cars.otsmobile.newHomePage.initData", // 热门资讯
+    "com.cars.otsmobile.newHomePageBussData", // 商品信息流
+    // "com.cars.otsmobile.newHomePageRefresh",
+    "com.cars.otsmobile.paySuccBuss.bussEntryShow" // 商业推广
+    // "com.cars.otsmobile.travelPage.initData", // 出行服务
+  ];
+  if (list12306?.includes(headopt)) {
+    $done();
+  } else {
+    $done({});
+  }
+} else if (url.includes("/mobilepaas.abchina.com.cn:441/mgw")) {
+  // 中国农业银行开屏广告
+  const listbankabc = [
+    "com.bankabc.recommendcenter.homepage.gethpadverinfo",
+    "com.abchina.mbank.common.homepage.getStartParam"
+  ];
+  if (listbankabc?.includes(headopt)) {
+    $done();
+  } else {
+    $done({});
+  }
+} else if (url.includes("/sec.sginput.qq.com/q")) {
+  // 搜狗输入法候选词推广
+  if (contype === "application/octet-stream") {
+    $done();
+  } else {
+    $done({});
+  }
+} else {
+  $done({});
+}
```
</details>

更新数量：1
