**2026-12-02 00:24 · ru**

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
**2026-12-01 17:40 · ru**

**youtube_gholts.lpx**（修改） · +3 / -3

<details>
<summary>展开差异（+3 / -3）</summary>

```diff
@@ -2,7 +2,7 @@
 #!desc=移除广告, 移除上传&短片按钮, 解锁播放速度&精彩跳转。
 #!author=Maasea[https://github.com/Maasea/sgmodule], gholts[https://github.com/gholts/surge], RuCu6[https://github.com/RuCu6]
 #!icon=https://rucu6.pages.dev/Icons/app/youtube.png
+#!date=2026-11-30 20:30
-#!date=2026-10-22 20:55
 #!loon_version=3.5.1(978)
 
 [Argument]
@@ -22,12 +22,12 @@
 
 [Script]
 request if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/player\/ad_break(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_ad-break", requires_body=true, binary_body_mode=true
+request if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/initplayback(?!(?!.*[?&](?:rn|ack)=)(?=.*[?&]owc=(?:1|yes)(?:&|$))(?=.*[?&]pai=0(?:&|$)).*[?&]pvi=0(?:&|$))(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_init", requires_body=true, binary_body_mode=true
-request if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/initplayback(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_init", requires_body=true, binary_body_mode=true
 request if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/videoplayback(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js", {${autoHd}}) with enable=${autoHd}, tag="youtube_auto-hd", requires_body=true, binary_body_mode=true
 request if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/log_event(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_log-event", requires_body=true, binary_body_mode=true
 response if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/(?:navigation\/resolve_url|browse|next|player|search|reel\/reel_watch_sequence|guide|account\/get_setting|get_watch)(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/response_gholts.js", {${autoHd}, ${blockAi}, ${blockGames}, ${blockShorts}, ${blockStore}, ${blockUpload}, ${blockVerticalLive}, ${jumpAhead}, ${onTheGo}}) with tag="youtube_response", requires_body=true, binary_body_mode=true
 response if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/(?:config|log_event)(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/key_gholts.js") with tag="youtube_key", requires_body=true, binary_body_mode=true
+response if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/initplayback(?!(?!.*[?&](?:rn|ack)=)(?=.*[?&]owc=(?:1|yes)(?:&|$))(?=.*[?&]pai=0(?:&|$)).*[?&]pvi=0(?:&|$))(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/ump_gholts.js", {${autoHd}, ${blockAi}, ${blockGames}, ${blockStore}, ${blockVerticalLive}, ${jumpAhead}, ${onTheGo}}) with tag="youtube_ump", requires_body=true, binary_body_mode=true
-response if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/initplayback(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/ump_gholts.js", {${autoHd}, ${blockAi}, ${blockGames}, ${blockStore}, ${blockVerticalLive}, ${jumpAhead}, ${onTheGo}}) with tag="youtube_ump", requires_body=true, binary_body_mode=true
 
 [MITM]
 hostname=rr*.googlevideo.com, s.youtube.com, www.youtube.com, youtubei.googleapis.com
```
</details>

**request_gholts.js**（修改） · +103 / -58

<details>
<summary>展开差异（+103 / -58）</summary>

```diff
@@ -42,7 +42,7 @@
     return new Uint8Array(bytes);
   }
 
+  function wireFields(bytes, fieldNumber) {
-  function wireFields(bytes) {
     const fields = [];
     let offset = 0;
 
@@ -84,6 +84,7 @@
         } while (byte & 128);
       } else throw new Error("Unsupported protobuf wire type " + wire);
       if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      if (fieldNumber !== undefined && no !== fieldNumber) continue;
       fields.push({
         no,
         wire,
@@ -110,15 +111,30 @@
       ...parseArguments()
     };
   }
+  // $argument is a string in Surge (JSON or key=value), an object in Loon ($argument.xxx).
-  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
   function parseArguments() {
     if (typeof $argument === "string") {
+      const raw = $argument.trim();
+      if (!raw) return {};
+      if (raw.startsWith("{")) {
+        if (raw.includes("{{{")) return {};
+        try {
+          return coerceValues(JSON.parse(raw));
+        } catch {
+          return {};
+        }
+      }
+      const parsed = {};
+      for (const part of raw.split("&")) {
+        const eq = part.indexOf("=");
+        if (eq <= 0) continue;
+        const key = part.slice(0, eq).trim();
+        const value = part.slice(eq + 1).trim();
+        if (!key || value.includes("{{{")) continue;
+        if (value === "true") parsed[key] = true;
+        else if (value === "false") parsed[key] = false;
-      if (!$argument || $argument.includes("{{{")) return {};
-      try {
-        return coerceValues(JSON.parse($argument));
-      } catch {
-        return {};
       }
+      return parsed;
     }
     if ($argument && typeof $argument === "object") return coerceValues({
       ...$argument
@@ -164,20 +180,37 @@
     );
   }
 
+  function clearKeys(platform, expected, purge = false) {
-  function clearKeys(platform, expected) {
     if (platform === undefined || expected === undefined) return;
     const config = readConfig();
     if (!Object.hasOwn(config, platform)) return;
     if (JSON.stringify(config[platform]) === JSON.stringify(expected)) {
+      const current = expected;
+      const previous = purge ?
+        [] :
+        keyCandidates(current)
+        .slice(0, 3)
+        .map(({
+          clientKey,
+          encryptKey
+        }) => ({
+          clientKey,
+          encryptKey,
+        }));
+      if (previous.length) {
+        if (current.clientKey === undefined && current.encryptKey === undefined) return;
+        config[platform] = {
+          previous
+        };
+      } else delete config[platform];
-      delete config[platform];
       return writeConfig(config);
     }
   }
 
   function bytesField(bytes, number, unique = false) {
     let first;
+    for (const field of wireFields(bytes, number)) {
+      if (field.wire !== 2) continue;
-    for (const field of wireFields(bytes)) {
-      if (field.no !== number || field.wire !== 2) continue;
       if (!unique) return field.data;
       if (first) return;
       first = field.data;
@@ -226,7 +259,7 @@
     );
   }
 
+  function setQuality(bytes, fields, quality) {
-  function setQuality(bytes, quality) {
     // Manual selection + sticky resolution prevent ABR downgrades.
     // Without a matching catalogue, keep the higher-quality preference.
     const values = new Map(
@@ -248,7 +281,7 @@
       seen = new Set(),
       chunks = [];
     let changed = false;
+    for (const field of fields) {
-    for (const field of wireFields(bytes)) {
       const value = field.wire === 0 ? values.get(field.no) : undefined;
       if (value !== undefined) {
         if (readInteger(field.data) === value) chunks.push(field.raw);
@@ -267,13 +300,26 @@
     return changed ? concatBytes(chunks) : bytes;
   }
 
+  function shouldPreserveQuality(fields) {
+    for (const field of fields) {
+      if (field.wire !== 0) continue;
+      // Field 40: enabledTrackTypesBitfield (bit 1 = video; 1 = audio-only).
+      if (field.no === 40 && (readInteger(field.data) & 2) === 0) return true;
+      // Field 34: visibility (5 = muted inline feed preview).
+      if (field.no === 34 && readInteger(field.data) === 5) return true;
+    }
+    return false;
+  }
+
   function preferInitialQuality(bytes) {
     // Edit ClientAbrState (field 2); preserve encrypted data and signed config.
     const fields = wireFields(bytes);
+    const states = fields.filter((field) => field.no === 2);
-    const states = fields.filter((field) => field.no === 2 && field.wire === 2);
-    if (states.length !== 1) return bytes;
     const state = states[0];
+    if (states.length !== 1 || state.wire !== 2) return bytes;
+    const abr = wireFields(state.data);
+    if (shouldPreserveQuality(abr)) return bytes;
+    const output = setQuality(state.data, abr, undefined);
-    const output = setQuality(state.data, undefined);
     return output === state.data ?
       bytes :
       concatBytes(
@@ -286,16 +332,17 @@
       const match = /[?&]id=([^&]+)/.exec(url);
       if (!match) return;
       const config = fields.find((field) => field.no === 5 && field.wire === 2);
+      if (!config) return;
-      const signed = config && bytesField(config.data, 1);
-      if (!signed?.length) return;
       const quality = readConfig(QUALITY_KEY, QUALITY_LIMIT)[decodeURIComponent(match[1])];
       if (!validQuality(quality)) return;
+      const signed = bytesField(config.data, 1, true);
+      if (!signed?.length) return;
       // Copy complete allowed IDs; preserve signed config.
       const formats = [],
         premium = [];
+      for (const field of wireFields(signed, 6)) {
+        if (field.wire !== 2) continue;
+        const itag = wireFields(field.data, 1).find((f) => f.wire === 0);
-      for (const field of wireFields(signed)) {
-        if (field.no !== 6 || field.wire !== 2) continue;
-        const itag = wireFields(field.data).find((field) => field.no === 1 && field.wire === 0);
         if (!itag) continue;
         const id = readInteger(itag.data);
         if (!quality.itags.includes(id)) continue;
@@ -314,36 +361,27 @@
   }
 
   function forceHighestQuality(bytes, url) {
+    const fields = wireFields(bytes);
+    // Respect explicit manual quality picks on the active video.
+    if (fields.some((field) => field.no === 17 && field.wire === 2)) return bytes;
+    const states = fields.filter((field) => field.no === 1);
+    const state = states[0];
+    if (states.length > 1 || (state && state.wire !== 2)) return bytes;
+    const stateBytes = state?.data ?? new Uint8Array();
+    const abr = wireFields(stateBytes);
+    if (shouldPreserveQuality(abr)) return bytes;
+    const quality = selectQuality(fields, url);
+    const output = setQuality(stateBytes, abr, quality);
+    if (!quality && output === stateBytes) return bytes;
-    const fields = wireFields(bytes),
-      quality = selectQuality(fields, url);
-    const selected = fields.filter((field) => field.no === 17 && field.wire === 2);
-    const replaceFormats =
-      quality &&
-      (selected.length !== quality.formats.length || selected.some((field, i) => !sameBytes(field.data, quality.formats[i])));
     const chunks = [];
-    let found = false,
-      changed = !!replaceFormats;
     for (const field of fields) {
+      if (field === state && output !== stateBytes) chunks.push(varint(10), varint(output.length), output);
+      else chunks.push(field.raw);
-      if (field.no === 1 && field.wire === 2) {
-        const state = setQuality(field.data, quality);
-        if (state === field.data) chunks.push(field.raw);
-        else {
-          chunks.push(varint(10), varint(state.length), state);
-          changed = true;
-        }
-        found = true;
-      } else if (replaceFormats && field.no === 17 && field.wire === 2) {
-        continue;
-      } else chunks.push(field.raw);
     }
+    if (!state) chunks.push(varint(10), varint(output.length), output);
+    if (quality)
-    if (!found) {
-      const state = setQuality(new Uint8Array(), quality);
-      chunks.push(varint(10), varint(state.length), state);
-      changed = true;
-    }
-    if (replaceFormats)
       for (const format of quality.formats) chunks.push(varint(17 * 8 + 2), varint(format.length), format);
+    return concatBytes(chunks);
-    return changed ? concatBytes(chunks) : bytes;
   }
 
   function requestMain() {
@@ -356,11 +394,16 @@
         // Redirect discovery uses bodyless GETs.
         if ($request.method !== "GET" && $request.method !== "HEAD") {
           const body = binaryRequestBody($request);
+          const encrypted = body?.length ? bytesField(body, 3) : undefined;
+          const encryptKey = encrypted && bytesField(encrypted, 5);
+          if (body?.length && encryptKey?.length) {
+            checkPlaybackKey(encryptKey, platformKey($request));
+            if (readOptions().autoHd !== false) {
+              const output = preferInitialQuality(body);
+              if (output !== body) result = {
+                body: output
+              };
+            }
-          if (body?.length && checkPlaybackKey(body, platformKey($request)) && readOptions().autoHd !== false) {
-            const output = preferInitialQuality(body);
-            if (output !== body) result = {
-              body: output
-            };
           }
         }
       } else if (path.endsWith("/videoplayback")) {
@@ -384,9 +427,14 @@
     const body = request.body;
     // JSC byte views may use another Uint8Array constructor.
     if (ArrayBuffer.isView(body)) return new Uint8Array(body.buffer, body.byteOffset, body.byteLength);
+    if (body instanceof ArrayBuffer || Object.prototype.toString.call(body) === "[object ArrayBuffer]")
+      return new Uint8Array(body);
+    if (typeof body === "string" && body.length) throw new Error("YouTube requires binary-body-mode for request bodies");
+    if (body != null && typeof body.length === "number" && body.length > 0)
+      throw new Error("YouTube unsupported request body type: " + Object.prototype.toString.call(body));
-    if (body?.length) throw new Error("YouTube requires binary-body-mode for request bodies");
     const length = Object.entries(request.headers ?? {}).find(([name]) => name.toLowerCase() === "content-length")?.[1];
+    if (Number(length) > 0)
+      throw new Error("YouTube request body unavailable; requires-body must be enabled (body=" + typeof body + ")");
-    if (Number(length) > 0) throw new Error("YouTube request body unavailable; requires-body must be enabled");
   }
 
   function emptyPlayback() {
@@ -413,10 +461,7 @@
     };
   }
 
+  function checkPlaybackKey(encryptKey, platform) {
-  function checkPlaybackKey(body, platform) {
-    const encrypted = bytesField(body, 3);
-    const encryptKey = encrypted && bytesField(encrypted, 5);
-    if (!encryptKey?.length) return false;
     const expected = readConfig()[platform];
     for (const pair of keyCandidates(expected)) {
       try {
```
</details>

**response_gholts.js**（修改） · +281 / -125

<details>
<summary>展开差异（+281 / -125）</summary>

```diff
@@ -176,6 +176,7 @@
       [2, "maximumPlaybackRate", "uint"],
     ],
     PlayabilityStatus: [
+      [1, "status", "uint"],
       [21, "pictureInPictureRender", "PictureInPictureSupportedRenderer"],
       [11, "backgroundPlayerRender", "BackgroundSupportedRenderer"],
     ],
@@ -386,7 +387,7 @@
     return new Uint8Array(bytes);
   }
 
+  function wireFields(bytes, fieldNumber) {
-  function wireFields(bytes) {
     const fields = [];
     let offset = 0;
 
@@ -428,6 +429,7 @@
         } while (byte & 128);
       } else throw new Error("Unsupported protobuf wire type " + wire);
       if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      if (fieldNumber !== undefined && no !== fieldNumber) continue;
       fields.push({
         no,
         wire,
@@ -454,15 +456,30 @@
       ...parseArguments()
     };
   }
+  // $argument is a string in Surge (JSON or key=value), an object in Loon ($argument.xxx).
-  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
   function parseArguments() {
     if (typeof $argument === "string") {
+      const raw = $argument.trim();
+      if (!raw) return {};
+      if (raw.startsWith("{")) {
+        if (raw.includes("{{{")) return {};
+        try {
+          return coerceValues(JSON.parse(raw));
+        } catch {
+          return {};
+        }
-      if (!$argument || $argument.includes("{{{")) return {};
-      try {
-        return coerceValues(JSON.parse($argument));
-      } catch {
-        return {};
       }
+      const parsed = {};
+      for (const part of raw.split("&")) {
+        const eq = part.indexOf("=");
+        if (eq <= 0) continue;
+        const key = part.slice(0, eq).trim();
+        const value = part.slice(eq + 1).trim();
+        if (!key || value.includes("{{{")) continue;
+        if (value === "true") parsed[key] = true;
+        else if (value === "false") parsed[key] = false;
+      }
+      return parsed;
     }
     if ($argument && typeof $argument === "object") return coerceValues({
       ...$argument
@@ -606,7 +623,9 @@
           itags.add(itag);
           quality.itags.push(itag);
           const label = format.find((field) => field.no === 26 && field.wire === 2);
+          // Field 56: qualityOrdinal (1100 = 1080p Enhanced bitrate / Premium).
+          if (value(56) === 1100 || (label && /\bPremium\b/i.test(utf8.decode(label.data))))
+            (quality.premiumItags ??= []).push(itag);
-          if (label && /\bPremium\b/i.test(utf8.decode(label.data)))(quality.premiumItags ??= []).push(itag);
         }
         if (overflow || !validQuality(quality) || sameQuality(cache[id], quality)) continue;
         delete cache[id];
@@ -637,32 +656,49 @@
 
   function aiPathMatches(bytes, path, target = AI_PANEL, prefix = false) {
     if (!path.length) return prefix ? sameBytes(bytes.subarray(0, target.length), target) : sameBytes(bytes, target);
+    return wireFields(bytes, path[0]).some(
+      (field) => field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
-    return wireFields(bytes).some(
-      (field) => field.no === path[0] && field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
     );
   }
   const AI_CARD = [8, 2, 169495254, 138681778, 1];
+  const AI_BUTTON = [461054335, 4, 169495254, 138681778, 1];
+  const AI_MENU_ITEM = [489973921, 997, 3, 3, 169495254, 138681778, 1];
+  const AI_ATTRIBUTE_ITEM = [
+    2, 36905, 1, 1, 168777401, 5, 413471385, 1, 482513220, 997, 3, 3, 169495254, 174116574, 1, 204158123, 170382688, 1,
+    169495254, 138681778, 1,
+  ];
 
   function dropAiFields(bytes, no, path, target = AI_PANEL, prefix = false) {
+    return rewriteFields(bytes, no, (data) =>
+      containsMarker(data, target) && aiPathMatches(data, path, target, prefix) ? undefined : data,
+    );
+  }
+
+  function dropAiMenuItems(bytes, no) {
+    return rewriteFields(bytes, no, (data) =>
+      containsMarker(data, AI_PANEL) && (aiPathMatches(data, AI_BUTTON) || aiPathMatches(data, AI_MENU_ITEM)) ?
+      undefined :
+      data,
+    );
-    return rewriteFields(bytes, no, (data) => (aiPathMatches(data, path, target, prefix) ? undefined : data));
   }
 
   function removeAiActionBar(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteFields(bytes, 1, (button) =>
+      containsMarker(button, AI_PANEL) ?
+      aiPathMatches(button, [10, ...AI_BUTTON]) || aiPathMatches(button, [10, ...AI_MENU_ITEM]) ?
-      aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
       undefined :
+      rewriteBinaryPath(button, [10, 37098], (menu) => dropAiMenuItems(dropAiMenuItems(menu, 2), 3)) :
+      button,
-      rewriteBinaryPath(button, [10, 37098], (menu) =>
-        dropAiFields(menu, 3, [489973921, 997, 3, 3, 169495254, 138681778, 1]),
-      ),
     );
   }
 
   function removeAiQuickActions(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteFields(bytes, 10, (button) => {
+      if (!containsMarker(button, AI_PANEL)) return button;
+      if (aiPathMatches(button, [15, ...AI_BUTTON]) || aiPathMatches(button, [15, ...AI_MENU_ITEM])) return;
+      const primary = rewriteBinaryPath(button, [15, 37098], (menu) => dropAiMenuItems(dropAiMenuItems(menu, 2), 3));
-      if (aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1])) return;
-      const primary = rewriteBinaryPath(button, [15, 37098], (menu) =>
-        dropAiFields(menu, 3, [461054335, 4, 169495254, 138681778, 1]),
-      );
       return rewriteBinaryPath(primary, [6], (menu) => dropAiFields(menu, 3, [4, 16, 461054335, 4, 169495254, 138681778, 1]));
     });
   }
@@ -678,6 +714,7 @@
   }
 
   function removeAiCarousel(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteBinaryPath(bytes, [1], (carousel) => {
       const {
         fields,
@@ -700,8 +737,8 @@
   function isAiOnlyCarousel(object) {
     try {
       return unknownFields(object).some((field) => {
+        if (field.no !== 408379376 || field.wire !== 2 || !containsMarker(field.data, AI_PANEL)) return false;
+        const bodies = wireFields(field.data, 1).filter((item) => item.wire === 2);
-        if (field.no !== 408379376 || field.wire !== 2) return false;
-        const bodies = wireFields(field.data).filter((field) => field.no === 1 && field.wire === 2);
         if (bodies.length !== 1) return false;
         const {
           headers,
@@ -714,7 +751,22 @@
     }
   }
 
+  function isAiOnlyAttributeShelf(object) {
+    try {
+      return unknownFields(object).some((field) => {
+        if (field.no !== 312131490 || field.wire !== 2 || !containsMarker(field.data, AI_PANEL)) return false;
+        const shelf = bytesField(field.data, 20, true);
+        if (!shelf) return false;
+        const items = wireFields(shelf, 17).filter((item) => item.wire === 2);
+        return items.length > 0 && items.every((item) => aiPathMatches(item.data, AI_ATTRIBUTE_ITEM));
+      });
+    } catch {
+      return false;
+    }
+  }
+
   function removeAiElement(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
       let result = rewriteFields(content, 386137609, removeAiQuickActions);
       result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteFields(data, 2185, removeAiActionBar));
@@ -724,6 +776,7 @@
   }
 
   function removeAiSummary(bytes) {
+    if (!containsMarker(bytes, AI_SUMMARY)) return bytes;
     const result = dropAiFields(bytes, 45, [], AI_SUMMARY, true);
     // Remove summary updates; keep inline playback commands.
     return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
@@ -748,6 +801,7 @@
           if (!panel.renderer) continue;
           changed =
             rewriteUnknownField(panel.renderer, 10, (footer) =>
+              containsMarker(footer, AI_PANEL) &&
               aiPathMatches(
                 footer,
                 [
@@ -763,16 +817,26 @@
       if (next.playerOverlays?.renderer)
         changed = rewriteUnknownField(next.playerOverlays.renderer, 37, removeAiElement) || changed;
       changed =
+        rewriteUnknownField(object, 216561405, (metadata) =>
+          containsMarker(metadata, AI_PANEL) ? rewriteBinaryPath(metadata, [1], removeAiElement) : metadata,
+        ) || changed;
-        rewriteUnknownField(object, 216561405, (metadata) => rewriteBinaryPath(metadata, [1], removeAiElement)) || changed;
       changed = rewriteUnknownField(object, 386137609, removeAiQuickActions) || changed;
       changed = rewriteUnknownField(object, 408379376, removeAiCarousel) || changed;
+      changed =
+        rewriteUnknownField(object, 312131490, (shelf) =>
+          containsMarker(shelf, AI_PANEL) ?
+          rewriteBinaryPath(shelf, [20], (content) => dropAiFields(content, 17, AI_ATTRIBUTE_ITEM)) :
+          shelf,
+        ) || changed;
       const content = object;
       if (content.element?.data) changed = rewriteUnknownField(content.element.data, 2185, removeAiActionBar) || changed;
       if (content.videoLockup) changed = rewriteUnknownField(content.videoLockup, 18, removeAiSummary) || changed;
       if (object.videoContent?.videoLockup)
         changed =
         rewriteUnknownField(object, 6, (bindings) =>
+          containsMarker(bindings, AI_SUMMARY) ?
+          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)) :
+          bindings,
-          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)),
         ) || changed;
     } catch (error) {
       console.log("YouTube AI controls: " + error);
@@ -782,8 +846,8 @@
 
   function bytesField(bytes, number, unique = false) {
     let first;
+    for (const field of wireFields(bytes, number)) {
+      if (field.wire !== 2) continue;
-    for (const field of wireFields(bytes)) {
-      if (field.no !== number || field.wire !== 2) continue;
       if (!unique) return field.data;
       if (first) return;
       first = field.data;
@@ -1058,7 +1122,7 @@
       const id = utf8.decode(state);
       if (id === ON_THE_GO_MENU_ID) {
         // Native entries can advertise the feature but open a Premium offer.
+        if (!containsMarker(model, PREMIUM_UPSELL) && !containsMarker(model, PREMIUM_BROWSE_ID)) return false;
-        if (!containsMarker(model, PREMIUM_UPSELL)) return false;
         replacement = index;
         source = item.data;
       }
@@ -1142,8 +1206,8 @@
     if (!updates) return;
     const available = new Set(),
       defined = new Set();
+    for (const field of wireFields(updates, 1)) {
+      if (field.wire !== 2) continue;
-    for (const field of wireFields(updates)) {
-      if (field.no !== 1 || field.wire !== 2) continue;
       const id = onTheGoResourceId(field.data);
       if (id) {
         available.add(id);
@@ -1151,14 +1215,21 @@
       }
       const report = binaryAt(field.data, [328964737]);
       if (!report) continue;
+      for (const item of wireFields(report, 1)) {
+        if (item.wire !== 2) continue;
-      for (const item of wireFields(report)) {
-        if (item.no !== 1 || item.wire !== 2) continue;
         const name = binaryAt(item.data, [1]);
+        const status = wireFields(item.data, 2).find((f) => f.wire === 0);
-        const status = wireFields(item.data).find((f) => f.no === 2 && f.wire === 0);
         // 1 = client has it; 2 = attached to response.
         if (name && status && [1, 2].includes(numberValue(status.data))) available.add(utf8.decode(name));
       }
     }
+    // Reuse a compatible native template when the client already has it.
+    const rootPrefix = ON_THE_GO_BUNDLE_TEMPLATE.slice(0, ON_THE_GO_BUNDLE_TEMPLATE.indexOf("|") + 1);
+    const existing = rootPrefix ? [...available].filter((value) => value.startsWith(rootPrefix)) : [];
+    if (existing.length === 1) return {
+      template: existing[0],
+      framework: framework
+    };
     const bundled = wireFields(decodeBase64(ON_THE_GO_RESOURCES_BASE64));
     const bundledIds = new Set(bundled.map((field) => onTheGoResourceId(field.data)));
     const missing = [];
@@ -1167,7 +1238,7 @@
       let resource = binaryAt(entry.data, [196886555]);
       let id = onTheGoResourceId(entry.data);
       const replacements = [];
+      for (const dep of wireFields(resource, 5).filter((f) => f.wire === 2)) {
-      for (const dep of wireFields(resource).filter((f) => f.no === 5 && f.wire === 2)) {
         const name = utf8.decode(dep.data);
         if (bundledIds.has(name) || available.has(name)) continue;
         // Match public component names; fragment IDs are version-specific.
@@ -1213,6 +1284,7 @@
   const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
   const PREMIUM_UPSELL = textEncoder.encode("PApremium_upsell");
   const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
+  const PLAYABLES_BROWSE_ID = textEncoder.encode("FEmini_app_destination");
 
   function isAdLayout(eml, blockStore) {
     const layout = eml?.split("|")[0];
@@ -1221,38 +1293,20 @@
 
   function containsMarker(bytes, marker = AD_TRACKING) {
     if (!marker.length) return true;
+    // Probe inside the marker: slashes are common throughout embedded URLs.
+    const pivot = marker.length >>> 1;
+    const last = bytes.length - marker.length + pivot;
+    for (let at = bytes.indexOf(marker[pivot], pivot); at >= 0 && at <= last; at = bytes.indexOf(marker[pivot], at + 1)) {
+      let i = 0;
+      while (i < marker.length && bytes[at - pivot + i] === marker[i]) i++;
+      if (i === marker.length) return true;
-    const end = bytes.length - marker.length;
-    let probes = 0,
-      windowStart = 0;
-    for (let i = bytes.indexOf(marker[0]); i >= 0 && i <= end; i = bytes.indexOf(marker[0], i + 1)) {
-      let matched = true;
-      for (let j = 1; j < marker.length; j++)
-        if (bytes[i + j] !== marker[j]) {
-          matched = false;
-          break;
-        }
-      if (matched) return true;
-      if (++probes === 8) {
-        // Sparse candidates: native search. Dense prefixes: direct scan.
-        if (i - windowStart < 256) return scanMarkerTail(bytes, marker, i + 1);
-        windowStart = i;
-        probes = 0;
-      }
-    }
-    return false;
-  }
-
-  function scanMarkerTail(bytes, marker, start) {
-    outer: for (let i = start; i <= bytes.length - marker.length; i++) {
-      for (let j = 0; j < marker.length; j++)
-        if (bytes[i + j] !== marker[j]) continue outer;
-      return true;
     }
     return false;
   }
 
   function hasVerticalLiveTarget(lockup) {
     let bytes = unknownFields(lockup).find((field) => field.no === 18 && field.wire === 2)?.data;
+    if (!bytes || !containsMarker(bytes, IMMERSIVE_LIVE)) return false;
     // Use primary tap target; avatars may link to another live stream.
     try {
       for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
@@ -1269,7 +1323,7 @@
     const params = item.tabRenderer?.endpoint?.browse?.params;
     if (!params) return false;
     try {
+      const target = wireFields(decodeBase64(decodeURIComponent(params)), 2).find((field) => field.wire === 2);
-      const target = wireFields(decodeBase64(decodeURIComponent(params))).find((field) => field.no === 2 && field.wire === 2);
       return !!target && sameBytes(target.data, STORE_TAB);
     } catch {
       return false;
@@ -1277,12 +1331,13 @@
   }
 
   function isPremiumBanner(bytes) {
+    if (!containsMarker(bytes, PREMIUM_BROWSE_ID)) return false;
     // Match banner CTA browse ID across locales.
     const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
 
     function matches(bytes, depth) {
       if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
+      const fields = wireFields(bytes, path[depth]).filter((field) => field.wire === 2);
-      const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
       // Executor has multiple commands; other hops are singletons.
       return (depth === 5 || fields.length === 1) && fields.some((field) => matches(field.data, depth + 1));
     }
@@ -1293,6 +1348,36 @@
     }
   }
 
+  function isBlockedListItem(bytes, blockGames) {
+    if (!containsMarker(bytes, PREMIUM_BROWSE_ID) && !(blockGames && containsMarker(bytes, PLAYABLES_BROWSE_ID))) return false;
+    try {
+      const id = binaryAt(bytes, [997, 3, 3, 169495254, 48687626, 2]);
+      return !!id && (sameBytes(id, PREMIUM_BROWSE_ID) || (blockGames && sameBytes(id, PLAYABLES_BROWSE_ID)));
+    } catch {
+      return false;
+    }
+  }
+
+  function removeHeaderPremiumButton(message) {
+    try {
+      return rewriteUnknownField(message, 13, (header) => {
+        if (!containsMarker(header, PREMIUM_BROWSE_ID)) return header;
+        return rewriteBinaryPath(
+          header,
+          [509923604, 2, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 508686415, 5, 520990934, 1],
+          (group) =>
+          rewriteFields(group, 1, (button) => {
+            if (!containsMarker(button, PREMIUM_BROWSE_ID)) return button;
+            const id = binaryAt(button, [461054335, 4, 169495254, 48687626, 2]);
+            return id && sameBytes(id, PREMIUM_BROWSE_ID) ? undefined : button;
+          }),
+        );
+      });
+    } catch {
+      return false;
+    }
+  }
+
   function isBlockedObject(object, blockGames, blockVerticalLive, blockStore) {
     if (
       isAdLayout(object.layoutRender?.eml, blockStore) ||
@@ -1307,6 +1392,7 @@
       field.wire === 2 &&
       (containsMarker(field.data) ||
         (field.no === 325515470 && isPremiumBanner(field.data)) ||
+        (field.no === 489973921 && isBlockedListItem(field.data, blockGames)) ||
         (blockStore && field.no === 400157044) ||
         field.no === 455507059 ||
         (blockVerticalLive && field.no === 519005951 && containsMarker(field.data, LIVE_BADGE)) ||
@@ -1326,6 +1412,7 @@
     } = {},
   ) {
     let changed = transformMenus(message);
+    changed = removeHeaderPremiumButton(message) || changed;
     if (onTheGo)
       try {
         changed = enableOnTheGo(message) || changed;
@@ -1358,7 +1445,8 @@
       // Classify before edits.
       let blocked =
         classify &&
+        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) ||
+          (blockAi && (isAiOnlyCarousel(object) || isAiOnlyAttributeShelf(object))));
-        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
       let empty = isAdLayout(object.renderInfo?.layoutRender?.eml, blockStore);
       if (classify && (blocked || empty)) return BLOCKED;
       if (blockAi) changed = removeAi(object) || changed;
@@ -1499,7 +1587,7 @@
     }
     if (player.playbackTracking) changed = removeField(player.playbackTracking, "pageadViewthroughconversion") || changed;
     const status = player.playabilityStatus;
+    if (status && !status.status) {
-    if (status) {
       const pip = status.pictureInPictureRender ?? {};
       setField(status, "pictureInPictureRender", pip);
       const ability = pip.pictureInPictureAbility ?? {};
@@ -1568,25 +1656,46 @@
     return changed;
   }
 
+  function isPremiumSettingUpsell(item) {
+    try {
+      return unknownFields(item).some((field) => {
+        if (field.no !== 61520386 || field.wire !== 2) return false;
+        const id = binaryAt(field.data, [1, 48687626, 2]);
+        return !!id && sameBytes(id, PREMIUM_BROWSE_ID);
+      });
+    } catch {
+      return false;
+    }
+  }
+
   function addPremiumSettings(message) {
     let changed = false;
+    for (const key of ["settingItems", "collectionItems"]) {
+      const items = message[key];
+      const keep = items.filter((item) => !isPremiumSettingUpsell(item));
+      if (keep.length !== items.length) {
+        setField(message, key, keep);
+        changed = true;
+      }
+    }
+    const endpoint = (enabled) => ({
+      setClientSettingEndpoint: {
+        settingData: {
+          clientSettingEnum: {
+            item: 151
-    visitObjects(message, (object) => {
-      const category = object;
-      if (category.categoryId !== 10135) return;
-      const endpoint = (enabled) => ({
-        setClientSettingEndpoint: {
-          settingData: {
-            clientSettingEnum: {
-              item: 151
-            },
-            boolValue: enabled,
           },
+          boolValue: enabled,
         },
+      },
+    });
+    // General (10005) and Playback (10135) hold PiP in settingItems; collectionItems keeps them empty.
+    for (const item of message.settingItems) {
+      const category = item.settingCategoryCollectionRenderer;
+      if (!category || (category.categoryId !== 10135 && category.categoryId !== 10005)) continue;
-      });
       if (
         !category.subSettings.some(
+          (sub) =>
+          sub.settingBooleanRenderer?.enableServiceEndpoint?.setClientSettingEndpoint?.settingData?.clientSettingEnum
-          (item) =>
-          item.settingBooleanRenderer?.enableServiceEndpoint?.setClientSettingEndpoint?.settingData?.clientSettingEnum
           ?.item === 151,
         )
       ) {
@@ -1602,25 +1711,27 @@
           },
         ]);
       }
+    }
+    for (const key of ["settingItems", "collectionItems"]) {
+      const items = message[key];
+      if (key === "collectionItems" && !items.length) continue;
+      const background = items.find((item) => item.backgroundPlayBackSettingRenderer)?.backgroundPlayBackSettingRenderer;
+      if (background) {
+        changed = setField(background, "backgroundPlayback", true) || changed;
+      } else {
+        changed = true;
+        setField(message, key, [
+          ...items,
+          {
+            backgroundPlayBackSettingRenderer: {
+              backgroundPlayback: true,
+              icon: {
+                iconType: 1093
+              },
-    });
-    const background = message.settingItems.find(
-      (item) => item.backgroundPlayBackSettingRenderer,
-    )?.backgroundPlayBackSettingRenderer;
-    if (background) {
-      changed = setField(background, "backgroundPlayback", true) || changed;
-    } else {
-      changed = true;
-      setField(message, "settingItems", [
-        ...message.settingItems,
-        {
-          backgroundPlayBackSettingRenderer: {
-            backgroundPlayback: true,
-            icon: {
-              iconType: 1093
             },
           },
+        ]);
+      }
-        },
-      ]);
     }
     return changed;
   }
@@ -1701,7 +1812,6 @@
       if (schema[kind] && !contentTypes.has(kind)) {
         if (lazyNames?.has(name)) continue;
         (lazyNames ??= new Set()).add(name);
-        const records = fields.filter((candidate) => candidate.spec?.[1] === name);
         state.type = type;
         state.deferred = true;
         Object.defineProperty(message, name, {
@@ -1709,8 +1819,8 @@
           configurable: true,
           get() {
             const value = repeated ?
+              fields.filter((record) => record.spec?.[1] === name).map((record) => readField(record, depth, state)) :
+              readField(field, depth, state);
-              records.map((record) => readField(record, depth, state)) :
-              readField(records[0], depth, state);
             Object.defineProperty(message, name, {
               value,
               enumerable: true,
@@ -1741,28 +1851,41 @@
     return true;
   }
 
+  function appendBytes(out, bytes) {
+    out.chunks.push(bytes);
+    out.length += bytes.length;
-  function encodeField(spec, value) {
-    const [no, , kind] = spec,
-    wire = kind === "bool" || kind === "uint" ? 0 : 2;
-    const data =
-      kind === "bytes" ?
-      value :
-      kind === "string" ?
-      textEncoder.encode(value) :
-      kind === "bool" ?
-      varint(value ? 1 : 0) :
-      kind === "uint" ?
-      varint(value) :
-      encodeMessage(kind, value);
-    return concatBytes(wire === 2 ? [varint(no * 8 + wire), varint(data.length), data] : [varint(no * 8), data]);
   }
 
+  function appendField(out, spec, value) {
+    const [no, , kind] = spec;
+    if (kind === "bool" || kind === "uint") {
+      appendBytes(out, varint(no * 8));
+      appendBytes(out, varint(kind === "bool" ? Number(!!value) : value));
+      return;
+    }
+    appendBytes(out, varint(no * 8 + 2));
+    if (kind === "bytes" || kind === "string") {
+      const bytes = kind === "bytes" ? value : textEncoder.encode(value);
+      appendBytes(out, varint(bytes.length));
+      appendBytes(out, bytes);
+      return;
+    }
+    // Reserve the length prefix. Children write directly to the same output.
+    const prefix = out.chunks.length;
+    out.chunks.push(EMPTY_BYTES);
+    const start = out.length;
+    appendMessage(out, kind, value);
+    const length = varint(out.length - start);
+    out.chunks[prefix] = length;
+    out.length += length.length;
+  }
+  const EMPTY_BYTES = new Uint8Array();
+
+  function appendMessage(out, type, message) {
-  function encodeMessage(type, message) {
     const state = message[wireState];
+    if (state && !state.changed) return appendBytes(out, state.bytes);
-    if (state && !state.changed) return state.bytes;
     // Filter or append repeated values; preserve survivor order.
+    const remaining = new Map(),
-    const chunks = [],
-      remaining = new Map(),
       handled = new Set();
     const identity = (value, kind) => (schema[kind] ? (value[wireState]?.bytes ?? value) : value);
 
@@ -1777,7 +1900,7 @@
     }
     for (const field of state?.fields ?? []) {
       if (!field.spec || !state.changed.has(field.spec[1])) {
+        appendBytes(out, field.raw);
-        chunks.push(field.raw);
         continue;
       }
       const [, name, kind, repeated] = field.spec;
@@ -1787,27 +1910,60 @@
         if (!pending.has(field.data)) continue;
         const value = pending.get(field.data);
         pending.delete(field.data);
+        if (!schema[kind] || !value[wireState]?.changed) appendBytes(out, field.raw);
+        else appendField(out, field.spec, value);
-        chunks.push(!schema[kind] || !value[wireState]?.changed ? field.raw : encodeField(field.spec, value));
       } else {
         const value = message[name];
+        if (value === undefined) continue;
+        if (identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed)) appendBytes(out, field.raw);
+        else appendField(out, field.spec, value);
-        if (value !== undefined)
-          chunks.push(
-            identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed) ?
-            field.raw :
-            encodeField(field.spec, value),
-          );
       }
     }
     for (const spec of schema[type]) {
       const [, name, , repeated] = spec;
       if (state && !state.changed.has(name)) continue;
       if (repeated && remaining.has(name)) {
+        for (const value of remaining.get(name).values()) appendField(out, spec, value);
-        for (const value of remaining.get(name).values()) chunks.push(encodeField(spec, value));
       } else if (!handled.has(name))
+        for (const value of values(spec)) appendField(out, spec, value);
+    }
+  }
+
+  function encodeChunks(type, message) {
+    const out = {
+      chunks: [],
+      length: 0
+    };
+    appendMessage(out, type, message);
+    return out;
+  }
+
+  function sameOutput(out, original) {
+    if (out.length !== original.length) return false;
+    let offset = 0;
+    for (const chunk of out.chunks) {
+      const start = offset;
+      offset += chunk.length;
+      if (chunk.buffer === original.buffer && chunk.byteOffset === original.byteOffset + start) continue;
+      if (!sameBytes(chunk, original.subarray(start, offset))) return false;
-        for (const value of values(spec)) chunks.push(encodeField(spec, value));
     }
+    return true;
+  }
+
+  function encodeField(spec, value) {
+    const out = {
+      chunks: [],
+      length: 0
+    };
+    appendField(out, spec, value);
+    return concatBytes(out.chunks);
+  }
+
+  function encodeMessage(type, message) {
+    const state = message[wireState];
+    if (state && !state.changed) return state.bytes;
+    const out = encodeChunks(type, message);
+    return state && sameOutput(out, state.bytes) ? state.bytes : concatBytes(out.chunks);
-    const output = concatBytes(chunks);
-    return state && sameBytes(output, state.bytes) ? state.bytes : output;
   }
 
   function codec(type) {
```
</details>

**key_gholts.js**（修改） · +23 / -5

<details>
<summary>展开差异（+23 / -5）</summary>

```diff
@@ -33,17 +33,34 @@
     );
   }
 
+  function clearKeys(platform, expected, purge = false) {
-  function clearKeys(platform, expected) {
     if (platform === undefined || expected === undefined) return;
     const config = readConfig();
     if (!Object.hasOwn(config, platform)) return;
     if (JSON.stringify(config[platform]) === JSON.stringify(expected)) {
+      const current = expected;
+      const previous = purge ?
+        [] :
+        keyCandidates(current)
+        .slice(0, 3)
+        .map(({
+          clientKey,
+          encryptKey
+        }) => ({
+          clientKey,
+          encryptKey,
+        }));
+      if (previous.length) {
+        if (current.clientKey === undefined && current.encryptKey === undefined) return;
+        config[platform] = {
+          previous
+        };
+      } else delete config[platform];
-      delete config[platform];
       return writeConfig(config);
     }
   }
 
+  function wireFields(bytes, fieldNumber) {
-  function wireFields(bytes) {
     const fields = [];
     let offset = 0;
 
@@ -85,6 +102,7 @@
         } while (byte & 128);
       } else throw new Error("Unsupported protobuf wire type " + wire);
       if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      if (fieldNumber !== undefined && no !== fieldNumber) continue;
       fields.push({
         no,
         wire,
@@ -97,8 +115,8 @@
 
   function bytesField(bytes, number, unique = false) {
     let first;
+    for (const field of wireFields(bytes, number)) {
+      if (field.wire !== 2) continue;
-    for (const field of wireFields(bytes)) {
-      if (field.no !== number || field.wire !== 2) continue;
       if (!unique) return field.data;
       if (first) return;
       first = field.data;
```
</details>

**ump_gholts.js**（修改） · +297 / -124

<details>
<summary>展开差异（+297 / -124）</summary>

```diff
@@ -172,6 +172,7 @@
       [2, "maximumPlaybackRate", "uint"],
     ],
     PlayabilityStatus: [
+      [1, "status", "uint"],
       [21, "pictureInPictureRender", "PictureInPictureSupportedRenderer"],
       [11, "backgroundPlayerRender", "BackgroundSupportedRenderer"],
     ],
@@ -285,7 +286,7 @@
     return new Uint8Array(bytes);
   }
 
+  function wireFields(bytes, fieldNumber) {
-  function wireFields(bytes) {
     const fields = [];
     let offset = 0;
 
@@ -327,6 +328,7 @@
         } while (byte & 128);
       } else throw new Error("Unsupported protobuf wire type " + wire);
       if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      if (fieldNumber !== undefined && no !== fieldNumber) continue;
       fields.push({
         no,
         wire,
@@ -353,15 +355,30 @@
       ...parseArguments()
     };
   }
+  // $argument is a string in Surge (JSON or key=value), an object in Loon ($argument.xxx).
-  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
   function parseArguments() {
     if (typeof $argument === "string") {
+      const raw = $argument.trim();
+      if (!raw) return {};
+      if (raw.startsWith("{")) {
+        if (raw.includes("{{{")) return {};
+        try {
+          return coerceValues(JSON.parse(raw));
+        } catch {
+          return {};
+        }
+      }
+      const parsed = {};
+      for (const part of raw.split("&")) {
+        const eq = part.indexOf("=");
+        if (eq <= 0) continue;
+        const key = part.slice(0, eq).trim();
+        const value = part.slice(eq + 1).trim();
+        if (!key || value.includes("{{{")) continue;
+        if (value === "true") parsed[key] = true;
+        else if (value === "false") parsed[key] = false;
-      if (!$argument || $argument.includes("{{{")) return {};
-      try {
-        return coerceValues(JSON.parse($argument));
-      } catch {
-        return {};
       }
+      return parsed;
     }
     if ($argument && typeof $argument === "object") return coerceValues({
       ...$argument
@@ -407,12 +424,29 @@
     );
   }
 
+  function clearKeys(platform, expected, purge = false) {
-  function clearKeys(platform, expected) {
     if (platform === undefined || expected === undefined) return;
     const config = readConfig();
     if (!Object.hasOwn(config, platform)) return;
     if (JSON.stringify(config[platform]) === JSON.stringify(expected)) {
+      const current = expected;
+      const previous = purge ?
+        [] :
+        keyCandidates(current)
+        .slice(0, 3)
+        .map(({
+          clientKey,
+          encryptKey
+        }) => ({
+          clientKey,
+          encryptKey,
+        }));
+      if (previous.length) {
+        if (current.clientKey === undefined && current.encryptKey === undefined) return;
+        config[platform] = {
+          previous
+        };
+      } else delete config[platform];
-      delete config[platform];
       return writeConfig(config);
     }
   }
@@ -537,7 +571,9 @@
           itags.add(itag);
           quality.itags.push(itag);
           const label = format.find((field) => field.no === 26 && field.wire === 2);
+          // Field 56: qualityOrdinal (1100 = 1080p Enhanced bitrate / Premium).
+          if (value(56) === 1100 || (label && /\bPremium\b/i.test(utf8.decode(label.data))))
+            (quality.premiumItags ??= []).push(itag);
-          if (label && /\bPremium\b/i.test(utf8.decode(label.data)))(quality.premiumItags ??= []).push(itag);
         }
         if (overflow || !validQuality(quality) || sameQuality(cache[id], quality)) continue;
         delete cache[id];
@@ -568,32 +604,49 @@
 
   function aiPathMatches(bytes, path, target = AI_PANEL, prefix = false) {
     if (!path.length) return prefix ? sameBytes(bytes.subarray(0, target.length), target) : sameBytes(bytes, target);
+    return wireFields(bytes, path[0]).some(
+      (field) => field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
-    return wireFields(bytes).some(
-      (field) => field.no === path[0] && field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
     );
   }
   const AI_CARD = [8, 2, 169495254, 138681778, 1];
+  const AI_BUTTON = [461054335, 4, 169495254, 138681778, 1];
+  const AI_MENU_ITEM = [489973921, 997, 3, 3, 169495254, 138681778, 1];
+  const AI_ATTRIBUTE_ITEM = [
+    2, 36905, 1, 1, 168777401, 5, 413471385, 1, 482513220, 997, 3, 3, 169495254, 174116574, 1, 204158123, 170382688, 1,
+    169495254, 138681778, 1,
+  ];
 
   function dropAiFields(bytes, no, path, target = AI_PANEL, prefix = false) {
+    return rewriteFields(bytes, no, (data) =>
+      containsMarker(data, target) && aiPathMatches(data, path, target, prefix) ? undefined : data,
+    );
+  }
+
+  function dropAiMenuItems(bytes, no) {
+    return rewriteFields(bytes, no, (data) =>
+      containsMarker(data, AI_PANEL) && (aiPathMatches(data, AI_BUTTON) || aiPathMatches(data, AI_MENU_ITEM)) ?
+      undefined :
+      data,
+    );
-    return rewriteFields(bytes, no, (data) => (aiPathMatches(data, path, target, prefix) ? undefined : data));
   }
 
   function removeAiActionBar(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteFields(bytes, 1, (button) =>
+      containsMarker(button, AI_PANEL) ?
+      aiPathMatches(button, [10, ...AI_BUTTON]) || aiPathMatches(button, [10, ...AI_MENU_ITEM]) ?
-      aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
       undefined :
+      rewriteBinaryPath(button, [10, 37098], (menu) => dropAiMenuItems(dropAiMenuItems(menu, 2), 3)) :
+      button,
-      rewriteBinaryPath(button, [10, 37098], (menu) =>
-        dropAiFields(menu, 3, [489973921, 997, 3, 3, 169495254, 138681778, 1]),
-      ),
     );
   }
 
   function removeAiQuickActions(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteFields(bytes, 10, (button) => {
+      if (!containsMarker(button, AI_PANEL)) return button;
+      if (aiPathMatches(button, [15, ...AI_BUTTON]) || aiPathMatches(button, [15, ...AI_MENU_ITEM])) return;
+      const primary = rewriteBinaryPath(button, [15, 37098], (menu) => dropAiMenuItems(dropAiMenuItems(menu, 2), 3));
-      if (aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1])) return;
-      const primary = rewriteBinaryPath(button, [15, 37098], (menu) =>
-        dropAiFields(menu, 3, [461054335, 4, 169495254, 138681778, 1]),
-      );
       return rewriteBinaryPath(primary, [6], (menu) => dropAiFields(menu, 3, [4, 16, 461054335, 4, 169495254, 138681778, 1]));
     });
   }
@@ -609,6 +662,7 @@
   }
 
   function removeAiCarousel(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteBinaryPath(bytes, [1], (carousel) => {
       const {
         fields,
@@ -631,8 +685,8 @@
   function isAiOnlyCarousel(object) {
     try {
       return unknownFields(object).some((field) => {
+        if (field.no !== 408379376 || field.wire !== 2 || !containsMarker(field.data, AI_PANEL)) return false;
+        const bodies = wireFields(field.data, 1).filter((item) => item.wire === 2);
-        if (field.no !== 408379376 || field.wire !== 2) return false;
-        const bodies = wireFields(field.data).filter((field) => field.no === 1 && field.wire === 2);
         if (bodies.length !== 1) return false;
         const {
           headers,
@@ -645,7 +699,22 @@
     }
   }
 
+  function isAiOnlyAttributeShelf(object) {
+    try {
+      return unknownFields(object).some((field) => {
+        if (field.no !== 312131490 || field.wire !== 2 || !containsMarker(field.data, AI_PANEL)) return false;
+        const shelf = bytesField(field.data, 20, true);
+        if (!shelf) return false;
+        const items = wireFields(shelf, 17).filter((item) => item.wire === 2);
+        return items.length > 0 && items.every((item) => aiPathMatches(item.data, AI_ATTRIBUTE_ITEM));
+      });
+    } catch {
+      return false;
+    }
+  }
+
   function removeAiElement(bytes) {
+    if (!containsMarker(bytes, AI_PANEL)) return bytes;
     return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
       let result = rewriteFields(content, 386137609, removeAiQuickActions);
       result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteFields(data, 2185, removeAiActionBar));
@@ -655,6 +724,7 @@
   }
 
   function removeAiSummary(bytes) {
+    if (!containsMarker(bytes, AI_SUMMARY)) return bytes;
     const result = dropAiFields(bytes, 45, [], AI_SUMMARY, true);
     // Remove summary updates; keep inline playback commands.
     return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
@@ -679,6 +749,7 @@
           if (!panel.renderer) continue;
           changed =
             rewriteUnknownField(panel.renderer, 10, (footer) =>
+              containsMarker(footer, AI_PANEL) &&
               aiPathMatches(
                 footer,
                 [
@@ -694,16 +765,26 @@
       if (next.playerOverlays?.renderer)
         changed = rewriteUnknownField(next.playerOverlays.renderer, 37, removeAiElement) || changed;
       changed =
+        rewriteUnknownField(object, 216561405, (metadata) =>
+          containsMarker(metadata, AI_PANEL) ? rewriteBinaryPath(metadata, [1], removeAiElement) : metadata,
+        ) || changed;
-        rewriteUnknownField(object, 216561405, (metadata) => rewriteBinaryPath(metadata, [1], removeAiElement)) || changed;
       changed = rewriteUnknownField(object, 386137609, removeAiQuickActions) || changed;
       changed = rewriteUnknownField(object, 408379376, removeAiCarousel) || changed;
+      changed =
+        rewriteUnknownField(object, 312131490, (shelf) =>
+          containsMarker(shelf, AI_PANEL) ?
+          rewriteBinaryPath(shelf, [20], (content) => dropAiFields(content, 17, AI_ATTRIBUTE_ITEM)) :
+          shelf,
+        ) || changed;
       const content = object;
       if (content.element?.data) changed = rewriteUnknownField(content.element.data, 2185, removeAiActionBar) || changed;
       if (content.videoLockup) changed = rewriteUnknownField(content.videoLockup, 18, removeAiSummary) || changed;
       if (object.videoContent?.videoLockup)
         changed =
         rewriteUnknownField(object, 6, (bindings) =>
+          containsMarker(bindings, AI_SUMMARY) ?
+          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)) :
+          bindings,
-          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)),
         ) || changed;
     } catch (error) {
       console.log("YouTube AI controls: " + error);
@@ -713,8 +794,8 @@
 
   function bytesField(bytes, number, unique = false) {
     let first;
+    for (const field of wireFields(bytes, number)) {
+      if (field.wire !== 2) continue;
-    for (const field of wireFields(bytes)) {
-      if (field.no !== number || field.wire !== 2) continue;
       if (!unique) return field.data;
       if (first) return;
       first = field.data;
@@ -989,7 +1070,7 @@
       const id = utf8.decode(state);
       if (id === ON_THE_GO_MENU_ID) {
         // Native entries can advertise the feature but open a Premium offer.
+        if (!containsMarker(model, PREMIUM_UPSELL) && !containsMarker(model, PREMIUM_BROWSE_ID)) return false;
-        if (!containsMarker(model, PREMIUM_UPSELL)) return false;
         replacement = index;
         source = item.data;
       }
@@ -1073,8 +1154,8 @@
     if (!updates) return;
     const available = new Set(),
       defined = new Set();
+    for (const field of wireFields(updates, 1)) {
+      if (field.wire !== 2) continue;
-    for (const field of wireFields(updates)) {
-      if (field.no !== 1 || field.wire !== 2) continue;
       const id = onTheGoResourceId(field.data);
       if (id) {
         available.add(id);
@@ -1082,14 +1163,21 @@
       }
       const report = binaryAt(field.data, [328964737]);
       if (!report) continue;
+      for (const item of wireFields(report, 1)) {
+        if (item.wire !== 2) continue;
-      for (const item of wireFields(report)) {
-        if (item.no !== 1 || item.wire !== 2) continue;
         const name = binaryAt(item.data, [1]);
+        const status = wireFields(item.data, 2).find((f) => f.wire === 0);
-        const status = wireFields(item.data).find((f) => f.no === 2 && f.wire === 0);
         // 1 = client has it; 2 = attached to response.
         if (name && status && [1, 2].includes(numberValue(status.data))) available.add(utf8.decode(name));
       }
     }
+    // Reuse a compatible native template when the client already has it.
+    const rootPrefix = ON_THE_GO_BUNDLE_TEMPLATE.slice(0, ON_THE_GO_BUNDLE_TEMPLATE.indexOf("|") + 1);
+    const existing = rootPrefix ? [...available].filter((value) => value.startsWith(rootPrefix)) : [];
+    if (existing.length === 1) return {
+      template: existing[0],
+      framework: framework
+    };
     const bundled = wireFields(decodeBase64(ON_THE_GO_RESOURCES_BASE64));
     const bundledIds = new Set(bundled.map((field) => onTheGoResourceId(field.data)));
     const missing = [];
@@ -1098,7 +1186,7 @@
       let resource = binaryAt(entry.data, [196886555]);
       let id = onTheGoResourceId(entry.data);
       const replacements = [];
+      for (const dep of wireFields(resource, 5).filter((f) => f.wire === 2)) {
-      for (const dep of wireFields(resource).filter((f) => f.no === 5 && f.wire === 2)) {
         const name = utf8.decode(dep.data);
         if (bundledIds.has(name) || available.has(name)) continue;
         // Match public component names; fragment IDs are version-specific.
@@ -1144,6 +1232,7 @@
   const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
   const PREMIUM_UPSELL = textEncoder.encode("PApremium_upsell");
   const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
+  const PLAYABLES_BROWSE_ID = textEncoder.encode("FEmini_app_destination");
 
   function isAdLayout(eml, blockStore) {
     const layout = eml?.split("|")[0];
@@ -1152,38 +1241,20 @@
 
   function containsMarker(bytes, marker = AD_TRACKING) {
     if (!marker.length) return true;
+    // Probe inside the marker: slashes are common throughout embedded URLs.
+    const pivot = marker.length >>> 1;
+    const last = bytes.length - marker.length + pivot;
+    for (let at = bytes.indexOf(marker[pivot], pivot); at >= 0 && at <= last; at = bytes.indexOf(marker[pivot], at + 1)) {
+      let i = 0;
+      while (i < marker.length && bytes[at - pivot + i] === marker[i]) i++;
+      if (i === marker.length) return true;
-    const end = bytes.length - marker.length;
-    let probes = 0,
-      windowStart = 0;
-    for (let i = bytes.indexOf(marker[0]); i >= 0 && i <= end; i = bytes.indexOf(marker[0], i + 1)) {
-      let matched = true;
-      for (let j = 1; j < marker.length; j++)
-        if (bytes[i + j] !== marker[j]) {
-          matched = false;
-          break;
-        }
-      if (matched) return true;
-      if (++probes === 8) {
-        // Sparse candidates: native search. Dense prefixes: direct scan.
-        if (i - windowStart < 256) return scanMarkerTail(bytes, marker, i + 1);
-        windowStart = i;
-        probes = 0;
-      }
-    }
-    return false;
-  }
-
-  function scanMarkerTail(bytes, marker, start) {
-    outer: for (let i = start; i <= bytes.length - marker.length; i++) {
-      for (let j = 0; j < marker.length; j++)
-        if (bytes[i + j] !== marker[j]) continue outer;
-      return true;
     }
     return false;
   }
 
   function hasVerticalLiveTarget(lockup) {
     let bytes = unknownFields(lockup).find((field) => field.no === 18 && field.wire === 2)?.data;
+    if (!bytes || !containsMarker(bytes, IMMERSIVE_LIVE)) return false;
     // Use primary tap target; avatars may link to another live stream.
     try {
       for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
@@ -1200,7 +1271,7 @@
     const params = item.tabRenderer?.endpoint?.browse?.params;
     if (!params) return false;
     try {
+      const target = wireFields(decodeBase64(decodeURIComponent(params)), 2).find((field) => field.wire === 2);
-      const target = wireFields(decodeBase64(decodeURIComponent(params))).find((field) => field.no === 2 && field.wire === 2);
       return !!target && sameBytes(target.data, STORE_TAB);
     } catch {
       return false;
@@ -1208,12 +1279,13 @@
   }
 
   function isPremiumBanner(bytes) {
+    if (!containsMarker(bytes, PREMIUM_BROWSE_ID)) return false;
     // Match banner CTA browse ID across locales.
     const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
 
     function matches(bytes, depth) {
       if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
+      const fields = wireFields(bytes, path[depth]).filter((field) => field.wire === 2);
-      const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
       // Executor has multiple commands; other hops are singletons.
       return (depth === 5 || fields.length === 1) && fields.some((field) => matches(field.data, depth + 1));
     }
@@ -1224,6 +1296,36 @@
     }
   }
 
+  function isBlockedListItem(bytes, blockGames) {
+    if (!containsMarker(bytes, PREMIUM_BROWSE_ID) && !(blockGames && containsMarker(bytes, PLAYABLES_BROWSE_ID))) return false;
+    try {
+      const id = binaryAt(bytes, [997, 3, 3, 169495254, 48687626, 2]);
+      return !!id && (sameBytes(id, PREMIUM_BROWSE_ID) || (blockGames && sameBytes(id, PLAYABLES_BROWSE_ID)));
+    } catch {
+      return false;
+    }
+  }
+
+  function removeHeaderPremiumButton(message) {
+    try {
+      return rewriteUnknownField(message, 13, (header) => {
+        if (!containsMarker(header, PREMIUM_BROWSE_ID)) return header;
+        return rewriteBinaryPath(
+          header,
+          [509923604, 2, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 508686415, 5, 520990934, 1],
+          (group) =>
+          rewriteFields(group, 1, (button) => {
+            if (!containsMarker(button, PREMIUM_BROWSE_ID)) return button;
+            const id = binaryAt(button, [461054335, 4, 169495254, 48687626, 2]);
+            return id && sameBytes(id, PREMIUM_BROWSE_ID) ? undefined : button;
+          }),
+        );
+      });
+    } catch {
+      return false;
+    }
+  }
+
   function isBlockedObject(object, blockGames, blockVerticalLive, blockStore) {
     if (
       isAdLayout(object.layoutRender?.eml, blockStore) ||
@@ -1238,6 +1340,7 @@
       field.wire === 2 &&
       (containsMarker(field.data) ||
         (field.no === 325515470 && isPremiumBanner(field.data)) ||
+        (field.no === 489973921 && isBlockedListItem(field.data, blockGames)) ||
         (blockStore && field.no === 400157044) ||
         field.no === 455507059 ||
         (blockVerticalLive && field.no === 519005951 && containsMarker(field.data, LIVE_BADGE)) ||
@@ -1257,6 +1360,7 @@
     } = {},
   ) {
     let changed = transformMenus(message);
+    changed = removeHeaderPremiumButton(message) || changed;
     if (onTheGo)
       try {
         changed = enableOnTheGo(message) || changed;
@@ -1289,7 +1393,8 @@
       // Classify before edits.
       let blocked =
         classify &&
+        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) ||
+          (blockAi && (isAiOnlyCarousel(object) || isAiOnlyAttributeShelf(object))));
-        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
       let empty = isAdLayout(object.renderInfo?.layoutRender?.eml, blockStore);
       if (classify && (blocked || empty)) return BLOCKED;
       if (blockAi) changed = removeAi(object) || changed;
@@ -1430,7 +1535,7 @@
     }
     if (player.playbackTracking) changed = removeField(player.playbackTracking, "pageadViewthroughconversion") || changed;
     const status = player.playabilityStatus;
+    if (status && !status.status) {
-    if (status) {
       const pip = status.pictureInPictureRender ?? {};
       setField(status, "pictureInPictureRender", pip);
       const ability = pip.pictureInPictureAbility ?? {};
@@ -1526,7 +1631,6 @@
       if (schema[kind] && !contentTypes.has(kind)) {
         if (lazyNames?.has(name)) continue;
         (lazyNames ??= new Set()).add(name);
-        const records = fields.filter((candidate) => candidate.spec?.[1] === name);
         state.type = type;
         state.deferred = true;
         Object.defineProperty(message, name, {
@@ -1534,8 +1638,8 @@
           configurable: true,
           get() {
             const value = repeated ?
+              fields.filter((record) => record.spec?.[1] === name).map((record) => readField(record, depth, state)) :
+              readField(field, depth, state);
-              records.map((record) => readField(record, depth, state)) :
-              readField(records[0], depth, state);
             Object.defineProperty(message, name, {
               value,
               enumerable: true,
@@ -1566,28 +1670,41 @@
     return true;
   }
 
+  function appendBytes(out, bytes) {
+    out.chunks.push(bytes);
+    out.length += bytes.length;
-  function encodeField(spec, value) {
-    const [no, , kind] = spec,
-    wire = kind === "bool" || kind === "uint" ? 0 : 2;
-    const data =
-      kind === "bytes" ?
-      value :
-      kind === "string" ?
-      textEncoder.encode(value) :
-      kind === "bool" ?
-      varint(value ? 1 : 0) :
-      kind === "uint" ?
-      varint(value) :
-      encodeMessage(kind, value);
-    return concatBytes(wire === 2 ? [varint(no * 8 + wire), varint(data.length), data] : [varint(no * 8), data]);
   }
 
+  function appendField(out, spec, value) {
+    const [no, , kind] = spec;
+    if (kind === "bool" || kind === "uint") {
+      appendBytes(out, varint(no * 8));
+      appendBytes(out, varint(kind === "bool" ? Number(!!value) : value));
+      return;
+    }
+    appendBytes(out, varint(no * 8 + 2));
+    if (kind === "bytes" || kind === "string") {
+      const bytes = kind === "bytes" ? value : textEncoder.encode(value);
+      appendBytes(out, varint(bytes.length));
+      appendBytes(out, bytes);
+      return;
+    }
+    // Reserve the length prefix. Children write directly to the same output.
+    const prefix = out.chunks.length;
+    out.chunks.push(EMPTY_BYTES);
+    const start = out.length;
+    appendMessage(out, kind, value);
+    const length = varint(out.length - start);
+    out.chunks[prefix] = length;
+    out.length += length.length;
+  }
+  const EMPTY_BYTES = new Uint8Array();
+
+  function appendMessage(out, type, message) {
-  function encodeMessage(type, message) {
     const state = message[wireState];
+    if (state && !state.changed) return appendBytes(out, state.bytes);
-    if (state && !state.changed) return state.bytes;
     // Filter or append repeated values; preserve survivor order.
+    const remaining = new Map(),
-    const chunks = [],
-      remaining = new Map(),
       handled = new Set();
     const identity = (value, kind) => (schema[kind] ? (value[wireState]?.bytes ?? value) : value);
 
@@ -1602,7 +1719,7 @@
     }
     for (const field of state?.fields ?? []) {
       if (!field.spec || !state.changed.has(field.spec[1])) {
+        appendBytes(out, field.raw);
-        chunks.push(field.raw);
         continue;
       }
       const [, name, kind, repeated] = field.spec;
@@ -1612,27 +1729,60 @@
         if (!pending.has(field.data)) continue;
         const value = pending.get(field.data);
         pending.delete(field.data);
+        if (!schema[kind] || !value[wireState]?.changed) appendBytes(out, field.raw);
+        else appendField(out, field.spec, value);
-        chunks.push(!schema[kind] || !value[wireState]?.changed ? field.raw : encodeField(field.spec, value));
       } else {
         const value = message[name];
+        if (value === undefined) continue;
+        if (identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed)) appendBytes(out, field.raw);
+        else appendField(out, field.spec, value);
-        if (value !== undefined)
-          chunks.push(
-            identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed) ?
-            field.raw :
-            encodeField(field.spec, value),
-          );
       }
     }
     for (const spec of schema[type]) {
       const [, name, , repeated] = spec;
       if (state && !state.changed.has(name)) continue;
       if (repeated && remaining.has(name)) {
+        for (const value of remaining.get(name).values()) appendField(out, spec, value);
-        for (const value of remaining.get(name).values()) chunks.push(encodeField(spec, value));
       } else if (!handled.has(name))
+        for (const value of values(spec)) appendField(out, spec, value);
-        for (const value of values(spec)) chunks.push(encodeField(spec, value));
     }
+  }
+
+  function encodeChunks(type, message) {
+    const out = {
+      chunks: [],
+      length: 0
+    };
+    appendMessage(out, type, message);
+    return out;
+  }
+
+  function sameOutput(out, original) {
+    if (out.length !== original.length) return false;
+    let offset = 0;
+    for (const chunk of out.chunks) {
+      const start = offset;
+      offset += chunk.length;
+      if (chunk.buffer === original.buffer && chunk.byteOffset === original.byteOffset + start) continue;
+      if (!sameBytes(chunk, original.subarray(start, offset))) return false;
+    }
+    return true;
+  }
+
+  function encodeField(spec, value) {
+    const out = {
+      chunks: [],
+      length: 0
+    };
+    appendField(out, spec, value);
+    return concatBytes(out.chunks);
+  }
+
+  function encodeMessage(type, message) {
+    const state = message[wireState];
+    if (state && !state.changed) return state.bytes;
+    const out = encodeChunks(type, message);
+    return state && sameOutput(out, state.bytes) ? state.bytes : concatBytes(out.chunks);
-    const output = concatBytes(chunks);
-    return state && sameBytes(output, state.bytes) ? state.bytes : output;
   }
 
   function codec(type) {
@@ -1728,7 +1878,6 @@
       return value;
     }
     readPart() {
-      const start = this.offset;
       const type = this.readVarint(),
         length = this.readVarint();
       if (length > this.buffer.length - this.offset)
@@ -1739,9 +1888,7 @@
       this.offset += length;
       return {
         type,
+        data
-        data,
-        originalData: data,
-        raw: this.buffer.subarray(start, this.offset),
       };
     }
     get hasNext() {
@@ -1772,12 +1919,15 @@
       for (let index = 1, shift = size === 5 ? 0 : 8 - size; index < size; index++, shift += 8)
         this.writeByte(Math.floor(value / 2 ** shift));
     }
+    writeHeader(type, length) {
+      this.writeVarint(type);
+      this.writeVarint(length);
+    }
     writePart({
       type,
       data
     }) {
+      this.writeHeader(type, data.length);
-      this.writeVarint(type);
-      this.writeVarint(data.length);
       this.ensureCapacity(data.length);
       this.buffer.set(data, this.length);
       this.length += data.length;
@@ -1793,7 +1943,7 @@
     const reader = new UmpReader(body),
       chunks = [];
     const players = [];
+    let unchangedStart = 0;
-    let changed = false;
     let rewriteNextPart = false;
     async function rewritePayload(bytes) {
       const part = envelopeCodec.fromBinary(bytes);
@@ -1825,38 +1975,60 @@
       if (options.autoHd !== false)
         for (const item of content.contents)
           if (item.player) players.push(item.player);
+      if (!transformWatch(content, options)) return;
+      const output = encodeChunks("OnesieInnertubeResponse", content);
+      if (sameOutput(output, plaintext)) return;
+      const compressed = gzipped ? await transformGzip(gzipInput(output.chunks), false) : concatBytes(output.chunks);
-      if (!transformWatch(content, options)) return bytes;
-      const output = contentCodec.toBinary(content);
-      if (sameBytes(output, plaintext)) return bytes;
-      const compressed = gzipped ? await transformGzip(output, false) : output;
       const encrypted = crypto.encrypt(compressed);
       setField(part, "encryptedContent", encrypted.encryptedContent);
       setField(part, "hmac", encrypted.hmac);
+      return encodeChunks("EncryptedResponsePart", part);
-      return envelopeCodec.toBinary(part);
     }
     while (reader.hasNext) {
+      const start = reader.offset;
       const part = reader.readPart();
       if (part.type === 10) {
+        const type = wireFields(part.data, 1).find((field) => field.wire === 0);
-        const type = wireFields(part.data).find((field) => field.no === 1 && field.wire === 0);
         rewriteNextPart = !!type && numberValue(type.data) === 25;
       } else if (part.type === 11 && rewriteNextPart) {
-        part.data = await rewritePayload(part.data);
         rewriteNextPart = false;
+        const output = await rewritePayload(part.data);
+        if (!output) continue;
+        const header = new UmpWriter(10);
+        header.writeHeader(part.type, output.length);
+        chunks.push(body.subarray(unchangedStart, start), header.finish());
+        for (const chunk of output.chunks) chunks.push(chunk);
+        unchangedStart = reader.offset;
-      }
-      if (part.data === part.originalData) chunks.push(part.raw);
-      else {
-        changed = true;
-        const writer = new UmpWriter(part.data.length + 10);
-        writer.writePart(part);
-        chunks.push(writer.finish());
       }
     }
+    if (!chunks.length) return {
+      body,
+      players
+    };
+    chunks.push(body.subarray(unchangedStart));
     return {
+      body: concatBytes(chunks),
-      body: changed ? concatBytes(chunks) : body,
       players
     };
   }
+
+  function gzipInput(chunks) {
+    // Consecutive wire fields usually occupy one span of the original buffer.
+    const spans = [];
+    for (const chunk of chunks) {
+      if (!chunk.length) continue;
+      const last = spans[spans.length - 1];
+      if (last && last.buffer === chunk.buffer && last.byteOffset + last.byteLength === chunk.byteOffset) {
+        spans[spans.length - 1] = new Uint8Array(chunk.buffer, last.byteOffset, last.byteLength + chunk.byteLength);
+      } else {
+        // Bound the number of writes for heavily fragmented edits.
+        if (spans.length === 32) return [concatBytes(chunks)];
+        spans.push(chunk);
+      }
+    }
+    return spans;
+  }
+  async function transformGzip(input, decompress) {
-  async function transformGzip(bytes, decompress) {
     const stream = decompress ? new DecompressionStream("gzip") : new CompressionStream("gzip");
     const reader = stream.readable.getReader();
     const writer = stream.writable.getWriter();
@@ -1873,10 +2045,10 @@
         if (decompress && length > 16 * 1024 * 1024) throw new Error("UMP decompression exceeds 16 MiB");
         chunks.push(value);
       }
+      return chunks.length === 1 ? chunks[0] : concatBytes(chunks);
-      return concatBytes(chunks);
     })();
     const writing = (async () => {
+      for (const bytes of Array.isArray(input) ? input : [input]) await writer.write(bytes);
-      await writer.write(bytes);
       await writer.close();
     })();
     try {
@@ -2301,6 +2473,7 @@
       if (contentType && !/^application\/vnd\.yt-ump(?:\s*;|\s*$)/i.test(contentType)) return $done();
       platform = platformKey($request);
       expected = readConfig()[platform];
+      if (expected === undefined) return $done();
       const keys = [];
       for (const pair of keyCandidates(expected)) {
         try {
@@ -2311,7 +2484,7 @@
         }
       }
       if (!keys.length) {
+        invalidStoredKey = true;
-        invalidStoredKey = expected !== undefined;
         throw new Error("YouTubeConfig requires a valid stored clientKey");
       }
       const options = readOptions({
@@ -2326,7 +2499,7 @@
       console.log(String(error));
       if (invalidStoredKey || error?.message === "HMAC verification failed") {
         try {
+          clearKeys(platform, expected, invalidStoredKey);
-          clearKeys(platform, expected);
         } catch (storeError) {
           console.log("YouTube key recovery: " + storeError);
         }
```
</details>

**bilibili.lpx**（修改） · +7 / -6

<details>
<summary>展开差异（+7 / -6）</summary>

```diff
@@ -2,7 +2,7 @@
 #!desc=没有广告的哔哩哔哩更值得干杯。
 #!author=RuCu6[https://github.com/RuCu6], kokoryh[https://github.com/kokoryh], 可莉🅥[https://gitlab.com/lodepuly/vpn_tool]
 #!icon=https://rucu6.pages.dev/Icons/app/bilibili.png
+#!date=2026-12-01 05:56
-#!date=2026-11-18 09:05
 #!loon_version=3.5.1(978)
 
 [Argument]
@@ -10,6 +10,8 @@
 optimizeRequest=switch, true, false, tag=开启「评论区」加载优化, desc=true:开启 false:关闭
 purifyComment=switch, true, false, tag=过滤「评论区」置顶广告, desc=true:开启 false:关闭
 sponsorBlock=switch, true, false, tag=过滤「视频内」插播广告, desc=true:开启 false:关闭
+optimizeCdn=switch, false, true, tag=开启「CDN」优化（BETA）, desc=true:开启 false:关闭
+cdnHost=select, "upos-sz-mirrorcos.bilivideo.com", "upos-sz-mirrorali.bilivideo.com", tag=配置「自定义CDN」, desc=cos:腾讯云 ali:阿里云
 logLevel=select, "error", "warn", "info", "debug", "off", tag=配置「日志等级」, desc=日志等级
 
 [Rule]
@@ -50,11 +52,10 @@
 response if ${url} ~= /^https:\/\/api\.bilibili\.com\/pgc\/view\/v2\/app\/season\?/i then response.json.jq("del(.data.payment)")
 
 # 直播间
+response if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/(?:app-interface\/v2\/index\/feed|app-room\/v1\/index\/getInfoBy(?:Room|User))\?/i then response.json.jq(".data |= (del(.play_together_info, .play_together_info_v2, .activity_banner_info) | if .big_card_info then .big_card_info = null end | if .function_card then .function_card[] = null end | if .new_tab_info.outer_list then .new_tab_info.outer_list |= map(select(.biz_id != 33)) end | if .new_tab_info.candidate_list and .new_tab_info.v2_outer_list then .new_tab_info.candidate_list |= map(select(.biz_id | IN(33, 36, 162, 186) | not)) | .new_tab_info.v2_outer_list |= map(if .indices then .indices |= map(select(IN(33, 36, 162, 186) | not)) else . end) end | if .card_list then .card_list |= map(select(.card_type | IN(\"banner_v2\", \"activity_card_v1\") | not)) end | reduce ([[\"show_reserve_status\"], false], [[\"reserve_info\", \"show_reserve_status\"], false], [[\"shopping_info\", \"is_show\"], 0]) as [$path, $value] (.; if getpath($path) then setpath($path; $value) end))")
-response if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/(?:app-interface\/v2\/index\/feed|app-room\/v1\/index\/getInfoBy(?:Room|User))\?/i then response.json.jq(".data |= (del(.play_together_info, .play_together_info_v2, .activity_banner_info) | if .function_card then .function_card[] = null end | if .new_tab_info.outer_list then .new_tab_info.outer_list |= map(select(.biz_id != 33)) end | if .card_list then .card_list |= map(select(.card_type | IN(\"banner_v2\", \"activity_card_v1\") | not)) end | reduce ([[\"show_reserve_status\"], false], [[\"reserve_info\", \"show_reserve_status\"], false], [[\"shopping_info\", \"is_show\"], 0]) as [$path, $value] (.; if getpath($path) then setpath($path; $value) end))")
 
 # 开屏广告
 request if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/peak\/download/i then reject_dict(200)
-response if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/(?:app-interface\/v2\/index\/feed|app-room\/v1\/index\/getInfoBy(?:Room|User))\?/i then response.json.jq(".data |= (del(.play_together_info, .play_together_info_v2, .activity_banner_info) | if .function_card then .function_card[] = null end | if .new_tab_info.outer_list then .new_tab_info.outer_list |= map(select(.biz_id != 33)) end | if .card_list then .card_list |= map(select(.card_type | IN(\"banner_v2\", \"activity_card_v1\") | not)) end | reduce ([[\"show_reserve_status\"], false], [[\"reserve_info\", \"show_reserve_status\"], false], [[\"shopping_info\", \"is_show\"], 0]) as [$path, $value] (.; if getpath($path) then setpath($path; $value) end))")
 #response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/splash\/list\?/i then response.body.mock("text", "OK", 200)
 #response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/splash\/(show|event\/list2)\?/i then response.json.jq(".data |= with_entries(if .key | IN(\"show\", \"event_list\") then .value = [] else . end)")
 
@@ -113,8 +114,8 @@
 
 [Script]
 request if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.view(unite)?\.v1\.View\/ViewProgress|community\.service\.dm\.v1\.DM\/DmSegMobile)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/request.js", {${logLevel}}) with enable=${sponsorBlock}, tag="bilibili_airborne", requires_body=true, binary_body_mode=true
+request if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.viewunite\.v1\.View\/View|main\.community\.reply\.v1\.Reply\/MainList)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/request.js", {${purifyComment}, ${optimizeCdn}, ${cdnHost}, ${logLevel}}) with enable=${optimizeRequest}, tag="bilibili_request", requires_body=true, binary_body_mode=true
+response if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.(?:dynamic\.v2\.Dynamic\/DynAll|playerunite\.v1\.Player\/PlayViewUnite|playurl\.v1\.PlayURL\/PlayView|show\.v1\.Popular\/Index|view(unite)?\.v1\.View\/(?:AIRelateAsync|RelatesFeed|View|ViewProgress))|community\.service\.dm\.v1\.DM\/DmView|main\.community\.reply\.v1\.Reply\/MainList|pgc\.gateway\.player\.v2\.PlayURL\/PlayView|polymer\.app\.search\.v1\.Search\/SearchAll)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/response.js", {${displayUpList}, ${purifyComment}, ${sponsorBlock}, ${optimizeCdn}, ${cdnHost}, ${logLevel}}) with tag="bilibili_protobuf", requires_body=true, binary_body_mode=true
-request if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.viewunite\.v1\.View\/View|main\.community\.reply\.v1\.Reply\/MainList)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/request.js", {${purifyComment}, ${logLevel}}) with enable=${optimizeRequest}, tag="bilibili_request", requires_body=true, binary_body_mode=true
-response if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.(?:dynamic\.v2\.Dynamic\/DynAll|playerunite\.v1\.Player\/PlayViewUnite|playurl\.v1\.PlayURL\/PlayView|show\.v1\.Popular\/Index|view(unite)?\.v1\.View\/(?:AIRelateAsync|RelatesFeed|View|ViewProgress))|community\.service\.dm\.v1\.DM\/DmView|main\.community\.reply\.v1\.Reply\/MainList|pgc\.gateway\.player\.v2\.PlayURL\/PlayView|polymer\.app\.search\.v1\.Search\/SearchAll)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/response.js", {${displayUpList}, ${purifyComment}, ${sponsorBlock}, ${logLevel}}) with tag="bilibili_protobuf", requires_body=true, binary_body_mode=true
 
 # 以上为 Proto 处理, 以下为 JSON 处理
 
@@ -122,7 +123,7 @@
 response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/splash/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="移除开屏广告", requires_body=true
 response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/show\/tab\/v2\?/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="精简首页顶部标签", requires_body=true
 response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/account\/mine/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="精简我的页面", requires_body=true
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/feed\/index/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js", {${optimizeCdn}, ${cdnHost}}) with tag="移除首页推荐广告", requires_body=true
-response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/feed\/index/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="移除首页推荐广告", requires_body=true
 
 [MITM]
 hostname=*live.bilibili.com, *api.biligame.com, ap?.bilibili.com, grpc.biliapi.net, m.bilibili.com, manga.bilibili.com, www.bilibili.com
```
</details>

**bilibili.json.js**（修改） · +125 / -2

<details>
<summary>展开差异（+125 / -2）</summary>

```diff
@@ -1,6 +1,17 @@
+// 2026-12-01 05:56
-// 2026-06-19 16:00
 
 const url = $request.url;
+let optimizeCdn = false;
+let cdnHost = "";
+if (typeof $argument !== "undefined") {
+  try {
+    const arg = typeof $argument === "string" ? JSON.parse($argument) : $argument;
+    optimizeCdn = arg?.optimizeCdn === true || arg?.optimizeCdn === "true";
+    if (typeof arg?.cdnHost === "string") {
+      cdnHost = arg.cdnHost;
+    }
+  } catch (e) {}
+}
 if (!$response.body) $done({});
 let obj = JSON.parse($response.body);
 
@@ -28,7 +39,7 @@
   }
 } else if (url.includes("/x/v2/account/mine")) {
   // 我的页面
+  const del = ["answer", "ipad_upper_sections", "live_tip", "modular_vip_section", "rework_v1", "vip_section", "vip_section_v2"];
-  const del = ["ipad_upper_sections", "rework_v1", "vip_section", "vip_section_v2"];
   for (let i of del) {
     delete obj.data[i]; // 不必要项目
   }
@@ -118,11 +129,22 @@
   }
   if (obj?.data?.items?.length > 0) {
     // 白名单
+    const isStory = url.includes("/feed/index/story");
+    const cardTypes = ["small_cover_v2", "large_cover_single_v9", "large_cover_v1"];
     let newItems = [];
     for (let item of obj.data.items) {
+      if (item?.ad_info) {
+        continue; // 广告卡
+      }
       if (item?.goto === "av") {
         // 常规模式
         if (item?.card_goto === "av") {
+          if (!isStory && (item?.banner_item || !cardTypes.includes(item?.card_type))) {
+            continue;
+          }
+          if (optimizeCdn && item?.uri) {
+            item.uri = optimizeMediaUri(item.uri, cdnHost);
+          }
           newItems.push(item);
         } else {
           continue;
@@ -151,6 +173,9 @@
           if (item?.story_cart_icon) {
             delete item.story_cart_icon; // 相关话题图标
           }
+          if (optimizeCdn && item?.uri) {
+            item.uri = optimizeMediaUri(item.uri, cdnHost);
+          }
           newItems.push(item);
         } else {
           continue;
@@ -216,6 +241,104 @@
   $done({});
 }
 
+// CDN优化: 改写 bilibili: 链接内 player_preload 的流地址 (移植自 kokoryh/Sparkle src/utils/bilibili.ts)
+function optimizeMediaUri(uri, host) {
+  if (!uri?.startsWith("bilibili:")) return uri;
+  const target = host || "upos-sz-mirrorcos.bilivideo.com";
+  let urlObj;
+  try {
+    urlObj = new URL(uri);
+  } catch (e) {
+    return uri;
+  }
+  const raw = urlObj.searchParams.get("player_preload");
+  if (!raw) return uri;
+  let preload;
+  try {
+    preload = JSON.parse(raw);
+  } catch (e) {
+    return uri;
+  }
+  if (!preload?.dash) return uri;
+  const PCDN_HOSTS = ["upos-sz-mirror14b.bilivideo.com"];
+  const PCDN_OS = ["mcdn", "302ppio", "bcache"];
+  const MIRROR_REGEX = /^https?:\/\/(?:upos-\w+-(?!302|mirrorhw|mirror08)\w+|(?:upos|proxy)-tf-[^/]+)\.(?:bilivideo|akamaized)\.(?:com|net)\/upgcxcode/;
+  const MCDN_REGEX = /^https?:\/\/(?:(?:\d{1,3}\.){3}\d{1,3}|[^/]+\.mcdn\.bilivideo\.(?:com|cn|net))(?::\d{1,5})?\/v\d\/resource/;
+  const PRIORITY = {
+    MIRROR: 1,
+    PCDN: 2,
+    MCDN: 3,
+    UNKNOWN: 4
+  };
+
+  function classify(u) {
+    if (u.pathname.startsWith("/upgcxcode/")) {
+      const os = u.searchParams.get("os") || "";
+      if (PCDN_HOSTS.includes(u.hostname) || PCDN_OS.includes(os)) return "PCDN";
+      if (MIRROR_REGEX.test(u.href)) return "MIRROR";
+      return "PCDN";
+    }
+    if (MCDN_REGEX.test(u.href)) return "MCDN";
+    return "UNKNOWN";
+  }
+
+  function rewrite(u, type) {
+    if (type === "PCDN") {
+      u.protocol = "http:";
+      u.port = "";
+      u.host = target;
+      return u.href;
+    }
+    if (type === "MCDN") {
+      const next = new URL("http://proxy-tf-all-ws.bilivideo.com/");
+      next.searchParams.set("url", u.href);
+      return next.href;
+    }
+    return u.href;
+  }
+
+  function optimizeResource(resource) {
+    const isSnake = "base_url" in resource;
+    const urls = isSnake ? [resource.base_url, ...(resource.backup_url || [])] : [resource.baseUrl, ...(resource.backupUrl || [])];
+    const sorted = urls
+      .map((original) => {
+        const u = new URL(original);
+        const type = classify(u);
+        return {
+          url: rewrite(u, type),
+          priority: PRIORITY[type]
+        };
+      })
+      .sort((a, b) => a.priority - b.priority)
+      .map(({
+        url
+      }) => url);
+    if (isSnake) {
+      resource.base_url = sorted[0];
+      resource.backup_url = sorted.slice(1);
+    } else {
+      resource.baseUrl = sorted[0];
+      resource.backupUrl = sorted.slice(1);
+    }
+  }
+  const {
+    video,
+    audio,
+    dolby,
+    solution
+  } = preload.dash;
+  if (Array.isArray(video)) video.forEach(optimizeResource);
+  if (Array.isArray(audio)) audio.forEach(optimizeResource);
+  if (Array.isArray(dolby?.audio)) dolby.audio.forEach(optimizeResource);
+  if (solution) {
+    Object.values(solution).forEach((value) => {
+      if (Array.isArray(value?.video)) value.video.forEach(optimizeResource);
+    });
+  }
+  urlObj.searchParams.set("player_preload", JSON.stringify(preload));
+  return urlObj.href;
+}
+
 $done({
   body: JSON.stringify(obj)
 });
```
</details>

更新数量：7
**2026-11-30 13:09 · ru**

**youtube_gholts.lpx**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -1,5 +1,5 @@
 #!name=YouTube
+#!desc=移除广告, 移除上传&短片按钮, 解锁播放速度&精彩跳转。
-#!desc=移除广告, 移除上传&短片按钮, 解锁播放速度
 #!author=Maasea[https://github.com/Maasea/sgmodule], gholts[https://github.com/gholts/surge], RuCu6[https://github.com/RuCu6]
 #!icon=https://rucu6.pages.dev/Icons/app/youtube.png
 #!date=2026-10-22 20:55
```
</details>

**ump_gholts.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

```diff
@@ -1,5 +1,5 @@
 // Build: bun run build youtube
+(() => {
-(() =>
   const ON_THE_GO_BUNDLE_TEMPLATE = "on_the_go_controls.eml-fe|f87c8ecdb154dadd";
   const ON_THE_GO_RESOURCES_BASE64 =
     "CteBAdqBiO8Fz4EBCj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OBKJgQGyx86HBYGBARLzgAEKBAgGEAkKBAgHEAUKBAgKEAgKBAgYEA4KBAgZEAIKBAgfEA4KBAggEA4KBAgoEA4KBAgtEA4KBAgwEA4KBAgxEA4KBAgyEA4KBAg0EA4KBAg6EA4KBAg/EA4KBAhMEA4KBAhREA4KBAhUEA4KBAhVEA4KBAhZEA4SBAgBGAESiGIIAhgCIoFiGv5hChEIARINGgsKCQjEyOFMEgIaAAofCAISGxoZChcI65i9UBIQGg4KDAgHEggILTIECgIIAwrHYQgDEsJhWr9hCAESumEat2EKEQgBEg0aCwoJCKeU3EsSAhoACoEBCAISfRp7CnkIhIu9UBJyGnAKDAgKEggIMDIECgIIAQoMCAsSCAgxMgQKAggFCgwIDBIICDIyBAoCCAQKEAgCEgwaCgoICAESBBICCBAKDAgTEggINDIECgIIAQokCAkSIBoeChwIBxIYGhYKFAgBEhASDggEEgIIBBICCAESAggECp1gCAMSmGBalWAIARK6FiK3Fgq0FgoKUggIARIEEgIIFRKlFhqiFgoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBArdFQgDEtgVWtUVCAES0BUazRUKtREIARKwERqtEQqqEQi5lNxLEqIRGp8RCpwRCAESlxEalBEKDAgCEggIOjIECgIIAgqzCQgBEq4JIqsJCjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIARICCDMSEBIOCAYSAggBEgIIMxICCAES6gha5wgIARLiCCLfCArmBwrMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMIgwMSlAEikQEKjgEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIqGigKJggGEiIaIAoeCOoHEhkaFwoVCAESERoPCg0IARIJCCgyBQoDCIMDEnQacgpwCAMSbBpqChAIAhIMEgoIBhICCAESAggCCiIIAxIeIhwKFAoMEgoIARICCAQSAggLEgQSAggIEgQSAggLCjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAArNBwgDEsgHGsUHCsIHCPmj3EkSugcatwcKtAcIBhKvByKsBwqpBwr+Blr7BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAESAggzEswGWskGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIlUiMIARIfSh0IARIICAcyBAoCCAAaD1INCAISCQgoMgUKAwiDAxImGiQKIggBEh4iHAoUCgwSCggBEgIIBBICCAsSBBICCAgSBBICCAsKkgQIAhKNBBqKBApcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKzQEIuZe9UBLFARrCAQq/AQgBEroBIrcBCrQBCgwSCggBEgIIBBICCAsSowEaoAEKnQEI4KqfURKVARqSAQqPAQgBEooBWocBCAESdSJzCnEKLhIsCAESAggDEgIIARINGgsIBzIHCgUI/5zcexICCAESDRoLCAcyBwoFCJuNpXMSPxo9CjsIm42lcxI0GjIKDAgBEggITDIECgIIAQoQCAMSDBIKCAYSAggBEgIIBgoQCAISDBIKCAYSAggBEgIICBIMEgoIBhICCAESAggECj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCggIAhIEEgIIAwoMCAMSCAgKMgQKAggACggIARIEEgIICgp9COuYvVASdhp0CkAIBRI8IjoKHgoMEgoIARICCAQSAggLEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHChAIARIMEgoIBhICCAESAggFChAIBBIMEgoIBhICCAESAggRCgwIBhIICAoyBAoCCAEKGwiWkelQEhQaEgoQCAESDBIKCAYSAggBEgIICBLfFSLcFQrZFQoKUggIARIEEgIIFRLKFRrHFQoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBAqCFQgDEv0UWvoUCAES9RQa8hQK6hAIARLlEBriEArfEAi5lNxLEtcQGtQQCtEQCAESzBAayRAKDAgCEggIOjIECgIIAgqHCQgBEoIJIv8ICjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIAhICCDMSEBIOCAYSAggCEgIIMxICCAESvghauwgIARK2CCKzCArcBwrHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEo8BIowBCokBCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSJRojCiEIBhIdGhsKGQjqBxIUGhIKEAgBEgwaCgoICAESBBICCBkSUhpQCk4IAxJKGkgKCAgCEgQSAggYCggIAxIEEgIICAoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKrgcIAxKpBxqmBwqjBwj5o9xJEpsHGpgHCpUHCAYSkAcijQcKigcK+QZa9gYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggCEgIIMxLHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEgwaCgoICAESBBICCAgKggQIAhL9Axr6AwpcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKyQEIuZe9UBLBARq+AQq7AQgBErYBIrMBCrABCggICjIECgIIARKjARqgAQqdAQjgqp9REpUBGpIBCo8BCAESigFahwEIARJ1InMKcQouEiwIARICCAMSAggBEg0aCwgHMgcKBQj/nNx7EgIIARINGgsIBzIHCgUIm42lcxI/Gj0KOwibjaVzEjQaMgoMCAESCAhMMgQKAggBChAIAxIMEgoIBhICCAISAggGChAIAhIMEgoIBhICCAISAggIEgwSCggGEgIIAhICCAQKPgiVl71QEjcaNQozCAYSLxotCisI3KCKWhIkGiIKCAgCEgQSAggDCgwIAxIICAoyBAoCCAAKCAgBEgQSAggKCnEI65i9UBJqGmgKPAgFEjgiNgoaCggICjIECgIIARIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoICAESBBICCBYKEAgEEgwSCggGEgIIAhICCBEKDAgGEggICjIECgIIAQobCJaR6VASFBoSChAIARIMEgoIBhICCAISAggIEtIHGs8HChEIARINGgsKCQinlNxLEgIaAApfCAISWxpZClcIhIu9UBJQGk4KDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECgwICxIICDEyBAoCCAMKEAgDEgwaCgoICAESBBICCBIKEAgCEgwaCgoICAESBBICCBIK2AYIAxLTBlrQBggBEtcDItQDCtEDCgQSAggHEsgDGsUDChEIARINGgsKCQinlNxLEgIaAAqvAwgCEqoDGqcDCjsIhIu9UBI0GjIKDAgREggIVDIECgIIAgoQCAMSDBoKCggIARIEEgIIDgoQCAISDBoKCggIARIEEgIIDgrnAgiVl71QEt8CGtwCCggIBRIEEgIIDwrPAggBEsoCIscCCrABChpKGAgBEgoIVRIGCAQSAggGGggIVTIECgIIAhKRASKOAQpECihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBBICCAcSAghsEhgSFggEEgIIBxICCGwSChoICAcyBAoCCC8SRiJECjQKJFIiCAESHkocCAESCAgHMgQKAggAGg5SDAgCEggSBggEEgIIBxIMEgoIBBICCAcSAggvEgwSCggEEgIIARICCDcSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggqEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIKhIMEgoIBBICCAESAghJEvECGu4CCrABCAESqwEaqAEKpQEIoLrkpQESnAEamQEKEAgDEgwSCggBEgIIBBICCAcKKwgEEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAEKKwgFEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAIKKwgGEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAcKuAEIAhKzARqwAQotCISLvVASJhokChAIAxIMGgoKCAgBEgQSAggMChAIAhIMGgoKCAgBEgQSAggMCj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCgwIAxIICAoyBAoCCAAKCAgCEgQSAggNCggIARIEEgIICgo/COuYvVASOBo2ChIIBRIOWgwIARIICFEyBAoCCAIKDAgGEggICjIECgIIAQoICAESBBICCBMKCAgEEgQSAggUEt8VItwVCtkVCgpSCAgBEgQSAggVEsoVGscVChEIARINGgsKCQinlNxLEgIaAAotCAISKRonCiUIhIu9UBIeGhwKDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECoIVCAMS/RRa+hQIARL1FBryFArqEAgBEuUQGuIQCt8QCLmU3EsS1xAa1BAK0RAIARLMEBrJEAoMCAISCAg6MgQKAggCCocJCAESggki/wgKPAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggDEgIIMxIQEg4IBhICCAMSAggzEgIIARK+CFq7CAgBErYIIrMICtwHCscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSjwEijAEKiQEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIlGiMKIQgGEh0aGwoZCOoHEhQaEgoQCAESDBoKCggIARIEEgIIGxJSGlAKTggDEkoaSAoICAISBBICCBoKCAgDEgQSAggICjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAAquBwgDEqkHGqYHCqMHCPmj3EkSmwcamAcKlQcIBhKQByKNBwqKBwr5Blr2BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAMSAggzEscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSDBoKCggIARIEEgIICAqCBAgCEv0DGvoDClwIhIu9UBJVGlMKGAgCEhQaEgoQCAESDFIKCAUSBggHEgIIAwoYCAMSFBoSChAIARIMUgoIBRIGCAcSAggDCg8IDhILCBkyBwoFDQAAAAAKDAgQEggIMjIECgIIAgrJAQi5l71QEsEBGr4BCrsBCAEStgEiswEKsAEKCAgKMgQKAggBEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIAxICCAYKEAgCEgwSCggGEgIIAxICCAgSDBIKCAYSAggDEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKcQjrmL1QEmoaaAo8CAUSOCI2ChoKCAgKMgQKAggBEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHCggIARIEEgIIFwoQCAQSDBIKCAYSAggDEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIAxICCAgSuhYitxYKtBYKClIICAESBBICCBUSpRYaohYKEQgBEg0aCwoJCKeU3EsSAhoACi0IAhIpGicKJQiEi71QEh4aHAoMCAoSCAgwMgQKAggDCgwIDBIICDIyBAoCCAQK3RUIAxLYFVrVFQgBEtAVGs0VCrURCAESsBEarREKqhEIuZTcSxKiERqfEQqcEQgBEpcRGpQRCgwIAhIICDoyBAoCCAIKswkIARKuCSKrCQo8CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAQSAggzEhASDggGEgIIBBICCDMSAggBEuoIWucICAES4ggi3wgK5gcKzAZayQYIAhKdBlqaBggCEoEBWn8IAhJgWl4IAhIsEioIARICCAMSAggBEg4aDAgHMggKBgij05+OAhICCAESChoICAcyBAoCCAYSLBIqCAESAggDEgIIARINGgsIBzIHCgUInti/RhICCAESCxoJCAcyBQoDCOoHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCIoCEpEFWo4FCAMSzgRaywQIAxKLBFqIBAgDEsgDWsUDCAMShQNaggMIAxLCAlq/AggDEv8BWvwBCAMSvAFauQEIAxJ6WngIAxI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggBEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAISGRIXCAESAggHEgYIiJfhpwESAggBEgMIqQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAxIZEhcIARICCAcSBgiIl+GnARICCAESAwiqAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggEEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCLMCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAUSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBhIZEhcIARICCAcSBgiIl+GnARICCAESAwi/AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMQCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAgSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICRIZEhcIARICCAcSBgiIl+GnARICCAESAwjGAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggKEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCOECEiVSIwgBEh9KHQgBEggIBzIECgIIABoPUg0IAhIJCCgyBQoDCPMCEpQBIpEBCo4BCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSKhooCiYIBhIiGiAKHgjqBxIZGhcKFQgBEhEaDwoNCAESCQgoMgUKAwjzAhJ0GnIKcAgDEmwaagoQCAISDBIKCAYSAggEEgIIAgoiCAMSHiIcChQKDBIKCAESAggEEgIIChIEEgIICBIEEgIICwoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKzQcIAxLIBxrFBwrCBwj5o9xJEroHGrcHCrQHCAYSrwcirAcKqQcK/gZa+wYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggEEgIIMxLMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMI8wISJhokCiIIARIeIhwKFAoMEgoIARICCAQSAggKEgQSAggIEgQSAggLCpIECAISjQQaigQKXAiEi71QElUaUwoYCAISFBoSChAIARIMUgoIBRIGCAcSAggDChgIAxIUGhIKEAgBEgxSCggFEgYIBxICCAMKDwgOEgsIGTIHCgUNAAAAAAoMCBASCAgyMgQKAggCCs0BCLmXvVASxQEawgEKvwEIARK6ASK3AQq0AQoMEgoIARICCAQSAggKEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIBBICCAYKEAgCEgwSCggGEgIIBBICCAgSDBIKCAYSAggEEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKfQjrmL1QEnYadApACAUSPCI6Ch4KDBIKCAESAggEEgIIChIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoQCAESDBIKCAYSAggEEgIIBQoQCAQSDBIKCAYSAggEEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIBBICCAgSEAgDEAcYBCIICAcyBAoCCCQSVAgEGAQiTiJMCkAKLFIqCAESJkokCAESCAgHMgQKAggAGhZSFAgCEhASDggBEgIIBxIGCMul76cBEhASDggBEgIIBxIGCMul76cBEggSBggBEgIIAhIsCAUQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAkSnAIIBhgEIpUCIpICCoUCCiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUS3AEa2QEKIwgBEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIARIGCP/C7NsBCiMIAhIfUh0IBBIZEhcIARICCAUSAwiZEhICCAISBgj/wuzbAQojCAMSH1IdCAQSGRIXCAESAggFEgMImRISAggDEgYI/8Ls2wEKIwgEEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIBBIGCP/C7NsBChUIBRIREg8IARICCAUSAwiZEhICCAUKFQgGEhESDwgBEgIIBRIDCJkSEgIIBgoVCAcSERIPCAESAggFEgMImRISAggHEggSBggBEgIIARIsCAcQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUSmAEICBgEIpEBIo4BCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIIBxICCGwSGBIWCAQSAggHEgIIbBIKGggIBzIECgIIRhJGIkQKNAokUiIIARIeShwIARIICAcyBAoCCAAaDlIMCAISCBIGCAQSAggHEgwSCggEEgIIBxICCEYSDBIKCAQSAggBEgIITxIrCAkQChgEIiNKIQgBEhMIGBIPCAESAggHEgMI7wcSAggBGggIGDIECgIIHRKnAQgKGAQioAEinQEKmgEKBBICCAkSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggBEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIARIMEgoIBBICCAESAghWEhIICxgEIgwSCggEEgIIARICCA4SkgEIDBAZGAQiiQEihgEKEwoEEgIIBxILCBkyBwoFDQAAMEISbyJtCl4KBBICCAUSViJUCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIICRICCCYSGBIWCAQSAggJEgIIJhIKGggIBzIECgIIAhIMEgoIBBICCAkSAggCEgsIGTIHCgUNAABgQhImCA0QBxgEIh4iHAoQCgQSAggHEggIBzIECgIIJBIICAcyBAoCCCwSEwgOEBkYBCILCBkyBwoFDQAAkEISEwgPEBkYBCILCBkyBwoFDQAAEEISEwgQEBkYBCILCBkyBwoFDQAAtEISHwgREAoYBCIXEhUIARICCAcSAwj+BxICCB8SBAjp0x0SJAgSEBkYBCIcIhoKGAoQWg4IAhIEEgIIERIEEgIIBxIEEgIIDhLHAQgTEAYYBCK+ASK7AQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAISCBIGCAYSAggGCioKHkocCAESDggfEgoIARICCAQSAggHGggIHzIECgIIAxIIEgYIBhICCAUKKgoeShwIARIOCB8SCggBEgIIBBICCAcaCAgfMgQKAggHEggSBggGEgIIBQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAYSCBIGCAYSAggHEgkIBjIFCgMKASASMggUEAYYBCIqCAYyJgokCiJpZC5wbGF5ZXJfY29udHJvbHMucGxheWJhY2suYnV0dG9uEhQIFRAKGAQiDBIKCAESAggEEgIIHhJSCBYQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggREgwSCggBEgIIBBICCBESDBIKCAYSAggCEgIIBRJSCBcQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggSEgwSCggBEgIIBBICCBISDBIKCAYSAggDEgIIBRL0AggYEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI2AMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJcBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjZAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI2gMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCNsDCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjcAxINEgsIBBICCAMSAwiXARLHBQgZECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwipAxIJCCgyBQoDCKkDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKEDEgkIKDIFCgMIoQMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIowMSCQgoMgUKAwijAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwilAxIJCCgyBQoDCKUDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKcDEgkIKDIFCgMIpwMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIqwMSCQgoMgUKAwirAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIoQMSCQgoMgUKAwihAxL0AggaEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI3QMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJgBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjeAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI3wMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCOADCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjhAxINEgsIBBICCAMSAwiYARLHBQgbECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwiqAxIJCCgyBQoDCKoDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKIDEgkIKDIFCgMIogMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcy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YrECEqMCGqACChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECsMBCAUSvgEauwEKqgEIBRKlASKiAQpMCixSKggBEiZKJAgBEggIGDIECgIIABoWUhQIAhIQEg4IARICCAQSAggHEgIIbBIcEhoIARICCAQSAggHEgIIbBIKGggIGDIECgIIRhJSIlAKPAooUiYIARIiSiAIARIICBgyBAoCCAAaElIQCAISDBIKCAESAggEEgIIBxIQEg4IARICCAQSAggHEgIIRhIQEg4IARICCAQSAggBEgIITwoMCAESCAglMgQKAggAKJaakduv9ezy3AES3AIq2QIISBIMEgoIAxICCAESAggFGsICYr8CErECGq4CChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECtEBCAUSzAEayQEKDAgBEggSBghIEgIIAQoMCAISCBIGCEgSAggCCqoBCAUSpQEiogEKTAosUioIARImSiQIARIICBgyBAoCCAAaFlIUCAISEBIOCAESAggEEgIIBxICCGwSHBIaCAESAggEEgIIBxICCGwSChoICBgyBAoCCAYSUiJQCjwKKFImCAESIkogCAESCAgYMgQKAggAGhJSEAgCEgwSCggBEgIIBBICCAcSEBIOCAESAggEEgIIBxICCAYSEBIOCAESAggEEgIIARICCDgolpqR26/17PLcASBJKEoKFAgFEhAaDgoMCAMSCAhpMgQKAggFKMqn+8eRyseEOQoiCAISHiIcChAKBBICCAoSCAglMgQKAggDEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAMKDAgQEggISTIECgIIAhK8Axq5AwrrAggBEuYCGuMCCuACCNyU3EsS2AIa1QIKxAIIARK/AmK8AhKuAhqrAgoRCAESDRILCAESAggDEgMI8gcKEQgCEg0SCwgBEgIIAxIDCO8HCgwIAxIIEgYIARICCAYKDAgEEggSBggDEgIIAgqqAQgFEqUBIqIBCkwKLFIqCAESJkokCAESCAgYMgQKAggAGhZSFAgCEhASDggBEgIIBBICCAcSAghsEhwSGggBEgIIBBICCAcSAghsEgoaCAgYMgQKAghIElIiUAo8CihSJggBEiJKIAgBEggIGDIECgIIABoSUhAIAhIMEgoIARICCAQSAggHEhASDggBEgIIBBICCAcSAghIEhASDggBEgIIBBICCAESAghOCggIBxIEEgIIMQoMCAgSCAhVMgQKAggZCgwICRIIEgYIARICCAQKFAgGEhAaDgoMCAMSCAhpMgQKAggFKNiMkrnOnfLviQEKDAgCEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAEKDAgQEggISTIECgIIAhLQDSLNDQrKDQoQWg4IAxIEEgIIGxIEEgIIHBK1DRqyDQoRCAESDRoLCgkIp5TcSxICGgAKcAgCEmwaagpoCISLvVASYRpfCgwIChIICEYyBAoCCAEKDAgQEggISTIECgIIBApBCAgSPRo7CjkIARI1GjMKMQgBEi0iKwoTCgQSAggaEgsIHzIHCgUNAAAAABIUEhIIARICCAQSAggEEgIIARICCAMKqgwIAxKlDFqiDAgBEo0GIooGCocGCgQSAggbEv4FGvsFCssFCAESxgUawwUKwAUIua29UBK4BRq1BQo8CAMSOBo2CjQIspmEUhItGisKKQgBEiUIBjIhCh8KHWJhZGdlLmVtbC1mZXw1MjkxY2ZlYWJjZTM4YjJmCi0IBRIpGicKJQjH9N1cEh4aHAoMCAcSCBIGCAMSAggPCgwIBBIIEgYIARICCAMKxQQIBhLABBq9BAqrAgj3wvBZEqMCGqACCg8IAhILCBgyBwoFCMf03VwKjAIIARKHAjqEAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggFChAIAxIMOgoKCAgYMgQKAggFCg0IBhIJCIIBMgQKAggCCo8BCJX+m7gBEoYBGoMBCg8IAhILCBgyBwoFCMf03VwKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKewiW/pu4ARJzGnEKDwgCEgsIGDIHCgUIx/TdXApeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIIBQorCAISJxolCiMIhIu9UBIcGhoKGAgJEhQaEgoQCAcSDBoKCggIARIEEgIIHRKNBiKKBgqHBgoEEgIIHBL+BRr7BQrLBQgBEsYFGsMFCsAFCLmtvVASuAUatQUKPAgDEjgaNgo0CLKZhFISLRorCikIARIlCAYyIQofCh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZgotCAUSKRonCiUIx/TdXBIeGhwKDAgHEggSBggDEgIIEAoMCAQSCBIGCAESAggDCsUECAYSwAQavQQKqwII98LwWRKjAhqgAgoPCAISCwgYMgcKBQjH9N1cCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIIBQoQCAMSDDoKCggIGDIECgIIBQoNCAYSCQiCATIECgIIAgqPAQiV/pu4ARKGARqDAQoPCAISCwgYMgcKBQjH9N1cCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCnsIlv6buAEScxpxCg8IAhILCBgyBwoFCMf03VwKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAUKKwgCEicaJQojCISLvVASHBoaChgICRIUGhIKEAgHEgwaCgoICAESBBICCB0Sjg4iiw4KiA4KBBICCBAS/w0a/A0KEQgBEg0aCwoJCKeU3EsSAhoACiIIAhIeGhwKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/CsINCAMSvQ1aug0IARKZAxqWAwoRCAESDRoLCgkIp5TcSxICGgAKygEIAhLFARrCAQqmAQiEi71QEp4BGpsBCgwIChIICEYyBAoCCAMKDAgMEggISTIECgIIBAolCAMSIRofCg8IARILCB8yBwoFDQAAgD8KDAgCEggISjIECgIIAgoQCAISDBoKCggIARIEEgIIEwpECAkSQBo+CjwIARI4GjYKNAgBEjAiLgosCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCAgSBBICCBIKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACrMBCAMSrgFaqwEIARKmARqjAQpVCAESURpPCk0InKzQ+AESRRpDCkEIARI9IjsKOQosEioIARICCAYSAggBEg4aDAgYMggKBgjijtGxAhICCAESChoICBgyBAoCCAESCQiJATIECgIIAQpKCAISRhpECkIIhIu9UBI7GjkKEAgCEgwaCgoICAESBBICCBEKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAISmQoilgoKkwoKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICBLqCRrnCQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIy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iAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCMiPqfUBCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCMiPqfUBCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggDCjsIAhI3GjUKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/ChcIlZe9UBIQGg4KDAgHEggIETIECgIIABKlLxqiLwoRCAESDRoLCgkIp5TcSxICGgAKlwEIAhKSARqPAQp0CISLvVASbRprCgwIChIICEYyBAoCCAEKDAgLEggIRzIECgIIBQoMCAwSCAhJMgQKAggCCg0IExIJCJEBMgQKAggBCg8IDRILCB8yBwoFDQAAgD4KHwgJEhsaGQoXCAcSExoRCg8IARILCB8yBwoFDQAAwEEKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACvItCAMS7S1a6i0IARKZByKWBwqTBwokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggNEuoGGucGChEIARINGgsKCQinlNxLEgIaAApVCAISURpPCk0IhIu9UBJGGkQKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCB8KEAgCEgwaCgoICAESBBICCB8KDAgMEggISTIECgIIBAr6BQgDEvUFWvIFCAES7QUa6gUK5wUIARLiBRrfBQrcBQi5rb1QEtQFGtEFCkYIAxJCGkAKPgiymYRSEjcaNQozCAESLwgGMisKKQonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5CjwIBRI4GjYKNAjEosiCARIsGioKDAgKEggSBggDEgIIDQoMCAMSCBIGCAESAggECgwIBhIIEgYIARICCAMKyAQIBhLDBBrABAqsAgj3wvBZEqQCGqECChAIAhIMCBgyCAoGCMSiyIIBCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBgoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICQoQCAMSDDoKCggIGDIECgIICQoNCAYSCQiCATIECgIIAgqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgjEosiCAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAYKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgjEosiCAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICRKvCRqsCQrRBwgBEswHGskHCsYHCLmtvVASvgcauwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKdggFEnIacApuCLr3oK0BEmYaZAoQCAUSDBoKCggIEBIEEgIIQgo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAESCBIGCAESAggECgwICxIIEgYIARICCAMK9QUIBhLwBRrtBQrZAwj3wvBZEtEDGs4DChAIAhIMCBgyCAoGCLr3oK0BCrkDCAEStAM6sQMKqgEipwEKpAEKSEpGCAYSOAgYUjQIAxIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5GggIGDIECgIIABJYGlYKNAgBEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgCEggIGDIECgIIBgoQCAMSDDoKCggIGDIECgIIBgp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAgKEAgDEgw6CgoICBgyBAoCCAgKDQgGEgkIggEyBAoCCAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCLr3oK0BCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCLr3oK0BCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggICjUIBBIxCAYyLQorCilhdWRpb190b2dnbGVfb25seV92aWRlb19hY3Rpb25fYnV0dG9uX2tleQqeAQgCEpkBGpYBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAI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ZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAotCAQSKQgGMiUKIwohdmFyaXNwZWVkX3ZpZGVvX2FjdGlvbl9idXR0b25fa2V5CrIBCAISrQEaqgEKSQiEi71QEkIaQAoICA4SBBICCEUKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCEcKEAgCEgwaCgoICAESBBICCB4KXQiVl71QElYaVApSCAYSThpMCkoIkKzckgESQhpACjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggJEgYI/8Ls2wESAggECggIAxIEEgIIIBK7CRq4CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAcKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAopCAQSJQgGMiEKHwodcXVldWVfdmlkZW9fYWN0aW9uX2J1dHRvbl9rZXkKsgEIAhKtARqqAQpJCISLvVASQhpACggIDhIEEgIIRQoQCAQSDBoKCggIARIEEgIIRgoQCAMSDBoKCggIARIEEgIIRwoQCAISDBoKCggIARIEEgIIHgpdCJWXvVASVhpUClIIBhJOGkwKSgiQrNySARJCGkAKNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAcSBgj/wuzbARICCAQKCAgDEgQSAgggEhMIAxgEIg0SCwgBEgIIARIDCJUSEjkIBBAGGAQiMQgGMi0KKwopL3lvdXR1YmUvYXBwL29uX3RoZV9nb19tZW51X3RyaWdnZXJfc3RhdGUSNwgFEAYYBCIvCAYyKwopCicveW91dHViZS9hcHAvb25fdGhlX2dvX2F1ZGlvX29ubHlfc3RhdGUSQAgGEAsYBCI4GjYKNAjWlelQEi0aKwopCLXhn48BEiEaHwodCAISGRoXChUIAxIRCAYyDQoLCglvbi10aGUtZ28SJggHEBEYBCIeShwIARIOCBASCggBEgIIBRICCAUaCAgQMgQKAggAEiYICBARGAQiHkocCAESDggQEgoIARICCAUSAggFGggIEDIECgIIARImCAkQERgEIh5KHAgBEg4IEhIKCAESAggFEgIIBhoICBIyBAoCCAESVAgKEBEYBCJMWkoIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIBBJUCAsQERgEIkxaSggDEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggBEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggCEhgIDBARGAQiEFoOCAISBBICCAsSBBICCAgSZwgNEBEYBCJfIl0KUQorEikIARICCAYSAggBEg0aCwgYMgcKBQjd5bR7EgIIARIKGggIGDIECgIIChIiSiAIARISCB0SDggBEgIIBRICCAoSAggDGggIHTIECgIIAxIICBEyBAoCCAASGAgOEB8YBCIQEg4IARICCAUSAggEEgIIAhIyCA8QERgEIipKKAgEEhIIHxIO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";
```
</details>

更新数量：2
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
