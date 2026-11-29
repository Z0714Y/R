**2026-11-30 01:26 · ru**

**amap.js**（修改） · +2 / -1

<details>
<summary>展开差异（+2 / -1）</summary>

```diff
@@ -1,4 +1,5 @@
+// 2026-07-21 17:50
+
-// 2026-07-21 17:
 const url = $request.url;
 if (!$response.body) $done({});
 let obj = JSON.parse($response.body);
```
</details>

更新数量：1
**2026-11-30 01:04 · ru**

**youtube_gholts.lpx**（新增） · +33 / -0

<details>
<summary>展开差异（+33 / -0）</summary>

```diff
@@ -0,0 +1,33 @@
+#!name=YouTube
+#!desc=移除广告, 移除上传&短片按钮, 解锁播放速度&精彩跳转。
+#!author=Maasea[https://github.com/Maasea/sgmodule], gholts[https://github.com/gholts/surge], RuCu6[https://github.com/RuCu6]
+#!icon=https://rucu6.pages.dev/Icons/app/youtube.png
+#!date=2026-10-22 20:55
+#!loon_version=3.5.1(978)
+
+[Argument]
+autoHd=switch, false, true, tag=自动最高画质, desc=自动选择 YouTube 最高画质
+blockAi=switch, false, true, tag=隐藏智能助手, desc=用于隐藏 YouTube 智能助手
+blockGames=switch, false, true, tag=隐藏内置游戏, desc=用于隐藏 YouTube 游戏服务
+blockShorts=switch, false, true, tag=隐藏短片按钮, desc=用于隐藏 YouTube 短片按钮
+blockStore=switch, false, true, tag=隐藏商品橱窗, desc=用于隐藏视频下方以及 YouTuber 主页中的商品推广
+blockUpload=switch, false, true, tag=隐藏上传按钮, desc=用于隐藏 YouTube 上传按钮
+blockVerticalLive=switch, false, true, tag=隐藏竖屏直播, desc=用于隐藏 YouTube 主页中的竖屏直播
+jumpAhead=switch, false, true, tag=开启精彩跳转, desc=解锁 YouTube Premium Jump Ahead 按钮
+onTheGo=switch, false, true, tag=开启通勤模式, desc=解锁 YouTube Premium On-the-go 模式
+
+[Rewrite]
+request if ${url} ~= /^https:\/\/s\.youtube\.com\/api\/stats\/ads/i then reject(404)
+request if ${url} ~= /^https:\/\/www\.youtube\.com\/(pagead|pcs)\//i then reject(404)
+
+[Script]
+request if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/player\/ad_break(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_ad-break", requires_body=true, binary_body_mode=true
+request if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/initplayback(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_init", requires_body=true, binary_body_mode=true
+request if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/videoplayback(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js", {${autoHd}}) with enable=${autoHd}, tag="youtube_auto-hd", requires_body=true, binary_body_mode=true
+request if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/log_event(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/request_gholts.js") with tag="youtube_log-event", requires_body=true, binary_body_mode=true
+response if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/(?:navigation\/resolve_url|browse|next|player|search|reel\/reel_watch_sequence|guide|account\/get_setting|get_watch)(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/response_gholts.js", {${autoHd}, ${blockAi}, ${blockGames}, ${blockShorts}, ${blockStore}, ${blockUpload}, ${blockVerticalLive}, ${jumpAhead}, ${onTheGo}}) with tag="youtube_response", requires_body=true, binary_body_mode=true
+response if ${url} ~= /^https:\/\/youtubei\.googleapis\.com\/youtubei\/v1\/(?:config|log_event)(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/key_gholts.js") with tag="youtube_key", requires_body=true, binary_body_mode=true
+response if ${url} ~= /^https?:\/\/[\w-]+\.googlevideo\.com\/initplayback(?:\?.*)?$/i then script("https://rucu6.pages.dev/Scripts/youtube/ump_gholts.js", {${autoHd}, ${blockAi}, ${blockGames}, ${blockStore}, ${blockVerticalLive}, ${jumpAhead}, ${onTheGo}}) with tag="youtube_ump", requires_body=true, binary_body_mode=true
+
+[MITM]
+hostname=rr*.googlevideo.com, s.youtube.com, www.youtube.com, youtubei.googleapis.com
```
</details>

**request_gholts.js**（新增） · +433 / -0

<details>
<summary>展开差异（+433 / -0）</summary>

```diff
@@ -0,0 +1,433 @@
+// Build: bun run build youtube
+(() => {
+  const CONFIG_KEY = "YouTubeConfig";
+  const QUALITY_KEY = "YouTubeQuality";
+
+  function readConfig(key = CONFIG_KEY, limit = Infinity) {
+    // Propagate read errors; do not treat them as empty config.
+    const stored = $persistentStore.read(key);
+    if (typeof stored === "string" && stored.length > limit) return {};
+    try {
+      const value = JSON.parse(stored || "{}");
+      return value && typeof value === "object" && !Array.isArray(value) ? value : {};
+    } catch {
+      return {};
+    }
+  }
+
+  function writeConfig(config) {
+    return $persistentStore.write(JSON.stringify(config), CONFIG_KEY);
+  }
+
+  function concatBytes(chunks) {
+    const result = new Uint8Array(chunks.reduce((n, b) => n + b.length, 0));
+    let offset = 0;
+    for (const bytes of chunks) {
+      result.set(bytes, offset);
+      offset += bytes.length;
+    }
+    return result;
+  }
+
+  function sameBytes(a, b) {
+    return a === b || (a.length === b.length && a.every((value, i) => value === b[i]));
+  }
+
+  function varint(value) {
+    const bytes = [];
+    do {
+      bytes.push((value % 128) | (value > 127 ? 128 : 0));
+      value = Math.floor(value / 128);
+    } while (value);
+    return new Uint8Array(bytes);
+  }
+
+  function wireFields(bytes) {
+    const fields = [];
+    let offset = 0;
+
+    function read() {
+      let value = 0,
+        scale = 1;
+      for (let i = 0; i < 5; i++) {
+        if (offset >= bytes.length) throw new Error("Truncated protobuf varint");
+        const byte = bytes[offset++];
+        value += (byte & 127) * scale;
+        if (!(byte & 128)) {
+          if (value > 0xffffffff) throw new Error("Protobuf length/tag overflow");
+          return value;
+        }
+        scale *= 128;
+      }
+      throw new Error("Invalid protobuf varint");
+    }
+    while (offset < bytes.length) {
+      const start = offset,
+        tag = read(),
+        no = Math.floor(tag / 8),
+        wire = tag % 8;
+      if (!no) throw new Error("Invalid protobuf field");
+      let payloadStart = offset;
+      if (wire === 2) {
+        const length = read();
+        payloadStart = offset;
+        offset += length;
+      } else if (wire === 1) offset += 8;
+      else if (wire === 5) offset += 4;
+      else if (wire === 0) {
+        let count = 0,
+          byte;
+        do {
+          if (offset >= bytes.length || count++ === 10) throw new Error("Invalid protobuf integer");
+          byte = bytes[offset++];
+          if (count === 10 && byte > 1) throw new Error("Protobuf integer overflow");
+        } while (byte & 128);
+      } else throw new Error("Unsupported protobuf wire type " + wire);
+      if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      fields.push({
+        no,
+        wire,
+        data: bytes.subarray(payloadStart, offset),
+        raw: bytes.subarray(start, offset),
+      });
+    }
+    return fields;
+  }
+
+  function readInteger(bytes) {
+    let value = 0,
+      scale = 1;
+    for (const byte of bytes) {
+      value += (byte & 127) * scale;
+      scale *= 128;
+    }
+    return value;
+  }
+
+  function readOptions(defaults = {}) {
+    return {
+      ...defaults,
+      ...parseArguments()
+    };
+  }
+  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
+  function parseArguments() {
+    if (typeof $argument === "string") {
+      if (!$argument || $argument.includes("{{{")) return {};
+      try {
+        return coerceValues(JSON.parse($argument));
+      } catch {
+        return {};
+      }
+    }
+    if ($argument && typeof $argument === "object") return coerceValues({
+      ...$argument
+    });
+    return {};
+  }
+  // Loon passes every value as a string; "false" must not stay truthy.
+  function coerceValues(values) {
+    const result = {};
+    for (const [key, value] of Object.entries(values)) {
+      if (typeof value !== "string") {
+        result[key] = value;
+        continue;
+      }
+      const text = value.trim().toLowerCase();
+      if (text === "true") result[key] = true;
+      else if (text === "false") result[key] = false;
+      else if (text !== "" && !Number.isNaN(Number(text))) result[key] = Number(text);
+      else result[key] = value;
+    }
+    return result;
+  }
+
+  function platformKey(request) {
+    return Object.entries(request.headers ?? {}).some(
+        ([name, value]) => name.toLowerCase() === "user-agent" && /music/i.test(value),
+      ) ?
+      "youtubeMusic" :
+      "youtube";
+  }
+
+  function keyCandidates(stored) {
+    if (!stored) return [];
+    return [stored, ...(Array.isArray(stored.previous) ? stored.previous.slice(0, 3) : [])].filter(
+      (pair) =>
+      pair &&
+      typeof pair.clientKey === "string" &&
+      typeof pair.encryptKey === "string" &&
+      pair.clientKey.length > 0 &&
+      pair.clientKey.length <= 5500 &&
+      pair.encryptKey.length > 0 &&
+      pair.encryptKey.length <= 5500,
+    );
+  }
+
+  function clearKeys(platform, expected) {
+    if (platform === undefined || expected === undefined) return;
+    const config = readConfig();
+    if (!Object.hasOwn(config, platform)) return;
+    if (JSON.stringify(config[platform]) === JSON.stringify(expected)) {
+      delete config[platform];
+      return writeConfig(config);
+    }
+  }
+
+  function bytesField(bytes, number, unique = false) {
+    let first;
+    for (const field of wireFields(bytes)) {
+      if (field.no !== number || field.wire !== 2) continue;
+      if (!unique) return field.data;
+      if (first) return;
+      first = field.data;
+    }
+    return first;
+  }
+  // Follow unique length-delimited fields; undefined if any hop is absent or repeated.
+  function binaryAt(bytes, path) {
+    let current = bytes;
+    for (const no of path) {
+      current = bytesField(current, no, true);
+      if (!current) return;
+    }
+    return current;
+  }
+
+  function decodeBase64(value) {
+    const normalized = value.replace(/[-_\s=]/g, (character) => (character === "-" ? "+" : character === "_" ? "/" : ""));
+    // Validate the final character even when its six bits are ignored.
+    const partial = normalized.length % 4 === 1;
+    const bytes = Uint8Array.fromBase64(partial ? normalized + "A" : normalized);
+    return partial ? bytes.subarray(0, -1) : bytes;
+  }
+
+  const QUALITY_LIMIT = 64 * 1024;
+
+  function validQuality(value) {
+    const record = value;
+    return !!(
+      record &&
+      typeof record === "object" &&
+      !Array.isArray(record) &&
+      Number.isInteger(record.height) &&
+      record.height > 0 &&
+      record.height <= 0x7fffffff &&
+      Array.isArray(record.itags) &&
+      record.itags.length > 0 &&
+      record.itags.length <= 256 &&
+      record.itags.every((itag) => Number.isInteger(itag) && itag > 0 && itag <= 0xffffffff) &&
+      new Set(record.itags).size === record.itags.length &&
+      (record.premiumItags === undefined ||
+        (Array.isArray(record.premiumItags) &&
+          record.premiumItags.length <= record.itags.length &&
+          new Set(record.premiumItags).size === record.premiumItags.length &&
+          record.premiumItags.every((itag) => record.itags.includes(itag))))
+    );
+  }
+
+  function setQuality(bytes, quality) {
+    // Manual selection + sticky resolution prevent ABR downgrades.
+    // Without a matching catalogue, keep the higher-quality preference.
+    const values = new Map(
+        quality ?
+        [
+          [13, 0],
+          [14, 2],
+          [16, quality.height],
+          [21, quality.height],
+          [26, 3],
+          [30, 0],
+        ] :
+        [
+          [16, 4320],
+          [26, 1],
+          [30, 0],
+        ],
+      ),
+      seen = new Set(),
+      chunks = [];
+    let changed = false;
+    for (const field of wireFields(bytes)) {
+      const value = field.wire === 0 ? values.get(field.no) : undefined;
+      if (value !== undefined) {
+        if (readInteger(field.data) === value) chunks.push(field.raw);
+        else {
+          chunks.push(varint(field.no * 8), varint(value));
+          changed = true;
+        }
+        seen.add(field.no);
+      } else chunks.push(field.raw);
+    }
+    for (const [no, value] of values)
+      if (!seen.has(no)) {
+        chunks.push(varint(no * 8), varint(value));
+        changed = true;
+      }
+    return changed ? concatBytes(chunks) : bytes;
+  }
+
+  function preferInitialQuality(bytes) {
+    // Edit ClientAbrState (field 2); preserve encrypted data and signed config.
+    const fields = wireFields(bytes);
+    const states = fields.filter((field) => field.no === 2 && field.wire === 2);
+    if (states.length !== 1) return bytes;
+    const state = states[0];
+    const output = setQuality(state.data, undefined);
+    return output === state.data ?
+      bytes :
+      concatBytes(
+        fields.map((field) => (field === state ? concatBytes([varint(18), varint(output.length), output]) : field.raw)),
+      );
+  }
+
+  function selectQuality(fields, url) {
+    try {
+      const match = /[?&]id=([^&]+)/.exec(url);
+      if (!match) return;
+      const config = fields.find((field) => field.no === 5 && field.wire === 2);
+      const signed = config && bytesField(config.data, 1);
+      if (!signed?.length) return;
+      const quality = readConfig(QUALITY_KEY, QUALITY_LIMIT)[decodeURIComponent(match[1])];
+      if (!validQuality(quality)) return;
+      // Copy complete allowed IDs; preserve signed config.
+      const formats = [],
+        premium = [];
+      for (const field of wireFields(signed)) {
+        if (field.no !== 6 || field.wire !== 2) continue;
+        const itag = wireFields(field.data).find((field) => field.no === 1 && field.wire === 0);
+        if (!itag) continue;
+        const id = readInteger(itag.data);
+        if (!quality.itags.includes(id)) continue;
+        formats.push(field.data);
+        if (quality.premiumItags?.includes(id)) premium.push(field.data);
+      }
+      return formats.length ?
+        {
+          height: quality.height,
+          formats: premium.length ? premium : formats,
+        } :
+        undefined;
+    } catch {
+      return undefined;
+    }
+  }
+
+  function forceHighestQuality(bytes, url) {
+    const fields = wireFields(bytes),
+      quality = selectQuality(fields, url);
+    const selected = fields.filter((field) => field.no === 17 && field.wire === 2);
+    const replaceFormats =
+      quality &&
+      (selected.length !== quality.formats.length || selected.some((field, i) => !sameBytes(field.data, quality.formats[i])));
+    const chunks = [];
+    let found = false,
+      changed = !!replaceFormats;
+    for (const field of fields) {
+      if (field.no === 1 && field.wire === 2) {
+        const state = setQuality(field.data, quality);
+        if (state === field.data) chunks.push(field.raw);
+        else {
+          chunks.push(varint(10), varint(state.length), state);
+          changed = true;
+        }
+        found = true;
+      } else if (replaceFormats && field.no === 17 && field.wire === 2) {
+        continue;
+      } else chunks.push(field.raw);
+    }
+    if (!found) {
+      const state = setQuality(new Uint8Array(), quality);
+      chunks.push(varint(10), varint(state.length), state);
+      changed = true;
+    }
+    if (replaceFormats)
+      for (const format of quality.formats) chunks.push(varint(17 * 8 + 2), varint(format.length), format);
+    return changed ? concatBytes(chunks) : bytes;
+  }
+
+  function requestMain() {
+    try {
+      const path = $request.url.split("?")[0];
+      let result;
+      if (path.endsWith("/player/ad_break")) result = emptyPlayback();
+      else if (path.endsWith("/log_event")) result = prepareLogEvent($request);
+      else if (path.endsWith("/initplayback")) {
+        // Redirect discovery uses bodyless GETs.
+        if ($request.method !== "GET" && $request.method !== "HEAD") {
+          const body = binaryRequestBody($request);
+          if (body?.length && checkPlaybackKey(body, platformKey($request)) && readOptions().autoHd !== false) {
+            const output = preferInitialQuality(body);
+            if (output !== body) result = {
+              body: output
+            };
+          }
+        }
+      } else if (path.endsWith("/videoplayback")) {
+        const options = readOptions();
+        const body = options.autoHd === false ? undefined : binaryRequestBody($request);
+        if (body?.length) {
+          const output = forceHighestQuality(body, $request.url);
+          if (output !== body) result = {
+            body: output
+          };
+        }
+      }
+      $done(result ?? {});
+    } catch (error) {
+      console.log("YouTube request: " + error);
+      $done();
+    }
+  }
+
+  function binaryRequestBody(request) {
+    const body = request.body;
+    // JSC byte views may use another Uint8Array constructor.
+    if (ArrayBuffer.isView(body)) return new Uint8Array(body.buffer, body.byteOffset, body.byteLength);
+    if (body?.length) throw new Error("YouTube requires binary-body-mode for request bodies");
+    const length = Object.entries(request.headers ?? {}).find(([name]) => name.toLowerCase() === "content-length")?.[1];
+    if (Number(length) > 0) throw new Error("YouTube request body unavailable; requires-body must be enabled");
+  }
+
+  function emptyPlayback() {
+    return {
+      response: {
+        status: 200,
+        headers: {
+          "Content-Type": "application/x-protobuf"
+        },
+        body: new Uint8Array(),
+      },
+    };
+  }
+
+  function prepareLogEvent(request) {
+    const names = Object.keys(request.headers ?? {}).filter((name) => name.toLowerCase() === "x-youtube-hot-hash-data");
+    if (!names.length || readConfig()[platformKey(request)]?.clientKey) return;
+    const headers = {
+      ...request.headers
+    };
+    for (const name of names) delete headers[name];
+    return {
+      headers
+    };
+  }
+
+  function checkPlaybackKey(body, platform) {
+    const encrypted = bytesField(body, 3);
+    const encryptKey = encrypted && bytesField(encrypted, 5);
+    if (!encryptKey?.length) return false;
+    const expected = readConfig()[platform];
+    for (const pair of keyCandidates(expected)) {
+      try {
+        if (sameBytes(encryptKey, decodeBase64(pair.encryptKey))) return true;
+      } catch {
+        // Keep other in-flight keys when one entry is malformed.
+      }
+    }
+    clearKeys(platform, expected);
+    return false;
+  }
+
+  requestMain();
+})();
```
</details>

**response_gholts.js**（新增） · +1917 / -0

<details>
<summary>展开差异（+1917 / -0）</summary>

```diff
@@ -0,0 +1,1917 @@
+// Build: bun run build youtube
+(() => {
+  const ON_THE_GO_BUNDLE_TEMPLATE = "on_the_go_controls.eml-fe|f87c8ecdb154dadd";
+  const ON_THE_GO_RESOURCES_BASE64 =
+    "CteBAdqBiO8Fz4EBCj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OBKJgQGyx86HBYGBARLzgAEKBAgGEAkKBAgHEAUKBAgKEAgKBAgYEA4KBAgZEAIKBAgfEA4KBAggEA4KBAgoEA4KBAgtEA4KBAgwEA4KBAgxEA4KBAgyEA4KBAg0EA4KBAg6EA4KBAg/EA4KBAhMEA4KBAhREA4KBAhUEA4KBAhVEA4KBAhZEA4SBAgBGAESiGIIAhgCIoFiGv5hChEIARINGgsKCQjEyOFMEgIaAAofCAISGxoZChcI65i9UBIQGg4KDAgHEggILTIECgIIAwrHYQgDEsJhWr9hCAESumEat2EKEQgBEg0aCwoJCKeU3EsSAhoACoEBCAISfRp7CnkIhIu9UBJyGnAKDAgKEggIMDIECgIIAQoMCAsSCAgxMgQKAggFCgwIDBIICDIyBAoCCAQKEAgCEgwaCgoICAESBBICCBAKDAgTEggINDIECgIIAQokCAkSIBoeChwIBxIYGhYKFAgBEhASDggEEgIIBBICCAESAggECp1gCAMSmGBalWAIARK6FiK3Fgq0FgoKUggIARIEEgIIFRKlFhqiFgoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBArdFQgDEtgVWtUVCAES0BUazRUKtREIARKwERqtEQqqEQi5lNxLEqIRGp8RCpwRCAESlxEalBEKDAgCEggIOjIECgIIAgqzCQgBEq4JIqsJCjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIARICCDMSEBIOCAYSAggBEgIIMxICCAES6gha5wgIARLiCCLfCArmBwrMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMIgwMSlAEikQEKjgEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIqGigKJggGEiIaIAoeCOoHEhkaFwoVCAESERoPCg0IARIJCCgyBQoDCIMDEnQacgpwCAMSbBpqChAIAhIMEgoIBhICCAESAggCCiIIAxIeIhwKFAoMEgoIARICCAQSAggLEgQSAggIEgQSAggLCjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAArNBwgDEsgHGsUHCsIHCPmj3EkSugcatwcKtAcIBhKvByKsBwqpBwr+Blr7BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAESAggzEswGWskGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIlUiMIARIfSh0IARIICAcyBAoCCAAaD1INCAISCQgoMgUKAwiDAxImGiQKIggBEh4iHAoUCgwSCggBEgIIBBICCAsSBBICCAgSBBICCAsKkgQIAhKNBBqKBApcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKzQEIuZe9UBLFARrCAQq/AQgBEroBIrcBCrQBCgwSCggBEgIIBBICCAsSowEaoAEKnQEI4KqfURKVARqSAQqPAQgBEooBWocBCAESdSJzCnEKLhIsCAESAggDEgIIARINGgsIBzIHCgUI/5zcexICCAESDRoLCAcyBwoFCJuNpXMSPxo9CjsIm42lcxI0GjIKDAgBEggITDIECgIIAQoQCAMSDBIKCAYSAggBEgIIBgoQCAISDBIKCAYSAggBEgIICBIMEgoIBhICCAESAggECj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCggIAhIEEgIIAwoMCAMSCAgKMgQKAggACggIARIEEgIICgp9COuYvVASdhp0CkAIBRI8IjoKHgoMEgoIARICCAQSAggLEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHChAIARIMEgoIBhICCAESAggFChAIBBIMEgoIBhICCAESAggRCgwIBhIICAoyBAoCCAEKGwiWkelQEhQaEgoQCAESDBIKCAYSAggBEgIICBLfFSLcFQrZFQoKUggIARIEEgIIFRLKFRrHFQoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBAqCFQgDEv0UWvoUCAES9RQa8hQK6hAIARLlEBriEArfEAi5lNxLEtcQGtQQCtEQCAESzBAayRAKDAgCEggIOjIECgIIAgqHCQgBEoIJIv8ICjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIAhICCDMSEBIOCAYSAggCEgIIMxICCAESvghauwgIARK2CCKzCArcBwrHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEo8BIowBCokBCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSJRojCiEIBhIdGhsKGQjqBxIUGhIKEAgBEgwaCgoICAESBBICCBkSUhpQCk4IAxJKGkgKCAgCEgQSAggYCggIAxIEEgIICAoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKrgcIAxKpBxqmBwqjBwj5o9xJEpsHGpgHCpUHCAYSkAcijQcKigcK+QZa9gYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggCEgIIMxLHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEgwaCgoICAESBBICCAgKggQIAhL9Axr6AwpcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKyQEIuZe9UBLBARq+AQq7AQgBErYBIrMBCrABCggICjIECgIIARKjARqgAQqdAQjgqp9REpUBGpIBCo8BCAESigFahwEIARJ1InMKcQouEiwIARICCAMSAggBEg0aCwgHMgcKBQj/nNx7EgIIARINGgsIBzIHCgUIm42lcxI/Gj0KOwibjaVzEjQaMgoMCAESCAhMMgQKAggBChAIAxIMEgoIBhICCAISAggGChAIAhIMEgoIBhICCAISAggIEgwSCggGEgIIAhICCAQKPgiVl71QEjcaNQozCAYSLxotCisI3KCKWhIkGiIKCAgCEgQSAggDCgwIAxIICAoyBAoCCAAKCAgBEgQSAggKCnEI65i9UBJqGmgKPAgFEjgiNgoaCggICjIECgIIARIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoICAESBBICCBYKEAgEEgwSCggGEgIIAhICCBEKDAgGEggICjIECgIIAQobCJaR6VASFBoSChAIARIMEgoIBhICCAISAggIEtIHGs8HChEIARINGgsKCQinlNxLEgIaAApfCAISWxpZClcIhIu9UBJQGk4KDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECgwICxIICDEyBAoCCAMKEAgDEgwaCgoICAESBBICCBIKEAgCEgwaCgoICAESBBICCBIK2AYIAxLTBlrQBggBEtcDItQDCtEDCgQSAggHEsgDGsUDChEIARINGgsKCQinlNxLEgIaAAqvAwgCEqoDGqcDCjsIhIu9UBI0GjIKDAgREggIVDIECgIIAgoQCAMSDBoKCggIARIEEgIIDgoQCAISDBoKCggIARIEEgIIDgrnAgiVl71QEt8CGtwCCggIBRIEEgIIDwrPAggBEsoCIscCCrABChpKGAgBEgoIVRIGCAQSAggGGggIVTIECgIIAhKRASKOAQpECihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBBICCAcSAghsEhgSFggEEgIIBxICCGwSChoICAcyBAoCCC8SRiJECjQKJFIiCAESHkocCAESCAgHMgQKAggAGg5SDAgCEggSBggEEgIIBxIMEgoIBBICCAcSAggvEgwSCggEEgIIARICCDcSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggqEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIKhIMEgoIBBICCAESAghJEvECGu4CCrABCAESqwEaqAEKpQEIoLrkpQESnAEamQEKEAgDEgwSCggBEgIIBBICCAcKKwgEEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAEKKwgFEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAIKKwgGEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAcKuAEIAhKzARqwAQotCISLvVASJhokChAIAxIMGgoKCAgBEgQSAggMChAIAhIMGgoKCAgBEgQSAggMCj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCgwIAxIICAoyBAoCCAAKCAgCEgQSAggNCggIARIEEgIICgo/COuYvVASOBo2ChIIBRIOWgwIARIICFEyBAoCCAIKDAgGEggICjIECgIIAQoICAESBBICCBMKCAgEEgQSAggUEt8VItwVCtkVCgpSCAgBEgQSAggVEsoVGscVChEIARINGgsKCQinlNxLEgIaAAotCAISKRonCiUIhIu9UBIeGhwKDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECoIVCAMS/RRa+hQIARL1FBryFArqEAgBEuUQGuIQCt8QCLmU3EsS1xAa1BAK0RAIARLMEBrJEAoMCAISCAg6MgQKAggCCocJCAESggki/wgKPAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggDEgIIMxIQEg4IBhICCAMSAggzEgIIARK+CFq7CAgBErYIIrMICtwHCscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSjwEijAEKiQEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIlGiMKIQgGEh0aGwoZCOoHEhQaEgoQCAESDBoKCggIARIEEgIIGxJSGlAKTggDEkoaSAoICAISBBICCBoKCAgDEgQSAggICjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAAquBwgDEqkHGqYHCqMHCPmj3EkSmwcamAcKlQcIBhKQByKNBwqKBwr5Blr2BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAMSAggzEscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSDBoKCggIARIEEgIICAqCBAgCEv0DGvoDClwIhIu9UBJVGlMKGAgCEhQaEgoQCAESDFIKCAUSBggHEgIIAwoYCAMSFBoSChAIARIMUgoIBRIGCAcSAggDCg8IDhILCBkyBwoFDQAAAAAKDAgQEggIMjIECgIIAgrJAQi5l71QEsEBGr4BCrsBCAEStgEiswEKsAEKCAgKMgQKAggBEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIAxICCAYKEAgCEgwSCggGEgIIAxICCAgSDBIKCAYSAggDEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKcQjrmL1QEmoaaAo8CAUSOCI2ChoKCAgKMgQKAggBEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHCggIARIEEgIIFwoQCAQSDBIKCAYSAggDEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIAxICCAgSuhYitxYKtBYKClIICAESBBICCBUSpRYaohYKEQgBEg0aCwoJCKeU3EsSAhoACi0IAhIpGicKJQiEi71QEh4aHAoMCAoSCAgwMgQKAggDCgwIDBIICDIyBAoCCAQK3RUIAxLYFVrVFQgBEtAVGs0VCrURCAESsBEarREKqhEIuZTcSxKiERqfEQqcEQgBEpcRGpQRCgwIAhIICDoyBAoCCAIKswkIARKuCSKrCQo8CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAQSAggzEhASDggGEgIIBBICCDMSAggBEuoIWucICAES4ggi3wgK5gcKzAZayQYIAhKdBlqaBggCEoEBWn8IAhJgWl4IAhIsEioIARICCAMSAggBEg4aDAgHMggKBgij05+OAhICCAESChoICAcyBAoCCAYSLBIqCAESAggDEgIIARINGgsIBzIHCgUInti/RhICCAESCxoJCAcyBQoDCOoHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCIoCEpEFWo4FCAMSzgRaywQIAxKLBFqIBAgDEsgDWsUDCAMShQNaggMIAxLCAlq/AggDEv8BWvwBCAMSvAFauQEIAxJ6WngIAxI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggBEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAISGRIXCAESAggHEgYIiJfhpwESAggBEgMIqQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAxIZEhcIARICCAcSBgiIl+GnARICCAESAwiqAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggEEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCLMCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAUSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBhIZEhcIARICCAcSBgiIl+GnARICCAESAwi/AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMQCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAgSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICRIZEhcIARICCAcSBgiIl+GnARICCAESAwjGAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggKEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCOECEiVSIwgBEh9KHQgBEggIBzIECgIIABoPUg0IAhIJCCgyBQoDCPMCEpQBIpEBCo4BCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSKhooCiYIBhIiGiAKHgjqBxIZGhcKFQgBEhEaDwoNCAESCQgoMgUKAwjzAhJ0GnIKcAgDEmwaagoQCAISDBIKCAYSAggEEgIIAgoiCAMSHiIcChQKDBIKCAESAggEEgIIChIEEgIICBIEEgIICwoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKzQcIAxLIBxrFBwrCBwj5o9xJEroHGrcHCrQHCAYSrwcirAcKqQcK/gZa+wYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggEEgIIMxLMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMI8wISJhokCiIIARIeIhwKFAoMEgoIARICCAQSAggKEgQSAggIEgQSAggLCpIECAISjQQaigQKXAiEi71QElUaUwoYCAISFBoSChAIARIMUgoIBRIGCAcSAggDChgIAxIUGhIKEAgBEgxSCggFEgYIBxICCAMKDwgOEgsIGTIHCgUNAAAAAAoMCBASCAgyMgQKAggCCs0BCLmXvVASxQEawgEKvwEIARK6ASK3AQq0AQoMEgoIARICCAQSAggKEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIBBICCAYKEAgCEgwSCggGEgIIBBICCAgSDBIKCAYSAggEEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKfQjrmL1QEnYadApACAUSPCI6Ch4KDBIKCAESAggEEgIIChIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoQCAESDBIKCAYSAggEEgIIBQoQCAQSDBIKCAYSAggEEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIBBICCAgSEAgDEAcYBCIICAcyBAoCCCQSVAgEGAQiTiJMCkAKLFIqCAESJkokCAESCAgHMgQKAggAGhZSFAgCEhASDggBEgIIBxIGCMul76cBEhASDggBEgIIBxIGCMul76cBEggSBggBEgIIAhIsCAUQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAkSnAIIBhgEIpUCIpICCoUCCiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUS3AEa2QEKIwgBEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIARIGCP/C7NsBCiMIAhIfUh0IBBIZEhcIARICCAUSAwiZEhICCAISBgj/wuzbAQojCAMSH1IdCAQSGRIXCAESAggFEgMImRISAggDEgYI/8Ls2wEKIwgEEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIBBIGCP/C7NsBChUIBRIREg8IARICCAUSAwiZEhICCAUKFQgGEhESDwgBEgIIBRIDCJkSEgIIBgoVCAcSERIPCAESAggFEgMImRISAggHEggSBggBEgIIARIsCAcQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUSmAEICBgEIpEBIo4BCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIIBxICCGwSGBIWCAQSAggHEgIIbBIKGggIBzIECgIIRhJGIkQKNAokUiIIARIeShwIARIICAcyBAoCCAAaDlIMCAISCBIGCAQSAggHEgwSCggEEgIIBxICCEYSDBIKCAQSAggBEgIITxIrCAkQChgEIiNKIQgBEhMIGBIPCAESAggHEgMI7wcSAggBGggIGDIECgIIHRKnAQgKGAQioAEinQEKmgEKBBICCAkSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggBEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIARIMEgoIBBICCAESAghWEhIICxgEIgwSCggEEgIIARICCA4SkgEIDBAZGAQiiQEihgEKEwoEEgIIBxILCBkyBwoFDQAAMEISbyJtCl4KBBICCAUSViJUCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIICRICCCYSGBIWCAQSAggJEgIIJhIKGggIBzIECgIIAhIMEgoIBBICCAkSAggCEgsIGTIHCgUNAABgQhImCA0QBxgEIh4iHAoQCgQSAggHEggIBzIECgIIJBIICAcyBAoCCCwSEwgOEBkYBCILCBkyBwoFDQAAkEISEwgPEBkYBCILCBkyBwoFDQAAEEISEwgQEBkYBCILCBkyBwoFDQAAtEISHwgREAoYBCIXEhUIARICCAcSAwj+BxICCB8SBAjp0x0SJAgSEBkYBCIcIhoKGAoQWg4IAhIEEgIIERIEEgIIBxIEEgIIDhLHAQgTEAYYBCK+ASK7AQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAISCBIGCAYSAggGCioKHkocCAESDggfEgoIARICCAQSAggHGggIHzIECgIIAxIIEgYIBhICCAUKKgoeShwIARIOCB8SCggBEgIIBBICCAcaCAgfMgQKAggHEggSBggGEgIIBQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAYSCBIGCAYSAggHEgkIBjIFCgMKASASMggUEAYYBCIqCAYyJgokCiJpZC5wbGF5ZXJfY29udHJvbHMucGxheWJhY2suYnV0dG9uEhQIFRAKGAQiDBIKCAESAggEEgIIHhJSCBYQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggREgwSCggBEgIIBBICCBESDBIKCAYSAggCEgIIBRJSCBcQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggSEgwSCggBEgIIBBICCBISDBIKCAYSAggDEgIIBRL0AggYEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI2AMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJcBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjZAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI2gMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCNsDCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjcAxINEgsIBBICCAMSAwiXARLHBQgZECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwipAxIJCCgyBQoDCKkDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKEDEgkIKDIFCgMIoQMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIowMSCQgoMgUKAwijAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwilAxIJCCgyBQoDCKUDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKcDEgkIKDIFCgMIpwMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIqwMSCQgoMgUKAwirAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIoQMSCQgoMgUKAwihAxL0AggaEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI3QMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJgBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjeAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI3wMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCOADCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjhAxINEgsIBBICCAMSAwiYARLHBQgbECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwiqAxIJCCgyBQoDCKoDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKIDEgkIKDIFCgMIogMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIpAMSCQgoMgUKAwikAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwimAxIJCCgyBQoDCKYDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKgDEgkIKDIFCgMIqAMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIrAMSCQgoMgUKAwisAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIogMSCQgoMgUKAwiiAxifia7Q8M+r8T4wAQrkhwHagYjvBdyHAQoqb25fdGhlX2dvX2NvbnRyb2xzLmVtbC1mZXxmODdjOGVjZGIxNTRkYWRkErWFAbLHzocFrYUBEp6FAQoECAYQCQoECAsQCwoECBAQDgoECBEQCAoECBIQDgoECBQQDgoECBgQBQoECB0QDgoECB8QAgoECCUQDQoECCoQDgoECCsQDgoECDAQCwoECDEQDgoFCDIQ6gcKBAhGEA4KBAhHEA4KBAhJEA4KBAhKEA4KBAhOEA4KBAhVEA4KBAhpEA4KBQiBARAOCgUIggEQDgoFCIkBEA4KBQiMARAOCgUIkQEQDhIECAEYARKUZggCGAIijWYaimYKEQgBEg0aCwoJCMTI4UwSAhoACjQIAhIwGi4KEwi5l71QEgwaCgoICAMSBBICCEMKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACr5lCAMSuWVatmUIARKxZRquZQoRCAESDRoLCgkIp5TcSxICGgAKigEIAhKFARqCAQpnCISLvVASYBpeCgwIChIICEYyBAoCCAMKDAgLEggIRzIECgIIBApACAISPBo6CjgIARI0IjIKKgoiWiAIAhIWWhQIAhIEEgIIBxIKUggIARIEEgIICRIEEgIIDxIEEgIIGRIEEgIIFwoXCOuYvVASEBoOCgwIBhIICBEyBAoCCAAKi2QIAxKGZFqDZAgBEpoeGpceChEIARINGgsKCQinlNxLEgIaAAplCAISYRpfCl0IhIu9UBJWGlQKDAgKEggIRjIECgIIAwoPCA0SCwgfMgcKBQ0AAABACgwIDBIICEkyBAoCCAQKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAIKmh0IAxKVHVqSHQgBEo0dGoodChEIARINGgsKCQinlNxLEgIaAAqcAQgCEpcBGpQBCpEBCISLvVASiQEahgEKDAgKEggIRjIECgIIAwoMCAwSCAhJMgQKAggECkEICRI9GjsKOQgBEjUaMwoxCAESLSIrChwKBBICCAoSFBISCAESAggEEgIIBBICCAESAggDEgsIHzIHCgUNAAAAAAolCAMSIRofCg8IARILCB8yBwoFDQAAYD8KDAgCEggISjIECgIIAgrVGwgDEtAbWs0bCAESlQIikgIKjwIKMFouCAISJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIIBRIEEgIILxLaARrXAQpdCAESWRpXClUIuZTcSxJOGkwKSggBEkYaRAoQCAESDBIKCAMSAggFEgIIAQoMCAISCAhOMgQKAggDCiIIAxIeGhwKGgj5o9xJEhMaEQoPCAMSCwgfMgcKBQ0AACBBCnYIAhJyGnAKbgiEi71QEmcaZQoeCAMSGhoYCggIARIEEgIILAoMCAISCAhKMgQKAggCCggIEhIEEgIIIQooCAgSJBoiCiAIARIcGhoKGAgBEhQSEggBEgIIBBICCAQSAggBEgIIBAoPCA4SCwgfMgcKBQ0AAAAAEp4IGpsICs0HCAESyAcaxQcKwgcI3JTcSxK6Bxq3BwqQBwgBEosHYogHEvsGGvgGCgwIAxIIEgYIARICCAYKEQgCEg0SCwgBEgIIAxIDCO8HChEIARINEgsIARICCAMSAwjyBwoICAcSBBICCDAKDAgIEggIVTIECgIIQQoMCAkSCBIGCAESAggECoUGCAQSgAYa/QUKEAgBEgwSCggDEgIIARICCAEKEAgFEgwSCggDEgIIARICCAUK1gUIBhLRBSLOBQrLBQorEikIARICCAYSAggBEg0aCwgYMgcKBQjP77R7EgIIARIKGggIGDIECgIIChKbBVqYBQgBErQCYrECEqMCGqACChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECsMBCAUSvgEauwEKqgEIBRKlASKiAQpMCixSKggBEiZKJAgBEggIGDIECgIIABoWUhQIAhIQEg4IARICCAQSAggHEgIIbBIcEhoIARICCAQSAggHEgIIbBIKGggIGDIECgIIRhJSIlAKPAooUiYIARIiSiAIARIICBgyBAoCCAAaElIQCAISDBIKCAESAggEEgIIBxIQEg4IARICCAQSAggHEgIIRhIQEg4IARICCAQSAggBEgIITwoMCAESCAglMgQKAggAKJaakduv9ezy3AES3AIq2QIISBIMEgoIAxICCAESAggFGsICYr8CErECGq4CChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECtEBCAUSzAEayQEKDAgBEggSBghIEgIIAQoMCAISCBIGCEgSAggCCqoBCAUSpQEiogEKTAosUioIARImSiQIARIICBgyBAoCCAAaFlIUCAISEBIOCAESAggEEgIIBxICCGwSHBIaCAESAggEEgIIBxICCGwSChoICBgyBAoCCAYSUiJQCjwKKFImCAESIkogCAESCAgYMgQKAggAGhJSEAgCEgwSCggBEgIIBBICCAcSEBIOCAESAggEEgIIBxICCAYSEBIOCAESAggEEgIIARICCDgolpqR26/17PLcASBJKEoKFAgFEhAaDgoMCAMSCAhpMgQKAggFKMqn+8eRyseEOQoiCAISHiIcChAKBBICCAoSCAglMgQKAggDEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAMKDAgQEggISTIECgIIAhK8Axq5AwrrAggBEuYCGuMCCuACCNyU3EsS2AIa1QIKxAIIARK/AmK8AhKuAhqrAgoRCAESDRILCAESAggDEgMI8gcKEQgCEg0SCwgBEgIIAxIDCO8HCgwIAxIIEgYIARICCAYKDAgEEggSBggDEgIIAgqqAQgFEqUBIqIBCkwKLFIqCAESJkokCAESCAgYMgQKAggAGhZSFAgCEhASDggBEgIIBBICCAcSAghsEhwSGggBEgIIBBICCAcSAghsEgoaCAgYMgQKAghIElIiUAo8CihSJggBEiJKIAgBEggIGDIECgIIABoSUhAIAhIMEgoIARICCAQSAggHEhASDggBEgIIBBICCAcSAghIEhASDggBEgIIBBICCAESAghOCggIBxIEEgIIMQoMCAgSCAhVMgQKAggZCgwICRIIEgYIARICCAQKFAgGEhAaDgoMCAMSCAhpMgQKAggFKNiMkrnOnfLviQEKDAgCEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAEKDAgQEggISTIECgIIAhLQDSLNDQrKDQoQWg4IAxIEEgIIGxIEEgIIHBK1DRqyDQoRCAESDRoLCgkIp5TcSxICGgAKcAgCEmwaagpoCISLvVASYRpfCgwIChIICEYyBAoCCAEKDAgQEggISTIECgIIBApBCAgSPRo7CjkIARI1GjMKMQgBEi0iKwoTCgQSAggaEgsIHzIHCgUNAAAAABIUEhIIARICCAQSAggEEgIIARICCAMKqgwIAxKlDFqiDAgBEo0GIooGCocGCgQSAggbEv4FGvsFCssFCAESxgUawwUKwAUIua29UBK4BRq1BQo8CAMSOBo2CjQIspmEUhItGisKKQgBEiUIBjIhCh8KHWJhZGdlLmVtbC1mZXw1MjkxY2ZlYWJjZTM4YjJmCi0IBRIpGicKJQjH9N1cEh4aHAoMCAcSCBIGCAMSAggPCgwIBBIIEgYIARICCAMKxQQIBhLABBq9BAqrAgj3wvBZEqMCGqACCg8IAhILCBgyBwoFCMf03VwKjAIIARKHAjqEAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggFChAIAxIMOgoKCAgYMgQKAggFCg0IBhIJCIIBMgQKAggCCo8BCJX+m7gBEoYBGoMBCg8IAhILCBgyBwoFCMf03VwKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKewiW/pu4ARJzGnEKDwgCEgsIGDIHCgUIx/TdXApeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIIBQorCAISJxolCiMIhIu9UBIcGhoKGAgJEhQaEgoQCAcSDBoKCggIARIEEgIIHRKNBiKKBgqHBgoEEgIIHBL+BRr7BQrLBQgBEsYFGsMFCsAFCLmtvVASuAUatQUKPAgDEjgaNgo0CLKZhFISLRorCikIARIlCAYyIQofCh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZgotCAUSKRonCiUIx/TdXBIeGhwKDAgHEggSBggDEgIIEAoMCAQSCBIGCAESAggDCsUECAYSwAQavQQKqwII98LwWRKjAhqgAgoPCAISCwgYMgcKBQjH9N1cCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIIBQoQCAMSDDoKCggIGDIECgIIBQoNCAYSCQiCATIECgIIAgqPAQiV/pu4ARKGARqDAQoPCAISCwgYMgcKBQjH9N1cCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCnsIlv6buAEScxpxCg8IAhILCBgyBwoFCMf03VwKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAUKKwgCEicaJQojCISLvVASHBoaChgICRIUGhIKEAgHEgwaCgoICAESBBICCB0Sjg4iiw4KiA4KBBICCBAS/w0a/A0KEQgBEg0aCwoJCKeU3EsSAhoACiIIAhIeGhwKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/CsINCAMSvQ1aug0IARKZAxqWAwoRCAESDRoLCgkIp5TcSxICGgAKygEIAhLFARrCAQqmAQiEi71QEp4BGpsBCgwIChIICEYyBAoCCAMKDAgMEggISTIECgIIBAolCAMSIRofCg8IARILCB8yBwoFDQAAgD8KDAgCEggISjIECgIIAgoQCAISDBoKCggIARIEEgIIEwpECAkSQBo+CjwIARI4GjYKNAgBEjAiLgosCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCAgSBBICCBIKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACrMBCAMSrgFaqwEIARKmARqjAQpVCAESURpPCk0InKzQ+AESRRpDCkEIARI9IjsKOQosEioIARICCAYSAggBEg4aDAgYMggKBgjijtGxAhICCAESChoICBgyBAoCCAESCQiJATIECgIIAQpKCAISRhpECkIIhIu9UBI7GjkKEAgCEgwaCgoICAESBBICCBEKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAISmQoilgoKkwoKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICBLqCRrnCQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAgKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAorCAQSJwgGMiMKIQofY2hhcHRlcl92aWRlb19hY3Rpb25fYnV0dG9uX2tleQrfAQgCEtoBGtcBCnYIhIu9UBJvGm0KEAgDEgwaCgoICAESBBICCB4KEAgCEgwaCgoICAESBBICCB4KDQgREgkIjAEyBAoCCAIKOAgBEjQaMgoXCAESExoRCg8IARILCB8yBwoFDQAAAAAKFwgEEhMaEQoPCAESCwgfMgcKBQ0AAAAACl0IlZe9UBJWGlQKUggGEk4aTApKCJCs3JIBEkIaQAo0CAESMFIuCAESKkooCAESCAgYMgQKAggAGhpSGAgCEhQSEggDEgIICBIGCP/C7NsBEgIIBAoICAMSBBICCCASqAgapQgK5QcIARLgBxrdBwraBwi5rb1QEtIHGs8HCl0IAxJZGlcKVQiymYRSEk4aTApKCAESRggGMkIKQAo+ZW5nYWdlbWVudF9wYW5lbF9sYXJnZV9wbGF5ZXJfY29udHJvbHMuZW1sLWZlfGVhYTZlMDVjOTJlNmVlNzgKjwEIBRKKARqHAQqEAQjIj6n1ARJ8GnoKDAgFEggSBggDEgIIAwoMCAISCBIGCAESAggECjwIAxI4IjYKNAooSiYIARIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIIEgYIARICCAYKEAgEEgwSCggBEgYI/93C4AEKDAgHEggSBggBEgIIAwrbBQgGEtYFGtMFCr8DCPfC8FkStwMatAMKEAgCEgwIGDIICgYIyI+p9QEKnwMIARKaAzqXAwp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAMKEAgDEgw6CgoICBgyBAoCCAMKDQgGEgkIggEyBAoCCAIKkAEijQEKigEKO0o5CAYSKwgYUicIAxIjCAYyHwodChsveW91dHViZS9hcHAvcGxheWVyX292ZXJsYXkaCAgYMgQKAggAEksaSQonCAESIwgGMh8KHQobL3lvdXR1YmUvYXBwL3BsYXllcl9vdmVybGF5CgwIAhIICBgyBAoCCAQKEAgDEgw6CgoICBgyBAoCCAQKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCMiPqfUBCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCMiPqfUBCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggDCjsIAhI3GjUKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/ChcIlZe9UBIQGg4KDAgHEggIETIECgIIABKlLxqiLwoRCAESDRoLCgkIp5TcSxICGgAKlwEIAhKSARqPAQp0CISLvVASbRprCgwIChIICEYyBAoCCAEKDAgLEggIRzIECgIIBQoMCAwSCAhJMgQKAggCCg0IExIJCJEBMgQKAggBCg8IDRILCB8yBwoFDQAAgD4KHwgJEhsaGQoXCAcSExoRCg8IARILCB8yBwoFDQAAwEEKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACvItCAMS7S1a6i0IARKZByKWBwqTBwokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggNEuoGGucGChEIARINGgsKCQinlNxLEgIaAApVCAISURpPCk0IhIu9UBJGGkQKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCB8KEAgCEgwaCgoICAESBBICCB8KDAgMEggISTIECgIIBAr6BQgDEvUFWvIFCAES7QUa6gUK5wUIARLiBRrfBQrcBQi5rb1QEtQFGtEFCkYIAxJCGkAKPgiymYRSEjcaNQozCAESLwgGMisKKQonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5CjwIBRI4GjYKNAjEosiCARIsGioKDAgKEggSBggDEgIIDQoMCAMSCBIGCAESAggECgwIBhIIEgYIARICCAMKyAQIBhLDBBrABAqsAgj3wvBZEqQCGqECChAIAhIMCBgyCAoGCMSiyIIBCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBgoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICQoQCAMSDDoKCggIGDIECgIICQoNCAYSCQiCATIECgIIAgqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgjEosiCAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAYKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgjEosiCAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICRKvCRqsCQrRBwgBEswHGskHCsYHCLmtvVASvgcauwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKdggFEnIacApuCLr3oK0BEmYaZAoQCAUSDBoKCggIEBIEEgIIQgo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAESCBIGCAESAggECgwICxIIEgYIARICCAMK9QUIBhLwBRrtBQrZAwj3wvBZEtEDGs4DChAIAhIMCBgyCAoGCLr3oK0BCrkDCAEStAM6sQMKqgEipwEKpAEKSEpGCAYSOAgYUjQIAxIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5GggIGDIECgIIABJYGlYKNAgBEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgCEggIGDIECgIIBgoQCAMSDDoKCggIGDIECgIIBgp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAgKEAgDEgw6CgoICBgyBAoCCAgKDQgGEgkIggEyBAoCCAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCLr3oK0BCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCLr3oK0BCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggICjUIBBIxCAYyLQorCilhdWRpb190b2dnbGVfb25seV92aWRlb19hY3Rpb25fYnV0dG9uX2tleQqeAQgCEpkBGpYBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAIAhIMGgoKCAgBEgQSAggeCkkIlZe9UBJCGkAKPggGEjoaOAo2CJCs3JIBEi4aLAogCAESHFoaCAISClIICAESBBICCDYSClIICAESBBICCDcKCAgDEgQSAgggEugJIuUJCuIJCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCBMSuQkatgkK1QcIARLQBxrNBwrKBwi5rb1QEsIHGr8HCkkIAxJFGkMKQQiymYRSEjoaOAo2CAESMggGMi4KLAoqdmlkZW9fYWN0aW9uX2J1dHRvbi5lbWwtZmV8YTk2ZWNjYjY3ODZlYTMzCnoIBRJ2GnQKcgi696CtARJqGmgKFAgFEhAaDgoMCBASCBIGCAMSAggTCgwIARIIEgYIARICCAQKNAgHEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgLEggSBggBEgIIAwr1BQgGEvAFGu0FCtkDCPfC8FkS0QMazgMKEAgCEgwIGDIICgYIuvegrQEKuQMIARK0AzqxAwqqASKnAQqkAQpISkYIBhI4CBhSNAgDEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkaCAgYMgQKAggAElgaVgo0CAESMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAISCAgYMgQKAggGChAIAxIMOgoKCAgYMgQKAggGCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICAoQCAMSDDoKCggIGDIECgIICAoNCAYSCQiCATIECgIIAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggLCgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKkAEIlf6buAEShwEahAEKEAgCEgwIGDIICgYIuvegrQEKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggLCgwIGDIICgYIy6XvpwEKfAiW/pu4ARJ0GnIKEAgCEgwIGDIICgYIuvegrQEKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAgKJwgEEiMIBjIfCh0KG2Fza192aWRlb19hY3Rpb25fYnV0dG9uX2tleQqyAQgCEq0BGqoBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAIAhIMGgoKCAgBEgQSAggeCl0IlZe9UBJWGlQKUggGEk4aTApKCJCs3JIBEkIaQAo0CAESMFIuCAESKkooCAESCAgYMgQKAggAGhpSGAgCEhQSEggDEgIIExIGCP/C7NsBEgIIBAoICAMSBBICCCAS7gki6wkK6AkKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICRK/CRq8CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAkKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAotCAQSKQgGMiUKIwohdmFyaXNwZWVkX3ZpZGVvX2FjdGlvbl9idXR0b25fa2V5CrIBCAISrQEaqgEKSQiEi71QEkIaQAoICA4SBBICCEUKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCEcKEAgCEgwaCgoICAESBBICCB4KXQiVl71QElYaVApSCAYSThpMCkoIkKzckgESQhpACjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggJEgYI/8Ls2wESAggECggIAxIEEgIIIBK7CRq4CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAcKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAopCAQSJQgGMiEKHwodcXVldWVfdmlkZW9fYWN0aW9uX2J1dHRvbl9rZXkKsgEIAhKtARqqAQpJCISLvVASQhpACggIDhIEEgIIRQoQCAQSDBoKCggIARIEEgIIRgoQCAMSDBoKCggIARIEEgIIRwoQCAISDBoKCggIARIEEgIIHgpdCJWXvVASVhpUClIIBhJOGkwKSgiQrNySARJCGkAKNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAcSBgj/wuzbARICCAQKCAgDEgQSAgggEhMIAxgEIg0SCwgBEgIIARIDCJUSEjkIBBAGGAQiMQgGMi0KKwopL3lvdXR1YmUvYXBwL29uX3RoZV9nb19tZW51X3RyaWdnZXJfc3RhdGUSNwgFEAYYBCIvCAYyKwopCicveW91dHViZS9hcHAvb25fdGhlX2dvX2F1ZGlvX29ubHlfc3RhdGUSQAgGEAsYBCI4GjYKNAjWlelQEi0aKwopCLXhn48BEiEaHwodCAISGRoXChUIAxIRCAYyDQoLCglvbi10aGUtZ28SJggHEBEYBCIeShwIARIOCBASCggBEgIIBRICCAUaCAgQMgQKAggAEiYICBARGAQiHkocCAESDggQEgoIARICCAUSAggFGggIEDIECgIIARImCAkQERgEIh5KHAgBEg4IEhIKCAESAggFEgIIBhoICBIyBAoCCAESVAgKEBEYBCJMWkoIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIBBJUCAsQERgEIkxaSggDEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggBEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggCEhgIDBARGAQiEFoOCAISBBICCAsSBBICCAgSZwgNEBEYBCJfIl0KUQorEikIARICCAYSAggBEg0aCwgYMgcKBQjd5bR7EgIIARIKGggIGDIECgIIChIiSiAIARISCB0SDggBEgIIBRICCAoSAggDGggIHTIECgIIAxIICBEyBAoCCAASGAgOEB8YBCIQEg4IARICCAUSAggEEgIIAhIyCA8QERgEIipKKAgEEhIIHxIOCAESBgj+3cLgARICCAEaEBIOCAESBgj+3cLgARICCAMSNwgQEBEYBCIvEi0IARICCAYSAggBEg0aCwgYMgcKBQjdrbJ1EgIIARIOGgwIGDIICgYInKzQ+AESEwgREB8YBCILCB8yBwoFDQAANEISEwgSEB8YBCILCB8yBwoFDQAAcEESWwgTEB8YBCJTIlEKSQokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggIEiEIH1odCAQSDQgGMgkKBwoFYSBiICsSBBICCBESBBICCBISBBICCBESLAgUEB8YBCIkIiIKEwoEEgIICRILCB8yBwoFDQAASEMSCwgfMgcKBQ0AAIJDEhMIFRAfGAQiCwgfMgcKBQ0AAFBAEkgIFhAfGAQiQAgfWjwIBBIPCAYyCwoJCgdhIGIgbWF4EiEIH1odCAQSDQgGMgkKBwoFYSBiIC8SBBICCA4SBBICCBUSBBICCBQSNwgXEB8YBCIvCB9aKwgEEg8IBjILCgkKB2EgYiBtYXgSEBIOCAESBgj+3cLgARICCAESBBICCBYSEwgYEB8YBCILCB8yBwoFDQAAcEISygEIGRAfGAQiwQEIH1q8AQgEEg8IBjILCgkKB2EgYiBtYXgSoAEIH1qbAQgEEg0IBjIJCgcKBWEgYiAtEoEBCB9afQgEEg0IBjIJCgcKBWEgYiAtEhASDggBEgIIBRICCAQSAggCElgIH1pUCAQSDQgGMgkKBwoFYSBiICoSLwgfWisIBBINCAYyCQoHCgVhIGIgLxILCB8yBwoFDQAAEEESCwgfMgcKBQ0AAIBBEhASDggBEgIIBRICCAQSAggBEgQSAggYEgQSAggUEiYIGhARGAQiHkocCAQSEggfEg4IARIGCP7dwuABEgIIARoEEgIIFBJECBsQERgEIjxaOggCEhASDggBEgYI/93C4AESAggWEiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCA8SRAgcEBEYBCI8WjoIAhIQEg4IARIGCP/dwuABEgIIGBIkUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggQEhwIHRAfGAQiFBISCAESAggEEgIIBBICCAESAggBEhMIHhAfGAQiCwgfMgcKBQ0AAChCEhMIHxAfGAQiCwgfMgcKBQ0AAIhCEhAIIBAlGAQiCAglMgQKAggVEhMIIRAfGAQiCwgfMgcKBQ2BleM/Eh8IIhARGAQiFxIVCAESAggDEgMI/gcSAggfEgQIk4seEhMIIxAfGAQiCwgfMgcKBQ1mZqY/EjwIJBAfGAQiNAgfWjAIBBINCAYyCQoHCgVhIGIgKhIQEg4IARIGCP7dwuABEgIIAxILCB8yBwoFDQAAYD8SPAglEB8YBCI0CB9aMAgEEg0IBjIJCgcKBWEgYiAqEhASDggBEgYI/t3C4AESAggDEgsIHzIHCgUNAAAAPxITCCYQHxgEIgsIHzIHCgUNAADSQxI1CCcQHxgEIi0IH1opCAQSDQgGMgkKBwoFYSBiIC0SEBIOCAESAggFEgIIBBICCAISBBICCBgSNwgoEB8YBCIvCB9aKwgEEg8IBjILCgkKB2EgYiBtaW4SEBIOCAESBgj+3cLgARICCAESBBICCCcSTwgpEB8YBCJHCB9aQwgEEg8IBjILCgkKB2EgYiBtYXgSIQgfWh0IBBINCAYyCQoHCgVhIGIgLRIEEgIIKBIEEgIIJhILCB8yBwoFDQAAAAASKQgqEB8YBCIhCB9aHQgEEg0IBjIJCgcKBWEgYiAqEgQSAggpEgQSAgghEisIKxAfGAQiIwgfWh8IBBIPCAYyCwoJCgdhIGIgbWluEgQSAggkEgQSAggqEn0ILBAfGAQidSJzCmQKP1o9CAISJVojCAISBBICCCISGUoXCAYSBggfEgIIJBoLCB8yBwoFDQAAAAASEkoQCAQSBggfEgIIKxoEEgIIJBIhCB9aHQgEEg0IBjIJCgcKBWEgYiAvEgQSAggrEgQSAggkEgsIHzIHCgUNAACAPxKcAQgtEBEYBCKTASKQAQpHCgQSAggiEj9aPQgCEiVKIwgGEhIIHxIOCAESBgj+3cLgARICCAMaCwgfMgcKBQ0AAAAAEhJKEAgHEgYIHxICCCsaBBICCCUSRUpDCAQSLQgfWikIBBINCAYyCQoHCgVhIGIgKhIQEg4IARIGCP7dwuABEgIIAxIEEgIIIxoQEg4IARIGCP7dwuABEgIIARJSCC4QERgEIkoiSApACiwSKggBEgIIBhICCAESDhoMCBgyCAoGCN2ki6kBEgIIARIKGggIGDIECgIICBIQEg4IARIGCP7dwuABEgIICBIEEgIILRIkCC8QERgEIhxaGggCEhBaDggCEgQSAggtEgQSAgguEgQSAggKEiQIMBgEIh4aHAoMCAESCAgqMgQKAggCCgwIAhIICCsyBAoCCAISJAgxGAQiHhocCgwIARIICCoyBAoCCAMKDAgCEggIKzIECgIIAxJFCDIQCxgEIj0aOwo5CICrn1ESMhowCggIARIEEgIIBAokCAISIFIeCAQSGhoYCggIARIEEgIIBAoMCAISCAgRMgQKAggAEkUIMxALGAQiPRo7CjkIgKufURIyGjAKCAgBEgQSAggFCiQIAhIgUh4IBBIaGhgKCAgBEgQSAggFCgwIAhIICBEyBAoCCAASdAg0EAsYBCJsGmoKaAjgqp9REmEaXwpdCAESWVpXCAESFBISCAMSAggGEgYI/8Ls2wESAggEEj0aOwo5CICrn1ESMhowCggIARIEEgIIBQokCAISIFIeCAQSGhoYCggIARIEEgIIBQoMCAISCAgRMgQKAggBEjsINRALGAQiMxoxCi8I4KqfURIoGiYKJAgBEiBaHggBEhQSEggDEgIIDBIGCP/C7NsBEgIIBBIEEgIIMxJsCDYQERgEImRaYggDEiZKJAgBEhYIMRISCAMSAggGEgYI/8Ls2wESAggOGggIMTIECgIIAxI2UjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggGEgYI/8Ls2wESAggEEmwINxARGAQiZFpiCAMSJkokCAESFggxEhIIAxICCAwSBgj/wuzbARICCA4aCAgxMgQKAggDEjZSNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAwSBgj/wuzbARICCAQSBAg4GAMSBgg5EDIYAxIGCDoQMBgDEgYIOxAyGAMSagg8GAQiZCJiClYKClIICAESBBICCDYSSEJGCDgSCBIGCAMSAggGGjYaNAoyCP/C7NsBEioIMEImCDoSEBIOCAMSAggGEgYI/8Ls2wEaDhoMCgoIBBIGCAsSAgg0IDsgORIIEgYIAxICCAYSBAg9GAMSBgg+EDIYAxIGCD8QMBgDEgYIQBAyGAMSaghBGAQiZCJiClYKClIICAESBBICCDcSSEJGCD0SCBIGCAMSAggMGjYaNAoyCP/C7NsBEioIMEImCD8SEBIOCAMSAggMEgYI/8Ls2wEaDhoMCgoIBBIGCAsSAgg1IEAgPhIIEgYIAxICCAwSkAEIQhgEIokBIoYBCmQKBBICCAwSXCJaClIKSlpICAISLVIrCAESJ0olCAESCAgYMgQKAggAGhdSFQgCEhESDwgBEgIIARIDCJUSEgIIEhIVEhMIARICCAESAwiVEhICCBISAggCEgQSAghBEgQSAgg8Eh4iHAoQCgQSAgguEggSBggDEgIIDBIIEgYIAxICCAYScghDEAsYBCJqImgKZgoVEhMIARICCAESAwiVEhICCA4SAggCEk0aSwpJCOCqn1ESQhpACj4IARI6WjgIARIcIhoKGAoQWg4IAxIEEgIICxIEEgIIDRIEEgIIBhIQIg4KDAoEEgIIDBIEEgIIMxIEEgIIMhIfCEQQERgEIhcSFQgBEgIIAxIDCP4HEgIIHxIECOnTHRIfCEUQHxgEIhciFQoTCgQSAghEEgsIHzIHCgUNAACAPxIYCEYQHxgEIhAiDgoMCgQSAghEEgQSAggeEh4IRxAfGAQiFiIUCgwKBBICCEQSBBICCB8SBBICCB4SBAhIGAMSBghJEBgYAxIGCEoQGBgDGIz3tbWrvsOEkgEg3bXTitvZo774ASonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5Kj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OCoqdmlkZW9fYWN0aW9uX2J1dHRvbi5lbWwtZmV8YTk2ZWNjYjY3ODZlYTMzKh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZioQMzkwOTFlNTExOGZlZDNjYSoQODlkZmM4ZWNlNzI0ODY1OCoQZGNlNWIzYWFmYjY0NGQxNjAB";
+
+  const textEncoder = new TextEncoder();
+  const utf8 = new TextDecoder("utf-8", {
+    fatal: true
+  });
+  const schema = {
+    Browse: [
+      [9, "content", "BrowseContent"],
+      [10, "onResponseReceivedAction", "BrowseContent"],
+    ],
+    BrowseContent: [
+      [58173949, "singleColumnResultsRenderer", "SingleColumnResultsRenderer"],
+      [153515154, "elementRenderer", "ElementRenderer"],
+      [49399797, "sectionListRenderer", "SectionListRenderer"],
+    ],
+    SingleColumnResultsRenderer: [
+      [1, "tabs", "BrowseTabSupportedRenderer", true]
+    ],
+    BrowseTabSupportedRenderer: [
+      [58174010, "tabRenderer", "TabRenderer"]
+    ],
+    TabRenderer: [
+      [1, "endpoint", "TabEndpoint"],
+      [4, "content", "BrowseContent"],
+    ],
+    TabEndpoint: [
+      [48687626, "browse", "TabBrowseEndpoint"]
+    ],
+    TabBrowseEndpoint: [
+      [3, "params", "string"]
+    ],
+    ElementRenderer: [
+      [172660663, "videoRendererContent", "VideoRendererContent"]
+    ],
+    VideoRendererContent: [
+      [1, "richItemContents", "VideoInfo", true],
+      [2, "renderInfo", "RenderInfo"],
+    ],
+    VideoInfo: [
+      [168777401, "videoContext", "VideoContext"]
+    ],
+    VideoContext: [
+      [3, "layout", "ElementLayout"],
+      [5, "videoContent", "VideoContent"],
+    ],
+    ElementLayout: [
+      [172035250, "layoutRender", "LayoutRender"]
+    ],
+    VideoContent: [
+      [413471385, "element", "ElementModel"],
+      [512694658, "smartSkipButton", "SmartSkipButton"],
+      [232954548, "videoLockup", "VideoLockup"],
+      [454362329, "sponsoredVideo", "bytes"],
+      [491441836, "sponsoredDisplay", "bytes"],
+    ],
+    ElementModel: [
+      [1, "data", "ElementData"]
+    ],
+    ElementData: [
+      [1829, "shoppingShelf", "bytes"]
+    ],
+    SmartSkipButton: [
+      [1, "actions", "SmartSkipActions"],
+      [13, "controller", "SmartSkipController"],
+      [17, "displayLimit", "uint"],
+    ],
+    SmartSkipActions: [
+      [3, "items", "SmartSkipAction", true]
+    ],
+    SmartSkipAction: [
+      [9, "displayLimit", "uint"]
+    ],
+    SmartSkipController: [
+      [7, "promotionMode", "bool"]
+    ],
+    VideoLockup: [
+      [33, "attachments", "Attachment", true],
+      [34, "attachmentStateKey", "bytes"],
+    ],
+    Attachment: [
+      [9, "products", "bytes", true]
+    ],
+    RenderInfo: [
+      [183314536, "layoutRender", "LayoutRender"]
+    ],
+    LayoutRender: [
+      [1, "eml", "string"]
+    ],
+    SectionListRenderer: [
+      [1, "sectionListSupportedRenderers", "SectionListSupportedRenderer", true],
+      [32, "promotedContents", "bytes", true],
+    ],
+    SectionListSupportedRenderer: [
+      [50195462, "itemSectionRenderer", "ItemSectionRenderer"],
+      [51845067, "shelfRenderer", "ShelfRenderer"],
+    ],
+    ItemSectionRenderer: [
+      [1, "richItemContents", "RichItemContent", true]
+    ],
+    RichItemContent: [
+      [153515154, "videoWithContextRenderer", "ElementRenderer"]
+    ],
+    ShelfRenderer: [
+      [5, "richSectionContent", "RichSectionContent"]
+    ],
+    RichSectionContent: [
+      [51431404, "reelShelfRenderer", "ReelShelfRenderer"]
+    ],
+    ReelShelfRenderer: [
+      [1, "richItemContents", "RichItemContent", true]
+    ],
+    Next: [
+      [7, "content", "NextContent"],
+      [8, "onResponseReceivedAction", "BrowseContent"],
+      [14, "playerOverlays", "PlayerOverlays"],
+      [25, "engagementPanels", "EngagementPanel", true],
+      [777, "frameworkUpdates", "bytes"],
+    ],
+    EngagementPanel: [
+      [138681066, "renderer", "EngagementPanelRenderer"]
+    ],
+    EngagementPanelRenderer: [
+      [3, "content", "BrowseContent"]
+    ],
+    NextContent: [
+      [51779735, "nextResult", "NextResult"]
+    ],
+    NextResult: [
+      [1, "content", "BrowseContent"]
+    ],
+    PlayerOverlays: [
+      [78882851, "renderer", "PlayerOverlayRenderer"]
+    ],
+    PlayerOverlayRenderer: [
+      [2, "overflowMenu", "bytes"],
+      [3, "related", "RelatedOverlay"],
+      [42, "overlayCollections", "OverlayCollection", true],
+    ],
+    OverlayCollection: [
+      [401855120, "renderer", "OverlayCollectionRenderer"]
+    ],
+    OverlayCollectionRenderer: [
+      [2, "overlays", "OverlayItem", true]
+    ],
+    OverlayItem: [
+      [401855122, "content", "OverlayContent"]
+    ],
+    OverlayContent: [
+      [1, "item", "RichItemContent"]
+    ],
+    RelatedOverlay: [
+      [29209665, "contents", "RelatedOverlayContents"]
+    ],
+    RelatedOverlayContents: [
+      [2, "contents", "RichItemContent", true]
+    ],
+    Player: [
+      [15, "playerConfig", "PlayerConfig"],
+      [60, "overlayCollections", "OverlayCollection", true],
+      [61, "paidPromotion", "bytes"],
+      [7, "adPlacements", "bytes", true],
+      [2, "playabilityStatus", "PlayabilityStatus"],
+      [9, "playbackTracking", "PlaybackTracking"],
+      [68, "adSlots", "bytes", true],
+    ],
+    PlayerConfig: [
+      [1, "granularVariableSpeedConfig", "PlaybackSpeedConfig"]
+    ],
+    PlaybackSpeedConfig: [
+      [1, "minimumPlaybackRate", "uint"],
+      [2, "maximumPlaybackRate", "uint"],
+    ],
+    PlayabilityStatus: [
+      [21, "pictureInPictureRender", "PictureInPictureSupportedRenderer"],
+      [11, "backgroundPlayerRender", "BackgroundSupportedRenderer"],
+    ],
+    PictureInPictureSupportedRenderer: [
+      [151635310, "pictureInPictureAbility", "PictureInPictureAbility"]
+    ],
+    PictureInPictureAbility: [
+      [1, "active", "bool"],
+      [4, "f4", "uint"],
+      [6, "f6", "uint"],
+      [8, "f8", "uint"],
+    ],
+    BackgroundSupportedRenderer: [
+      [64657230, "backgroundAbility", "BackgroundAbility"]
+    ],
+    BackgroundAbility: [
+      [1, "active", "bool"]
+    ],
+    PlaybackTracking: [
+      [18, "pageadViewthroughconversion", "bytes"]
+    ],
+    Search: [
+      [4, "content", "BrowseContent"],
+      [7, "onResponseReceivedCommand", "OnResponseReceivedCommand"],
+    ],
+    OnResponseReceivedCommand: [
+      [50195462, "itemSectionRenderer", "ItemSectionRenderer"],
+      [49399797, "appendContinuationItemsAction", "SectionListRenderer"],
+    ],
+    Shorts: [
+      [2, "entries", "Entry", true]
+    ],
+    Entry: [
+      [1, "command", "Command"]
+    ],
+    Command: [
+      [139608561, "reelWatchEndpoint", "ReelWatchEndpoint"]
+    ],
+    ReelWatchEndpoint: [
+      [16, "adClientParams", "AdClientParams"]
+    ],
+    AdClientParams: [
+      [1, "isAd", "bool"]
+    ],
+    Guide: [
+      [4, "labelItems", "GuideItem", true],
+      [6, "iconItems", "GuideItem", true],
+    ],
+    GuideItem: [
+      [117866661, "guideSectionRenderer", "GuideSectionRenderer"]
+    ],
+    GuideSectionRenderer: [
+      [1, "rendererItems", "RendererItem", true]
+    ],
+    RendererItem: [
+      [318370163, "iconRender", "guideEntryRenderer"],
+      [117501096, "labelRender", "guideEntryRenderer"],
+    ],
+    guideEntryRenderer: [
+      [1, "browseId", "string"]
+    ],
+    Setting: [
+      [6, "settingItems", "SettingItem", true],
+      [7, "collectionItems", "SettingItem", true],
+    ],
+    SettingItem: [
+      [88478200, "backgroundPlayBackSettingRenderer", "BackgroundPlayBackSettingRenderer"],
+      [66930374, "settingCategoryCollectionRenderer", "SettingCategoryCollectionRenderer"],
+    ],
+    BackgroundPlayBackSettingRenderer: [
+      [2, "backgroundPlayback", "bool"],
+      [14, "icon", "Icon"],
+    ],
+    Icon: [
+      [1, "iconType", "uint"]
+    ],
+    SettingCategoryCollectionRenderer: [
+      [3, "subSettings", "SubSetting", true],
+      [4, "categoryId", "uint"],
+    ],
+    SubSetting: [
+      [61331416, "settingBooleanRenderer", "SettingBooleanRenderer"]
+    ],
+    SettingBooleanRenderer: [
+      [5, "enableServiceEndpoint", "ServiceEndpoint"],
+      [6, "disableServiceEndpoint", "ServiceEndpoint"],
+      [15, "itemId", "uint"],
+    ],
+    ServiceEndpoint: [
+      [81212182, "setClientSettingEndpoint", "SetClientSettingEndpoint"]
+    ],
+    SetClientSettingEndpoint: [
+      [1, "settingData", "SettingData"]
+    ],
+    SettingData: [
+      [1, "clientSettingEnum", "ClientSettingEnum"],
+      [3, "boolValue", "bool"],
+    ],
+    ClientSettingEnum: [
+      [1, "item", "uint"]
+    ],
+    Watch: [
+      [1, "contents", "WatchContent", true]
+    ],
+    ResolveUrl: [
+      [2, "endpoint", "NavigationEndpoint"]
+    ],
+    NavigationEndpoint: [
+      [48687757, "watch", "NavigationWatch"]
+    ],
+    NavigationWatch: [
+      [68146959, "embedded", "EmbeddedPlayer"]
+    ],
+    EmbeddedPlayer: [
+      [68202535, "response", "EmbeddedPlayerBody"]
+    ],
+    EmbeddedPlayerBody: [
+      [1, "player", "Player"]
+    ],
+    WatchContent: [
+      [2, "player", "Player"],
+      [3, "next", "Next"],
+    ],
+  };
+  const contentTypes = new Set([
+    "Browse",
+    "BrowseContent",
+    "BrowseTabSupportedRenderer",
+    "ElementRenderer",
+    "EmbeddedPlayer",
+    "EmbeddedPlayerBody",
+    "EngagementPanel",
+    "EngagementPanelRenderer",
+    "ItemSectionRenderer",
+    "NavigationEndpoint",
+    "NavigationWatch",
+    "Next",
+    "NextContent",
+    "NextResult",
+    "OnResponseReceivedCommand",
+    "OverlayCollection",
+    "OverlayCollectionRenderer",
+    "OverlayContent",
+    "OverlayItem",
+    "Player",
+    "PlayerOverlayRenderer",
+    "PlayerOverlays",
+    "ReelShelfRenderer",
+    "RelatedOverlay",
+    "RelatedOverlayContents",
+    "ResolveUrl",
+    "RichItemContent",
+    "RichSectionContent",
+    "Search",
+    "SectionListRenderer",
+    "SectionListSupportedRenderer",
+    "ShelfRenderer",
+    "SingleColumnResultsRenderer",
+    "TabRenderer",
+    "VideoContent",
+    "VideoContext",
+    "VideoInfo",
+    "VideoLockup",
+    "VideoRendererContent",
+    "Watch",
+    "WatchContent",
+  ]);
+
+  const CONFIG_KEY = "YouTubeConfig";
+  const QUALITY_KEY = "YouTubeQuality";
+
+  function readConfig(key = CONFIG_KEY, limit = Infinity) {
+    // Propagate read errors; do not treat them as empty config.
+    const stored = $persistentStore.read(key);
+    if (typeof stored === "string" && stored.length > limit) return {};
+    try {
+      const value = JSON.parse(stored || "{}");
+      return value && typeof value === "object" && !Array.isArray(value) ? value : {};
+    } catch {
+      return {};
+    }
+  }
+
+  function writeConfig(config) {
+    return $persistentStore.write(JSON.stringify(config), CONFIG_KEY);
+  }
+
+  function concatBytes(chunks) {
+    const result = new Uint8Array(chunks.reduce((n, b) => n + b.length, 0));
+    let offset = 0;
+    for (const bytes of chunks) {
+      result.set(bytes, offset);
+      offset += bytes.length;
+    }
+    return result;
+  }
+
+  function sameBytes(a, b) {
+    return a === b || (a.length === b.length && a.every((value, i) => value === b[i]));
+  }
+
+  function varint(value) {
+    const bytes = [];
+    do {
+      bytes.push((value % 128) | (value > 127 ? 128 : 0));
+      value = Math.floor(value / 128);
+    } while (value);
+    return new Uint8Array(bytes);
+  }
+
+  function wireFields(bytes) {
+    const fields = [];
+    let offset = 0;
+
+    function read() {
+      let value = 0,
+        scale = 1;
+      for (let i = 0; i < 5; i++) {
+        if (offset >= bytes.length) throw new Error("Truncated protobuf varint");
+        const byte = bytes[offset++];
+        value += (byte & 127) * scale;
+        if (!(byte & 128)) {
+          if (value > 0xffffffff) throw new Error("Protobuf length/tag overflow");
+          return value;
+        }
+        scale *= 128;
+      }
+      throw new Error("Invalid protobuf varint");
+    }
+    while (offset < bytes.length) {
+      const start = offset,
+        tag = read(),
+        no = Math.floor(tag / 8),
+        wire = tag % 8;
+      if (!no) throw new Error("Invalid protobuf field");
+      let payloadStart = offset;
+      if (wire === 2) {
+        const length = read();
+        payloadStart = offset;
+        offset += length;
+      } else if (wire === 1) offset += 8;
+      else if (wire === 5) offset += 4;
+      else if (wire === 0) {
+        let count = 0,
+          byte;
+        do {
+          if (offset >= bytes.length || count++ === 10) throw new Error("Invalid protobuf integer");
+          byte = bytes[offset++];
+          if (count === 10 && byte > 1) throw new Error("Protobuf integer overflow");
+        } while (byte & 128);
+      } else throw new Error("Unsupported protobuf wire type " + wire);
+      if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      fields.push({
+        no,
+        wire,
+        data: bytes.subarray(payloadStart, offset),
+        raw: bytes.subarray(start, offset),
+      });
+    }
+    return fields;
+  }
+
+  function readInteger(bytes) {
+    let value = 0,
+      scale = 1;
+    for (const byte of bytes) {
+      value += (byte & 127) * scale;
+      scale *= 128;
+    }
+    return value;
+  }
+
+  function readOptions(defaults = {}) {
+    return {
+      ...defaults,
+      ...parseArguments()
+    };
+  }
+  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
+  function parseArguments() {
+    if (typeof $argument === "string") {
+      if (!$argument || $argument.includes("{{{")) return {};
+      try {
+        return coerceValues(JSON.parse($argument));
+      } catch {
+        return {};
+      }
+    }
+    if ($argument && typeof $argument === "object") return coerceValues({
+      ...$argument
+    });
+    return {};
+  }
+  // Loon passes every value as a string; "false" must not stay truthy.
+  function coerceValues(values) {
+    const result = {};
+    for (const [key, value] of Object.entries(values)) {
+      if (typeof value !== "string") {
+        result[key] = value;
+        continue;
+      }
+      const text = value.trim().toLowerCase();
+      if (text === "true") result[key] = true;
+      else if (text === "false") result[key] = false;
+      else if (text !== "" && !Number.isNaN(Number(text))) result[key] = Number(text);
+      else result[key] = value;
+    }
+    return result;
+  }
+
+  function numberValue(bytes) {
+    const value = readInteger(bytes);
+    if (!Number.isSafeInteger(value)) throw new Error("Unsafe decoded integer");
+    return value;
+  }
+
+  function decodeBase64(value) {
+    const normalized = value.replace(/[-_\s=]/g, (character) => (character === "-" ? "+" : character === "_" ? "/" : ""));
+    // Validate the final character even when its six bits are ignored.
+    const partial = normalized.length % 4 === 1;
+    const bytes = Uint8Array.fromBase64(partial ? normalized + "A" : normalized);
+    return partial ? bytes.subarray(0, -1) : bytes;
+  }
+
+  const QUALITY_LIMIT = 64 * 1024;
+
+  function validQuality(value) {
+    const record = value;
+    return !!(
+      record &&
+      typeof record === "object" &&
+      !Array.isArray(record) &&
+      Number.isInteger(record.height) &&
+      record.height > 0 &&
+      record.height <= 0x7fffffff &&
+      Array.isArray(record.itags) &&
+      record.itags.length > 0 &&
+      record.itags.length <= 256 &&
+      record.itags.every((itag) => Number.isInteger(itag) && itag > 0 && itag <= 0xffffffff) &&
+      new Set(record.itags).size === record.itags.length &&
+      (record.premiumItags === undefined ||
+        (Array.isArray(record.premiumItags) &&
+          record.premiumItags.length <= record.itags.length &&
+          new Set(record.premiumItags).size === record.premiumItags.length &&
+          record.premiumItags.every((itag) => record.itags.includes(itag))))
+    );
+  }
+
+  function sameQuality(a, b) {
+    return (
+      a !== undefined &&
+      a.height === b.height &&
+      a.itags.length === b.itags.length &&
+      b.itags.every((itag) => a.itags.includes(itag)) &&
+      (a.premiumItags?.length ?? 0) === (b.premiumItags?.length ?? 0) &&
+      (b.premiumItags ?? []).every((itag) => a.premiumItags?.includes(itag))
+    );
+  }
+
+  function cacheQuality(players) {
+    if (!players.length) return;
+    const streams = players
+      .map((player) => unknownFields(player).find((field) => field.no === 4 && field.wire === 2)?.data)
+      .filter(Boolean);
+    if (!streams.length) return;
+    let stored;
+    try {
+      stored = readConfig(QUALITY_KEY, QUALITY_LIMIT);
+    } catch (error) {
+      console.log("YouTube quality read: " + error);
+      return;
+    }
+    const cache = Object.create(null);
+    let changed = false;
+    const keys = Object.keys(stored);
+    if (keys.length > 16) changed = true;
+    for (const id of keys.slice(-16)) {
+      const record = stored[id];
+      if (id.length > 256 || !validQuality(record)) {
+        changed = true;
+        continue;
+      }
+      cache[id] = {
+        height: record.height,
+        itags: record.itags
+      };
+      if (record.premiumItags?.length) cache[id].premiumItags = record.premiumItags;
+      if (Object.keys(record).length !== Object.keys(cache[id]).length) changed = true;
+    }
+    for (const stream of streams) {
+      try {
+        const fields = wireFields(stream);
+        const url = fields.find((field) => field.no === 15 && field.wire === 2);
+        const match = url && /[?&]id=([^&]+)/.exec(utf8.decode(url.data));
+        if (!match) continue;
+        const id = decodeURIComponent(match[1]),
+          quality = {
+            height: 0,
+            itags: []
+          };
+        if (id.length > 256) continue;
+        const itags = new Set();
+        let overflow = false;
+        for (const field of fields) {
+          if (field.no !== 3 || field.wire !== 2) continue;
+          const format = wireFields(field.data);
+          const mime = format.find((field) => field.no === 5 && field.wire === 2);
+          if (!mime || !utf8.decode(mime.data).startsWith("video/")) continue;
+          const value = (no) => {
+            const field = format.find((field) => field.no === no && field.wire === 0);
+            return field ? numberValue(field.data) : 0;
+          };
+          const height = Math.min(value(7), value(8)),
+            itag = value(1);
+          if (!itag || !height || height > 0x7fffffff || height < quality.height) continue;
+          if (height > quality.height) {
+            quality.height = height;
+            quality.itags = [];
+            delete quality.premiumItags;
+            itags.clear();
+            overflow = false;
+          }
+          if (overflow || itags.has(itag)) continue;
+          if (itags.size === 256) {
+            overflow = true;
+            continue;
+          }
+          itags.add(itag);
+          quality.itags.push(itag);
+          const label = format.find((field) => field.no === 26 && field.wire === 2);
+          if (label && /\bPremium\b/i.test(utf8.decode(label.data)))(quality.premiumItags ??= []).push(itag);
+        }
+        if (overflow || !validQuality(quality) || sameQuality(cache[id], quality)) continue;
+        delete cache[id];
+        cache[id] = quality;
+        changed = true;
+      } catch (error) {
+        console.log("YouTube quality metadata: " + error);
+      }
+    }
+    if (changed) {
+      const keys = Object.keys(cache);
+      for (const key of keys.slice(0, Math.max(0, keys.length - 16))) delete cache[key];
+      try {
+        let serialized = JSON.stringify(cache);
+        while (textEncoder.encode(serialized).length > QUALITY_LIMIT) {
+          delete cache[Object.keys(cache)[0]];
+          serialized = JSON.stringify(cache);
+        }
+        if (!$persistentStore.write(serialized, QUALITY_KEY)) console.log("YouTube quality write failed");
+      } catch (error) {
+        console.log("YouTube quality cache: " + error);
+      }
+    }
+  }
+
+  const AI_PANEL = textEncoder.encode("PAyouchat");
+  const AI_SUMMARY = textEncoder.encode("ai_summary_");
+
+  function aiPathMatches(bytes, path, target = AI_PANEL, prefix = false) {
+    if (!path.length) return prefix ? sameBytes(bytes.subarray(0, target.length), target) : sameBytes(bytes, target);
+    return wireFields(bytes).some(
+      (field) => field.no === path[0] && field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
+    );
+  }
+  const AI_CARD = [8, 2, 169495254, 138681778, 1];
+
+  function dropAiFields(bytes, no, path, target = AI_PANEL, prefix = false) {
+    return rewriteFields(bytes, no, (data) => (aiPathMatches(data, path, target, prefix) ? undefined : data));
+  }
+
+  function removeAiActionBar(bytes) {
+    return rewriteFields(bytes, 1, (button) =>
+      aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
+      undefined :
+      rewriteBinaryPath(button, [10, 37098], (menu) =>
+        dropAiFields(menu, 3, [489973921, 997, 3, 3, 169495254, 138681778, 1]),
+      ),
+    );
+  }
+
+  function removeAiQuickActions(bytes) {
+    return rewriteFields(bytes, 10, (button) => {
+      if (aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1])) return;
+      const primary = rewriteBinaryPath(button, [15, 37098], (menu) =>
+        dropAiFields(menu, 3, [461054335, 4, 169495254, 138681778, 1]),
+      );
+      return rewriteBinaryPath(primary, [6], (menu) => dropAiFields(menu, 3, [4, 16, 461054335, 4, 169495254, 138681778, 1]));
+    });
+  }
+
+  function carouselParts(bytes) {
+    const fields = wireFields(bytes);
+    const part = (no) => fields.filter((field) => field.no === no && field.wire === 2);
+    return {
+      fields,
+      headers: part(1),
+      cards: part(2)
+    };
+  }
+
+  function removeAiCarousel(bytes) {
+    return rewriteBinaryPath(bytes, [1], (carousel) => {
+      const {
+        fields,
+        headers,
+        cards
+      } = carouselParts(carousel);
+      // Keep header/card indices aligned (Comments vs Ask).
+      if (headers.length !== cards.length) return carousel;
+      const removed = new Set();
+      cards.forEach((card, index) => {
+        if (aiPathMatches(card.data, AI_CARD)) {
+          removed.add(card);
+          removed.add(headers[index]);
+        }
+      });
+      return removed.size ? concatBytes(fields.filter((field) => !removed.has(field)).map((field) => field.raw)) : carousel;
+    });
+  }
+
+  function isAiOnlyCarousel(object) {
+    try {
+      return unknownFields(object).some((field) => {
+        if (field.no !== 408379376 || field.wire !== 2) return false;
+        const bodies = wireFields(field.data).filter((field) => field.no === 1 && field.wire === 2);
+        if (bodies.length !== 1) return false;
+        const {
+          headers,
+          cards
+        } = carouselParts(bodies[0].data);
+        return cards.length > 0 && cards.length === headers.length && cards.every((card) => aiPathMatches(card.data, AI_CARD));
+      });
+    } catch {
+      return false;
+    }
+  }
+
+  function removeAiElement(bytes) {
+    return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
+      let result = rewriteFields(content, 386137609, removeAiQuickActions);
+      result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteFields(data, 2185, removeAiActionBar));
+      result = rewriteBinaryPath(result, [389155117, 17], removeAiActionBar);
+      return rewriteFields(result, 408379376, removeAiCarousel);
+    });
+  }
+
+  function removeAiSummary(bytes) {
+    const result = dropAiFields(bytes, 45, [], AI_SUMMARY, true);
+    // Remove summary updates; keep inline playback commands.
+    return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
+      dropAiFields(playback, 31, [1, 204158123, 194114827, 1], AI_SUMMARY, true),
+    );
+  }
+
+  function removeAi(object) {
+    let changed = false;
+    try {
+      const next = object;
+      if (next.engagementPanels?.length) {
+        const keep = next.engagementPanels.filter((panel) => {
+          const renderer = panel.renderer;
+          return (
+            !renderer ||
+            !unknownFields(renderer).some((field) => field.no === 1 && field.wire === 2 && sameBytes(field.data, AI_PANEL))
+          );
+        });
+        changed = setField(next, "engagementPanels", keep) || changed;
+        for (const panel of keep) {
+          if (!panel.renderer) continue;
+          changed =
+            rewriteUnknownField(panel.renderer, 10, (footer) =>
+              aiPathMatches(
+                footer,
+                [
+                  260791572, 1, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 2553, 997, 3, 3, 170382688, 1, 169495254,
+                  138681778, 1,
+                ],
+              ) ?
+              undefined :
+              footer,
+            ) || changed;
+        }
+      }
+      if (next.playerOverlays?.renderer)
+        changed = rewriteUnknownField(next.playerOverlays.renderer, 37, removeAiElement) || changed;
+      changed =
+        rewriteUnknownField(object, 216561405, (metadata) => rewriteBinaryPath(metadata, [1], removeAiElement)) || changed;
+      changed = rewriteUnknownField(object, 386137609, removeAiQuickActions) || changed;
+      changed = rewriteUnknownField(object, 408379376, removeAiCarousel) || changed;
+      const content = object;
+      if (content.element?.data) changed = rewriteUnknownField(content.element.data, 2185, removeAiActionBar) || changed;
+      if (content.videoLockup) changed = rewriteUnknownField(content.videoLockup, 18, removeAiSummary) || changed;
+      if (object.videoContent?.videoLockup)
+        changed =
+        rewriteUnknownField(object, 6, (bindings) =>
+          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)),
+        ) || changed;
+    } catch (error) {
+      console.log("YouTube AI controls: " + error);
+    }
+    return changed;
+  }
+
+  function bytesField(bytes, number, unique = false) {
+    let first;
+    for (const field of wireFields(bytes)) {
+      if (field.no !== number || field.wire !== 2) continue;
+      if (!unique) return field.data;
+      if (first) return;
+      first = field.data;
+    }
+    return first;
+  }
+  // Follow unique length-delimited fields; undefined if any hop is absent or repeated.
+  function binaryAt(bytes, path) {
+    let current = bytes;
+    for (const no of path) {
+      current = bytesField(current, no, true);
+      if (!current) return;
+    }
+    return current;
+  }
+
+  // Action schema: YouTube iOS 21.41.5 captures.
+  function nativeField(no, value) {
+    return encodeField([no, "", typeof value === "number" ? "uint" : typeof value === "string" ? "string" : "bytes"], value);
+  }
+
+  function nativePath(path, value) {
+    for (let i = path.length - 1; i >= 0; i--) value = nativeField(path[i], value);
+    return value;
+  }
+  const ON_THE_GO_ID = "on-the-go";
+  const ON_THE_GO_MENU_ID = "/youtube/app/player_overflow_menu/menu_item_on_the_go";
+  const MENU_MODEL_PATH = [153515154, 172660663, 1, 168777401, 5, 407694004];
+  const MENU_CONTEXT_PATH = [153515154, 172660663, 1, 168777401];
+
+  function panelIdentifier(panel) {
+    if (!panel.renderer) return;
+    const fields = unknownFields(panel.renderer);
+    const structured = fields.find((f) => f.no === 18 && f.wire === 2);
+    const id = (structured && binaryAt(structured.data, [3])) ?? fields.find((f) => f.no === 1 && f.wire === 2)?.data;
+    return id && utf8.decode(id);
+  }
+
+  function onTheGoAction() {
+    // Log, dismiss, set trigger, open panel. Template observes trigger.
+    const state = "/youtube/app/on_the_go_menu_trigger_state";
+    return nativeField(
+      170382688,
+      concatBytes([
+        nativePath([1, 241780379, 1], 1),
+        nativePath([1, 169495254, 423731020], new Uint8Array()),
+        nativePath(
+          [1, 169495254, 204158123, 170382688],
+          concatBytes([
+            nativePath(
+              [1, 170382720],
+              concatBytes([nativeField(1, state), nativeField(2, concatBytes([nativeField(1, state), nativeField(2, 1)]))]),
+            ),
+            nativePath([1, 169495254, 138681778, 10], concatBytes([nativeField(1, 1), nativeField(3, ON_THE_GO_ID)])),
+          ]),
+        ),
+      ]),
+    );
+  }
+
+  function onTheGoButton(icon, label, command, id) {
+    return nativeField(
+      461054335,
+      concatBytes([
+        nativeField(2, icon),
+        nativeField(4, command),
+        nativeField(5, label),
+        ...(id ? [nativeField(17, "id.player_controls." + id + ".button")] : [nativeField(28, 1), nativeField(29, 1)]),
+      ]),
+    );
+  }
+
+  function makeOnTheGoPanel(message, sourceItem, template, speedCommand) {
+    const nextResult = message.content?.nextResult;
+    if (!nextResult) return;
+    const raw = unknownFields(nextResult).find((f) => f.no === 4 && f.wire === 2);
+    const metadata = raw && binaryAt(raw.data, [61479009]);
+    const endpoint = unknownFields(message).find((f) => f.no === 9 && f.wire === 2);
+    const video = endpoint && binaryAt(endpoint.data, [48687757, 1]);
+    const metadataVideo = metadata && binaryAt(metadata, [17]);
+    const title = metadata && binaryAt(metadata, [1, 1, 1]);
+    const author = metadata && binaryAt(metadata, [10, 1, 1]);
+    const thumbnails = metadata && bytesField(metadata, 2, true);
+    if (
+      !video ||
+      !metadataVideo ||
+      !sameBytes(video, metadataVideo) ||
+      !/^[\w-]{11}$/.test(utf8.decode(video)) ||
+      !title ||
+      !thumbnails
+    )
+      return;
+    const context = binaryAt(sourceItem, MENU_CONTEXT_PATH);
+    const theme = context && binaryAt(context, [6, 386334485, 1, 1, 1]);
+    const capabilities = context && binaryAt(context, [6, 386334486, 1, 1]);
+    if (!theme || !capabilities) return;
+    const transport = [
+      [1, 6, 176991, "youtube_fill_experimental/skip_previous_24pt", "Previous video", "previous"],
+      [2, 4, 176993, "youtube_outline_experimental/skip10_back_24pt", "Rewind", "seek.backward"],
+      [3, 3, 176994, "youtube_outline_experimental/skip10_forward_24pt", "Fast forward", "seek.forward"],
+      [4, 5, 176988, "youtube_fill_experimental/skip_next_24pt", "Next video", "next"],
+    ];
+    const panelTarget = concatBytes([nativeField(1, 1), nativeField(3, ON_THE_GO_ID)]);
+    const thumbnailModel = concatBytes(
+      wireFields(thumbnails).map((field) => {
+        if (field.no !== 1 || field.wire !== 2) return field.raw;
+        return nativeField(
+          1,
+          concatBytes(
+            wireFields(field.data).map((part) =>
+              part.wire === 0 && (part.no === 2 || part.no === 3) ? nativeField(part.no + 2, numberValue(part.data)) : part.raw,
+            ),
+          ),
+        );
+      }),
+    );
+    const models = [
+      nativePath([1, 1], title),
+      ...(author ? [nativeField(2, author)] : []),
+      nativePath(
+        [3, 2329],
+        concatBytes([
+          ...transport.map(([no, action, ve, icon, label, id]) =>
+            nativeField(
+              no,
+              onTheGoButton(
+                icon,
+                label,
+                nativePath([169495254, 327511066], concatBytes([nativeField(1, action), nativeField(2, ve)])),
+                id,
+              ),
+            ),
+          ),
+          nativeField(5, "Play"),
+          nativeField(6, "Pause"),
+          nativeField(7, "Replay"),
+        ]),
+      ),
+      nativeField(5, thumbnailModel),
+      nativeField(
+        6,
+        onTheGoButton(
+          "youtube_outline_experimental/headset_24pt",
+          "Switch to audio mode",
+          nativePath([169495254, 300135747, 2], panelTarget),
+        ),
+      ),
+      nativeField(
+        12,
+        onTheGoButton(
+          "youtube_outline_experimental/video_24pt",
+          "Switch to video mode",
+          nativePath([169495254, 300413109, 2], panelTarget),
+        ),
+      ),
+    ];
+    if (speedCommand)
+      models.push(
+        nativeField(9, onTheGoButton("youtube_outline_experimental/speedometer_24pt", "Playback speed", speedCommand)),
+      );
+    const chapters = message.engagementPanels
+      .map(panelIdentifier)
+      .find(
+        (id) =>
+        id === "engagement-panel-macro-markers-auto-chapters" || id === "engagement-panel-macro-markers-description-chapters",
+      );
+    if (chapters)
+      models.push(
+        nativeField(
+          8,
+          onTheGoButton(
+            "youtube_outline_experimental/view_list_24pt",
+            "Chapters",
+            nativePath(
+              [169495254, 138681778],
+              concatBytes([
+                nativeField(3, ON_THE_GO_ID),
+                nativeField(10, concatBytes([nativeField(1, 1), nativeField(3, chapters)])),
+              ]),
+            ),
+          ),
+        ),
+      );
+    const subscriptions = [
+      nativeField(
+        1,
+        concatBytes([nativeField(1, "/youtube/app/engagement_panel"), nativeField(2, 470855422), nativeField(3, 470855422)]),
+      ),
+      nativeField(
+        1,
+        concatBytes([nativeField(1, "/youtube/app/player_overlay"), nativeField(2, 470855423), nativeField(3, 470855423)]),
+      ),
+      ...[
+        ["menu_trigger", 14],
+        ["audio_only", 18],
+      ].map(([name, no]) =>
+        nativeField(
+          1,
+          concatBytes([
+            nativeField(1, "/youtube/app/on_the_go_" + name + "_state"),
+            nativeField(3, 1),
+            nativeField(3, 2325),
+            nativeField(3, Number(no)),
+          ]),
+        ),
+      ),
+      nativeField(2, 413471385),
+    ];
+    const bindings = concatBytes([
+      nativeField(188490103, concatBytes(subscriptions)),
+      nativeField(212323971, concatBytes([nativeField(1, 413471385), nativeField(2, 5)])),
+      nativeField(
+        386334485,
+        concatBytes([nativeField(1, concatBytes([nativePath([1, 1], theme), nativeField(2, 4)])), nativeField(2, 413471385)]),
+      ),
+      nativeField(
+        386334486,
+        concatBytes([
+          nativeField(1, concatBytes([nativeField(1, capabilities), nativeField(2, 6)])),
+          nativeField(2, 413471385),
+        ]),
+      ),
+    ]);
+    return codec("EngagementPanel").fromBinary(
+      nativeField(
+        138681066,
+        concatBytes([
+          nativePath([2, 138681548, 1, 1, 1], "On-the-go"),
+          nativePath(
+            [3, 49399797, 1, 50195462, 1, 153515154, 172660663],
+            concatBytes([
+              nativePath(
+                [1, 168777401],
+                concatBytes([
+                  nativePath([3, 172035250, 1], template),
+                  nativePath([5, 413471385, 1, 2325], concatBytes(models)),
+                  nativeField(6, bindings),
+                ]),
+              ),
+              nativePath([2, 183314536, 1], template),
+            ]),
+          ),
+          nativeField(5, 282218),
+          nativeField(6, 1),
+          nativeField(15, 1),
+          nativeField(17, 3),
+          nativeField(18, panelTarget),
+          nativeField(20, 1),
+          nativeField(21, 2),
+          nativeField(21, 1),
+          nativeField(36, 2),
+        ]),
+      ),
+    );
+  }
+
+  function enableOnTheGo(message) {
+    const overlay = message.playerOverlays?.renderer;
+    if (!overlay?.overflowMenu || !Array.isArray(message.engagementPanels)) return false;
+    let panel = message.engagementPanels.find((p) => panelIdentifier(p) === ON_THE_GO_ID);
+    const menu = binaryAt(overlay.overflowMenu, [66439850]);
+    if (!menu) return false;
+    const fields = wireFields(menu);
+    let source, speed;
+    let replacement;
+    let insertion = fields.length;
+    for (const [index, item] of fields.entries()) {
+      if (item.no !== 1 || item.wire !== 2) continue;
+      const model = binaryAt(item.data, MENU_MODEL_PATH);
+      const state = model && bytesField(model, 10, true);
+      if (!model || !state) continue;
+      const id = utf8.decode(state);
+      if (id === ON_THE_GO_MENU_ID) {
+        // Native entries can advertise the feature but open a Premium offer.
+        if (!containsMarker(model, PREMIUM_UPSELL)) return false;
+        replacement = index;
+        source = item.data;
+      }
+      if (id.endsWith("/menu_item_additional_settings")) insertion = index;
+      source ??= item.data;
+      if (id.endsWith("/menu_item_playback_speed")) {
+        const commands = binaryAt(model, [4, 4, 170382688]);
+        if (commands)
+          for (const command of wireFields(commands))
+            if (command.no === 1 && binaryAt(command.data, [169495254, 443434441])) speed = command.data;
+      }
+    }
+    if (!source || (panel && replacement === undefined)) return false;
+    const resources = panel ? undefined : prepareOnTheGoResources(message);
+    if (!panel) {
+      if (!resources) return false;
+      panel = makeOnTheGoPanel(message, source, resources.template, speed);
+      if (!panel) return false;
+    }
+    let entry = rewriteBinaryPath(source, MENU_MODEL_PATH, (model) =>
+      concatBytes([
+        ...wireFields(model)
+        .filter((f) => [1, 2, 13, 17].includes(f.no))
+        .map((f) => f.raw),
+        nativeField(
+          4,
+          concatBytes([
+            nativeField(2, "youtube_outline_experimental/headset_24pt"),
+            nativeField(3, "On-the-go"),
+            nativeField(4, onTheGoAction()),
+          ]),
+        ),
+        nativeField(10, ON_THE_GO_MENU_ID),
+        nativeField(12, 1),
+      ]),
+    );
+    entry = rewriteBinaryPath(entry, [...MENU_CONTEXT_PATH, 6, 188490103, 1, 1], () => textEncoder.encode(ON_THE_GO_MENU_ID));
+    entry = rewriteBinaryPath(entry, [153515154, 3, 396644439, 1], () => textEncoder.encode("menu_item_on_the_go"));
+    const chunks = fields.map((field) => field.raw);
+    chunks.splice(replacement ?? insertion, replacement === undefined ? 0 : 1, nativeField(1, entry));
+    const output = rewriteBinaryPath(overlay.overflowMenu, [66439850], () => concatBytes(chunks));
+    if (resources) {
+      setField(message, "frameworkUpdates", resources.framework);
+      setField(message, "engagementPanels", [...message.engagementPanels, panel]);
+    }
+    return setField(overlay, "overflowMenu", output);
+  }
+
+  // Bundle two missing layouts; resolve shared components from the response.
+  function onTheGoResourceId(update) {
+    const resource = binaryAt(update, [196886555]) ?? binaryAt(update, [426171394]);
+    const id = resource && bytesField(resource, 1, true);
+    return id && utf8.decode(id);
+  }
+
+  function bindTemplateReferences(bytes, replacements, depth = 0) {
+    for (const [before, after] of replacements)
+      if (sameBytes(bytes, before)) return after;
+    if (depth === 96) return bytes;
+    let fields;
+    try {
+      fields = wireFields(bytes);
+    } catch {
+      return bytes; // Literal text and opaque data are not nested messages.
+    }
+    let changed = false;
+    const chunks = fields.map((field) => {
+      if (field.wire !== 2) return field.raw;
+      const data = bindTemplateReferences(field.data, replacements, depth + 1);
+      if (data === field.data) return field.raw;
+      changed = true;
+      return nativeField(field.no, data);
+    });
+    return changed ? concatBytes(chunks) : bytes;
+  }
+
+  function prepareOnTheGoResources(message) {
+    if (unknownFields(message).some((field) => field.no === 777)) return;
+    const framework = message.frameworkUpdates;
+    const updates = framework && binaryAt(framework, [2]);
+    if (!updates) return;
+    const available = new Set(),
+      defined = new Set();
+    for (const field of wireFields(updates)) {
+      if (field.no !== 1 || field.wire !== 2) continue;
+      const id = onTheGoResourceId(field.data);
+      if (id) {
+        available.add(id);
+        defined.add(id);
+      }
+      const report = binaryAt(field.data, [328964737]);
+      if (!report) continue;
+      for (const item of wireFields(report)) {
+        if (item.no !== 1 || item.wire !== 2) continue;
+        const name = binaryAt(item.data, [1]);
+        const status = wireFields(item.data).find((f) => f.no === 2 && f.wire === 0);
+        // 1 = client has it; 2 = attached to response.
+        if (name && status && [1, 2].includes(numberValue(status.data))) available.add(utf8.decode(name));
+      }
+    }
+    const bundled = wireFields(decodeBase64(ON_THE_GO_RESOURCES_BASE64));
+    const bundledIds = new Set(bundled.map((field) => onTheGoResourceId(field.data)));
+    const missing = [];
+    let template = ON_THE_GO_BUNDLE_TEMPLATE;
+    for (const entry of bundled) {
+      let resource = binaryAt(entry.data, [196886555]);
+      let id = onTheGoResourceId(entry.data);
+      const replacements = [];
+      for (const dep of wireFields(resource).filter((f) => f.no === 5 && f.wire === 2)) {
+        const name = utf8.decode(dep.data);
+        if (bundledIds.has(name) || available.has(name)) continue;
+        // Match public component names; fragment IDs are version-specific.
+        const prefix = name.slice(0, name.indexOf("|") + 1);
+        const matches = prefix ? [...available].filter((value) => value.startsWith(prefix)) : [];
+        if (matches.length !== 1) return;
+        replacements.push([dep.data, textEncoder.encode(matches[0])]);
+      }
+      if (replacements.length) {
+        resource = bindTemplateReferences(resource, replacements);
+        if (replacements.some(([before]) => containsMarker(resource, before))) return;
+        const bound = binaryAt(resource, [2]);
+        // Hash each rebound layout for its cache ID.
+        let hash = 2166136261;
+        for (const byte of bound) hash = Math.imul(hash ^ byte, 16777619);
+        id = id.split("|")[0] + "|" + (hash >>> 0).toString(16);
+        resource = concatBytes(
+          wireFields(resource).flatMap((field) => {
+            if (field.no === 4) return [];
+            if (field.no === 1 && field.wire === 2) return [nativeField(1, id)];
+            return [field.raw];
+          }),
+        );
+        if (onTheGoResourceId(entry.data) === template) template = id;
+      }
+      if (!defined.has(id)) missing.push(nativePath([1, 196886555], resource));
+    }
+    return {
+      template,
+      framework: missing.length ? rewriteBinaryPath(framework, [2], () => concatBytes([updates, ...missing])) : framework,
+    };
+  }
+
+  const AD_LAYOUT =
+    /^(?:inline_injection_entrypoint_layout|video_display_button_group_layout|full_width_portrait_image_layout|full_width_square_image_layout|video_display_full_buttoned_layout)\.eml(?:-js)?(?:-fe)?$/;
+  // Match shopping components, not titles or URLs.
+  const SHOPPING_LAYOUT = /^(?:shopping_|products?_in_video_)[a-z0-9_]+\.eml(?:-js)?(?:-fe)?$/;
+  const AD_TRACKING = textEncoder.encode("/pagead/");
+  const GAME_CARD = textEncoder.encode("mini_game_card.eml");
+  const STORE_CARD = textEncoder.encode("shopping_item_card_list.eml");
+  const STORE_TAB = textEncoder.encode("store");
+  const LIVE_BADGE = textEncoder.encode("youtube_outline_experimental/live_24pt");
+  const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
+  const PREMIUM_UPSELL = textEncoder.encode("PApremium_upsell");
+  const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
+
+  function isAdLayout(eml, blockStore) {
+    const layout = eml?.split("|")[0];
+    return !!layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)));
+  }
+
+  function containsMarker(bytes, marker = AD_TRACKING) {
+    if (!marker.length) return true;
+    const end = bytes.length - marker.length;
+    let probes = 0,
+      windowStart = 0;
+    for (let i = bytes.indexOf(marker[0]); i >= 0 && i <= end; i = bytes.indexOf(marker[0], i + 1)) {
+      let matched = true;
+      for (let j = 1; j < marker.length; j++)
+        if (bytes[i + j] !== marker[j]) {
+          matched = false;
+          break;
+        }
+      if (matched) return true;
+      if (++probes === 8) {
+        // Sparse candidates: native search. Dense prefixes: direct scan.
+        if (i - windowStart < 256) return scanMarkerTail(bytes, marker, i + 1);
+        windowStart = i;
+        probes = 0;
+      }
+    }
+    return false;
+  }
+
+  function scanMarkerTail(bytes, marker, start) {
+    outer: for (let i = start; i <= bytes.length - marker.length; i++) {
+      for (let j = 0; j < marker.length; j++)
+        if (bytes[i + j] !== marker[j]) continue outer;
+      return true;
+    }
+    return false;
+  }
+
+  function hasVerticalLiveTarget(lockup) {
+    let bytes = unknownFields(lockup).find((field) => field.no === 18 && field.wire === 2)?.data;
+    // Use primary tap target; avatars may link to another live stream.
+    try {
+      for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
+        if (!bytes) return false;
+        bytes = bytesField(bytes, no);
+      }
+      return !!bytes && sameBytes(bytes, IMMERSIVE_LIVE);
+    } catch {
+      return false;
+    }
+  }
+
+  function isStoreTab(item) {
+    const params = item.tabRenderer?.endpoint?.browse?.params;
+    if (!params) return false;
+    try {
+      const target = wireFields(decodeBase64(decodeURIComponent(params))).find((field) => field.no === 2 && field.wire === 2);
+      return !!target && sameBytes(target.data, STORE_TAB);
+    } catch {
+      return false;
+    }
+  }
+
+  function isPremiumBanner(bytes) {
+    // Match banner CTA browse ID across locales.
+    const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
+
+    function matches(bytes, depth) {
+      if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
+      const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
+      // Executor has multiple commands; other hops are singletons.
+      return (depth === 5 || fields.length === 1) && fields.some((field) => matches(field.data, depth + 1));
+    }
+    try {
+      return matches(bytes, 0);
+    } catch {
+      return false;
+    }
+  }
+
+  function isBlockedObject(object, blockGames, blockVerticalLive, blockStore) {
+    if (
+      isAdLayout(object.layoutRender?.eml, blockStore) ||
+      (blockStore && object.shoppingShelf) ||
+      object.sponsoredVideo ||
+      object.sponsoredDisplay ||
+      (blockVerticalLive && object.videoLockup && hasVerticalLiveTarget(object.videoLockup))
+    )
+      return true;
+    return unknownFields(object).some(
+      (field) =>
+      field.wire === 2 &&
+      (containsMarker(field.data) ||
+        (field.no === 325515470 && isPremiumBanner(field.data)) ||
+        (blockStore && field.no === 400157044) ||
+        field.no === 455507059 ||
+        (blockVerticalLive && field.no === 519005951 && containsMarker(field.data, LIVE_BADGE)) ||
+        (field.no === 312131490 &&
+          ((blockGames && containsMarker(field.data, GAME_CARD)) || (blockStore && containsMarker(field.data, STORE_CARD))))),
+    );
+  }
+
+  function transformContent(
+    message, {
+      blockGames = true,
+      blockVerticalLive = false,
+      jumpAhead = true,
+      blockStore = true,
+      blockAi = true,
+      onTheGo = true
+    } = {},
+  ) {
+    let changed = transformMenus(message);
+    if (onTheGo)
+      try {
+        changed = enableOnTheGo(message) || changed;
+      } catch (error) {
+        console.log("YouTube On-the-go: " + error);
+      }
+    const BLOCKED = 1,
+      EMPTY = 2;
+    const filtered = new Set(["richItemContents", "overlays"]);
+    const pruned = new Set(["richItemContents", "contents", "sectionListSupportedRenderers", "overlayCollections"]);
+    const wrappers = new Set([
+      "videoWithContextRenderer",
+      "videoRendererContent",
+      "itemSectionRenderer",
+      "shelfRenderer",
+      "richSectionContent",
+      "reelShelfRenderer",
+      "renderer",
+      "content",
+      "item",
+    ]);
+
+    function visit(object, classify = false) {
+      if (!object || typeof object !== "object" || ArrayBuffer.isView(object)) return 0;
+      if (Array.isArray(object)) {
+        let flags = 0;
+        for (const child of object) flags |= visit(child, classify) & BLOCKED;
+        return flags;
+      }
+      // Classify before edits.
+      let blocked =
+        classify &&
+        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
+      let empty = isAdLayout(object.renderInfo?.layoutRender?.eml, blockStore);
+      if (classify && (blocked || empty)) return BLOCKED;
+      if (blockAi) changed = removeAi(object) || changed;
+      const state = object[wireState];
+      for (const name of Object.keys(object)) {
+        if (!classify && state?.deferred) {
+          const spec = schema[state.type].find(([, key]) => key === name);
+          if (
+            spec &&
+            !contentTypes.has(spec[2]) &&
+            !filtered.has(name) &&
+            !pruned.has(name) &&
+            name !== "promotedContents" &&
+            !(blockStore && (name === "tabs" || name === "attachments"))
+          )
+            continue;
+        }
+        const child = object[name];
+        if (!child || typeof child !== "object" || ArrayBuffer.isView(child)) continue;
+        if (!Array.isArray(child)) {
+          const flags = visit(child, classify);
+          if (classify && flags & BLOCKED) return BLOCKED;
+          blocked = !!(flags & BLOCKED) || blocked;
+          if (flags & EMPTY && wrappers.has(name)) empty = true;
+          continue;
+        }
+        let keep;
+        const filterItems = filtered.has(name),
+          pruneItems = pruned.has(name);
+        const filterTabs = blockStore && name === "tabs",
+          filterAttachments = blockStore && name === "attachments";
+        const filterPromoted = name === "promotedContents";
+        for (let index = 0; index < child.length; index++) {
+          const item = child[index];
+          const direct =
+            (filterTabs && isStoreTab(item)) ||
+            (filterAttachments && item.products?.length) ||
+            (filterPromoted && containsMarker(item));
+          const flags = direct && !classify ? 0 : visit(item, classify || filterItems);
+          if (classify && flags & BLOCKED) return BLOCKED;
+          // Propagate blocked state before deleting children.
+          blocked = !!(flags & BLOCKED) || blocked;
+          const remove = direct || (filterItems && flags & BLOCKED) || (pruneItems && flags & EMPTY);
+          if (remove) keep ??= child.slice(0, index);
+          else if (keep) keep.push(item);
+        }
+        if (keep) {
+          setField(object, name, keep);
+          changed = true;
+          if (!keep.length && (filterItems || pruneItems)) empty = true;
+        }
+        if (blockStore && name === "attachments" && !(keep ?? child).length && object.attachmentStateKey !== undefined)
+          changed = removeField(object, "attachmentStateKey") || changed;
+      }
+      if (jumpAhead && object.smartSkipButton) changed = unlockJumpAhead(object.smartSkipButton) || changed;
+      return (blocked ? BLOCKED : 0) | (empty ? EMPTY : 0);
+    }
+    visit(message);
+    return changed;
+  }
+
+  function unlockJumpAhead(button) {
+    let changed = false;
+    const controller = button.controller;
+    // Field 7: true = promo, false = timely_action. Preserve native seek behavior.
+    if (controller?.promotionMode === true) {
+      setField(controller, "promotionMode", false);
+      changed = true;
+    }
+    // 0x7fffffff = unlimited; apply to button and action counters.
+    if (button.actions?.items?.length)
+      for (const target of [button, ...button.actions.items]) {
+        if (target.displayLimit === 0x7fffffff) continue;
+        setField(target, "displayLimit", 0x7fffffff);
+        changed = true;
+      }
+    return changed;
+  }
+
+  function transformMenus(message) {
+    const overlay = message.playerOverlays?.renderer;
+    if (!overlay?.overflowMenu) return false;
+    try {
+      const menu = unlockSpeedMenu(overlay.overflowMenu);
+      const changed = !sameBytes(menu, overlay.overflowMenu);
+      if (changed) setField(overlay, "overflowMenu", menu);
+      return changed;
+    } catch (error) {
+      console.log("YouTube speed menu: " + error);
+      return false;
+    }
+  }
+
+  function unlockSpeedMenu(bytes) {
+    // Overflow item → inline panel → playback-rate selector model (1602).
+    return rewriteBinaryPath(
+      bytes,
+      [
+        66439850, 1, 153515154, 172660663, 1, 168777401, 5, 407694004, 4, 4, 170382688, 1, 169495254, 443434441, 1, 1,
+        441573002, 4, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 1602,
+      ],
+      (selector) => {
+        const fields = wireFields(selector);
+        const maximum = fields.find((field) => field.no === 5 && field.wire === 5);
+        if (!maximum) return selector;
+        const rate = new DataView(maximum.data.buffer, maximum.data.byteOffset, 4).getFloat32(0, true);
+        if (!(rate > 0)) return selector; // Keep disabled/live controls disabled.
+        let expanded = selector;
+        if (rate < 4) {
+          const limit = new Uint8Array(4);
+          new DataView(limit.buffer).setFloat32(0, 4, true);
+          expanded = concatBytes(fields.map((field) => (field === maximum ? concatBytes([varint(45), limit]) : field.raw)));
+        }
+        // Field 3 overrides the rate action with the Premium panel.
+        return rewriteBinaryPath(expanded, [10, 1674], (preset) => {
+          const fields = wireFields(preset);
+          const keep = fields.filter(
+            (field) => field.no !== 3 || field.wire !== 2 || !containsMarker(field.data, PREMIUM_UPSELL),
+          );
+          return keep.length === fields.length ? preset : concatBytes(keep.map((field) => field.raw));
+        });
+      },
+    );
+  }
+
+  function transformPlayer(player, parameters) {
+    let changed = transformContent(player, parameters);
+    changed = removeField(player, "paidPromotion") || changed;
+    for (const name of ["adPlacements", "adSlots"])
+      if (player[name]?.length) {
+        setField(player, name, []);
+        changed = true;
+      }
+    const speed = player.playerConfig?.granularVariableSpeedConfig;
+    if (speed?.maximumPlaybackRate !== undefined && speed.maximumPlaybackRate > 0 && speed.maximumPlaybackRate < 400) {
+      setField(speed, "maximumPlaybackRate", 400);
+      changed = true;
+    }
+    if (player.playbackTracking) changed = removeField(player.playbackTracking, "pageadViewthroughconversion") || changed;
+    const status = player.playabilityStatus;
+    if (status) {
+      const pip = status.pictureInPictureRender ?? {};
+      setField(status, "pictureInPictureRender", pip);
+      const ability = pip.pictureInPictureAbility ?? {};
+      setField(pip, "pictureInPictureAbility", ability);
+      changed = setField(ability, "active", true) || changed;
+      changed = setField(ability, "f4", 0) || changed;
+      changed = setField(ability, "f6", 0) || changed;
+      changed = setField(ability, "f8", 1) || changed;
+      const background = status.backgroundPlayerRender ?? {};
+      setField(status, "backgroundPlayerRender", background);
+      const backgroundAbility = background.backgroundAbility ?? {};
+      setField(background, "backgroundAbility", backgroundAbility);
+      changed = setField(backgroundAbility, "active", true) || changed;
+    }
+    return changed;
+  }
+
+  function removeField(message, name) {
+    if (message[name] === undefined) return false;
+    delete message[name];
+    if (message[wireState]) markChanged(message[wireState], name);
+    return true;
+  }
+
+  function visitObjects(root, callback) {
+    const stack = [root];
+    while (stack.length) {
+      const object = stack.pop();
+      if (!object || typeof object !== "object" || ArrayBuffer.isView(object)) continue;
+      callback(object);
+      stack.push(...Object.values(object));
+    }
+  }
+
+  function responsePlayers(type, message) {
+    if (type === "Player") return [message];
+    if (type === "Watch") return message.contents.map((content) => content.player).filter(Boolean);
+    if (type === "ResolveUrl") {
+      const player = message.endpoint?.watch?.embedded?.response?.player;
+      return player ? [player] : [];
+    }
+    return [];
+  }
+
+  function removeShortsAds(message) {
+    const keep = message.entries.filter((entry) => !entry.command?.reelWatchEndpoint?.adClientParams?.isAd);
+    const changed = keep.length !== message.entries.length;
+    if (changed) setField(message, "entries", keep);
+    return changed;
+  }
+
+  function filterGuide(message, parameters) {
+    const blocked = new Set(["SPunlimited"]);
+    if (parameters.blockUpload) blocked.add("FEuploads");
+    if (parameters.blockShorts) blocked.add("FEshorts");
+    let changed = false;
+    visitObjects(message, (object) => {
+      const items = object.rendererItems;
+      if (!Array.isArray(items)) return;
+      const keep = items.filter((item) => !blocked.has(item.iconRender?.browseId ?? item.labelRender?.browseId));
+      if (keep.length !== items.length) {
+        setField(object, "rendererItems", keep);
+        changed = true;
+      }
+    });
+    return changed;
+  }
+
+  function addPremiumSettings(message) {
+    let changed = false;
+    visitObjects(message, (object) => {
+      const category = object;
+      if (category.categoryId !== 10135) return;
+      const endpoint = (enabled) => ({
+        setClientSettingEndpoint: {
+          settingData: {
+            clientSettingEnum: {
+              item: 151
+            },
+            boolValue: enabled,
+          },
+        },
+      });
+      if (
+        !category.subSettings.some(
+          (item) =>
+          item.settingBooleanRenderer?.enableServiceEndpoint?.setClientSettingEndpoint?.settingData?.clientSettingEnum
+          ?.item === 151,
+        )
+      ) {
+        changed = true;
+        setField(category, "subSettings", [
+          ...category.subSettings,
+          {
+            settingBooleanRenderer: {
+              itemId: 0,
+              enableServiceEndpoint: endpoint(true),
+              disableServiceEndpoint: endpoint(false),
+            },
+          },
+        ]);
+      }
+    });
+    const background = message.settingItems.find(
+      (item) => item.backgroundPlayBackSettingRenderer,
+    )?.backgroundPlayBackSettingRenderer;
+    if (background) {
+      changed = setField(background, "backgroundPlayback", true) || changed;
+    } else {
+      changed = true;
+      setField(message, "settingItems", [
+        ...message.settingItems,
+        {
+          backgroundPlayBackSettingRenderer: {
+            backgroundPlayback: true,
+            icon: {
+              iconType: 1093
+            },
+          },
+        },
+      ]);
+    }
+    return changed;
+  }
+
+  function transformNavigation(message, parameters) {
+    const player = message.endpoint?.watch?.embedded?.response?.player;
+    return player ? transformPlayer(player, parameters) : false;
+  }
+
+  function transformWatch(message, parameters) {
+    let changed = false;
+    for (const content of message.contents) {
+      if (content.player) changed = transformPlayer(content.player, parameters) || changed;
+      if (content.next) changed = transformContent(content.next, parameters) || changed;
+    }
+    return changed;
+  }
+
+  const fieldSpecs = Object.create(null);
+  const wireState = Symbol("wireState");
+
+  function markChanged(state, name) {
+    while (state) {
+      (state.changed ??= new Set()).add(name);
+      name = state.parentName;
+      state = state.parent;
+    }
+  }
+
+  function readField(field, depth, state) {
+    const [, name, kind] = field.spec;
+    return kind === "bytes" ?
+      field.data :
+      kind === "string" ?
+      utf8.decode(field.data) :
+      kind === "bool" ?
+      numberValue(field.data) !== 0 :
+      kind === "uint" ?
+      numberValue(field.data) :
+      decodeMessage(kind, field.data, depth + 1, state, name);
+  }
+
+  function decodeMessage(type, bytes, depth = 0, parent, parentName) {
+    if (depth > 64) throw new Error("Protobuf nesting limit");
+    const message = {},
+      fields = wireFields(bytes);
+    const counts = fields.length > 1 ? new Map() : null;
+    const state = {
+      bytes,
+      fields,
+      parent,
+      parentName
+    };
+    const specs = (fieldSpecs[type] ??= new Map(schema[type].map((spec) => [spec[0], spec])));
+    Object.defineProperty(message, wireState, {
+      value: state
+    });
+    for (const [, name, , repeated] of schema[type])
+      if (repeated) message[name] = [];
+    if (counts)
+      for (const field of fields) {
+        const spec = specs.get(field.no);
+        if (!spec || field.wire !== (spec[2] === "bool" || spec[2] === "uint" ? 0 : 2)) continue;
+        field.spec = spec;
+        if (!spec[3]) counts.set(spec[1], (counts.get(spec[1]) ?? 0) + 1);
+      }
+    let lazyNames;
+    for (const field of fields) {
+      const spec = counts ? field.spec : specs.get(field.no);
+      if (!spec || field.wire !== (spec[2] === "bool" || spec[2] === "uint" ? 0 : 2)) continue;
+      field.spec = spec;
+      const [, name, kind, repeated] = spec;
+      if (!repeated && (counts?.get(name) ?? 0) > 1) {
+        delete field.spec;
+        continue;
+      }
+      // Decode present optional branches lazily; keep content eager.
+      if (schema[kind] && !contentTypes.has(kind)) {
+        if (lazyNames?.has(name)) continue;
+        (lazyNames ??= new Set()).add(name);
+        const records = fields.filter((candidate) => candidate.spec?.[1] === name);
+        state.type = type;
+        state.deferred = true;
+        Object.defineProperty(message, name, {
+          enumerable: true,
+          configurable: true,
+          get() {
+            const value = repeated ?
+              records.map((record) => readField(record, depth, state)) :
+              readField(records[0], depth, state);
+            Object.defineProperty(message, name, {
+              value,
+              enumerable: true,
+              writable: true,
+              configurable: true,
+            });
+            return value;
+          },
+        });
+      } else {
+        const value = readField(field, depth, state);
+        if (repeated) message[name].push(value);
+        else message[name] = value;
+      }
+    }
+    return message;
+  }
+
+  function setField(message, name, value) {
+    const previous = message[name];
+    const same =
+      Array.isArray(previous) && Array.isArray(value) ?
+      previous.length === value.length && previous.every((item, i) => item === value[i]) :
+      previous === value;
+    if (same) return false;
+    message[name] = value;
+    if (message[wireState]) markChanged(message[wireState], name);
+    return true;
+  }
+
+  function encodeField(spec, value) {
+    const [no, , kind] = spec,
+    wire = kind === "bool" || kind === "uint" ? 0 : 2;
+    const data =
+      kind === "bytes" ?
+      value :
+      kind === "string" ?
+      textEncoder.encode(value) :
+      kind === "bool" ?
+      varint(value ? 1 : 0) :
+      kind === "uint" ?
+      varint(value) :
+      encodeMessage(kind, value);
+    return concatBytes(wire === 2 ? [varint(no * 8 + wire), varint(data.length), data] : [varint(no * 8), data]);
+  }
+
+  function encodeMessage(type, message) {
+    const state = message[wireState];
+    if (state && !state.changed) return state.bytes;
+    // Filter or append repeated values; preserve survivor order.
+    const chunks = [],
+      remaining = new Map(),
+      handled = new Set();
+    const identity = (value, kind) => (schema[kind] ? (value[wireState]?.bytes ?? value) : value);
+
+    function values(spec) {
+      const [, name, , repeated] = spec;
+      return repeated ? (message[name] ?? []) : message[name] === undefined ? [] : [message[name]];
+    }
+    for (const spec of schema[type]) {
+      const [, name, kind, repeated] = spec;
+      if (!repeated || !state?.changed?.has(name)) continue;
+      remaining.set(name, new Map(values(spec).map((value) => [identity(value, kind), value])));
+    }
+    for (const field of state?.fields ?? []) {
+      if (!field.spec || !state.changed.has(field.spec[1])) {
+        chunks.push(field.raw);
+        continue;
+      }
+      const [, name, kind, repeated] = field.spec;
+      handled.add(name);
+      if (repeated) {
+        const pending = remaining.get(name);
+        if (!pending.has(field.data)) continue;
+        const value = pending.get(field.data);
+        pending.delete(field.data);
+        chunks.push(!schema[kind] || !value[wireState]?.changed ? field.raw : encodeField(field.spec, value));
+      } else {
+        const value = message[name];
+        if (value !== undefined)
+          chunks.push(
+            identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed) ?
+            field.raw :
+            encodeField(field.spec, value),
+          );
+      }
+    }
+    for (const spec of schema[type]) {
+      const [, name, , repeated] = spec;
+      if (state && !state.changed.has(name)) continue;
+      if (repeated && remaining.has(name)) {
+        for (const value of remaining.get(name).values()) chunks.push(encodeField(spec, value));
+      } else if (!handled.has(name))
+        for (const value of values(spec)) chunks.push(encodeField(spec, value));
+    }
+    const output = concatBytes(chunks);
+    return state && sameBytes(output, state.bytes) ? state.bytes : output;
+  }
+
+  function codec(type) {
+    return {
+      fromBinary: (bytes) => decodeMessage(type, bytes),
+      toBinary: (message) => encodeMessage(type, message),
+    };
+  }
+  const EMPTY_FIELDS = [];
+
+  function unknownFields(message) {
+    const state = message[wireState];
+    if (!state) return EMPTY_FIELDS;
+    if (state.unknown) return state.unknown;
+    if (!state.fields.length || (state.fields.length === 1 && state.fields[0].spec)) return EMPTY_FIELDS;
+    let unknown;
+    for (const field of state.fields)
+      if (!field.spec)(unknown ??= []).push(field);
+    return (state.unknown = unknown ?? EMPTY_FIELDS);
+  }
+  // Patch opaque fields without adding them to the content schema.
+  function rewriteUnknownField(message, no, transform) {
+    let edits;
+    for (const field of unknownFields(message)) {
+      if (field.no !== no || field.wire !== 2) continue;
+      const data = transform(field.data);
+      if (data && sameBytes(data, field.data)) continue;
+      (edits ??= []).push({
+        field,
+        data
+      });
+    }
+    if (!edits) return false;
+    const state = message[wireState];
+    for (const {
+        field,
+        data
+      }
+      of edits) {
+      if (data) {
+        field.data = data;
+        field.raw = encodeField([no, "", "bytes"], data);
+      } else {
+        state.fields.splice(state.fields.indexOf(field), 1);
+      }
+    }
+    state.unknown = undefined;
+    // No declared field changed; propagate via parentName.
+    markChanged(state, "");
+    return true;
+  }
+  // Rewrite every length-delimited field `no`; undefined drops it.
+  // Preserve siblings and repeated fields.
+  function rewriteFields(bytes, no, transform) {
+    let changed = false;
+    const chunks = wireFields(bytes).flatMap((field) => {
+      if (field.no !== no || field.wire !== 2) return [field.raw];
+      const data = transform(field.data);
+      if (data && sameBytes(data, field.data)) return [field.raw];
+      changed = true;
+      return data ? [encodeField([no, "", "bytes"], data)] : [];
+    });
+    return changed ? concatBytes(chunks) : bytes;
+  }
+
+  function rewriteBinaryPath(bytes, path, transform) {
+    return path.length ?
+      rewriteFields(bytes, path[0], (data) => rewriteBinaryPath(data, path.slice(1), transform)) :
+      transform(bytes);
+  }
+
+  const ROUTES = {
+    "navigation/resolve_url": ["ResolveUrl", transformNavigation],
+    browse: ["Browse", transformContent],
+    next: ["Next", transformContent],
+    player: ["Player", transformPlayer],
+    search: ["Search", transformContent],
+    "reel/reel_watch_sequence": ["Shorts", removeShortsAds],
+    guide: ["Guide", filterGuide],
+    "account/get_setting": ["Setting", addPremiumSettings],
+    get_watch: ["Watch", transformWatch],
+  };
+
+  function apiMain() {
+    try {
+      const endpoint = $request.url.split("?")[0].split("/youtubei/v1/")[1];
+      const route = Object.hasOwn(ROUTES, endpoint) && ROUTES[endpoint];
+      if (!route || Number($response.status) >= 300 || !$response.body?.length) return $done();
+      const [type, transform] = route,
+      messageCodec = codec(type);
+      const message = messageCodec.fromBinary($response.body);
+      const options = readOptions({
+        blockUpload: true,
+        blockShorts: false,
+      });
+      if (options.autoHd !== false) cacheQuality(responsePlayers(type, message));
+      $done(transform(message, options) ? {
+        body: messageCodec.toBinary(message)
+      } : {});
+    } catch (error) {
+      console.log("YouTube response: " + error);
+      $done();
+    }
+  }
+
+  apiMain();
+})();
```
</details>

**key_gholts.js**（新增） · +166 / -0

<details>
<summary>展开差异（+166 / -0）</summary>

```diff
@@ -0,0 +1,166 @@
+// Build: bun run build youtube
+(() => {
+  const CONFIG_KEY = "YouTubeConfig";
+  const QUALITY_KEY = "YouTubeQuality";
+
+  function readConfig(key = CONFIG_KEY, limit = Infinity) {
+    // Propagate read errors; do not treat them as empty config.
+    const stored = $persistentStore.read(key);
+    if (typeof stored === "string" && stored.length > limit) return {};
+    try {
+      const value = JSON.parse(stored || "{}");
+      return value && typeof value === "object" && !Array.isArray(value) ? value : {};
+    } catch {
+      return {};
+    }
+  }
+
+  function writeConfig(config) {
+    return $persistentStore.write(JSON.stringify(config), CONFIG_KEY);
+  }
+
+  function keyCandidates(stored) {
+    if (!stored) return [];
+    return [stored, ...(Array.isArray(stored.previous) ? stored.previous.slice(0, 3) : [])].filter(
+      (pair) =>
+      pair &&
+      typeof pair.clientKey === "string" &&
+      typeof pair.encryptKey === "string" &&
+      pair.clientKey.length > 0 &&
+      pair.clientKey.length <= 5500 &&
+      pair.encryptKey.length > 0 &&
+      pair.encryptKey.length <= 5500,
+    );
+  }
+
+  function clearKeys(platform, expected) {
+    if (platform === undefined || expected === undefined) return;
+    const config = readConfig();
+    if (!Object.hasOwn(config, platform)) return;
+    if (JSON.stringify(config[platform]) === JSON.stringify(expected)) {
+      delete config[platform];
+      return writeConfig(config);
+    }
+  }
+
+  function wireFields(bytes) {
+    const fields = [];
+    let offset = 0;
+
+    function read() {
+      let value = 0,
+        scale = 1;
+      for (let i = 0; i < 5; i++) {
+        if (offset >= bytes.length) throw new Error("Truncated protobuf varint");
+        const byte = bytes[offset++];
+        value += (byte & 127) * scale;
+        if (!(byte & 128)) {
+          if (value > 0xffffffff) throw new Error("Protobuf length/tag overflow");
+          return value;
+        }
+        scale *= 128;
+      }
+      throw new Error("Invalid protobuf varint");
+    }
+    while (offset < bytes.length) {
+      const start = offset,
+        tag = read(),
+        no = Math.floor(tag / 8),
+        wire = tag % 8;
+      if (!no) throw new Error("Invalid protobuf field");
+      let payloadStart = offset;
+      if (wire === 2) {
+        const length = read();
+        payloadStart = offset;
+        offset += length;
+      } else if (wire === 1) offset += 8;
+      else if (wire === 5) offset += 4;
+      else if (wire === 0) {
+        let count = 0,
+          byte;
+        do {
+          if (offset >= bytes.length || count++ === 10) throw new Error("Invalid protobuf integer");
+          byte = bytes[offset++];
+          if (count === 10 && byte > 1) throw new Error("Protobuf integer overflow");
+        } while (byte & 128);
+      } else throw new Error("Unsupported protobuf wire type " + wire);
+      if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      fields.push({
+        no,
+        wire,
+        data: bytes.subarray(payloadStart, offset),
+        raw: bytes.subarray(start, offset),
+      });
+    }
+    return fields;
+  }
+
+  function bytesField(bytes, number, unique = false) {
+    let first;
+    for (const field of wireFields(bytes)) {
+      if (field.no !== number || field.wire !== 2) continue;
+      if (!unique) return field.data;
+      if (first) return;
+      first = field.data;
+    }
+    return first;
+  }
+  // Follow unique length-delimited fields; undefined if any hop is absent or repeated.
+  function binaryAt(bytes, path) {
+    let current = bytes;
+    for (const no of path) {
+      current = bytesField(current, no, true);
+      if (!current) return;
+    }
+    return current;
+  }
+
+  function platformKey(request) {
+    return Object.entries(request.headers ?? {}).some(
+        ([name, value]) => name.toLowerCase() === "user-agent" && /music/i.test(value),
+      ) ?
+      "youtubeMusic" :
+      "youtube";
+  }
+
+  function keyMain() {
+    try {
+      const endpoint = $request.url.split("?")[0].split("/youtubei/v1/")[1];
+      if ((endpoint !== "config" && endpoint !== "log_event") || !$response.body?.length) return $done();
+      const group = binaryAt($response.body, [1, 16, 7, 138536474, 146311580]);
+      if (!group) return $done();
+      const clientKey = bytesField(group, 1, true),
+        encryptKey = bytesField(group, 2, true);
+      if (clientKey?.length && encryptKey?.length && clientKey.length <= 4096 && encryptKey.length <= 4096) {
+        const platform = platformKey($request),
+          config = readConfig();
+        const current = config[platform];
+        const value = {
+          clientKey: clientKey.toBase64(),
+          encryptKey: encryptKey.toBase64(),
+        };
+        if (current?.clientKey !== value.clientKey || current?.encryptKey !== value.encryptKey) {
+          const previous = keyCandidates(current)
+            .filter((pair) => pair.clientKey !== value.clientKey || pair.encryptKey !== value.encryptKey)
+            .slice(0, 3)
+            .map(({
+              clientKey,
+              encryptKey
+            }) => ({
+              clientKey,
+              encryptKey,
+            }));
+          if (previous.length) value.previous = previous;
+          config[platform] = value;
+          if (!writeConfig(config)) console.log("YouTube key write failed");
+        }
+      }
+      $done();
+    } catch (error) {
+      console.log("YouTube keys: " + error);
+      $done();
+    }
+  }
+
+  keyMain();
+})();
```
</details>

**ump_gholts.js**（新增） · +2339 / -0

<details>
<summary>展开差异（+2339 / -0）</summary>

```diff
@@ -0,0 +1,2339 @@
+// Build: bun run build youtube
+(() => {
+  const ON_THE_GO_BUNDLE_TEMPLATE = "on_the_go_controls.eml-fe|f87c8ecdb154dadd";
+  const ON_THE_GO_RESOURCES_BASE64 =
+    "CteBAdqBiO8Fz4EBCj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OBKJgQGyx86HBYGBARLzgAEKBAgGEAkKBAgHEAUKBAgKEAgKBAgYEA4KBAgZEAIKBAgfEA4KBAggEA4KBAgoEA4KBAgtEA4KBAgwEA4KBAgxEA4KBAgyEA4KBAg0EA4KBAg6EA4KBAg/EA4KBAhMEA4KBAhREA4KBAhUEA4KBAhVEA4KBAhZEA4SBAgBGAESiGIIAhgCIoFiGv5hChEIARINGgsKCQjEyOFMEgIaAAofCAISGxoZChcI65i9UBIQGg4KDAgHEggILTIECgIIAwrHYQgDEsJhWr9hCAESumEat2EKEQgBEg0aCwoJCKeU3EsSAhoACoEBCAISfRp7CnkIhIu9UBJyGnAKDAgKEggIMDIECgIIAQoMCAsSCAgxMgQKAggFCgwIDBIICDIyBAoCCAQKEAgCEgwaCgoICAESBBICCBAKDAgTEggINDIECgIIAQokCAkSIBoeChwIBxIYGhYKFAgBEhASDggEEgIIBBICCAESAggECp1gCAMSmGBalWAIARK6FiK3Fgq0FgoKUggIARIEEgIIFRKlFhqiFgoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBArdFQgDEtgVWtUVCAES0BUazRUKtREIARKwERqtEQqqEQi5lNxLEqIRGp8RCpwRCAESlxEalBEKDAgCEggIOjIECgIIAgqzCQgBEq4JIqsJCjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIARICCDMSEBIOCAYSAggBEgIIMxICCAES6gha5wgIARLiCCLfCArmBwrMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMIgwMSlAEikQEKjgEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIqGigKJggGEiIaIAoeCOoHEhkaFwoVCAESERoPCg0IARIJCCgyBQoDCIMDEnQacgpwCAMSbBpqChAIAhIMEgoIBhICCAESAggCCiIIAxIeIhwKFAoMEgoIARICCAQSAggLEgQSAggIEgQSAggLCjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAArNBwgDEsgHGsUHCsIHCPmj3EkSugcatwcKtAcIBhKvByKsBwqpBwr+Blr7BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAESAggzEswGWskGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIlUiMIARIfSh0IARIICAcyBAoCCAAaD1INCAISCQgoMgUKAwiDAxImGiQKIggBEh4iHAoUCgwSCggBEgIIBBICCAsSBBICCAgSBBICCAsKkgQIAhKNBBqKBApcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKzQEIuZe9UBLFARrCAQq/AQgBEroBIrcBCrQBCgwSCggBEgIIBBICCAsSowEaoAEKnQEI4KqfURKVARqSAQqPAQgBEooBWocBCAESdSJzCnEKLhIsCAESAggDEgIIARINGgsIBzIHCgUI/5zcexICCAESDRoLCAcyBwoFCJuNpXMSPxo9CjsIm42lcxI0GjIKDAgBEggITDIECgIIAQoQCAMSDBIKCAYSAggBEgIIBgoQCAISDBIKCAYSAggBEgIICBIMEgoIBhICCAESAggECj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCggIAhIEEgIIAwoMCAMSCAgKMgQKAggACggIARIEEgIICgp9COuYvVASdhp0CkAIBRI8IjoKHgoMEgoIARICCAQSAggLEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHChAIARIMEgoIBhICCAESAggFChAIBBIMEgoIBhICCAESAggRCgwIBhIICAoyBAoCCAEKGwiWkelQEhQaEgoQCAESDBIKCAYSAggBEgIICBLfFSLcFQrZFQoKUggIARIEEgIIFRLKFRrHFQoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBAqCFQgDEv0UWvoUCAES9RQa8hQK6hAIARLlEBriEArfEAi5lNxLEtcQGtQQCtEQCAESzBAayRAKDAgCEggIOjIECgIIAgqHCQgBEoIJIv8ICjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIAhICCDMSEBIOCAYSAggCEgIIMxICCAESvghauwgIARK2CCKzCArcBwrHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEo8BIowBCokBCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSJRojCiEIBhIdGhsKGQjqBxIUGhIKEAgBEgwaCgoICAESBBICCBkSUhpQCk4IAxJKGkgKCAgCEgQSAggYCggIAxIEEgIICAoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKrgcIAxKpBxqmBwqjBwj5o9xJEpsHGpgHCpUHCAYSkAcijQcKigcK+QZa9gYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggCEgIIMxLHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEgwaCgoICAESBBICCAgKggQIAhL9Axr6AwpcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKyQEIuZe9UBLBARq+AQq7AQgBErYBIrMBCrABCggICjIECgIIARKjARqgAQqdAQjgqp9REpUBGpIBCo8BCAESigFahwEIARJ1InMKcQouEiwIARICCAMSAggBEg0aCwgHMgcKBQj/nNx7EgIIARINGgsIBzIHCgUIm42lcxI/Gj0KOwibjaVzEjQaMgoMCAESCAhMMgQKAggBChAIAxIMEgoIBhICCAISAggGChAIAhIMEgoIBhICCAISAggIEgwSCggGEgIIAhICCAQKPgiVl71QEjcaNQozCAYSLxotCisI3KCKWhIkGiIKCAgCEgQSAggDCgwIAxIICAoyBAoCCAAKCAgBEgQSAggKCnEI65i9UBJqGmgKPAgFEjgiNgoaCggICjIECgIIARIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoICAESBBICCBYKEAgEEgwSCggGEgIIAhICCBEKDAgGEggICjIECgIIAQobCJaR6VASFBoSChAIARIMEgoIBhICCAISAggIEtIHGs8HChEIARINGgsKCQinlNxLEgIaAApfCAISWxpZClcIhIu9UBJQGk4KDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECgwICxIICDEyBAoCCAMKEAgDEgwaCgoICAESBBICCBIKEAgCEgwaCgoICAESBBICCBIK2AYIAxLTBlrQBggBEtcDItQDCtEDCgQSAggHEsgDGsUDChEIARINGgsKCQinlNxLEgIaAAqvAwgCEqoDGqcDCjsIhIu9UBI0GjIKDAgREggIVDIECgIIAgoQCAMSDBoKCggIARIEEgIIDgoQCAISDBoKCggIARIEEgIIDgrnAgiVl71QEt8CGtwCCggIBRIEEgIIDwrPAggBEsoCIscCCrABChpKGAgBEgoIVRIGCAQSAggGGggIVTIECgIIAhKRASKOAQpECihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBBICCAcSAghsEhgSFggEEgIIBxICCGwSChoICAcyBAoCCC8SRiJECjQKJFIiCAESHkocCAESCAgHMgQKAggAGg5SDAgCEggSBggEEgIIBxIMEgoIBBICCAcSAggvEgwSCggEEgIIARICCDcSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggqEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIKhIMEgoIBBICCAESAghJEvECGu4CCrABCAESqwEaqAEKpQEIoLrkpQESnAEamQEKEAgDEgwSCggBEgIIBBICCAcKKwgEEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAEKKwgFEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAIKKwgGEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAcKuAEIAhKzARqwAQotCISLvVASJhokChAIAxIMGgoKCAgBEgQSAggMChAIAhIMGgoKCAgBEgQSAggMCj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCgwIAxIICAoyBAoCCAAKCAgCEgQSAggNCggIARIEEgIICgo/COuYvVASOBo2ChIIBRIOWgwIARIICFEyBAoCCAIKDAgGEggICjIECgIIAQoICAESBBICCBMKCAgEEgQSAggUEt8VItwVCtkVCgpSCAgBEgQSAggVEsoVGscVChEIARINGgsKCQinlNxLEgIaAAotCAISKRonCiUIhIu9UBIeGhwKDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECoIVCAMS/RRa+hQIARL1FBryFArqEAgBEuUQGuIQCt8QCLmU3EsS1xAa1BAK0RAIARLMEBrJEAoMCAISCAg6MgQKAggCCocJCAESggki/wgKPAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggDEgIIMxIQEg4IBhICCAMSAggzEgIIARK+CFq7CAgBErYIIrMICtwHCscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSjwEijAEKiQEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIlGiMKIQgGEh0aGwoZCOoHEhQaEgoQCAESDBoKCggIARIEEgIIGxJSGlAKTggDEkoaSAoICAISBBICCBoKCAgDEgQSAggICjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAAquBwgDEqkHGqYHCqMHCPmj3EkSmwcamAcKlQcIBhKQByKNBwqKBwr5Blr2BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAMSAggzEscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSDBoKCggIARIEEgIICAqCBAgCEv0DGvoDClwIhIu9UBJVGlMKGAgCEhQaEgoQCAESDFIKCAUSBggHEgIIAwoYCAMSFBoSChAIARIMUgoIBRIGCAcSAggDCg8IDhILCBkyBwoFDQAAAAAKDAgQEggIMjIECgIIAgrJAQi5l71QEsEBGr4BCrsBCAEStgEiswEKsAEKCAgKMgQKAggBEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIAxICCAYKEAgCEgwSCggGEgIIAxICCAgSDBIKCAYSAggDEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKcQjrmL1QEmoaaAo8CAUSOCI2ChoKCAgKMgQKAggBEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHCggIARIEEgIIFwoQCAQSDBIKCAYSAggDEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIAxICCAgSuhYitxYKtBYKClIICAESBBICCBUSpRYaohYKEQgBEg0aCwoJCKeU3EsSAhoACi0IAhIpGicKJQiEi71QEh4aHAoMCAoSCAgwMgQKAggDCgwIDBIICDIyBAoCCAQK3RUIAxLYFVrVFQgBEtAVGs0VCrURCAESsBEarREKqhEIuZTcSxKiERqfEQqcEQgBEpcRGpQRCgwIAhIICDoyBAoCCAIKswkIARKuCSKrCQo8CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAQSAggzEhASDggGEgIIBBICCDMSAggBEuoIWucICAES4ggi3wgK5gcKzAZayQYIAhKdBlqaBggCEoEBWn8IAhJgWl4IAhIsEioIARICCAMSAggBEg4aDAgHMggKBgij05+OAhICCAESChoICAcyBAoCCAYSLBIqCAESAggDEgIIARINGgsIBzIHCgUInti/RhICCAESCxoJCAcyBQoDCOoHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCIoCEpEFWo4FCAMSzgRaywQIAxKLBFqIBAgDEsgDWsUDCAMShQNaggMIAxLCAlq/AggDEv8BWvwBCAMSvAFauQEIAxJ6WngIAxI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggBEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAISGRIXCAESAggHEgYIiJfhpwESAggBEgMIqQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAxIZEhcIARICCAcSBgiIl+GnARICCAESAwiqAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggEEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCLMCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAUSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBhIZEhcIARICCAcSBgiIl+GnARICCAESAwi/AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMQCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAgSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICRIZEhcIARICCAcSBgiIl+GnARICCAESAwjGAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggKEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCOECEiVSIwgBEh9KHQgBEggIBzIECgIIABoPUg0IAhIJCCgyBQoDCPMCEpQBIpEBCo4BCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSKhooCiYIBhIiGiAKHgjqBxIZGhcKFQgBEhEaDwoNCAESCQgoMgUKAwjzAhJ0GnIKcAgDEmwaagoQCAISDBIKCAYSAggEEgIIAgoiCAMSHiIcChQKDBIKCAESAggEEgIIChIEEgIICBIEEgIICwoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKzQcIAxLIBxrFBwrCBwj5o9xJEroHGrcHCrQHCAYSrwcirAcKqQcK/gZa+wYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggEEgIIMxLMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMI8wISJhokCiIIARIeIhwKFAoMEgoIARICCAQSAggKEgQSAggIEgQSAggLCpIECAISjQQaigQKXAiEi71QElUaUwoYCAISFBoSChAIARIMUgoIBRIGCAcSAggDChgIAxIUGhIKEAgBEgxSCggFEgYIBxICCAMKDwgOEgsIGTIHCgUNAAAAAAoMCBASCAgyMgQKAggCCs0BCLmXvVASxQEawgEKvwEIARK6ASK3AQq0AQoMEgoIARICCAQSAggKEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIBBICCAYKEAgCEgwSCggGEgIIBBICCAgSDBIKCAYSAggEEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKfQjrmL1QEnYadApACAUSPCI6Ch4KDBIKCAESAggEEgIIChIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoQCAESDBIKCAYSAggEEgIIBQoQCAQSDBIKCAYSAggEEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIBBICCAgSEAgDEAcYBCIICAcyBAoCCCQSVAgEGAQiTiJMCkAKLFIqCAESJkokCAESCAgHMgQKAggAGhZSFAgCEhASDggBEgIIBxIGCMul76cBEhASDggBEgIIBxIGCMul76cBEggSBggBEgIIAhIsCAUQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAkSnAIIBhgEIpUCIpICCoUCCiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUS3AEa2QEKIwgBEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIARIGCP/C7NsBCiMIAhIfUh0IBBIZEhcIARICCAUSAwiZEhICCAISBgj/wuzbAQojCAMSH1IdCAQSGRIXCAESAggFEgMImRISAggDEgYI/8Ls2wEKIwgEEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIBBIGCP/C7NsBChUIBRIREg8IARICCAUSAwiZEhICCAUKFQgGEhESDwgBEgIIBRIDCJkSEgIIBgoVCAcSERIPCAESAggFEgMImRISAggHEggSBggBEgIIARIsCAcQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUSmAEICBgEIpEBIo4BCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIIBxICCGwSGBIWCAQSAggHEgIIbBIKGggIBzIECgIIRhJGIkQKNAokUiIIARIeShwIARIICAcyBAoCCAAaDlIMCAISCBIGCAQSAggHEgwSCggEEgIIBxICCEYSDBIKCAQSAggBEgIITxIrCAkQChgEIiNKIQgBEhMIGBIPCAESAggHEgMI7wcSAggBGggIGDIECgIIHRKnAQgKGAQioAEinQEKmgEKBBICCAkSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggBEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIARIMEgoIBBICCAESAghWEhIICxgEIgwSCggEEgIIARICCA4SkgEIDBAZGAQiiQEihgEKEwoEEgIIBxILCBkyBwoFDQAAMEISbyJtCl4KBBICCAUSViJUCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIICRICCCYSGBIWCAQSAggJEgIIJhIKGggIBzIECgIIAhIMEgoIBBICCAkSAggCEgsIGTIHCgUNAABgQhImCA0QBxgEIh4iHAoQCgQSAggHEggIBzIECgIIJBIICAcyBAoCCCwSEwgOEBkYBCILCBkyBwoFDQAAkEISEwgPEBkYBCILCBkyBwoFDQAAEEISEwgQEBkYBCILCBkyBwoFDQAAtEISHwgREAoYBCIXEhUIARICCAcSAwj+BxICCB8SBAjp0x0SJAgSEBkYBCIcIhoKGAoQWg4IAhIEEgIIERIEEgIIBxIEEgIIDhLHAQgTEAYYBCK+ASK7AQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAISCBIGCAYSAggGCioKHkocCAESDggfEgoIARICCAQSAggHGggIHzIECgIIAxIIEgYIBhICCAUKKgoeShwIARIOCB8SCggBEgIIBBICCAcaCAgfMgQKAggHEggSBggGEgIIBQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAYSCBIGCAYSAggHEgkIBjIFCgMKASASMggUEAYYBCIqCAYyJgokCiJpZC5wbGF5ZXJfY29udHJvbHMucGxheWJhY2suYnV0dG9uEhQIFRAKGAQiDBIKCAESAggEEgIIHhJSCBYQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggREgwSCggBEgIIBBICCBESDBIKCAYSAggCEgIIBRJSCBcQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggSEgwSCggBEgIIBBICCBISDBIKCAYSAggDEgIIBRL0AggYEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI2AMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJcBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjZAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI2gMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCNsDCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjcAxINEgsIBBICCAMSAwiXARLHBQgZECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwipAxIJCCgyBQoDCKkDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKEDEgkIKDIFCgMIoQMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIowMSCQgoMgUKAwijAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwilAxIJCCgyBQoDCKUDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKcDEgkIKDIFCgMIpwMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIqwMSCQgoMgUKAwirAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIoQMSCQgoMgUKAwihAxL0AggaEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI3QMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJgBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjeAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI3wMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCOADCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjhAxINEgsIBBICCAMSAwiYARLHBQgbECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwiqAxIJCCgyBQoDCKoDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKIDEgkIKDIFCgMIogMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIpAMSCQgoMgUKAwikAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwimAxIJCCgyBQoDCKYDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKgDEgkIKDIFCgMIqAMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIrAMSCQgoMgUKAwisAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIogMSCQgoMgUKAwiiAxifia7Q8M+r8T4wAQrkhwHagYjvBdyHAQoqb25fdGhlX2dvX2NvbnRyb2xzLmVtbC1mZXxmODdjOGVjZGIxNTRkYWRkErWFAbLHzocFrYUBEp6FAQoECAYQCQoECAsQCwoECBAQDgoECBEQCAoECBIQDgoECBQQDgoECBgQBQoECB0QDgoECB8QAgoECCUQDQoECCoQDgoECCsQDgoECDAQCwoECDEQDgoFCDIQ6gcKBAhGEA4KBAhHEA4KBAhJEA4KBAhKEA4KBAhOEA4KBAhVEA4KBAhpEA4KBQiBARAOCgUIggEQDgoFCIkBEA4KBQiMARAOCgUIkQEQDhIECAEYARKUZggCGAIijWYaimYKEQgBEg0aCwoJCMTI4UwSAhoACjQIAhIwGi4KEwi5l71QEgwaCgoICAMSBBICCEMKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACr5lCAMSuWVatmUIARKxZRquZQoRCAESDRoLCgkIp5TcSxICGgAKigEIAhKFARqCAQpnCISLvVASYBpeCgwIChIICEYyBAoCCAMKDAgLEggIRzIECgIIBApACAISPBo6CjgIARI0IjIKKgoiWiAIAhIWWhQIAhIEEgIIBxIKUggIARIEEgIICRIEEgIIDxIEEgIIGRIEEgIIFwoXCOuYvVASEBoOCgwIBhIICBEyBAoCCAAKi2QIAxKGZFqDZAgBEpoeGpceChEIARINGgsKCQinlNxLEgIaAAplCAISYRpfCl0IhIu9UBJWGlQKDAgKEggIRjIECgIIAwoPCA0SCwgfMgcKBQ0AAABACgwIDBIICEkyBAoCCAQKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAIKmh0IAxKVHVqSHQgBEo0dGoodChEIARINGgsKCQinlNxLEgIaAAqcAQgCEpcBGpQBCpEBCISLvVASiQEahgEKDAgKEggIRjIECgIIAwoMCAwSCAhJMgQKAggECkEICRI9GjsKOQgBEjUaMwoxCAESLSIrChwKBBICCAoSFBISCAESAggEEgIIBBICCAESAggDEgsIHzIHCgUNAAAAAAolCAMSIRofCg8IARILCB8yBwoFDQAAYD8KDAgCEggISjIECgIIAgrVGwgDEtAbWs0bCAESlQIikgIKjwIKMFouCAISJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIIBRIEEgIILxLaARrXAQpdCAESWRpXClUIuZTcSxJOGkwKSggBEkYaRAoQCAESDBIKCAMSAggFEgIIAQoMCAISCAhOMgQKAggDCiIIAxIeGhwKGgj5o9xJEhMaEQoPCAMSCwgfMgcKBQ0AACBBCnYIAhJyGnAKbgiEi71QEmcaZQoeCAMSGhoYCggIARIEEgIILAoMCAISCAhKMgQKAggCCggIEhIEEgIIIQooCAgSJBoiCiAIARIcGhoKGAgBEhQSEggBEgIIBBICCAQSAggBEgIIBAoPCA4SCwgfMgcKBQ0AAAAAEp4IGpsICs0HCAESyAcaxQcKwgcI3JTcSxK6Bxq3BwqQBwgBEosHYogHEvsGGvgGCgwIAxIIEgYIARICCAYKEQgCEg0SCwgBEgIIAxIDCO8HChEIARINEgsIARICCAMSAwjyBwoICAcSBBICCDAKDAgIEggIVTIECgIIQQoMCAkSCBIGCAESAggECoUGCAQSgAYa/QUKEAgBEgwSCggDEgIIARICCAEKEAgFEgwSCggDEgIIARICCAUK1gUIBhLRBSLOBQrLBQorEikIARICCAYSAggBEg0aCwgYMgcKBQjP77R7EgIIARIKGggIGDIECgIIChKbBVqYBQgBErQCYrECEqMCGqACChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECsMBCAUSvgEauwEKqgEIBRKlASKiAQpMCixSKggBEiZKJAgBEggIGDIECgIIABoWUhQIAhIQEg4IARICCAQSAggHEgIIbBIcEhoIARICCAQSAggHEgIIbBIKGggIGDIECgIIRhJSIlAKPAooUiYIARIiSiAIARIICBgyBAoCCAAaElIQCAISDBIKCAESAggEEgIIBxIQEg4IARICCAQSAggHEgIIRhIQEg4IARICCAQSAggBEgIITwoMCAESCAglMgQKAggAKJaakduv9ezy3AES3AIq2QIISBIMEgoIAxICCAESAggFGsICYr8CErECGq4CChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECtEBCAUSzAEayQEKDAgBEggSBghIEgIIAQoMCAISCBIGCEgSAggCCqoBCAUSpQEiogEKTAosUioIARImSiQIARIICBgyBAoCCAAaFlIUCAISEBIOCAESAggEEgIIBxICCGwSHBIaCAESAggEEgIIBxICCGwSChoICBgyBAoCCAYSUiJQCjwKKFImCAESIkogCAESCAgYMgQKAggAGhJSEAgCEgwSCggBEgIIBBICCAcSEBIOCAESAggEEgIIBxICCAYSEBIOCAESAggEEgIIARICCDgolpqR26/17PLcASBJKEoKFAgFEhAaDgoMCAMSCAhpMgQKAggFKMqn+8eRyseEOQoiCAISHiIcChAKBBICCAoSCAglMgQKAggDEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAMKDAgQEggISTIECgIIAhK8Axq5AwrrAggBEuYCGuMCCuACCNyU3EsS2AIa1QIKxAIIARK/AmK8AhKuAhqrAgoRCAESDRILCAESAggDEgMI8gcKEQgCEg0SCwgBEgIIAxIDCO8HCgwIAxIIEgYIARICCAYKDAgEEggSBggDEgIIAgqqAQgFEqUBIqIBCkwKLFIqCAESJkokCAESCAgYMgQKAggAGhZSFAgCEhASDggBEgIIBBICCAcSAghsEhwSGggBEgIIBBICCAcSAghsEgoaCAgYMgQKAghIElIiUAo8CihSJggBEiJKIAgBEggIGDIECgIIABoSUhAIAhIMEgoIARICCAQSAggHEhASDggBEgIIBBICCAcSAghIEhASDggBEgIIBBICCAESAghOCggIBxIEEgIIMQoMCAgSCAhVMgQKAggZCgwICRIIEgYIARICCAQKFAgGEhAaDgoMCAMSCAhpMgQKAggFKNiMkrnOnfLviQEKDAgCEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAEKDAgQEggISTIECgIIAhLQDSLNDQrKDQoQWg4IAxIEEgIIGxIEEgIIHBK1DRqyDQoRCAESDRoLCgkIp5TcSxICGgAKcAgCEmwaagpoCISLvVASYRpfCgwIChIICEYyBAoCCAEKDAgQEggISTIECgIIBApBCAgSPRo7CjkIARI1GjMKMQgBEi0iKwoTCgQSAggaEgsIHzIHCgUNAAAAABIUEhIIARICCAQSAggEEgIIARICCAMKqgwIAxKlDFqiDAgBEo0GIooGCocGCgQSAggbEv4FGvsFCssFCAESxgUawwUKwAUIua29UBK4BRq1BQo8CAMSOBo2CjQIspmEUhItGisKKQgBEiUIBjIhCh8KHWJhZGdlLmVtbC1mZXw1MjkxY2ZlYWJjZTM4YjJmCi0IBRIpGicKJQjH9N1cEh4aHAoMCAcSCBIGCAMSAggPCgwIBBIIEgYIARICCAMKxQQIBhLABBq9BAqrAgj3wvBZEqMCGqACCg8IAhILCBgyBwoFCMf03VwKjAIIARKHAjqEAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggFChAIAxIMOgoKCAgYMgQKAggFCg0IBhIJCIIBMgQKAggCCo8BCJX+m7gBEoYBGoMBCg8IAhILCBgyBwoFCMf03VwKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKewiW/pu4ARJzGnEKDwgCEgsIGDIHCgUIx/TdXApeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIIBQorCAISJxolCiMIhIu9UBIcGhoKGAgJEhQaEgoQCAcSDBoKCggIARIEEgIIHRKNBiKKBgqHBgoEEgIIHBL+BRr7BQrLBQgBEsYFGsMFCsAFCLmtvVASuAUatQUKPAgDEjgaNgo0CLKZhFISLRorCikIARIlCAYyIQofCh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZgotCAUSKRonCiUIx/TdXBIeGhwKDAgHEggSBggDEgIIEAoMCAQSCBIGCAESAggDCsUECAYSwAQavQQKqwII98LwWRKjAhqgAgoPCAISCwgYMgcKBQjH9N1cCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIIBQoQCAMSDDoKCggIGDIECgIIBQoNCAYSCQiCATIECgIIAgqPAQiV/pu4ARKGARqDAQoPCAISCwgYMgcKBQjH9N1cCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCnsIlv6buAEScxpxCg8IAhILCBgyBwoFCMf03VwKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAUKKwgCEicaJQojCISLvVASHBoaChgICRIUGhIKEAgHEgwaCgoICAESBBICCB0Sjg4iiw4KiA4KBBICCBAS/w0a/A0KEQgBEg0aCwoJCKeU3EsSAhoACiIIAhIeGhwKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/CsINCAMSvQ1aug0IARKZAxqWAwoRCAESDRoLCgkIp5TcSxICGgAKygEIAhLFARrCAQqmAQiEi71QEp4BGpsBCgwIChIICEYyBAoCCAMKDAgMEggISTIECgIIBAolCAMSIRofCg8IARILCB8yBwoFDQAAgD8KDAgCEggISjIECgIIAgoQCAISDBoKCggIARIEEgIIEwpECAkSQBo+CjwIARI4GjYKNAgBEjAiLgosCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCAgSBBICCBIKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACrMBCAMSrgFaqwEIARKmARqjAQpVCAESURpPCk0InKzQ+AESRRpDCkEIARI9IjsKOQosEioIARICCAYSAggBEg4aDAgYMggKBgjijtGxAhICCAESChoICBgyBAoCCAESCQiJATIECgIIAQpKCAISRhpECkIIhIu9UBI7GjkKEAgCEgwaCgoICAESBBICCBEKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAISmQoilgoKkwoKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICBLqCRrnCQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAgKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAorCAQSJwgGMiMKIQofY2hhcHRlcl92aWRlb19hY3Rpb25fYnV0dG9uX2tleQrfAQgCEtoBGtcBCnYIhIu9UBJvGm0KEAgDEgwaCgoICAESBBICCB4KEAgCEgwaCgoICAESBBICCB4KDQgREgkIjAEyBAoCCAIKOAgBEjQaMgoXCAESExoRCg8IARILCB8yBwoFDQAAAAAKFwgEEhMaEQoPCAESCwgfMgcKBQ0AAAAACl0IlZe9UBJWGlQKUggGEk4aTApKCJCs3JIBEkIaQAo0CAESMFIuCAESKkooCAESCAgYMgQKAggAGhpSGAgCEhQSEggDEgIICBIGCP/C7NsBEgIIBAoICAMSBBICCCASqAgapQgK5QcIARLgBxrdBwraBwi5rb1QEtIHGs8HCl0IAxJZGlcKVQiymYRSEk4aTApKCAESRggGMkIKQAo+ZW5nYWdlbWVudF9wYW5lbF9sYXJnZV9wbGF5ZXJfY29udHJvbHMuZW1sLWZlfGVhYTZlMDVjOTJlNmVlNzgKjwEIBRKKARqHAQqEAQjIj6n1ARJ8GnoKDAgFEggSBggDEgIIAwoMCAISCBIGCAESAggECjwIAxI4IjYKNAooSiYIARIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIIEgYIARICCAYKEAgEEgwSCggBEgYI/93C4AEKDAgHEggSBggBEgIIAwrbBQgGEtYFGtMFCr8DCPfC8FkStwMatAMKEAgCEgwIGDIICgYIyI+p9QEKnwMIARKaAzqXAwp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAMKEAgDEgw6CgoICBgyBAoCCAMKDQgGEgkIggEyBAoCCAIKkAEijQEKigEKO0o5CAYSKwgYUicIAxIjCAYyHwodChsveW91dHViZS9hcHAvcGxheWVyX292ZXJsYXkaCAgYMgQKAggAEksaSQonCAESIwgGMh8KHQobL3lvdXR1YmUvYXBwL3BsYXllcl9vdmVybGF5CgwIAhIICBgyBAoCCAQKEAgDEgw6CgoICBgyBAoCCAQKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCMiPqfUBCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCMiPqfUBCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggDCjsIAhI3GjUKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/ChcIlZe9UBIQGg4KDAgHEggIETIECgIIABKlLxqiLwoRCAESDRoLCgkIp5TcSxICGgAKlwEIAhKSARqPAQp0CISLvVASbRprCgwIChIICEYyBAoCCAEKDAgLEggIRzIECgIIBQoMCAwSCAhJMgQKAggCCg0IExIJCJEBMgQKAggBCg8IDRILCB8yBwoFDQAAgD4KHwgJEhsaGQoXCAcSExoRCg8IARILCB8yBwoFDQAAwEEKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACvItCAMS7S1a6i0IARKZByKWBwqTBwokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggNEuoGGucGChEIARINGgsKCQinlNxLEgIaAApVCAISURpPCk0IhIu9UBJGGkQKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCB8KEAgCEgwaCgoICAESBBICCB8KDAgMEggISTIECgIIBAr6BQgDEvUFWvIFCAES7QUa6gUK5wUIARLiBRrfBQrcBQi5rb1QEtQFGtEFCkYIAxJCGkAKPgiymYRSEjcaNQozCAESLwgGMisKKQonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5CjwIBRI4GjYKNAjEosiCARIsGioKDAgKEggSBggDEgIIDQoMCAMSCBIGCAESAggECgwIBhIIEgYIARICCAMKyAQIBhLDBBrABAqsAgj3wvBZEqQCGqECChAIAhIMCBgyCAoGCMSiyIIBCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBgoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICQoQCAMSDDoKCggIGDIECgIICQoNCAYSCQiCATIECgIIAgqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgjEosiCAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAYKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgjEosiCAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICRKvCRqsCQrRBwgBEswHGskHCsYHCLmtvVASvgcauwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKdggFEnIacApuCLr3oK0BEmYaZAoQCAUSDBoKCggIEBIEEgIIQgo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAESCBIGCAESAggECgwICxIIEgYIARICCAMK9QUIBhLwBRrtBQrZAwj3wvBZEtEDGs4DChAIAhIMCBgyCAoGCLr3oK0BCrkDCAEStAM6sQMKqgEipwEKpAEKSEpGCAYSOAgYUjQIAxIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5GggIGDIECgIIABJYGlYKNAgBEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgCEggIGDIECgIIBgoQCAMSDDoKCggIGDIECgIIBgp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAgKEAgDEgw6CgoICBgyBAoCCAgKDQgGEgkIggEyBAoCCAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCLr3oK0BCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCLr3oK0BCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggICjUIBBIxCAYyLQorCilhdWRpb190b2dnbGVfb25seV92aWRlb19hY3Rpb25fYnV0dG9uX2tleQqeAQgCEpkBGpYBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAIAhIMGgoKCAgBEgQSAggeCkkIlZe9UBJCGkAKPggGEjoaOAo2CJCs3JIBEi4aLAogCAESHFoaCAISClIICAESBBICCDYSClIICAESBBICCDcKCAgDEgQSAgggEugJIuUJCuIJCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCBMSuQkatgkK1QcIARLQBxrNBwrKBwi5rb1QEsIHGr8HCkkIAxJFGkMKQQiymYRSEjoaOAo2CAESMggGMi4KLAoqdmlkZW9fYWN0aW9uX2J1dHRvbi5lbWwtZmV8YTk2ZWNjYjY3ODZlYTMzCnoIBRJ2GnQKcgi696CtARJqGmgKFAgFEhAaDgoMCBASCBIGCAMSAggTCgwIARIIEgYIARICCAQKNAgHEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgLEggSBggBEgIIAwr1BQgGEvAFGu0FCtkDCPfC8FkS0QMazgMKEAgCEgwIGDIICgYIuvegrQEKuQMIARK0AzqxAwqqASKnAQqkAQpISkYIBhI4CBhSNAgDEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkaCAgYMgQKAggAElgaVgo0CAESMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAISCAgYMgQKAggGChAIAxIMOgoKCAgYMgQKAggGCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICAoQCAMSDDoKCggIGDIECgIICAoNCAYSCQiCATIECgIIAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggLCgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKkAEIlf6buAEShwEahAEKEAgCEgwIGDIICgYIuvegrQEKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggLCgwIGDIICgYIy6XvpwEKfAiW/pu4ARJ0GnIKEAgCEgwIGDIICgYIuvegrQEKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAgKJwgEEiMIBjIfCh0KG2Fza192aWRlb19hY3Rpb25fYnV0dG9uX2tleQqyAQgCEq0BGqoBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAIAhIMGgoKCAgBEgQSAggeCl0IlZe9UBJWGlQKUggGEk4aTApKCJCs3JIBEkIaQAo0CAESMFIuCAESKkooCAESCAgYMgQKAggAGhpSGAgCEhQSEggDEgIIExIGCP/C7NsBEgIIBAoICAMSBBICCCAS7gki6wkK6AkKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICRK/CRq8CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAkKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAotCAQSKQgGMiUKIwohdmFyaXNwZWVkX3ZpZGVvX2FjdGlvbl9idXR0b25fa2V5CrIBCAISrQEaqgEKSQiEi71QEkIaQAoICA4SBBICCEUKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCEcKEAgCEgwaCgoICAESBBICCB4KXQiVl71QElYaVApSCAYSThpMCkoIkKzckgESQhpACjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggJEgYI/8Ls2wESAggECggIAxIEEgIIIBK7CRq4CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAcKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAopCAQSJQgGMiEKHwodcXVldWVfdmlkZW9fYWN0aW9uX2J1dHRvbl9rZXkKsgEIAhKtARqqAQpJCISLvVASQhpACggIDhIEEgIIRQoQCAQSDBoKCggIARIEEgIIRgoQCAMSDBoKCggIARIEEgIIRwoQCAISDBoKCggIARIEEgIIHgpdCJWXvVASVhpUClIIBhJOGkwKSgiQrNySARJCGkAKNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAcSBgj/wuzbARICCAQKCAgDEgQSAgggEhMIAxgEIg0SCwgBEgIIARIDCJUSEjkIBBAGGAQiMQgGMi0KKwopL3lvdXR1YmUvYXBwL29uX3RoZV9nb19tZW51X3RyaWdnZXJfc3RhdGUSNwgFEAYYBCIvCAYyKwopCicveW91dHViZS9hcHAvb25fdGhlX2dvX2F1ZGlvX29ubHlfc3RhdGUSQAgGEAsYBCI4GjYKNAjWlelQEi0aKwopCLXhn48BEiEaHwodCAISGRoXChUIAxIRCAYyDQoLCglvbi10aGUtZ28SJggHEBEYBCIeShwIARIOCBASCggBEgIIBRICCAUaCAgQMgQKAggAEiYICBARGAQiHkocCAESDggQEgoIARICCAUSAggFGggIEDIECgIIARImCAkQERgEIh5KHAgBEg4IEhIKCAESAggFEgIIBhoICBIyBAoCCAESVAgKEBEYBCJMWkoIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIBBJUCAsQERgEIkxaSggDEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggBEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggCEhgIDBARGAQiEFoOCAISBBICCAsSBBICCAgSZwgNEBEYBCJfIl0KUQorEikIARICCAYSAggBEg0aCwgYMgcKBQjd5bR7EgIIARIKGggIGDIECgIIChIiSiAIARISCB0SDggBEgIIBRICCAoSAggDGggIHTIECgIIAxIICBEyBAoCCAASGAgOEB8YBCIQEg4IARICCAUSAggEEgIIAhIyCA8QERgEIipKKAgEEhIIHxIOCAESBgj+3cLgARICCAEaEBIOCAESBgj+3cLgARICCAMSNwgQEBEYBCIvEi0IARICCAYSAggBEg0aCwgYMgcKBQjdrbJ1EgIIARIOGgwIGDIICgYInKzQ+AESEwgREB8YBCILCB8yBwoFDQAANEISEwgSEB8YBCILCB8yBwoFDQAAcEESWwgTEB8YBCJTIlEKSQokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggIEiEIH1odCAQSDQgGMgkKBwoFYSBiICsSBBICCBESBBICCBISBBICCBESLAgUEB8YBCIkIiIKEwoEEgIICRILCB8yBwoFDQAASEMSCwgfMgcKBQ0AAIJDEhMIFRAfGAQiCwgfMgcKBQ0AAFBAEkgIFhAfGAQiQAgfWjwIBBIPCAYyCwoJCgdhIGIgbWF4EiEIH1odCAQSDQgGMgkKBwoFYSBiIC8SBBICCA4SBBICCBUSBBICCBQSNwgXEB8YBCIvCB9aKwgEEg8IBjILCgkKB2EgYiBtYXgSEBIOCAESBgj+3cLgARICCAESBBICCBYSEwgYEB8YBCILCB8yBwoFDQAAcEISygEIGRAfGAQiwQEIH1q8AQgEEg8IBjILCgkKB2EgYiBtYXgSoAEIH1qbAQgEEg0IBjIJCgcKBWEgYiAtEoEBCB9afQgEEg0IBjIJCgcKBWEgYiAtEhASDggBEgIIBRICCAQSAggCElgIH1pUCAQSDQgGMgkKBwoFYSBiICoSLwgfWisIBBINCAYyCQoHCgVhIGIgLxILCB8yBwoFDQAAEEESCwgfMgcKBQ0AAIBBEhASDggBEgIIBRICCAQSAggBEgQSAggYEgQSAggUEiYIGhARGAQiHkocCAQSEggfEg4IARIGCP7dwuABEgIIARoEEgIIFBJECBsQERgEIjxaOggCEhASDggBEgYI/93C4AESAggWEiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCA8SRAgcEBEYBCI8WjoIAhIQEg4IARIGCP/dwuABEgIIGBIkUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggQEhwIHRAfGAQiFBISCAESAggEEgIIBBICCAESAggBEhMIHhAfGAQiCwgfMgcKBQ0AAChCEhMIHxAfGAQiCwgfMgcKBQ0AAIhCEhAIIBAlGAQiCAglMgQKAggVEhMIIRAfGAQiCwgfMgcKBQ2BleM/Eh8IIhARGAQiFxIVCAESAggDEgMI/gcSAggfEgQIk4seEhMIIxAfGAQiCwgfMgcKBQ1mZqY/EjwIJBAfGAQiNAgfWjAIBBINCAYyCQoHCgVhIGIgKhIQEg4IARIGCP7dwuABEgIIAxILCB8yBwoFDQAAYD8SPAglEB8YBCI0CB9aMAgEEg0IBjIJCgcKBWEgYiAqEhASDggBEgYI/t3C4AESAggDEgsIHzIHCgUNAAAAPxITCCYQHxgEIgsIHzIHCgUNAADSQxI1CCcQHxgEIi0IH1opCAQSDQgGMgkKBwoFYSBiIC0SEBIOCAESAggFEgIIBBICCAISBBICCBgSNwgoEB8YBCIvCB9aKwgEEg8IBjILCgkKB2EgYiBtaW4SEBIOCAESBgj+3cLgARICCAESBBICCCcSTwgpEB8YBCJHCB9aQwgEEg8IBjILCgkKB2EgYiBtYXgSIQgfWh0IBBINCAYyCQoHCgVhIGIgLRIEEgIIKBIEEgIIJhILCB8yBwoFDQAAAAASKQgqEB8YBCIhCB9aHQgEEg0IBjIJCgcKBWEgYiAqEgQSAggpEgQSAgghEisIKxAfGAQiIwgfWh8IBBIPCAYyCwoJCgdhIGIgbWluEgQSAggkEgQSAggqEn0ILBAfGAQidSJzCmQKP1o9CAISJVojCAISBBICCCISGUoXCAYSBggfEgIIJBoLCB8yBwoFDQAAAAASEkoQCAQSBggfEgIIKxoEEgIIJBIhCB9aHQgEEg0IBjIJCgcKBWEgYiAvEgQSAggrEgQSAggkEgsIHzIHCgUNAACAPxKcAQgtEBEYBCKTASKQAQpHCgQSAggiEj9aPQgCEiVKIwgGEhIIHxIOCAESBgj+3cLgARICCAMaCwgfMgcKBQ0AAAAAEhJKEAgHEgYIHxICCCsaBBICCCUSRUpDCAQSLQgfWikIBBINCAYyCQoHCgVhIGIgKhIQEg4IARIGCP7dwuABEgIIAxIEEgIIIxoQEg4IARIGCP7dwuABEgIIARJSCC4QERgEIkoiSApACiwSKggBEgIIBhICCAESDhoMCBgyCAoGCN2ki6kBEgIIARIKGggIGDIECgIICBIQEg4IARIGCP7dwuABEgIICBIEEgIILRIkCC8QERgEIhxaGggCEhBaDggCEgQSAggtEgQSAgguEgQSAggKEiQIMBgEIh4aHAoMCAESCAgqMgQKAggCCgwIAhIICCsyBAoCCAISJAgxGAQiHhocCgwIARIICCoyBAoCCAMKDAgCEggIKzIECgIIAxJFCDIQCxgEIj0aOwo5CICrn1ESMhowCggIARIEEgIIBAokCAISIFIeCAQSGhoYCggIARIEEgIIBAoMCAISCAgRMgQKAggAEkUIMxALGAQiPRo7CjkIgKufURIyGjAKCAgBEgQSAggFCiQIAhIgUh4IBBIaGhgKCAgBEgQSAggFCgwIAhIICBEyBAoCCAASdAg0EAsYBCJsGmoKaAjgqp9REmEaXwpdCAESWVpXCAESFBISCAMSAggGEgYI/8Ls2wESAggEEj0aOwo5CICrn1ESMhowCggIARIEEgIIBQokCAISIFIeCAQSGhoYCggIARIEEgIIBQoMCAISCAgRMgQKAggBEjsINRALGAQiMxoxCi8I4KqfURIoGiYKJAgBEiBaHggBEhQSEggDEgIIDBIGCP/C7NsBEgIIBBIEEgIIMxJsCDYQERgEImRaYggDEiZKJAgBEhYIMRISCAMSAggGEgYI/8Ls2wESAggOGggIMTIECgIIAxI2UjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggGEgYI/8Ls2wESAggEEmwINxARGAQiZFpiCAMSJkokCAESFggxEhIIAxICCAwSBgj/wuzbARICCA4aCAgxMgQKAggDEjZSNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAwSBgj/wuzbARICCAQSBAg4GAMSBgg5EDIYAxIGCDoQMBgDEgYIOxAyGAMSagg8GAQiZCJiClYKClIICAESBBICCDYSSEJGCDgSCBIGCAMSAggGGjYaNAoyCP/C7NsBEioIMEImCDoSEBIOCAMSAggGEgYI/8Ls2wEaDhoMCgoIBBIGCAsSAgg0IDsgORIIEgYIAxICCAYSBAg9GAMSBgg+EDIYAxIGCD8QMBgDEgYIQBAyGAMSaghBGAQiZCJiClYKClIICAESBBICCDcSSEJGCD0SCBIGCAMSAggMGjYaNAoyCP/C7NsBEioIMEImCD8SEBIOCAMSAggMEgYI/8Ls2wEaDhoMCgoIBBIGCAsSAgg1IEAgPhIIEgYIAxICCAwSkAEIQhgEIokBIoYBCmQKBBICCAwSXCJaClIKSlpICAISLVIrCAESJ0olCAESCAgYMgQKAggAGhdSFQgCEhESDwgBEgIIARIDCJUSEgIIEhIVEhMIARICCAESAwiVEhICCBISAggCEgQSAghBEgQSAgg8Eh4iHAoQCgQSAgguEggSBggDEgIIDBIIEgYIAxICCAYScghDEAsYBCJqImgKZgoVEhMIARICCAESAwiVEhICCA4SAggCEk0aSwpJCOCqn1ESQhpACj4IARI6WjgIARIcIhoKGAoQWg4IAxIEEgIICxIEEgIIDRIEEgIIBhIQIg4KDAoEEgIIDBIEEgIIMxIEEgIIMhIfCEQQERgEIhcSFQgBEgIIAxIDCP4HEgIIHxIECOnTHRIfCEUQHxgEIhciFQoTCgQSAghEEgsIHzIHCgUNAACAPxIYCEYQHxgEIhAiDgoMCgQSAghEEgQSAggeEh4IRxAfGAQiFiIUCgwKBBICCEQSBBICCB8SBBICCB4SBAhIGAMSBghJEBgYAxIGCEoQGBgDGIz3tbWrvsOEkgEg3bXTitvZo774ASonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5Kj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OCoqdmlkZW9fYWN0aW9uX2J1dHRvbi5lbWwtZmV8YTk2ZWNjYjY3ODZlYTMzKh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZioQMzkwOTFlNTExOGZlZDNjYSoQODlkZmM4ZWNlNzI0ODY1OCoQZGNlNWIzYWFmYjY0NGQxNjAB";
+
+  const textEncoder = new TextEncoder();
+  const utf8 = new TextDecoder("utf-8", {
+    fatal: true
+  });
+  const schema = {
+    BrowseContent: [
+      [58173949, "singleColumnResultsRenderer", "SingleColumnResultsRenderer"],
+      [153515154, "elementRenderer", "ElementRenderer"],
+      [49399797, "sectionListRenderer", "SectionListRenderer"],
+    ],
+    SingleColumnResultsRenderer: [
+      [1, "tabs", "BrowseTabSupportedRenderer", true]
+    ],
+    BrowseTabSupportedRenderer: [
+      [58174010, "tabRenderer", "TabRenderer"]
+    ],
+    TabRenderer: [
+      [1, "endpoint", "TabEndpoint"],
+      [4, "content", "BrowseContent"],
+    ],
+    TabEndpoint: [
+      [48687626, "browse", "TabBrowseEndpoint"]
+    ],
+    TabBrowseEndpoint: [
+      [3, "params", "string"]
+    ],
+    ElementRenderer: [
+      [172660663, "videoRendererContent", "VideoRendererContent"]
+    ],
+    VideoRendererContent: [
+      [1, "richItemContents", "VideoInfo", true],
+      [2, "renderInfo", "RenderInfo"],
+    ],
+    VideoInfo: [
+      [168777401, "videoContext", "VideoContext"]
+    ],
+    VideoContext: [
+      [3, "layout", "ElementLayout"],
+      [5, "videoContent", "VideoContent"],
+    ],
+    ElementLayout: [
+      [172035250, "layoutRender", "LayoutRender"]
+    ],
+    VideoContent: [
+      [413471385, "element", "ElementModel"],
+      [512694658, "smartSkipButton", "SmartSkipButton"],
+      [232954548, "videoLockup", "VideoLockup"],
+      [454362329, "sponsoredVideo", "bytes"],
+      [491441836, "sponsoredDisplay", "bytes"],
+    ],
+    ElementModel: [
+      [1, "data", "ElementData"]
+    ],
+    ElementData: [
+      [1829, "shoppingShelf", "bytes"]
+    ],
+    SmartSkipButton: [
+      [1, "actions", "SmartSkipActions"],
+      [13, "controller", "SmartSkipController"],
+      [17, "displayLimit", "uint"],
+    ],
+    SmartSkipActions: [
+      [3, "items", "SmartSkipAction", true]
+    ],
+    SmartSkipAction: [
+      [9, "displayLimit", "uint"]
+    ],
+    SmartSkipController: [
+      [7, "promotionMode", "bool"]
+    ],
+    VideoLockup: [
+      [33, "attachments", "Attachment", true],
+      [34, "attachmentStateKey", "bytes"],
+    ],
+    Attachment: [
+      [9, "products", "bytes", true]
+    ],
+    RenderInfo: [
+      [183314536, "layoutRender", "LayoutRender"]
+    ],
+    LayoutRender: [
+      [1, "eml", "string"]
+    ],
+    SectionListRenderer: [
+      [1, "sectionListSupportedRenderers", "SectionListSupportedRenderer", true],
+      [32, "promotedContents", "bytes", true],
+    ],
+    SectionListSupportedRenderer: [
+      [50195462, "itemSectionRenderer", "ItemSectionRenderer"],
+      [51845067, "shelfRenderer", "ShelfRenderer"],
+    ],
+    ItemSectionRenderer: [
+      [1, "richItemContents", "RichItemContent", true]
+    ],
+    RichItemContent: [
+      [153515154, "videoWithContextRenderer", "ElementRenderer"]
+    ],
+    ShelfRenderer: [
+      [5, "richSectionContent", "RichSectionContent"]
+    ],
+    RichSectionContent: [
+      [51431404, "reelShelfRenderer", "ReelShelfRenderer"]
+    ],
+    ReelShelfRenderer: [
+      [1, "richItemContents", "RichItemContent", true]
+    ],
+    Next: [
+      [7, "content", "NextContent"],
+      [8, "onResponseReceivedAction", "BrowseContent"],
+      [14, "playerOverlays", "PlayerOverlays"],
+      [25, "engagementPanels", "EngagementPanel", true],
+      [777, "frameworkUpdates", "bytes"],
+    ],
+    EngagementPanel: [
+      [138681066, "renderer", "EngagementPanelRenderer"]
+    ],
+    EngagementPanelRenderer: [
+      [3, "content", "BrowseContent"]
+    ],
+    NextContent: [
+      [51779735, "nextResult", "NextResult"]
+    ],
+    NextResult: [
+      [1, "content", "BrowseContent"]
+    ],
+    PlayerOverlays: [
+      [78882851, "renderer", "PlayerOverlayRenderer"]
+    ],
+    PlayerOverlayRenderer: [
+      [2, "overflowMenu", "bytes"],
+      [3, "related", "RelatedOverlay"],
+      [42, "overlayCollections", "OverlayCollection", true],
+    ],
+    OverlayCollection: [
+      [401855120, "renderer", "OverlayCollectionRenderer"]
+    ],
+    OverlayCollectionRenderer: [
+      [2, "overlays", "OverlayItem", true]
+    ],
+    OverlayItem: [
+      [401855122, "content", "OverlayContent"]
+    ],
+    OverlayContent: [
+      [1, "item", "RichItemContent"]
+    ],
+    RelatedOverlay: [
+      [29209665, "contents", "RelatedOverlayContents"]
+    ],
+    RelatedOverlayContents: [
+      [2, "contents", "RichItemContent", true]
+    ],
+    Player: [
+      [15, "playerConfig", "PlayerConfig"],
+      [60, "overlayCollections", "OverlayCollection", true],
+      [61, "paidPromotion", "bytes"],
+      [7, "adPlacements", "bytes", true],
+      [2, "playabilityStatus", "PlayabilityStatus"],
+      [9, "playbackTracking", "PlaybackTracking"],
+      [68, "adSlots", "bytes", true],
+    ],
+    PlayerConfig: [
+      [1, "granularVariableSpeedConfig", "PlaybackSpeedConfig"]
+    ],
+    PlaybackSpeedConfig: [
+      [1, "minimumPlaybackRate", "uint"],
+      [2, "maximumPlaybackRate", "uint"],
+    ],
+    PlayabilityStatus: [
+      [21, "pictureInPictureRender", "PictureInPictureSupportedRenderer"],
+      [11, "backgroundPlayerRender", "BackgroundSupportedRenderer"],
+    ],
+    PictureInPictureSupportedRenderer: [
+      [151635310, "pictureInPictureAbility", "PictureInPictureAbility"]
+    ],
+    PictureInPictureAbility: [
+      [1, "active", "bool"],
+      [4, "f4", "uint"],
+      [6, "f6", "uint"],
+      [8, "f8", "uint"],
+    ],
+    BackgroundSupportedRenderer: [
+      [64657230, "backgroundAbility", "BackgroundAbility"]
+    ],
+    BackgroundAbility: [
+      [1, "active", "bool"]
+    ],
+    PlaybackTracking: [
+      [18, "pageadViewthroughconversion", "bytes"]
+    ],
+    WatchContent: [
+      [2, "player", "Player"],
+      [3, "next", "Next"],
+    ],
+    EncryptedResponsePart: [
+      [1, "encryptedContent", "bytes"],
+      [2, "hmac", "bytes"],
+      [3, "iv", "bytes"],
+      [4, "compressionAlgorithm", "uint"],
+    ],
+    OnesieInnertubeResponse: [
+      [4, "contents", "WatchContent", true]
+    ],
+  };
+  const contentTypes = new Set([
+    "BrowseContent",
+    "BrowseTabSupportedRenderer",
+    "ElementRenderer",
+    "EngagementPanel",
+    "EngagementPanelRenderer",
+    "ItemSectionRenderer",
+    "Next",
+    "NextContent",
+    "NextResult",
+    "OnesieInnertubeResponse",
+    "OverlayCollection",
+    "OverlayCollectionRenderer",
+    "OverlayContent",
+    "OverlayItem",
+    "Player",
+    "PlayerOverlayRenderer",
+    "PlayerOverlays",
+    "ReelShelfRenderer",
+    "RelatedOverlay",
+    "RelatedOverlayContents",
+    "RichItemContent",
+    "RichSectionContent",
+    "SectionListRenderer",
+    "SectionListSupportedRenderer",
+    "ShelfRenderer",
+    "SingleColumnResultsRenderer",
+    "TabRenderer",
+    "VideoContent",
+    "VideoContext",
+    "VideoInfo",
+    "VideoLockup",
+    "VideoRendererContent",
+    "WatchContent",
+  ]);
+
+  const CONFIG_KEY = "YouTubeConfig";
+  const QUALITY_KEY = "YouTubeQuality";
+
+  function readConfig(key = CONFIG_KEY, limit = Infinity) {
+    // Propagate read errors; do not treat them as empty config.
+    const stored = $persistentStore.read(key);
+    if (typeof stored === "string" && stored.length > limit) return {};
+    try {
+      const value = JSON.parse(stored || "{}");
+      return value && typeof value === "object" && !Array.isArray(value) ? value : {};
+    } catch {
+      return {};
+    }
+  }
+
+  function writeConfig(config) {
+    return $persistentStore.write(JSON.stringify(config), CONFIG_KEY);
+  }
+
+  function concatBytes(chunks) {
+    const result = new Uint8Array(chunks.reduce((n, b) => n + b.length, 0));
+    let offset = 0;
+    for (const bytes of chunks) {
+      result.set(bytes, offset);
+      offset += bytes.length;
+    }
+    return result;
+  }
+
+  function sameBytes(a, b) {
+    return a === b || (a.length === b.length && a.every((value, i) => value === b[i]));
+  }
+
+  function varint(value) {
+    const bytes = [];
+    do {
+      bytes.push((value % 128) | (value > 127 ? 128 : 0));
+      value = Math.floor(value / 128);
+    } while (value);
+    return new Uint8Array(bytes);
+  }
+
+  function wireFields(bytes) {
+    const fields = [];
+    let offset = 0;
+
+    function read() {
+      let value = 0,
+        scale = 1;
+      for (let i = 0; i < 5; i++) {
+        if (offset >= bytes.length) throw new Error("Truncated protobuf varint");
+        const byte = bytes[offset++];
+        value += (byte & 127) * scale;
+        if (!(byte & 128)) {
+          if (value > 0xffffffff) throw new Error("Protobuf length/tag overflow");
+          return value;
+        }
+        scale *= 128;
+      }
+      throw new Error("Invalid protobuf varint");
+    }
+    while (offset < bytes.length) {
+      const start = offset,
+        tag = read(),
+        no = Math.floor(tag / 8),
+        wire = tag % 8;
+      if (!no) throw new Error("Invalid protobuf field");
+      let payloadStart = offset;
+      if (wire === 2) {
+        const length = read();
+        payloadStart = offset;
+        offset += length;
+      } else if (wire === 1) offset += 8;
+      else if (wire === 5) offset += 4;
+      else if (wire === 0) {
+        let count = 0,
+          byte;
+        do {
+          if (offset >= bytes.length || count++ === 10) throw new Error("Invalid protobuf integer");
+          byte = bytes[offset++];
+          if (count === 10 && byte > 1) throw new Error("Protobuf integer overflow");
+        } while (byte & 128);
+      } else throw new Error("Unsupported protobuf wire type " + wire);
+      if (offset > bytes.length) throw new Error("Truncated protobuf field");
+      fields.push({
+        no,
+        wire,
+        data: bytes.subarray(payloadStart, offset),
+        raw: bytes.subarray(start, offset),
+      });
+    }
+    return fields;
+  }
+
+  function readInteger(bytes) {
+    let value = 0,
+      scale = 1;
+    for (const byte of bytes) {
+      value += (byte & 127) * scale;
+      scale *= 128;
+    }
+    return value;
+  }
+
+  function readOptions(defaults = {}) {
+    return {
+      ...defaults,
+      ...parseArguments()
+    };
+  }
+  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
+  function parseArguments() {
+    if (typeof $argument === "string") {
+      if (!$argument || $argument.includes("{{{")) return {};
+      try {
+        return coerceValues(JSON.parse($argument));
+      } catch {
+        return {};
+      }
+    }
+    if ($argument && typeof $argument === "object") return coerceValues({
+      ...$argument
+    });
+    return {};
+  }
+  // Loon passes every value as a string; "false" must not stay truthy.
+  function coerceValues(values) {
+    const result = {};
+    for (const [key, value] of Object.entries(values)) {
+      if (typeof value !== "string") {
+        result[key] = value;
+        continue;
+      }
+      const text = value.trim().toLowerCase();
+      if (text === "true") result[key] = true;
+      else if (text === "false") result[key] = false;
+      else if (text !== "" && !Number.isNaN(Number(text))) result[key] = Number(text);
+      else result[key] = value;
+    }
+    return result;
+  }
+
+  function platformKey(request) {
+    return Object.entries(request.headers ?? {}).some(
+        ([name, value]) => name.toLowerCase() === "user-agent" && /music/i.test(value),
+      ) ?
+      "youtubeMusic" :
+      "youtube";
+  }
+
+  function keyCandidates(stored) {
+    if (!stored) return [];
+    return [stored, ...(Array.isArray(stored.previous) ? stored.previous.slice(0, 3) : [])].filter(
+      (pair) =>
+      pair &&
+      typeof pair.clientKey === "string" &&
+      typeof pair.encryptKey === "string" &&
+      pair.clientKey.length > 0 &&
+      pair.clientKey.length <= 5500 &&
+      pair.encryptKey.length > 0 &&
+      pair.encryptKey.length <= 5500,
+    );
+  }
+
+  function clearKeys(platform, expected) {
+    if (platform === undefined || expected === undefined) return;
+    const config = readConfig();
+    if (!Object.hasOwn(config, platform)) return;
+    if (JSON.stringify(config[platform]) === JSON.stringify(expected)) {
+      delete config[platform];
+      return writeConfig(config);
+    }
+  }
+
+  function numberValue(bytes) {
+    const value = readInteger(bytes);
+    if (!Number.isSafeInteger(value)) throw new Error("Unsafe decoded integer");
+    return value;
+  }
+
+  function decodeBase64(value) {
+    const normalized = value.replace(/[-_\s=]/g, (character) => (character === "-" ? "+" : character === "_" ? "/" : ""));
+    // Validate the final character even when its six bits are ignored.
+    const partial = normalized.length % 4 === 1;
+    const bytes = Uint8Array.fromBase64(partial ? normalized + "A" : normalized);
+    return partial ? bytes.subarray(0, -1) : bytes;
+  }
+
+  const QUALITY_LIMIT = 64 * 1024;
+
+  function validQuality(value) {
+    const record = value;
+    return !!(
+      record &&
+      typeof record === "object" &&
+      !Array.isArray(record) &&
+      Number.isInteger(record.height) &&
+      record.height > 0 &&
+      record.height <= 0x7fffffff &&
+      Array.isArray(record.itags) &&
+      record.itags.length > 0 &&
+      record.itags.length <= 256 &&
+      record.itags.every((itag) => Number.isInteger(itag) && itag > 0 && itag <= 0xffffffff) &&
+      new Set(record.itags).size === record.itags.length &&
+      (record.premiumItags === undefined ||
+        (Array.isArray(record.premiumItags) &&
+          record.premiumItags.length <= record.itags.length &&
+          new Set(record.premiumItags).size === record.premiumItags.length &&
+          record.premiumItags.every((itag) => record.itags.includes(itag))))
+    );
+  }
+
+  function sameQuality(a, b) {
+    return (
+      a !== undefined &&
+      a.height === b.height &&
+      a.itags.length === b.itags.length &&
+      b.itags.every((itag) => a.itags.includes(itag)) &&
+      (a.premiumItags?.length ?? 0) === (b.premiumItags?.length ?? 0) &&
+      (b.premiumItags ?? []).every((itag) => a.premiumItags?.includes(itag))
+    );
+  }
+
+  function cacheQuality(players) {
+    if (!players.length) return;
+    const streams = players
+      .map((player) => unknownFields(player).find((field) => field.no === 4 && field.wire === 2)?.data)
+      .filter(Boolean);
+    if (!streams.length) return;
+    let stored;
+    try {
+      stored = readConfig(QUALITY_KEY, QUALITY_LIMIT);
+    } catch (error) {
+      console.log("YouTube quality read: " + error);
+      return;
+    }
+    const cache = Object.create(null);
+    let changed = false;
+    const keys = Object.keys(stored);
+    if (keys.length > 16) changed = true;
+    for (const id of keys.slice(-16)) {
+      const record = stored[id];
+      if (id.length > 256 || !validQuality(record)) {
+        changed = true;
+        continue;
+      }
+      cache[id] = {
+        height: record.height,
+        itags: record.itags
+      };
+      if (record.premiumItags?.length) cache[id].premiumItags = record.premiumItags;
+      if (Object.keys(record).length !== Object.keys(cache[id]).length) changed = true;
+    }
+    for (const stream of streams) {
+      try {
+        const fields = wireFields(stream);
+        const url = fields.find((field) => field.no === 15 && field.wire === 2);
+        const match = url && /[?&]id=([^&]+)/.exec(utf8.decode(url.data));
+        if (!match) continue;
+        const id = decodeURIComponent(match[1]),
+          quality = {
+            height: 0,
+            itags: []
+          };
+        if (id.length > 256) continue;
+        const itags = new Set();
+        let overflow = false;
+        for (const field of fields) {
+          if (field.no !== 3 || field.wire !== 2) continue;
+          const format = wireFields(field.data);
+          const mime = format.find((field) => field.no === 5 && field.wire === 2);
+          if (!mime || !utf8.decode(mime.data).startsWith("video/")) continue;
+          const value = (no) => {
+            const field = format.find((field) => field.no === no && field.wire === 0);
+            return field ? numberValue(field.data) : 0;
+          };
+          const height = Math.min(value(7), value(8)),
+            itag = value(1);
+          if (!itag || !height || height > 0x7fffffff || height < quality.height) continue;
+          if (height > quality.height) {
+            quality.height = height;
+            quality.itags = [];
+            delete quality.premiumItags;
+            itags.clear();
+            overflow = false;
+          }
+          if (overflow || itags.has(itag)) continue;
+          if (itags.size === 256) {
+            overflow = true;
+            continue;
+          }
+          itags.add(itag);
+          quality.itags.push(itag);
+          const label = format.find((field) => field.no === 26 && field.wire === 2);
+          if (label && /\bPremium\b/i.test(utf8.decode(label.data)))(quality.premiumItags ??= []).push(itag);
+        }
+        if (overflow || !validQuality(quality) || sameQuality(cache[id], quality)) continue;
+        delete cache[id];
+        cache[id] = quality;
+        changed = true;
+      } catch (error) {
+        console.log("YouTube quality metadata: " + error);
+      }
+    }
+    if (changed) {
+      const keys = Object.keys(cache);
+      for (const key of keys.slice(0, Math.max(0, keys.length - 16))) delete cache[key];
+      try {
+        let serialized = JSON.stringify(cache);
+        while (textEncoder.encode(serialized).length > QUALITY_LIMIT) {
+          delete cache[Object.keys(cache)[0]];
+          serialized = JSON.stringify(cache);
+        }
+        if (!$persistentStore.write(serialized, QUALITY_KEY)) console.log("YouTube quality write failed");
+      } catch (error) {
+        console.log("YouTube quality cache: " + error);
+      }
+    }
+  }
+
+  const AI_PANEL = textEncoder.encode("PAyouchat");
+  const AI_SUMMARY = textEncoder.encode("ai_summary_");
+
+  function aiPathMatches(bytes, path, target = AI_PANEL, prefix = false) {
+    if (!path.length) return prefix ? sameBytes(bytes.subarray(0, target.length), target) : sameBytes(bytes, target);
+    return wireFields(bytes).some(
+      (field) => field.no === path[0] && field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
+    );
+  }
+  const AI_CARD = [8, 2, 169495254, 138681778, 1];
+
+  function dropAiFields(bytes, no, path, target = AI_PANEL, prefix = false) {
+    return rewriteFields(bytes, no, (data) => (aiPathMatches(data, path, target, prefix) ? undefined : data));
+  }
+
+  function removeAiActionBar(bytes) {
+    return rewriteFields(bytes, 1, (button) =>
+      aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
+      undefined :
+      rewriteBinaryPath(button, [10, 37098], (menu) =>
+        dropAiFields(menu, 3, [489973921, 997, 3, 3, 169495254, 138681778, 1]),
+      ),
+    );
+  }
+
+  function removeAiQuickActions(bytes) {
+    return rewriteFields(bytes, 10, (button) => {
+      if (aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1])) return;
+      const primary = rewriteBinaryPath(button, [15, 37098], (menu) =>
+        dropAiFields(menu, 3, [461054335, 4, 169495254, 138681778, 1]),
+      );
+      return rewriteBinaryPath(primary, [6], (menu) => dropAiFields(menu, 3, [4, 16, 461054335, 4, 169495254, 138681778, 1]));
+    });
+  }
+
+  function carouselParts(bytes) {
+    const fields = wireFields(bytes);
+    const part = (no) => fields.filter((field) => field.no === no && field.wire === 2);
+    return {
+      fields,
+      headers: part(1),
+      cards: part(2)
+    };
+  }
+
+  function removeAiCarousel(bytes) {
+    return rewriteBinaryPath(bytes, [1], (carousel) => {
+      const {
+        fields,
+        headers,
+        cards
+      } = carouselParts(carousel);
+      // Keep header/card indices aligned (Comments vs Ask).
+      if (headers.length !== cards.length) return carousel;
+      const removed = new Set();
+      cards.forEach((card, index) => {
+        if (aiPathMatches(card.data, AI_CARD)) {
+          removed.add(card);
+          removed.add(headers[index]);
+        }
+      });
+      return removed.size ? concatBytes(fields.filter((field) => !removed.has(field)).map((field) => field.raw)) : carousel;
+    });
+  }
+
+  function isAiOnlyCarousel(object) {
+    try {
+      return unknownFields(object).some((field) => {
+        if (field.no !== 408379376 || field.wire !== 2) return false;
+        const bodies = wireFields(field.data).filter((field) => field.no === 1 && field.wire === 2);
+        if (bodies.length !== 1) return false;
+        const {
+          headers,
+          cards
+        } = carouselParts(bodies[0].data);
+        return cards.length > 0 && cards.length === headers.length && cards.every((card) => aiPathMatches(card.data, AI_CARD));
+      });
+    } catch {
+      return false;
+    }
+  }
+
+  function removeAiElement(bytes) {
+    return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
+      let result = rewriteFields(content, 386137609, removeAiQuickActions);
+      result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteFields(data, 2185, removeAiActionBar));
+      result = rewriteBinaryPath(result, [389155117, 17], removeAiActionBar);
+      return rewriteFields(result, 408379376, removeAiCarousel);
+    });
+  }
+
+  function removeAiSummary(bytes) {
+    const result = dropAiFields(bytes, 45, [], AI_SUMMARY, true);
+    // Remove summary updates; keep inline playback commands.
+    return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
+      dropAiFields(playback, 31, [1, 204158123, 194114827, 1], AI_SUMMARY, true),
+    );
+  }
+
+  function removeAi(object) {
+    let changed = false;
+    try {
+      const next = object;
+      if (next.engagementPanels?.length) {
+        const keep = next.engagementPanels.filter((panel) => {
+          const renderer = panel.renderer;
+          return (
+            !renderer ||
+            !unknownFields(renderer).some((field) => field.no === 1 && field.wire === 2 && sameBytes(field.data, AI_PANEL))
+          );
+        });
+        changed = setField(next, "engagementPanels", keep) || changed;
+        for (const panel of keep) {
+          if (!panel.renderer) continue;
+          changed =
+            rewriteUnknownField(panel.renderer, 10, (footer) =>
+              aiPathMatches(
+                footer,
+                [
+                  260791572, 1, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 2553, 997, 3, 3, 170382688, 1, 169495254,
+                  138681778, 1,
+                ],
+              ) ?
+              undefined :
+              footer,
+            ) || changed;
+        }
+      }
+      if (next.playerOverlays?.renderer)
+        changed = rewriteUnknownField(next.playerOverlays.renderer, 37, removeAiElement) || changed;
+      changed =
+        rewriteUnknownField(object, 216561405, (metadata) => rewriteBinaryPath(metadata, [1], removeAiElement)) || changed;
+      changed = rewriteUnknownField(object, 386137609, removeAiQuickActions) || changed;
+      changed = rewriteUnknownField(object, 408379376, removeAiCarousel) || changed;
+      const content = object;
+      if (content.element?.data) changed = rewriteUnknownField(content.element.data, 2185, removeAiActionBar) || changed;
+      if (content.videoLockup) changed = rewriteUnknownField(content.videoLockup, 18, removeAiSummary) || changed;
+      if (object.videoContent?.videoLockup)
+        changed =
+        rewriteUnknownField(object, 6, (bindings) =>
+          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)),
+        ) || changed;
+    } catch (error) {
+      console.log("YouTube AI controls: " + error);
+    }
+    return changed;
+  }
+
+  function bytesField(bytes, number, unique = false) {
+    let first;
+    for (const field of wireFields(bytes)) {
+      if (field.no !== number || field.wire !== 2) continue;
+      if (!unique) return field.data;
+      if (first) return;
+      first = field.data;
+    }
+    return first;
+  }
+  // Follow unique length-delimited fields; undefined if any hop is absent or repeated.
+  function binaryAt(bytes, path) {
+    let current = bytes;
+    for (const no of path) {
+      current = bytesField(current, no, true);
+      if (!current) return;
+    }
+    return current;
+  }
+
+  // Action schema: YouTube iOS 21.41.5 captures.
+  function nativeField(no, value) {
+    return encodeField([no, "", typeof value === "number" ? "uint" : typeof value === "string" ? "string" : "bytes"], value);
+  }
+
+  function nativePath(path, value) {
+    for (let i = path.length - 1; i >= 0; i--) value = nativeField(path[i], value);
+    return value;
+  }
+  const ON_THE_GO_ID = "on-the-go";
+  const ON_THE_GO_MENU_ID = "/youtube/app/player_overflow_menu/menu_item_on_the_go";
+  const MENU_MODEL_PATH = [153515154, 172660663, 1, 168777401, 5, 407694004];
+  const MENU_CONTEXT_PATH = [153515154, 172660663, 1, 168777401];
+
+  function panelIdentifier(panel) {
+    if (!panel.renderer) return;
+    const fields = unknownFields(panel.renderer);
+    const structured = fields.find((f) => f.no === 18 && f.wire === 2);
+    const id = (structured && binaryAt(structured.data, [3])) ?? fields.find((f) => f.no === 1 && f.wire === 2)?.data;
+    return id && utf8.decode(id);
+  }
+
+  function onTheGoAction() {
+    // Log, dismiss, set trigger, open panel. Template observes trigger.
+    const state = "/youtube/app/on_the_go_menu_trigger_state";
+    return nativeField(
+      170382688,
+      concatBytes([
+        nativePath([1, 241780379, 1], 1),
+        nativePath([1, 169495254, 423731020], new Uint8Array()),
+        nativePath(
+          [1, 169495254, 204158123, 170382688],
+          concatBytes([
+            nativePath(
+              [1, 170382720],
+              concatBytes([nativeField(1, state), nativeField(2, concatBytes([nativeField(1, state), nativeField(2, 1)]))]),
+            ),
+            nativePath([1, 169495254, 138681778, 10], concatBytes([nativeField(1, 1), nativeField(3, ON_THE_GO_ID)])),
+          ]),
+        ),
+      ]),
+    );
+  }
+
+  function onTheGoButton(icon, label, command, id) {
+    return nativeField(
+      461054335,
+      concatBytes([
+        nativeField(2, icon),
+        nativeField(4, command),
+        nativeField(5, label),
+        ...(id ? [nativeField(17, "id.player_controls." + id + ".button")] : [nativeField(28, 1), nativeField(29, 1)]),
+      ]),
+    );
+  }
+
+  function makeOnTheGoPanel(message, sourceItem, template, speedCommand) {
+    const nextResult = message.content?.nextResult;
+    if (!nextResult) return;
+    const raw = unknownFields(nextResult).find((f) => f.no === 4 && f.wire === 2);
+    const metadata = raw && binaryAt(raw.data, [61479009]);
+    const endpoint = unknownFields(message).find((f) => f.no === 9 && f.wire === 2);
+    const video = endpoint && binaryAt(endpoint.data, [48687757, 1]);
+    const metadataVideo = metadata && binaryAt(metadata, [17]);
+    const title = metadata && binaryAt(metadata, [1, 1, 1]);
+    const author = metadata && binaryAt(metadata, [10, 1, 1]);
+    const thumbnails = metadata && bytesField(metadata, 2, true);
+    if (
+      !video ||
+      !metadataVideo ||
+      !sameBytes(video, metadataVideo) ||
+      !/^[\w-]{11}$/.test(utf8.decode(video)) ||
+      !title ||
+      !thumbnails
+    )
+      return;
+    const context = binaryAt(sourceItem, MENU_CONTEXT_PATH);
+    const theme = context && binaryAt(context, [6, 386334485, 1, 1, 1]);
+    const capabilities = context && binaryAt(context, [6, 386334486, 1, 1]);
+    if (!theme || !capabilities) return;
+    const transport = [
+      [1, 6, 176991, "youtube_fill_experimental/skip_previous_24pt", "Previous video", "previous"],
+      [2, 4, 176993, "youtube_outline_experimental/skip10_back_24pt", "Rewind", "seek.backward"],
+      [3, 3, 176994, "youtube_outline_experimental/skip10_forward_24pt", "Fast forward", "seek.forward"],
+      [4, 5, 176988, "youtube_fill_experimental/skip_next_24pt", "Next video", "next"],
+    ];
+    const panelTarget = concatBytes([nativeField(1, 1), nativeField(3, ON_THE_GO_ID)]);
+    const thumbnailModel = concatBytes(
+      wireFields(thumbnails).map((field) => {
+        if (field.no !== 1 || field.wire !== 2) return field.raw;
+        return nativeField(
+          1,
+          concatBytes(
+            wireFields(field.data).map((part) =>
+              part.wire === 0 && (part.no === 2 || part.no === 3) ? nativeField(part.no + 2, numberValue(part.data)) : part.raw,
+            ),
+          ),
+        );
+      }),
+    );
+    const models = [
+      nativePath([1, 1], title),
+      ...(author ? [nativeField(2, author)] : []),
+      nativePath(
+        [3, 2329],
+        concatBytes([
+          ...transport.map(([no, action, ve, icon, label, id]) =>
+            nativeField(
+              no,
+              onTheGoButton(
+                icon,
+                label,
+                nativePath([169495254, 327511066], concatBytes([nativeField(1, action), nativeField(2, ve)])),
+                id,
+              ),
+            ),
+          ),
+          nativeField(5, "Play"),
+          nativeField(6, "Pause"),
+          nativeField(7, "Replay"),
+        ]),
+      ),
+      nativeField(5, thumbnailModel),
+      nativeField(
+        6,
+        onTheGoButton(
+          "youtube_outline_experimental/headset_24pt",
+          "Switch to audio mode",
+          nativePath([169495254, 300135747, 2], panelTarget),
+        ),
+      ),
+      nativeField(
+        12,
+        onTheGoButton(
+          "youtube_outline_experimental/video_24pt",
+          "Switch to video mode",
+          nativePath([169495254, 300413109, 2], panelTarget),
+        ),
+      ),
+    ];
+    if (speedCommand)
+      models.push(
+        nativeField(9, onTheGoButton("youtube_outline_experimental/speedometer_24pt", "Playback speed", speedCommand)),
+      );
+    const chapters = message.engagementPanels
+      .map(panelIdentifier)
+      .find(
+        (id) =>
+        id === "engagement-panel-macro-markers-auto-chapters" || id === "engagement-panel-macro-markers-description-chapters",
+      );
+    if (chapters)
+      models.push(
+        nativeField(
+          8,
+          onTheGoButton(
+            "youtube_outline_experimental/view_list_24pt",
+            "Chapters",
+            nativePath(
+              [169495254, 138681778],
+              concatBytes([
+                nativeField(3, ON_THE_GO_ID),
+                nativeField(10, concatBytes([nativeField(1, 1), nativeField(3, chapters)])),
+              ]),
+            ),
+          ),
+        ),
+      );
+    const subscriptions = [
+      nativeField(
+        1,
+        concatBytes([nativeField(1, "/youtube/app/engagement_panel"), nativeField(2, 470855422), nativeField(3, 470855422)]),
+      ),
+      nativeField(
+        1,
+        concatBytes([nativeField(1, "/youtube/app/player_overlay"), nativeField(2, 470855423), nativeField(3, 470855423)]),
+      ),
+      ...[
+        ["menu_trigger", 14],
+        ["audio_only", 18],
+      ].map(([name, no]) =>
+        nativeField(
+          1,
+          concatBytes([
+            nativeField(1, "/youtube/app/on_the_go_" + name + "_state"),
+            nativeField(3, 1),
+            nativeField(3, 2325),
+            nativeField(3, Number(no)),
+          ]),
+        ),
+      ),
+      nativeField(2, 413471385),
+    ];
+    const bindings = concatBytes([
+      nativeField(188490103, concatBytes(subscriptions)),
+      nativeField(212323971, concatBytes([nativeField(1, 413471385), nativeField(2, 5)])),
+      nativeField(
+        386334485,
+        concatBytes([nativeField(1, concatBytes([nativePath([1, 1], theme), nativeField(2, 4)])), nativeField(2, 413471385)]),
+      ),
+      nativeField(
+        386334486,
+        concatBytes([
+          nativeField(1, concatBytes([nativeField(1, capabilities), nativeField(2, 6)])),
+          nativeField(2, 413471385),
+        ]),
+      ),
+    ]);
+    return codec("EngagementPanel").fromBinary(
+      nativeField(
+        138681066,
+        concatBytes([
+          nativePath([2, 138681548, 1, 1, 1], "On-the-go"),
+          nativePath(
+            [3, 49399797, 1, 50195462, 1, 153515154, 172660663],
+            concatBytes([
+              nativePath(
+                [1, 168777401],
+                concatBytes([
+                  nativePath([3, 172035250, 1], template),
+                  nativePath([5, 413471385, 1, 2325], concatBytes(models)),
+                  nativeField(6, bindings),
+                ]),
+              ),
+              nativePath([2, 183314536, 1], template),
+            ]),
+          ),
+          nativeField(5, 282218),
+          nativeField(6, 1),
+          nativeField(15, 1),
+          nativeField(17, 3),
+          nativeField(18, panelTarget),
+          nativeField(20, 1),
+          nativeField(21, 2),
+          nativeField(21, 1),
+          nativeField(36, 2),
+        ]),
+      ),
+    );
+  }
+
+  function enableOnTheGo(message) {
+    const overlay = message.playerOverlays?.renderer;
+    if (!overlay?.overflowMenu || !Array.isArray(message.engagementPanels)) return false;
+    let panel = message.engagementPanels.find((p) => panelIdentifier(p) === ON_THE_GO_ID);
+    const menu = binaryAt(overlay.overflowMenu, [66439850]);
+    if (!menu) return false;
+    const fields = wireFields(menu);
+    let source, speed;
+    let replacement;
+    let insertion = fields.length;
+    for (const [index, item] of fields.entries()) {
+      if (item.no !== 1 || item.wire !== 2) continue;
+      const model = binaryAt(item.data, MENU_MODEL_PATH);
+      const state = model && bytesField(model, 10, true);
+      if (!model || !state) continue;
+      const id = utf8.decode(state);
+      if (id === ON_THE_GO_MENU_ID) {
+        // Native entries can advertise the feature but open a Premium offer.
+        if (!containsMarker(model, PREMIUM_UPSELL)) return false;
+        replacement = index;
+        source = item.data;
+      }
+      if (id.endsWith("/menu_item_additional_settings")) insertion = index;
+      source ??= item.data;
+      if (id.endsWith("/menu_item_playback_speed")) {
+        const commands = binaryAt(model, [4, 4, 170382688]);
+        if (commands)
+          for (const command of wireFields(commands))
+            if (command.no === 1 && binaryAt(command.data, [169495254, 443434441])) speed = command.data;
+      }
+    }
+    if (!source || (panel && replacement === undefined)) return false;
+    const resources = panel ? undefined : prepareOnTheGoResources(message);
+    if (!panel) {
+      if (!resources) return false;
+      panel = makeOnTheGoPanel(message, source, resources.template, speed);
+      if (!panel) return false;
+    }
+    let entry = rewriteBinaryPath(source, MENU_MODEL_PATH, (model) =>
+      concatBytes([
+        ...wireFields(model)
+        .filter((f) => [1, 2, 13, 17].includes(f.no))
+        .map((f) => f.raw),
+        nativeField(
+          4,
+          concatBytes([
+            nativeField(2, "youtube_outline_experimental/headset_24pt"),
+            nativeField(3, "On-the-go"),
+            nativeField(4, onTheGoAction()),
+          ]),
+        ),
+        nativeField(10, ON_THE_GO_MENU_ID),
+        nativeField(12, 1),
+      ]),
+    );
+    entry = rewriteBinaryPath(entry, [...MENU_CONTEXT_PATH, 6, 188490103, 1, 1], () => textEncoder.encode(ON_THE_GO_MENU_ID));
+    entry = rewriteBinaryPath(entry, [153515154, 3, 396644439, 1], () => textEncoder.encode("menu_item_on_the_go"));
+    const chunks = fields.map((field) => field.raw);
+    chunks.splice(replacement ?? insertion, replacement === undefined ? 0 : 1, nativeField(1, entry));
+    const output = rewriteBinaryPath(overlay.overflowMenu, [66439850], () => concatBytes(chunks));
+    if (resources) {
+      setField(message, "frameworkUpdates", resources.framework);
+      setField(message, "engagementPanels", [...message.engagementPanels, panel]);
+    }
+    return setField(overlay, "overflowMenu", output);
+  }
+
+  // Bundle two missing layouts; resolve shared components from the response.
+  function onTheGoResourceId(update) {
+    const resource = binaryAt(update, [196886555]) ?? binaryAt(update, [426171394]);
+    const id = resource && bytesField(resource, 1, true);
+    return id && utf8.decode(id);
+  }
+
+  function bindTemplateReferences(bytes, replacements, depth = 0) {
+    for (const [before, after] of replacements)
+      if (sameBytes(bytes, before)) return after;
+    if (depth === 96) return bytes;
+    let fields;
+    try {
+      fields = wireFields(bytes);
+    } catch {
+      return bytes; // Literal text and opaque data are not nested messages.
+    }
+    let changed = false;
+    const chunks = fields.map((field) => {
+      if (field.wire !== 2) return field.raw;
+      const data = bindTemplateReferences(field.data, replacements, depth + 1);
+      if (data === field.data) return field.raw;
+      changed = true;
+      return nativeField(field.no, data);
+    });
+    return changed ? concatBytes(chunks) : bytes;
+  }
+
+  function prepareOnTheGoResources(message) {
+    if (unknownFields(message).some((field) => field.no === 777)) return;
+    const framework = message.frameworkUpdates;
+    const updates = framework && binaryAt(framework, [2]);
+    if (!updates) return;
+    const available = new Set(),
+      defined = new Set();
+    for (const field of wireFields(updates)) {
+      if (field.no !== 1 || field.wire !== 2) continue;
+      const id = onTheGoResourceId(field.data);
+      if (id) {
+        available.add(id);
+        defined.add(id);
+      }
+      const report = binaryAt(field.data, [328964737]);
+      if (!report) continue;
+      for (const item of wireFields(report)) {
+        if (item.no !== 1 || item.wire !== 2) continue;
+        const name = binaryAt(item.data, [1]);
+        const status = wireFields(item.data).find((f) => f.no === 2 && f.wire === 0);
+        // 1 = client has it; 2 = attached to response.
+        if (name && status && [1, 2].includes(numberValue(status.data))) available.add(utf8.decode(name));
+      }
+    }
+    const bundled = wireFields(decodeBase64(ON_THE_GO_RESOURCES_BASE64));
+    const bundledIds = new Set(bundled.map((field) => onTheGoResourceId(field.data)));
+    const missing = [];
+    let template = ON_THE_GO_BUNDLE_TEMPLATE;
+    for (const entry of bundled) {
+      let resource = binaryAt(entry.data, [196886555]);
+      let id = onTheGoResourceId(entry.data);
+      const replacements = [];
+      for (const dep of wireFields(resource).filter((f) => f.no === 5 && f.wire === 2)) {
+        const name = utf8.decode(dep.data);
+        if (bundledIds.has(name) || available.has(name)) continue;
+        // Match public component names; fragment IDs are version-specific.
+        const prefix = name.slice(0, name.indexOf("|") + 1);
+        const matches = prefix ? [...available].filter((value) => value.startsWith(prefix)) : [];
+        if (matches.length !== 1) return;
+        replacements.push([dep.data, textEncoder.encode(matches[0])]);
+      }
+      if (replacements.length) {
+        resource = bindTemplateReferences(resource, replacements);
+        if (replacements.some(([before]) => containsMarker(resource, before))) return;
+        const bound = binaryAt(resource, [2]);
+        // Hash each rebound layout for its cache ID.
+        let hash = 2166136261;
+        for (const byte of bound) hash = Math.imul(hash ^ byte, 16777619);
+        id = id.split("|")[0] + "|" + (hash >>> 0).toString(16);
+        resource = concatBytes(
+          wireFields(resource).flatMap((field) => {
+            if (field.no === 4) return [];
+            if (field.no === 1 && field.wire === 2) return [nativeField(1, id)];
+            return [field.raw];
+          }),
+        );
+        if (onTheGoResourceId(entry.data) === template) template = id;
+      }
+      if (!defined.has(id)) missing.push(nativePath([1, 196886555], resource));
+    }
+    return {
+      template,
+      framework: missing.length ? rewriteBinaryPath(framework, [2], () => concatBytes([updates, ...missing])) : framework,
+    };
+  }
+
+  const AD_LAYOUT =
+    /^(?:inline_injection_entrypoint_layout|video_display_button_group_layout|full_width_portrait_image_layout|full_width_square_image_layout|video_display_full_buttoned_layout)\.eml(?:-js)?(?:-fe)?$/;
+  // Match shopping components, not titles or URLs.
+  const SHOPPING_LAYOUT = /^(?:shopping_|products?_in_video_)[a-z0-9_]+\.eml(?:-js)?(?:-fe)?$/;
+  const AD_TRACKING = textEncoder.encode("/pagead/");
+  const GAME_CARD = textEncoder.encode("mini_game_card.eml");
+  const STORE_CARD = textEncoder.encode("shopping_item_card_list.eml");
+  const STORE_TAB = textEncoder.encode("store");
+  const LIVE_BADGE = textEncoder.encode("youtube_outline_experimental/live_24pt");
+  const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
+  const PREMIUM_UPSELL = textEncoder.encode("PApremium_upsell");
+  const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
+
+  function isAdLayout(eml, blockStore) {
+    const layout = eml?.split("|")[0];
+    return !!layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)));
+  }
+
+  function containsMarker(bytes, marker = AD_TRACKING) {
+    if (!marker.length) return true;
+    const end = bytes.length - marker.length;
+    let probes = 0,
+      windowStart = 0;
+    for (let i = bytes.indexOf(marker[0]); i >= 0 && i <= end; i = bytes.indexOf(marker[0], i + 1)) {
+      let matched = true;
+      for (let j = 1; j < marker.length; j++)
+        if (bytes[i + j] !== marker[j]) {
+          matched = false;
+          break;
+        }
+      if (matched) return true;
+      if (++probes === 8) {
+        // Sparse candidates: native search. Dense prefixes: direct scan.
+        if (i - windowStart < 256) return scanMarkerTail(bytes, marker, i + 1);
+        windowStart = i;
+        probes = 0;
+      }
+    }
+    return false;
+  }
+
+  function scanMarkerTail(bytes, marker, start) {
+    outer: for (let i = start; i <= bytes.length - marker.length; i++) {
+      for (let j = 0; j < marker.length; j++)
+        if (bytes[i + j] !== marker[j]) continue outer;
+      return true;
+    }
+    return false;
+  }
+
+  function hasVerticalLiveTarget(lockup) {
+    let bytes = unknownFields(lockup).find((field) => field.no === 18 && field.wire === 2)?.data;
+    // Use primary tap target; avatars may link to another live stream.
+    try {
+      for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
+        if (!bytes) return false;
+        bytes = bytesField(bytes, no);
+      }
+      return !!bytes && sameBytes(bytes, IMMERSIVE_LIVE);
+    } catch {
+      return false;
+    }
+  }
+
+  function isStoreTab(item) {
+    const params = item.tabRenderer?.endpoint?.browse?.params;
+    if (!params) return false;
+    try {
+      const target = wireFields(decodeBase64(decodeURIComponent(params))).find((field) => field.no === 2 && field.wire === 2);
+      return !!target && sameBytes(target.data, STORE_TAB);
+    } catch {
+      return false;
+    }
+  }
+
+  function isPremiumBanner(bytes) {
+    // Match banner CTA browse ID across locales.
+    const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
+
+    function matches(bytes, depth) {
+      if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
+      const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
+      // Executor has multiple commands; other hops are singletons.
+      return (depth === 5 || fields.length === 1) && fields.some((field) => matches(field.data, depth + 1));
+    }
+    try {
+      return matches(bytes, 0);
+    } catch {
+      return false;
+    }
+  }
+
+  function isBlockedObject(object, blockGames, blockVerticalLive, blockStore) {
+    if (
+      isAdLayout(object.layoutRender?.eml, blockStore) ||
+      (blockStore && object.shoppingShelf) ||
+      object.sponsoredVideo ||
+      object.sponsoredDisplay ||
+      (blockVerticalLive && object.videoLockup && hasVerticalLiveTarget(object.videoLockup))
+    )
+      return true;
+    return unknownFields(object).some(
+      (field) =>
+      field.wire === 2 &&
+      (containsMarker(field.data) ||
+        (field.no === 325515470 && isPremiumBanner(field.data)) ||
+        (blockStore && field.no === 400157044) ||
+        field.no === 455507059 ||
+        (blockVerticalLive && field.no === 519005951 && containsMarker(field.data, LIVE_BADGE)) ||
+        (field.no === 312131490 &&
+          ((blockGames && containsMarker(field.data, GAME_CARD)) || (blockStore && containsMarker(field.data, STORE_CARD))))),
+    );
+  }
+
+  function transformContent(
+    message, {
+      blockGames = true,
+      blockVerticalLive = false,
+      jumpAhead = true,
+      blockStore = true,
+      blockAi = true,
+      onTheGo = true
+    } = {},
+  ) {
+    let changed = transformMenus(message);
+    if (onTheGo)
+      try {
+        changed = enableOnTheGo(message) || changed;
+      } catch (error) {
+        console.log("YouTube On-the-go: " + error);
+      }
+    const BLOCKED = 1,
+      EMPTY = 2;
+    const filtered = new Set(["richItemContents", "overlays"]);
+    const pruned = new Set(["richItemContents", "contents", "sectionListSupportedRenderers", "overlayCollections"]);
+    const wrappers = new Set([
+      "videoWithContextRenderer",
+      "videoRendererContent",
+      "itemSectionRenderer",
+      "shelfRenderer",
+      "richSectionContent",
+      "reelShelfRenderer",
+      "renderer",
+      "content",
+      "item",
+    ]);
+
+    function visit(object, classify = false) {
+      if (!object || typeof object !== "object" || ArrayBuffer.isView(object)) return 0;
+      if (Array.isArray(object)) {
+        let flags = 0;
+        for (const child of object) flags |= visit(child, classify) & BLOCKED;
+        return flags;
+      }
+      // Classify before edits.
+      let blocked =
+        classify &&
+        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
+      let empty = isAdLayout(object.renderInfo?.layoutRender?.eml, blockStore);
+      if (classify && (blocked || empty)) return BLOCKED;
+      if (blockAi) changed = removeAi(object) || changed;
+      const state = object[wireState];
+      for (const name of Object.keys(object)) {
+        if (!classify && state?.deferred) {
+          const spec = schema[state.type].find(([, key]) => key === name);
+          if (
+            spec &&
+            !contentTypes.has(spec[2]) &&
+            !filtered.has(name) &&
+            !pruned.has(name) &&
+            name !== "promotedContents" &&
+            !(blockStore && (name === "tabs" || name === "attachments"))
+          )
+            continue;
+        }
+        const child = object[name];
+        if (!child || typeof child !== "object" || ArrayBuffer.isView(child)) continue;
+        if (!Array.isArray(child)) {
+          const flags = visit(child, classify);
+          if (classify && flags & BLOCKED) return BLOCKED;
+          blocked = !!(flags & BLOCKED) || blocked;
+          if (flags & EMPTY && wrappers.has(name)) empty = true;
+          continue;
+        }
+        let keep;
+        const filterItems = filtered.has(name),
+          pruneItems = pruned.has(name);
+        const filterTabs = blockStore && name === "tabs",
+          filterAttachments = blockStore && name === "attachments";
+        const filterPromoted = name === "promotedContents";
+        for (let index = 0; index < child.length; index++) {
+          const item = child[index];
+          const direct =
+            (filterTabs && isStoreTab(item)) ||
+            (filterAttachments && item.products?.length) ||
+            (filterPromoted && containsMarker(item));
+          const flags = direct && !classify ? 0 : visit(item, classify || filterItems);
+          if (classify && flags & BLOCKED) return BLOCKED;
+          // Propagate blocked state before deleting children.
+          blocked = !!(flags & BLOCKED) || blocked;
+          const remove = direct || (filterItems && flags & BLOCKED) || (pruneItems && flags & EMPTY);
+          if (remove) keep ??= child.slice(0, index);
+          else if (keep) keep.push(item);
+        }
+        if (keep) {
+          setField(object, name, keep);
+          changed = true;
+          if (!keep.length && (filterItems || pruneItems)) empty = true;
+        }
+        if (blockStore && name === "attachments" && !(keep ?? child).length && object.attachmentStateKey !== undefined)
+          changed = removeField(object, "attachmentStateKey") || changed;
+      }
+      if (jumpAhead && object.smartSkipButton) changed = unlockJumpAhead(object.smartSkipButton) || changed;
+      return (blocked ? BLOCKED : 0) | (empty ? EMPTY : 0);
+    }
+    visit(message);
+    return changed;
+  }
+
+  function unlockJumpAhead(button) {
+    let changed = false;
+    const controller = button.controller;
+    // Field 7: true = promo, false = timely_action. Preserve native seek behavior.
+    if (controller?.promotionMode === true) {
+      setField(controller, "promotionMode", false);
+      changed = true;
+    }
+    // 0x7fffffff = unlimited; apply to button and action counters.
+    if (button.actions?.items?.length)
+      for (const target of [button, ...button.actions.items]) {
+        if (target.displayLimit === 0x7fffffff) continue;
+        setField(target, "displayLimit", 0x7fffffff);
+        changed = true;
+      }
+    return changed;
+  }
+
+  function transformMenus(message) {
+    const overlay = message.playerOverlays?.renderer;
+    if (!overlay?.overflowMenu) return false;
+    try {
+      const menu = unlockSpeedMenu(overlay.overflowMenu);
+      const changed = !sameBytes(menu, overlay.overflowMenu);
+      if (changed) setField(overlay, "overflowMenu", menu);
+      return changed;
+    } catch (error) {
+      console.log("YouTube speed menu: " + error);
+      return false;
+    }
+  }
+
+  function unlockSpeedMenu(bytes) {
+    // Overflow item → inline panel → playback-rate selector model (1602).
+    return rewriteBinaryPath(
+      bytes,
+      [
+        66439850, 1, 153515154, 172660663, 1, 168777401, 5, 407694004, 4, 4, 170382688, 1, 169495254, 443434441, 1, 1,
+        441573002, 4, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 1602,
+      ],
+      (selector) => {
+        const fields = wireFields(selector);
+        const maximum = fields.find((field) => field.no === 5 && field.wire === 5);
+        if (!maximum) return selector;
+        const rate = new DataView(maximum.data.buffer, maximum.data.byteOffset, 4).getFloat32(0, true);
+        if (!(rate > 0)) return selector; // Keep disabled/live controls disabled.
+        let expanded = selector;
+        if (rate < 4) {
+          const limit = new Uint8Array(4);
+          new DataView(limit.buffer).setFloat32(0, 4, true);
+          expanded = concatBytes(fields.map((field) => (field === maximum ? concatBytes([varint(45), limit]) : field.raw)));
+        }
+        // Field 3 overrides the rate action with the Premium panel.
+        return rewriteBinaryPath(expanded, [10, 1674], (preset) => {
+          const fields = wireFields(preset);
+          const keep = fields.filter(
+            (field) => field.no !== 3 || field.wire !== 2 || !containsMarker(field.data, PREMIUM_UPSELL),
+          );
+          return keep.length === fields.length ? preset : concatBytes(keep.map((field) => field.raw));
+        });
+      },
+    );
+  }
+
+  function transformPlayer(player, parameters) {
+    let changed = transformContent(player, parameters);
+    changed = removeField(player, "paidPromotion") || changed;
+    for (const name of ["adPlacements", "adSlots"])
+      if (player[name]?.length) {
+        setField(player, name, []);
+        changed = true;
+      }
+    const speed = player.playerConfig?.granularVariableSpeedConfig;
+    if (speed?.maximumPlaybackRate !== undefined && speed.maximumPlaybackRate > 0 && speed.maximumPlaybackRate < 400) {
+      setField(speed, "maximumPlaybackRate", 400);
+      changed = true;
+    }
+    if (player.playbackTracking) changed = removeField(player.playbackTracking, "pageadViewthroughconversion") || changed;
+    const status = player.playabilityStatus;
+    if (status) {
+      const pip = status.pictureInPictureRender ?? {};
+      setField(status, "pictureInPictureRender", pip);
+      const ability = pip.pictureInPictureAbility ?? {};
+      setField(pip, "pictureInPictureAbility", ability);
+      changed = setField(ability, "active", true) || changed;
+      changed = setField(ability, "f4", 0) || changed;
+      changed = setField(ability, "f6", 0) || changed;
+      changed = setField(ability, "f8", 1) || changed;
+      const background = status.backgroundPlayerRender ?? {};
+      setField(status, "backgroundPlayerRender", background);
+      const backgroundAbility = background.backgroundAbility ?? {};
+      setField(background, "backgroundAbility", backgroundAbility);
+      changed = setField(backgroundAbility, "active", true) || changed;
+    }
+    return changed;
+  }
+
+  function removeField(message, name) {
+    if (message[name] === undefined) return false;
+    delete message[name];
+    if (message[wireState]) markChanged(message[wireState], name);
+    return true;
+  }
+
+  function transformWatch(message, parameters) {
+    let changed = false;
+    for (const content of message.contents) {
+      if (content.player) changed = transformPlayer(content.player, parameters) || changed;
+      if (content.next) changed = transformContent(content.next, parameters) || changed;
+    }
+    return changed;
+  }
+
+  const fieldSpecs = Object.create(null);
+  const wireState = Symbol("wireState");
+
+  function markChanged(state, name) {
+    while (state) {
+      (state.changed ??= new Set()).add(name);
+      name = state.parentName;
+      state = state.parent;
+    }
+  }
+
+  function readField(field, depth, state) {
+    const [, name, kind] = field.spec;
+    return kind === "bytes" ?
+      field.data :
+      kind === "string" ?
+      utf8.decode(field.data) :
+      kind === "bool" ?
+      numberValue(field.data) !== 0 :
+      kind === "uint" ?
+      numberValue(field.data) :
+      decodeMessage(kind, field.data, depth + 1, state, name);
+  }
+
+  function decodeMessage(type, bytes, depth = 0, parent, parentName) {
+    if (depth > 64) throw new Error("Protobuf nesting limit");
+    const message = {},
+      fields = wireFields(bytes);
+    const counts = fields.length > 1 ? new Map() : null;
+    const state = {
+      bytes,
+      fields,
+      parent,
+      parentName
+    };
+    const specs = (fieldSpecs[type] ??= new Map(schema[type].map((spec) => [spec[0], spec])));
+    Object.defineProperty(message, wireState, {
+      value: state
+    });
+    for (const [, name, , repeated] of schema[type])
+      if (repeated) message[name] = [];
+    if (counts)
+      for (const field of fields) {
+        const spec = specs.get(field.no);
+        if (!spec || field.wire !== (spec[2] === "bool" || spec[2] === "uint" ? 0 : 2)) continue;
+        field.spec = spec;
+        if (!spec[3]) counts.set(spec[1], (counts.get(spec[1]) ?? 0) + 1);
+      }
+    let lazyNames;
+    for (const field of fields) {
+      const spec = counts ? field.spec : specs.get(field.no);
+      if (!spec || field.wire !== (spec[2] === "bool" || spec[2] === "uint" ? 0 : 2)) continue;
+      field.spec = spec;
+      const [, name, kind, repeated] = spec;
+      if (!repeated && (counts?.get(name) ?? 0) > 1) {
+        delete field.spec;
+        continue;
+      }
+      // Decode present optional branches lazily; keep content eager.
+      if (schema[kind] && !contentTypes.has(kind)) {
+        if (lazyNames?.has(name)) continue;
+        (lazyNames ??= new Set()).add(name);
+        const records = fields.filter((candidate) => candidate.spec?.[1] === name);
+        state.type = type;
+        state.deferred = true;
+        Object.defineProperty(message, name, {
+          enumerable: true,
+          configurable: true,
+          get() {
+            const value = repeated ?
+              records.map((record) => readField(record, depth, state)) :
+              readField(records[0], depth, state);
+            Object.defineProperty(message, name, {
+              value,
+              enumerable: true,
+              writable: true,
+              configurable: true,
+            });
+            return value;
+          },
+        });
+      } else {
+        const value = readField(field, depth, state);
+        if (repeated) message[name].push(value);
+        else message[name] = value;
+      }
+    }
+    return message;
+  }
+
+  function setField(message, name, value) {
+    const previous = message[name];
+    const same =
+      Array.isArray(previous) && Array.isArray(value) ?
+      previous.length === value.length && previous.every((item, i) => item === value[i]) :
+      previous === value;
+    if (same) return false;
+    message[name] = value;
+    if (message[wireState]) markChanged(message[wireState], name);
+    return true;
+  }
+
+  function encodeField(spec, value) {
+    const [no, , kind] = spec,
+    wire = kind === "bool" || kind === "uint" ? 0 : 2;
+    const data =
+      kind === "bytes" ?
+      value :
+      kind === "string" ?
+      textEncoder.encode(value) :
+      kind === "bool" ?
+      varint(value ? 1 : 0) :
+      kind === "uint" ?
+      varint(value) :
+      encodeMessage(kind, value);
+    return concatBytes(wire === 2 ? [varint(no * 8 + wire), varint(data.length), data] : [varint(no * 8), data]);
+  }
+
+  function encodeMessage(type, message) {
+    const state = message[wireState];
+    if (state && !state.changed) return state.bytes;
+    // Filter or append repeated values; preserve survivor order.
+    const chunks = [],
+      remaining = new Map(),
+      handled = new Set();
+    const identity = (value, kind) => (schema[kind] ? (value[wireState]?.bytes ?? value) : value);
+
+    function values(spec) {
+      const [, name, , repeated] = spec;
+      return repeated ? (message[name] ?? []) : message[name] === undefined ? [] : [message[name]];
+    }
+    for (const spec of schema[type]) {
+      const [, name, kind, repeated] = spec;
+      if (!repeated || !state?.changed?.has(name)) continue;
+      remaining.set(name, new Map(values(spec).map((value) => [identity(value, kind), value])));
+    }
+    for (const field of state?.fields ?? []) {
+      if (!field.spec || !state.changed.has(field.spec[1])) {
+        chunks.push(field.raw);
+        continue;
+      }
+      const [, name, kind, repeated] = field.spec;
+      handled.add(name);
+      if (repeated) {
+        const pending = remaining.get(name);
+        if (!pending.has(field.data)) continue;
+        const value = pending.get(field.data);
+        pending.delete(field.data);
+        chunks.push(!schema[kind] || !value[wireState]?.changed ? field.raw : encodeField(field.spec, value));
+      } else {
+        const value = message[name];
+        if (value !== undefined)
+          chunks.push(
+            identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed) ?
+            field.raw :
+            encodeField(field.spec, value),
+          );
+      }
+    }
+    for (const spec of schema[type]) {
+      const [, name, , repeated] = spec;
+      if (state && !state.changed.has(name)) continue;
+      if (repeated && remaining.has(name)) {
+        for (const value of remaining.get(name).values()) chunks.push(encodeField(spec, value));
+      } else if (!handled.has(name))
+        for (const value of values(spec)) chunks.push(encodeField(spec, value));
+    }
+    const output = concatBytes(chunks);
+    return state && sameBytes(output, state.bytes) ? state.bytes : output;
+  }
+
+  function codec(type) {
+    return {
+      fromBinary: (bytes) => decodeMessage(type, bytes),
+      toBinary: (message) => encodeMessage(type, message),
+    };
+  }
+  const EMPTY_FIELDS = [];
+
+  function unknownFields(message) {
+    const state = message[wireState];
+    if (!state) return EMPTY_FIELDS;
+    if (state.unknown) return state.unknown;
+    if (!state.fields.length || (state.fields.length === 1 && state.fields[0].spec)) return EMPTY_FIELDS;
+    let unknown;
+    for (const field of state.fields)
+      if (!field.spec)(unknown ??= []).push(field);
+    return (state.unknown = unknown ?? EMPTY_FIELDS);
+  }
+  // Patch opaque fields without adding them to the content schema.
+  function rewriteUnknownField(message, no, transform) {
+    let edits;
+    for (const field of unknownFields(message)) {
+      if (field.no !== no || field.wire !== 2) continue;
+      const data = transform(field.data);
+      if (data && sameBytes(data, field.data)) continue;
+      (edits ??= []).push({
+        field,
+        data
+      });
+    }
+    if (!edits) return false;
+    const state = message[wireState];
+    for (const {
+        field,
+        data
+      }
+      of edits) {
+      if (data) {
+        field.data = data;
+        field.raw = encodeField([no, "", "bytes"], data);
+      } else {
+        state.fields.splice(state.fields.indexOf(field), 1);
+      }
+    }
+    state.unknown = undefined;
+    // No declared field changed; propagate via parentName.
+    markChanged(state, "");
+    return true;
+  }
+  // Rewrite every length-delimited field `no`; undefined drops it.
+  // Preserve siblings and repeated fields.
+  function rewriteFields(bytes, no, transform) {
+    let changed = false;
+    const chunks = wireFields(bytes).flatMap((field) => {
+      if (field.no !== no || field.wire !== 2) return [field.raw];
+      const data = transform(field.data);
+      if (data && sameBytes(data, field.data)) return [field.raw];
+      changed = true;
+      return data ? [encodeField([no, "", "bytes"], data)] : [];
+    });
+    return changed ? concatBytes(chunks) : bytes;
+  }
+
+  function rewriteBinaryPath(bytes, path, transform) {
+    return path.length ?
+      rewriteFields(bytes, path[0], (data) => rewriteBinaryPath(data, path.slice(1), transform)) :
+      transform(bytes);
+  }
+
+  class UmpReader {
+    constructor(buffer) {
+      this.buffer = buffer;
+      this.offset = 0;
+    }
+    readByte() {
+      if (this.offset >= this.buffer.length) throw new Error("Truncated UMP header");
+      return this.buffer[this.offset++];
+    }
+    readVarint() {
+      const first = this.readByte();
+      let size = 5;
+      for (let candidate = 1; candidate < 5; candidate++) {
+        if (!(first & (128 >> (candidate - 1)))) {
+          size = candidate;
+          break;
+        }
+      }
+      let bits = size === 5 ? 0 : 8 - size;
+      let value = size === 5 ? 0 : first & ((1 << bits) - 1);
+      for (let index = 1; index < size; index++, bits += 8) value += this.readByte() * 2 ** bits;
+      return value;
+    }
+    readPart() {
+      const start = this.offset;
+      const type = this.readVarint(),
+        length = this.readVarint();
+      if (length > this.buffer.length - this.offset)
+        throw new Error(
+          `Truncated UMP payload: type=${type}, offset=${this.offset}, expected=${length}, available=${this.buffer.length - this.offset}`,
+        );
+      const data = this.buffer.subarray(this.offset, this.offset + length);
+      this.offset += length;
+      return {
+        type,
+        data,
+        originalData: data,
+        raw: this.buffer.subarray(start, this.offset),
+      };
+    }
+    get hasNext() {
+      return this.offset < this.buffer.length;
+    }
+  }
+  class UmpWriter {
+    constructor(capacity = 1024) {
+      this.buffer = new Uint8Array(capacity);
+      this.length = 0;
+    }
+    ensureCapacity(length) {
+      if (this.length + length <= this.buffer.length) return;
+      const buffer = new Uint8Array(Math.max(this.buffer.length * 2, this.length + length));
+      buffer.set(this.buffer);
+      this.buffer = buffer;
+    }
+    writeByte(value) {
+      this.ensureCapacity(1);
+      this.buffer[this.length++] = value & 255;
+    }
+    writeVarint(value) {
+      if (!Number.isInteger(value) || value < 0 || value > 0xffffffff) throw new Error("Invalid UMP integer");
+      const size = value < 128 ? 1 : value < 16384 ? 2 : value < 2097152 ? 3 : value < 268435456 ? 4 : 5;
+      if (size === 1) return this.writeByte(value);
+      if (size === 5) this.writeByte(240);
+      else this.writeByte((256 - (256 >> (size - 1))) | (value & ((1 << (8 - size)) - 1)));
+      for (let index = 1, shift = size === 5 ? 0 : 8 - size; index < size; index++, shift += 8)
+        this.writeByte(Math.floor(value / 2 ** shift));
+    }
+    writePart({
+      type,
+      data
+    }) {
+      this.writeVarint(type);
+      this.writeVarint(data.length);
+      this.ensureCapacity(data.length);
+      this.buffer.set(data, this.length);
+      this.length += data.length;
+    }
+    finish() {
+      return this.buffer.subarray(0, this.length);
+    }
+  }
+  async function transformUmp(body, keys, options) {
+    let contexts;
+    const envelopeCodec = codec("EncryptedResponsePart");
+    const contentCodec = codec("OnesieInnertubeResponse");
+    const reader = new UmpReader(body),
+      chunks = [];
+    const players = [];
+    let changed = false;
+    let rewriteNextPart = false;
+    async function rewritePayload(bytes) {
+      const part = envelopeCodec.fromBinary(bytes);
+      if (!(part.encryptedContent instanceof Uint8Array) || part.iv?.length !== 16 || part.hmac?.length !== 32)
+        throw new Error("Malformed encrypted UMP envelope");
+      if ((part.compressionAlgorithm ?? 0) > 1) throw new Error("Unsupported UMP compression");
+      if (!contexts) {
+        const {
+          CryptoContext
+        } = createUmpPrimitives();
+        contexts = keys.map((key) => new CryptoContext(key));
+      }
+      let decrypted;
+      let crypto;
+      for (const candidate of contexts) {
+        try {
+          decrypted = candidate.decrypt(part);
+          crypto = candidate;
+          break;
+        } catch (error) {
+          if (error.message !== "HMAC verification failed") throw error;
+        }
+      }
+      if (!decrypted || !crypto) throw new Error("HMAC verification failed");
+      const gzipped = decrypted[0] === 31 && decrypted[1] === 139;
+      if (part.compressionAlgorithm === 1 && !gzipped) throw new Error("Invalid UMP gzip payload");
+      const plaintext = gzipped ? await transformGzip(decrypted, true) : decrypted;
+      const content = contentCodec.fromBinary(plaintext);
+      if (options.autoHd !== false)
+        for (const item of content.contents)
+          if (item.player) players.push(item.player);
+      if (!transformWatch(content, options)) return bytes;
+      const output = contentCodec.toBinary(content);
+      if (sameBytes(output, plaintext)) return bytes;
+      const compressed = gzipped ? await transformGzip(output, false) : output;
+      const encrypted = crypto.encrypt(compressed);
+      setField(part, "encryptedContent", encrypted.encryptedContent);
+      setField(part, "hmac", encrypted.hmac);
+      return envelopeCodec.toBinary(part);
+    }
+    while (reader.hasNext) {
+      const part = reader.readPart();
+      if (part.type === 10) {
+        const type = wireFields(part.data).find((field) => field.no === 1 && field.wire === 0);
+        rewriteNextPart = !!type && numberValue(type.data) === 25;
+      } else if (part.type === 11 && rewriteNextPart) {
+        part.data = await rewritePayload(part.data);
+        rewriteNextPart = false;
+      }
+      if (part.data === part.originalData) chunks.push(part.raw);
+      else {
+        changed = true;
+        const writer = new UmpWriter(part.data.length + 10);
+        writer.writePart(part);
+        chunks.push(writer.finish());
+      }
+    }
+    return {
+      body: changed ? concatBytes(chunks) : body,
+      players
+    };
+  }
+  async function transformGzip(bytes, decompress) {
+    const stream = decompress ? new DecompressionStream("gzip") : new CompressionStream("gzip");
+    const reader = stream.readable.getReader();
+    const writer = stream.writable.getWriter();
+    const reading = (async () => {
+      const chunks = [];
+      let length = 0;
+      while (true) {
+        const {
+          value,
+          done
+        } = await reader.read();
+        if (done) break;
+        length += value.length;
+        if (decompress && length > 16 * 1024 * 1024) throw new Error("UMP decompression exceeds 16 MiB");
+        chunks.push(value);
+      }
+      return concatBytes(chunks);
+    })();
+    const writing = (async () => {
+      await writer.write(bytes);
+      await writer.close();
+    })();
+    try {
+      return (await Promise.all([reading, writing]))[0];
+    } catch (error) {
+      await Promise.allSettled([reader.cancel(error), writer.abort(error)]);
+      // iOS native ungzip reads one member; pass through on failure.
+      throw error;
+    } finally {
+      reader.releaseLock();
+      writer.releaseLock();
+    }
+  }
+
+  /*
+    Third-party components bundled below use the MIT License.
+
+    @noble/ciphers
+    Copyright (c) 2022 Paul Miller (https://paulmillr.com)
+    Copyright (c) 2016 Thomas Pornin <pornin@bolet.org>
+
+    @noble/hashes
+    Copyright (c) 2022 Paul Miller (https://paulmillr.com)
+
+    Permission is hereby granted, free of charge, to any person obtaining a copy
+    of this software and associated documentation files (the "Software"), to deal
+    in the Software without restriction, including without limitation the rights
+    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
+    copies of the Software, and to permit persons to whom the Software is
+    furnished to do so, subject to the following conditions:
+
+    The above copyright notice and this permission notice shall be included in all
+    copies or substantial portions of the Software.
+
+    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
+    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
+    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
+    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
+    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
+    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
+    SOFTWARE.
+    */
+  function createUmpPrimitives() {
+    function abytes(value, ...lengths) {
+      if (!(value instanceof Uint8Array || (ArrayBuffer.isView(value) && value.constructor.name === "Uint8Array")))
+        throw new Error("Uint8Array expected");
+      if (lengths.length && !lengths.includes(value.length)) throw new Error("Invalid byte length: " + value.length);
+    }
+
+    function u32(arr) {
+      return new Uint32Array(arr.buffer, arr.byteOffset, Math.floor(arr.byteLength / 4));
+    }
+
+    function clean(...arrays) {
+      for (const array of arrays) array.fill(0);
+    }
+
+    function isAligned32(bytes) {
+      return bytes.byteOffset % 4 === 0;
+    }
+
+    function copyBytes(bytes) {
+      return Uint8Array.from(bytes);
+    }
+    if (new Uint8Array(new Uint32Array([287454020]).buffer)[0] !== 68)
+      throw new Error("Non little-endian hardware is not yet supported");
+    var BLOCK_SIZE = 16,
+      BLOCK_SIZE32 = 4;
+    var POLY = 283;
+
+    function mul2(n) {
+      return (n << 1) ^ (POLY & -(n >> 7));
+    }
+
+    function mul(a, b) {
+      let res = 0;
+      for (; b > 0; b >>= 1)((res ^= a & -(b & 1)), (a = mul2(a)));
+      return res;
+    }
+    var sbox = /* @__PURE__ */ (() => {
+      let t = new Uint8Array(256);
+      for (let i = 0, x2 = 1; i < 256; i++, x2 ^= mul2(x2)) t[i] = x2;
+      let box = new Uint8Array(256);
+      box[0] = 99;
+      for (let i = 0; i < 255; i++) {
+        let x2 = t[255 - i];
+        ((x2 |= x2 << 8), (box[t[i]] = (x2 ^ (x2 >> 4) ^ (x2 >> 5) ^ (x2 >> 6) ^ (x2 >> 7) ^ 99) & 255));
+      }
+      return (clean(t), box);
+    })();
+    var rotr32_8 = (n) => (n << 24) | (n >>> 8),
+      rotl32_8 = (n) => (n << 8) | (n >>> 24);
+
+    function genTtable(sbox2, fn2) {
+      if (sbox2.length !== 256) throw new Error("Wrong sbox length");
+      let T0 = new Uint32Array(256).map((_2, j) => fn2(sbox2[j])),
+        T1 = T0.map(rotl32_8),
+        T2 = T1.map(rotl32_8),
+        T3 = T2.map(rotl32_8),
+        T01 = new Uint32Array(256 * 256),
+        T23 = new Uint32Array(256 * 256),
+        sbox22 = new Uint16Array(256 * 256);
+      for (let i = 0; i < 256; i++)
+        for (let j = 0; j < 256; j++) {
+          let idx = i * 256 + j;
+          ((T01[idx] = T0[i] ^ T1[j]), (T23[idx] = T2[i] ^ T3[j]), (sbox22[idx] = (sbox2[i] << 8) | sbox2[j]));
+        }
+      return {
+        sbox2: sbox22,
+        T01,
+        T23
+      };
+    }
+    var tableEncoding = /* @__PURE__ */ genTtable(sbox, (s) => (mul(s, 3) << 24) | (s << 16) | (s << 8) | mul(s, 2));
+    var xPowers = /* @__PURE__ */ (() => {
+      let p2 = new Uint8Array(16);
+      for (let i = 0, x2 = 1; i < 16; i++, x2 = mul2(x2)) p2[i] = x2;
+      return p2;
+    })();
+
+    function expandKeyLE(key) {
+      abytes(key);
+      let len = key.length;
+      if (![16, 24, 32].includes(len)) throw new Error("aes: invalid key size, should be 16, 24 or 32, got " + len);
+      let {
+        sbox2
+      } = tableEncoding,
+      toClean = [];
+      isAligned32(key) || toClean.push((key = copyBytes(key)));
+      let k32 = u32(key),
+        Nk = k32.length,
+        subByte = (n) => applySbox(sbox2, n, n, n, n),
+        xk = new Uint32Array(len + 28);
+      xk.set(k32);
+      for (let i = Nk; i < xk.length; i++) {
+        let t = xk[i - 1];
+        (i % Nk === 0 ? (t = subByte(rotr32_8(t)) ^ xPowers[i / Nk - 1]) : Nk > 6 && i % Nk === 4 && (t = subByte(t)),
+          (xk[i] = xk[i - Nk] ^ t));
+      }
+      return (clean(...toClean), xk);
+    }
+
+    function apply0123(T01, T23, s0, s1, s2, s3) {
+      return T01[((s0 << 8) & 65280) | ((s1 >>> 8) & 255)] ^ T23[((s2 >>> 8) & 65280) | ((s3 >>> 24) & 255)];
+    }
+
+    function applySbox(sbox2, s0, s1, s2, s3) {
+      return sbox2[(s0 & 255) | (s1 & 65280)] | (sbox2[((s2 >>> 16) & 255) | ((s3 >>> 16) & 65280)] << 16);
+    }
+
+    function encrypt(xk, s0, s1, s2, s3) {
+      let {
+        sbox2,
+        T01,
+        T23
+      } = tableEncoding,
+      k = 0;
+      ((s0 ^= xk[k++]), (s1 ^= xk[k++]), (s2 ^= xk[k++]), (s3 ^= xk[k++]));
+      let rounds = xk.length / 4 - 2;
+      for (let i = 0; i < rounds; i++) {
+        let t02 = xk[k++] ^ apply0123(T01, T23, s0, s1, s2, s3),
+          t12 = xk[k++] ^ apply0123(T01, T23, s1, s2, s3, s0),
+          t22 = xk[k++] ^ apply0123(T01, T23, s2, s3, s0, s1),
+          t32 = xk[k++] ^ apply0123(T01, T23, s3, s0, s1, s2);
+        ((s0 = t02), (s1 = t12), (s2 = t22), (s3 = t32));
+      }
+      let t0 = xk[k++] ^ applySbox(sbox2, s0, s1, s2, s3),
+        t1 = xk[k++] ^ applySbox(sbox2, s1, s2, s3, s0),
+        t2 = xk[k++] ^ applySbox(sbox2, s2, s3, s0, s1),
+        t3 = xk[k++] ^ applySbox(sbox2, s3, s0, s1, s2);
+      return {
+        s0: t0,
+        s1: t1,
+        s2: t2,
+        s3: t3
+      };
+    }
+
+    function ctrCounter(xk, nonce, src) {
+      (abytes(nonce, BLOCK_SIZE), abytes(src));
+      let srcLen = src.length;
+      const dst = new Uint8Array(srcLen);
+      let ctr2 = nonce,
+        c32 = u32(ctr2),
+        {
+          s0,
+          s1,
+          s2,
+          s3
+        } = encrypt(xk, c32[0], c32[1], c32[2], c32[3]),
+        src32 = u32(src),
+        dst32 = u32(dst);
+      for (let i = 0; i + 4 <= src32.length; i += 4) {
+        ((dst32[i + 0] = src32[i + 0] ^ s0),
+          (dst32[i + 1] = src32[i + 1] ^ s1),
+          (dst32[i + 2] = src32[i + 2] ^ s2),
+          (dst32[i + 3] = src32[i + 3] ^ s3));
+        let carry = 1;
+        for (let i2 = ctr2.length - 1; i2 >= 0; i2--)
+          ((carry = (carry + (ctr2[i2] & 255)) | 0), (ctr2[i2] = carry & 255), (carry >>>= 8));
+        ({
+          s0,
+          s1,
+          s2,
+          s3
+        } = encrypt(xk, c32[0], c32[1], c32[2], c32[3]));
+      }
+      let start = BLOCK_SIZE * Math.floor(src32.length / BLOCK_SIZE32);
+      if (start < srcLen) {
+        let b32 = new Uint32Array([s0, s1, s2, s3]),
+          buf = new Uint8Array(b32.buffer);
+        for (let i = start, pos = 0; i < srcLen; i++, pos++) dst[i] = src[i] ^ buf[pos];
+        clean(b32);
+      }
+      return dst;
+    }
+
+    function aesCtr(expandedKey, nonce, input) {
+      const counter = copyBytes(nonce);
+      const source = isAligned32(input) ? input : copyBytes(input);
+      try {
+        return ctrCounter(expandedKey, counter, source);
+      } finally {
+        clean(counter);
+        if (source !== input) clean(source);
+      }
+    }
+
+    function createView2(arr) {
+      return new DataView(arr.buffer, arr.byteOffset, arr.byteLength);
+    }
+
+    function rotr(word, shift) {
+      return (word << (32 - shift)) | (word >>> shift);
+    }
+
+    function Chi(a, b, c) {
+      return (a & b) ^ (~a & c);
+    }
+
+    function Maj(a, b, c) {
+      return (a & b) ^ (a & c) ^ (b & c);
+    }
+    const SHA256_IV = /* @__PURE__ */ Uint32Array.from([
+      1779033703, 3144134277, 1013904242, 2773480762, 1359893119, 2600822924, 528734635, 1541459225,
+    ]);
+    var SHA256_K = /* @__PURE__ */ Uint32Array.from([
+        1116352408, 1899447441, 3049323471, 3921009573, 961987163, 1508970993, 2453635748, 2870763221, 3624381080, 310598401,
+        607225278, 1426881987, 1925078388, 2162078206, 2614888103, 3248222580, 3835390401, 4022224774, 264347078, 604807628,
+        770255983, 1249150122, 1555081692, 1996064986, 2554220882, 2821834349, 2952996808, 3210313671, 3336571891, 3584528711,
+        113926993, 338241895, 666307205, 773529912, 1294757372, 1396182291, 1695183700, 1986661051, 2177026350, 2456956037,
+        2730485921, 2820302411, 3259730800, 3345764771, 3516065817, 3600352804, 4094571909, 275423344, 430227734, 506948616,
+        659060556, 883997877, 958139571, 1322822218, 1537002063, 1747873779, 1955562222, 2024104815, 2227730452, 2361852424,
+        2428436474, 2756734187, 3204031479, 3329325298,
+      ]),
+      SHA256_W = /* @__PURE__ */ new Uint32Array(64),
+      SHA256 = class {
+        constructor() {
+          this.length = 0;
+          this.pos = 0;
+          this.buffer = new Uint8Array(64);
+          this.view = createView2(this.buffer);
+          this.set(
+            SHA256_IV[0],
+            SHA256_IV[1],
+            SHA256_IV[2],
+            SHA256_IV[3],
+            SHA256_IV[4],
+            SHA256_IV[5],
+            SHA256_IV[6],
+            SHA256_IV[7],
+          );
+        }
+        update(data) {
+          const {
+            view,
+            buffer
+          } = this;
+          const len = data.length;
+          for (let pos = 0; pos < len;) {
+            const take = Math.min(64 - this.pos, len - pos);
+            if (take === 64) {
+              const dataView = createView2(data);
+              for (; 64 <= len - pos; pos += 64) this.process(dataView, pos);
+              continue;
+            }
+            buffer.set(data.subarray(pos, pos + take), this.pos);
+            this.pos += take;
+            pos += take;
+            if (this.pos === 64) {
+              this.process(view, 0);
+              this.pos = 0;
+            }
+          }
+          this.length += data.length;
+          clean(SHA256_W);
+          return this;
+        }
+        digest() {
+          const {
+            buffer,
+            view,
+            pos
+          } = this;
+          buffer[pos] = 128;
+          buffer.fill(0, pos + 1);
+          if (pos >= 56) {
+            this.process(view, 0);
+            buffer.fill(0);
+          }
+          view.setBigUint64(56, BigInt(this.length * 8), false);
+          this.process(view, 0);
+          const output = new Uint8Array(32);
+          const outputView = createView2(output);
+          const {
+            A,
+            B,
+            C,
+            D,
+            E,
+            F,
+            G,
+            H
+          } = this;
+          const state = [A, B, C, D, E, F, G, H];
+          for (let i = 0; i < 8; i++) outputView.setUint32(4 * i, state[i], false);
+          this.set(0, 0, 0, 0, 0, 0, 0, 0);
+          clean(buffer);
+          return output;
+        }
+        // prettier-ignore
+        set(A, B, C, D2, E2, F, G, H2) {
+          this.A = A | 0, this.B = B | 0, this.C = C | 0, this.D = D2 | 0, this.E = E2 | 0, this.F = F | 0, this.G = G | 0, this.H = H2 | 0;
+        }
+        process(view, offset) {
+          for (let i = 0; i < 16; i++, offset += 4) SHA256_W[i] = view.getUint32(offset, !1);
+          for (let i = 16; i < 64; i++) {
+            let W15 = SHA256_W[i - 15],
+              W2 = SHA256_W[i - 2],
+              s0 = rotr(W15, 7) ^ rotr(W15, 18) ^ (W15 >>> 3),
+              s1 = rotr(W2, 17) ^ rotr(W2, 19) ^ (W2 >>> 10);
+            SHA256_W[i] = (s1 + SHA256_W[i - 7] + s0 + SHA256_W[i - 16]) | 0;
+          }
+          let {
+            A,
+            B,
+            C,
+            D: D2,
+            E: E2,
+            F,
+            G,
+            H: H2
+          } = this;
+          for (let i = 0; i < 64; i++) {
+            let sigma1 = rotr(E2, 6) ^ rotr(E2, 11) ^ rotr(E2, 25),
+              T1 = (H2 + sigma1 + Chi(E2, F, G) + SHA256_K[i] + SHA256_W[i]) | 0,
+              T2 = ((rotr(A, 2) ^ rotr(A, 13) ^ rotr(A, 22)) + Maj(A, B, C)) | 0;
+            ((H2 = G), (G = F), (F = E2), (E2 = (D2 + T1) | 0), (D2 = C), (C = B), (B = A), (A = (T1 + T2) | 0));
+          }
+          ((A = (A + this.A) | 0),
+            (B = (B + this.B) | 0),
+            (C = (C + this.C) | 0),
+            (D2 = (D2 + this.D) | 0),
+            (E2 = (E2 + this.E) | 0),
+            (F = (F + this.F) | 0),
+            (G = (G + this.G) | 0),
+            (H2 = (H2 + this.H) | 0),
+            this.set(A, B, C, D2, E2, F, G, H2));
+        }
+      };
+    class CryptoContext {
+      constructor(key) {
+        this.expandedKey = expandKeyLE(key.slice(0, 16));
+        this.hmacKey = key.slice(16);
+      }
+      signature(content) {
+        const pad = new Uint8Array(64);
+        pad.set(this.hmacKey.length > 64 ? new SHA256().update(this.hmacKey).digest() : this.hmacKey);
+        for (let i = 0; i < pad.length; i++) pad[i] ^= 54;
+        // Feed ciphertext and IV separately to avoid a payload copy.
+        const inner = new SHA256().update(pad).update(content).update(this.iv).digest();
+        for (let i = 0; i < pad.length; i++) pad[i] ^= 106;
+        const signature = new SHA256().update(pad).update(inner).digest();
+        clean(pad, inner);
+        return signature;
+      }
+      decrypt(part) {
+        this.iv = part.iv;
+        const signature = this.signature(part.encryptedContent);
+        if (!equalBytes2(signature, part.hmac)) throw new Error("HMAC verification failed");
+        return aesCtr(this.expandedKey, this.iv, part.encryptedContent);
+      }
+      encrypt(content) {
+        const encryptedContent = aesCtr(this.expandedKey, this.iv, content);
+        return {
+          encryptedContent,
+          hmac: this.signature(encryptedContent)
+        };
+      }
+    }
+
+    function equalBytes2(left, right) {
+      if (left.length !== right.length) return false;
+      let difference = 0;
+      for (let index = 0; index < left.length; index++) difference |= left[index] ^ right[index];
+      return difference === 0;
+    }
+    return {
+      CryptoContext
+    };
+  }
+
+  async function umpMain() {
+    let platform,
+      expected,
+      invalidStoredKey = false;
+    try {
+      const status = Number($response.status);
+      if (status >= 300 || !$response.body?.length) return $done();
+      // initplayback may return redirect URLs or HTTP error documents.
+      const contentType = Object.entries($response.headers ?? {}).find(([name]) => name.toLowerCase() === "content-type")?.[1];
+      if (contentType && !/^application\/vnd\.yt-ump(?:\s*;|\s*$)/i.test(contentType)) return $done();
+      platform = platformKey($request);
+      expected = readConfig()[platform];
+      const keys = [];
+      for (const pair of keyCandidates(expected)) {
+        try {
+          const key = decodeBase64(pair.clientKey);
+          if (key.length >= 16) keys.push(key);
+        } catch {
+          // Try remaining saved keys.
+        }
+      }
+      if (!keys.length) {
+        invalidStoredKey = expected !== undefined;
+        throw new Error("YouTubeConfig requires a valid stored clientKey");
+      }
+      const options = readOptions({
+        blockGames: true
+      });
+      const result = await transformUmp($response.body, keys, options);
+      if (options.autoHd !== false) cacheQuality(result.players);
+      $done(result.body === $response.body ? {} : {
+        body: result.body
+      });
+    } catch (error) {
+      console.log(String(error));
+      if (invalidStoredKey || error?.message === "HMAC verification failed") {
+        try {
+          clearKeys(platform, expected);
+        } catch (storeError) {
+          console.log("YouTube key recovery: " + storeError);
+        }
+      }
+      $done();
+    }
+  }
+
+  umpMain();
+})();
```
</details>

**bilibili.lpx**（新增） · +128 / -0

<details>
<summary>展开差异（+128 / -0）</summary>

```diff
@@ -0,0 +1,128 @@
+#!name=哔哩哔哩
+#!desc=没有广告的哔哩哔哩更值得干杯。
+#!author=RuCu6[https://github.com/RuCu6], kokoryh[https://github.com/kokoryh], 可莉🅥[https://gitlab.com/lodepuly/vpn_tool]
+#!icon=https://rucu6.pages.dev/Icons/app/bilibili.png
+#!date=2026-11-18 09:05
+#!loon_version=3.5.1(978)
+
+[Argument]
+displayUpList=select, "show", "hide", "auto", tag=配置「最常访问」, desc=show:始终显示 hide:始终隐藏 auto:仅当列表中存在直播状态时显示
+optimizeRequest=switch, true, false, tag=开启「评论区」加载优化, desc=true:开启 false:关闭
+purifyComment=switch, true, false, tag=过滤「评论区」置顶广告, desc=true:开启 false:关闭
+sponsorBlock=switch, true, false, tag=过滤「视频内」插播广告, desc=true:开启 false:关闭
+logLevel=select, "error", "warn", "info", "debug", "off", tag=配置「日志等级」, desc=日志等级
+
+[Rule]
+# 空降助手
+DOMAIN, bsbsb.top, PROXY
+
+# P2P端口
+DEST-PORT,4480,REJECT-NO-DROP
+DEST-PORT,4483,REJECT-NO-DROP
+DEST-PORT,9102,REJECT-NO-DROP
+
+# 禁用STUN & P2P
+AND, ((DOMAIN-SUFFIX, chat.bilibili.com), (OR, ((DOMAIN-KEYWORD, stun), (DOMAIN-KEYWORD, tracker), (DOMAIN-KEYWORD, p2p)))), REJECT
+
+# 垃圾CDN
+#AND, ((NOT, ((DEST-PORT, 8000))), (USER-AGENT, "Bilibili Freedoooooom/MarkII")), REJECT-NO-DROP
+
+# 备用域名
+DOMAIN, api.biliapi.com, REJECT
+DOMAIN, api.biliapi.net, REJECT
+DOMAIN, app.biliapi.com, REJECT
+DOMAIN, app.biliapi.net, REJECT
+
+# DNS
+DOMAIN, dns.google, REJECT
+
+# 开屏广告
+URL-REGEX, "^http:\/\/upos-sz-static\.bilivideo\.com\/ssaxcode\/\w{2}\/\w{2}\/\w{32}-1-SPLASH", REJECT-VIDEO-NO-DROP
+URL-REGEX, "^http:\/\/[\d\.]+:8000\/v1\/resource\/\w{32}-1-SPLASH", REJECT-VIDEO-NO-DROP
+
+[Rewrite]
+# DNS
+response if ${url} ~= /^http:\/\/[^?]+\/resolve\?host=(ap[ip]\.bilibili\.com|grpc\.biliapi\.net|api\.live\.bilibili\.com)/i then response.json.jq(`.dns[]? |= (.ips = [] | .ttl = 86400)`)
+
+# 播放页开通会员的横幅
+response if ${url} ~= /^https:\/\/api\.bilibili\.com\/pgc\/activity\/deliver\/material\/receive\?/i then response.body.mock("text", "{\"code\":0,\"data\":{\"closeType\":\"close_win\",\"container\":[],\"showTime\":\"\"},\"message\":\"success\"}", 200)
+response if ${url} ~= /^https:\/\/api\.bilibili\.com\/pgc\/page\/channel\?/i then response.json.jq(".data.modules |= map(select(.type != \"TIP\") | if .type == \"BANNER\" then .module_data.items |= map(select(.url | startswith(\"https://www.bilibili.com/blackboard/era/\") | not)) else . end)")
+response if ${url} ~= /^https:\/\/api\.bilibili\.com\/pgc\/view\/v2\/app\/season\?/i then response.json.jq("del(.data.payment)")
+
+# 直播间
+response if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/(?:app-interface\/v2\/index\/feed|app-room\/v1\/index\/getInfoBy(?:Room|User))\?/i then response.json.jq(".data |= (del(.play_together_info, .play_together_info_v2, .activity_banner_info) | if .function_card then .function_card[] = null end | if .new_tab_info.outer_list then .new_tab_info.outer_list |= map(select(.biz_id != 33)) end | if .card_list then .card_list |= map(select(.card_type | IN(\"banner_v2\", \"activity_card_v1\") | not)) end | reduce ([[\"show_reserve_status\"], false], [[\"reserve_info\", \"show_reserve_status\"], false], [[\"shopping_info\", \"is_show\"], 0]) as [$path, $value] (.; if getpath($path) then setpath($path; $value) end))")
+
+# 开屏广告
+request if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/peak\/download/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/(?:app-interface\/v2\/index\/feed|app-room\/v1\/index\/getInfoBy(?:Room|User))\?/i then response.json.jq(".data |= (del(.play_together_info, .play_together_info_v2, .activity_banner_info) | if .function_card then .function_card[] = null end | if .new_tab_info.outer_list then .new_tab_info.outer_list |= map(select(.biz_id != 33)) end | if .card_list then .card_list |= map(select(.card_type | IN(\"banner_v2\", \"activity_card_v1\") | not)) end | reduce ([[\"show_reserve_status\"], false], [[\"reserve_info\", \"show_reserve_status\"], false], [[\"shopping_info\", \"is_show\"], 0]) as [$path, $value] (.; if getpath($path) then setpath($path; $value) end))")
+#response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/splash\/list\?/i then response.body.mock("text", "OK", 200)
+#response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/splash\/(show|event\/list2)\?/i then response.json.jq(".data |= with_entries(if .key | IN(\"show\", \"event_list\") then .value = [] else . end)")
+
+# 屏蔽STUN
+response if ${url} ~= /^https:\/\/api\.bilibili\.com\/x\/pd-proxy\/tracker\?/ then response.json.jq(`.data[][]? = "stun.chat.bilibili.com:3478"`)
+
+# 满意度调研
+request if ${url} ~= /^https:\/\/api\.bilibili\.com\/x\/v2\/dm\/qoe\/show\?/i then reject_dict(200)
+
+# 大会员广告
+request if ${url} ~= /^https:\/\/api\.bilibili\.com\/x\/vip\/ads\/materials\?/i then reject_dict(200)
+
+# 直播广告
+request if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/e-commerce-interface\/v1\/ecommerce-user\/get_shopping_info\?/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/api\.live\.bilibili\.com\/xlive\/open-interface\/v2\/tracker\/conf\?/ then response.json.jq(`.data.domains = ["wss://tracker.chat.bilibili.com"]`)
+
+# IP请求、地理位置请求
+request if ${url} ~= /^https:\/\/api\.bilibili\.com\/x\/web-interface\/zone\?jsonp/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/ip/i then reject_dict(200)
+
+# 首页标签栏热更新
+request if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/patch\/tab(\/v2)?\?/i then reject_dict(200)
+
+# 移除皮肤推送
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/show\/skin\?/i then response.json.delete("data.common_equip")
+
+# 移除右上角活动入口
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/top\/activity\?/i then response.body.mock("text", "{\"code\":-404,\"message\":\"啥都木有\",\"ttl\":1,\"data\":null}", 200)
+
+# 搜索框填充词
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/search\/square\?/i then response.body.mock("text", "{\"code\":0,\"message\":\"0\",\"ttl\":1,\"data\":{\"type\":\"history\",\"title\":\"搜索历史\",\"search_hotword_revision\":2}}", 200)
+
+# 屏蔽默认搜索框关键词
+response if ${url} ~= /^https:\/\/grpc\.biliapi\.net\/bilibili\.app\.interface\.v1\.Search\/DefaultWords$/ then response.body.mock("text", "AAAAACEaHeaQnOe0ouinhumikeOAgeeVquWJp+aIlnVw5Li7KAE=", 200, true) | response.header.set("grpc-status", "0")
+
+# 青少年模式
+response if ${url} ~= /^https:\/\/grpc\.biliapi\.net\/bilibili\.app\.interface\.v1\.Teenagers\/ModeStatus$/ then response.body.mock("text", "AAAAABMKEQgCEgl0ZWVuYWdlcnMgAioA", 200, true) | response.header.set("grpc-status", "0")
+
+# 视频暂停广告
+response if ${url} ~= /^https:\/\/grpc\.biliapi\.net\/bilibili\.app\.(?:view\.v1\.View\/TFInfo|viewunite\.v1\.View\/(?:PlayPause|ViewEndPage))$/ then response.body.mock("text", "AAAAAAA=", 200, true) | response.header.set("grpc-status", "0")
+
+# 移除直播间链接跟踪参数
+request if ${url} ~= /(^https:\/\/live\.bilibili\.com\/\d+)(?:\/?\?.*)/i as urlMatch then redirect(302, "${urlMatch.1}")
+
+# 移除直播间游戏推广
+request if ${url} ~= /^https:\/\/line3-h5-mobile-api\.biligame\.com\/game\/live\/large_card_material\?/i then reject_dict(200)
+
+# 移除视频链接跟踪参数
+request if ${url} ~= /(^https:\/\/(?:www|m)\.bilibili\.com\/video\/(?:BV\w{10}|av\d{9}))(?:\/?\?.*)/i as urlMatch then redirect(302, "${urlMatch.1}")
+
+# 哔哩哔哩漫画 开屏 && 底栏广告
+response if ${url} ~= /^https:\/\/manga\.bilibili\.com\/twirp\/comic\.v1\.Comic\/(?:Flash|ListFlash|GetActivityTab|GetBubbles)/i then response.body.mock("text", "{\"code\":0,\"msg\":\"\",\"data\":null}")
+
+# 哔哩哔哩漫画 广告
+response if ${url} ~= /^https:\/\/manga\.bilibili\.com\/twirp\/comic\.v1\.(?:Comic\/AppInit|Home\/HomeFeed)\?/i then response.json.jq(".data as $data | .data[(\"activity_tab\", \"flash\", \"operate\") | select($data[.])]=null | if .data.feeds then .data.feeds |= map(select(.type | IN(15, 30) | not)) end")
+
+[Script]
+request if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.view(unite)?\.v1\.View\/ViewProgress|community\.service\.dm\.v1\.DM\/DmSegMobile)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/request.js", {${logLevel}}) with enable=${sponsorBlock}, tag="bilibili_airborne", requires_body=true, binary_body_mode=true
+request if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.viewunite\.v1\.View\/View|main\.community\.reply\.v1\.Reply\/MainList)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/request.js", {${purifyComment}, ${logLevel}}) with enable=${optimizeRequest}, tag="bilibili_request", requires_body=true, binary_body_mode=true
+response if ${url} ~= /^https:\/\/(?:app\.bilibili\.com|grpc\.biliapi\.net)\/bilibili\.(?:app\.(?:dynamic\.v2\.Dynamic\/DynAll|playerunite\.v1\.Player\/PlayViewUnite|playurl\.v1\.PlayURL\/PlayView|show\.v1\.Popular\/Index|view(unite)?\.v1\.View\/(?:AIRelateAsync|RelatesFeed|View|ViewProgress))|community\.service\.dm\.v1\.DM\/DmView|main\.community\.reply\.v1\.Reply\/MainList|pgc\.gateway\.player\.v2\.PlayURL\/PlayView|polymer\.app\.search\.v1\.Search\/SearchAll)$/ then script("https://rucu6.pages.dev/Scripts/bilibili/response.js", {${displayUpList}, ${purifyComment}, ${sponsorBlock}, ${logLevel}}) with tag="bilibili_protobuf", requires_body=true, binary_body_mode=true
+
+# 以上为 Proto 处理, 以下为 JSON 处理
+
+response if ${url} ~= /^https:\/\/api\.bilibili\.com\/pgc\/page\/(?:bangumi|cinema\/tab)/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="移除观影页广告", requires_body=true
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/splash/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="移除开屏广告", requires_body=true
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/resource\/show\/tab\/v2\?/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="精简首页顶部标签", requires_body=true
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/account\/mine/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="精简我的页面", requires_body=true
+response if ${url} ~= /^https:\/\/app\.bilibili\.com\/x\/v2\/feed\/index/i then script("https://rucu6.pages.dev/Scripts/bilibili/json.js") with tag="移除首页推荐广告", requires_body=true
+
+[MITM]
+hostname=*live.bilibili.com, *api.biligame.com, ap?.bilibili.com, grpc.biliapi.net, m.bilibili.com, manga.bilibili.com, www.bilibili.com
```
</details>

**weibo.lpx**（新增） · +79 / -0

<details>
<summary>展开差异（+79 / -0）</summary>

```diff
@@ -0,0 +1,79 @@
+#!name=微博
+#!desc=随时随地刷纯粹的信息流。
+#!author=RuCu6[https://github.com/RuCu6], zmqcherish[https://github.com/zmqcherish]
+#!icon=https://rucu6.pages.dev/Icons/app/weibo.png
+#!date=2026-08-30 10:10
+#!loon_version=3.5.1(978)
+
+[Rule]
+# 请求放行
+DOMAIN-SUFFIX, uve.weibo.com, DIRECT
+
+# 请求拦截
+# 微博开屏广告
+DOMAIN-SUFFIX, alitui.weibo.com, REJECT
+DOMAIN-SUFFIX, beacon.sina.com.cn, REJECT
+DOMAIN-SUFFIX, biz.weibo.com, REJECT
+DOMAIN, dns.weibo.cn, REJECT
+DOMAIN, huodong.weibo.cn, REJECT
+DOMAIN, sax.sina.com.cn, REJECT
+DOMAIN, saxn.sina.com.cn, REJECT
+DOMAIN, saxs.sina.com.cn, REJECT
+DOMAIN, u1.img.mobile.sina.cn, REJECT
+
+[Rewrite]
+# 首页,签到,发布按钮,侧边栏,右上角红包,顶部标签页,侧边栏提醒,超话标签页悬浮,顶部直播
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/(?:ug\/checkin\/list|push\/daily|push\/info)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/!\/live\/media_homelist\?/i then reject_dict(200)
+
+# 详情页,超话,评论区,看图界面,个人主页,我的页面,信息流,商品橱窗,视频流,视频号,视频调查,话题卡片
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/comments\/bullet_screens\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/photo\/info\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/statuses\/(?:container_positive|push_info)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/vote\/get_vote_detail\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/!\/chaohua\/discovery\/home_bottom\/switch\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/!\/huati\/(?:discovery_home_bottom_getdotinfo|mobile_discovery_searchchange)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/!\/wbox\/\w+\/(?:home_bottom_modal|interest_category)/i then reject_dict(200)
+
+# 发现页,热门微博信息流,搜索列表,热搜提醒,猜你想搜,视频流红包
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/search\/(?:container_discover|finder_nav_polling)\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/hot\/hours_spotlight\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/video\/redpacket\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/!\/(?:search\/finder_nav_polling|sug\/list\/finderchange|was\/finder\/searchbarchange)\?/i then reject_dict(200)
+
+# 视频页
+request if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/video\/tiny_video_info_show\?/i then reject_dict(200)
+
+# 开屏广告 //*.uve.weibo.com
+request if ${url} ~= /^https:\/\/bootrealtime\.uve\.weibo\.com\/v[23]\/ad\/realtime/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/sdkapp\.uve\.weibo\.com\/interface\/sdk\/(?:get-lbs-cell-info\.php|sdkconfig\.php)/i then reject_dict(200)
+
+# 微博长文章推广
+request if ${url} ~= /^https:\/\/card\.weibo\.com\/article\/m\/aj\/(?:reward|uvead)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/weibo\.com\/ttarticle\/x\/m\/aj\/(?:reward|uvead)/i then reject_dict(200)
+
+[Script]
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/(?:checkin\/show|client\/publisher_list|push\/active)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除首页推广", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/groups\/allgroups\/v2\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除首页顶部标签", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/(?:cardlist|page)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除信息流广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/comments\/build_comments\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除评论区广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/(?:container\/asyn|flowlist|flowpage)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除个人微博详情页广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/friendships\/(?:create|destroy)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除关注、取消关注弹窗", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/profile\/(?:container_timeline|dealatt|me|statuses\/tab|userinfo)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除个人主页广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/shproxy\/chaohua\/discovery\/searchactive\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除超话搜索页广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/statuses\/(?:comments_expand_child|container_detail_comment)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除评论区广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/statuses\/(?:container_detail\?|container_timeline(?:_hot|_topic|_topicpage|_unread)?|repost_timeline|unread_hot_timeline)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除信息流广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/statuses\/(?:extend|show)\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除微博详情页广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/video\/(?:full_screen_stream|tiny_stream_mid_detail|tiny_stream_video_list)\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除视频流广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/!\/huati\/discovery_home_bottom_channels\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除超话顶部标签", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/direct_messages\/user_list\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除消息页列表广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/messageflow\/notice\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除消息页提醒", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/search\/(?:container_timeline|finder)\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除热门微博信息流广告", requires_body=true
+response if ${url} ~= /^https:\/\/api\.weibo\.cn\/2\/searchall\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除发现页搜索结果广告", requires_body=true
+response if ${url} ~= /^https:\/\/bootpreload\.uve\.weibo\.com\/v[12]\/ad\/preload/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除开屏广告 preload", requires_body=true
+response if ${url} ~= /^https:\/\/sdkapp\.uve\.weibo\.com\/interface\/sdk\/sdkad\.php/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除开屏广告 sdkad", requires_body=true
+response if ${url} ~= /^https:\/\/wbapp\.uve\.weibo\.com\/(?:preload\/get_ad|wbapplua\/wbpullad\.lua)/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="移除开屏广告 wbapplua", requires_body=true
+response if ${url} ~= /^https:\/\/new\.vip\.weibo\.cn\/aj\/appicon\/list\?/i then script("https://rucu6.pages.dev/Scripts/weibo.js") with tag="会员图标", requires_body=true
+
+[MITM]
+hostname=*.weibo.cn, *.weibo.com, weibo.com
```
</details>

**amap.lpx**（新增） · +56 / -0

<details>
<summary>展开差异（+56 / -0）</summary>

```diff
@@ -0,0 +1,56 @@
+#!name=高德地图
+#!desc=缺德地图有治了。
+#!author=RuCu6[https://github.com/RuCu6], kokoryh[https://github.com/kokoryh]
+#!icon=https://rucu6.pages.dev/Icons/app/amap.png
+#!date=2026-08-30 10:10
+#!loon_version=3.5.1(978)
+
+[Rule]
+# 移除广告下发请求
+AND, ((URL-REGEX, "^http:\/\/.+\/amdc\/mobileDispatch"), (USER-AGENT, "AMapiPhone*")), REJECT
+
+[Rewrite]
+# 此条可以屏蔽首次进入的天气动效图层 但是会导致足迹不显示地图数据
+#^https:\/\/mps\.amap\.com\/ws\/mps\/scene\? reject-dict
+
+# 导航详情页 - 路线规划、地点详情页、搜索详情页、导航结束页
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search\/new_hotword\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/faas\/amap-navigation\/card-service-(?:car-end|route-plan)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_poi\/tips_adv\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/oss\.amap\.com\/ws\/banner\/lists\/\?/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_business\/process\/marketingOperationStructured\?/i then response.json.delete(["data.commonMaterial", "data.tipsOperationLocation", "data.resourcePlacement"])
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_poi\/homepage\?/i then response.json.delete("history_tags")
+
+# 首页 - 推广卡片、红点角标、右上角动图、搜索框热词、左下角天气、消息横幅
+request if ${url} ~= /^https:\/\/ai\.amap\.com\/v1\/ai_rec\//i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/aos\/main\/page\/product\/list\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/faas\/amap-navigation\/(?:main-page-assets|main-page-location|ridewalk-end-fc|usr-profile-fc\/homeV2)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/(?:mapapi\/hint_text\/offline_data|message\/notice\/list|shield\/search\/new_hotword)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/scene\/recommend\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/valueadded\/weather\/v2\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/sns\.amap\.com\/ws\/msgbox\/pull_mp\?/i then reject_dict(200)
+
+# 打车页 - 红点角标、弹窗、天气图标、推广卡片
+request if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/c3frontend\/af-comment\/contentNearbyCard\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/(?:order\/car\/(?:feedback\/get_card_questions|feedback\/viptips|king_toolbox_car_bubble|remark\/satisfactionConf|rights_information)|tips\/onscene_visual_optimization)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/(?:pay\/web\/paySuccess\/info\/request|transportation\/diversion\/resource\/driving)/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/sharedtrip\/taxi\/order_detail_car_tips\?/i then response.json.delete("data.carTips.data.popupInfo")
+
+[Script]
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/aos\/perception\/publicTravel\/beforeNavi\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除路线规划推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/bus\/plan\/integrate\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除路线规划、导航结束页推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/c3frontend\/(?:af-(?:hotel|launch)\/page\/main|af-nearby\/nearby)/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除导航详情页底部酒店、处理附近页", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/perception\/drive\/(?:routeInfo|routePlan)/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除路线规划推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_bff\/hotword\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除搜索栏推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search_poi\/(?:mps|search\/sp|sug|tips_operation_location)/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除搜索详情页推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/faas\/amap-navigation\/(?:card-service-plan-home|main-page)/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除首页推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/frogserver\/aocs\/updatable\/1\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除首页推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/dsp\/profile\/index\/nodefaasv3\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除我的页面推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/shield\/search\/nearbyrec_smart\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除附近页推广", requires_body=true
+response if ${url} ~= /^https:\/\/m5\.amap\.com\/ws\/valueadded\/alimama\/splash_screen\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除开屏广告", requires_body=true
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/boss\/(?:car\/order\/content_info|order_web\/friendly_information)/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除打车页推广卡片、弹窗", requires_body=true
+response if ${url} ~= /^https:\/\/m5-zb\.amap\.com\/ws\/promotion-web\/resource(\/home)?\?/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除打车页红点角标、天气图标", requires_body=true
+response if ${url} ~= /^https:\/\/(?:info|m5)\.amap\.com\/ws\/shield\/search\/(?:common\/coupon\/info|poi\/detail)/i then script("https://rucu6.pages.dev/Scripts/amap.js") with tag="移除导航详情页推广", requires_body=true
+
+[MITM]
+hostname=*.amap.com
```
</details>

**xiaohongshu.lpx**（新增） · +48 / -0

<details>
<summary>展开差异（+48 / -0）</summary>

```diff
@@ -0,0 +1,48 @@
+#!name=小红书
+#!desc=集美们都在这里当女菩萨。
+#!author=RuCu6[https://github.com/RuCu6], fmz200[https://github.com/fmz200]
+#!icon=https://rucu6.pages.dev/Icons/app/xiaohongshu.png
+#!date=2026-09-14 11:00
+#!loon_version=3.5.1(978)
+
+[Rule]
+AND, ((DOMAIN-SUFFIX, xiaohongshu.com), (PROTOCOL, UDP)), REJECT
+DOMAIN, ads-img-qc.xhscdn.com, REJECT
+DOMAIN, ads-video-al.xhscdn.com, REJECT
+DOMAIN, ads-video-qc.xhscdn.com, REJECT
+DOMAIN, t-ads.xiaohongshu.com, REJECT
+
+[Rewrite]
+# 小红书水印
+request if ${url} ~= /^https:\/\/ci\.xiaohongshu\.com\/system_config\/watermark/i then reject_img(200)
+
+# 惊喜弹窗
+request if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/surprisebox\/(?:get_style|open|submit_action)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.xiaohongshu\.com\/api\/marketing\/box\/trigger\?/i then reject_dict(200)
+
+# 信息流
+request if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/(?:v2\/guide\/user_banner|v3\/note\/guide)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.xiaohongshu\.com\/api\/sns\/(?:v1\/ads\/resource|v2\/hey\/\w+\/hey_gallery)/i then reject_dict(200)
+
+# 搜索页
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/search\/banner_list$/i then response.json.replace("data", `{}`)
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/search\/hot_list$/i then response.json.replace("data.items", `[]`)
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/search\/hint/i then response.json.replace("data.hint_words", `[]`)
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/search\/trending\?/i then response.json.replace(["data.queries", "data.hint_word"], [`[]`, `{}`])
+
+[Script]
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/note\/(?:imagefeed|live_photo\/save)/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除图片和实况照片水印", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/system\/service\/ui\/config\?/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除整体配置 ui", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v1\/system_service\/config\?/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除开屏广告 config", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v2\/system_service\/splash_config/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除开屏广告 splash_config", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v2\/(?:note\/widgets|user\/followings\/followfeed)/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除详情页小部件、关注页感兴趣的人", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v4\/followfeed\?/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除信息流广告", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/v5\/recommend\/user\/follow_recommend\?/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除详情页感兴趣的人", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/(?:v1\/interaction\/comment\/video\/download|v5\/note\/comment\/list)/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除评论区实况照片水印", requires_body=true
+response if ${url} ~= /^https:\/\/edith\.xiaohongshu\.com\/api\/sns\/(?:v2\/note\/feed|v3\/note\/videofeed)/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除图片和视频水印", requires_body=true
+response if ${url} ~= /^https:\/\/(?:edith|rec)\.xiaohongshu\.com\/api\/sns\/v6\/homefeed\?/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除信息流广告", requires_body=true
+response if ${url} ~= /^https:\/\/(?:edith|so)\.xiaohongshu\.com\/api\/sns\/v10\/search\/notes\?/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除搜索页广告", requires_body=true
+response if ${url} ~= /^https:\/\/(?:edith|rec|www)\.xiaohongshu\.com\/api\/sns\/(?:v4\/note\/videofeed|v10\/note\/video\/save)/i then script("https://rucu6.pages.dev/Scripts/xiaohongshu.js") with tag="移除视频水印", requires_body=true
+
+[MITM]
+hostname=ci.xiaohongshu.com, edith.xiaohongshu.com, rec.xiaohongshu.com, so.xiaohongshu.com, www.xiaohongshu.com
```
</details>

**zhihu.lpx**（新增） · +80 / -0

<details>
<summary>展开差异（+80 / -0）</summary>

```diff
@@ -0,0 +1,80 @@
+#!name=知乎
+#!desc=上逼乎, 与世界分享你的装逼故事。
+#!author=RuCu6[https://github.com/RuCu6], blackmatrix7[https://github.com/blackmatrix7]
+#!icon=https://rucu6.pages.dev/Icons/app/zhihu.png
+#!date=2026-08-30 10:10
+#!loon_version=3.5.1(978)
+
+[Rule]
+# 知乎
+DOMAIN, appcloud.zhihu.com, REJECT
+DOMAIN, appcloud2.in.zhihu.com, REJECT
+DOMAIN, crash2.zhihu.com, REJECT
+DOMAIN, lens.zhihu.com, REJECT
+DOMAIN, mqtt.zhihu.com, REJECT
+DOMAIN, sugar.zhihu.com, REJECT
+DOMAIN, zxid-m.mobileservice.cn, REJECT
+IP-CIDR, 103.41.167.237/32, REJECT, no-resolve
+IP-CIDR, 118.89.204.198/32, REJECT, no-resolve
+IP-CIDR, 182.61.194.7/32, REJECT, no-resolve
+IP-CIDR6, 2402:4e00:1200:ed00:0:9089:6dac:96b6/128, REJECT, no-resolve
+
+[Rewrite]
+# 首页 - 悬浮图标、顶部横幅、开屏广告、关注页推荐、推荐信息流、热榜信息流、热榜直播、回答底部卡片
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/commercial_api\//i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/content-distribution-core\/bubble\/common\/settings/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/(?:moments\/lastread|drama\/hot-drama-list)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/root\/window/i then reject_dict(200)
+
+# 会员页面 - 弹窗、悬浮动图
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/(?:bazaar\/float_window|market\/popovers_v2)/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/bazaar\/vip_tab\/header\?/i then response.json.delete(["activity_banner", "activity_window", "vip_tip"])
+
+# 我的页面 - 项目列表、会员卡片
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/me\/guides/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/people\/homepage_entry_v2/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/unlimited\/go\/my_card/i then reject(404)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/appview\/v3\/zhmore/i then reject(404)
+
+# 搜索页 - 关键词、猜你想搜
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/search\/(hot_search|preset_words)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/api\/v4\/search\/clicked_recommendation\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/api\/v4\/search\/related_queries\/(?:article|answer)\/\d+/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/search\/recommend_query\/v2\?/i then response.body.replace(/recommend_queries:\{.+\}/, "recommend_queries:{}")
+
+# 回答详情页 - 评论区顶部、下一个回答
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/comment_v5\/(?:articles|answers)\/\d+\/list-headers/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/prague\/related_suggestion_native\/feed\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/related_recommend\/feed\/waterfall\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/v5\.1\/topics\/answer\/\d+\/relation/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/comment_v5\/(pins\/)?\d+\/root_comment\?/i then response.json.delete("atmosphere_voting_config")
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/questions\/\d+(?:\/answers|\/feeds|\?include=)/i then response.json.jq("del(.ad_info, .data.ad_info?, .query_info) | if (.data | type) == \"array\" then .data |= map(select(.target?.answer_type? // \"\" | tostring | contains(\"paid\") | not)) else . end")
+
+# 其他 - 服务器推送配置
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/ab\/api\/v1\/products\/zhihu\/platforms\/ios\/config/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/ad-style-service\/request/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/appcloud2\.zhihu\.com\/v3\/resource\?group_name=mp/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/link\.zhihu\.com\/\?target=(?:https?)?(?:%3A|:)?(?:\/\/|%2F%2F)?(.*)/i as urlMatch then redirect(302, "http://${urlMatch.1}")
+
+# 网页版去广告
+request if ${url} ~= /^https:\/\/api\.zhihu\.com\/distribute\/rhea\/qa_ad_card\/h5\/recommendation\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/api\/v4\/hot_recommendation/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/api\/v4\/mcn\/v2\/linkcards\?/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/api\/v4\/(?:answers|questions)\/\d+\/related-readings/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/www\.zhihu\.com\/commercial_api\/banners_v3\/mobile_banner/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/zhuanlan\.zhihu\.com\/api\/articles\/\d+\/recommendation/i then reject_dict(200)
+
+[Script]
+response if ${url} ~= /^https:\/\/(?:api|page-info)\.zhihu\.com\/(?:answers|articles)\/v2\/\d+/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除回答底部卡片推广", requires_body=true
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/commercial_api\/app_float_layer/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除首页悬浮图标", requires_body=true
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/feed\/render\/tab\/config\?/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除推荐信息流推广", requires_body=true
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/(?:moments_v3|topstory\/hot-lists\/total|topstory\/recommend)/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除推荐信息流推广", requires_body=true
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/root\/tab/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="精简顶部标签", requires_body=true
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/v2\/topstory\/hot-lists\/everyone-seeing\?/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除热榜信息流推广", requires_body=true
+response if ${url} ~= /^https:\/\/api\.zhihu\.com\/next-(?:bff|data|render)/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除下一个回答推广、评论区顶部推广", requires_body=true
+response if ${url} ~= /^https:\/\/www\.zhihu\.com\/api\/v4\/(?:articles|answers)\/\d+\/recommendations?\?/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="移除回答详情页推广", requires_body=true
+response if ${url} ~= /^https:\/\/appcloud2\.zhihu\.com\/v3\/config/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="拦截服务器推送配置 config", requires_body=true
+response if ${url} ~= /^https:\/\/m-cloud\.zhihu\.com\/api\/cloud\/zhihu\/config\/all\?/i then script("https://rucu6.pages.dev/Scripts/zhihu.js") with tag="拦截服务器推送配置 config all", requires_body=true
+
+[MITM]
+hostname=*.zhihu.com
```
</details>

**cainiao.lpx**（新增） · +62 / -0

<details>
<summary>展开差异（+62 / -0）</summary>

```diff
@@ -0,0 +1,62 @@
+#!name=菜鸟
+#!desc=过滤菜鸟广告。
+#!author=RuCu6[https://github.com/RuCu6]
+#!icon=https://rucu6.pages.dev/Icons/app/cainiao.png
+#!date=2026-01-26 17:00
+#!loon_version=3.4.0(962)
+
+[Rule]
+# 移除广告下发请求
+AND, ((URL-REGEX, "^http:\/\/.+\/amdc\/mobileDispatch"), (USER-AGENT, "Cainiao4iPhone*")), REJECT
+
+DOMAIN, acs4baichuan.m.taobao.com, REJECT
+DOMAIN, adsmind.ugdtimg.com, REJECT
+DOMAIN, amdc.m.youku.com, REJECT
+DOMAIN, api.sm.cn, REJECT
+DOMAIN, apiv4-iyes.youku.com, REJECT
+DOMAIN, baichuan-sdk.alicdn.com, REJECT
+DOMAIN, cad.youku.com, REJECT
+DOMAIN, huichuan-mc.sm.cn, REJECT
+DOMAIN, huichuan.sm.cn, REJECT
+DOMAIN, iyes.youku.com, REJECT
+DOMAIN, m-vali.cp31.ott.cibntv.net, REJECT
+DOMAIN, mc.atm.youku.com, REJECT
+DOMAIN, nbsdk-baichuan.alicdn.com, REJECT
+DOMAIN, pre-acs.youku.com, REJECT
+DOMAIN, vali-g1.cp31.ott.cibntv.net, REJECT
+DOMAIN, vali-ugc.cp31.ott.cibntv.net, REJECT
+DOMAIN, yk-ssp.ad.youku.com, REJECT
+DOMAIN, ykad-data.youku.com, REJECT
+DOMAIN, youku-acs.m.taobao.com, REJECT
+
+[Rewrite]
+# 底部发现页 - 角标
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.app\.home\.tabbar\.marketing\.get\.cn reject-dict
+
+# 首页 - 好物推荐、商品推广、底部标签页、快递详情页、问卷调查、主页图标
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.adkeyword\.get\.cn reject-dict
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.cncommunity\.my\.station\.query\.cn reject-dict
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.nbcps\.presentation\.fetch\.cn reject-dict
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.nbmensa\.research\.researchservice\.(?:acquire|event|close)\.cn reject-dict
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.nbopen\.miniapp\.recommend\.cpc\.cn reject-dict
+^https:\/\/(?:cn-acs\.m|netflow-mtop)\.cainiao\.com\/gw\/mtop\.cainiao\.guoguo\.nbnetflow\.ads\.(?:batch\.show\.v2|click\.reply|expose\.m?reply|index)\.cn reject-dict
+^https:\/\/(?:cn-acs\.m|mtop-bff-mtop)\.cainiao\.com\/gw\/mtop\.cainiao\.nbpresentation\.(?:homepage\.merge|tabbar\.marketing)\.get\.cn reject-dict
+
+# 发现页 - 数字角标、裹裹券
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.com\.cainiao\.cnactivitycenter reject-dict
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.com\.cainiao\.cncreditmarket\.hit\.getactivityhit\.cn reject-dict
+^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.com\.cainiao\.longquan\.place\.getpageresourcecontent\.cn reject-dict
+
+# 支付宝 - 菜鸟小程序
+^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.cainiao\.adx\.flyad\.getad reject-dict
+
+[Script]
+http-response ^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.app\.e2e\.engine\.page\.fetch\.cn script-path=https://rucu6.pages.dev/Scripts/cainiao.js, requires-body=true, tag=移除新版我的页面推广
+http-response ^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.app\.mine\.main\.cn script-path=https://rucu6.pages.dev/Scripts/cainiao.js, requires-body=true, tag=移除我的页面推广
+http-response ^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.cainiao\.nbpresentation\.(?:pickup\.empty\.page|protocol\.homepage)\.get\.cn script-path=https://rucu6.pages.dev/Scripts/cainiao.js, requires-body=true, tag=移除主页图标
+http-response ^https:\/\/cn-acs\.m\.cainiao\.com\/gw\/mtop\.nbfriend\.message\.conversation\.list\.cn script-path=https://rucu6.pages.dev/Scripts/cainiao.js, requires-body=true, tag=移除消息中心推广
+http-response ^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.cainiao\.guoguo\.nbnetflow\.ads\.mshow script-path=https://rucu6.pages.dev/Scripts/cainiao.js, requires-body=true, tag=移除支付宝菜鸟小程序推广
+http-response ^https:\/\/(?:cn-acs\.m|netflow-mtop)\.cainiao\.com\/gw\/mtop\.cainiao\.guoguo\.nbnetflow\.ads\.m?show\.cn script-path=https://rucu6.pages.dev/Scripts/cainiao.js, requires-body=true, tag=移除首页推广
+
+[MITM]
+hostname=*-mtop.cainiao.com, cn-acs.m.cainiao.com, guide-acs.m.taobao.com
```
</details>

**caiyun.lpx**（新增） · +24 / -0

<details>
<summary>展开差异（+24 / -0）</summary>

```diff
@@ -0,0 +1,24 @@
+#!name=彩云天气 Pro
+#!desc=只是为了看个天气而已。app版本 ≤ 7.20.2
+#!author=RuCu6[https://github.com/RuCu6]
+#!icon=https://rucu6.pages.dev/Icons/app/caiyun.png
+#!date=2026-08-30 10:10
+#!loon_version=3.5.1(978)
+
+[Rule]
+DOMAIN, abyss.cyapi.cn, REJECT
+DOMAIN, ad.cyapi.cn, REJECT
+DOMAIN, gather.colorfulclouds.net, REJECT
+
+[Rewrite]
+request if ${url} ~= /^https:\/\/biz\.cyapi\.cn\/(p\/v1\/entries|p\/v1\/trial_card\/info|v2\/product)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/starplucker\.cyapi\.cn\/v3\/(config\/cypage\/\w+\/conditions|notification\/message_center|operation\/homefeatures)/i then reject_dict(200)
+
+[Script]
+request if ${url} ~= /^https:\/\/wrapper\.cyapi\.cn\/v1\/(nafp\/origin_images|satellite)\?/i then script("https://rucu6.pages.dev/Scripts/break/caiyun.js") with tag="彩云会员"
+response if ${url} ~= /^https:\/\/api\.caiyunapp\.com\/v1\/activity\?/i then script("https://rucu6.pages.dev/Scripts/break/caiyun.js") with tag="底部菜单栏", requires_body=true
+response if ${url} ~= /^https:\/\/biz\.cyapi\.cn\/(api\/v1\/user_detail|p\/v1\/vip_info|v2\/user)/i then script("https://rucu6.pages.dev/Scripts/break/caiyun.js") with tag="我的页面", requires_body=true
+response if ${url} ~= /^https:\/\/wrapper\.cyapi\.cn\/v1\/activity\?/i then script("https://rucu6.pages.dev/Scripts/break/caiyun.js") with tag="活动推广", requires_body=true
+
+[MITM]
+hostname=api.caiyunapp.com, *.cyapi.cn
```
</details>

**cloudmusic.lpx**（新增） · +80 / -0

<details>
<summary>展开差异（+80 / -0）</summary>

```diff
@@ -0,0 +1,80 @@
+#!name=网易云音乐
+#!desc=音乐的力量不是用来看广告的。
+#!author=Keywos[https://github.com/Keywos], RuCu6[https://github.com/RuCu6]
+#!icon=https://rucu6.pages.dev/Icons/app/cloudmusic.png
+#!date=2026-08-30 10:10
+#!loon_version=3.5.1(978)
+
+[Argument]
+Music163_VIP_Shared=switch, true, false, tag=网易云音乐共享会员, desc=会员共享开关
+Music163_Cookie=input, "Cookie", tag=Cookie, desc=这里需要输入会员账号 Cookie 的值
+Music163_MConfigInfo=input, "MConfigInfo", tag=MConfigInfo, desc=这里需要输入会员账号 MConfig-Info 的值
+Music163_UserAgent=input, "UserAgent", tag=UserAgent, desc=这里需要输入会员账号 User-Agent 的值
+AIXG = switch, true, false, tag=隐藏 顶部「AI」, desc=是否隐藏开关
+HDTAB = switch, true, false, tag=隐藏 顶部「活动」, desc=是否隐藏开关
+DT=switch, true, false, tag=隐藏 底部「笔记」, desc=是否隐藏开关
+FX=switch, true, false, tag=隐藏 底部「发现」, desc=是否隐藏开关
+GZ=switch, true, false, tag=隐藏 底部「关注」, desc=是否隐藏开关
+MY=switch, true, false, tag=隐藏 底部「漫游」, desc=是否隐藏开关
+SOU=switch, true, false, tag=隐藏 底部「搜索」, desc=是否隐藏开关
+HMPR=switch, true, false, tag=隐藏 首页「音乐合伙人」, desc=是否隐藏开关
+PRCN=switch, true, false, tag=隐藏 首页「你的专属歌单」, desc=是否隐藏开关
+PRDRD=switch, true, false, tag=隐藏 首页「每日推荐」, desc=是否隐藏开关
+PRGG=switch, true, false, tag=隐藏 首页「问候语」, desc=是否隐藏开关
+PRMST=switch, true, false, tag=隐藏 首页「推荐专属歌单」, desc=是否隐藏开关
+PRRK=switch, true, false, tag=隐藏 首页「排行榜」, desc=是否隐藏开关
+PRRR=switch, true, false, tag=隐藏 首页「雷达歌单」, desc=是否隐藏开关
+PRSCVPT=switch, true, false, tag=隐藏 首页「推荐歌单」, desc=是否隐藏开关
+PRST=switch, true, false, tag=隐藏 首页「最近常听」, desc=是否隐藏开关
+LogLevel=select, "info", "off", "error", "warn", "debug", "all", tag=日志级别, desc=切换到 debug 等级即可看到 Settings/handler 内部日志
+
+[Rule]
+DOMAIN, iadmat.nosdn.127.net, REJECT
+DOMAIN, iadmatapk.nosdn.127.net, REJECT
+DOMAIN, iadmusicmat.music.126.net, REJECT
+DOMAIN, iadmusicmatvideo.music.126.net, REJECT
+DOMAIN, ipv4.music.163.com, REJECT
+DOMAIN, ipv6.music.163.com, REJECT
+
+[Rewrite]
+# 开屏广告
+response if ${url} ~= /^https?:\/\/interface\d?\.music\.163\.com\/e?api\/(ocpc\/)?ad\//i then response.body.mock("text", "{}", 200)
+
+# 今日运势 商城 Beat专区 音乐收藏家 | type:ACTIVITY | 低至5.2折
+request if ${url} ~= /^https?:\/\/interface\d?\.music\.163\.com\/eapi\/(?:delivery\/(batch-)?deliver|moment\/tab\/info\/|side-bar\/mini-program\/music-service\/account|yunbei\/account\/entrance\/)/i then reject_dict(200)
+
+# 播放页 歌名下方 乐迷团｜关注｜播放页提示｜音乐应用红点｜播放提示
+request if ${url} ~= /^https?:\/\/interface\d?\.music\.163\.com\/eapi\/(?:community\/friends\/fans-group\/artist\/group\/|mine\/applet\/redpoint|music\/songshare\/text\/recommend\/|resniche\/position\/play\/new\/|resniche\/tspopup\/show|resource\/comments?\/musiciansaid\/|user\/sub\/artist)/i then reject_dict(200)
+request if ${url} ~= /^https?:\/\/interface\d?\.music\.163\.com\/eapi\/(?:ios\/version|mlivestream\/entrance\/playpage\/|link\/position\/show\/strategy|link\/scene\/show\/resource|v1\/content\/exposure\/comment\/banner\/)/i then reject_dict(200)
+
+# 搜索页 搜索词 热搜卡片 猜你喜欢 我的应用下方提醒
+request if ${url} ~= /^https?:\/\/interface\d?\.music\.163\.com\/w?eapi\/(?:activity\/bonus\/playpage\/time\/query|resource-exposure\/|search\/(?:chart\/|rcmd\/keyword\/|specialkeyword\/))/i then reject_dict(200)
+response if ${url} ~= /^https?:\/\/interface\d?\.music\.163.com\/w?e?api\/search\/default/i then response.body.mock("text", "{}", 200)
+
+# 主页播客推荐
+request if ${url} ~= /^https:\/\/interface\d\.music\.163\.com\/eapi\/my\/podcast\/tab\/recommend/i then reject_dict(200)
+
+[Script]
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/(?:album\/|v1\/artist\/top\/song|v3\/discovery\/recommend\/songs) script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=播放会员歌曲, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/v3\/song\/detail script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=播放会员歌曲, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/song\/(?:chorus|enhance\/|play\/|type\/detail\/get) script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=播放会员歌曲, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/playermode\/ script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=播放器会员皮肤, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/search\/(?:complex\/page|complex\/rec\/song\/get|song\/list\/page) script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=搜索结果会员歌曲, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/vipnewcenter\/app\/resource\/newaccountpage script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=侧边栏会员等级, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/w?e?api\/(homepage\/|v6\/)?playlist\/(?!(?:delete|subscribe|unsubscribe)) script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=歌单列表会员认证, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+http-request ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/vipauth\/app\/auth\/(soundquality\/)?query script-path=https://rucu6.pages.dev/Scripts/break/header.js, requires-body=false, binary-body-mode=false, tag=会员认证, argument=[{Music163_Cookie},{Music163_MConfigInfo},{Music163_UserAgent}], enable={Music163_VIP_Shared}
+
+# 以上为会员部分,以下为非会员部分
+
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/(?:batch|v2\/resource\/comment\/floor\/get) script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=评论区、热推、有话想说、分享一下、歌曲下的祝福等小提示, argument=[{LogLevel}]
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/(?:homepage\/block\/page|link\/page\/rcmd\/(?:block\/resource\/multi\/refresh|resource\/show)) script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=首页推荐, argument=[HMPR=switch, true, false, tag=隐藏 首页「音乐合伙人」, desc=是否隐藏开关, argument=[{HMPR},{PRCN},{PRDRD},{PRGG},{PRMST},{PRRK},{PRRR},{PRSCVPT},{PRST},{LogLevel}]
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/link\/home\/framework\/tab script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=底部选项卡, argument=[{DT},{FX},{GZ},{MY},{SOU},{LogLevel}]
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/link\/home\/framework\/top\/tab script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=顶部选项卡, argument=[{AIXG},{HDTAB},{LogLevel}]
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/link\/page\/discovery\/resource\/show script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=发现页, argument=[{LogLevel}]
+# http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/song\/play\/more\/list\/ script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=播放音效
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/link\/position\/show\/resource script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=我的页面, argument=[{LogLevel}]
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/user\/follow\/users\/mixed\/get script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=显示未关注你的人, argument=[{LogLevel}]
+http-response ^https?:\/\/interface\d?\.music\.163\.com\/eapi\/vipactivity\/app\/cashier\/setting\/get script-path=https://rucu6.pages.dev/Scripts/music163.js, requires-body=true, binary-body-mode=true, tag=收银台广告, argument=[{LogLevel}]
+
+[MITM]
+hostname=interface*.music.163.com
```
</details>

**myblockads.lpx**（新增） · +518 / -0

<details>
<summary>展开差异（+518 / -0）</summary>

```diff
@@ -0,0 +1,518 @@
+#!name=MyBlockAds
+#!desc=Walalala 自用去广告大合集。
+#!author=RuCu6[https://github.com/RuCu6]
+#!icon=https://rucu6.pages.dev/Icons/app/walalala.png
+#!date=2026-10-07 10:00
+#!loon_version=3.5.1(978)
+
+[Rule]
+# ======= 0 ======= #
+# 12306
+DOMAIN, ad.12306.cn, DIRECT
+
+# ======= A ======= #
+# 阿里巴巴
+AND, ((URL-REGEX, "^http:\/\/.+\/amdc\/mobileDispatch"), (USER-AGENT, "Alibaba*")), REJECT
+DOMAIN-SUFFIX, ut.taobao.com, REJECT
+DOMAIN, dns.alidns.com, REJECT
+DOMAIN, ems.youku.com, REJECT
+DOMAIN, hudong.alicdn.com, REJECT
+DOMAIN, ossgw.alicdn.com, REJECT
+IP-CIDR, 203.107.1.1/24, REJECT, no-resolve
+
+# Apple
+DOMAIN, ca.iadsdk.apple.com, DIRECT
+DOMAIN-SUFFIX, ads.internal.unity3d.com, REJECT
+DOMAIN-SUFFIX, ads.prd.ie.internal.unity3d.com, REJECT
+DOMAIN-SUFFIX, advp.apple.com, REJECT
+DOMAIN-SUFFIX, iad-apple.com, REJECT
+DOMAIN-SUFFIX, iadsdk.apple.com, REJECT
+DOMAIN-SUFFIX, unityads.unity3d.com, REJECT
+DOMAIN, advertising.apple.com, REJECT
+DOMAIN, api-adservices.apple.com, REJECT
+DOMAIN, apple.comscoreresearch.com, REJECT
+DOMAIN, banners.itunes.apple.com, REJECT
+DOMAIN, iad.apple.com, REJECT
+DOMAIN, iadcontent.apple.com, REJECT
+DOMAIN, iadctest.qwapi.com, REJECT
+DOMAIN, iadmoo.apple.com, REJECT
+DOMAIN, iadworkbench.apple.com, REJECT
+DOMAIN, launch.apple.com, REJECT
+DOMAIN, qwapi.apple.com, REJECT
+
+# ======= B ======= #
+# 百度
+DOMAIN-SUFFIX, duapps.com, REJECT
+DOMAIN-SUFFIX, cpro.baidu.com, REJECT
+DOMAIN-SUFFIX, pos.baidu.com, REJECT
+DOMAIN, afd.baidu.com, REJECT
+DOMAIN, als.baidu.com, REJECT
+DOMAIN, duclick.baidu.com, REJECT
+DOMAIN, mobads.baidu.com, REJECT
+DOMAIN, mobads-logs.baidu.com, REJECT
+DOMAIN, nadvideo2.baidu.com, REJECT
+DOMAIN, nsclick.baidu.com, REJECT
+
+# 百度地图
+DOMAIN, afd.baidu.com, REJECT
+DOMAIN, afdconf.baidu.com, REJECT
+DOMAIN, lc.map.baidu.com, REJECT
+IP-CIDR, 180.76.76.112/32, REJECT, no-resolve
+IP-CIDR, 180.76.76.200/32, REJECT, no-resolve
+
+# 百度网盘
+AND, ((DOMAIN-SUFFIX, pan.baidu.com), (PROTOCOL, TCP)), REJECT
+
+# ======= C ======= #
+# 昌原云充
+DOMAIN, m.adyounger.com, REJECT
+
+# Clue
+#DOMAIN, api.helloclue.com, REJECT
+#DOMAIN, brahe.apptimize.com, REJECT
+#DOMAIN, collector.clue.run, REJECT
+#DOMAIN, images.ctfassets.net, REJECT
+#DOMAIN, mapi.apptimize.com, REJECT
+#DOMAIN, md-i-s.apptimize.com, REJECT
+
+# ======= D ======= #
+# DNS 无响应
+DOMAIN, adttrackingprd.hwwt8.com, REJECT
+# 懂车帝
+DOMAIN, 1194c00001-0.m.ctrmi.cn, REJECT
+DOMAIN, api.edimob.com, REJECT
+# 豆瓣
+IP-CIDR, 119.29.29.90/32, REJECT, no-resolve
+
+# ======= F ======= #
+# 放松双眼
+DOMAIN, adservice.sigmob.cn, REJECT
+
+# ======= G ======= #
+# 工商银行
+DOMAIN-SUFFIX, mall.icbc.com.cn, REJECT
+DOMAIN, pageviewp.icbc.com.cn, REJECT
+
+# 广告联盟
+AND, ((DOMAIN-KEYWORD, -misc-), (DOMAIN-SUFFIX, zijieapi.com)), REJECT
+AND, ((DOMAIN-KEYWORD, adx-), (DOMAIN-SUFFIX, statisticslinks.com)), REJECT
+AND, ((DOMAIN-KEYWORD, mssdk), (DOMAIN-SUFFIX, zijieapi.com)), REJECT
+DOMAIN-KEYWORD, -ad-sign.byteimg.com, REJECT
+DOMAIN-KEYWORD, -ad., REJECT
+DOMAIN-KEYWORD, -ads-, REJECT
+DOMAIN-KEYWORD, ads.g.doubleclick, REJECT
+DOMAIN-KEYWORD, adservice, REJECT
+DOMAIN-KEYWORD, asiad.byteactivity, REJECT
+DOMAIN-KEYWORD, open.douyin.com, REJECT
+DOMAIN-KEYWORD, pangolin-dsp-toutiao, REJECT
+DOMAIN-KEYWORD, pangolin-sdk-toutiao, REJECT
+DOMAIN-KEYWORD, pangolin.snssdk.com, REJECT
+DOMAIN-KEYWORD, pglstatp-toutiao, REJECT
+DOMAIN-SUFFIX, adintl.cn, REJECT
+DOMAIN-SUFFIX, ads.linkedin.com, REJECT
+DOMAIN-SUFFIX, ads.vungle.com, REJECT
+DOMAIN-SUFFIX, adservice.google.com, REJECT
+DOMAIN-SUFFIX, adukwai.com, REJECT
+DOMAIN-SUFFIX, adx.hubcloud.com.cn, REJECT
+DOMAIN-SUFFIX, anythinktech.com, REJECT
+DOMAIN-SUFFIX, applovin.com, REJECT
+DOMAIN-SUFFIX, applvn.com, REJECT
+DOMAIN-SUFFIX, appsflyer.com, REJECT
+DOMAIN-SUFFIX, appsflyersdk.com, REJECT
+DOMAIN-SUFFIX, googleadservices.com, REJECT
+DOMAIN-SUFFIX, googleadsserving.cn, REJECT
+DOMAIN-SUFFIX, googlesyndication.com, REJECT
+DOMAIN-SUFFIX, googletagservices.com, REJECT
+DOMAIN-SUFFIX, kuaishouzt.com, REJECT
+DOMAIN-SUFFIX, mdt.qq.com, REJECT
+DOMAIN-SUFFIX, miaozhen.com, REJECT
+DOMAIN-SUFFIX, ubixioe.com, REJECT
+DOMAIN-SUFFIX, unityads.unity3d.com, REJECT
+DOMAIN-SUFFIX, v.smtcdns.com, REJECT
+DOMAIN, ad.toutiao.com, REJECT
+DOMAIN, ad.zijieapi.com, REJECT
+DOMAIN, adapi.izuiyou.com, REJECT
+DOMAIN, adcdn6.tencentmusic.com, REJECT
+DOMAIN, adsmartget.guangtuikeji.com, REJECT
+DOMAIN, adtracker.adfunlink.com, REJECT
+DOMAIN, alphas.adxvip.com, REJECT
+DOMAIN, baichuan-sdk.alicdn.com, REJECT
+DOMAIN, df.tanx.com, REJECT
+DOMAIN, dig.bdurl.net, REJECT
+DOMAIN, dm.bytedance.com, REJECT
+DOMAIN, dm.pstatp.com, REJECT
+DOMAIN, dm.toutiao.com, REJECT
+DOMAIN, dsp-x.jd.com, REJECT
+DOMAIN, dsp.toutiao.com, REJECT
+DOMAIN, et.tanx.com, REJECT
+DOMAIN, gdfp.gifshow.com, REJECT
+DOMAIN, images.pinduoduo.com, REJECT
+DOMAIN, init.supersonicads.com, REJECT
+DOMAIN, janapi.jd.com, REJECT
+DOMAIN, lf-ad-ies.bytecdn.cn, REJECT
+DOMAIN, lf-leads-fe-scm.bytecdn.com, REJECT
+DOMAIN, mercury-gateway.ixiaochuan.cn, REJECT
+DOMAIN, mon.toutiao.com, REJECT
+DOMAIN, mon.toutiaocloud.com, REJECT
+DOMAIN, mon.toutiaocloud.net, REJECT
+DOMAIN, mon.zijieapi.com, REJECT
+DOMAIN, mssdk.bytedance.com, REJECT
+DOMAIN, mssdk.volces.com, REJECT
+DOMAIN, music.y.qq.com, REJECT
+DOMAIN, open.e.kuaishou.cn, REJECT
+DOMAIN, open.e.kuaishou.com, REJECT
+DOMAIN, open.kuaishou.com, REJECT
+DOMAIN, pagead2.googlesyndication-cn.com, REJECT
+DOMAIN, pagead2.googlesyndication.com, REJECT
+#DOMAIN, s3.pstatp.com, REJECT
+DOMAIN, s3a.pstatp.com, REJECT
+DOMAIN, sdk.e.qq.com, REJECT
+DOMAIN, skan.singular.net, REJECT
+DOMAIN, tangram.e.qq.com, REJECT
+DOMAIN, tnc3-alisc1.zijieapi.com, REJECT
+DOMAIN, tosv.boe.byted.org, REJECT
+DOMAIN, tosv.byted.org, REJECT
+DOMAIN, ws.tapjoyads.com, REJECT
+
+# ======= H ======= #
+# 海尔智家
+#DOMAIN-SUFFIX, ehaier.com, REJECT
+
+# 盒马
+AND, ((URL-REGEX, "^http:\/\/.+\/amdc\/mobileDispatch"), (USER-AGENT, "Hema4iPhone*")), REJECT
+
+# httpdns
+DOMAIN, hdns.ksyun.com, REJECT
+
+# ======= J ======= #
+# 驾考宝典
+DOMAIN, scs.kakamobi.cn, REJECT
+
+# 极简排班
+DOMAIN-SUFFIX, admobile.top, REJECT
+DOMAIN-SUFFIX, tianmu.mobi, REJECT
+DOMAIN, st.appsad.cn, REJECT
+DOMAIN, tracking.adx.xlqeai.com, REJECT
+
+# 建设银行
+DOMAIN-KEYWORD, adv.ccb.com, REJECT
+
+# 京东
+DOMAIN, dns.jd.com, REJECT
+IP-CIDR, 101.124.19.122/32, REJECT, no-resolve
+IP-CIDR6, 2402:db40:5100:1011::5/128, REJECT, no-resolve
+URL-REGEX, "^http:\/\/\w{32}\.jddebug\.com\/diagnose\?", REJECT
+
+# ======= L ======= #
+# 蓝奏云
+DOMAIN, statics.woozooo.com, REJECT
+
+# ======= M ======= #
+# 猫眼
+DOMAIN, catdot.dianping.com, REJECT
+
+# 美团
+DOMAIN, maplocatesdksnapshot.d.meituan.net, REJECT
+DOMAIN, metrics-picture.d.meituan.net, REJECT
+IP-CIDR, 103.37.155.60/32, REJECT, no-resolve
+
+# 美颜相机
+DOMAIN, aaid.uyunad.com, REJECT
+DOMAIN, adui.tg.meitu.com, REJECT
+
+# 墨迹天气
+DOMAIN, ad.api.moji.com, REJECT
+DOMAIN, adlaunch.moji.com, REJECT
+DOMAIN, ads.mojicdn.com, REJECT
+DOMAIN, fcard.api.moji.com, REJECT
+DOMAIN, mcmn.api.moji.com, REJECT
+DOMAIN, mcs.api.moji.com, REJECT
+DOMAIN, mmqn.api.moji.com, REJECT
+DOMAIN, v1.log.moji.com, REJECT
+DOMAIN, vdo.api.moji.com, REJECT
+DOMAIN, ztoken.uyunad.com, REJECT
+
+# ======= N ======= #
+# 农商银行防代理检测
+DOMAIN, msmp.abchina.com.cn, REJECT
+
+# ======= O ======= #
+# Outlook
+DOMAIN-SUFFIX, adnxs-simple.com, REJECT
+DOMAIN-SUFFIX, adnxs.com, REJECT
+
+# ======= Q ======= #
+# 其他
+DOMAIN, affcpatrk.com, REJECT
+
+# ======= S ======= #
+# 什么值得买
+DOMAIN, api.zuihuimai.com, REJECT
+
+# 数字联盟
+DOMAIN-SUFFIX, shuzilm.cn, REJECT
+
+# Speedtest
+DOMAIN-KEYWORD, -adsystem.com, REJECT
+DOMAIN, ads.pubmatic.com, REJECT
+DOMAIN, id.hadron.ad.gt, REJECT
+
+# ======= T ======= #
+# 特来电
+DOMAIN, target.ads.jihuoniao.com, REJECT
+
+# 腾讯
+DOMAIN-KEYWORD, trace.qq.com, REJECT
+DOMAIN-KEYWORD, trace.video.qq.com, REJECT
+DOMAIN-SUFFIX, e.qq.com, REJECT
+DOMAIN-SUFFIX, gdt.qq.com, REJECT
+DOMAIN-SUFFIX, gdtimg.com, REJECT
+DOMAIN-SUFFIX, l.qq.com, REJECT
+DOMAIN-SUFFIX, ugdtimg.com, REJECT
+DOMAIN, ad.tencentvideo.com, REJECT
+DOMAIN, adsmind.apdcdn.tc.qq.com, REJECT
+DOMAIN, adsmind.gdtimg.com, REJECT
+DOMAIN, adsmind.tc.qq.com, REJECT
+DOMAIN, adsmind.ugdtimg.com, REJECT
+DOMAIN, adstats.tencentvideo.com, REJECT
+DOMAIN, huatuocode.huatuo.qq.com, REJECT
+#DOMAIN, info4.video.qq.com, REJECT
+DOMAIN, info6.video.qq.com, REJECT
+DOMAIN, ios.bugly.qq.com, REJECT
+DOMAIN, ios.video.mpush.qq.com, REJECT
+DOMAIN, livep.l.t002.ottcn.com, REJECT
+DOMAIN, otheve.beacon.qq.com, REJECT
+DOMAIN, pgdt.gtimg.cn, REJECT
+DOMAIN, pgdt.gtimg.com, REJECT
+DOMAIN, pgdt.ugdtimg.com, REJECT
+DOMAIN, pro.bugly.qq.com, REJECT
+DOMAIN, qzs.gdtimg.com, REJECT
+DOMAIN, qzs.qq.com, REJECT
+DOMAIN, rmonitor.qq.com, REJECT
+DOMAIN, sdk.e.qq.com, REJECT
+DOMAIN, sdkconfig.video.qq.com, REJECT
+DOMAIN, splashqqlive.gtimg.com, REJECT
+DOMAIN, tmead.y.qq.com, REJECT
+DOMAIN, tmeadbak.y.qq.com, REJECT
+DOMAIN, tmeadcomm.y.qq.com, REJECT
+DOMAIN, tpns.qq.com, REJECT
+DOMAIN, wa.gtimg.com, REJECT
+DOMAIN, wup.imtt.qq.com, REJECT
+IP-CIDR, 47.110.187.87/32, REJECT, no-resolve
+
+# 腾讯音乐
+DOMAIN, adserviceretry.kglink.cn, DIRECT
+DOMAIN, ad.tencentmusic.com, REJECT
+DOMAIN, ads.service.kugou.com, REJECT
+DOMAIN, adserviceretry.kugou.com, REJECT
+DOMAIN, adsfile.bssdlbig.kugou.com, REJECT
+DOMAIN, adsfilebssdlbig.tx.kugou.com, REJECT
+DOMAIN, adstats.tencentmusic.com, REJECT
+DOMAIN, g.koowo.com, REJECT
+DOMAIN, kgmobilestat.kugou.com, REJECT
+DOMAIN, kgmobilestatbak.kugou.com, REJECT
+DOMAIN, mobilead.kuwo.cn, REJECT
+DOMAIN, mobilelog.kugou.com, REJECT
+DOMAIN, rich.kuwo.cn, REJECT
+DOMAIN, splashimgbssdl.yun.kugou.com, REJECT
+DOMAIN, tmead.y.qq.com, REJECT
+
+# 天猫精灵
+AND, ((URL-REGEX, "^http:\/\/.+\/amdc\/mobileDispatch"), (USER-AGENT, "TmallGenie*")), REJECT
+
+# ======= W ======= #
+# 万能钥匙
+DOMAIN-SUFFIX, ads.umeng.com, REJECT
+DOMAIN-SUFFIX, aishuttler.com, REJECT
+DOMAIN-SUFFIX, wkanx.com, REJECT
+
+# 微信
+DOMAIN-SUFFIX, wxs.qq.com, REJECT
+DOMAIN, badjs.weixinbridge.com, REJECT
+DOMAIN, dns.weixin.qq.com.cn, REJECT
+
+# ======= X ======= #
+# 迅雷 解除版权限制
+#DOMAIN, hub5btmain.v6.shub.sandai.net, REJECT
+#DOMAIN, hub5emu.v6.shub.sandai.net, REJECT
+#DOMAIN, hub5idx.v6.shub.sandai.net, REJECT
+
+# ======= Y ======= #
+# 移花宫
+DOMAIN-SUFFIX, vsdrwee.com, REJECT
+DOMAIN, carlinaframh.com, REJECT
+DOMAIN, tong.8888888888.bid, REJECT
+AND, ((OR, ((DOMAIN-KEYWORD, kc.), (DOMAIN-KEYWORD, kcc.), (DOMAIN-KEYWORD, kg.))), (DEST-PORT, 8008)), REJECT
+
+# 云闪付 开屏广告
+DOMAIN, ads.95516.com, REJECT
+DOMAIN, switch.cup.com.cn, REJECT
+
+# Yandex
+DOMAIN, yandexmetrica.com, REJECT
+
+[Rewrite]
+# 爱思助手 //list-app-m.i4.cn
+request if ${url} ~= /^https:\/\/list-app-m\.i4\.cn\/(?:adclickcb|getHotSearchList|getopfstadinfo)\.xhtml/i then reject(404)
+
+# 阿里云盘 //*api.alipan.com, member.alipan.com
+request if ${url} ~= /^https:\/\/api\.alipan\.com\/adrive\/v1\/file\/getTopFolders/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/member\.alipan\.com\/v2\/activity\/sign_in_luckyBottle/i then reject_dict(200)
+
+# 阿里巴巴 //acs.m.taobao.com, heic.alicdn.com, guide-acs.m.taobao.com, poplayer.template.alibaba.com
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.fliggy\.crm\.screen\.(?:allresource|predict)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alibaba\.advertisementservice\.getadv/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alimama\.etao\.config\.query\/.+?etao_advertise/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alimusic\.common\.mobileservice\.startinit/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.etao\.noah\.query\/.+tao_splash/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.film\.mtopadvertiseapi\.queryadvertise/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.o2o\.ad\.gateway\.get/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/acs\.m\.taobao\.com\/gw\/mtop\.trip\.activity\.querytmsresources/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.cainiao\.adx\.flyad\.getad/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.relationrecommend\.pailitaorecommend\.recommend/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.taobao\.(?:volvo\.secondfloor\.getconfig|shot\.resources\.load|wireless\.home\.(newface|splash)\.awesome\.get)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/(?:gw|heic)\.alicdn\.com\/imgextra\/i\d\/\d*\/?[\w!]+-\d-(?:octopus|tps)-(?:1080|1125)-\d{4}\.(?:jpg|png)_(?:1\d{3}|9\d{2})x(?:\d|1\d{3}|9\d{2})q[59]0/i then reject_dict(200)
+
+# 百度云 //pan.baidu.com
+request if ${url} ~= /^https:\/\/pan\.baidu\.com\/(?:act\/|aipic\/|aisearch\/|api\/getsyscfg\?|buy\/adx?\/|rest\/)/i then reject_dict(200)
+
+# 昌原云充 五代十路 //www.washpayer.com
+response if ${url} ~= /^http:\/\/ad\.5tao5ai\.com\/common\/getReceipt\?/i then response.json.delete("payload.adInfo")
+request if ${url} ~= /^https:\/\/www\.washpayer\.com\/(?:ad\/getBannerAd|ad\/user-adword|user\/getBannerList)/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/www\.washpayer\.com\/common\/getReceipt/i then response.json.delete("payload.adInfo")
+
+# 东风日产 //oneapph5.dongfeng-nissan.com.cn
+request if ${url} ~= /^https:\/\/oneapph5\.dongfeng-nissan\.com\.cn\/mb-gw\/(?:dndc-gateway\/nissan\/platform\/api\/advertisement\/app\/ad-content|ly-mp-iov-forwarding-service\/iov\/login\/advertapp\/listByCarSeries)/i then reject_dict(200)
+
+# 豆瓣 //api.douban.com, img3.doubanio.com, qnmob3.doubanio.com
+request if ${url} ~= /^https:\/\/api\.douban\.com\/v2\/app_ads\/splash\w+/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/(?:img|qnmob)3\.doubanio\.com\/view\/dale-online\/dale_ad\/public\/\w+/i then reject_dict(200)
+
+# 工商银行 //image.mybank.icbc.com.cn
+
+# 和风天气 //hfapp-service.qweather.net
+request if ${url} ~= /^https:\/\/hfapp-service\.qweather\.net\/v2\.0\/app\/ad\/list\?/i then reject_dict(200)
+
+# 盒马
+request if ${url} ~= /^https:\/\/acs-m\.freshippo\.com\/gw\/mtop\.wdk\.render\.querysinglepage\//i then reject_dict(200)
+
+# 建设银行
+request if ${url} ~= /^http:\/\/image1\.ccb\.com\/newsinfo\/eBranch\/check\/(?:nf\/newfin\/activity|po\/poortheme\/activity)\/\w+\.png/i then reject(404)
+
+# 交管12123 //gab.122.gov.cn
+request if ${url} ~= /^https:\/\/gab\.122\.gov\.cn\/eapp\/m\/sysquery\/adver/i then reject_dict(200)
+
+# 酷安 //api.coolapk.com
+request if ${url} ~= /^https:\/\/api\.coolapk\.com\/v6\/search\?.*type=hotSearch/i then reject_dict(200)
+
+# 猫眼 //p0.pipi.cn
+request if ${url} ~= /^https:\/\/p0\.pipi\.cn\/(?:adAdmin|mediaplus\/maoyantong_ads_fe)\/\w+\.jpe?g\?imageMogr2\/quality\//i then reject_dict(200)
+request if ${url} ~= /^https:\/\/p0\.pipi\.cn\/(?:adAdmin|mediaplus\/maoyantong_ads_fe)\/\w+\.(?:jpe?g|png)\?imageMogr2\/thumbnail\/(?:860x0|880x0|!165x165|!1049x1169)/i then reject_dict(200)
+
+# 墨迹天气 //mme.api.moji.com, sns.api.moji.com
+response if ${url} ~= /^https:\/\/mme\.api\.moji\.com\/json\/entrance\/list$/i then response.json.jq("del(.entrance_region_res_list[] | select(.region_name == \"皇冠区域\" or .region_name == \"banner区\")) | .entrance_region_res_list[].entrance_res_list |= if . then map(select(.entrance_name | . != \"墨迹钱包\" and . != \"墨圈\")) else . end")
+request if ${url} ~= /^https:\/\/sns\.api\.moji\.com\/(?:forum|user\/dynamic_v[89]\/json)\//i then reject_dict(200)
+
+# 每日万年历
+request if ${url} ~= /^http:\/\/app-cdn\.2q10\.com\/app\/ical\/honored\?/i then reject_dict(200)
+
+# 美团 & 美团外卖 //flowplus.meituan.net, img.meituan.net, s3plus.meituan.net
+request if ${url} ~= /^http:\/\/wmapi\.meituan\.com\/api\/v7\/(?:loadInfo|openscreen|startpicture)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/flowplus\.meituan\.net\/v1\/mss_\w+\/linglong\/\d+\.jpg/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/img\.meituan\.net\/bizad\/bizad_brandCpt_\d+\.jpg/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/s3plus\.meituan\.net\/ocean-blk-index\/index\/blk_conf_\d+\.json/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/s3plus\.meituan\.net\/v1\/mss_\w+\/(?:brandcpt-vedio|waimai-alita)\/\w+\.zip$/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/s3plus\.meituan\.net\/v1\/mss_\w+\/nebulafile\/\w+/i then reject_dict(200)
+
+# 米家 //home.mi.com
+request if ${url} ~= /^https:\/\/home\.mi\.com\/cgi-op\/api\/v1\/recommendation\/(?:banner|carousel\/banners|myTab|openingBanner)/i then reject_dict(200)
+
+# Reddit //gql.reddit.com, gql-fed.reddit.com
+response if ${url} ~= /^https:\/\/gql(-fed)?\.reddit\.com/i then response.json.jq("jq-path=https://rucu6.pages.dev/JQLang/reddit.jq")
+
+# 太平洋寿险 //a.cpiccdn.com
+request if ${url} ~= /^https:\/\/a\.cpiccdn\.com\/config-center\/api\/configfile\/images\/\d{8}\/\d{13}_(?:(?:630|945|1035)_\d{2,4}|123_48|136_136|207_210|408_408|750_750|1125_\d{4})\.(gif|jpg|png)$/i then reject_dict(200)
+
+# 网上国网 //osg-service.sgcc.com.cn
+request if ${url} ~= /^https:\/\/osg-service\.sgcc\.com\.cn:18600\/emss-pfa-appset-front\/bootpageoutter\//i then reject_dict(200)
+
+# 下厨房 //api.xiachufang.com
+request if ${url} ~= /^https:\/\/api\.xiachufang\.com\/v2\/ad\//i then reject_dict(200)
+response if ${url} ~= /^https:\/\/api\.xiachufang\.com\/v2\/homepage\/paged_waterfall_recommendations\.json/i then response.json.jq(".multiplex_cells |= map(select(.recommendation_cell.label != \"广告\"))")
+
+# 微信 //mp.weixin.qq.com
+request if ${url} ~= /^https:\/\/mp\.weixin\.qq\.com\/mp\/(?:cps_product_info|getappmsgad|getbizbanner|jsmonitor|masonryfeed|relatedarticle|relatedsearchword)/i then reject_dict(200)
+
+# 小米音箱 //marketing-aibox.v.mitvos.com
+request if ${url} ~= /^https:\/\/marketing-aibox\.v\.mitvos\.com\/(?:advertise|payGuide\/halfScreenMulti)\//i then reject_dict(200)
+
+# 小米商城 //api.m.mi.com, shop-api.retail.mi.com, xiaomishop.retail.mi.com
+response if ${url} ~= /^https:\/\/api\.m\.mi\.com\/v1\/order\/expressView/i then response.json.delete("data.bottom.ad_info")
+request if ${url} ~= /^https:\/\/api\.m\.mi\.com\/(?:v1\/(?:app\/popup_info|home\/page_feed|home\/recommendBlank|misearch\/search_input|product\/recommendv2)|v2\/search\/search_default)/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/act\/mishopSearch\/mainSearch/i then response.json.replace("data.recProductList", `[]`)
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/home\/v1\/index/i then response.json.delete(["data.floors[0].data.left_icon_config", "data.floors[0].data.right_icon_config"])
+response if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/usercenter\/personalHome/i then response.json.delete("data.carouselAD")
+request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/mf\/(?:cart|home|personal)\/recommend/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/(?:act\/mishopSearch\/searchInput|mf\/home\/v1\/feed)/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/shop-api\.retail\.mi\.com\/mtop\/navi\/(?:rec\/merge\/|skywheel\/(?:homePage\/bottomFloatLayer|mishop\/splash|shop\/resourceAms|ucenter\/pendant|ucenter\/popup))/i then reject_dict(200)
+request if ${url} ~= /^https:\/\/xiaomishop\.retail\.mi\.com\/mtop\/xiaomishop\/product\/compose/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/xiaomishop\.retail\.mi\.com\/mtop\/xiaomishop\/product\/info/i then response.json.delete(["data.carouselAdInfo", "data.product.floatWindow"])
+
+# 星星充电 //gateway.sccncdn.com, gateway.starcharge.com
+request if ${url} ~= /^https:\/\/gateway\.sccncdn\.com\/app\/v2\/apiV2\/advertisement\/marke\/list\//i then reject_dict(200)
+request if ${url} ~= /^https:\/\/gateway\.starcharge\.com\/app\/(?:api\/advertisement|v2\/apiV2\/advertisement\/marke)\/list/i then reject_dict(200)
+
+# 迅雷 //api-shoulei-ssl.xunlei.com, conf-m-ssl.xunlei.com
+request if ${url} ~= /^https:\/\/api-shoulei-ssl\.xunlei\.com\/flowhub\/v1\/slots:batchGet/i then reject_dict(200)
+response if ${url} ~= /^https:\/\/conf-m-ssl\.xunlei\.com\/external\/[0-9-a-z]+\?/i then response.json.delete("values.me_config.common_service_list")
+
+# 邮储银行 //login-service.mobile-bank.psbc.com
+request if ${url} ~= /^https:\/\/login-service\.mobile-bank\.psbc\.com\/sn10\/api\/public\/v1\/(?:getStartUpAdvPicture|qryPopInfo)\//i then reject_dict(200)
+
+# 云闪付 //wallet.95516.com
+request if ${url} ~= /^https:\/\/wallet\.95516\.com(:10533)?\/s\/wl\/icon\/large\/1/i then reject(404)
+
+[Script]
+# 12306 //ad.12306.cn, mobile.12306.cn
+request if ${url} ~= /^https:\/\/ad\.12306\.cn\/ad\/ser\/getAdList$/i then script("https://rucu6.pages.dev/Scripts/12306.js") with tag="12306_splash", requires_body=true
+request if ${url} ~= /^https:\/\/mobile\.12306\.cn\/otsmobile\/app\/mgs\/mgw\.htm$/i then script("https://rucu6.pages.dev/Scripts/header.js") with tag="12306_ads"
+
+# 阿里云盘 //*api.alipan.com, member.alipan.com
+response if ${url} ~= /^https:\/\/(biz)?api\.alipan\.com\/apps\/v\d\/users?\/home\/(?:news|widgets)/i then script("https://rucu6.pages.dev/Scripts/adrive.js") with tag="aliyun_mine", requires_body=true
+response if ${url} ~= /^https:\/\/member\.alipan\.com\/v1\/users\/onboard_list/i then script("https://rucu6.pages.dev/Scripts/adrive.js") with tag="aliyun_board", requires_body=true
+
+# 阿里巴巴 //acs.m.taobao.com, heic.alicdn.com, guide-acs.m.taobao.com, poplayer.template.alibaba.com
+response if ${url} ~= /^https:\/\/guide-acs\.m\.taobao\.com\/gw\/mtop\.taobao\.(?:cloudvideo\.video\.query|wireless\.home\.splash\.awesome\.get)/i then script("https://rucu6.pages.dev/Scripts/myblockads.js") with tag="taobao_1", requires_body=true
+response if ${url} ~= /^https:\/\/poplayer\.template\.alibaba\.com\/\w+\.json/i then script("https://rucu6.pages.dev/Scripts/myblockads.js") with tag="taobao_2", requires_body=true
+
+# 草榴社区 //2023.redircdn.com
+response if ${url} ~= /^https:\/\/2023\.redircdn\.com\/web\/mob_post\.js\?/i then script("https://rucu6.pages.dev/Scripts/myblockads.js") with tag="caoliu", requires_body=true
+
+# 昌原云充 五代十路 //www.washpayer.com
+response if ${url} ~= /^https:\/\/www\.washpayer\.com\/user\/message\/equipmentPara\?/i then script("https://rucu6.pages.dev/Scripts/changyuan.js") with tag="changyuan", requires_body=true
+
+# 酷安 //api.coolapk.com
+response if ${url} ~= /^https:\/\/api\.coolapk\.com\/v6\/(?:feed\/detail|feed\/replyList|page\/dataList|main\/dataList|main\/indexV8|main\/init)/i then script("https://rucu6.pages.dev/Scripts/coolapk.js") with tag="coolapk", requires_body=true
+
+# 酷狗音乐 //adserviceretry.kglink.cn, gateway.kugou.com
+response if ${url} ~= /^https:\/\/gateway\.kugou\.com\/(?:adp\/ad\/v1\/mine_top_banner|ads\.gateway\/v2\/home_card)/i then script("https://rucu6.pages.dev/Scripts/kugou.js") with tag="kg_gateway", requires_body=true
+response if ${url} ~= /^https?:\/\/adserviceretry\.kglink\.cn\/v\d\/mobile\w+/i then script("https://rucu6.pages.dev/Scripts/kugou.js") with tag="kg_linkcn", requires_body=true
+
+# 微信封禁页面 //weixin110.qq.com, security.wechat.com
+response if ${url} ~= /^https\:\/\/(?:weixin110\.qq|security\.wechat)\.com\/cgi-bin\/mmspamsupport-bin\/newredirectconfirmcgi\?/i then script("https://rucu6.pages.dev/Scripts/wechat.js") with tag="wechat", requires_body=true
+
+# 小米商城 //api.m.mi.com, shop-api.retail.mi.com
+response if ${url} ~= /^https:\/\/api\.m\.mi\.com\/v1\/app\/start/i then script("https://rucu6.pages.dev/Scripts/myblockads.js") with tag="mi_mall", requires_body=true
+
+# 迅雷 //api-gateway-pan.xunlei.com
+response if ${url} ~= /^https:\/\/api-gateway-pan\.xunlei\.com\/content\/v1\/aggregate\/info\?/i then script("https://rucu6.pages.dev/Scripts/myblockads.js") with tag="thunder", requires_body=true
+
+# 中国农业银行 //mobilepaas.abchina.com.cn
+request if ${url} ~= /^https:\/\/mobilepaas\.abchina\.com\.cn:441\/mgw\.htm$/i then script("https://rucu6.pages.dev/Scripts/header.js") with tag="abchina"
+
+# 中国移动云盘 //ad.mcloud.139.com, jzts.cmpassport.com
+response if ${url} ~= /^https:\/\/ad\.mcloud\.139\.com\/advertapi\/adv-filter\//i then script("https://rucu6.pages.dev/Scripts/cloud139.js") with tag="cloud139_1", requires_body=true
+response if ${url} ~= /^https:\/\/jzts\.cmpassport\.com\/personalized\/getPushContent/i then script("https://rucu6.pages.dev/Scripts/cloud139.js") with tag="cloud139_2", requires_body=true
+
+[MITM]
+hostname=ad.12306.cn, mobile.12306.cn, list-app-m.i4.cn, *api.alipan.com, member.alipan.com, acs.m.taobao.com, gw.alicdn.com, heic.alicdn.com, guide-acs.m.taobao.com, poplayer.template.alibaba.com, pan.baidu.com, 2023.redircdn.com, www.washpayer.com, oneapph5.dongfeng-nissan.com.cn, api.douban.com, img3.doubanio.com, qnmob3.doubanio.com, image.mybank.icbc.com.cn, hfapp-service.qweather.net, acs-m.freshippo.com, gab.122.gov.cn, api.coolapk.com, adserviceretry.kglink.cn, gateway.kugou.com, p0.pipi.cn, mme.api.moji.com, sns.api.moji.com, flowplus.meituan.net, img.meituan.net, s3plus.meituan.net, home.mi.com, gql.reddit.com, gql-fed.reddit.com, a.cpiccdn.com, osg-service.sgcc.com.cn, api.xiachufang.com, mp.weixin.qq.com, weixin110.qq.com, security.wechat.com, marketing-aibox.v.mitvos.com, api.m.mi.com, shop-api.retail.mi.com, xiaomishop.retail.mi.com, gateway.sccncdn.com, gateway.starcharge.com, api-gateway-pan.xunlei.com, api-shoulei-ssl.xunlei.com, conf-m-ssl.xunlei.com, login-service.mobile-bank.psbc.com, wallet.95516.com, mobilepaas.abchina.com.cn, ad.mcloud.139.com, jzts.cmpassport.com
```
</details>

**webpage.lpx**（新增） · +91 / -0

<details>
<summary>展开差异（+91 / -0）</summary>

```diff
@@ -0,0 +1,91 @@
+#!name=WebPage
+#!desc=移除网页广告。
+#!author=RuCu6[https://github.com/RuCu6]
+#!icon=https://rucu6.pages.dev/Icons/app/webpage.png
+#!date=2026-11-28 23:13
+#!loon_version=3.5.1(978)
+
+[Rule]
+# 黑料网
+DOMAIN, 18hlw.com, PROXY
+DOMAIN, 8olbt.imsatcmn.cc, PROXY
+# 移花宫
+DOMAIN, yhg007.com, PROXY
+
+[Rewrite]
+# 解决 GitHub 速率限制返回429问题
+#request if ${url} ~= /^https:\/\/(?:avatars|gist|raw)\.githubusercontent\.com\//i then request.header.set("Accept-Language", "en-us")
+#request if ${url} ~= /^https:\/\/github\.com\//i then request.header.set("Accept-Language", "en-us")
+
+# 桌面端请使用 https://google.com/ncr
+# 谷歌服务重定向 //*.google.cn
+request if ${url} ~= /^https?:\/\/(www\.)?(?:g|google)\.cn/i then redirect(302, "https://www.google.com")
+request if ${url} ~= /^https?:\/\/translate\.google\.cn/i then redirect(302, "https://translate.google.com")
+
+# Avple 跳转弹窗 //asserts.avple.tv
+request if ${url} ~= /^https:\/\/asserts\.avple\.tv\/file\/avple-images\/ad\.js/i then reject(404)
+
+# 可莉仓库解除 UA 限制 //kelee.one
+request if ${url} ~= /https:\/\/(rule\.)?kelee\.one\//i then request.header.set("user-agent", "Loon/786 CFNetwork/1568.200.51 Darwin/24.1.0")
+response if ${url} ~= /https:\/\/(rule\.)?kelee\.one\//i then response.header.add("content-disposition", "inline")
+response if ${url} ~= /https:\/\/(rule\.)?kelee\.one\//i then response.header.set("content-type", "text/plain; charset=utf-8")
+
+# E-Hentai (https://e-hentai.org) //e-hentai.org, exhentai.org
+request if ${url} ~= /^https:\/\/exhentai\.org/i then redirect(307, "https://e-hentai.org")
+
+# PornHub (https://cn.pornhub.com/) //*.pornhub.com
+request if ${url} ~= /^https:\/\/cn\.pornhub\.com\/\?utm/i then reject(404)
+request if ${url} ~= /^https:\/\/cn\.pornhub\.com\/(?:interstitial|_xa\/ads)/i then reject_dict(200)
+request if ${url} ~= /^(https:\/\/cn\.pornhub\.com\/view_video\.php\?viewkey=[^&]+)&.*$/i as urlMatch then redirect(302, "${urlMatch.1}")
+request if ${url} ~= /^https:\/\/www\.pornhub\.com\/\?utm/i then reject(404)
+request if ${url} ~= /^https:\/\/www\.pornhub\.com\//i then redirect(302, "https://cn.pornhub.com/")
+
+[Script]
+# ======= 普通网页 ======= #
+# 百度 //boxer.baidu.com, m.baidu.com, www.baidu.com, zhidao.baidu.com
+request if ${url} ~= /^https:\/\/boxer\.baidu\.com\/scheme\?scheme/i then script("https://rucu6.pages.dev/Scripts/baidu/baiduNoRedirect.js") with tag="baidu_boxer", requires_body=true, binary_body_mode=false
+response if ${url} ~= /^https:\/\/(?:www|m)\.baidu\.com(\/|\/\?(tn=&)?from=\d+\w)?$/i then script("https://rucu6.pages.dev/Scripts/webpage/baidu-index.js") with tag="baidu_home", requires_body=true, binary_body_mode=false
+response if ${url} ~= /^https:\/\/zhidao\.baidu\.com\/(?:question|index|\?fr|\?word)/i then script("https://rucu6.pages.dev/Scripts/webpage/baidu-zhidao.js") with tag="baidu_zhidao", requires_body=true, binary_body_mode=false
+
+# 豆瓣 //m.douban.com
+response if ${url} ~= /^https:\/\/m\.douban\.com\/(?:movie|tv)\/subject\//i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="douban_web_ads", requires_body=true, binary_body_mode=false
+
+# 观影 //www.hgeme.com, www.xn--wcv59z.com
+response if ${url} ~= /^https:\/\/www\.(?:hgeme|xn--wcv59z)\.com\//i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="guanying_web_ads", requires_body=true, binary_body_mode=false
+
+# 移花宫 //yhg007.com, *.111107?.xyz
+response if ${url} ~= /^https:\/\/(?:yhg007\.com|[a-z]{8}\.111107\d\.xyz)\/hash\/(?:[a-fA-F0-9]{40}|[A-Z2-7]{32})\.html/i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="yihuagong_hash_ad", requires_body=true, binary_body_mode=false
+response if ${url} ~= /^https:\/\/(?:yhg007\.com|[a-z]{8}\.111107\d\.xyz)\/search-[^\/]+\.html/i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="yihuagong_search_ads", requires_body=true, binary_body_mode=false
+
+# ======= ooxx ======= #
+# 黑料网 //18hlw.com, 8olbt.imsatcmn.cc
+response if ${url} ~= /^https:\/\/(?:18hlw\.com|8olbt\.imsatcmn\.cc)\//i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="18hlw_web_ads", requires_body=true, binary_body_mode=false
+
+# 什么值得冲 //javranking.cc
+response if ${url} ~= /^https:\/\/javranking\.cc\/(?:zh-hans|en)\//i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="javrk_web_ads", requires_body=true, binary_body_mode=false
+
+# 夜未央 //miniapp2.52ywy.com
+response if ${url} ~= /^https:\/\/miniapp2\.52ywy\.com\/(?:ywyminiappbot\/(?:getLatest|getLatestAll|getCategoryVideos|getSearch|series|movies|tv|av|getbloger)|player\/getPlayer)(\?|$)/i then script("https://rucu6.pages.dev/Scripts/webpage/52ywy.js") with tag="52ywy_web_ads", requires_body=true, binary_body_mode=false
+
+# 字母圈 //*.zimuquan*.top, *.zimuquan*.uk, *.zimuquan*.com
+response if ${url} ~= /^https?:\/\/[^\/]*zimuquan[^\/]*\/index\.php\/vod\/play\//i then script("https://rucu6.pages.dev/Scripts/webpage/zimuquan.js") with tag="zmq_web_ads", requires_body=true, binary_body_mode=false
+
+# E-Hentai //e-hentai.org
+response if ${url} ~= /^https:\/\/e-hentai\.org\/g\//i then script("https://rucu6.pages.dev/Scripts/webpage/ehentai.js") with tag="ehentai_web_ads", requires_body=true, binary_body_mode=false
+
+# Hanime1 //hanime1.me
+response if ${url} ~= /^https:\/\/hanime1\.me\/(?!(favicon|css|js|cdn-cgi|load))/i then script("https://rucu6.pages.dev/Scripts/webpage/hanime.js") with tag="hanime_web_ads", requires_body=true, binary_body_mode=false
+
+# JavDB //javdb.com
+response if ${url} ~= /^https:\/\/javdb\.com\/(?!over18\?)/i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="javdb_web_ads", requires_body=true, binary_body_mode=false
+
+# MissAV //missav.ai, missav.fans, missav.ws
+response if ${url} ~= /^https:\/\/missav\.(?:ai|fans|ws)\/(?!favicon)(?!(build|fonts|img|js|api|cdn-cgi)\/)./i then script("https://rucu6.pages.dev/Scripts/webpage/missav.js") with tag="missav_web_ads", requires_body=true, binary_body_mode=false
+
+# PornHub //*.pornhub.com
+response if ${url} ~= /^https:\/\/cn\.pornhub\.com\/(?!api\/|front\/|get-allowed-cookies\?|manifest\.|svvt\/|user\/|utils\/)/i then script("https://rucu6.pages.dev/Scripts/webpage/pornhub.js") with tag="pornhub_web_ads", requires_body=true, binary_body_mode=false
+
+# wumaobi //wumaobi.com
+response if ${url} ~= /^https:\/\/(?:baihubi\.com|baihuse\.com|paipancon\.com|wumaob\.com|wumaobi\.com|wumaobi\.org)\//i then script("https://rucu6.pages.dev/Scripts/webpage/myblockads.js") with tag="wumaobi_web_ads", requires_body=true, binary_body_mode=false
+[MITM]
+hostname=*.google.cn, asserts.avple.tv, kelee.one, rule.kelee.one, e-hentai.org, exhentai.org, *.pornhub.com, boxer.baidu.com, m.baidu.com, www.baidu.com, zhidao.baidu.com, m.douban.com, www.hgeme.com, www.xn--wcv59z.com, yhg007.com, *.111107?.xyz, 18hlw.com, 8olbt.imsatcmn.cc, javranking.cc, miniapp2.52ywy.com, *.zimuquan*.top, *.zimuquan*.uk, *.zimuquan*.com, hanime1.me, javdb.com, missav.ai, missav.fans, missav.ws, wumaobi.com, paipancon.com, baihuse.com, wumaob.com, wumaobi.org, baihubi.com
```
</details>

**amap.js**（新增） · +675 / -0

<details>
<summary>展开差异（+675 / -0）</summary>

```diff
@@ -0,0 +1,675 @@
+// 2026-07-21 17:50
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/aos/perception/publicTravel/beforeNavi")) {
+  if (obj?.data?.common_data?.bus_plan_bottom_event?.data?.length > 0) {
+    // 公交出行 底部卡路里数值
+    obj.data.common_data.bus_plan_bottom_event.data = [];
+  }
+  // 公交出行 底部营商推广
+  if (obj?.data?.common_data?.bus_plan_bottom_tips?.data?.length > 0) {
+    obj.data.common_data.bus_plan_bottom_tips.data = [];
+  }
+  if (obj?.data?.common_data?.bus_plan_segment_event?.data?.length > 0) {
+    // 公交出行 中转站 卡路里数值
+    obj.data.common_data.bus_plan_segment_event.data = [];
+  }
+  // 导航选择路线页面 左上角动图
+  if (obj?.data?.front_end?.assistant?.length > 0) {
+    obj.data.front_end.assistant = [];
+  }
+} else if (url.includes("/boss/car/order/content_info")) {
+  // 打车页面
+  if (obj?.data?.lubanData?.benefitsCard?.dataList?.length > 0) {
+    // 打车权益
+    obj.data.lubanData.benefitsCard.dataList = [];
+  }
+  if (obj?.data?.lubanData?.popup?.dataList?.length > 0) {
+    // 优惠弹窗
+    obj.data.lubanData.popup.dataList = [];
+  }
+  if (obj?.data?.lubanData?.skin?.dataList?.length > 0) {
+    // oss营销皮肤
+    obj.data.lubanData.skin.dataList = [];
+  }
+  if (obj?.data?.matrixData?.c3DiversionCard?.dataList?.length > 0) {
+    // 打车订单附近景点推荐列表
+    obj.data.matrixData.c3DiversionCard.dataList = [];
+  }
+  if (obj?.data?.matrixData?.DiversionCard?.dataList?.length > 0) {
+    // 打车订单附近景点推荐列表
+    obj.data.matrixData.DiversionCard.dataList = [];
+  }
+} else if (url.includes("/boss/order_web/friendly_information")) {
+  // 打车页面
+  const items = ["banners", "carouselTips", "integratedBanners", "integratedTips", "skins", "skinAndTips", "tips"];
+  if (obj?.data?.["105"]) {
+    for (let i of items) {
+      delete obj.data["105"][i];
+    }
+  }
+} else if (url.includes("/bus/plan/integrate")) {
+  // 公交列表
+  if (obj?.data?.banner_lists?.data?.length > 0) {
+    // 公交列表 顶部滚动横图
+    obj.data.banner_lists.data = [];
+  }
+  if (obj?.data?.banner_lists?.tips?.length > 0) {
+    obj.data.banner_lists.tips = [];
+  }
+  if (obj?.data?.mixed_plans?.data?.taxiPlans?.length > 0) {
+    // 公交列表 推广打车出行
+    obj.data.mixed_plans.data.taxiPlans = [];
+  }
+} else if (url.includes("/c3frontend/af-hotel/page/main")) {
+  // 酒店/民宿 景区门票 火车/飞机
+  if (obj?.data?.modules) {
+    if (obj?.data?.modules?.CouponPortalCard) {
+      delete obj.data.modules.CouponPortalCard; // 横幅推广
+    }
+    if (obj?.data?.modules?.CouponWidget) {
+      delete obj.data.modules.CouponWidget; // 右下角活动悬浮窗
+    }
+    if (obj?.data?.modules?.recommended_list) {
+      delete obj.data.modules.recommended_list; // 高德建议
+    }
+    if (obj?.data?.modules?.user_filter_card) {
+      const items = [
+        "banner", // 大横幅
+        "bannerList", // 滚动横幅推广
+        "service_data", // 全网比价 退订便捷 入住保障 资质规则
+        "sug_items_data" // 高德建议
+      ];
+      if (obj?.data?.modules?.user_filter_card?.data) {
+        if (obj?.data?.modules?.user_filter_card?.data?.search_button_data?.rightbgText) {
+          delete obj.data.modules.user_filter_card.data.search_button_data.rightbgText; // 查询按钮右上角角标
+        }
+        for (let i of items) {
+          delete obj.data.modules.user_filter_card.data[i];
+        }
+      }
+    }
+  }
+} else if (url.includes("/c3frontend/af-launch/page/main")) {
+  // 步行导航结束推广卡片
+  if (obj?.data?.modules?.C1EndNaviEngine?.data) {
+    obj.data.modules.C1EndNaviEngine.data = {};
+  }
+} else if (url.includes("/c3frontend/af-nearby/nearby")) {
+  // 附近页面
+  if (obj?.data?.modules?.banner) {
+    obj.data.modules.banner = {}; // 横版推广图片
+  }
+  if (obj?.data?.modules?.contentPoster) {
+    obj.data.modules.contentPoster = {}; // 写笔记
+  }
+} else if (url.includes("/faas/amap-navigation/card-service-plan-home")) {
+  // 路线规划页
+  if (obj?.data?.children?.length > 0) {
+    // 有schema参数的为推广
+    obj.data.children = obj.data.children.filter((i) => !i.hasOwnProperty("schema"));
+  }
+} else if (url.includes("/faas/amap-navigation/main-page")) {
+  // 首页底部卡片
+  if (obj?.data?.cardList?.length > 0) {
+    obj.data.cardList = obj.data.cardList.filter(
+      (i) =>
+      i?.dataKey === "ContinueNavigationCard" || // 继续导航
+      i?.dataKey === "FrequentLocation" || // 常去地点
+      i?.dataKey === "LoginCard" // 登陆卡片
+    );
+  }
+  if (obj?.data?.mapBizList?.length > 0) {
+    obj.data.mapBizList = obj.data.mapBizList.filter(
+      (i) => i?.dataKey === "FindCarVirtualCard" // 显示关联车辆位置
+    );
+  }
+} else if (url.includes("/perception/drive/routeInfo")) {
+  // 导航详情页
+  if (obj?.data?.tbt?.event?.length > 0) {
+    obj.data.tbt.event = obj.data.tbt.event.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+  if (obj?.data?.front_end) {
+    if (obj?.data?.front_end?.assistant) {
+      delete obj.data.front_end.assistant; // 助手皮肤
+    }
+    if (obj?.data?.front_end?.guide_tips?.length > 0) {
+      // 音乐底栏
+      obj.data.front_end.guide_tips = obj.data.front_end.guide_tips.filter((i) => i?.biz_type !== "music");
+    }
+    if (obj?.data?.front_end?.download?.length > 0) {
+      // 导航插播语音广告
+      obj.data.front_end.download = obj.data.front_end.download.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+    }
+  }
+} else if (url.includes("/perception/drive/routePlan")) {
+  // 路线规划页
+  const items = [
+    "assistant", // 左上角悬浮动图
+    "global_guide_data",
+    "route_search",
+    "start_button_tips" // 开始导航 悬浮提示 全国车道级
+  ];
+  if (obj?.data?.front_end) {
+    for (let i of items) {
+      delete obj.data.front_end[i];
+    }
+  }
+  if (obj?.data?.tbt?.event?.length > 0) {
+    // 导航插播语音广告
+    obj.data.tbt.event = obj.data.tbt.event.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+  if (obj?.data?.front_end?.download?.length > 0) {
+    // 导航插播语音广告
+    obj.data.front_end.download = obj.data.front_end.download.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+} else if (url.includes("/promotion-web/resource")) {
+  // 打车页面
+  const items = [
+    "alpha", // 出行优惠套餐
+    "banner",
+    "bravo", // 第三方推广 喜马拉雅月卡
+    "bubble",
+    "charlie", // 横版推广 单单立减 领专属优惠 体验问卷
+    "icon",
+    "other",
+    "popup",
+    "push", // 顶部通知 发单立享优惠
+    "tips"
+  ];
+  if (obj?.data) {
+    for (let i of items) {
+      delete obj.data[i];
+    }
+  }
+} else if (url.includes("/shield/dsp/profile/index/nodefaasv3")) {
+  // 我的页面
+  if (obj?.data) {
+    if (obj?.data?.tipData) {
+      delete obj.data.tipData;
+    }
+    // delete obj.data.footPrintV2; // 足迹
+    if (obj?.data?.memberInfo) {
+      delete obj.data.memberInfo; // 成就勋章 lv1见习达人
+    }
+    if (obj?.data?.topMixedCard) {
+      delete obj.data.topMixedCard; // 顶部足迹、贡献卡片
+    }
+    if (obj?.data?.cardList?.length > 0) {
+      obj.data.cardList = obj.data.cardList.filter((i) => i?.dataKey === "MyOrderCard");
+    }
+  }
+} else if (url.includes("/shield/frogserver/aocs/updatable/")) {
+  // 整体图层
+  const items = [
+    "EndNaviC3AdCard",
+    "Naviendpage_Searchwords",
+    "SplashScreenControl",
+    "TipsTaxiButton", // 选路线页面 打车图标
+    "amapCoin",
+    "favorites_info", // 收藏夹顶部横图推广
+    "feedback_banner", // 店主专属通道
+    "footprint", // 足迹
+    "his_input_tip",
+    "home_business_position_config", // 首页右上角动图
+    "hotel_activity",
+    "hotel_fillin_opt",
+    "hotel_loop",
+    // "hotel_portal", // 附近-酒店-页面布局
+    "hotel_tipsicon",
+    "hotsaleConfig", // 酒店限时抢购
+    "landing_page_info", // 发现吃喝玩乐好去处
+    "map_weather_switch", // 天气
+    "maplayers", // 赏花地图
+    "navi_end", // 导航结束 领油滴
+    "nearby_business_popup",
+    "nearby_map_entry_guide",
+    "nearby_map_pull_down_guide",
+    "operation_layer", // 首页右上角图层
+    "poi_rec",
+    // "preword",
+    "route_banner", // 搜索路线 免费抽机票
+    "routeresult_banner",
+    // "search_homepage",
+    // "search_keyword",
+    // "search_moni",
+    // "search_perf",
+    // "search_poi_recommend",
+    // "search_service_adcode",
+    // "search_word",
+    "sportsGroupConfig",
+    "sportsHealthConfig",
+    "sportsHomeConfig",
+    "sportsRouteConfig",
+    "sportsTaskConfig",
+    "sports_walk",
+    "small_biz_b2b_kb", // 入驻高德
+    "small_biz_case", // 推广
+    "small_biz_fun",
+    "small_biz_index",
+    "small_biz_news",
+    "splashscreen",
+    "splashview_config",
+    "sur_bar", // 十一特惠
+    "taxi_activity", // 打车活动
+    "testflight_adiu",
+    "tf_remind", // tf测试版
+    "tips_bar_black_list",
+    "vip"
+  ];
+  if (obj?.data) {
+    for (let i of items) {
+      if (obj?.data?.[i]) {
+        obj.data[i] = {
+          status: 1,
+          version: "",
+          value: ""
+        };
+      }
+    }
+  }
+} else if (url.includes("/shield/search/common/coupon/info")) {
+  if (obj?.data) {
+    obj.data = {};
+  }
+} else if (url.includes("/shield/search/nearbyrec_smart")) {
+  // 附近页面
+  const items = ["head", "search_hot_words", "feed_rec"];
+  if (obj?.data?.modules?.length > 0) {
+    if (obj?.data?.modules?.length > 0) {
+      obj.data.modules = obj.data.modules.filter((i) => items?.includes(i));
+    }
+  }
+} else if (url.includes("/shield/search/poi/detail")) {
+  // 搜索结果 模块详情
+  const items = [
+    "CouponBanner", // 高德红包
+    "CouponPush", // 团购优惠券
+    "activityRecommendation", // 高德快报
+    // "anchor",
+    "adStoreBigBannerModule", // 广告横幅 打车券之类的
+    "adv_compliance_info", // 服务提供方
+    "adv_gift",
+    // "base_info",
+    "bigListBizRec", // 周边景点推荐 三张景点大图
+    "bottomDescription", // 底部描述 高德酒店 全网比价
+    // "brand_introduction",
+    "brand_service", // 品牌服务
+    "brand_shop_bar",
+    // "brand_story",
+    "businessQualifications", // 服务须知
+    "carServiceCard", // 车主中心
+    "checkIn",
+    "check_in", // 足迹打卡
+    "cityCardFeed", // 景点卡片
+    // "cityPhoto", // 城市照片
+    "city_discount", // 专业老师在线答疑
+    "claim", // 立即认领 管理店铺
+    "co_branded_card",
+    "collector_guide", // 游玩的图文指南
+    "commonAiAgent", // ai门店助手
+    "commonGoodsShelf", // 商品信息
+    "commonHkfMiniPortal", // 订火车票
+    "common_coupon_bar", // 领券条幅 新客专享 省钱卡
+    "common_coupon_card", // 优惠券卡片
+    // "companyInfo", // 简介
+    "comprehensiveEditEntrance", // 编辑地点信息
+    // "consultancy",
+    "contributor", // 地点贡献
+    // "coupon_allowance",
+    // "coupon_entrance",
+    "cpt_service_shop", //买卖二手房
+    // "craftsman_entry",
+    // "crowd_index", // 人流量情况
+    "dayTripList", // 热门一日游
+    // "detailFeedCommodity",
+    // "detail_bottom_shop_service",
+    "discount_commodity", // 优惠团购
+    "divergentRecommendModule", // 你可能还喜欢
+    "enhanceCustomerServiceFixedBottom", // 品牌服务专区
+    "enhanceCustomerServicePoiModule", // 品牌服务专区
+    // "evaluate", // 高德出行评分
+    // "events",
+    "everyOneToSee", // 大家还在看
+    "feedback", // 问题反馈
+    "first_surround_estate_tab", // 周边小区
+    // "floor_guide_second", // 楼层导览
+    // "footer_logo",
+    "footer_tel_button",
+    // "foreclosurehouse",
+    // "gallery_info", // 现场照片
+    "ggc_entry", // 优惠券横幅
+    "hkfMiniPortal", // 订票页面 飞机 火车 汽车
+    "hkfCalendarRecommend", // 春节火车票
+    "horizontalGoodsShelf",
+    "hospital_strategy", // 就医攻略
+    "hotPlay", // 热门玩法
+    "hot_new_house_estate",
+    "hot_shop",
+    "hotelCoupon",
+    "hotelList", // 热门酒店
+    "hotelMustRead", // 订房必读
+    // "hotelRooms", // 酒店所有房间
+    // "hourHotelRooms", // 钟点房
+    "houseAgentService", // 买卖房屋经纪人
+    // "houseEvaluationInfo", // 小区居住指数
+    "houseList",
+    "houseOfficeBrandIntroduction",
+    "houseOfficeInfo",
+    "houseOfficeNotice",
+    "houseOfficeService",
+    "houseShelf", // 小区在售房源
+    "house_apart_info",
+    "house_buying_agent",
+    "house_coupon",
+    "house_cp_clues",
+    "house_cpt_coupon",
+    "house_cpt_grab",
+    "house_price",
+    "house_price_v2", // 小区房屋售价
+    "house_rent_sale_agency",
+    // "human_traffic", // 人流量情况 有统计图
+    "image_banner",
+    "kaMarketingCampaign", // 附近品牌动态
+    "kaProductMixServiceShelf", // 骑手送药上门
+    "ka_not_enter", // 移动办卡 套餐服务
+    "legSameIndustryRecEntrance", // 全城最热景点推荐
+    "legal_document", // 房源法律信息
+    "listBizRec_1",
+    "listBizRec_2", // 周边餐饮
+    "matrix_banner", // 高德车服
+    "merchantSettlement", // 商家店铺管理
+    "membership", // 高德菲住卡 会员项目
+    "mini_hook_shelf", // 购票迷你模块
+    "movie_info", // 优惠购票 景点宣传片
+    "multi_page_anchor", // 二级导航菜单 门票 评论 推荐
+    // "navbarMore", // 右上角三点
+    "nearbyGoodCar", // 附近热门新车
+    "nearbyRecommendModule", // 周边推荐
+    "nearby_house",
+    "nearby_new_house_estate",
+    "nearby_office_estate",
+    "nearby_old_sell_estate",
+    "nearby_play_rec", // 附近玩乐项目
+    "newGuest", // 新客专享
+    "newRelatedRecommends", // 探索周边
+    "new_operation_banner", // 精选活动 高德的推广
+    "newsellhouse",
+    // "normal_nav_bar", // 右上角图标 客服 反馈
+    // "notification",
+    "officerenthouse",
+    "officesellhouse",
+    "official_account", // 其他平台官方账号
+    "official_account_hospital", // 官方渠道 支付宝小程序
+    "oldsellhouse",
+    // "opentime", // 营业时间
+    "operation_banner", // 横版图片推广
+    "operator_card",
+    "packageShelf", // 附近酒景推荐
+    "parentBizRec",
+    "parentPoiRecEntrance", // 所在商圈
+    "platformCustomerCommonModule", // 众安保险赔付
+    "platformCustomerComplianceInfo", // 保险公司信息
+    "poiDetailBottomBar",
+    "poiDetailBottomBarOperation",
+    "poiDetailCommonConfig",
+    "poiDetailNewBeltCardV2",
+    "poiDetailNewBeltV2", // 金秋出行 横幅
+    "poiDetailWaterFeed", // 附近景点瀑布流 新
+    "poiDetailWaterFeedTitle", // 更多人气好去处 新
+    "poster_banner",
+    // "poi_intercept",
+    "portal_entrance", // 高德旅游版块 引流到旅游频道
+    // "question_answer_card", // 问问 地点附近的热门问题
+    "quickLink", // 地点详情页图标 酒店 景点 热榜
+    "quickLinksPortal", // 房产频道
+    "relatedRecommends", // 附近同类型酒店
+    // "realtorRealStep",
+    "renthouse",
+    "rentSaleHouse", // 小区买卖房屋
+    "rentsaleagencyv2",
+    "rentsaleagencyv3",
+    "rentsalehouse",
+    "residentialOwners", // 小区业主
+    "retainInfo", // 回收二手车
+    "reviews", // 用户评价
+    // "roomSelect", // 选择订房日期 悬浮菜单
+    "sameIndustryRecommendModule",
+    "sameIndustry2RecommendModule",
+    // "same_price_new_estate",
+    "scenic_coupon", // 优惠券过期提示
+    "scenic_filter", // 购票悬浮菜单 可定明日 随时退
+    // "scenic_guide",
+    // "scenic_helper", // 景区助手 开放时间 旺季 淡季
+    // "scenic_knowledge",
+    "scenic_lifeservices", // 吃住购娱 餐厅 购物
+    "scenic_mustplay", // 必游景点 四张景点大图
+    // "scenic_parking",
+    "scenic_play_guide", // 景区攻略 游玩攻略 交通攻略
+    "scenic_recommend", // 景点建议
+    // "scenic_route",
+    // "scenic_route_intelligent", // 推荐游玩线路
+    // "scenic_service",
+    // "scenic_ski", // 滑雪攻略 雪道数量 设施及服务
+    // "scenic_story",
+    // "scenic_ticket", // 购票
+    // "scenic_ticket_activity", // 购票活动
+    "scenic_voice", // 语音讲解 付费的项目
+    "searchPlaMap", // 周边推荐
+    "second_surround_estate_tab", // 周边房产
+    "service_shop", // 中介门店
+    "shopBaseCase", // 小区装修案例
+    "shopStdActivity", // 店铺活动
+    "shopStructGift", // 礼品广告位
+    // "shop_news",
+    "shoppingMallEvent", // 逛街必看
+    "similarShelfRecommend", // 看过这里的人也喜欢
+    "similarShopRecommend", // 附近相似店铺推荐
+    "smallListBizRec", // 周边热门酒店
+    "smallOrListBizRec",
+    "societyPublicExperience", // 地图共建
+    "subscription", // 商家号
+    // "surroundFacilityInfo", // 小区周边配套
+    "surroundHouseTab", //周边房源
+    "surroundOldSellHouse", // 同城二手房
+    "surroundRentHouse", // 附近租房
+    "surround_facility",
+    "surround_facility_new",
+    "surround_house_tab",
+    "surround_oldsellhouse",
+    "surround_renthouse",
+    "surround_rentoffice",
+    "surround_selloffice",
+    "thirdparty_info", // 第三方信息
+    // "traffic", // 交通出行 地铁站 公交站 停车场
+    "travelGuideRec", // 人气景点 路线 购票
+    "uploadBar",
+    "upload_bar", // 上传照片
+    "verification", // 商家已入驻
+    // "video",
+    "waistRecEntrance", // 更多人气好去处
+    "waterFallFeed", // 附近景点瀑布流
+    "waterFallFeedTitle", // 更多人气好去处
+    "yellowPageAdRecommendModule" //淘宝商品推荐
+  ];
+  if (obj?.data?.modules) {
+    if (obj?.data?.modules?.combineReviews?.data?.write_comment) {
+      // 写评论赢奖励
+      delete obj.data.modules.combineReviews.data.write_comment;
+    }
+    for (let i of items) {
+      delete obj.data.modules[i];
+    }
+  }
+} else if (url.includes("/shield/search_bff/hotword")) {
+  // 搜索框 热榜logo
+  if (obj?.data?.headerHotWord?.length > 0) {
+    obj.data.headerHotWord = [];
+  }
+} else if (url.includes("/shield/search_poi/search/sp") || url.includes("/shield/search_poi/mps")) {
+  if (obj?.data?.list_data) {
+    let list = obj.data.list_data.content[0];
+    // 详情页 底部 房产推广
+    if (list?.hookInfo) {
+      let hookData = list.hookInfo.data;
+      if (hookData?.header) {
+        delete hookData.header;
+      }
+      if (hookData?.house_info) {
+        delete hookData.house_info;
+      }
+    }
+    // 详情页 底部 订酒店
+    if (list?.map_bottom_bar?.hotel) {
+      delete list.map_bottom_bar.hotel;
+    }
+    if (list?.poi?.item_info?.tips_bottombar_button?.hotel) {
+      delete list.poi.item_info.tips_bottombar_button.hotel;
+    }
+    // 地图优惠推广
+    // if (list?.map?.main_point) {
+    //   delete list.map.main_point;
+    // }
+    if (list?.tips_operation_info) {
+      delete list.tips_operation_info;
+    }
+    if (list?.bottom?.bottombar_button?.hotel) {
+      delete list.bottom.bottombar_button.hotel;
+    }
+    // 搜索页 顶部卡片
+    if (list?.card?.card_id === "SearchCardBrand" && list?.item_type === "brandAdCard") {
+      delete list.card;
+    }
+    if (list?.card?.card_id === "NearbyGroupBuy" && list?.item_type === "toplist") {
+      delete list.card;
+    }
+    if (list?.card?.card_id === "ImageBanner" && list?.item_type === "ImageBanner") {
+      delete list.card;
+    }
+  } else if (obj?.data?.district?.poi_list) {
+    // 搜索列表详情页
+    let poi = obj.data.district.poi_list[0];
+    if (poi?.transportation) {
+      delete poi.transportation; // 订票横幅
+    }
+    if (poi?.feed_rec_tab) {
+      delete poi.feed_rec_tab; // 景点门票 酒店特惠 特色美食 休闲玩乐
+    }
+  } else if (obj?.data?.modules) {
+    if (obj?.data?.modules?.not_parse_result?.data?.list_data) {
+      let list = obj.data.modules.not_parse_result.data.list_data.content[0];
+      // 详情页 底部 房产推广
+      if (list?.hookInfo) {
+        let hookData = list.hookInfo.data;
+        if (hookData?.header) {
+          delete hookData.header;
+        }
+        if (hookData?.house_info) {
+          delete hookData.house_info;
+        }
+      }
+      // 详情页 底部 订酒店
+      if (list?.map_bottom_bar?.hotel) {
+        delete list.map_bottom_bar.hotel;
+      }
+      if (list?.poi?.item_info?.tips_bottombar_button?.hotel) {
+        delete list.poi.item_info.tips_bottombar_button.hotel;
+      }
+      // 地图优惠推广
+      // if (list?.map?.main_point) {
+      //   delete list.map.main_point;
+      // }
+      // 左上角动图推广
+      if (list?.tips_operation_info) {
+        delete list.tips_operation_info;
+      }
+      if (list?.bottom?.bottombar_button?.hotel) {
+        delete list.bottom.bottombar_button.hotel;
+      }
+    }
+    if (obj?.data?.modules?.list_data?.data) {
+      // 搜索列表
+      let list = obj.data.modules.list_data.data;
+      if (list?.content?.length > 0) {
+        // brandAdCard广告卡片 toplist_al人气榜单 高德指南
+        list.content = list.content.filter((i) => !["brandAdCard", "toplist_al"].includes(i?.item_type));
+      }
+    }
+  }
+} else if (url.includes("/shield/search_poi/sug")) {
+  if (obj?.tip_list) {
+    let newLists = [];
+    if (obj?.tip_list?.length > 0) {
+      for (let item of obj.tip_list) {
+        if (
+          ["12"].includes(item?.tip?.datatype_spec) || ["ad", "poi_ad", "toplist"].includes(item?.tip?.result_type) || ["ad", "exct_query_sug_merge_theme", "query_sug_merge_theme", "sp"].includes(item?.tip?.task_tag)
+        ) {
+          continue;
+        } else {
+          newLists.push(item);
+        }
+      }
+      obj.tip_list = newLists;
+    }
+  } else if (obj?.city_list) {
+    let newLists = [];
+    if (obj?.city_list?.length > 0) {
+      for (let item of obj.city_list) {
+        let newTips = [];
+        if (item?.tip_list?.length > 0) {
+          for (let ii of item.tip_list) {
+            if (["12"].includes(ii?.tip?.datatype_spec)) {
+              continue;
+            } else if (["ad", "poi_ad"].includes(ii?.tip?.result_type)) {
+              continue;
+            } else {
+              newTips.push(ii);
+            }
+          }
+          item.tip_list = newTips;
+        }
+        newLists.push(item);
+      }
+      obj.city_list = newLists;
+    }
+  }
+} else if (url.includes("/shield/search_poi/tips_operation_location")) {
+  // 搜索页面 底部结果上方窄横幅
+  if (obj?.data?.coupon) {
+    delete obj.data.coupon;
+  }
+  const items = [
+    "belt",
+    "common_float_bar",
+    "common_image_banner",
+    "coupon_discount_float_bar",
+    "coupon_float_bar",
+    "discount_coupon",
+    "image_cover_bar",
+    "mood_coupon_banner",
+    "operation_brand",
+    "promotion_wrap_card",
+    "tips_top_banner"
+  ];
+  if (obj?.data?.modules) {
+    for (let i of items) {
+      delete obj.data.modules[i];
+    }
+  }
+} else if (url.includes("/valueadded/alimama/splash_screen")) {
+  // 开屏广告
+  if (obj?.data?.ad?.length > 0) {
+    for (let item of obj.data.ad) {
+      item.set.setting.display_time = 0;
+      item.creative[0].start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+      item.creative[0].end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+    }
+  }
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
```
</details>

**bilibili.json.js**（新增） · +221 / -0

<details>
<summary>展开差异（+221 / -0）</summary>

```diff
@@ -0,0 +1,221 @@
+// 2026-06-19 16:00
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/x/resource/show/tab/v2")) {
+  // 底部选项卡
+  if (obj?.data?.bottom?.length > 0) {
+    const sortLists = ["首页", "动态", "关注", "我的"];
+    obj.data.bottom = obj.data.bottom
+      .filter((i) => sortLists?.includes(i?.name))
+      .sort((a, b) => sortLists.indexOf(a?.name) - sortLists.indexOf(b?.name));
+  }
+  // 首页导航栏
+  if (obj?.data?.tab?.length > 0) {
+    const sortLists = ["推荐", "热门", "影视", "动画"];
+    obj.data.tab = obj.data.tab
+      .filter((i) => sortLists?.includes(i?.name))
+      .sort((a, b) => sortLists.indexOf(a?.name) - sortLists.indexOf(b?.name));
+  }
+  // 右上角按钮
+  if (obj?.data?.top?.length > 0) {
+    obj.data.top = obj.data.top.filter((i) => i?.name === "消息");
+    if (obj?.data?.top?.[0]?.pos) {
+      obj.data.top[0].pos = 1;
+    }
+  }
+} else if (url.includes("/x/v2/account/mine")) {
+  // 我的页面
+  const del = ["ipad_upper_sections", "rework_v1", "vip_section", "vip_section_v2"];
+  for (let i of del) {
+    delete obj.data[i]; // 不必要项目
+  }
+  // iPad 我的页面
+  if (obj?.data?.ipad_recommend_sections?.length > 0) {
+    const itemList = [789, 790]; // 789我的关注 790我的消息 791我的钱包 792直播中心 793大会员 794我的课程 2542我的游戏
+    obj.data.ipad_recommend_sections = obj.data.ipad_recommend_sections.filter((i) => itemList?.includes(i.id));
+  }
+  if (obj?.data?.ipad_more_sections?.length > 0) {
+    const itemList = [797, 798]; // 797我的客服 798设置 1070青少年守护
+    obj.data.ipad_more_sections = obj.data.ipad_more_sections.filter((i) => itemList?.includes(i.id));
+  }
+  // iPhone 我的页面
+  if (obj?.data?.sections_v2?.length > 0) {
+    let newSects = [];
+    for (let item of obj.data.sections_v2) {
+      if (item?.button) {
+        delete item.button;
+      }
+      if (item?.style) {
+        if (item?.style === 1 || item?.style === 2) {
+          if (item?.title) {
+            if (["创作中心", "推荐服务", "我的服务"].includes(item?.title)) {
+              continue;
+            } else if (item?.title === "更多服务") {
+              if (item?.title) {
+                delete item.title;
+              }
+              if (item?.items?.length > 0) {
+                let newItems = [];
+                for (let i of item.items) {
+                  if (/user_center\/feedback/g.test(i?.uri)) {
+                    newItems.push(i); // 联系客服
+                  } else if (/user_center\/setting/g.test(i?.uri)) {
+                    newItems.push(i); // 设置
+                  } else {
+                    continue;
+                  }
+                }
+                item.items = newItems;
+              }
+            }
+          }
+        } else {
+          continue; // 其他style
+        }
+      }
+      newSects.push(item);
+    }
+    obj.data.sections_v2 = newSects;
+  }
+  // 非会员开启本地会员标识
+  if (obj?.data?.vip) {
+    if (obj?.data?.vip?.status === 0) {
+      obj.data.vip_type = 2;
+      obj.data.vip.type = 2;
+      obj.data.vip.status = 1;
+      obj.data.vip.due_date = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+      obj.data.vip.label = {
+        path: "",
+        text: "年度大会员",
+        label_theme: "annual_vip",
+        text_color: "#FFFFFF",
+        bg_style: 1,
+        bg_color: "#FB7299",
+        border_color: "",
+        image: "https://i0.hdslb.com/bfs/vip/8d4f8bfc713826a5412a0a27eaaac4d6b9ede1d9.png"
+      };
+      obj.data.vip.nickname_color = "#FB7299";
+      obj.data.vip.role = 3;
+    }
+  }
+} else if (url.includes("/x/v2/account/myinfo")) {
+  // 非会员开启会员专属清晰度
+  if (obj?.data?.vip) {
+    if (obj?.data?.vip?.status === 0) {
+      obj.data.vip.type = 2;
+      obj.data.vip.status = 1;
+      obj.data.vip.due_date = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+      obj.data.vip.role = 3;
+    }
+  }
+} else if (url.includes("/x/v2/feed/index")) {
+  // 首页推荐信息流
+  if (obj?.data?.config?.toast?.has_toast) {
+    obj.data.config.toast.has_toast = false; // 首页刷新通知
+  }
+  if (obj?.data?.items?.length > 0) {
+    // 白名单
+    let newItems = [];
+    for (let item of obj.data.items) {
+      if (item?.goto === "av") {
+        // 常规模式
+        if (item?.card_goto === "av") {
+          newItems.push(item);
+        } else {
+          continue;
+        }
+      } else if (item?.goto === "vertical_av") {
+        // 竖屏模式
+        if (item?.card_goto === "av" || item?.card_goto === "vertical_av") {
+          if (item?.creative_entrance) {
+            delete item.creative_entrance; // 话题推荐
+          }
+          if (item?.course_info) {
+            delete item.course_info;
+          }
+          if (item?.free_flow_toast) {
+            delete item.free_flow_toast; // 流量卡推荐
+          }
+          if (item?.game_info) {
+            delete item.game_info;
+          }
+          if (item?.image_infos) {
+            delete item.image_infos;
+          }
+          if (item?.scroll_guide) {
+            delete item.scroll_guide; // 上滑观看提示
+          }
+          if (item?.story_cart_icon) {
+            delete item.story_cart_icon; // 相关话题图标
+          }
+          newItems.push(item);
+        } else {
+          continue;
+        }
+      } else {
+        continue;
+      }
+    }
+    obj.data.items = newItems;
+  }
+} else if (url.includes("/x/v2/splash")) {
+  // 开屏广告
+  if (obj?.data) {
+    const item = ["account", "event_list", "preload", "show"];
+    item.forEach((i) => {
+      delete obj.data[i];
+    });
+    if (obj?.data?.force_show_times) {
+      obj.data.force_show_times = 0;
+    }
+    if (obj?.data?.max_time) {
+      obj.data.max_time = 0;
+    }
+    if (obj?.data?.min_interval) {
+      obj.data.min_interval = 31536000;
+    }
+    if (obj?.data?.pull_interval) {
+      obj.data.pull_interval = 31536000;
+    }
+    if (obj?.data?.list?.length > 0) {
+      for (let i of obj.data.list) {
+        i.duration = 0;
+        i.enable_pre_download = false;
+        i.begin_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+        i.end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+      }
+    }
+  }
+} else if (url.includes("/pgc/page/bangumi") || url.includes("/pgc/page/cinema/tab")) {
+  // 观影页
+  if (obj.result?.modules?.length > 0) {
+    obj.result.modules.forEach((i) => {
+      if (i?.style?.startsWith("banner")) {
+        if (i?.items?.length > 0) {
+          i.items = i.items.filter((ii) => ii?.link?.includes("play"));
+        }
+      } else if (i?.style?.startsWith("function")) {
+        if (i?.items?.length > 0) {
+          i.items = i.items.filter((ii) => ii?.blink?.startsWith("bilibili"));
+        }
+      } else if ([241, 1283, 1284, 1441].includes(i?.module_id)) {
+        if (i?.items?.length > 0) {
+          i.items = [];
+        }
+      } else if (i?.style?.startsWith("tip")) {
+        if (i?.items?.length > 0) {
+          i.items = [];
+        }
+      }
+    });
+  }
+} else {
+  $done({});
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
```
</details>

**cainiao.js**（新增） · +174 / -0

<details>
<summary>展开差异（+174 / -0）</summary>

```diff
@@ -0,0 +1,174 @@
+// 2025-05-06 20:50
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/mtop.cainiao.app.e2e.engine.page.fetch")) {
+  // 新版我的页面
+  if (obj?.data?.data) {
+    const items = [
+      "activity", // 热门活动
+      "asset", // 我的权益
+      "banner", // 底部滚动横图
+      "content",
+      // "header", // 头部信息
+      // "order" // 我的订单
+      // "packageArea", // 包裹导入
+      "vip", // 会员头部
+      "wallet" // 我的钱包
+    ];
+    for (let i of items) {
+      if (obj.data?.data?.[i]) {
+        delete obj.data.data[i];
+      }
+    }
+  }
+} else if (url.includes("/mtop.cainiao.app.mine.main")) {
+  // 我的页面
+  if (obj?.data) {
+    const items = [
+      "activity", // 热门活动
+      "asset", // 我的权益
+      "banner", // 底部滚动横图
+      "content"
+      // "header", // 头部信息
+      // "order" // 我的订单
+      // "packageArea", // 包裹导入
+    ];
+    for (let i of items) {
+      if (obj.data?.[i]) {
+        delete obj.data[i];
+      }
+    }
+  }
+} else if (url.includes("/mtop.cainiao.guoguo.nbnetflow.ads.show")) {
+  // 我的页面
+  if (obj?.data?.result?.length > 0) {
+    // 29338 寄件会员
+    // 29339 裹酱积分
+    // 33927 绿色能量
+    // 36649 回收旧物
+    obj.data.result = obj.data.result.filter(
+      (i) =>
+      !(
+        i?.materialContentMapper?.adItemDetail ||
+        (i?.materialContentMapper?.bgImg && i?.materialContentMapper?.advRecGmtModifiedTime) || ["common_header_banner", "entertainment", "interests", "kuaishou_banner"].includes(
+          i?.materialContentMapper?.group_id
+        ) || ["29338", "29339", "32103", "33927", "36649"].includes(i?.id)
+      )
+    );
+    for (let i of obj.data.result) {
+      if (i?.materialContentMapper?.show_tips_content) {
+        // 清空红点标记
+        i.materialContentMapper.show_tips_content = "";
+      }
+    }
+  }
+} else if (url.includes("/mtop.cainiao.guoguo.nbnetflow.ads.mshow")) {
+  // 首页
+  if (obj?.data) {
+    const items = [
+      "10", // 物流详情页 底部横图
+      "498", // 物流详情页 左上角
+      "328", // 3位数为家乡版本
+      "366",
+      "369",
+      "615",
+      "616",
+      "618", // 618活动
+      "727",
+      "793", // 支付宝 小程序 搜索框
+      "954", // 支付宝 小程序 置顶图标
+      "1275", // 果酱即将到期
+      "1308", // 支付宝 小程序 横图
+      "1316", // 头部 banner
+      "1332", // 我的页面 横图
+      "1340", // 查快递 小妙招
+      "1391", // 支付宝 小程序 寄包裹
+      "1410", // 导入拼多多、抖音快递
+      "1428", // 幸运号
+      "1524", // 抽现金
+      "1525", // 幸运包裹
+      "1638", // 为你精选了一些商品
+      "1910" // 618促销红包
+    ];
+    for (let i of items) {
+      if (obj.data?.[i]) {
+        delete obj.data[i];
+      }
+    }
+  }
+} else if (url.includes("/mtop.cainiao.nbpresentation.pickup.empty.page.get")) {
+  // 取件页面
+  if (obj?.data?.result) {
+    let ggContent = obj.data.result.content;
+    if (ggContent?.middle?.length > 0) {
+      ggContent.middle = ggContent.middle.filter(
+        (i) =>
+        ![
+          "guoguo_pickup_empty_page_relation_add", // 添加亲友
+          "guoguo_pickup_helper_feedback", // 反馈组件
+          "guoguo_pickup_helper_tip_view" // 取件小助手
+        ].includes(i?.template?.name)
+      );
+    }
+  }
+} else if (url.includes("/mtop.cainiao.nbpresentation.protocol.homepage.get")) {
+  // 首页
+  if (obj?.data?.result?.dataList?.length > 0) {
+    let newLists = [];
+    for (let item of obj.data.result.dataList) {
+      if (item?.type?.includes("kingkong")) {
+        if (item?.bizData?.items?.length > 0) {
+          for (let i of item.bizData.items) {
+            i.rightIcon = null;
+            i.bubbleText = null;
+          }
+        }
+      } else if (item?.type?.includes("icons_scroll")) {
+        // 顶部图标
+        if (item?.bizData?.items?.length > 0) {
+          let newBizs = [];
+          for (let i of item.bizData.items) {
+            const lists = [
+              "appCentreMore", // 更多
+              "dzb", // 地址簿
+              "jdj", // 特惠大件
+              "kddh", // 快递电话
+              "yfjsq" // 运费计算器
+            ];
+            if (lists?.includes(i?.key)) {
+              // 白名单
+              newBizs.push(i);
+            } else {
+              continue;
+            }
+          }
+          item.bizData.items = newBizs;
+          for (let i of item.bizData.items) {
+            i.rightIcon = null;
+            i.bubbleText = null;
+          }
+        }
+      } else if (item?.type?.includes("banner_area")) {
+        // 新人福利 幸运抽奖
+        continue;
+      } else if (item?.type?.includes("promotion")) {
+        // 促销活动
+        continue;
+      }
+      newLists.push(item);
+    }
+    obj.data.result.dataList = newLists;
+  }
+} else if (url.includes("/mtop.nbfriend.message.conversation.list")) {
+  // 消息中心
+  if (obj?.data?.data?.length > 0) {
+    obj.data.data = obj.data.data.filter((i) => i?.conversationId?.includes("logistic_message"));
+  }
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
```
</details>

**break.caiyun.js**（新增） · +124 / -0

<details>
<summary>展开差异（+124 / -0）</summary>

```diff
@@ -0,0 +1,124 @@
+// 2024-09-28 10:30
+
+const url = $request.url;
+const isQuanX = typeof $task !== "undefined";
+let header = $request.headers;
+
+if (typeof $response === "undefined") {
+  const cyTK =
+    "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ2ZXJzaW9uIjoxLCJ1c2VyX2lkIjoiNWY1YmZjNTdkMmM2ODkwMDE0ZTI2YmI4Iiwic3ZpcF9leHBpcmVkX2F0IjoxNzA1MzMxMTY2LjQxNjc3MSwidmlwX2V4cGlyZWRfYXQiOjB9.h_Cem89QarTXxVX9Z_Wt-Mak6ZHAjAJqgv3hEY6wpps";
+  header["device-token"] = cyTK;
+  if (compareVersions(header.version, "7.19.0") > 0) {
+    if (isQuanX) {
+      header["Authorization"] = "Bearer " + cyTK;
+    } else {
+      header["authorization"] = "Bearer " + cyTK;
+    }
+  }
+  $done({
+    headers: header
+  });
+} else {
+  let obj = JSON.parse($response.body);
+  if (url.includes("/api.caiyunapp.com/v1/activity")) {
+    if (url.includes("&type_id=A03&")) {
+      // 底栏控制项目 主页图标 天气助手 彩云ai
+      if (obj?.interval) {
+        obj.interval = 2592000; // 30天===2592000秒
+      }
+      if (obj?.activities?.length > 0) {
+        for (let item of obj.activities) {
+          if (item?.name && item?.type && item?.feature) {
+            item.feature = false;
+          }
+        }
+      }
+    } else {
+      // 其他请求
+      obj = {
+        status: "ok",
+        activities: [{
+          items: []
+        }]
+      };
+    }
+  } else if (url.includes("/api/v1/user_detail")) {
+    // 新版本 我的页面
+    if (obj?.vip_info?.show_upcoming_renewal) {
+      obj.vip_info.show_upcoming_renewal = false;
+    }
+    if (obj?.vip_info?.svip) {
+      if (obj?.vip_info?.svip) {
+        obj.vip_info.svip.is_auto_renewal = true;
+        obj.vip_info.svip.expires_time = "3742732800";
+      }
+    }
+  } else if (url.includes("/wrapper.cyapi.cn/v1/activity")) {
+    // 彩云推广
+    if (["&type_id=A03&"].includes(url)) {
+      // 天气助手 彩云ai
+      if (obj?.interval) {
+        obj.interval = 2592000; // 30天===2592000秒
+      }
+      if (obj?.activities?.length > 0) {
+        obj.activities = [];
+      }
+    } else {
+      // 其他请求
+      obj = {
+        status: "ok",
+        activities: [{
+          items: []
+        }]
+      };
+    }
+  } else if (url.includes("/v1/vip_info")) {
+    // 我的页面
+    if (obj?.vip) {
+      obj.vip.expires_time = "4030000000";
+    }
+    if (obj?.svip) {
+      obj.svip.expires_time = "4030000000";
+    }
+    if (obj?.show_upcoming_renewal) {
+      obj.show_upcoming_renewal = false;
+    }
+  } else if (url.includes("/v2/user")) {
+    // 我的页面
+    if (obj?.result) {
+      obj.result.svip_given = 730;
+      obj.result.is_phone_verified = true;
+      obj.result.is_xy_vip = true;
+      obj.result.vip_expired_at = 4030000000.16;
+      obj.result.is_vip = true;
+      obj.result.xy_svip_expire = 4030000000.16;
+      if (obj?.result?.wt) {
+        if (obj.result.wt.vip) {
+          obj.result.wt.vip.enabled = true;
+          obj.result.wt.vip.expired_at = 4030000000.16;
+          obj.result.wt.vip.svip_expired_at = 4030000000.16;
+        }
+        obj.result.wt.svip_given = 730;
+      }
+      obj.result.is_primary = true;
+      obj.result.xy_vip_expire = 4030000000.16;
+      obj.result.svip_expired_at = 4030000000.16;
+      obj.result.vip_type = "s";
+    }
+  }
+  $done({
+    body: JSON.stringify(obj)
+  });
+}
+
+function compareVersions(t, r) {
+  const e = t.split(".").map(Number);
+  const n = r.split(".").map(Number);
+  for (let t = 0; t < Math.max(e.length, n.length); t++) {
+    const r = e[t] || 0;
+    const i = n[t] || 0;
+    if (r > i) return 1;
+    if (r < i) return -1;
+  }
+  return 0;
+}
```
</details>

**music163.js**（新增） · +4700 / -0

<details>
<summary>展开差异（+4700 / -0）</summary>

```diff
@@ -0,0 +1,4700 @@
+// 最新构建时间: 2026-04-25 20:21:59 (UTC+8)
+/* 网易云音乐去广告 - Rollup build */
+const t = (() => {
+  const t = t => t in globalThis;
+  switch (!0) {
+    case t("$task"):
+      return "Quantumult X";
+    case t("$loon"):
+      return "Loon";
+    case t("$rocket"):
+      return "Shadowrocket";
+    case t("Egern"):
+      return "Egern";
+    case Boolean(globalThis.$environment?.["surge-version"]):
+      return "Surge";
+    case Boolean(globalThis.$environment?.["stash-version"]):
+      return "Stash";
+    case t("Cloudflare"):
+      return "Worker";
+    case Boolean(globalThis.process?.versions?.node):
+      return "Node.js";
+    default:
+      return
+  }
+})();
+class e {
+  static #t = new Map([]);
+  static #e = [];
+  static #r = new Map([]);
+  static clear = () => {};
+  static count = (t = "default") => {
+    switch (e.#t.has(t)) {
+      case !0:
+        e.#t.set(t, e.#t.get(t) + 1);
+        break;
+      case !1:
+        e.#t.set(t, 0)
+    }
+    e.log(`${t}: ${e.#t.get(t)}`)
+  };
+  static countReset = (t = "default") => {
+    switch (e.#t.has(t)) {
+      case !0:
+        e.#t.set(t, 0), e.log(`${t}: ${e.#t.get(t)}`);
+        break;
+      case !1:
+        e.warn(`Counter "${t}" doesn’t exist`)
+    }
+  };
+  static debug = (...t) => {
+    e.#i < 4 || (t = t.map(t => `🅱️ ${t}`), e.log(...t))
+  };
+  static error(...r) {
+    if (!(e.#i < 1)) {
+      switch (t) {
+        case "Surge":
+        case "Loon":
+        case "Stash":
+        case "Egern":
+        case "Shadowrocket":
+        case "Quantumult X":
+        default:
+          r = r.map(t => `❌ ${t}`);
+          break;
+        case "Worker":
+        case "Node.js":
+          r = r.map(t => `❌ ${t?.stack??t}`)
+      }
+      e.log(...r)
+    }
+  }
+  static exception = (...t) => e.error(...t);
+  static group = t => e.#e.unshift(t);
+  static groupEnd = () => e.#e.shift();
+  static info(...t) {
+    e.#i < 3 || (t = t.map(t => `ℹ️ ${t}`), e.log(...t))
+  }
+  static #i = 3;
+  static get logLevel() {
+    switch (e.#i) {
+      case 0:
+        return "OFF";
+      case 1:
+        return "ERROR";
+      case 2:
+        return "WARN";
+      case 3:
+      default:
+        return "INFO";
+      case 4:
+        return "DEBUG";
+      case 5:
+        return "ALL"
+    }
+  }
+  static set logLevel(t) {
+    switch (typeof t) {
+      case "string":
+        t = t.toLowerCase();
+        break;
+      case "number":
+        break;
+      default:
+        t = "warn"
+    }
+    switch (t) {
+      case 0:
+      case "off":
+        e.#i = 0;
+        break;
+      case 1:
+      case "error":
+        e.#i = 1;
+        break;
+      case 2:
+      case "warn":
+      case "warning":
+      default:
+        e.#i = 2;
+        break;
+      case 3:
+      case "info":
+        e.#i = 3;
+        break;
+      case 4:
+      case "debug":
+        e.#i = 4;
+        break;
+      case 5:
+      case "all":
+        e.#i = 5
+    }
+  }
+  static log = (...t) => {
+    0 !== e.#i && (t = t.flatMap(t => {
+      switch (typeof t) {
+        case "object":
+          return [JSON.stringify(t)];
+        case "bigint":
+        case "number":
+        case "boolean":
+          return [t.toString()];
+        case "string":
+          return t.split(/\r?\n/u);
+        default:
+          return [t]
+      }
+    }), e.#e.forEach(e => {
+      (t = t.map(t => `  ${t}`)).unshift(`▼ ${e}:`)
+    }), t = ["", ...t], console.log(t.join("\n")))
+  };
+  static time = (t = "default") => e.#r.set(t, Date.now());
+  static timeEnd = (t = "default") => e.#r.delete(t);
+  static timeLog = (t = "default") => {
+    const r = e.#r.get(t);
+    r ? e.log(`${t}: ${Date.now()-r}ms`) : e.warn(`Timer "${t}" doesn’t exist`)
+  };
+  static warn(...t) {
+    e.#i < 2 || (t = t.map(t => `⚠️ ${t}`), e.log(...t))
+  }
+}
+class r {
+  static escape(t) {
+    const e = {
+      "&": "&amp;",
+      "<": "&lt;",
+      ">": "&gt;",
+      '"': "&quot;",
+      "'": "&#39;"
+    };
+    return t.replace(/[&<>"']/g, t => e[t])
+  }
+  static get(t = {}, e = "", i = void 0) {
+    Array.isArray(e) || (e = r.toPath(e));
+    const n = e.reduce((t, e) => Object(t)[e], t);
+    return void 0 === n ? i : n
+  }
+  static merge(t, ...e) {
+    if (null == t) return t;
+    for (const i of e)
+      if (null != i)
+        for (const e of Object.keys(i)) {
+          const n = i[e],
+            a = t[e];
+          switch (!0) {
+            case r.#n(n) && r.#n(a):
+              t[e] = r.merge(a, n);
+              break;
+            case n instanceof Map && a instanceof Map:
+              if (n.size > 0)
+                for (const [t, e] of n) a.set(t, e);
+              break;
+            case n instanceof Set && a instanceof Set:
+              if (n.size > 0)
+                for (const t of n) a.add(t);
+              break;
+            case Array.isArray(n) && 0 === n.length && void 0 !== a:
+            case n instanceof Map && 0 === n.size && void 0 !== a:
+            case n instanceof Set && 0 === n.size && void 0 !== a:
+              break;
+            case void 0 !== n:
+              t[e] = n
+          }
+        }
+    return t
+  }
+  static #n(t) {
+    if (null === t || "object" != typeof t) return !1;
+    const e = Object.getPrototypeOf(t);
+    return null === e || e === Object.prototype
+  }
+  static omit(t = {}, e = []) {
+    return Array.isArray(e) || (e = [e.toString()]), e.forEach(e => r.unset(t, e)), t
+  }
+  static pick(t = {}, e = []) {
+    Array.isArray(e) || (e = [e.toString()]);
+    const r = Object.entries(t).filter(([t, r]) => e.includes(t));
+    return Object.fromEntries(r)
+  }
+  static set(t, e, i) {
+    return Array.isArray(e) || (e = r.toPath(e)), e.slice(0, -1).reduce((t, r, i) => Object(t[r]) === t[r] ? t[r] : t[r] = /^\d+$/.test(e[i + 1]) ? [] : {}, t)[e[e.length - 1]] = i, t
+  }
+  static toPath(t) {
+    return t.replace(/\[(\d+)\]/g, ".$1").split(".").filter(Boolean)
+  }
+  static unescape(t) {
+    const e = {
+      "&amp;": "&",
+      "&lt;": "<",
+      "&gt;": ">",
+      "&quot;": '"',
+      "&#39;": "'"
+    };
+    return t.replace(/&amp;|&lt;|&gt;|&quot;|&#39;/g, t => e[t])
+  }
+  static unset(t = {}, e = "") {
+    Array.isArray(e) || (e = r.toPath(e));
+    return e.reduce((t, r, i) => i === e.length - 1 ? (delete t[r], !0) : Object(t)[r], t)
+  }
+}
+class i {
+  static parse(t) {
+    let e = {};
+    switch (typeof t) {
+      case "string": {
+        const n = t.replace(/^\?/, "");
+        if (!n) break;
+        const a = Object.fromEntries(n.split("&").filter(Boolean).map(t => {
+          const [e = "", r = ""] = t.split("=", 2);
+          return [i.#a(e).replace(/\[([^\[\]]+)\]/g, ".$1"), i.#a(r).replace(/\"/g, "")]
+        }));
+        Object.keys(a).forEach(t => r.set(e, t, a[t]));
+        break
+      }
+      case "object":
+        switch (t) {
+          case null:
+            break;
+          default: {
+            const i = {};
+            Object.keys(t).forEach(e => r.set(i, e, t[e])), e = i;
+            break
+          }
+        }
+        break;
+      case "undefined":
+        e = {}
+    }
+    return e
+  }
+  static stringify(t = {}) {
+    if (!t || "object" != typeof t) return "";
+    const e = [];
+    return Object.keys(t).forEach(r => i.#s(t, r, e)), 0 === e.length ? "" : e.map(([t, e]) => `${i.#o(i.#c(t))}=${i.#o(e)}`).join("&")
+  }
+  static #s(t, e, n) {
+    const a = r.get(t, e);
+    void 0 !== a && (null !== a ? Array.isArray(a) ? a.forEach((r, a) => {
+      void 0 !== r && i.#s(t, `${e}[${a}]`, n)
+    }) : i.#n(a) ? Object.keys(a).forEach(r => i.#s(t, `${e}.${r}`, n)) : n.push([e, String(a)]) : n.push([e, ""]))
+  }
+  static #c(t) {
+    const [e, ...i] = r.toPath(t);
+    return i.reduce((t, e) => /^\d+$/.test(e) ? `${t}[${e}]` : `${t}.${e}`, e)
+  }
+  static #n(t) {
+    if (null === t || "object" != typeof t || Array.isArray(t)) return !1;
+    const e = Object.getPrototypeOf(t);
+    return null === e || e === Object.prototype
+  }
+  static #o(t) {
+    return encodeURIComponent(t)
+  }
+  static #a(t) {
+    return decodeURIComponent(t.replace(/\+/g, " "))
+  }
+}
+e.debug("☑️ $argument"), globalThis.$argument = i.parse(globalThis.$argument), globalThis.$argument.LogLevel && (e.logLevel = globalThis.$argument.LogLevel), e.debug("✅ $argument", `$argument: ${JSON.stringify(globalThis.$argument)}`);
+const n = {
+  100: "Continue",
+  101: "Switching Protocols",
+  102: "Processing",
+  103: "Early Hints",
+  200: "OK",
+  201: "Created",
+  202: "Accepted",
+  203: "Non-Authoritative Information",
+  204: "No Content",
+  205: "Reset Content",
+  206: "Partial Content",
+  207: "Multi-Status",
+  208: "Already Reported",
+  226: "IM Used",
+  300: "Multiple Choices",
+  301: "Moved Permanently",
+  302: "Found",
+  304: "Not Modified",
+  307: "Temporary Redirect",
+  308: "Permanent Redirect",
+  400: "Bad Request",
+  401: "Unauthorized",
+  402: "Payment Required",
+  403: "Forbidden",
+  404: "Not Found",
+  405: "Method Not Allowed",
+  406: "Not Acceptable",
+  407: "Proxy Authentication Required",
+  408: "Request Timeout",
+  409: "Conflict",
+  410: "Gone",
+  411: "Length Required",
+  412: "Precondition Failed",
+  413: "Content Too Large",
+  414: "URI Too Long",
+  415: "Unsupported Media Type",
+  416: "Range Not Satisfiable",
+  417: "Expectation Failed",
+  418: "I'm a teapot",
+  421: "Misdirected Request",
+  422: "Unprocessable Entity",
+  423: "Locked",
+  424: "Failed Dependency",
+  425: "Too Early",
+  426: "Upgrade Required",
+  428: "Precondition Required",
+  429: "Too Many Requests",
+  431: "Request Header Fields Too Large",
+  451: "Unavailable For Legal Reasons",
+  500: "Internal Server Error",
+  501: "Not Implemented",
+  502: "Bad Gateway",
+  503: "Service Unavailable",
+  504: "Gateway Timeout",
+  505: "HTTP Version Not Supported",
+  506: "Variant Also Negotiates",
+  507: "Insufficient Storage",
+  508: "Loop Detected",
+  510: "Not Extended",
+  511: "Network Authentication Required"
+};
+class a {
+  static data = null;
+  static dataFile = "box.dat";
+  static #l = /^@(?<key>[^.]+)(?:\.(?<path>.*))?$/;
+  static getItem(e, i = null) {
+    let n = i;
+    switch (e.startsWith("@")) {
+      case !0: {
+        const {
+          key: t,
+          path: i
+        } = e.match(a.#l)?.groups;
+        e = t;
+        let s = a.getItem(e, {});
+        "object" != typeof s && (s = {}), n = r.get(s, i);
+        try {
+          n = JSON.parse(n)
+        } catch {}
+        break
+      }
+      default:
+        switch (t) {
+          case "Surge":
+          case "Loon":
+          case "Stash":
+          case "Egern":
+          case "Shadowrocket":
+            n = $persistentStore.read(e);
+            break;
+          case "Quantumult X":
+            n = $prefs.valueForKey(e);
+            break;
+          case "Worker":
+            a.data = a.data ?? {}, n = a.data[e];
+            break;
+          case "Node.js":
+            a.data = a.#h(a.dataFile), n = a.data?.[e];
+            break;
+          default:
+            n = a.data?.[e] || null
+        }
+        try {
+          n = JSON.parse(n)
+        } catch {}
+    }
+    return n ?? i
+  }
+  static setItem(e = new String, i = new String) {
+    let n = !1;
+    if ("object" == typeof i) i = JSON.stringify(i);
+    else i = String(i);
+    switch (e.startsWith("@")) {
+      case !0: {
+        const {
+          key: t,
+          path: s
+        } = e.match(a.#l)?.groups;
+        e = t;
+        let o = a.getItem(e, {});
+        "object" != typeof o && (o = {}), r.set(o, s, i), n = a.setItem(e, o);
+        break
+      }
+      default:
+        switch (t) {
+          case "Surge":
+          case "Loon":
+          case "Stash":
+          case "Egern":
+          case "Shadowrocket":
+            n = $persistentStore.write(i, e);
+            break;
+          case "Quantumult X":
+            n = $prefs.setValueForKey(i, e);
+            break;
+          case "Worker":
+            a.data = a.data ?? {}, a.data[e] = i, n = !0;
+            break;
+          case "Node.js":
+            a.data = a.#h(a.dataFile), a.data[e] = i, a.#d(a.dataFile), n = !0;
+            break;
+          default:
+            n = a.data?.[e] || null
+        }
+    }
+    return n
+  }
+  static removeItem(e) {
+    let i = !1;
+    switch (e.startsWith("@")) {
+      case !0: {
+        const {
+          key: t,
+          path: n
+        } = e.match(a.#l)?.groups;
+        e = t;
+        let s = a.getItem(e);
+        "object" != typeof s && (s = {}), r.unset(s, n), i = a.setItem(e, s);
+        break
+      }
+      default:
+        switch (t) {
+          case "Surge":
+            i = $persistentStore.write(null, e);
+            break;
+          case "Loon":
+          case "Stash":
+          case "Egern":
+          case "Shadowrocket":
+          default:
+            i = !1;
+            break;
+          case "Quantumult X":
+            i = $prefs.removeValueForKey(e);
+            break;
+          case "Worker":
+            a.data = a.data ?? {}, delete a.data[e], i = !0;
+            break;
+          case "Node.js":
+            a.data = a.#h(a.dataFile), delete a.data[e], a.#d(a.dataFile), i = !0
+        }
+    }
+    return i
+  }
+  static clear() {
+    let e = !1;
+    switch (t) {
+      case "Surge":
+      case "Loon":
+      case "Stash":
+      case "Egern":
+      case "Shadowrocket":
+      default:
+        e = !1;
+        break;
+      case "Quantumult X":
+        e = $prefs.removeAllValues();
+        break;
+      case "Worker":
+        a.data = {}, e = !0;
+        break;
+      case "Node.js":
+        a.data = a.#h(a.dataFile), a.data = {}, a.#d(a.dataFile), e = !0
+    }
+    return e
+  }
+  static #h = e => {
+    if ("Node.js" !== t) return {};
+    {
+      this.fs = this.fs ? this.fs : require("fs"), this.path = this.path ? this.path : require("path");
+      const t = this.path.resolve(e),
+        r = this.path.resolve(process.cwd(), e),
+        i = this.fs.existsSync(t),
+        n = !i && this.fs.existsSync(r);
+      if (!i && !n) return {};
+      {
+        const e = i ? t : r;
+        try {
+          return JSON.parse(this.fs.readFileSync(e))
+        } catch (t) {
+          return {}
+        }
+      }
+    }
+  };
+  static #d = (e = this.dataFile) => {
+    if ("Node.js" === t) {
+      this.fs = this.fs ? this.fs : require("fs"), this.path = this.path ? this.path : require("path");
+      const t = this.path.resolve(e),
+        r = this.path.resolve(process.cwd(), e),
+        i = this.fs.existsSync(t),
+        n = !i && this.fs.existsSync(r),
+        a = JSON.stringify(this.data);
+      i ? this.fs.writeFileSync(t, a) : n ? this.fs.writeFileSync(r, a) : this.fs.writeFileSync(t, a)
+    }
+  }
+}
+const s = globalThis.$argument ?? {};
+var o = {
+    VipEnabled: 1,
+    VipLevel: 7,
+    GrowthValue: 99999,
+    FX: 0,
+    MY: 1,
+    DT: 0,
+    GZ: 1,
+    SOU: 1,
+    MY_NAME: "",
+    DT_NAME: "",
+    FX_NAME: "",
+    SY_NAME: "",
+    WD_NAME: "",
+    AIXG: 0,
+    HDTAB: 0,
+    PRGG: 1,
+    PRDRD: 0,
+    PRSCVPT: 0,
+    PRST: 0,
+    HMPR: 0,
+    PRRR: 1,
+    PRRK: 0,
+    PRMST: 1,
+    PRCN: 1
+  },
+  c = "undefined" != typeof globalThis ? globalThis : "undefined" != typeof window ? window : "undefined" != typeof global ? global : "undefined" != typeof self ? self : {};
+
+function l(t) {
+  return t && t.__esModule && Object.prototype.hasOwnProperty.call(t, "default") ? t.default : t
+}
+var h = {
+  exports: {}
+};
+var d, u = {
+  exports: {}
+};
+
+function f() {
+  return d || (d = 1, u.exports = function() {
+    var t = t || function(t, e) {
+      var r;
+      if ("undefined" != typeof window && window.crypto && (r = window.crypto), "undefined" != typeof self && self.crypto && (r = self.crypto), "undefined" != typeof globalThis && globalThis.crypto && (r = globalThis.crypto), !r && "undefined" != typeof window && window.msCrypto && (r = window.msCrypto), !r && void 0 !== c && c.crypto && (r = c.crypto), !r) try {
+        r = require("crypto")
+      } catch (t) {}
+      var i = function() {
+          if (r) {
+            if ("function" == typeof r.getRandomValues) try {
+              return r.getRandomValues(new Uint32Array(1))[0]
+            } catch (t) {}
+            if ("function" == typeof r.randomBytes) try {
+              return r.randomBytes(4).readInt32LE()
+            } catch (t) {}
+          }
+          throw new Error("Native crypto module could not be used to get secure random number.")
+        },
+        n = Object.create || function() {
+          function t() {}
+          return function(e) {
+            var r;
+            return t.prototype = e, r = new t, t.prototype = null, r
+          }
+        }(),
+        a = {},
+        s = a.lib = {},
+        o = s.Base = {
+          extend: function(t) {
+            var e = n(this);
+            return t && e.mixIn(t), e.hasOwnProperty("init") && this.init !== e.init || (e.init = function() {
+              e.$super.init.apply(this, arguments)
+            }), e.init.prototype = e, e.$super = this, e
+          },
+          create: function() {
+            var t = this.extend();
+            return t.init.apply(t, arguments), t
+          },
+          init: function() {},
+          mixIn: function(t) {
+            for (var e in t) t.hasOwnProperty(e) && (this[e] = t[e]);
+            t.hasOwnProperty("toString") && (this.toString = t.toString)
+          },
+          clone: function() {
+            return this.init.prototype.extend(this)
+          }
+        },
+        l = s.WordArray = o.extend({
+          init: function(t, r) {
+            t = this.words = t || [], this.sigBytes = r != e ? r : 4 * t.length
+          },
+          toString: function(t) {
+            return (t || d).stringify(this)
+          },
+          concat: function(t) {
+            var e = this.words,
+              r = t.words,
+              i = this.sigBytes,
+              n = t.sigBytes;
+            if (this.clamp(), i % 4)
+              for (var a = 0; a < n; a++) {
+                var s = r[a >>> 2] >>> 24 - a % 4 * 8 & 255;
+                e[i + a >>> 2] |= s << 24 - (i + a) % 4 * 8
+              } else
+                for (var o = 0; o < n; o += 4) e[i + o >>> 2] = r[o >>> 2];
+            return this.sigBytes += n, this
+          },
+          clamp: function() {
+            var e = this.words,
+              r = this.sigBytes;
+            e[r >>> 2] &= 4294967295 << 32 - r % 4 * 8, e.length = t.ceil(r / 4)
+          },
+          clone: function() {
+            var t = o.clone.call(this);
+            return t.words = this.words.slice(0), t
+          },
+          random: function(t) {
+            for (var e = [], r = 0; r < t; r += 4) e.push(i());
+            return new l.init(e, t)
+          }
+        }),
+        h = a.enc = {},
+        d = h.Hex = {
+          stringify: function(t) {
+            for (var e = t.words, r = t.sigBytes, i = [], n = 0; n < r; n++) {
+              var a = e[n >>> 2] >>> 24 - n % 4 * 8 & 255;
+              i.push((a >>> 4).toString(16)), i.push((15 & a).toString(16))
+            }
+            return i.join("")
+          },
+          parse: function(t) {
+            for (var e = t.length, r = [], i = 0; i < e; i += 2) r[i >>> 3] |= parseInt(t.substr(i, 2), 16) << 24 - i % 8 * 4;
+            return new l.init(r, e / 2)
+          }
+        },
+        u = h.Latin1 = {
+          stringify: function(t) {
+            for (var e = t.words, r = t.sigBytes, i = [], n = 0; n < r; n++) {
+              var a = e[n >>> 2] >>> 24 - n % 4 * 8 & 255;
+              i.push(String.fromCharCode(a))
+            }
+            return i.join("")
+          },
+          parse: function(t) {
+            for (var e = t.length, r = [], i = 0; i < e; i++) r[i >>> 2] |= (255 & t.charCodeAt(i)) << 24 - i % 4 * 8;
+            return new l.init(r, e)
+          }
+        },
+        f = h.Utf8 = {
+          stringify: function(t) {
+            try {
+              return decodeURIComponent(escape(u.stringify(t)))
+            } catch (t) {
+              throw new Error("Malformed UTF-8 data")
+            }
+          },
+          parse: function(t) {
+            return u.parse(unescape(encodeURIComponent(t)))
+          }
+        },
+        _ = s.BufferedBlockAlgorithm = o.extend({
+          reset: function() {
+            this._data = new l.init, this._nDataBytes = 0
+          },
+          _append: function(t) {
+            "string" == typeof t && (t = f.parse(t)), this._data.concat(t), this._nDataBytes += t.sigBytes
+          },
+          _process: function(e) {
+            var r, i = this._data,
+              n = i.words,
+              a = i.sigBytes,
+              s = this.blockSize,
+              o = a / (4 * s),
+              c = (o = e ? t.ceil(o) : t.max((0 | o) - this._minBufferSize, 0)) * s,
+              h = t.min(4 * c, a);
+            if (c) {
+              for (var d = 0; d < c; d += s) this._doProcessBlock(n, d);
+              r = n.splice(0, c), i.sigBytes -= h
+            }
+            return new l.init(r, h)
+          },
+          clone: function() {
+            var t = o.clone.call(this);
+            return t._data = this._data.clone(), t
+          },
+          _minBufferSize: 0
+        });
+      s.Hasher = _.extend({
+        cfg: o.extend(),
+        init: function(t) {
+          this.cfg = this.cfg.extend(t), this.reset()
+        },
+        reset: function() {
+          _.reset.call(this), this._doReset()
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
+            return new p.HMAC.init(t, r).finalize(e)
+          }
+        }
+      });
+      var p = a.algo = {};
+      return a
+    }(Math);
+    return t
+  }()), u.exports
+}
+var _, p = {
+  exports: {}
+};
+
+function g() {
+  return _ || (_ = 1, p.exports = function(t) {
+    return i = (r = t).lib, n = i.Base, a = i.WordArray, (s = r.x64 = {}).Word = n.extend({
+      init: function(t, e) {
+        this.high = t, this.low = e
+      }
+    }), s.WordArray = n.extend({
+      init: function(t, r) {
+        t = this.words = t || [], this.sigBytes = r != e ? r : 8 * t.length
+      },
+      toX32: function() {
+        for (var t = this.words, e = t.length, r = [], i = 0; i < e; i++) {
+          var n = t[i];
+          r.push(n.high), r.push(n.low)
+        }
+        return a.create(r, this.sigBytes)
+      },
+      clone: function() {
+        for (var t = n.clone.call(this), e = t.words = this.words.slice(0), r = e.length, i = 0; i < r; i++) e[i] = e[i].clone();
+        return t
+      }
+    }), t;
+    var e, r, i, n, a, s
+  }(f())), p.exports
+}
+var w, m = {
+  exports: {}
+};
+
+function b() {
+  return w || (w = 1, m.exports = function(t) {
+    return function() {
+      if ("function" == typeof ArrayBuffer) {
+        var e = t.lib.WordArray,
+          r = e.init,
+          i = e.init = function(t) {
+            if (t instanceof ArrayBuffer && (t = new Uint8Array(t)), (t instanceof Int8Array || "undefined" != typeof Uint8ClampedArray && t instanceof Uint8ClampedArray || t instanceof Int16Array || t instanceof Uint16Array || t instanceof Int32Array || t instanceof Uint32Array || t instanceof Float32Array || t instanceof Float64Array) && (t = new Uint8Array(t.buffer, t.byteOffset, t.byteLength)), t instanceof Uint8Array) {
+              for (var e = t.byteLength, i = [], n = 0; n < e; n++) i[n >>> 2] |= t[n] << 24 - n % 4 * 8;
+              r.call(this, i, e)
+            } else r.apply(this, arguments)
+          };
+        i.prototype = e
+      }
+    }(), t.lib.WordArray
+  }(f())), m.exports
+}
+var v, y = {
+  exports: {}
+};
+
+function k() {
+  return v || (v = 1, y.exports = function(t) {
+    return function() {
+      var e = t,
+        r = e.lib.WordArray,
+        i = e.enc;
+
+      function n(t) {
+        return t << 8 & 4278255360 | t >>> 8 & 16711935
+      }
+      i.Utf16 = i.Utf16BE = {
+        stringify: function(t) {
+          for (var e = t.words, r = t.sigBytes, i = [], n = 0; n < r; n += 2) {
+            var a = e[n >>> 2] >>> 16 - n % 4 * 8 & 65535;
+            i.push(String.fromCharCode(a))
+          }
+          return i.join("")
+        },
+        parse: function(t) {
+          for (var e = t.length, i = [], n = 0; n < e; n++) i[n >>> 1] |= t.charCodeAt(n) << 16 - n % 2 * 16;
+          return r.create(i, 2 * e)
+        }
+      }, i.Utf16LE = {
+        stringify: function(t) {
+          for (var e = t.words, r = t.sigBytes, i = [], a = 0; a < r; a += 2) {
+            var s = n(e[a >>> 2] >>> 16 - a % 4 * 8 & 65535);
+            i.push(String.fromCharCode(s))
+          }
+          return i.join("")
+        },
+        parse: function(t) {
+          for (var e = t.length, i = [], a = 0; a < e; a++) i[a >>> 1] |= n(t.charCodeAt(a) << 16 - a % 2 * 16);
+          return r.create(i, 2 * e)
+        }
+      }
+    }(), t.enc.Utf16
+  }(f())), y.exports
+}
+var x, A = {
+  exports: {}
+};
+
+function S() {
+  return x || (x = 1, A.exports = function(t) {
+    return function() {
+      var e = t,
+        r = e.lib.WordArray;
+
+      function i(t, e, i) {
+        for (var n = [], a = 0, s = 0; s < e; s++)
+          if (s % 4) {
+            var o = i[t.charCodeAt(s - 1)] << s % 4 * 2 | i[t.charCodeAt(s)] >>> 6 - s % 4 * 2;
+            n[a >>> 2] |= o << 24 - a % 4 * 8, a++
+          } return r.create(n, a)
+      }
+      e.enc.Base64 = {
+        stringify: function(t) {
+          var e = t.words,
+            r = t.sigBytes,
+            i = this._map;
+          t.clamp();
+          for (var n = [], a = 0; a < r; a += 3)
+            for (var s = (e[a >>> 2] >>> 24 - a % 4 * 8 & 255) << 16 | (e[a + 1 >>> 2] >>> 24 - (a + 1) % 4 * 8 & 255) << 8 | e[a + 2 >>> 2] >>> 24 - (a + 2) % 4 * 8 & 255, o = 0; o < 4 && a + .75 * o < r; o++) n.push(i.charAt(s >>> 6 * (3 - o) & 63));
+          var c = i.charAt(64);
+          if (c)
+            for (; n.length % 4;) n.push(c);
+          return n.join("")
+        },
+        parse: function(t) {
+          var e = t.length,
+            r = this._map,
+            n = this._reverseMap;
+          if (!n) {
+            n = this._reverseMap = [];
+            for (var a = 0; a < r.length; a++) n[r.charCodeAt(a)] = a
+          }
+          var s = r.charAt(64);
+          if (s) {
+            var o = t.indexOf(s); - 1 !== o && (e = o)
+          }
+          return i(t, e, n)
+        },
+        _map: "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/="
+      }
+    }(), t.enc.Base64
+  }(f())), A.exports
+}
+var E, B = {
+  exports: {}
+};
+
+function z() {
+  return E || (E = 1, B.exports = function(t) {
+    return function() {
+      var e = t,
+        r = e.lib.WordArray;
+
+      function i(t, e, i) {
+        for (var n = [], a = 0, s = 0; s < e; s++)
+          if (s % 4) {
+            var o = i[t.charCodeAt(s - 1)] << s % 4 * 2 | i[t.charCodeAt(s)] >>> 6 - s % 4 * 2;
+            n[a >>> 2] |= o << 24 - a % 4 * 8, a++
+          } return r.create(n, a)
+      }
+      e.enc.Base64url = {
+        stringify: function(t, e) {
+          void 0 === e && (e = !0);
+          var r = t.words,
+            i = t.sigBytes,
+            n = e ? this._safe_map : this._map;
+          t.clamp();
+          for (var a = [], s = 0; s < i; s += 3)
+            for (var o = (r[s >>> 2] >>> 24 - s % 4 * 8 & 255) << 16 | (r[s + 1 >>> 2] >>> 24 - (s + 1) % 4 * 8 & 255) << 8 | r[s + 2 >>> 2] >>> 24 - (s + 2) % 4 * 8 & 255, c = 0; c < 4 && s + .75 * c < i; c++) a.push(n.charAt(o >>> 6 * (3 - c) & 63));
+          var l = n.charAt(64);
+          if (l)
+            for (; a.length % 4;) a.push(l);
+          return a.join("")
+        },
+        parse: function(t, e) {
+          void 0 === e && (e = !0);
+          var r = t.length,
+            n = e ? this._safe_map : this._map,
+            a = this._reverseMap;
+          if (!a) {
+            a = this._reverseMap = [];
+            for (var s = 0; s < n.length; s++) a[n.charCodeAt(s)] = s
+          }
+          var o = n.charAt(64);
+          if (o) {
+            var c = t.indexOf(o); - 1 !== c && (r = c)
+          }
+          return i(t, r, a)
+        },
+        _map: "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=",
+        _safe_map: "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_"
+      }
+    }(), t.enc.Base64url
+  }(f())), B.exports
+}
+var R, D = {
+  exports: {}
+};
+
+function C() {
+  return R || (R = 1, D.exports = function(t) {
+    return function(e) {
+      var r = t,
+        i = r.lib,
+        n = i.WordArray,
+        a = i.Hasher,
+        s = r.algo,
+        o = [];
+      ! function() {
+        for (var t = 0; t < 64; t++) o[t] = 4294967296 * e.abs(e.sin(t + 1)) | 0
+      }();
+      var c = s.MD5 = a.extend({
+        _doReset: function() {
+          this._hash = new n.init([1732584193, 4023233417, 2562383102, 271733878])
+        },
+        _doProcessBlock: function(t, e) {
+          for (var r = 0; r < 16; r++) {
+            var i = e + r,
+              n = t[i];
+            t[i] = 16711935 & (n << 8 | n >>> 24) | 4278255360 & (n << 24 | n >>> 8)
+          }
+          var a = this._hash.words,
+            s = t[e + 0],
+            c = t[e + 1],
+            f = t[e + 2],
+            _ = t[e + 3],
+            p = t[e + 4],
+            g = t[e + 5],
+            w = t[e + 6],
+            m = t[e + 7],
+            b = t[e + 8],
+            v = t[e + 9],
+            y = t[e + 10],
+            k = t[e + 11],
+            x = t[e + 12],
+            A = t[e + 13],
+            S = t[e + 14],
+            E = t[e + 15],
+            B = a[0],
+            z = a[1],
+            R = a[2],
+            D = a[3];
+          B = l(B, z, R, D, s, 7, o[0]), D = l(D, B, z, R, c, 12, o[1]), R = l(R, D, B, z, f, 17, o[2]), z = l(z, R, D, B, _, 22, o[3]), B = l(B, z, R, D, p, 7, o[4]), D = l(D, B, z, R, g, 12, o[5]), R = l(R, D, B, z, w, 17, o[6]), z = l(z, R, D, B, m, 22, o[7]), B = l(B, z, R, D, b, 7, o[8]), D = l(D, B, z, R, v, 12, o[9]), R = l(R, D, B, z, y, 17, o[10]), z = l(z, R, D, B, k, 22, o[11]), B = l(B, z, R, D, x, 7, o[12]), D = l(D, B, z, R, A, 12, o[13]), R = l(R, D, B, z, S, 17, o[14]), B = h(B, z = l(z, R, D, B, E, 22, o[15]), R, D, c, 5, o[16]), D = h(D, B, z, R, w, 9, o[17]), R = h(R, D, B, z, k, 14, o[18]), z = h(z, R, D, B, s, 20, o[19]), B = h(B, z, R, D, g, 5, o[20]), D = h(D, B, z, R, y, 9, o[21]), R = h(R, D, B, z, E, 14, o[22]), z = h(z, R, D, B, p, 20, o[23]), B = h(B, z, R, D, v, 5, o[24]), D = h(D, B, z, R, S, 9, o[25]), R = h(R, D, B, z, _, 14, o[26]), z = h(z, R, D, B, b, 20, o[27]), B = h(B, z, R, D, A, 5, o[28]), D = h(D, B, z, R, f, 9, o[29]), R = h(R, D, B, z, m, 14, o[30]), B = d(B, z = h(z, R, D, B, x, 20, o[31]), R, D, g, 4, o[32]), D = d(D, B, z, R, b, 11, o[33]), R = d(R, D, B, z, k, 16, o[34]), z = d(z, R, D, B, S, 23, o[35]), B = d(B, z, R, D, c, 4, o[36]), D = d(D, B, z, R, p, 11, o[37]), R = d(R, D, B, z, m, 16, o[38]), z = d(z, R, D, B, y, 23, o[39]), B = d(B, z, R, D, A, 4, o[40]), D = d(D, B, z, R, s, 11, o[41]), R = d(R, D, B, z, _, 16, o[42]), z = d(z, R, D, B, w, 23, o[43]), B = d(B, z, R, D, v, 4, o[44]), D = d(D, B, z, R, x, 11, o[45]), R = d(R, D, B, z, E, 16, o[46]), B = u(B, z = d(z, R, D, B, f, 23, o[47]), R, D, s, 6, o[48]), D = u(D, B, z, R, m, 10, o[49]), R = u(R, D, B, z, S, 15, o[50]), z = u(z, R, D, B, g, 21, o[51]), B = u(B, z, R, D, x, 6, o[52]), D = u(D, B, z, R, _, 10, o[53]), R = u(R, D, B, z, y, 15, o[54]), z = u(z, R, D, B, c, 21, o[55]), B = u(B, z, R, D, b, 6, o[56]), D = u(D, B, z, R, E, 10, o[57]), R = u(R, D, B, z, w, 15, o[58]), z = u(z, R, D, B, A, 21, o[59]), B = u(B, z, R, D, p, 6, o[60]), D = u(D, B, z, R, k, 10, o[61]), R = u(R, D, B, z, f, 15, o[62]), z = u(z, R, D, B, v, 21, o[63]), a[0] = a[0] + B | 0, a[1] = a[1] + z | 0, a[2] = a[2] + R | 0, a[3] = a[3] + D | 0
+        },
+        _doFinalize: function() {
+          var t = this._data,
+            r = t.words,
+            i = 8 * this._nDataBytes,
+            n = 8 * t.sigBytes;
+          r[n >>> 5] |= 128 << 24 - n % 32;
+          var a = e.floor(i / 4294967296),
+            s = i;
+          r[15 + (n + 64 >>> 9 << 4)] = 16711935 & (a << 8 | a >>> 24) | 4278255360 & (a << 24 | a >>> 8), r[14 + (n + 64 >>> 9 << 4)] = 16711935 & (s << 8 | s >>> 24) | 4278255360 & (s << 24 | s >>> 8), t.sigBytes = 4 * (r.length + 1), this._process();
+          for (var o = this._hash, c = o.words, l = 0; l < 4; l++) {
+            var h = c[l];
+            c[l] = 16711935 & (h << 8 | h >>> 24) | 4278255360 & (h << 24 | h >>> 8)
+          }
+          return o
+        },
+        clone: function() {
+          var t = a.clone.call(this);
+          return t._hash = this._hash.clone(), t
+        }
+      });
+
+      function l(t, e, r, i, n, a, s) {
+        var o = t + (e & r | ~e & i) + n + s;
+        return (o << a | o >>> 32 - a) + e
+      }
+
+      function h(t, e, r, i, n, a, s) {
+        var o = t + (e & i | r & ~i) + n + s;
+        return (o << a | o >>> 32 - a) + e
+      }
+
+      function d(t, e, r, i, n, a, s) {
+        var o = t + (e ^ r ^ i) + n + s;
+        return (o << a | o >>> 32 - a) + e
+      }
+
+      function u(t, e, r, i, n, a, s) {
+        var o = t + (r ^ (e | ~i)) + n + s;
+        return (o << a | o >>> 32 - a) + e
+      }
+      r.MD5 = a._createHelper(c), r.HmacMD5 = a._createHmacHelper(c)
+    }(Math), t.MD5
+  }(f())), D.exports
+}
+var O, M = {
+  exports: {}
+};
+
+function N() {
+  return O || (O = 1, M.exports = function(t) {
+    return r = (e = t).lib, i = r.WordArray, n = r.Hasher, a = e.algo, s = [], o = a.SHA1 = n.extend({
+      _doReset: function() {
+        this._hash = new i.init([1732584193, 4023233417, 2562383102, 271733878, 3285377520])
+      },
+      _doProcessBlock: function(t, e) {
+        for (var r = this._hash.words, i = r[0], n = r[1], a = r[2], o = r[3], c = r[4], l = 0; l < 80; l++) {
+          if (l < 16) s[l] = 0 | t[e + l];
+          else {
+            var h = s[l - 3] ^ s[l - 8] ^ s[l - 14] ^ s[l - 16];
+            s[l] = h << 1 | h >>> 31
+          }
+          var d = (i << 5 | i >>> 27) + c + s[l];
+          d += l < 20 ? 1518500249 + (n & a | ~n & o) : l < 40 ? 1859775393 + (n ^ a ^ o) : l < 60 ? (n & a | n & o | a & o) - 1894007588 : (n ^ a ^ o) - 899497514, c = o, o = a, a = n << 30 | n >>> 2, n = i, i = d
+        }
+        r[0] = r[0] + i | 0, r[1] = r[1] + n | 0, r[2] = r[2] + a | 0, r[3] = r[3] + o | 0, r[4] = r[4] + c | 0
+      },
+      _doFinalize: function() {
+        var t = this._data,
+          e = t.words,
+          r = 8 * this._nDataBytes,
+          i = 8 * t.sigBytes;
+        return e[i >>> 5] |= 128 << 24 - i % 32, e[14 + (i + 64 >>> 9 << 4)] = Math.floor(r / 4294967296), e[15 + (i + 64 >>> 9 << 4)] = r, t.sigBytes = 4 * e.length, this._process(), this._hash
+      },
+      clone: function() {
+        var t = n.clone.call(this);
+        return t._hash = this._hash.clone(), t
+      }
+    }), e.SHA1 = n._createHelper(o), e.HmacSHA1 = n._createHmacHelper(o), t.SHA1;
+    var e, r, i, n, a, s, o
+  }(f())), M.exports
+}
+var T, L = {
+  exports: {}
+};
+
+function P() {
+  return T || (T = 1, L.exports = function(t) {
+    return function(e) {
+      var r = t,
+        i = r.lib,
+        n = i.WordArray,
+        a = i.Hasher,
+        s = r.algo,
+        o = [],
+        c = [];
+      ! function() {
+        function t(t) {
+          for (var r = e.sqrt(t), i = 2; i <= r; i++)
+            if (!(t % i)) return !1;
+          return !0
+        }
+
+        function r(t) {
+          return 4294967296 * (t - (0 | t)) | 0
+        }
+        for (var i = 2, n = 0; n < 64;) t(i) && (n < 8 && (o[n] = r(e.pow(i, .5))), c[n] = r(e.pow(i, 1 / 3)), n++), i++
+      }();
+      var l = [],
+        h = s.SHA256 = a.extend({
+          _doReset: function() {
+            this._hash = new n.init(o.slice(0))
+          },
+          _doProcessBlock: function(t, e) {
+            for (var r = this._hash.words, i = r[0], n = r[1], a = r[2], s = r[3], o = r[4], h = r[5], d = r[6], u = r[7], f = 0; f < 64; f++) {
+              if (f < 16) l[f] = 0 | t[e + f];
+              else {
+                var _ = l[f - 15],
+                  p = (_ << 25 | _ >>> 7) ^ (_ << 14 | _ >>> 18) ^ _ >>> 3,
+                  g = l[f - 2],
+                  w = (g << 15 | g >>> 17) ^ (g << 13 | g >>> 19) ^ g >>> 10;
+                l[f] = p + l[f - 7] + w + l[f - 16]
+              }
+              var m = i & n ^ i & a ^ n & a,
+                b = (i << 30 | i >>> 2) ^ (i << 19 | i >>> 13) ^ (i << 10 | i >>> 22),
+                v = u + ((o << 26 | o >>> 6) ^ (o << 21 | o >>> 11) ^ (o << 7 | o >>> 25)) + (o & h ^ ~o & d) + c[f] + l[f];
+              u = d, d = h, h = o, o = s + v | 0, s = a, a = n, n = i, i = v + (b + m) | 0
+            }
+            r[0] = r[0] + i | 0, r[1] = r[1] + n | 0, r[2] = r[2] + a | 0, r[3] = r[3] + s | 0, r[4] = r[4] + o | 0, r[5] = r[5] + h | 0, r[6] = r[6] + d | 0, r[7] = r[7] + u | 0
+          },
+          _doFinalize: function() {
+            var t = this._data,
+              r = t.words,
+              i = 8 * this._nDataBytes,
+              n = 8 * t.sigBytes;
+            return r[n >>> 5] |= 128 << 24 - n % 32, r[14 + (n + 64 >>> 9 << 4)] = e.floor(i / 4294967296), r[15 + (n + 64 >>> 9 << 4)] = i, t.sigBytes = 4 * r.length, this._process(), this._hash
+          },
+          clone: function() {
+            var t = a.clone.call(this);
+            return t._hash = this._hash.clone(), t
+          }
+        });
+      r.SHA256 = a._createHelper(h), r.HmacSHA256 = a._createHmacHelper(h)
+    }(Math), t.SHA256
+  }(f())), L.exports
+}
+var H, U = {
+  exports: {}
+};
+var F, I = {
+  exports: {}
+};
+
+function $() {
+  return F || (F = 1, I.exports = function(t) {
+    return function() {
+      var e = t,
+        r = e.lib.Hasher,
+        i = e.x64,
+        n = i.Word,
+        a = i.WordArray,
+        s = e.algo;
+
+      function o() {
+        return n.create.apply(n, arguments)
+      }
+      var c = [o(1116352408, 3609767458), o(1899447441, 602891725), o(3049323471, 3964484399), o(3921009573, 2173295548), o(961987163, 4081628472), o(1508970993, 3053834265), o(2453635748, 2937671579), o(2870763221, 3664609560), o(3624381080, 2734883394), o(310598401, 1164996542), o(607225278, 1323610764), o(1426881987, 3590304994), o(1925078388, 4068182383), o(2162078206, 991336113), o(2614888103, 633803317), o(3248222580, 3479774868), o(3835390401, 2666613458), o(4022224774, 944711139), o(264347078, 2341262773), o(604807628, 2007800933), o(770255983, 1495990901), o(1249150122, 1856431235), o(1555081692, 3175218132), o(1996064986, 2198950837), o(2554220882, 3999719339), o(2821834349, 766784016), o(2952996808, 2566594879), o(3210313671, 3203337956), o(3336571891, 1034457026), o(3584528711, 2466948901), o(113926993, 3758326383), o(338241895, 168717936), o(666307205, 1188179964), o(773529912, 1546045734), o(1294757372, 1522805485), o(1396182291, 2643833823), o(1695183700, 2343527390), o(1986661051, 1014477480), o(2177026350, 1206759142), o(2456956037, 344077627), o(2730485921, 1290863460), o(2820302411, 3158454273), o(3259730800, 3505952657), o(3345764771, 106217008), o(3516065817, 3606008344), o(3600352804, 1432725776), o(4094571909, 1467031594), o(275423344, 851169720), o(430227734, 3100823752), o(506948616, 1363258195), o(659060556, 3750685593), o(883997877, 3785050280), o(958139571, 3318307427), o(1322822218, 3812723403), o(1537002063, 2003034995), o(1747873779, 3602036899), o(1955562222, 1575990012), o(2024104815, 1125592928), o(2227730452, 2716904306), o(2361852424, 442776044), o(2428436474, 593698344), o(2756734187, 3733110249), o(3204031479, 2999351573), o(3329325298, 3815920427), o(3391569614, 3928383900), o(3515267271, 566280711), o(3940187606, 3454069534), o(4118630271, 4000239992), o(116418474, 1914138554), o(174292421, 2731055270), o(289380356, 3203993006), o(460393269, 320620315), o(685471733, 587496836), o(852142971, 1086792851), o(1017036298, 365543100), o(1126000580, 2618297676), o(1288033470, 3409855158), o(1501505948, 4234509866), o(1607167915, 987167468), o(1816402316, 1246189591)],
+        l = [];
+      ! function() {
+        for (var t = 0; t < 80; t++) l[t] = o()
+      }();
+      var h = s.SHA512 = r.extend({
+        _doReset: function() {
+          this._hash = new a.init([new n.init(1779033703, 4089235720), new n.init(3144134277, 2227873595), new n.init(1013904242, 4271175723), new n.init(2773480762, 1595750129), new n.init(1359893119, 2917565137), new n.init(2600822924, 725511199), new n.init(528734635, 4215389547), new n.init(1541459225, 327033209)])
+        },
+        _doProcessBlock: function(t, e) {
+          for (var r = this._hash.words, i = r[0], n = r[1], a = r[2], s = r[3], o = r[4], h = r[5], d = r[6], u = r[7], f = i.high, _ = i.low, p = n.high, g = n.low, w = a.high, m = a.low, b = s.high, v = s.low, y = o.high, k = o.low, x = h.high, A = h.low, S = d.high, E = d.low, B = u.high, z = u.low, R = f, D = _, C = p, O = g, M = w, N = m, T = b, L = v, P = y, H = k, U = x, F = A, I = S, $ = E, Z = B, j = z, W = 0; W < 80; W++) {
+            var Y, G, X = l[W];
+            if (W < 16) G = X.high = 0 | t[e + 2 * W], Y = X.low = 0 | t[e + 2 * W + 1];
+            else {
+              var K = l[W - 15],
+                V = K.high,
+                q = K.low,
+                J = (V >>> 1 | q << 31) ^ (V >>> 8 | q << 24) ^ V >>> 7,
+                Q = (q >>> 1 | V << 31) ^ (q >>> 8 | V << 24) ^ (q >>> 7 | V << 25),
+                tt = l[W - 2],
+                et = tt.high,
+                rt = tt.low,
+                it = (et >>> 19 | rt << 13) ^ (et << 3 | rt >>> 29) ^ et >>> 6,
+                nt = (rt >>> 19 | et << 13) ^ (rt << 3 | et >>> 29) ^ (rt >>> 6 | et << 26),
+                at = l[W - 7],
+                st = at.high,
+                ot = at.low,
+                ct = l[W - 16],
+                lt = ct.high,
+                ht = ct.low;
+              G = (G = (G = J + st + ((Y = Q + ot) >>> 0 < Q >>> 0 ? 1 : 0)) + it + ((Y += nt) >>> 0 < nt >>> 0 ? 1 : 0)) + lt + ((Y += ht) >>> 0 < ht >>> 0 ? 1 : 0), X.high = G, X.low = Y
+            }
+            var dt, ut = P & U ^ ~P & I,
+              ft = H & F ^ ~H & $,
+              _t = R & C ^ R & M ^ C & M,
+              pt = D & O ^ D & N ^ O & N,
+              gt = (R >>> 28 | D << 4) ^ (R << 30 | D >>> 2) ^ (R << 25 | D >>> 7),
+              wt = (D >>> 28 | R << 4) ^ (D << 30 | R >>> 2) ^ (D << 25 | R >>> 7),
+              mt = (P >>> 14 | H << 18) ^ (P >>> 18 | H << 14) ^ (P << 23 | H >>> 9),
+              bt = (H >>> 14 | P << 18) ^ (H >>> 18 | P << 14) ^ (H << 23 | P >>> 9),
+              vt = c[W],
+              yt = vt.high,
+              kt = vt.low,
+              xt = Z + mt + ((dt = j + bt) >>> 0 < j >>> 0 ? 1 : 0),
+              At = wt + pt;
+            Z = I, j = $, I = U, $ = F, U = P, F = H, P = T + (xt = (xt = (xt = xt + ut + ((dt += ft) >>> 0 < ft >>> 0 ? 1 : 0)) + yt + ((dt += kt) >>> 0 < kt >>> 0 ? 1 : 0)) + G + ((dt += Y) >>> 0 < Y >>> 0 ? 1 : 0)) + ((H = L + dt | 0) >>> 0 < L >>> 0 ? 1 : 0) | 0, T = M, L = N, M = C, N = O, C = R, O = D, R = xt + (gt + _t + (At >>> 0 < wt >>> 0 ? 1 : 0)) + ((D = dt + At | 0) >>> 0 < dt >>> 0 ? 1 : 0) | 0
+          }
+          _ = i.low = _ + D, i.high = f + R + (_ >>> 0 < D >>> 0 ? 1 : 0), g = n.low = g + O, n.high = p + C + (g >>> 0 < O >>> 0 ? 1 : 0), m = a.low = m + N, a.high = w + M + (m >>> 0 < N >>> 0 ? 1 : 0), v = s.low = v + L, s.high = b + T + (v >>> 0 < L >>> 0 ? 1 : 0), k = o.low = k + H, o.high = y + P + (k >>> 0 < H >>> 0 ? 1 : 0), A = h.low = A + F, h.high = x + U + (A >>> 0 < F >>> 0 ? 1 : 0), E = d.low = E + $, d.high = S + I + (E >>> 0 < $ >>> 0 ? 1 : 0), z = u.low = z + j, u.high = B + Z + (z >>> 0 < j >>> 0 ? 1 : 0)
+        },
+        _doFinalize: function() {
+          var t = this._data,
+            e = t.words,
+            r = 8 * this._nDataBytes,
+            i = 8 * t.sigBytes;
+          return e[i >>> 5] |= 128 << 24 - i % 32, e[30 + (i + 128 >>> 10 << 5)] = Math.floor(r / 4294967296), e[31 + (i + 128 >>> 10 << 5)] = r, t.sigBytes = 4 * e.length, this._process(), this._hash.toX32()
+        },
+        clone: function() {
+          var t = r.clone.call(this);
+          return t._hash = this._hash.clone(), t
+        },
+        blockSize: 32
+      });
+      e.SHA512 = r._createHelper(h), e.HmacSHA512 = r._createHmacHelper(h)
+    }(), t.SHA512
+  }(f(), g())), I.exports
+}
+var Z, j = {
+  exports: {}
+};
+var W, Y = {
+  exports: {}
+};
+
+function G() {
+  return W || (W = 1, Y.exports = function(t) {
+    return function(e) {
+      var r = t,
+        i = r.lib,
+        n = i.WordArray,
+        a = i.Hasher,
+        s = r.x64.Word,
+        o = r.algo,
+        c = [],
+        l = [],
+        h = [];
+      ! function() {
+        for (var t = 1, e = 0, r = 0; r < 24; r++) {
+          c[t + 5 * e] = (r + 1) * (r + 2) / 2 % 64;
+          var i = (2 * t + 3 * e) % 5;
+          t = e % 5, e = i
+        }
+        for (t = 0; t < 5; t++)
+          for (e = 0; e < 5; e++) l[t + 5 * e] = e + (2 * t + 3 * e) % 5 * 5;
+        for (var n = 1, a = 0; a < 24; a++) {
+          for (var o = 0, d = 0, u = 0; u < 7; u++) {
+            if (1 & n) {
+              var f = (1 << u) - 1;
+              f < 32 ? d ^= 1 << f : o ^= 1 << f - 32
+            }
+            128 & n ? n = n << 1 ^ 113 : n <<= 1
+          }
+          h[a] = s.create(o, d)
+        }
+      }();
+      var d = [];
+      ! function() {
+        for (var t = 0; t < 25; t++) d[t] = s.create()
+      }();
+      var u = o.SHA3 = a.extend({
+        cfg: a.cfg.extend({
+          outputLength: 512
+        }),
+        _doReset: function() {
+          for (var t = this._state = [], e = 0; e < 25; e++) t[e] = new s.init;
+          this.blockSize = (1600 - 2 * this.cfg.outputLength) / 32
+        },
+        _doProcessBlock: function(t, e) {
+          for (var r = this._state, i = this.blockSize / 2, n = 0; n < i; n++) {
+            var a = t[e + 2 * n],
+              s = t[e + 2 * n + 1];
+            a = 16711935 & (a << 8 | a >>> 24) | 4278255360 & (a << 24 | a >>> 8), s = 16711935 & (s << 8 | s >>> 24) | 4278255360 & (s << 24 | s >>> 8), (z = r[n]).high ^= s, z.low ^= a
+          }
+          for (var o = 0; o < 24; o++) {
+            for (var u = 0; u < 5; u++) {
+              for (var f = 0, _ = 0, p = 0; p < 5; p++) f ^= (z = r[u + 5 * p]).high, _ ^= z.low;
+              var g = d[u];
+              g.high = f, g.low = _
+            }
+            for (u = 0; u < 5; u++) {
+              var w = d[(u + 4) % 5],
+                m = d[(u + 1) % 5],
+                b = m.high,
+                v = m.low;
+              for (f = w.high ^ (b << 1 | v >>> 31), _ = w.low ^ (v << 1 | b >>> 31), p = 0; p < 5; p++)(z = r[u + 5 * p]).high ^= f, z.low ^= _
+            }
+            for (var y = 1; y < 25; y++) {
+              var k = (z = r[y]).high,
+                x = z.low,
+                A = c[y];
+              A < 32 ? (f = k << A | x >>> 32 - A, _ = x << A | k >>> 32 - A) : (f = x << A - 32 | k >>> 64 - A, _ = k << A - 32 | x >>> 64 - A);
+              var S = d[l[y]];
+              S.high = f, S.low = _
+            }
+            var E = d[0],
+              B = r[0];
+            for (E.high = B.high, E.low = B.low, u = 0; u < 5; u++)
+              for (p = 0; p < 5; p++) {
+                var z = r[y = u + 5 * p],
+                  R = d[y],
+                  D = d[(u + 1) % 5 + 5 * p],
+                  C = d[(u + 2) % 5 + 5 * p];
+                z.high = R.high ^ ~D.high & C.high, z.low = R.low ^ ~D.low & C.low
+              }
+            z = r[0];
+            var O = h[o];
+            z.high ^= O.high, z.low ^= O.low
+          }
+        },
+        _doFinalize: function() {
+          var t = this._data,
+            r = t.words;
+          this._nDataBytes;
+          var i = 8 * t.sigBytes,
+            a = 32 * this.blockSize;
+          r[i >>> 5] |= 1 << 24 - i % 32, r[(e.ceil((i + 1) / a) * a >>> 5) - 1] |= 128, t.sigBytes = 4 * r.length, this._process();
+          for (var s = this._state, o = this.cfg.outputLength / 8, c = o / 8, l = [], h = 0; h < c; h++) {
+            var d = s[h],
+              u = d.high,
+              f = d.low;
+            u = 16711935 & (u << 8 | u >>> 24) | 4278255360 & (u << 24 | u >>> 8), f = 16711935 & (f << 8 | f >>> 24) | 4278255360 & (f << 24 | f >>> 8), l.push(f), l.push(u)
+          }
+          return new n.init(l, o)
+        },
+        clone: function() {
+          for (var t = a.clone.call(this), e = t._state = this._state.slice(0), r = 0; r < 25; r++) e[r] = e[r].clone();
+          return t
+        }
+      });
+      r.SHA3 = a._createHelper(u), r.HmacSHA3 = a._createHmacHelper(u)
+    }(Math), t.SHA3
+  }(f(), g())), Y.exports
+}
+var X, K = {
+  exports: {}
+};
+var V, q = {
+  exports: {}
+};
+
+function J() {
+  return V || (V = 1, q.exports = function(t) {
+    var e, r, i;
+    r = (e = t).lib.Base, i = e.enc.Utf8, e.algo.HMAC = r.extend({
+      init: function(t, e) {
+        t = this._hasher = new t.init, "string" == typeof e && (e = i.parse(e));
+        var r = t.blockSize,
+          n = 4 * r;
+        e.sigBytes > n && (e = t.finalize(e)), e.clamp();
+        for (var a = this._oKey = e.clone(), s = this._iKey = e.clone(), o = a.words, c = s.words, l = 0; l < r; l++) o[l] ^= 1549556828, c[l] ^= 909522486;
+        a.sigBytes = s.sigBytes = n, this.reset()
+      },
+      reset: function() {
+        var t = this._hasher;
+        t.reset(), t.update(this._iKey)
+      },
+      update: function(t) {
+        return this._hasher.update(t), this
+      },
+      finalize: function(t) {
+        var e = this._hasher,
+          r = e.finalize(t);
+        return e.reset(), e.finalize(this._oKey.clone().concat(r))
+      }
+    })
+  }(f())), q.exports
+}
+var Q, tt = {
+  exports: {}
+};
+var et, rt = {
+  exports: {}
+};
+
+function it() {
+  return et || (et = 1, rt.exports = function(t) {
+    return r = (e = t).lib, i = r.Base, n = r.WordArray, a = e.algo, s = a.MD5, o = a.EvpKDF = i.extend({
+      cfg: i.extend({
+        keySize: 4,
+        hasher: s,
+        iterations: 1
+      }),
+      init: function(t) {
+        this.cfg = this.cfg.extend(t)
+      },
+      compute: function(t, e) {
+        for (var r, i = this.cfg, a = i.hasher.create(), s = n.create(), o = s.words, c = i.keySize, l = i.iterations; o.length < c;) {
+          r && a.update(r), r = a.update(t).finalize(e), a.reset();
+          for (var h = 1; h < l; h++) r = a.finalize(r), a.reset();
+          s.concat(r)
+        }
+        return s.sigBytes = 4 * c, s
+      }
+    }), e.EvpKDF = function(t, e, r) {
+      return o.create(r).compute(t, e)
+    }, t.EvpKDF;
+    var e, r, i, n, a, s, o
+  }(f(), N(), J())), rt.exports
+}
+var nt, at = {
+  exports: {}
+};
+
+function st() {
+  return nt || (nt = 1, at.exports = function(t) {
+    t.lib.Cipher || function(e) {
+      var r = t,
+        i = r.lib,
+        n = i.Base,
+        a = i.WordArray,
+        s = i.BufferedBlockAlgorithm,
+        o = r.enc;
+      o.Utf8;
+      var c = o.Base64,
+        l = r.algo.EvpKDF,
+        h = i.Cipher = s.extend({
+          cfg: n.extend(),
+          createEncryptor: function(t, e) {
+            return this.create(this._ENC_XFORM_MODE, t, e)
+          },
+          createDecryptor: function(t, e) {
+            return this.create(this._DEC_XFORM_MODE, t, e)
+          },
+          init: function(t, e, r) {
+            this.cfg = this.cfg.extend(r), this._xformMode = t, this._key = e, this.reset()
+          },
+          reset: function() {
+            s.reset.call(this), this._doReset()
+          },
+          process: function(t) {
+            return this._append(t), this._process()
+          },
+          finalize: function(t) {
+            return t && this._append(t), this._doFinalize()
+          },
+          keySize: 4,
+          ivSize: 4,
+          _ENC_XFORM_MODE: 1,
+          _DEC_XFORM_MODE: 2,
+          _createHelper: function() {
+            function t(t) {
+              return "string" == typeof t ? b : w
+            }
+            return function(e) {
+              return {
+                encrypt: function(r, i, n) {
+                  return t(i).encrypt(e, r, i, n)
+                },
+                decrypt: function(r, i, n) {
+                  return t(i).decrypt(e, r, i, n)
+                }
+              }
+            }
+          }()
+        });
+      i.StreamCipher = h.extend({
+        _doFinalize: function() {
+          return this._process(!0)
+        },
+        blockSize: 1
+      });
+      var d = r.mode = {},
+        u = i.BlockCipherMode = n.extend({
+          createEncryptor: function(t, e) {
+            return this.Encryptor.create(t, e)
+          },
+          createDecryptor: function(t, e) {
+            return this.Decryptor.create(t, e)
+          },
+          init: function(t, e) {
+            this._cipher = t, this._iv = e
+          }
+        }),
+        f = d.CBC = function() {
+          var t = u.extend();
+
+          function r(t, r, i) {
+            var n, a = this._iv;
+            a ? (n = a, this._iv = e) : n = this._prevBlock;
+            for (var s = 0; s < i; s++) t[r + s] ^= n[s]
+          }
+          return t.Encryptor = t.extend({
+            processBlock: function(t, e) {
+              var i = this._cipher,
+                n = i.blockSize;
+              r.call(this, t, e, n), i.encryptBlock(t, e), this._prevBlock = t.slice(e, e + n)
+            }
+          }), t.Decryptor = t.extend({
+            processBlock: function(t, e) {
+              var i = this._cipher,
+                n = i.blockSize,
+                a = t.slice(e, e + n);
+              i.decryptBlock(t, e), r.call(this, t, e, n), this._prevBlock = a
+            }
+          }), t
+        }(),
+        _ = (r.pad = {}).Pkcs7 = {
+          pad: function(t, e) {
+            for (var r = 4 * e, i = r - t.sigBytes % r, n = i << 24 | i << 16 | i << 8 | i, s = [], o = 0; o < i; o += 4) s.push(n);
+            var c = a.create(s, i);
+            t.concat(c)
+          },
+          unpad: function(t) {
+            var e = 255 & t.words[t.sigBytes - 1 >>> 2];
+            t.sigBytes -= e
+          }
+        };
+      i.BlockCipher = h.extend({
+        cfg: h.cfg.extend({
+          mode: f,
+          padding: _
+        }),
+        reset: function() {
+          var t;
+          h.reset.call(this);
+          var e = this.cfg,
+            r = e.iv,
+            i = e.mode;
+          this._xformMode == this._ENC_XFORM_MODE ? t = i.createEncryptor : (t = i.createDecryptor, this._minBufferSize = 1), this._mode && this._mode.__creator == t ? this._mode.init(this, r && r.words) : (this._mode = t.call(i, this, r && r.words), this._mode.__creator = t)
+        },
+        _doProcessBlock: function(t, e) {
+          this._mode.processBlock(t, e)
+        },
+        _doFinalize: function() {
+          var t, e = this.cfg.padding;
+          return this._xformMode == this._ENC_XFORM_MODE ? (e.pad(this._data, this.blockSize), t = this._process(!0)) : (t = this._process(!0), e.unpad(t)), t
+        },
+        blockSize: 4
+      });
+      var p = i.CipherParams = n.extend({
+          init: function(t) {
+            this.mixIn(t)
+          },
+          toString: function(t) {
+            return (t || this.formatter).stringify(this)
+          }
+        }),
+        g = (r.format = {}).OpenSSL = {
+          stringify: function(t) {
+            var e = t.ciphertext,
+              r = t.salt;
+            return (r ? a.create([1398893684, 1701076831]).concat(r).concat(e) : e).toString(c)
+          },
+          parse: function(t) {
+            var e, r = c.parse(t),
+              i = r.words;
+            return 1398893684 == i[0] && 1701076831 == i[1] && (e = a.create(i.slice(2, 4)), i.splice(0, 4), r.sigBytes -= 16), p.create({
+              ciphertext: r,
+              salt: e
+            })
+          }
+        },
+        w = i.SerializableCipher = n.extend({
+          cfg: n.extend({
+            format: g
+          }),
+          encrypt: function(t, e, r, i) {
+            i = this.cfg.extend(i);
+            var n = t.createEncryptor(r, i),
+              a = n.finalize(e),
+              s = n.cfg;
+            return p.create({
+              ciphertext: a,
+              key: r,
+              iv: s.iv,
+              algorithm: t,
+              mode: s.mode,
+              padding: s.padding,
+              blockSize: t.blockSize,
+              formatter: i.format
+            })
+          },
+          decrypt: function(t, e, r, i) {
+            return i = this.cfg.extend(i), e = this._parse(e, i.format), t.createDecryptor(r, i).finalize(e.ciphertext)
+          },
+          _parse: function(t, e) {
+            return "string" == typeof t ? e.parse(t, this) : t
+          }
+        }),
+        m = (r.kdf = {}).OpenSSL = {
+          execute: function(t, e, r, i, n) {
+            if (i || (i = a.random(8)), n) s = l.create({
+              keySize: e + r,
+              hasher: n
+            }).compute(t, i);
+            else var s = l.create({
+              keySize: e + r
+            }).compute(t, i);
+            var o = a.create(s.words.slice(e), 4 * r);
+            return s.sigBytes = 4 * e, p.create({
+              key: s,
+              iv: o,
+              salt: i
+            })
+          }
+        },
+        b = i.PasswordBasedCipher = w.extend({
+          cfg: w.cfg.extend({
+            kdf: m
+          }),
+          encrypt: function(t, e, r, i) {
+            var n = (i = this.cfg.extend(i)).kdf.execute(r, t.keySize, t.ivSize, i.salt, i.hasher);
+            i.iv = n.iv;
+            var a = w.encrypt.call(this, t, e, n.key, i);
+            return a.mixIn(n), a
+          },
+          decrypt: function(t, e, r, i) {
+            i = this.cfg.extend(i), e = this._parse(e, i.format);
+            var n = i.kdf.execute(r, t.keySize, t.ivSize, e.salt, i.hasher);
+            return i.iv = n.iv, w.decrypt.call(this, t, e, n.key, i)
+          }
+        })
+    }()
+  }(f(), it())), at.exports
+}
+var ot, ct = {
+  exports: {}
+};
+
+function lt() {
+  return ot || (ot = 1, ct.exports = function(t) {
+    return t.mode.CFB = function() {
+      var e = t.lib.BlockCipherMode.extend();
+
+      function r(t, e, r, i) {
+        var n, a = this._iv;
+        a ? (n = a.slice(0), this._iv = void 0) : n = this._prevBlock, i.encryptBlock(n, 0);
+        for (var s = 0; s < r; s++) t[e + s] ^= n[s]
+      }
+      return e.Encryptor = e.extend({
+        processBlock: function(t, e) {
+          var i = this._cipher,
+            n = i.blockSize;
+          r.call(this, t, e, n, i), this._prevBlock = t.slice(e, e + n)
+        }
+      }), e.Decryptor = e.extend({
+        processBlock: function(t, e) {
+          var i = this._cipher,
+            n = i.blockSize,
+            a = t.slice(e, e + n);
+          r.call(this, t, e, n, i), this._prevBlock = a
+        }
+      }), e
+    }(), t.mode.CFB
+  }(f(), st())), ct.exports
+}
+var ht, dt = {
+  exports: {}
+};
+
+function ut() {
+  return ht || (ht = 1, dt.exports = function(t) {
+    return t.mode.CTR = (e = t.lib.BlockCipherMode.extend(), r = e.Encryptor = e.extend({
+      processBlock: function(t, e) {
+        var r = this._cipher,
+          i = r.blockSize,
+          n = this._iv,
+          a = this._counter;
+        n && (a = this._counter = n.slice(0), this._iv = void 0);
+        var s = a.slice(0);
+        r.encryptBlock(s, 0), a[i - 1] = a[i - 1] + 1 | 0;
+        for (var o = 0; o < i; o++) t[e + o] ^= s[o]
+      }
+    }), e.Decryptor = r, e), t.mode.CTR;
+    var e, r
+  }(f(), st())), dt.exports
+}
+var ft, _t = {
+  exports: {}
+};
+
+function pt() {
+  return ft || (ft = 1, _t.exports = function(t) {
+    return t.mode.CTRGladman = function() {
+      var e = t.lib.BlockCipherMode.extend();
+
+      function r(t) {
+        if (255 & ~(t >> 24)) t += 1 << 24;
+        else {
+          var e = t >> 16 & 255,
+            r = t >> 8 & 255,
+            i = 255 & t;
+          255 === e ? (e = 0, 255 === r ? (r = 0, 255 === i ? i = 0 : ++i) : ++r) : ++e, t = 0, t += e << 16, t += r << 8, t += i
+        }
+        return t
+      }
+
+      function i(t) {
+        return 0 === (t[0] = r(t[0])) && (t[1] = r(t[1])), t
+      }
+      var n = e.Encryptor = e.extend({
+        processBlock: function(t, e) {
+          var r = this._cipher,
+            n = r.blockSize,
+            a = this._iv,
+            s = this._counter;
+          a && (s = this._counter = a.slice(0), this._iv = void 0), i(s);
+          var o = s.slice(0);
+          r.encryptBlock(o, 0);
+          for (var c = 0; c < n; c++) t[e + c] ^= o[c]
+        }
+      });
+      return e.Decryptor = n, e
+    }(), t.mode.CTRGladman
+  }(f(), st())), _t.exports
+}
+var gt, wt = {
+  exports: {}
+};
+
+function mt() {
+  return gt || (gt = 1, wt.exports = function(t) {
+    return t.mode.OFB = (e = t.lib.BlockCipherMode.extend(), r = e.Encryptor = e.extend({
+      processBlock: function(t, e) {
+        var r = this._cipher,
+          i = r.blockSize,
+          n = this._iv,
+          a = this._keystream;
+        n && (a = this._keystream = n.slice(0), this._iv = void 0), r.encryptBlock(a, 0);
+        for (var s = 0; s < i; s++) t[e + s] ^= a[s]
+      }
+    }), e.Decryptor = r, e), t.mode.OFB;
+    var e, r
+  }(f(), st())), wt.exports
+}
+var bt, vt = {
+  exports: {}
+};
+var yt, kt = {
+  exports: {}
+};
+var xt, At = {
+  exports: {}
+};
+var St, Et = {
+  exports: {}
+};
+var Bt, zt = {
+  exports: {}
+};
+var Rt, Dt = {
+  exports: {}
+};
+var Ct, Ot = {
+  exports: {}
+};
+var Mt, Nt = {
+  exports: {}
+};
+var Tt, Lt = {
+  exports: {}
+};
+
+function Pt() {
+  return Tt || (Tt = 1, Lt.exports = function(t) {
+    return function() {
+      var e = t,
+        r = e.lib,
+        i = r.WordArray,
+        n = r.BlockCipher,
+        a = e.algo,
+        s = [57, 49, 41, 33, 25, 17, 9, 1, 58, 50, 42, 34, 26, 18, 10, 2, 59, 51, 43, 35, 27, 19, 11, 3, 60, 52, 44, 36, 63, 55, 47, 39, 31, 23, 15, 7, 62, 54, 46, 38, 30, 22, 14, 6, 61, 53, 45, 37, 29, 21, 13, 5, 28, 20, 12, 4],
+        o = [14, 17, 11, 24, 1, 5, 3, 28, 15, 6, 21, 10, 23, 19, 12, 4, 26, 8, 16, 7, 27, 20, 13, 2, 41, 52, 31, 37, 47, 55, 30, 40, 51, 45, 33, 48, 44, 49, 39, 56, 34, 53, 46, 42, 50, 36, 29, 32],
+        c = [1, 2, 4, 6, 8, 10, 12, 14, 15, 17, 19, 21, 23, 25, 27, 28],
+        l = [{
+          0: 8421888,
+          268435456: 32768,
+          536870912: 8421378,
+          805306368: 2,
+          1073741824: 512,
+          1342177280: 8421890,
+          1610612736: 8389122,
+          1879048192: 8388608,
+          2147483648: 514,
+          2415919104: 8389120,
+          2684354560: 33280,
+          2952790016: 8421376,
+          3221225472: 32770,
+          3489660928: 8388610,
+          3758096384: 0,
+          4026531840: 33282,
+          134217728: 0,
+          402653184: 8421890,
+          671088640: 33282,
+          939524096: 32768,
+          1207959552: 8421888,
+          1476395008: 512,
+          1744830464: 8421378,
+          2013265920: 2,
+          2281701376: 8389120,
+          2550136832: 33280,
+          2818572288: 8421376,
+          3087007744: 8389122,
+          3355443200: 8388610,
+          3623878656: 32770,
+          3892314112: 514,
+          4160749568: 8388608,
+          1: 32768,
+          268435457: 2,
+          536870913: 8421888,
+          805306369: 8388608,
+          1073741825: 8421378,
+          1342177281: 33280,
+          1610612737: 512,
+          1879048193: 8389122,
+          2147483649: 8421890,
+          2415919105: 8421376,
+          2684354561: 8388610,
+          2952790017: 33282,
+          3221225473: 514,
+          3489660929: 8389120,
+          3758096385: 32770,
+          4026531841: 0,
+          134217729: 8421890,
+          402653185: 8421376,
+          671088641: 8388608,
+          939524097: 512,
+          1207959553: 32768,
+          1476395009: 8388610,
+          1744830465: 2,
+          2013265921: 33282,
+          2281701377: 32770,
+          2550136833: 8389122,
+          2818572289: 514,
+          3087007745: 8421888,
+          3355443201: 8389120,
+          3623878657: 0,
+          3892314113: 33280,
+          4160749569: 8421378
+        }, {
+          0: 1074282512,
+          16777216: 16384,
+          33554432: 524288,
+          50331648: 1074266128,
+          67108864: 1073741840,
+          83886080: 1074282496,
+          100663296: 1073758208,
+          117440512: 16,
+          134217728: 540672,
+          150994944: 1073758224,
+          167772160: 1073741824,
+          184549376: 540688,
+          201326592: 524304,
+          218103808: 0,
+          234881024: 16400,
+          251658240: 1074266112,
+          8388608: 1073758208,
+          25165824: 540688,
+          41943040: 16,
+          58720256: 1073758224,
+          75497472: 1074282512,
+          92274688: 1073741824,
+          109051904: 524288,
+          125829120: 1074266128,
+          142606336: 524304,
+          159383552: 0,
+          176160768: 16384,
+          192937984: 1074266112,
+          209715200: 1073741840,
+          226492416: 540672,
+          243269632: 1074282496,
+          260046848: 16400,
+          268435456: 0,
+          285212672: 1074266128,
+          301989888: 1073758224,
+          318767104: 1074282496,
+          335544320: 1074266112,
+          352321536: 16,
+          369098752: 540688,
+          385875968: 16384,
+          402653184: 16400,
+          419430400: 524288,
+          436207616: 524304,
+          452984832: 1073741840,
+          469762048: 540672,
+          486539264: 1073758208,
+          503316480: 1073741824,
+          520093696: 1074282512,
+          276824064: 540688,
+          293601280: 524288,
+          310378496: 1074266112,
+          327155712: 16384,
+          343932928: 1073758208,
+          360710144: 1074282512,
+          377487360: 16,
+          394264576: 1073741824,
+          411041792: 1074282496,
+          427819008: 1073741840,
+          444596224: 1073758224,
+          461373440: 524304,
+          478150656: 0,
+          494927872: 16400,
+          511705088: 1074266128,
+          528482304: 540672
+        }, {
+          0: 260,
+          1048576: 0,
+          2097152: 67109120,
+          3145728: 65796,
+          4194304: 65540,
+          5242880: 67108868,
+          6291456: 67174660,
+          7340032: 67174400,
+          8388608: 67108864,
+          9437184: 67174656,
+          10485760: 65792,
+          11534336: 67174404,
+          12582912: 67109124,
+          13631488: 65536,
+          14680064: 4,
+          15728640: 256,
+          524288: 67174656,
+          1572864: 67174404,
+          2621440: 0,
+          3670016: 67109120,
+          4718592: 67108868,
+          5767168: 65536,
+          6815744: 65540,
+          7864320: 260,
+          8912896: 4,
+          9961472: 256,
+          11010048: 67174400,
+          12058624: 65796,
+          13107200: 65792,
+          14155776: 67109124,
+          15204352: 67174660,
+          16252928: 67108864,
+          16777216: 67174656,
+          17825792: 65540,
+          18874368: 65536,
+          19922944: 67109120,
+          20971520: 256,
+          22020096: 67174660,
+          23068672: 67108868,
+          24117248: 0,
+          25165824: 67109124,
+          26214400: 67108864,
+          27262976: 4,
+          28311552: 65792,
+          29360128: 67174400,
+          30408704: 260,
+          31457280: 65796,
+          32505856: 67174404,
+          17301504: 67108864,
+          18350080: 260,
+          19398656: 67174656,
+          20447232: 0,
+          21495808: 65540,
+          22544384: 67109120,
+          23592960: 256,
+          24641536: 67174404,
+          25690112: 65536,
+          26738688: 67174660,
+          27787264: 65796,
+          28835840: 67108868,
+          29884416: 67109124,
+          30932992: 67174400,
+          31981568: 4,
+          33030144: 65792
+        }, {
+          0: 2151682048,
+          65536: 2147487808,
+          131072: 4198464,
+          196608: 2151677952,
+          262144: 0,
+          327680: 4198400,
+          393216: 2147483712,
+          458752: 4194368,
+          524288: 2147483648,
+          589824: 4194304,
+          655360: 64,
+          720896: 2147487744,
+          786432: 2151678016,
+          851968: 4160,
+          917504: 4096,
+          983040: 2151682112,
+          32768: 2147487808,
+          98304: 64,
+          163840: 2151678016,
+          229376: 2147487744,
+          294912: 4198400,
+          360448: 2151682112,
+          425984: 0,
+          491520: 2151677952,
+          557056: 4096,
+          622592: 2151682048,
+          688128: 4194304,
+          753664: 4160,
+          819200: 2147483648,
+          884736: 4194368,
+          950272: 4198464,
+          1015808: 2147483712,
+          1048576: 4194368,
+          1114112: 4198400,
+          1179648: 2147483712,
+          1245184: 0,
+          1310720: 4160,
+          1376256: 2151678016,
+          1441792: 2151682048,
+          1507328: 2147487808,
+          1572864: 2151682112,
+          1638400: 2147483648,
+          1703936: 2151677952,
+          1769472: 4198464,
+          1835008: 2147487744,
+          1900544: 4194304,
+          1966080: 64,
+          2031616: 4096,
+          1081344: 2151677952,
+          1146880: 2151682112,
+          1212416: 0,
+          1277952: 4198400,
+          1343488: 4194368,
+          1409024: 2147483648,
+          1474560: 2147487808,
+          1540096: 64,
+          1605632: 2147483712,
+          1671168: 4096,
+          1736704: 2147487744,
+          1802240: 2151678016,
+          1867776: 4160,
+          1933312: 2151682048,
+          1998848: 4194304,
+          2064384: 4198464
+        }, {
+          0: 128,
+          4096: 17039360,
+          8192: 262144,
+          12288: 536870912,
+          16384: 537133184,
+          20480: 16777344,
+          24576: 553648256,
+          28672: 262272,
+          32768: 16777216,
+          36864: 537133056,
+          40960: 536871040,
+          45056: 553910400,
+          49152: 553910272,
+          53248: 0,
+          57344: 17039488,
+          61440: 553648128,
+          2048: 17039488,
+          6144: 553648256,
+          10240: 128,
+          14336: 17039360,
+          18432: 262144,
+          22528: 537133184,
+          26624: 553910272,
+          30720: 536870912,
+          34816: 537133056,
+          38912: 0,
+          43008: 553910400,
+          47104: 16777344,
+          51200: 536871040,
+          55296: 553648128,
+          59392: 16777216,
+          63488: 262272,
+          65536: 262144,
+          69632: 128,
+          73728: 536870912,
+          77824: 553648256,
+          81920: 16777344,
+          86016: 553910272,
+          90112: 537133184,
+          94208: 16777216,
+          98304: 553910400,
+          102400: 553648128,
+          106496: 17039360,
+          110592: 537133056,
+          114688: 262272,
+          118784: 536871040,
+          122880: 0,
+          126976: 17039488,
+          67584: 553648256,
+          71680: 16777216,
+          75776: 17039360,
+          79872: 537133184,
+          83968: 536870912,
+          88064: 17039488,
+          92160: 128,
+          96256: 553910272,
+          100352: 262272,
+          104448: 553910400,
+          108544: 0,
+          112640: 553648128,
+          116736: 16777344,
+          120832: 262144,
+          124928: 537133056,
+          129024: 536871040
+        }, {
+          0: 268435464,
+          256: 8192,
+          512: 270532608,
+          768: 270540808,
+          1024: 268443648,
+          1280: 2097152,
+          1536: 2097160,
+          1792: 268435456,
+          2048: 0,
+          2304: 268443656,
+          2560: 2105344,
+          2816: 8,
+          3072: 270532616,
+          3328: 2105352,
+          3584: 8200,
+          3840: 270540800,
+          128: 270532608,
+          384: 270540808,
+          640: 8,
+          896: 2097152,
+          1152: 2105352,
+          1408: 268435464,
+          1664: 268443648,
+          1920: 8200,
+          2176: 2097160,
+          2432: 8192,
+          2688: 268443656,
+          2944: 270532616,
+          3200: 0,
+          3456: 270540800,
+          3712: 2105344,
+          3968: 268435456,
+          4096: 268443648,
+          4352: 270532616,
+          4608: 270540808,
+          4864: 8200,
+          5120: 2097152,
+          5376: 268435456,
+          5632: 268435464,
+          5888: 2105344,
+          6144: 2105352,
+          6400: 0,
+          6656: 8,
+          6912: 270532608,
+          7168: 8192,
+          7424: 268443656,
+          7680: 270540800,
+          7936: 2097160,
+          4224: 8,
+          4480: 2105344,
+          4736: 2097152,
+          4992: 268435464,
+          5248: 268443648,
+          5504: 8200,
+          5760: 270540808,
+          6016: 270532608,
+          6272: 270540800,
+          6528: 270532616,
+          6784: 8192,
+          7040: 2105352,
+          7296: 2097160,
+          7552: 0,
+          7808: 268435456,
+          8064: 268443656
+        }, {
+          0: 1048576,
+          16: 33555457,
+          32: 1024,
+          48: 1049601,
+          64: 34604033,
+          80: 0,
+          96: 1,
+          112: 34603009,
+          128: 33555456,
+          144: 1048577,
+          160: 33554433,
+          176: 34604032,
+          192: 34603008,
+          208: 1025,
+          224: 1049600,
+          240: 33554432,
+          8: 34603009,
+          24: 0,
+          40: 33555457,
+          56: 34604032,
+          72: 1048576,
+          88: 33554433,
+          104: 33554432,
+          120: 1025,
+          136: 1049601,
+          152: 33555456,
+          168: 34603008,
+          184: 1048577,
+          200: 1024,
+          216: 34604033,
+          232: 1,
+          248: 1049600,
+          256: 33554432,
+          272: 1048576,
+          288: 33555457,
+          304: 34603009,
+          320: 1048577,
+          336: 33555456,
+          352: 34604032,
+          368: 1049601,
+          384: 1025,
+          400: 34604033,
+          416: 1049600,
+          432: 1,
+          448: 0,
+          464: 34603008,
+          480: 33554433,
+          496: 1024,
+          264: 1049600,
+          280: 33555457,
+          296: 34603009,
+          312: 1,
+          328: 33554432,
+          344: 1048576,
+          360: 1025,
+          376: 34604032,
+          392: 33554433,
+          408: 34603008,
+          424: 0,
+          440: 34604033,
+          456: 1049601,
+          472: 1024,
+          488: 33555456,
+          504: 1048577
+        }, {
+          0: 134219808,
+          1: 131072,
+          2: 134217728,
+          3: 32,
+          4: 131104,
+          5: 134350880,
+          6: 134350848,
+          7: 2048,
+          8: 134348800,
+          9: 134219776,
+          10: 133120,
+          11: 134348832,
+          12: 2080,
+          13: 0,
+          14: 134217760,
+          15: 133152,
+          2147483648: 2048,
+          2147483649: 134350880,
+          2147483650: 134219808,
+          2147483651: 134217728,
+          2147483652: 134348800,
+          2147483653: 133120,
+          2147483654: 133152,
+          2147483655: 32,
+          2147483656: 134217760,
+          2147483657: 2080,
+          2147483658: 131104,
+          2147483659: 134350848,
+          2147483660: 0,
+          2147483661: 134348832,
+          2147483662: 134219776,
+          2147483663: 131072,
+          16: 133152,
+          17: 134350848,
+          18: 32,
+          19: 2048,
+          20: 134219776,
+          21: 134217760,
+          22: 134348832,
+          23: 131072,
+          24: 0,
+          25: 131104,
+          26: 134348800,
+          27: 134219808,
+          28: 134350880,
+          29: 133120,
+          30: 2080,
+          31: 134217728,
+          2147483664: 131072,
+          2147483665: 2048,
+          2147483666: 134348832,
+          2147483667: 133152,
+          2147483668: 32,
+          2147483669: 134348800,
+          2147483670: 134217728,
+          2147483671: 134219808,
+          2147483672: 134350880,
+          2147483673: 134217760,
+          2147483674: 134219776,
+          2147483675: 0,
+          2147483676: 133120,
+          2147483677: 2080,
+          2147483678: 131104,
+          2147483679: 134350848
+        }],
+        h = [4160749569, 528482304, 33030144, 2064384, 129024, 8064, 504, 2147483679],
+        d = a.DES = n.extend({
+          _doReset: function() {
+            for (var t = this._key.words, e = [], r = 0; r < 56; r++) {
+              var i = s[r] - 1;
+              e[r] = t[i >>> 5] >>> 31 - i % 32 & 1
+            }
+            for (var n = this._subKeys = [], a = 0; a < 16; a++) {
+              var l = n[a] = [],
+                h = c[a];
+              for (r = 0; r < 24; r++) l[r / 6 | 0] |= e[(o[r] - 1 + h) % 28] << 31 - r % 6, l[4 + (r / 6 | 0)] |= e[28 + (o[r + 24] - 1 + h) % 28] << 31 - r % 6;
+              for (l[0] = l[0] << 1 | l[0] >>> 31, r = 1; r < 7; r++) l[r] = l[r] >>> 4 * (r - 1) + 3;
+              l[7] = l[7] << 5 | l[7] >>> 27
+            }
+            var d = this._invSubKeys = [];
+            for (r = 0; r < 16; r++) d[r] = n[15 - r]
+          },
+          encryptBlock: function(t, e) {
+            this._doCryptBlock(t, e, this._subKeys)
+          },
+          decryptBlock: function(t, e) {
+            this._doCryptBlock(t, e, this._invSubKeys)
+          },
+          _doCryptBlock: function(t, e, r) {
+            this._lBlock = t[e], this._rBlock = t[e + 1], u.call(this, 4, 252645135), u.call(this, 16, 65535), f.call(this, 2, 858993459), f.call(this, 8, 16711935), u.call(this, 1, 1431655765);
+            for (var i = 0; i < 16; i++) {
+              for (var n = r[i], a = this._lBlock, s = this._rBlock, o = 0, c = 0; c < 8; c++) o |= l[c][((s ^ n[c]) & h[c]) >>> 0];
+              this._lBlock = s, this._rBlock = a ^ o
+            }
+            var d = this._lBlock;
+            this._lBlock = this._rBlock, this._rBlock = d, u.call(this, 1, 1431655765), f.call(this, 8, 16711935), f.call(this, 2, 858993459), u.call(this, 16, 65535), u.call(this, 4, 252645135), t[e] = this._lBlock, t[e + 1] = this._rBlock
+          },
+          keySize: 2,
+          ivSize: 2,
+          blockSize: 2
+        });
+
+      function u(t, e) {
+        var r = (this._lBlock >>> t ^ this._rBlock) & e;
+        this._rBlock ^= r, this._lBlock ^= r << t
+      }
+
+      function f(t, e) {
+        var r = (this._rBlock >>> t ^ this._lBlock) & e;
+        this._lBlock ^= r, this._rBlock ^= r << t
+      }
+      e.DES = n._createHelper(d);
+      var _ = a.TripleDES = n.extend({
+        _doReset: function() {
+          var t = this._key.words;
+          if (2 !== t.length && 4 !== t.length && t.length < 6) throw new Error("Invalid key length - 3DES requires the key length to be 64, 128, 192 or >192.");
+          var e = t.slice(0, 2),
+            r = t.length < 4 ? t.slice(0, 2) : t.slice(2, 4),
+            n = t.length < 6 ? t.slice(0, 2) : t.slice(4, 6);
+          this._des1 = d.createEncryptor(i.create(e)), this._des2 = d.createEncryptor(i.create(r)), this._des3 = d.createEncryptor(i.create(n))
+        },
+        encryptBlock: function(t, e) {
+          this._des1.encryptBlock(t, e), this._des2.decryptBlock(t, e), this._des3.encryptBlock(t, e)
+        },
+        decryptBlock: function(t, e) {
+          this._des3.decryptBlock(t, e), this._des2.encryptBlock(t, e), this._des1.decryptBlock(t, e)
+        },
+        keySize: 6,
+        ivSize: 2,
+        blockSize: 2
+      });
+      e.TripleDES = n._createHelper(_)
+    }(), t.TripleDES
+  }(f(), S(), C(), it(), st())), Lt.exports
+}
+var Ht, Ut = {
+  exports: {}
+};
+var Ft, It = {
+  exports: {}
+};
+var $t, Zt = {
+  exports: {}
+};
+var jt, Wt = {
+  exports: {}
+};
+
+function Yt() {
+  return jt || (jt = 1, Wt.exports = function(t) {
+    return function() {
+      var e = t,
+        r = e.lib.BlockCipher,
+        i = e.algo;
+      const n = 16,
+        a = [608135816, 2242054355, 320440878, 57701188, 2752067618, 698298832, 137296536, 3964562569, 1160258022, 953160567, 3193202383, 887688300, 3232508343, 3380367581, 1065670069, 3041331479, 2450970073, 2306472731],
+        s = [
+          [3509652390, 2564797868, 805139163, 3491422135, 3101798381, 1780907670, 3128725573, 4046225305, 614570311, 3012652279, 134345442, 2240740374, 1667834072, 1901547113, 2757295779, 4103290238, 227898511, 1921955416, 1904987480, 2182433518, 2069144605, 3260701109, 2620446009, 720527379, 3318853667, 677414384, 3393288472, 3101374703, 2390351024, 1614419982, 1822297739, 2954791486, 3608508353, 3174124327, 2024746970, 1432378464, 3864339955, 2857741204, 1464375394, 1676153920, 1439316330, 715854006, 3033291828, 289532110, 2706671279, 2087905683, 3018724369, 1668267050, 732546397, 1947742710, 3462151702, 2609353502, 2950085171, 1814351708, 2050118529, 680887927, 999245976, 1800124847, 3300911131, 1713906067, 1641548236, 4213287313, 1216130144, 1575780402, 4018429277, 3917837745, 3693486850, 3949271944, 596196993, 3549867205, 258830323, 2213823033, 772490370, 2760122372, 1774776394, 2652871518, 566650946, 4142492826, 1728879713, 2882767088, 1783734482, 3629395816, 2517608232, 2874225571, 1861159788, 326777828, 3124490320, 2130389656, 2716951837, 967770486, 1724537150, 2185432712, 2364442137, 1164943284, 2105845187, 998989502, 3765401048, 2244026483, 1075463327, 1455516326, 1322494562, 910128902, 469688178, 1117454909, 936433444, 3490320968, 3675253459, 1240580251, 122909385, 2157517691, 634681816, 4142456567, 3825094682, 3061402683, 2540495037, 79693498, 3249098678, 1084186820, 1583128258, 426386531, 1761308591, 1047286709, 322548459, 995290223, 1845252383, 2603652396, 3431023940, 2942221577, 3202600964, 3727903485, 1712269319, 422464435, 3234572375, 1170764815, 3523960633, 3117677531, 1434042557, 442511882, 3600875718, 1076654713, 1738483198, 4213154764, 2393238008, 3677496056, 1014306527, 4251020053, 793779912, 2902807211, 842905082, 4246964064, 1395751752, 1040244610, 2656851899, 3396308128, 445077038, 3742853595, 3577915638, 679411651, 2892444358, 2354009459, 1767581616, 3150600392, 3791627101, 3102740896, 284835224, 4246832056, 1258075500, 768725851, 2589189241, 3069724005, 3532540348, 1274779536, 3789419226, 2764799539, 1660621633, 3471099624, 4011903706, 913787905, 3497959166, 737222580, 2514213453, 2928710040, 3937242737, 1804850592, 3499020752, 2949064160, 2386320175, 2390070455, 2415321851, 4061277028, 2290661394, 2416832540, 1336762016, 1754252060, 3520065937, 3014181293, 791618072, 3188594551, 3933548030, 2332172193, 3852520463, 3043980520, 413987798, 3465142937, 3030929376, 4245938359, 2093235073, 3534596313, 375366246, 2157278981, 2479649556, 555357303, 3870105701, 2008414854, 3344188149, 4221384143, 3956125452, 2067696032, 3594591187, 2921233993, 2428461, 544322398, 577241275, 1471733935, 610547355, 4027169054, 1432588573, 1507829418, 2025931657, 3646575487, 545086370, 48609733, 2200306550, 1653985193, 298326376, 1316178497, 3007786442, 2064951626, 458293330, 2589141269, 3591329599, 3164325604, 727753846, 2179363840, 146436021, 1461446943, 4069977195, 705550613, 3059967265, 3887724982, 4281599278, 3313849956, 1404054877, 2845806497, 146425753, 1854211946],
+          [1266315497, 3048417604, 3681880366, 3289982499, 290971e4, 1235738493, 2632868024, 2414719590, 3970600049, 1771706367, 1449415276, 3266420449, 422970021, 1963543593, 2690192192, 3826793022, 1062508698, 1531092325, 1804592342, 2583117782, 2714934279, 4024971509, 1294809318, 4028980673, 1289560198, 2221992742, 1669523910, 35572830, 157838143, 1052438473, 1016535060, 1802137761, 1753167236, 1386275462, 3080475397, 2857371447, 1040679964, 2145300060, 2390574316, 1461121720, 2956646967, 4031777805, 4028374788, 33600511, 2920084762, 1018524850, 629373528, 3691585981, 3515945977, 2091462646, 2486323059, 586499841, 988145025, 935516892, 3367335476, 2599673255, 2839830854, 265290510, 3972581182, 2759138881, 3795373465, 1005194799, 847297441, 406762289, 1314163512, 1332590856, 1866599683, 4127851711, 750260880, 613907577, 1450815602, 3165620655, 3734664991, 3650291728, 3012275730, 3704569646, 1427272223, 778793252, 1343938022, 2676280711, 2052605720, 1946737175, 3164576444, 3914038668, 3967478842, 3682934266, 1661551462, 3294938066, 4011595847, 840292616, 3712170807, 616741398, 312560963, 711312465, 1351876610, 322626781, 1910503582, 271666773, 2175563734, 1594956187, 70604529, 3617834859, 1007753275, 1495573769, 4069517037, 2549218298, 2663038764, 504708206, 2263041392, 3941167025, 2249088522, 1514023603, 1998579484, 1312622330, 694541497, 2582060303, 2151582166, 1382467621, 776784248, 2618340202, 3323268794, 2497899128, 2784771155, 503983604, 4076293799, 907881277, 423175695, 432175456, 1378068232, 4145222326, 3954048622, 3938656102, 3820766613, 2793130115, 2977904593, 26017576, 3274890735, 3194772133, 1700274565, 1756076034, 4006520079, 3677328699, 720338349, 1533947780, 354530856, 688349552, 3973924725, 1637815568, 332179504, 3949051286, 53804574, 2852348879, 3044236432, 1282449977, 3583942155, 3416972820, 4006381244, 1617046695, 2628476075, 3002303598, 1686838959, 431878346, 2686675385, 1700445008, 1080580658, 1009431731, 832498133, 3223435511, 2605976345, 2271191193, 2516031870, 1648197032, 4164389018, 2548247927, 300782431, 375919233, 238389289, 3353747414, 2531188641, 2019080857, 1475708069, 455242339, 2609103871, 448939670, 3451063019, 1395535956, 2413381860, 1841049896, 1491858159, 885456874, 4264095073, 4001119347, 1565136089, 3898914787, 1108368660, 540939232, 1173283510, 2745871338, 3681308437, 4207628240, 3343053890, 4016749493, 1699691293, 1103962373, 3625875870, 2256883143, 3830138730, 1031889488, 3479347698, 1535977030, 4236805024, 3251091107, 2132092099, 1774941330, 1199868427, 1452454533, 157007616, 2904115357, 342012276, 595725824, 1480756522, 206960106, 497939518, 591360097, 863170706, 2375253569, 3596610801, 1814182875, 2094937945, 3421402208, 1082520231, 3463918190, 2785509508, 435703966, 3908032597, 1641649973, 2842273706, 3305899714, 1510255612, 2148256476, 2655287854, 3276092548, 4258621189, 236887753, 3681803219, 274041037, 1734335097, 3815195456, 3317970021, 1899903192, 1026095262, 4050517792, 356393447, 2410691914, 3873677099, 3682840055],
+          [3913112168, 2491498743, 4132185628, 2489919796, 1091903735, 1979897079, 3170134830, 3567386728, 3557303409, 857797738, 1136121015, 1342202287, 507115054, 2535736646, 337727348, 3213592640, 1301675037, 2528481711, 1895095763, 1721773893, 3216771564, 62756741, 2142006736, 835421444, 2531993523, 1442658625, 3659876326, 2882144922, 676362277, 1392781812, 170690266, 3921047035, 1759253602, 3611846912, 1745797284, 664899054, 1329594018, 3901205900, 3045908486, 2062866102, 2865634940, 3543621612, 3464012697, 1080764994, 553557557, 3656615353, 3996768171, 991055499, 499776247, 1265440854, 648242737, 3940784050, 980351604, 3713745714, 1749149687, 3396870395, 4211799374, 3640570775, 1161844396, 3125318951, 1431517754, 545492359, 4268468663, 3499529547, 1437099964, 2702547544, 3433638243, 2581715763, 2787789398, 1060185593, 1593081372, 2418618748, 4260947970, 69676912, 2159744348, 86519011, 2512459080, 3838209314, 1220612927, 3339683548, 133810670, 1090789135, 1078426020, 1569222167, 845107691, 3583754449, 4072456591, 1091646820, 628848692, 1613405280, 3757631651, 526609435, 236106946, 48312990, 2942717905, 3402727701, 1797494240, 859738849, 992217954, 4005476642, 2243076622, 3870952857, 3732016268, 765654824, 3490871365, 2511836413, 1685915746, 3888969200, 1414112111, 2273134842, 3281911079, 4080962846, 172450625, 2569994100, 980381355, 4109958455, 2819808352, 2716589560, 2568741196, 3681446669, 3329971472, 1835478071, 660984891, 3704678404, 4045999559, 3422617507, 3040415634, 1762651403, 1719377915, 3470491036, 2693910283, 3642056355, 3138596744, 1364962596, 2073328063, 1983633131, 926494387, 3423689081, 2150032023, 4096667949, 1749200295, 3328846651, 309677260, 2016342300, 1779581495, 3079819751, 111262694, 1274766160, 443224088, 298511866, 1025883608, 3806446537, 1145181785, 168956806, 3641502830, 3584813610, 1689216846, 3666258015, 3200248200, 1692713982, 2646376535, 4042768518, 1618508792, 1610833997, 3523052358, 4130873264, 2001055236, 3610705100, 2202168115, 4028541809, 2961195399, 1006657119, 2006996926, 3186142756, 1430667929, 3210227297, 1314452623, 4074634658, 4101304120, 2273951170, 1399257539, 3367210612, 3027628629, 1190975929, 2062231137, 2333990788, 2221543033, 2438960610, 1181637006, 548689776, 2362791313, 3372408396, 3104550113, 3145860560, 296247880, 1970579870, 3078560182, 3769228297, 1714227617, 3291629107, 3898220290, 166772364, 1251581989, 493813264, 448347421, 195405023, 2709975567, 677966185, 3703036547, 1463355134, 2715995803, 1338867538, 1343315457, 2802222074, 2684532164, 233230375, 2599980071, 2000651841, 3277868038, 1638401717, 4028070440, 3237316320, 6314154, 819756386, 300326615, 590932579, 1405279636, 3267499572, 3150704214, 2428286686, 3959192993, 3461946742, 1862657033, 1266418056, 963775037, 2089974820, 2263052895, 1917689273, 448879540, 3550394620, 3981727096, 150775221, 3627908307, 1303187396, 508620638, 2975983352, 2726630617, 1817252668, 1876281319, 1457606340, 908771278, 3720792119, 3617206836, 2455994898, 1729034894, 1080033504],
+          [976866871, 3556439503, 2881648439, 1522871579, 1555064734, 1336096578, 3548522304, 2579274686, 3574697629, 3205460757, 3593280638, 3338716283, 3079412587, 564236357, 2993598910, 1781952180, 1464380207, 3163844217, 3332601554, 1699332808, 1393555694, 1183702653, 3581086237, 1288719814, 691649499, 2847557200, 2895455976, 3193889540, 2717570544, 1781354906, 1676643554, 2592534050, 3230253752, 1126444790, 2770207658, 2633158820, 2210423226, 2615765581, 2414155088, 3127139286, 673620729, 2805611233, 1269405062, 4015350505, 3341807571, 4149409754, 1057255273, 2012875353, 2162469141, 2276492801, 2601117357, 993977747, 3918593370, 2654263191, 753973209, 36408145, 2530585658, 25011837, 3520020182, 2088578344, 530523599, 2918365339, 1524020338, 1518925132, 3760827505, 3759777254, 1202760957, 3985898139, 3906192525, 674977740, 4174734889, 2031300136, 2019492241, 3983892565, 4153806404, 3822280332, 352677332, 2297720250, 60907813, 90501309, 3286998549, 1016092578, 2535922412, 2839152426, 457141659, 509813237, 4120667899, 652014361, 1966332200, 2975202805, 55981186, 2327461051, 676427537, 3255491064, 2882294119, 3433927263, 1307055953, 942726286, 933058658, 2468411793, 3933900994, 4215176142, 1361170020, 2001714738, 2830558078, 3274259782, 1222529897, 1679025792, 2729314320, 3714953764, 1770335741, 151462246, 3013232138, 1682292957, 1483529935, 471910574, 1539241949, 458788160, 3436315007, 1807016891, 3718408830, 978976581, 1043663428, 3165965781, 1927990952, 4200891579, 2372276910, 3208408903, 3533431907, 1412390302, 2931980059, 4132332400, 1947078029, 3881505623, 4168226417, 2941484381, 1077988104, 1320477388, 886195818, 18198404, 3786409e3, 2509781533, 112762804, 3463356488, 1866414978, 891333506, 18488651, 661792760, 1628790961, 3885187036, 3141171499, 876946877, 2693282273, 1372485963, 791857591, 2686433993, 3759982718, 3167212022, 3472953795, 2716379847, 445679433, 3561995674, 3504004811, 3574258232, 54117162, 3331405415, 2381918588, 3769707343, 4154350007, 1140177722, 4074052095, 668550556, 3214352940, 367459370, 261225585, 2610173221, 4209349473, 3468074219, 3265815641, 314222801, 3066103646, 3808782860, 282218597, 3406013506, 3773591054, 379116347, 1285071038, 846784868, 2669647154, 3771962079, 3550491691, 2305946142, 453669953, 1268987020, 3317592352, 3279303384, 3744833421, 2610507566, 3859509063, 266596637, 3847019092, 517658769, 3462560207, 3443424879, 370717030, 4247526661, 2224018117, 4143653529, 4112773975, 2788324899, 2477274417, 1456262402, 2901442914, 1517677493, 1846949527, 2295493580, 3734397586, 2176403920, 1280348187, 1908823572, 3871786941, 846861322, 1172426758, 3287448474, 3383383037, 1655181056, 3139813346, 901632758, 1897031941, 2986607138, 3066810236, 3447102507, 1393639104, 373351379, 950779232, 625454576, 3124240540, 4148612726, 2007998917, 544563296, 2244738638, 2330496472, 2058025392, 1291430526, 424198748, 50039436, 29584100, 3605783033, 2429876329, 2791104160, 1057563949, 3255363231, 3075367218, 3463963227, 1469046755, 985887462]
+        ];
+      var o = {
+        pbox: [],
+        sbox: []
+      };
+
+      function c(t, e) {
+        let r = e >> 24 & 255,
+          i = e >> 16 & 255,
+          n = e >> 8 & 255,
+          a = 255 & e,
+          s = t.sbox[0][r] + t.sbox[1][i];
+        return s ^= t.sbox[2][n], s += t.sbox[3][a], s
+      }
+
+      function l(t, e, r) {
+        let i, a = e,
+          s = r;
+        for (let e = 0; e < n; ++e) a ^= t.pbox[e], s = c(t, a) ^ s, i = a, a = s, s = i;
+        return i = a, a = s, s = i, s ^= t.pbox[n], a ^= t.pbox[n + 1], {
+          left: a,
+          right: s
+        }
+      }
+
+      function h(t, e, r) {
+        let i, a = e,
+          s = r;
+        for (let e = n + 1; e > 1; --e) a ^= t.pbox[e], s = c(t, a) ^ s, i = a, a = s, s = i;
+        return i = a, a = s, s = i, s ^= t.pbox[1], a ^= t.pbox[0], {
+          left: a,
+          right: s
+        }
+      }
+
+      function d(t, e, r) {
+        for (let e = 0; e < 4; e++) {
+          t.sbox[e] = [];
+          for (let r = 0; r < 256; r++) t.sbox[e][r] = s[e][r]
+        }
+        let i = 0;
+        for (let s = 0; s < n + 2; s++) t.pbox[s] = a[s] ^ e[i], i++, i >= r && (i = 0);
+        let o = 0,
+          c = 0,
+          h = 0;
+        for (let e = 0; e < n + 2; e += 2) h = l(t, o, c), o = h.left, c = h.right, t.pbox[e] = o, t.pbox[e + 1] = c;
+        for (let e = 0; e < 4; e++)
+          for (let r = 0; r < 256; r += 2) h = l(t, o, c), o = h.left, c = h.right, t.sbox[e][r] = o, t.sbox[e][r + 1] = c;
+        return !0
+      }
+      var u = i.Blowfish = r.extend({
+        _doReset: function() {
+          if (this._keyPriorReset !== this._key) {
+            var t = this._keyPriorReset = this._key,
+              e = t.words,
+              r = t.sigBytes / 4;
+            d(o, e, r)
+          }
+        },
+        encryptBlock: function(t, e) {
+          var r = l(o, t[e], t[e + 1]);
+          t[e] = r.left, t[e + 1] = r.right
+        },
+        decryptBlock: function(t, e) {
+          var r = h(o, t[e], t[e + 1]);
+          t[e] = r.left, t[e + 1] = r.right
+        },
+        blockSize: 2,
+        keySize: 4,
+        ivSize: 2
+      });
+      e.Blowfish = r._createHelper(u)
+    }(), t.Blowfish
+  }(f(), S(), C(), it(), st())), Wt.exports
+}
+h.exports = function(t) {
+  return t
+}(f(), g(), b(), k(), S(), z(), C(), N(), P(), H || (H = 1, U.exports = function(t) {
+  return r = (e = t).lib.WordArray, i = e.algo, n = i.SHA256, a = i.SHA224 = n.extend({
+    _doReset: function() {
+      this._hash = new r.init([3238371032, 914150663, 812702999, 4144912697, 4290775857, 1750603025, 1694076839, 3204075428])
+    },
+    _doFinalize: function() {
+      var t = n._doFinalize.call(this);
+      return t.sigBytes -= 4, t
+    }
+  }), e.SHA224 = n._createHelper(a), e.HmacSHA224 = n._createHmacHelper(a), t.SHA224;
+  var e, r, i, n, a
+}(f(), P())), $(), Z || (Z = 1, j.exports = function(t) {
+  return r = (e = t).x64, i = r.Word, n = r.WordArray, a = e.algo, s = a.SHA512, o = a.SHA384 = s.extend({
+    _doReset: function() {
+      this._hash = new n.init([new i.init(3418070365, 3238371032), new i.init(1654270250, 914150663), new i.init(2438529370, 812702999), new i.init(355462360, 4144912697), new i.init(1731405415, 4290775857), new i.init(2394180231, 1750603025), new i.init(3675008525, 1694076839), new i.init(1203062813, 3204075428)])
+    },
+    _doFinalize: function() {
+      var t = s._doFinalize.call(this);
+      return t.sigBytes -= 16, t
+    }
+  }), e.SHA384 = s._createHelper(o), e.HmacSHA384 = s._createHmacHelper(o), t.SHA384;
+  var e, r, i, n, a, s, o
+}(f(), g(), $())), G(), X || (X = 1, K.exports = function(t) {
+  return function() {
+    var e = t,
+      r = e.lib,
+      i = r.WordArray,
+      n = r.Hasher,
+      a = e.algo,
+      s = i.create([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 7, 4, 13, 1, 10, 6, 15, 3, 12, 0, 9, 5, 2, 14, 11, 8, 3, 10, 14, 4, 9, 15, 8, 1, 2, 7, 0, 6, 13, 11, 5, 12, 1, 9, 11, 10, 0, 8, 12, 4, 13, 3, 7, 15, 14, 5, 6, 2, 4, 0, 5, 9, 7, 12, 2, 10, 14, 1, 3, 8, 11, 6, 15, 13]),
+      o = i.create([5, 14, 7, 0, 9, 2, 11, 4, 13, 6, 15, 8, 1, 10, 3, 12, 6, 11, 3, 7, 0, 13, 5, 10, 14, 15, 8, 12, 4, 9, 1, 2, 15, 5, 1, 3, 7, 14, 6, 9, 11, 8, 12, 2, 10, 0, 4, 13, 8, 6, 4, 1, 3, 11, 15, 0, 5, 12, 2, 13, 9, 7, 10, 14, 12, 15, 10, 4, 1, 5, 8, 7, 6, 2, 13, 14, 0, 3, 9, 11]),
+      c = i.create([11, 14, 15, 12, 5, 8, 7, 9, 11, 13, 14, 15, 6, 7, 9, 8, 7, 6, 8, 13, 11, 9, 7, 15, 7, 12, 15, 9, 11, 7, 13, 12, 11, 13, 6, 7, 14, 9, 13, 15, 14, 8, 13, 6, 5, 12, 7, 5, 11, 12, 14, 15, 14, 15, 9, 8, 9, 14, 5, 6, 8, 6, 5, 12, 9, 15, 5, 11, 6, 8, 13, 12, 5, 12, 13, 14, 11, 8, 5, 6]),
+      l = i.create([8, 9, 9, 11, 13, 15, 15, 5, 7, 7, 8, 11, 14, 14, 12, 6, 9, 13, 15, 7, 12, 8, 9, 11, 7, 7, 12, 7, 6, 15, 13, 11, 9, 7, 15, 11, 8, 6, 6, 14, 12, 13, 5, 14, 13, 13, 7, 5, 15, 5, 8, 11, 14, 14, 6, 14, 6, 9, 12, 9, 12, 5, 15, 8, 8, 5, 12, 9, 12, 5, 14, 6, 8, 13, 6, 5, 15, 13, 11, 11]),
+      h = i.create([0, 1518500249, 1859775393, 2400959708, 2840853838]),
+      d = i.create([1352829926, 1548603684, 1836072691, 2053994217, 0]),
+      u = a.RIPEMD160 = n.extend({
+        _doReset: function() {
+          this._hash = i.create([1732584193, 4023233417, 2562383102, 271733878, 3285377520])
+        },
+        _doProcessBlock: function(t, e) {
+          for (var r = 0; r < 16; r++) {
+            var i = e + r,
+              n = t[i];
+            t[i] = 16711935 & (n << 8 | n >>> 24) | 4278255360 & (n << 24 | n >>> 8)
+          }
+          var a, u, b, v, y, k, x, A, S, E, B, z = this._hash.words,
+            R = h.words,
+            D = d.words,
+            C = s.words,
+            O = o.words,
+            M = c.words,
+            N = l.words;
+          for (k = a = z[0], x = u = z[1], A = b = z[2], S = v = z[3], E = y = z[4], r = 0; r < 80; r += 1) B = a + t[e + C[r]] | 0, B += r < 16 ? f(u, b, v) + R[0] : r < 32 ? _(u, b, v) + R[1] : r < 48 ? p(u, b, v) + R[2] : r < 64 ? g(u, b, v) + R[3] : w(u, b, v) + R[4], B = (B = m(B |= 0, M[r])) + y | 0, a = y, y = v, v = m(b, 10), b = u, u = B, B = k + t[e + O[r]] | 0, B += r < 16 ? w(x, A, S) + D[0] : r < 32 ? g(x, A, S) + D[1] : r < 48 ? p(x, A, S) + D[2] : r < 64 ? _(x, A, S) + D[3] : f(x, A, S) + D[4], B = (B = m(B |= 0, N[r])) + E | 0, k = E, E = S, S = m(A, 10), A = x, x = B;
+          B = z[1] + b + S | 0, z[1] = z[2] + v + E | 0, z[2] = z[3] + y + k | 0, z[3] = z[4] + a + x | 0, z[4] = z[0] + u + A | 0, z[0] = B
+        },
+        _doFinalize: function() {
+          var t = this._data,
+            e = t.words,
+            r = 8 * this._nDataBytes,
+            i = 8 * t.sigBytes;
+          e[i >>> 5] |= 128 << 24 - i % 32, e[14 + (i + 64 >>> 9 << 4)] = 16711935 & (r << 8 | r >>> 24) | 4278255360 & (r << 24 | r >>> 8), t.sigBytes = 4 * (e.length + 1), this._process();
+          for (var n = this._hash, a = n.words, s = 0; s < 5; s++) {
+            var o = a[s];
+            a[s] = 16711935 & (o << 8 | o >>> 24) | 4278255360 & (o << 24 | o >>> 8)
+          }
+          return n
+        },
+        clone: function() {
+          var t = n.clone.call(this);
+          return t._hash = this._hash.clone(), t
+        }
+      });
+
+    function f(t, e, r) {
+      return t ^ e ^ r
+    }
+
+    function _(t, e, r) {
+      return t & e | ~t & r
+    }
+
+    function p(t, e, r) {
+      return (t | ~e) ^ r
+    }
+
+    function g(t, e, r) {
+      return t & r | e & ~r
+    }
+
+    function w(t, e, r) {
+      return t ^ (e | ~r)
+    }
+
+    function m(t, e) {
+      return t << e | t >>> 32 - e
+    }
+    e.RIPEMD160 = n._createHelper(u), e.HmacRIPEMD160 = n._createHmacHelper(u)
+  }(), t.RIPEMD160
+}(f())), J(), Q || (Q = 1, tt.exports = function(t) {
+  return i = (r = (e = t).lib).Base, n = r.WordArray, s = (a = e.algo).SHA256, o = a.HMAC, c = a.PBKDF2 = i.extend({
+    cfg: i.extend({
+      keySize: 4,
+      hasher: s,
+      iterations: 25e4
+    }),
+    init: function(t) {
+      this.cfg = this.cfg.extend(t)
+    },
+    compute: function(t, e) {
+      for (var r = this.cfg, i = o.create(r.hasher, t), a = n.create(), s = n.create([1]), c = a.words, l = s.words, h = r.keySize, d = r.iterations; c.length < h;) {
+        var u = i.update(e).finalize(s);
+        i.reset();
+        for (var f = u.words, _ = f.length, p = u, g = 1; g < d; g++) {
+          p = i.finalize(p), i.reset();
+          for (var w = p.words, m = 0; m < _; m++) f[m] ^= w[m]
+        }
+        a.concat(u), l[0]++
+      }
+      return a.sigBytes = 4 * h, a
+    }
+  }), e.PBKDF2 = function(t, e, r) {
+    return c.create(r).compute(t, e)
+  }, t.PBKDF2;
+  var e, r, i, n, a, s, o, c
+}(f(), P(), J())), it(), st(), lt(), ut(), pt(), mt(), bt || (bt = 1, vt.exports = function(t) {
+  return t.mode.ECB = ((e = t.lib.BlockCipherMode.extend()).Encryptor = e.extend({
+    processBlock: function(t, e) {
+      this._cipher.encryptBlock(t, e)
+    }
+  }), e.Decryptor = e.extend({
+    processBlock: function(t, e) {
+      this._cipher.decryptBlock(t, e)
+    }
+  }), e), t.mode.ECB;
+  var e
+}(f(), st())), yt || (yt = 1, kt.exports = function(t) {
+  return t.pad.AnsiX923 = {
+    pad: function(t, e) {
+      var r = t.sigBytes,
+        i = 4 * e,
+        n = i - r % i,
+        a = r + n - 1;
+      t.clamp(), t.words[a >>> 2] |= n << 24 - a % 4 * 8, t.sigBytes += n
+    },
+    unpad: function(t) {
+      var e = 255 & t.words[t.sigBytes - 1 >>> 2];
+      t.sigBytes -= e
+    }
+  }, t.pad.Ansix923
+}(f(), st())), xt || (xt = 1, At.exports = function(t) {
+  return t.pad.Iso10126 = {
+    pad: function(e, r) {
+      var i = 4 * r,
+        n = i - e.sigBytes % i;
+      e.concat(t.lib.WordArray.random(n - 1)).concat(t.lib.WordArray.create([n << 24], 1))
+    },
+    unpad: function(t) {
+      var e = 255 & t.words[t.sigBytes - 1 >>> 2];
+      t.sigBytes -= e
+    }
+  }, t.pad.Iso10126
+}(f(), st())), St || (St = 1, Et.exports = function(t) {
+  return t.pad.Iso97971 = {
+    pad: function(e, r) {
+      e.concat(t.lib.WordArray.create([2147483648], 1)), t.pad.ZeroPadding.pad(e, r)
+    },
+    unpad: function(e) {
+      t.pad.ZeroPadding.unpad(e), e.sigBytes--
+    }
+  }, t.pad.Iso97971
+}(f(), st())), Bt || (Bt = 1, zt.exports = function(t) {
+  return t.pad.ZeroPadding = {
+    pad: function(t, e) {
+      var r = 4 * e;
+      t.clamp(), t.sigBytes += r - (t.sigBytes % r || r)
+    },
+    unpad: function(t) {
+      var e = t.words,
+        r = t.sigBytes - 1;
+      for (r = t.sigBytes - 1; r >= 0; r--)
+        if (e[r >>> 2] >>> 24 - r % 4 * 8 & 255) {
+          t.sigBytes = r + 1;
+          break
+        }
+    }
+  }, t.pad.ZeroPadding
+}(f(), st())), Rt || (Rt = 1, Dt.exports = function(t) {
+  return t.pad.NoPadding = {
+    pad: function() {},
+    unpad: function() {}
+  }, t.pad.NoPadding
+}(f(), st())), Ct || (Ct = 1, Ot.exports = function(t) {
+  return r = (e = t).lib.CipherParams, i = e.enc.Hex, e.format.Hex = {
+    stringify: function(t) {
+      return t.ciphertext.toString(i)
+    },
+    parse: function(t) {
+      var e = i.parse(t);
+      return r.create({
+        ciphertext: e
+      })
+    }
+  }, t.format.Hex;
+  var e, r, i
+}(f(), st())), Mt || (Mt = 1, Nt.exports = function(t) {
+  return function() {
+    var e = t,
+      r = e.lib.BlockCipher,
+      i = e.algo,
+      n = [],
+      a = [],
+      s = [],
+      o = [],
+      c = [],
+      l = [],
+      h = [],
+      d = [],
+      u = [],
+      f = [];
+    ! function() {
+      for (var t = [], e = 0; e < 256; e++) t[e] = e < 128 ? e << 1 : e << 1 ^ 283;
+      var r = 0,
+        i = 0;
+      for (e = 0; e < 256; e++) {
+        var _ = i ^ i << 1 ^ i << 2 ^ i << 3 ^ i << 4;
+        _ = _ >>> 8 ^ 255 & _ ^ 99, n[r] = _, a[_] = r;
+        var p = t[r],
+          g = t[p],
+          w = t[g],
+          m = 257 * t[_] ^ 16843008 * _;
+        s[r] = m << 24 | m >>> 8, o[r] = m << 16 | m >>> 16, c[r] = m << 8 | m >>> 24, l[r] = m, m = 16843009 * w ^ 65537 * g ^ 257 * p ^ 16843008 * r, h[_] = m << 24 | m >>> 8, d[_] = m << 16 | m >>> 16, u[_] = m << 8 | m >>> 24, f[_] = m, r ? (r = p ^ t[t[t[w ^ p]]], i ^= t[t[i]]) : r = i = 1
+      }
+    }();
+    var _ = [0, 1, 2, 4, 8, 16, 32, 64, 128, 27, 54],
+      p = i.AES = r.extend({
+        _doReset: function() {
+          if (!this._nRounds || this._keyPriorReset !== this._key) {
+            for (var t = this._keyPriorReset = this._key, e = t.words, r = t.sigBytes / 4, i = 4 * ((this._nRounds = r + 6) + 1), a = this._keySchedule = [], s = 0; s < i; s++) s < r ? a[s] = e[s] : (l = a[s - 1], s % r ? r > 6 && s % r == 4 && (l = n[l >>> 24] << 24 | n[l >>> 16 & 255] << 16 | n[l >>> 8 & 255] << 8 | n[255 & l]) : (l = n[(l = l << 8 | l >>> 24) >>> 24] << 24 | n[l >>> 16 & 255] << 16 | n[l >>> 8 & 255] << 8 | n[255 & l], l ^= _[s / r | 0] << 24), a[s] = a[s - r] ^ l);
+            for (var o = this._invKeySchedule = [], c = 0; c < i; c++) {
+              if (s = i - c, c % 4) var l = a[s];
+              else l = a[s - 4];
+              o[c] = c < 4 || s <= 4 ? l : h[n[l >>> 24]] ^ d[n[l >>> 16 & 255]] ^ u[n[l >>> 8 & 255]] ^ f[n[255 & l]]
+            }
+          }
+        },
+        encryptBlock: function(t, e) {
+          this._doCryptBlock(t, e, this._keySchedule, s, o, c, l, n)
+        },
+        decryptBlock: function(t, e) {
+          var r = t[e + 1];
+          t[e + 1] = t[e + 3], t[e + 3] = r, this._doCryptBlock(t, e, this._invKeySchedule, h, d, u, f, a), r = t[e + 1], t[e + 1] = t[e + 3], t[e + 3] = r
+        },
+        _doCryptBlock: function(t, e, r, i, n, a, s, o) {
+          for (var c = this._nRounds, l = t[e] ^ r[0], h = t[e + 1] ^ r[1], d = t[e + 2] ^ r[2], u = t[e + 3] ^ r[3], f = 4, _ = 1; _ < c; _++) {
+            var p = i[l >>> 24] ^ n[h >>> 16 & 255] ^ a[d >>> 8 & 255] ^ s[255 & u] ^ r[f++],
+              g = i[h >>> 24] ^ n[d >>> 16 & 255] ^ a[u >>> 8 & 255] ^ s[255 & l] ^ r[f++],
+              w = i[d >>> 24] ^ n[u >>> 16 & 255] ^ a[l >>> 8 & 255] ^ s[255 & h] ^ r[f++],
+              m = i[u >>> 24] ^ n[l >>> 16 & 255] ^ a[h >>> 8 & 255] ^ s[255 & d] ^ r[f++];
+            l = p, h = g, d = w, u = m
+          }
+          p = (o[l >>> 24] << 24 | o[h >>> 16 & 255] << 16 | o[d >>> 8 & 255] << 8 | o[255 & u]) ^ r[f++], g = (o[h >>> 24] << 24 | o[d >>> 16 & 255] << 16 | o[u >>> 8 & 255] << 8 | o[255 & l]) ^ r[f++], w = (o[d >>> 24] << 24 | o[u >>> 16 & 255] << 16 | o[l >>> 8 & 255] << 8 | o[255 & h]) ^ r[f++], m = (o[u >>> 24] << 24 | o[l >>> 16 & 255] << 16 | o[h >>> 8 & 255] << 8 | o[255 & d]) ^ r[f++], t[e] = p, t[e + 1] = g, t[e + 2] = w, t[e + 3] = m
+        },
+        keySize: 8
+      });
+    e.AES = r._createHelper(p)
+  }(), t.AES
+}(f(), S(), C(), it(), st())), Pt(), Ht || (Ht = 1, Ut.exports = function(t) {
+  return function() {
+    var e = t,
+      r = e.lib.StreamCipher,
+      i = e.algo,
+      n = i.RC4 = r.extend({
+        _doReset: function() {
+          for (var t = this._key, e = t.words, r = t.sigBytes, i = this._S = [], n = 0; n < 256; n++) i[n] = n;
+          n = 0;
+          for (var a = 0; n < 256; n++) {
+            var s = n % r,
+              o = e[s >>> 2] >>> 24 - s % 4 * 8 & 255;
+            a = (a + i[n] + o) % 256;
+            var c = i[n];
+            i[n] = i[a], i[a] = c
+          }
+          this._i = this._j = 0
+        },
+        _doProcessBlock: function(t, e) {
+          t[e] ^= a.call(this)
+        },
+        keySize: 8,
+        ivSize: 0
+      });
+
+    function a() {
+      for (var t = this._S, e = this._i, r = this._j, i = 0, n = 0; n < 4; n++) {
+        r = (r + t[e = (e + 1) % 256]) % 256;
+        var a = t[e];
+        t[e] = t[r], t[r] = a, i |= t[(t[e] + t[r]) % 256] << 24 - 8 * n
+      }
+      return this._i = e, this._j = r, i
+    }
+    e.RC4 = r._createHelper(n);
+    var s = i.RC4Drop = n.extend({
+      cfg: n.cfg.extend({
+        drop: 192
+      }),
+      _doReset: function() {
+        n._doReset.call(this);
+        for (var t = this.cfg.drop; t > 0; t--) a.call(this)
+      }
+    });
+    e.RC4Drop = r._createHelper(s)
+  }(), t.RC4
+}(f(), S(), C(), it(), st())), Ft || (Ft = 1, It.exports = function(t) {
+  return function() {
+    var e = t,
+      r = e.lib.StreamCipher,
+      i = e.algo,
+      n = [],
+      a = [],
+      s = [],
+      o = i.Rabbit = r.extend({
+        _doReset: function() {
+          for (var t = this._key.words, e = this.cfg.iv, r = 0; r < 4; r++) t[r] = 16711935 & (t[r] << 8 | t[r] >>> 24) | 4278255360 & (t[r] << 24 | t[r] >>> 8);
+          var i = this._X = [t[0], t[3] << 16 | t[2] >>> 16, t[1], t[0] << 16 | t[3] >>> 16, t[2], t[1] << 16 | t[0] >>> 16, t[3], t[2] << 16 | t[1] >>> 16],
+            n = this._C = [t[2] << 16 | t[2] >>> 16, 4294901760 & t[0] | 65535 & t[1], t[3] << 16 | t[3] >>> 16, 4294901760 & t[1] | 65535 & t[2], t[0] << 16 | t[0] >>> 16, 4294901760 & t[2] | 65535 & t[3], t[1] << 16 | t[1] >>> 16, 4294901760 & t[3] | 65535 & t[0]];
+          for (this._b = 0, r = 0; r < 4; r++) c.call(this);
+          for (r = 0; r < 8; r++) n[r] ^= i[r + 4 & 7];
+          if (e) {
+            var a = e.words,
+              s = a[0],
+              o = a[1],
+              l = 16711935 & (s << 8 | s >>> 24) | 4278255360 & (s << 24 | s >>> 8),
+              h = 16711935 & (o << 8 | o >>> 24) | 4278255360 & (o << 24 | o >>> 8),
+              d = l >>> 16 | 4294901760 & h,
+              u = h << 16 | 65535 & l;
+            for (n[0] ^= l, n[1] ^= d, n[2] ^= h, n[3] ^= u, n[4] ^= l, n[5] ^= d, n[6] ^= h, n[7] ^= u, r = 0; r < 4; r++) c.call(this)
+          }
+        },
+        _doProcessBlock: function(t, e) {
+          var r = this._X;
+          c.call(this), n[0] = r[0] ^ r[5] >>> 16 ^ r[3] << 16, n[1] = r[2] ^ r[7] >>> 16 ^ r[5] << 16, n[2] = r[4] ^ r[1] >>> 16 ^ r[7] << 16, n[3] = r[6] ^ r[3] >>> 16 ^ r[1] << 16;
+          for (var i = 0; i < 4; i++) n[i] = 16711935 & (n[i] << 8 | n[i] >>> 24) | 4278255360 & (n[i] << 24 | n[i] >>> 8), t[e + i] ^= n[i]
+        },
+        blockSize: 4,
+        ivSize: 2
+      });
+
+    function c() {
+      for (var t = this._X, e = this._C, r = 0; r < 8; r++) a[r] = e[r];
+      for (e[0] = e[0] + 1295307597 + this._b | 0, e[1] = e[1] + 3545052371 + (e[0] >>> 0 < a[0] >>> 0 ? 1 : 0) | 0, e[2] = e[2] + 886263092 + (e[1] >>> 0 < a[1] >>> 0 ? 1 : 0) | 0, e[3] = e[3] + 1295307597 + (e[2] >>> 0 < a[2] >>> 0 ? 1 : 0) | 0, e[4] = e[4] + 3545052371 + (e[3] >>> 0 < a[3] >>> 0 ? 1 : 0) | 0, e[5] = e[5] + 886263092 + (e[4] >>> 0 < a[4] >>> 0 ? 1 : 0) | 0, e[6] = e[6] + 1295307597 + (e[5] >>> 0 < a[5] >>> 0 ? 1 : 0) | 0, e[7] = e[7] + 3545052371 + (e[6] >>> 0 < a[6] >>> 0 ? 1 : 0) | 0, this._b = e[7] >>> 0 < a[7] >>> 0 ? 1 : 0, r = 0; r < 8; r++) {
+        var i = t[r] + e[r],
+          n = 65535 & i,
+          o = i >>> 16,
+          c = ((n * n >>> 17) + n * o >>> 15) + o * o,
+          l = ((4294901760 & i) * i | 0) + ((65535 & i) * i | 0);
+        s[r] = c ^ l
+      }
+      t[0] = s[0] + (s[7] << 16 | s[7] >>> 16) + (s[6] << 16 | s[6] >>> 16) | 0, t[1] = s[1] + (s[0] << 8 | s[0] >>> 24) + s[7] | 0, t[2] = s[2] + (s[1] << 16 | s[1] >>> 16) + (s[0] << 16 | s[0] >>> 16) | 0, t[3] = s[3] + (s[2] << 8 | s[2] >>> 24) + s[1] | 0, t[4] = s[4] + (s[3] << 16 | s[3] >>> 16) + (s[2] << 16 | s[2] >>> 16) | 0, t[5] = s[5] + (s[4] << 8 | s[4] >>> 24) + s[3] | 0, t[6] = s[6] + (s[5] << 16 | s[5] >>> 16) + (s[4] << 16 | s[4] >>> 16) | 0, t[7] = s[7] + (s[6] << 8 | s[6] >>> 24) + s[5] | 0
+    }
+    e.Rabbit = r._createHelper(o)
+  }(), t.Rabbit
+}(f(), S(), C(), it(), st())), $t || ($t = 1, Zt.exports = function(t) {
+  return function() {
+    var e = t,
+      r = e.lib.StreamCipher,
+      i = e.algo,
+      n = [],
+      a = [],
+      s = [],
+      o = i.RabbitLegacy = r.extend({
+        _doReset: function() {
+          var t = this._key.words,
+            e = this.cfg.iv,
+            r = this._X = [t[0], t[3] << 16 | t[2] >>> 16, t[1], t[0] << 16 | t[3] >>> 16, t[2], t[1] << 16 | t[0] >>> 16, t[3], t[2] << 16 | t[1] >>> 16],
+            i = this._C = [t[2] << 16 | t[2] >>> 16, 4294901760 & t[0] | 65535 & t[1], t[3] << 16 | t[3] >>> 16, 4294901760 & t[1] | 65535 & t[2], t[0] << 16 | t[0] >>> 16, 4294901760 & t[2] | 65535 & t[3], t[1] << 16 | t[1] >>> 16, 4294901760 & t[3] | 65535 & t[0]];
+          this._b = 0;
+          for (var n = 0; n < 4; n++) c.call(this);
+          for (n = 0; n < 8; n++) i[n] ^= r[n + 4 & 7];
+          if (e) {
+            var a = e.words,
+              s = a[0],
+              o = a[1],
+              l = 16711935 & (s << 8 | s >>> 24) | 4278255360 & (s << 24 | s >>> 8),
+              h = 16711935 & (o << 8 | o >>> 24) | 4278255360 & (o << 24 | o >>> 8),
+              d = l >>> 16 | 4294901760 & h,
+              u = h << 16 | 65535 & l;
+            for (i[0] ^= l, i[1] ^= d, i[2] ^= h, i[3] ^= u, i[4] ^= l, i[5] ^= d, i[6] ^= h, i[7] ^= u, n = 0; n < 4; n++) c.call(this)
+          }
+        },
+        _doProcessBlock: function(t, e) {
+          var r = this._X;
+          c.call(this), n[0] = r[0] ^ r[5] >>> 16 ^ r[3] << 16, n[1] = r[2] ^ r[7] >>> 16 ^ r[5] << 16, n[2] = r[4] ^ r[1] >>> 16 ^ r[7] << 16, n[3] = r[6] ^ r[3] >>> 16 ^ r[1] << 16;
+          for (var i = 0; i < 4; i++) n[i] = 16711935 & (n[i] << 8 | n[i] >>> 24) | 4278255360 & (n[i] << 24 | n[i] >>> 8), t[e + i] ^= n[i]
+        },
+        blockSize: 4,
+        ivSize: 2
+      });
+
+    function c() {
+      for (var t = this._X, e = this._C, r = 0; r < 8; r++) a[r] = e[r];
+      for (e[0] = e[0] + 1295307597 + this._b | 0, e[1] = e[1] + 3545052371 + (e[0] >>> 0 < a[0] >>> 0 ? 1 : 0) | 0, e[2] = e[2] + 886263092 + (e[1] >>> 0 < a[1] >>> 0 ? 1 : 0) | 0, e[3] = e[3] + 1295307597 + (e[2] >>> 0 < a[2] >>> 0 ? 1 : 0) | 0, e[4] = e[4] + 3545052371 + (e[3] >>> 0 < a[3] >>> 0 ? 1 : 0) | 0, e[5] = e[5] + 886263092 + (e[4] >>> 0 < a[4] >>> 0 ? 1 : 0) | 0, e[6] = e[6] + 1295307597 + (e[5] >>> 0 < a[5] >>> 0 ? 1 : 0) | 0, e[7] = e[7] + 3545052371 + (e[6] >>> 0 < a[6] >>> 0 ? 1 : 0) | 0, this._b = e[7] >>> 0 < a[7] >>> 0 ? 1 : 0, r = 0; r < 8; r++) {
+        var i = t[r] + e[r],
+          n = 65535 & i,
+          o = i >>> 16,
+          c = ((n * n >>> 17) + n * o >>> 15) + o * o,
+          l = ((4294901760 & i) * i | 0) + ((65535 & i) * i | 0);
+        s[r] = c ^ l
+      }
+      t[0] = s[0] + (s[7] << 16 | s[7] >>> 16) + (s[6] << 16 | s[6] >>> 16) | 0, t[1] = s[1] + (s[0] << 8 | s[0] >>> 24) + s[7] | 0, t[2] = s[2] + (s[1] << 16 | s[1] >>> 16) + (s[0] << 16 | s[0] >>> 16) | 0, t[3] = s[3] + (s[2] << 8 | s[2] >>> 24) + s[1] | 0, t[4] = s[4] + (s[3] << 16 | s[3] >>> 16) + (s[2] << 16 | s[2] >>> 16) | 0, t[5] = s[5] + (s[4] << 8 | s[4] >>> 24) + s[3] | 0, t[6] = s[6] + (s[5] << 16 | s[5] >>> 16) + (s[4] << 16 | s[4] >>> 16) | 0, t[7] = s[7] + (s[6] << 8 | s[6] >>> 24) + s[5] | 0
+    }
+    e.RabbitLegacy = r._createHelper(o)
+  }(), t.RabbitLegacy
+}(f(), S(), C(), it(), st())), Yt());
+var Gt = l(h.exports);
+
+function Xt(t) {
+  let e = t.length;
+  for (; --e >= 0;) t[e] = 0
+}
+const Kt = 256,
+  Vt = 286,
+  qt = 30,
+  Jt = 15,
+  Qt = new Uint8Array([0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 2, 2, 2, 2, 3, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 5, 0]),
+  te = new Uint8Array([0, 0, 0, 0, 1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7, 8, 8, 9, 9, 10, 10, 11, 11, 12, 12, 13, 13]),
+  ee = new Uint8Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 3, 7]),
+  re = new Uint8Array([16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15]),
+  ie = new Array(576);
+Xt(ie);
+const ne = new Array(60);
+Xt(ne);
+const ae = new Array(512);
+Xt(ae);
+const se = new Array(256);
+Xt(se);
+const oe = new Array(29);
+Xt(oe);
+const ce = new Array(qt);
+
+function le(t, e, r, i, n) {
+  this.static_tree = t, this.extra_bits = e, this.extra_base = r, this.elems = i, this.max_length = n, this.has_stree = t && t.length
+}
+let he, de, ue;
+
+function fe(t, e) {
+  this.dyn_tree = t, this.max_code = 0, this.stat_desc = e
+}
+Xt(ce);
+const _e = t => t < 256 ? ae[t] : ae[256 + (t >>> 7)],
+  pe = (t, e) => {
+    t.pending_buf[t.pending++] = 255 & e, t.pending_buf[t.pending++] = e >>> 8 & 255
+  },
+  ge = (t, e, r) => {
+    t.bi_valid > 16 - r ? (t.bi_buf |= e << t.bi_valid & 65535, pe(t, t.bi_buf), t.bi_buf = e >> 16 - t.bi_valid, t.bi_valid += r - 16) : (t.bi_buf |= e << t.bi_valid & 65535, t.bi_valid += r)
+  },
+  we = (t, e, r) => {
+    ge(t, r[2 * e], r[2 * e + 1])
+  },
+  me = (t, e) => {
+    let r = 0;
+    do {
+      r |= 1 & t, t >>>= 1, r <<= 1
+    } while (--e > 0);
+    return r >>> 1
+  },
+  be = (t, e, r) => {
+    const i = new Array(16);
+    let n, a, s = 0;
+    for (n = 1; n <= Jt; n++) s = s + r[n - 1] << 1, i[n] = s;
+    for (a = 0; a <= e; a++) {
+      let e = t[2 * a + 1];
+      0 !== e && (t[2 * a] = me(i[e]++, e))
+    }
+  },
+  ve = t => {
+    let e;
+    for (e = 0; e < Vt; e++) t.dyn_ltree[2 * e] = 0;
+    for (e = 0; e < qt; e++) t.dyn_dtree[2 * e] = 0;
+    for (e = 0; e < 19; e++) t.bl_tree[2 * e] = 0;
+    t.dyn_ltree[512] = 1, t.opt_len = t.static_len = 0, t.sym_next = t.matches = 0
+  },
+  ye = t => {
+    t.bi_valid > 8 ? pe(t, t.bi_buf) : t.bi_valid > 0 && (t.pending_buf[t.pending++] = t.bi_buf), t.bi_buf = 0, t.bi_valid = 0
+  },
+  ke = (t, e, r, i) => {
+    const n = 2 * e,
+      a = 2 * r;
+    return t[n] < t[a] || t[n] === t[a] && i[e] <= i[r]
+  },
+  xe = (t, e, r) => {
+    const i = t.heap[r];
+    let n = r << 1;
+    for (; n <= t.heap_len && (n < t.heap_len && ke(e, t.heap[n + 1], t.heap[n], t.depth) && n++, !ke(e, i, t.heap[n], t.depth));) t.heap[r] = t.heap[n], r = n, n <<= 1;
+    t.heap[r] = i
+  },
+  Ae = (t, e, r) => {
+    let i, n, a, s, o = 0;
+    if (0 !== t.sym_next)
+      do {
+        i = 255 & t.pending_buf[t.sym_buf + o++], i += (255 & t.pending_buf[t.sym_buf + o++]) << 8, n = t.pending_buf[t.sym_buf + o++], 0 === i ? we(t, n, e) : (a = se[n], we(t, a + Kt + 1, e), s = Qt[a], 0 !== s && (n -= oe[a], ge(t, n, s)), i--, a = _e(i), we(t, a, r), s = te[a], 0 !== s && (i -= ce[a], ge(t, i, s)))
+      } while (o < t.sym_next);
+    we(t, 256, e)
+  },
+  Se = (t, e) => {
+    const r = e.dyn_tree,
+      i = e.stat_desc.static_tree,
+      n = e.stat_desc.has_stree,
+      a = e.stat_desc.elems;
+    let s, o, c, l = -1;
+    for (t.heap_len = 0, t.heap_max = 573, s = 0; s < a; s++) 0 !== r[2 * s] ? (t.heap[++t.heap_len] = l = s, t.depth[s] = 0) : r[2 * s + 1] = 0;
+    for (; t.heap_len < 2;) c = t.heap[++t.heap_len] = l < 2 ? ++l : 0, r[2 * c] = 1, t.depth[c] = 0, t.opt_len--, n && (t.static_len -= i[2 * c + 1]);
+    for (e.max_code = l, s = t.heap_len >> 1; s >= 1; s--) xe(t, r, s);
+    c = a;
+    do {
+      s = t.heap[1], t.heap[1] = t.heap[t.heap_len--], xe(t, r, 1), o = t.heap[1], t.heap[--t.heap_max] = s, t.heap[--t.heap_max] = o, r[2 * c] = r[2 * s] + r[2 * o], t.depth[c] = (t.depth[s] >= t.depth[o] ? t.depth[s] : t.depth[o]) + 1, r[2 * s + 1] = r[2 * o + 1] = c, t.heap[1] = c++, xe(t, r, 1)
+    } while (t.heap_len >= 2);
+    t.heap[--t.heap_max] = t.heap[1], ((t, e) => {
+      const r = e.dyn_tree,
+        i = e.max_code,
+        n = e.stat_desc.static_tree,
+        a = e.stat_desc.has_stree,
+        s = e.stat_desc.extra_bits,
+        o = e.stat_desc.extra_base,
+        c = e.stat_desc.max_length;
+      let l, h, d, u, f, _, p = 0;
+      for (u = 0; u <= Jt; u++) t.bl_count[u] = 0;
+      for (r[2 * t.heap[t.heap_max] + 1] = 0, l = t.heap_max + 1; l < 573; l++) h = t.heap[l], u = r[2 * r[2 * h + 1] + 1] + 1, u > c && (u = c, p++), r[2 * h + 1] = u, h > i || (t.bl_count[u]++, f = 0, h >= o && (f = s[h - o]), _ = r[2 * h], t.opt_len += _ * (u + f), a && (t.static_len += _ * (n[2 * h + 1] + f)));
+      if (0 !== p) {
+        do {
+          for (u = c - 1; 0 === t.bl_count[u];) u--;
+          t.bl_count[u]--, t.bl_count[u + 1] += 2, t.bl_count[c]--, p -= 2
+        } while (p > 0);
+        for (u = c; 0 !== u; u--)
+          for (h = t.bl_count[u]; 0 !== h;) d = t.heap[--l], d > i || (r[2 * d + 1] !== u && (t.opt_len += (u - r[2 * d + 1]) * r[2 * d], r[2 * d + 1] = u), h--)
+      }
+    })(t, e), be(r, l, t.bl_count)
+  },
+  Ee = (t, e, r) => {
+    let i, n, a = -1,
+      s = e[1],
+      o = 0,
+      c = 7,
+      l = 4;
+    for (0 === s && (c = 138, l = 3), e[2 * (r + 1) + 1] = 65535, i = 0; i <= r; i++) n = s, s = e[2 * (i + 1) + 1], ++o < c && n === s || (o < l ? t.bl_tree[2 * n] += o : 0 !== n ? (n !== a && t.bl_tree[2 * n]++, t.bl_tree[32]++) : o <= 10 ? t.bl_tree[34]++ : t.bl_tree[36]++, o = 0, a = n, 0 === s ? (c = 138, l = 3) : n === s ? (c = 6, l = 3) : (c = 7, l = 4))
+  },
+  Be = (t, e, r) => {
+    let i, n, a = -1,
+      s = e[1],
+      o = 0,
+      c = 7,
+      l = 4;
+    for (0 === s && (c = 138, l = 3), i = 0; i <= r; i++)
+      if (n = s, s = e[2 * (i + 1) + 1], !(++o < c && n === s)) {
+        if (o < l)
+          do {
+            we(t, n, t.bl_tree)
+          } while (0 !== --o);
+        else 0 !== n ? (n !== a && (we(t, n, t.bl_tree), o--), we(t, 16, t.bl_tree), ge(t, o - 3, 2)) : o <= 10 ? (we(t, 17, t.bl_tree), ge(t, o - 3, 3)) : (we(t, 18, t.bl_tree), ge(t, o - 11, 7));
+        o = 0, a = n, 0 === s ? (c = 138, l = 3) : n === s ? (c = 6, l = 3) : (c = 7, l = 4)
+      }
+  };
+let ze = !1;
+const Re = (t, e, r, i) => {
+  ge(t, 0 + (i ? 1 : 0), 3), ye(t), pe(t, r), pe(t, ~r), r && t.pending_buf.set(t.window.subarray(e, e + r), t.pending), t.pending += r
+};
+var De = (t, e, r, i) => {
+    let n, a, s = 0;
+    t.level > 0 ? (2 === t.strm.data_type && (t.strm.data_type = (t => {
+      let e, r = 4093624447;
+      for (e = 0; e <= 31; e++, r >>>= 1)
+        if (1 & r && 0 !== t.dyn_ltree[2 * e]) return 0;
+      if (0 !== t.dyn_ltree[18] || 0 !== t.dyn_ltree[20] || 0 !== t.dyn_ltree[26]) return 1;
+      for (e = 32; e < Kt; e++)
+        if (0 !== t.dyn_ltree[2 * e]) return 1;
+      return 0
+    })(t)), Se(t, t.l_desc), Se(t, t.d_desc), s = (t => {
+      let e;
+      for (Ee(t, t.dyn_ltree, t.l_desc.max_code), Ee(t, t.dyn_dtree, t.d_desc.max_code), Se(t, t.bl_desc), e = 18; e >= 3 && 0 === t.bl_tree[2 * re[e] + 1]; e--);
+      return t.opt_len += 3 * (e + 1) + 5 + 5 + 4, e
+    })(t), n = t.opt_len + 3 + 7 >>> 3, a = t.static_len + 3 + 7 >>> 3, a <= n && (n = a)) : n = a = r + 5, r + 4 <= n && -1 !== e ? Re(t, e, r, i) : 4 === t.strategy || a === n ? (ge(t, 2 + (i ? 1 : 0), 3), Ae(t, ie, ne)) : (ge(t, 4 + (i ? 1 : 0), 3), ((t, e, r, i) => {
+      let n;
+      for (ge(t, e - 257, 5), ge(t, r - 1, 5), ge(t, i - 4, 4), n = 0; n < i; n++) ge(t, t.bl_tree[2 * re[n] + 1], 3);
+      Be(t, t.dyn_ltree, e - 1), Be(t, t.dyn_dtree, r - 1)
+    })(t, t.l_desc.max_code + 1, t.d_desc.max_code + 1, s + 1), Ae(t, t.dyn_ltree, t.dyn_dtree)), ve(t), i && ye(t)
+  },
+  Ce = {
+    _tr_init: t => {
+      ze || ((() => {
+        let t, e, r, i, n;
+        const a = new Array(16);
+        for (r = 0, i = 0; i < 28; i++)
+          for (oe[i] = r, t = 0; t < 1 << Qt[i]; t++) se[r++] = i;
+        for (se[r - 1] = i, n = 0, i = 0; i < 16; i++)
+          for (ce[i] = n, t = 0; t < 1 << te[i]; t++) ae[n++] = i;
+        for (n >>= 7; i < qt; i++)
+          for (ce[i] = n << 7, t = 0; t < 1 << te[i] - 7; t++) ae[256 + n++] = i;
+        for (e = 0; e <= Jt; e++) a[e] = 0;
+        for (t = 0; t <= 143;) ie[2 * t + 1] = 8, t++, a[8]++;
+        for (; t <= 255;) ie[2 * t + 1] = 9, t++, a[9]++;
+        for (; t <= 279;) ie[2 * t + 1] = 7, t++, a[7]++;
+        for (; t <= 287;) ie[2 * t + 1] = 8, t++, a[8]++;
+        for (be(ie, 287, a), t = 0; t < qt; t++) ne[2 * t + 1] = 5, ne[2 * t] = me(t, 5);
+        he = new le(ie, Qt, 257, Vt, Jt), de = new le(ne, te, 0, qt, Jt), ue = new le(new Array(0), ee, 0, 19, 7)
+      })(), ze = !0), t.l_desc = new fe(t.dyn_ltree, he), t.d_desc = new fe(t.dyn_dtree, de), t.bl_desc = new fe(t.bl_tree, ue), t.bi_buf = 0, t.bi_valid = 0, ve(t)
+    },
+    _tr_stored_block: Re,
+    _tr_flush_block: De,
+    _tr_tally: (t, e, r) => (t.pending_buf[t.sym_buf + t.sym_next++] = e, t.pending_buf[t.sym_buf + t.sym_next++] = e >> 8, t.pending_buf[t.sym_buf + t.sym_next++] = r, 0 === e ? t.dyn_ltree[2 * r]++ : (t.matches++, e--, t.dyn_ltree[2 * (se[r] + Kt + 1)]++, t.dyn_dtree[2 * _e(e)]++), t.sym_next === t.sym_end),
+    _tr_align: t => {
+      ge(t, 2, 3), we(t, 256, ie), (t => {
+        16 === t.bi_valid ? (pe(t, t.bi_buf), t.bi_buf = 0, t.bi_valid = 0) : t.bi_valid >= 8 && (t.pending_buf[t.pending++] = 255 & t.bi_buf, t.bi_buf >>= 8, t.bi_valid -= 8)
+      })(t)
+    }
+  };
+var Oe = (t, e, r, i) => {
+  let n = 65535 & t,
+    a = t >>> 16 & 65535,
+    s = 0;
+  for (; 0 !== r;) {
+    s = r > 2e3 ? 2e3 : r, r -= s;
+    do {
+      n = n + e[i++] | 0, a = a + n | 0
+    } while (--s);
+    n %= 65521, a %= 65521
+  }
+  return n | a << 16
+};
+const Me = new Uint32Array((() => {
+  let t, e = [];
+  for (var r = 0; r < 256; r++) {
+    t = r;
+    for (var i = 0; i < 8; i++) t = 1 & t ? 3988292384 ^ t >>> 1 : t >>> 1;
+    e[r] = t
+  }
+  return e
+})());
+var Ne = (t, e, r, i) => {
+    const n = Me,
+      a = i + r;
+    t ^= -1;
+    for (let r = i; r < a; r++) t = t >>> 8 ^ n[255 & (t ^ e[r])];
+    return -1 ^ t
+  },
+  Te = {
+    2: "need dictionary",
+    1: "stream end",
+    0: "",
+    "-1": "file error",
+    "-2": "stream error",
+    "-3": "data error",
+    "-4": "insufficient memory",
+    "-5": "buffer error",
+    "-6": "incompatible version"
+  },
+  Le = {
+    Z_NO_FLUSH: 0,
+    Z_PARTIAL_FLUSH: 1,
+    Z_SYNC_FLUSH: 2,
+    Z_FULL_FLUSH: 3,
+    Z_FINISH: 4,
+    Z_BLOCK: 5,
+    Z_TREES: 6,
+    Z_OK: 0,
+    Z_STREAM_END: 1,
+    Z_NEED_DICT: 2,
+    Z_ERRNO: -1,
+    Z_STREAM_ERROR: -2,
+    Z_DATA_ERROR: -3,
+    Z_MEM_ERROR: -4,
+    Z_BUF_ERROR: -5,
+    Z_NO_COMPRESSION: 0,
+    Z_BEST_SPEED: 1,
+    Z_BEST_COMPRESSION: 9,
+    Z_DEFAULT_COMPRESSION: -1,
+    Z_FILTERED: 1,
+    Z_HUFFMAN_ONLY: 2,
+    Z_RLE: 3,
+    Z_FIXED: 4,
+    Z_DEFAULT_STRATEGY: 0,
+    Z_BINARY: 0,
+    Z_TEXT: 1,
+    Z_UNKNOWN: 2,
+    Z_DEFLATED: 8
+  };
+const {
+  _tr_init: Pe,
+  _tr_stored_block: He,
+  _tr_flush_block: Ue,
+  _tr_tally: Fe,
+  _tr_align: Ie
+} = Ce, {
+  Z_NO_FLUSH: $e,
+  Z_PARTIAL_FLUSH: Ze,
+  Z_FULL_FLUSH: je,
+  Z_FINISH: We,
+  Z_BLOCK: Ye,
+  Z_OK: Ge,
+  Z_STREAM_END: Xe,
+  Z_STREAM_ERROR: Ke,
+  Z_DATA_ERROR: Ve,
+  Z_BUF_ERROR: qe,
+  Z_DEFAULT_COMPRESSION: Je,
+  Z_FILTERED: Qe,
+  Z_HUFFMAN_ONLY: tr,
+  Z_RLE: er,
+  Z_FIXED: rr,
+  Z_DEFAULT_STRATEGY: ir,
+  Z_UNKNOWN: nr,
+  Z_DEFLATED: ar
+} = Le, sr = 258, or = 262, cr = 42, lr = 113, hr = 666, dr = (t, e) => (t.msg = Te[e], e), ur = t => 2 * t - (t > 4 ? 9 : 0), fr = t => {
+  let e = t.length;
+  for (; --e >= 0;) t[e] = 0
+}, _r = t => {
+  let e, r, i, n = t.w_size;
+  e = t.hash_size, i = e;
+  do {
+    r = t.head[--i], t.head[i] = r >= n ? r - n : 0
+  } while (--e);
+  e = n, i = e;
+  do {
+    r = t.prev[--i], t.prev[i] = r >= n ? r - n : 0
+  } while (--e)
+};
+let pr = (t, e, r) => (e << t.hash_shift ^ r) & t.hash_mask;
+const gr = t => {
+    const e = t.state;
+    let r = e.pending;
+    r > t.avail_out && (r = t.avail_out), 0 !== r && (t.output.set(e.pending_buf.subarray(e.pending_out, e.pending_out + r), t.next_out), t.next_out += r, e.pending_out += r, t.total_out += r, t.avail_out -= r, e.pending -= r, 0 === e.pending && (e.pending_out = 0))
+  },
+  wr = (t, e) => {
+    Ue(t, t.block_start >= 0 ? t.block_start : -1, t.strstart - t.block_start, e), t.block_start = t.strstart, gr(t.strm)
+  },
+  mr = (t, e) => {
+    t.pending_buf[t.pending++] = e
+  },
+  br = (t, e) => {
+    t.pending_buf[t.pending++] = e >>> 8 & 255, t.pending_buf[t.pending++] = 255 & e
+  },
+  vr = (t, e, r, i) => {
+    let n = t.avail_in;
+    return n > i && (n = i), 0 === n ? 0 : (t.avail_in -= n, e.set(t.input.subarray(t.next_in, t.next_in + n), r), 1 === t.state.wrap ? t.adler = Oe(t.adler, e, n, r) : 2 === t.state.wrap && (t.adler = Ne(t.adler, e, n, r)), t.next_in += n, t.total_in += n, n)
+  },
+  yr = (t, e) => {
+    let r, i, n = t.max_chain_length,
+      a = t.strstart,
+      s = t.prev_length,
+      o = t.nice_match;
+    const c = t.strstart > t.w_size - or ? t.strstart - (t.w_size - or) : 0,
+      l = t.window,
+      h = t.w_mask,
+      d = t.prev,
+      u = t.strstart + sr;
+    let f = l[a + s - 1],
+      _ = l[a + s];
+    t.prev_length >= t.good_match && (n >>= 2), o > t.lookahead && (o = t.lookahead);
+    do {
+      if (r = e, l[r + s] === _ && l[r + s - 1] === f && l[r] === l[a] && l[++r] === l[a + 1]) {
+        a += 2, r++;
+        do {} while (l[++a] === l[++r] && l[++a] === l[++r] && l[++a] === l[++r] && l[++a] === l[++r] && l[++a] === l[++r] && l[++a] === l[++r] && l[++a] === l[++r] && l[++a] === l[++r] && a < u);
+        if (i = sr - (u - a), a = u - sr, i > s) {
+          if (t.match_start = e, s = i, i >= o) break;
+          f = l[a + s - 1], _ = l[a + s]
+        }
+      }
+    } while ((e = d[e & h]) > c && 0 !== --n);
+    return s <= t.lookahead ? s : t.lookahead
+  },
+  kr = t => {
+    const e = t.w_size;
+    let r, i, n;
+    do {
+      if (i = t.window_size - t.lookahead - t.strstart, t.strstart >= e + (e - or) && (t.window.set(t.window.subarray(e, e + e - i), 0), t.match_start -= e, t.strstart -= e, t.block_start -= e, t.insert > t.strstart && (t.insert = t.strstart), _r(t), i += e), 0 === t.strm.avail_in) break;
+      if (r = vr(t.strm, t.window, t.strstart + t.lookahead, i), t.lookahead += r, t.lookahead + t.insert >= 3)
+        for (n = t.strstart - t.insert, t.ins_h = t.window[n], t.ins_h = pr(t, t.ins_h, t.window[n + 1]); t.insert && (t.ins_h = pr(t, t.ins_h, t.window[n + 3 - 1]), t.prev[n & t.w_mask] = t.head[t.ins_h], t.head[t.ins_h] = n, n++, t.insert--, !(t.lookahead + t.insert < 3)););
+    } while (t.lookahead < or && 0 !== t.strm.avail_in)
+  },
+  xr = (t, e) => {
+    let r, i, n, a = t.pending_buf_size - 5 > t.w_size ? t.w_size : t.pending_buf_size - 5,
+      s = 0,
+      o = t.strm.avail_in;
+    do {
+      if (r = 65535, n = t.bi_valid + 42 >> 3, t.strm.avail_out < n) break;
+      if (n = t.strm.avail_out - n, i = t.strstart - t.block_start, r > i + t.strm.avail_in && (r = i + t.strm.avail_in), r > n && (r = n), r < a && (0 === r && e !== We || e === $e || r !== i + t.strm.avail_in)) break;
+      s = e === We && r === i + t.strm.avail_in ? 1 : 0, He(t, 0, 0, s), t.pending_buf[t.pending - 4] = r, t.pending_buf[t.pending - 3] = r >> 8, t.pending_buf[t.pending - 2] = ~r, t.pending_buf[t.pending - 1] = ~r >> 8, gr(t.strm), i && (i > r && (i = r), t.strm.output.set(t.window.subarray(t.block_start, t.block_start + i), t.strm.next_out), t.strm.next_out += i, t.strm.avail_out -= i, t.strm.total_out += i, t.block_start += i, r -= i), r && (vr(t.strm, t.strm.output, t.strm.next_out, r), t.strm.next_out += r, t.strm.avail_out -= r, t.strm.total_out += r)
+    } while (0 === s);
+    return o -= t.strm.avail_in, o && (o >= t.w_size ? (t.matches = 2, t.window.set(t.strm.input.subarray(t.strm.next_in - t.w_size, t.strm.next_in), 0), t.strstart = t.w_size, t.insert = t.strstart) : (t.window_size - t.strstart <= o && (t.strstart -= t.w_size, t.window.set(t.window.subarray(t.w_size, t.w_size + t.strstart), 0), t.matches < 2 && t.matches++, t.insert > t.strstart && (t.insert = t.strstart)), t.window.set(t.strm.input.subarray(t.strm.next_in - o, t.strm.next_in), t.strstart), t.strstart += o, t.insert += o > t.w_size - t.insert ? t.w_size - t.insert : o), t.block_start = t.strstart), t.high_water < t.strstart && (t.high_water = t.strstart), s ? 4 : e !== $e && e !== We && 0 === t.strm.avail_in && t.strstart === t.block_start ? 2 : (n = t.window_size - t.strstart, t.strm.avail_in > n && t.block_start >= t.w_size && (t.block_start -= t.w_size, t.strstart -= t.w_size, t.window.set(t.window.subarray(t.w_size, t.w_size + t.strstart), 0), t.matches < 2 && t.matches++, n += t.w_size, t.insert > t.strstart && (t.insert = t.strstart)), n > t.strm.avail_in && (n = t.strm.avail_in), n && (vr(t.strm, t.window, t.strstart, n), t.strstart += n, t.insert += n > t.w_size - t.insert ? t.w_size - t.insert : n), t.high_water < t.strstart && (t.high_water = t.strstart), n = t.bi_valid + 42 >> 3, n = t.pending_buf_size - n > 65535 ? 65535 : t.pending_buf_size - n, a = n > t.w_size ? t.w_size : n, i = t.strstart - t.block_start, (i >= a || (i || e === We) && e !== $e && 0 === t.strm.avail_in && i <= n) && (r = i > n ? n : i, s = e === We && 0 === t.strm.avail_in && r === i ? 1 : 0, He(t, t.block_start, r, s), t.block_start += r, gr(t.strm)), s ? 3 : 1)
+  },
+  Ar = (t, e) => {
+    let r, i;
+    for (;;) {
+      if (t.lookahead < or) {
+        if (kr(t), t.lookahead < or && e === $e) return 1;
+        if (0 === t.lookahead) break
+      }
+      if (r = 0, t.lookahead >= 3 && (t.ins_h = pr(t, t.ins_h, t.window[t.strstart + 3 - 1]), r = t.prev[t.strstart & t.w_mask] = t.head[t.ins_h], t.head[t.ins_h] = t.strstart), 0 !== r && t.strstart - r <= t.w_size - or && (t.match_length = yr(t, r)), t.match_length >= 3)
+        if (i = Fe(t, t.strstart - t.match_start, t.match_length - 3), t.lookahead -= t.match_length, t.match_length <= t.max_lazy_match && t.lookahead >= 3) {
+          t.match_length--;
+          do {
+            t.strstart++, t.ins_h = pr(t, t.ins_h, t.window[t.strstart + 3 - 1]), r = t.prev[t.strstart & t.w_mask] = t.head[t.ins_h], t.head[t.ins_h] = t.strstart
+          } while (0 !== --t.match_length);
+          t.strstart++
+        } else t.strstart += t.match_length, t.match_length = 0, t.ins_h = t.window[t.strstart], t.ins_h = pr(t, t.ins_h, t.window[t.strstart + 1]);
+      else i = Fe(t, 0, t.window[t.strstart]), t.lookahead--, t.strstart++;
+      if (i && (wr(t, !1), 0 === t.strm.avail_out)) return 1
+    }
+    return t.insert = t.strstart < 2 ? t.strstart : 2, e === We ? (wr(t, !0), 0 === t.strm.avail_out ? 3 : 4) : t.sym_next && (wr(t, !1), 0 === t.strm.avail_out) ? 1 : 2
+  },
+  Sr = (t, e) => {
+    let r, i, n;
+    for (;;) {
+      if (t.lookahead < or) {
+        if (kr(t), t.lookahead < or && e === $e) return 1;
+        if (0 === t.lookahead) break
+      }
+      if (r = 0, t.lookahead >= 3 && (t.ins_h = pr(t, t.ins_h, t.window[t.strstart + 3 - 1]), r = t.prev[t.strstart & t.w_mask] = t.head[t.ins_h], t.head[t.ins_h] = t.strstart), t.prev_length = t.match_length, t.prev_match = t.match_start, t.match_length = 2, 0 !== r && t.prev_length < t.max_lazy_match && t.strstart - r <= t.w_size - or && (t.match_length = yr(t, r), t.match_length <= 5 && (t.strategy === Qe || 3 === t.match_length && t.strstart - t.match_start > 4096) && (t.match_length = 2)), t.prev_length >= 3 && t.match_length <= t.prev_length) {
+        n = t.strstart + t.lookahead - 3, i = Fe(t, t.strstart - 1 - t.prev_match, t.prev_length - 3), t.lookahead -= t.prev_length - 1, t.prev_length -= 2;
+        do {
+          ++t.strstart <= n && (t.ins_h = pr(t, t.ins_h, t.window[t.strstart + 3 - 1]), r = t.prev[t.strstart & t.w_mask] = t.head[t.ins_h], t.head[t.ins_h] = t.strstart)
+        } while (0 !== --t.prev_length);
+        if (t.match_available = 0, t.match_length = 2, t.strstart++, i && (wr(t, !1), 0 === t.strm.avail_out)) return 1
+      } else if (t.match_available) {
+        if (i = Fe(t, 0, t.window[t.strstart - 1]), i && wr(t, !1), t.strstart++, t.lookahead--, 0 === t.strm.avail_out) return 1
+      } else t.match_available = 1, t.strstart++, t.lookahead--
+    }
+    return t.match_available && (i = Fe(t, 0, t.window[t.strstart - 1]), t.match_available = 0), t.insert = t.strstart < 2 ? t.strstart : 2, e === We ? (wr(t, !0), 0 === t.strm.avail_out ? 3 : 4) : t.sym_next && (wr(t, !1), 0 === t.strm.avail_out) ? 1 : 2
+  };
+
+function Er(t, e, r, i, n) {
+  this.good_length = t, this.max_lazy = e, this.nice_length = r, this.max_chain = i, this.func = n
+}
+const Br = [new Er(0, 0, 0, 0, xr), new Er(4, 4, 8, 4, Ar), new Er(4, 5, 16, 8, Ar), new Er(4, 6, 32, 32, Ar), new Er(4, 4, 16, 16, Sr), new Er(8, 16, 32, 32, Sr), new Er(8, 16, 128, 128, Sr), new Er(8, 32, 128, 256, Sr), new Er(32, 128, 258, 1024, Sr), new Er(32, 258, 258, 4096, Sr)];
+
+function zr() {
+  this.strm = null, this.status = 0, this.pending_buf = null, this.pending_buf_size = 0, this.pending_out = 0, this.pending = 0, this.wrap = 0, this.gzhead = null, this.gzindex = 0, this.method = ar, this.last_flush = -1, this.w_size = 0, this.w_bits = 0, this.w_mask = 0, this.window = null, this.window_size = 0, this.prev = null, this.head = null, this.ins_h = 0, this.hash_size = 0, this.hash_bits = 0, this.hash_mask = 0, this.hash_shift = 0, this.block_start = 0, this.match_length = 0, this.prev_match = 0, this.match_available = 0, this.strstart = 0, this.match_start = 0, this.lookahead = 0, this.prev_length = 0, this.max_chain_length = 0, this.max_lazy_match = 0, this.level = 0, this.strategy = 0, this.good_match = 0, this.nice_match = 0, this.dyn_ltree = new Uint16Array(1146), this.dyn_dtree = new Uint16Array(122), this.bl_tree = new Uint16Array(78), fr(this.dyn_ltree), fr(this.dyn_dtree), fr(this.bl_tree), this.l_desc = null, this.d_desc = null, this.bl_desc = null, this.bl_count = new Uint16Array(16), this.heap = new Uint16Array(573), fr(this.heap), this.heap_len = 0, this.heap_max = 0, this.depth = new Uint16Array(573), fr(this.depth), this.sym_buf = 0, this.lit_bufsize = 0, this.sym_next = 0, this.sym_end = 0, this.opt_len = 0, this.static_len = 0, this.matches = 0, this.insert = 0, this.bi_buf = 0, this.bi_valid = 0
+}
+const Rr = t => {
+    if (!t) return 1;
+    const e = t.state;
+    return !e || e.strm !== t || e.status !== cr && 57 !== e.status && 69 !== e.status && 73 !== e.status && 91 !== e.status && 103 !== e.status && e.status !== lr && e.status !== hr ? 1 : 0
+  },
+  Dr = t => {
+    if (Rr(t)) return dr(t, Ke);
+    t.total_in = t.total_out = 0, t.data_type = nr;
+    const e = t.state;
+    return e.pending = 0, e.pending_out = 0, e.wrap < 0 && (e.wrap = -e.wrap), e.status = 2 === e.wrap ? 57 : e.wrap ? cr : lr, t.adler = 2 === e.wrap ? 0 : 1, e.last_flush = -2, Pe(e), Ge
+  },
+  Cr = t => {
+    const e = Dr(t);
+    var r;
+    return e === Ge && ((r = t.state).window_size = 2 * r.w_size, fr(r.head), r.max_lazy_match = Br[r.level].max_lazy, r.good_match = Br[r.level].good_length, r.nice_match = Br[r.level].nice_length, r.max_chain_length = Br[r.level].max_chain, r.strstart = 0, r.block_start = 0, r.lookahead = 0, r.insert = 0, r.match_length = r.prev_length = 2, r.match_available = 0, r.ins_h = 0), e
+  },
+  Or = (t, e, r, i, n, a) => {
+    if (!t) return Ke;
+    let s = 1;
+    if (e === Je && (e = 6), i < 0 ? (s = 0, i = -i) : i > 15 && (s = 2, i -= 16), n < 1 || n > 9 || r !== ar || i < 8 || i > 15 || e < 0 || e > 9 || a < 0 || a > rr || 8 === i && 1 !== s) return dr(t, Ke);
+    8 === i && (i = 9);
+    const o = new zr;
+    return t.state = o, o.strm = t, o.status = cr, o.wrap = s, o.gzhead = null, o.w_bits = i, o.w_size = 1 << o.w_bits, o.w_mask = o.w_size - 1, o.hash_bits = n + 7, o.hash_size = 1 << o.hash_bits, o.hash_mask = o.hash_size - 1, o.hash_shift = ~~((o.hash_bits + 3 - 1) / 3), o.window = new Uint8Array(2 * o.w_size), o.head = new Uint16Array(o.hash_size), o.prev = new Uint16Array(o.w_size), o.lit_bufsize = 1 << n + 6, o.pending_buf_size = 4 * o.lit_bufsize, o.pending_buf = new Uint8Array(o.pending_buf_size), o.sym_buf = o.lit_bufsize, o.sym_end = 3 * (o.lit_bufsize - 1), o.level = e, o.strategy = a, o.method = r, Cr(t)
+  };
+var Mr = {
+  deflateInit: (t, e) => Or(t, e, ar, 15, 8, ir),
+  deflateInit2: Or,
+  deflateReset: Cr,
+  deflateResetKeep: Dr,
+  deflateSetHeader: (t, e) => Rr(t) || 2 !== t.state.wrap ? Ke : (t.state.gzhead = e, Ge),
+  deflate: (t, e) => {
+    if (Rr(t) || e > Ye || e < 0) return t ? dr(t, Ke) : Ke;
+    const r = t.state;
+    if (!t.output || 0 !== t.avail_in && !t.input || r.status === hr && e !== We) return dr(t, 0 === t.avail_out ? qe : Ke);
+    const i = r.last_flush;
+    if (r.last_flush = e, 0 !== r.pending) {
+      if (gr(t), 0 === t.avail_out) return r.last_flush = -1, Ge
+    } else if (0 === t.avail_in && ur(e) <= ur(i) && e !== We) return dr(t, qe);
+    if (r.status === hr && 0 !== t.avail_in) return dr(t, qe);
+    if (r.status === cr && 0 === r.wrap && (r.status = lr), r.status === cr) {
+      let e = ar + (r.w_bits - 8 << 4) << 8,
+        i = -1;
+      if (i = r.strategy >= tr || r.level < 2 ? 0 : r.level < 6 ? 1 : 6 === r.level ? 2 : 3, e |= i << 6, 0 !== r.strstart && (e |= 32), e += 31 - e % 31, br(r, e), 0 !== r.strstart && (br(r, t.adler >>> 16), br(r, 65535 & t.adler)), t.adler = 1, r.status = lr, gr(t), 0 !== r.pending) return r.last_flush = -1, Ge
+    }
+    if (57 === r.status)
+      if (t.adler = 0, mr(r, 31), mr(r, 139), mr(r, 8), r.gzhead) mr(r, (r.gzhead.text ? 1 : 0) + (r.gzhead.hcrc ? 2 : 0) + (r.gzhead.extra ? 4 : 0) + (r.gzhead.name ? 8 : 0) + (r.gzhead.comment ? 16 : 0)), mr(r, 255 & r.gzhead.time), mr(r, r.gzhead.time >> 8 & 255), mr(r, r.gzhead.time >> 16 & 255), mr(r, r.gzhead.time >> 24 & 255), mr(r, 9 === r.level ? 2 : r.strategy >= tr || r.level < 2 ? 4 : 0), mr(r, 255 & r.gzhead.os), r.gzhead.extra && r.gzhead.extra.length && (mr(r, 255 & r.gzhead.extra.length), mr(r, r.gzhead.extra.length >> 8 & 255)), r.gzhead.hcrc && (t.adler = Ne(t.adler, r.pending_buf, r.pending, 0)), r.gzindex = 0, r.status = 69;
+      else if (mr(r, 0), mr(r, 0), mr(r, 0), mr(r, 0), mr(r, 0), mr(r, 9 === r.level ? 2 : r.strategy >= tr || r.level < 2 ? 4 : 0), mr(r, 3), r.status = lr, gr(t), 0 !== r.pending) return r.last_flush = -1, Ge;
+    if (69 === r.status) {
+      if (r.gzhead.extra) {
+        let e = r.pending,
+          i = (65535 & r.gzhead.extra.length) - r.gzindex;
+        for (; r.pending + i > r.pending_buf_size;) {
+          let n = r.pending_buf_size - r.pending;
+          if (r.pending_buf.set(r.gzhead.extra.subarray(r.gzindex, r.gzindex + n), r.pending), r.pending = r.pending_buf_size, r.gzhead.hcrc && r.pending > e && (t.adler = Ne(t.adler, r.pending_buf, r.pending - e, e)), r.gzindex += n, gr(t), 0 !== r.pending) return r.last_flush = -1, Ge;
+          e = 0, i -= n
+        }
+        let n = new Uint8Array(r.gzhead.extra);
+        r.pending_buf.set(n.subarray(r.gzindex, r.gzindex + i), r.pending), r.pending += i, r.gzhead.hcrc && r.pending > e && (t.adler = Ne(t.adler, r.pending_buf, r.pending - e, e)), r.gzindex = 0
+      }
+      r.status = 73
+    }
+    if (73 === r.status) {
+      if (r.gzhead.name) {
+        let e, i = r.pending;
+        do {
+          if (r.pending === r.pending_buf_size) {
+            if (r.gzhead.hcrc && r.pending > i && (t.adler = Ne(t.adler, r.pending_buf, r.pending - i, i)), gr(t), 0 !== r.pending) return r.last_flush = -1, Ge;
+            i = 0
+          }
+          e = r.gzindex < r.gzhead.name.length ? 255 & r.gzhead.name.charCodeAt(r.gzindex++) : 0, mr(r, e)
+        } while (0 !== e);
+        r.gzhead.hcrc && r.pending > i && (t.adler = Ne(t.adler, r.pending_buf, r.pending - i, i)), r.gzindex = 0
+      }
+      r.status = 91
+    }
+    if (91 === r.status) {
+      if (r.gzhead.comment) {
+        let e, i = r.pending;
+        do {
+          if (r.pending === r.pending_buf_size) {
+            if (r.gzhead.hcrc && r.pending > i && (t.adler = Ne(t.adler, r.pending_buf, r.pending - i, i)), gr(t), 0 !== r.pending) return r.last_flush = -1, Ge;
+            i = 0
+          }
+          e = r.gzindex < r.gzhead.comment.length ? 255 & r.gzhead.comment.charCodeAt(r.gzindex++) : 0, mr(r, e)
+        } while (0 !== e);
+        r.gzhead.hcrc && r.pending > i && (t.adler = Ne(t.adler, r.pending_buf, r.pending - i, i))
+      }
+      r.status = 103
+    }
+    if (103 === r.status) {
+      if (r.gzhead.hcrc) {
+        if (r.pending + 2 > r.pending_buf_size && (gr(t), 0 !== r.pending)) return r.last_flush = -1, Ge;
+        mr(r, 255 & t.adler), mr(r, t.adler >> 8 & 255), t.adler = 0
+      }
+      if (r.status = lr, gr(t), 0 !== r.pending) return r.last_flush = -1, Ge
+    }
+    if (0 !== t.avail_in || 0 !== r.lookahead || e !== $e && r.status !== hr) {
+      let i = 0 === r.level ? xr(r, e) : r.strategy === tr ? ((t, e) => {
+        let r;
+        for (;;) {
+          if (0 === t.lookahead && (kr(t), 0 === t.lookahead)) {
+            if (e === $e) return 1;
+            break
+          }
+          if (t.match_length = 0, r = Fe(t, 0, t.window[t.strstart]), t.lookahead--, t.strstart++, r && (wr(t, !1), 0 === t.strm.avail_out)) return 1
+        }
+        return t.insert = 0, e === We ? (wr(t, !0), 0 === t.strm.avail_out ? 3 : 4) : t.sym_next && (wr(t, !1), 0 === t.strm.avail_out) ? 1 : 2
+      })(r, e) : r.strategy === er ? ((t, e) => {
+        let r, i, n, a;
+        const s = t.window;
+        for (;;) {
+          if (t.lookahead <= sr) {
+            if (kr(t), t.lookahead <= sr && e === $e) return 1;
+            if (0 === t.lookahead) break
+          }
+          if (t.match_length = 0, t.lookahead >= 3 && t.strstart > 0 && (n = t.strstart - 1, i = s[n], i === s[++n] && i === s[++n] && i === s[++n])) {
+            a = t.strstart + sr;
+            do {} while (i === s[++n] && i === s[++n] && i === s[++n] && i === s[++n] && i === s[++n] && i === s[++n] && i === s[++n] && i === s[++n] && n < a);
+            t.match_length = sr - (a - n), t.match_length > t.lookahead && (t.match_length = t.lookahead)
+          }
+          if (t.match_length >= 3 ? (r = Fe(t, 1, t.match_length - 3), t.lookahead -= t.match_length, t.strstart += t.match_length, t.match_length = 0) : (r = Fe(t, 0, t.window[t.strstart]), t.lookahead--, t.strstart++), r && (wr(t, !1), 0 === t.strm.avail_out)) return 1
+        }
+        return t.insert = 0, e === We ? (wr(t, !0), 0 === t.strm.avail_out ? 3 : 4) : t.sym_next && (wr(t, !1), 0 === t.strm.avail_out) ? 1 : 2
+      })(r, e) : Br[r.level].func(r, e);
+      if (3 !== i && 4 !== i || (r.status = hr), 1 === i || 3 === i) return 0 === t.avail_out && (r.last_flush = -1), Ge;
+      if (2 === i && (e === Ze ? Ie(r) : e !== Ye && (He(r, 0, 0, !1), e === je && (fr(r.head), 0 === r.lookahead && (r.strstart = 0, r.block_start = 0, r.insert = 0))), gr(t), 0 === t.avail_out)) return r.last_flush = -1, Ge
+    }
+    return e !== We ? Ge : r.wrap <= 0 ? Xe : (2 === r.wrap ? (mr(r, 255 & t.adler), mr(r, t.adler >> 8 & 255), mr(r, t.adler >> 16 & 255), mr(r, t.adler >> 24 & 255), mr(r, 255 & t.total_in), mr(r, t.total_in >> 8 & 255), mr(r, t.total_in >> 16 & 255), mr(r, t.total_in >> 24 & 255)) : (br(r, t.adler >>> 16), br(r, 65535 & t.adler)), gr(t), r.wrap > 0 && (r.wrap = -r.wrap), 0 !== r.pending ? Ge : Xe)
+  },
+  deflateEnd: t => {
+    if (Rr(t)) return Ke;
+    const e = t.state.status;
+    return t.state = null, e === lr ? dr(t, Ve) : Ge
+  },
+  deflateSetDictionary: (t, e) => {
+    let r = e.length;
+    if (Rr(t)) return Ke;
+    const i = t.state,
+      n = i.wrap;
+    if (2 === n || 1 === n && i.status !== cr || i.lookahead) return Ke;
+    if (1 === n && (t.adler = Oe(t.adler, e, r, 0)), i.wrap = 0, r >= i.w_size) {
+      0 === n && (fr(i.head), i.strstart = 0, i.block_start = 0, i.insert = 0);
+      let t = new Uint8Array(i.w_size);
+      t.set(e.subarray(r - i.w_size, r), 0), e = t, r = i.w_size
+    }
+    const a = t.avail_in,
+      s = t.next_in,
+      o = t.input;
+    for (t.avail_in = r, t.next_in = 0, t.input = e, kr(i); i.lookahead >= 3;) {
+      let t = i.strstart,
+        e = i.lookahead - 2;
+      do {
+        i.ins_h = pr(i, i.ins_h, i.window[t + 3 - 1]), i.prev[t & i.w_mask] = i.head[i.ins_h], i.head[i.ins_h] = t, t++
+      } while (--e);
+      i.strstart = t, i.lookahead = 2, kr(i)
+    }
+    return i.strstart += i.lookahead, i.block_start = i.strstart, i.insert = i.lookahead, i.lookahead = 0, i.match_length = i.prev_length = 2, i.match_available = 0, t.next_in = s, t.input = o, t.avail_in = a, i.wrap = n, Ge
+  },
+  deflateInfo: "pako deflate (from Nodeca project)"
+};
+const Nr = (t, e) => Object.prototype.hasOwnProperty.call(t, e);
+var Tr = function(t) {
+    const e = Array.prototype.slice.call(arguments, 1);
+    for (; e.length;) {
+      const r = e.shift();
+      if (r) {
+        if ("object" != typeof r) throw new TypeError(r + "must be non-object");
+        for (const e in r) Nr(r, e) && (t[e] = r[e])
+      }
+    }
+    return t
+  },
+  Lr = t => {
+    let e = 0;
+    for (let r = 0, i = t.length; r < i; r++) e += t[r].length;
+    const r = new Uint8Array(e);
+    for (let e = 0, i = 0, n = t.length; e < n; e++) {
+      let n = t[e];
+      r.set(n, i), i += n.length
+    }
+    return r
+  };
+let Pr = !0;
+try {
+  String.fromCharCode.apply(null, new Uint8Array(1))
+} catch (t) {
+  Pr = !1
+}
+const Hr = new Uint8Array(256);
+for (let t = 0; t < 256; t++) Hr[t] = t >= 252 ? 6 : t >= 248 ? 5 : t >= 240 ? 4 : t >= 224 ? 3 : t >= 192 ? 2 : 1;
+Hr[254] = Hr[254] = 1;
+var Ur = t => {
+    if ("function" == typeof TextEncoder && TextEncoder.prototype.encode) return (new TextEncoder).encode(t);
+    let e, r, i, n, a, s = t.length,
+      o = 0;
+    for (n = 0; n < s; n++) r = t.charCodeAt(n), 55296 == (64512 & r) && n + 1 < s && (i = t.charCodeAt(n + 1), 56320 == (64512 & i) && (r = 65536 + (r - 55296 << 10) + (i - 56320), n++)), o += r < 128 ? 1 : r < 2048 ? 2 : r < 65536 ? 3 : 4;
+    for (e = new Uint8Array(o), a = 0, n = 0; a < o; n++) r = t.charCodeAt(n), 55296 == (64512 & r) && n + 1 < s && (i = t.charCodeAt(n + 1), 56320 == (64512 & i) && (r = 65536 + (r - 55296 << 10) + (i - 56320), n++)), r < 128 ? e[a++] = r : r < 2048 ? (e[a++] = 192 | r >>> 6, e[a++] = 128 | 63 & r) : r < 65536 ? (e[a++] = 224 | r >>> 12, e[a++] = 128 | r >>> 6 & 63, e[a++] = 128 | 63 & r) : (e[a++] = 240 | r >>> 18, e[a++] = 128 | r >>> 12 & 63, e[a++] = 128 | r >>> 6 & 63, e[a++] = 128 | 63 & r);
+    return e
+  },
+  Fr = (t, e) => {
+    const r = e || t.length;
+    if ("function" == typeof TextDecoder && TextDecoder.prototype.decode) return (new TextDecoder).decode(t.subarray(0, e));
+    let i, n;
+    const a = new Array(2 * r);
+    for (n = 0, i = 0; i < r;) {
+      let e = t[i++];
+      if (e < 128) {
+        a[n++] = e;
+        continue
+      }
+      let s = Hr[e];
+      if (s > 4) a[n++] = 65533, i += s - 1;
+      else {
+        for (e &= 2 === s ? 31 : 3 === s ? 15 : 7; s > 1 && i < r;) e = e << 6 | 63 & t[i++], s--;
+        s > 1 ? a[n++] = 65533 : e < 65536 ? a[n++] = e : (e -= 65536, a[n++] = 55296 | e >> 10 & 1023, a[n++] = 56320 | 1023 & e)
+      }
+    }
+    return ((t, e) => {
+      if (e < 65534 && t.subarray && Pr) return String.fromCharCode.apply(null, t.length === e ? t : t.subarray(0, e));
+      let r = "";
+      for (let i = 0; i < e; i++) r += String.fromCharCode(t[i]);
+      return r
+    })(a, n)
+  },
+  Ir = (t, e) => {
+    (e = e || t.length) > t.length && (e = t.length);
+    let r = e - 1;
+    for (; r >= 0 && 128 == (192 & t[r]);) r--;
+    return r < 0 || 0 === r ? e : r + Hr[t[r]] > e ? r : e
+  };
+var $r = function() {
+  this.input = null, this.next_in = 0, this.avail_in = 0, this.total_in = 0, this.output = null, this.next_out = 0, this.avail_out = 0, this.total_out = 0, this.msg = "", this.state = null, this.data_type = 2, this.adler = 0
+};
+const Zr = Object.prototype.toString,
+  {
+    Z_NO_FLUSH: jr,
+    Z_SYNC_FLUSH: Wr,
+    Z_FULL_FLUSH: Yr,
+    Z_FINISH: Gr,
+    Z_OK: Xr,
+    Z_STREAM_END: Kr,
+    Z_DEFAULT_COMPRESSION: Vr,
+    Z_DEFAULT_STRATEGY: qr,
+    Z_DEFLATED: Jr
+  } = Le;
+
+function Qr(t) {
+  this.options = Tr({
+    level: Vr,
+    method: Jr,
+    chunkSize: 16384,
+    windowBits: 15,
+    memLevel: 8,
+    strategy: qr
+  }, t || {});
+  let e = this.options;
+  e.raw && e.windowBits > 0 ? e.windowBits = -e.windowBits : e.gzip && e.windowBits > 0 && e.windowBits < 16 && (e.windowBits += 16), this.err = 0, this.msg = "", this.ended = !1, this.chunks = [], this.strm = new $r, this.strm.avail_out = 0;
+  let r = Mr.deflateInit2(this.strm, e.level, e.method, e.windowBits, e.memLevel, e.strategy);
+  if (r !== Xr) throw new Error(Te[r]);
+  if (e.header && Mr.deflateSetHeader(this.strm, e.header), e.dictionary) {
+    let t;
+    if (t = "string" == typeof e.dictionary ? Ur(e.dictionary) : "[object ArrayBuffer]" === Zr.call(e.dictionary) ? new Uint8Array(e.dictionary) : e.dictionary, r = Mr.deflateSetDictionary(this.strm, t), r !== Xr) throw new Error(Te[r]);
+    this._dict_set = !0
+  }
+}
+
+function ti(t, e) {
+  const r = new Qr(e);
+  if (r.push(t, !0), r.err) throw r.msg || Te[r.err];
+  return r.result
+}
+Qr.prototype.push = function(t, e) {
+  const r = this.strm,
+    i = this.options.chunkSize;
+  let n, a;
+  if (this.ended) return !1;
+  for (a = e === ~~e ? e : !0 === e ? Gr : jr, "string" == typeof t ? r.input = Ur(t) : "[object ArrayBuffer]" === Zr.call(t) ? r.input = new Uint8Array(t) : r.input = t, r.next_in = 0, r.avail_in = r.input.length;;)
+    if (0 === r.avail_out && (r.output = new Uint8Array(i), r.next_out = 0, r.avail_out = i), (a === Wr || a === Yr) && r.avail_out <= 6) this.onData(r.output.subarray(0, r.next_out)), r.avail_out = 0;
+    else {
+      if (n = Mr.deflate(r, a), n === Kr) return r.next_out > 0 && this.onData(r.output.subarray(0, r.next_out)), n = Mr.deflateEnd(this.strm), this.onEnd(n), this.ended = !0, n === Xr;
+      if (0 !== r.avail_out) {
+        if (a > 0 && r.next_out > 0) this.onData(r.output.subarray(0, r.next_out)), r.avail_out = 0;
+        else if (0 === r.avail_in) break
+      } else this.onData(r.output)
+    } return !0
+}, Qr.prototype.onData = function(t) {
+  this.chunks.push(t)
+}, Qr.prototype.onEnd = function(t) {
+  t === Xr && (this.result = Lr(this.chunks)), this.chunks = [], this.err = t, this.msg = this.strm.msg
+};
+var ei = {
+  Deflate: Qr,
+  deflate: ti,
+  deflateRaw: function(t, e) {
+    return (e = e || {}).raw = !0, ti(t, e)
+  },
+  gzip: function(t, e) {
+    return (e = e || {}).gzip = !0, ti(t, e)
+  }
+};
+const ri = 16209;
+var ii = function(t, e) {
+  let r, i, n, a, s, o, c, l, h, d, u, f, _, p, g, w, m, b, v, y, k, x, A, S;
+  const E = t.state;
+  r = t.next_in, A = t.input, i = r + (t.avail_in - 5), n = t.next_out, S = t.output, a = n - (e - t.avail_out), s = n + (t.avail_out - 257), o = E.dmax, c = E.wsize, l = E.whave, h = E.wnext, d = E.window, u = E.hold, f = E.bits, _ = E.lencode, p = E.distcode, g = (1 << E.lenbits) - 1, w = (1 << E.distbits) - 1;
+  t: do {
+    f < 15 && (u += A[r++] << f, f += 8, u += A[r++] << f, f += 8), m = _[u & g];
+    e: for (;;) {
+      if (b = m >>> 24, u >>>= b, f -= b, b = m >>> 16 & 255, 0 === b) S[n++] = 65535 & m;
+      else {
+        if (!(16 & b)) {
+          if (64 & b) {
+            if (32 & b) {
+              E.mode = 16191;
+              break t
+            }
+            t.msg = "invalid literal/length code", E.mode = ri;
+            break t
+          }
+          m = _[(65535 & m) + (u & (1 << b) - 1)];
+          continue e
+        }
+        for (v = 65535 & m, b &= 15, b && (f < b && (u += A[r++] << f, f += 8), v += u & (1 << b) - 1, u >>>= b, f -= b), f < 15 && (u += A[r++] << f, f += 8, u += A[r++] << f, f += 8), m = p[u & w];;) {
+          if (b = m >>> 24, u >>>= b, f -= b, b = m >>> 16 & 255, 16 & b) {
+            if (y = 65535 & m, b &= 15, f < b && (u += A[r++] << f, f += 8, f < b && (u += A[r++] << f, f += 8)), y += u & (1 << b) - 1, y > o) {
+              t.msg = "invalid distance too far back", E.mode = ri;
+              break t
+            }
+            if (u >>>= b, f -= b, b = n - a, y > b) {
+              if (b = y - b, b > l && E.sane) {
+                t.msg = "invalid distance too far back", E.mode = ri;
+                break t
+              }
+              if (k = 0, x = d, 0 === h) {
+                if (k += c - b, b < v) {
+                  v -= b;
+                  do {
+                    S[n++] = d[k++]
+                  } while (--b);
+                  k = n - y, x = S
+                }
+              } else if (h < b) {
+                if (k += c + h - b, b -= h, b < v) {
+                  v -= b;
+                  do {
+                    S[n++] = d[k++]
+                  } while (--b);
+                  if (k = 0, h < v) {
+                    b = h, v -= b;
+                    do {
+                      S[n++] = d[k++]
+                    } while (--b);
+                    k = n - y, x = S
+                  }
+                }
+              } else if (k += h - b, b < v) {
+                v -= b;
+                do {
+                  S[n++] = d[k++]
+                } while (--b);
+                k = n - y, x = S
+              }
+              for (; v > 2;) S[n++] = x[k++], S[n++] = x[k++], S[n++] = x[k++], v -= 3;
+              v && (S[n++] = x[k++], v > 1 && (S[n++] = x[k++]))
+            } else {
+              k = n - y;
+              do {
+                S[n++] = S[k++], S[n++] = S[k++], S[n++] = S[k++], v -= 3
+              } while (v > 2);
+              v && (S[n++] = S[k++], v > 1 && (S[n++] = S[k++]))
+            }
+            break
+          }
+          if (64 & b) {
+            t.msg = "invalid distance code", E.mode = ri;
+            break t
+          }
+          m = p[(65535 & m) + (u & (1 << b) - 1)]
+        }
+      }
+      break
+    }
+  } while (r < i && n < s);
+  v = f >> 3, r -= v, f -= v << 3, u &= (1 << f) - 1, t.next_in = r, t.next_out = n, t.avail_in = r < i ? i - r + 5 : 5 - (r - i), t.avail_out = n < s ? s - n + 257 : 257 - (n - s), E.hold = u, E.bits = f
+};
+const ni = 15,
+  ai = new Uint16Array([3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 15, 17, 19, 23, 27, 31, 35, 43, 51, 59, 67, 83, 99, 115, 131, 163, 195, 227, 258, 0, 0]),
+  si = new Uint8Array([16, 16, 16, 16, 16, 16, 16, 16, 17, 17, 17, 17, 18, 18, 18, 18, 19, 19, 19, 19, 20, 20, 20, 20, 21, 21, 21, 21, 16, 72, 78]),
+  oi = new Uint16Array([1, 2, 3, 4, 5, 7, 9, 13, 17, 25, 33, 49, 65, 97, 129, 193, 257, 385, 513, 769, 1025, 1537, 2049, 3073, 4097, 6145, 8193, 12289, 16385, 24577, 0, 0]),
+  ci = new Uint8Array([16, 16, 16, 16, 17, 17, 18, 18, 19, 19, 20, 20, 21, 21, 22, 22, 23, 23, 24, 24, 25, 25, 26, 26, 27, 27, 28, 28, 29, 29, 64, 64]);
+var li = (t, e, r, i, n, a, s, o) => {
+  const c = o.bits;
+  let l, h, d, u, f, _, p = 0,
+    g = 0,
+    w = 0,
+    m = 0,
+    b = 0,
+    v = 0,
+    y = 0,
+    k = 0,
+    x = 0,
+    A = 0,
+    S = null;
+  const E = new Uint16Array(16),
+    B = new Uint16Array(16);
+  let z, R, D, C = null;
+  for (p = 0; p <= ni; p++) E[p] = 0;
+  for (g = 0; g < i; g++) E[e[r + g]]++;
+  for (b = c, m = ni; m >= 1 && 0 === E[m]; m--);
+  if (b > m && (b = m), 0 === m) return n[a++] = 20971520, n[a++] = 20971520, o.bits = 1, 0;
+  for (w = 1; w < m && 0 === E[w]; w++);
+  for (b < w && (b = w), k = 1, p = 1; p <= ni; p++)
+    if (k <<= 1, k -= E[p], k < 0) return -1;
+  if (k > 0 && (0 === t || 1 !== m)) return -1;
+  for (B[1] = 0, p = 1; p < ni; p++) B[p + 1] = B[p] + E[p];
+  for (g = 0; g < i; g++) 0 !== e[r + g] && (s[B[e[r + g]]++] = g);
+  if (0 === t ? (S = C = s, _ = 20) : 1 === t ? (S = ai, C = si, _ = 257) : (S = oi, C = ci, _ = 0), A = 0, g = 0, p = w, f = a, v = b, y = 0, d = -1, x = 1 << b, u = x - 1, 1 === t && x > 852 || 2 === t && x > 592) return 1;
+  for (;;) {
+    z = p - y, s[g] + 1 < _ ? (R = 0, D = s[g]) : s[g] >= _ ? (R = C[s[g] - _], D = S[s[g] - _]) : (R = 96, D = 0), l = 1 << p - y, h = 1 << v, w = h;
+    do {
+      h -= l, n[f + (A >> y) + h] = z << 24 | R << 16 | D
+    } while (0 !== h);
+    for (l = 1 << p - 1; A & l;) l >>= 1;
+    if (0 !== l ? (A &= l - 1, A += l) : A = 0, g++, 0 === --E[p]) {
+      if (p === m) break;
+      p = e[r + s[g]]
+    }
+    if (p > b && (A & u) !== d) {
+      for (0 === y && (y = b), f += w, v = p - y, k = 1 << v; v + y < m && (k -= E[v + y], !(k <= 0));) v++, k <<= 1;
+      if (x += 1 << v, 1 === t && x > 852 || 2 === t && x > 592) return 1;
+      d = A & u, n[d] = b << 24 | v << 16 | f - a
+    }
+  }
+  return 0 !== A && (n[f + A] = p - y << 24 | 64 << 16), o.bits = b, 0
+};
+const {
+  Z_FINISH: hi,
+  Z_BLOCK: di,
+  Z_TREES: ui,
+  Z_OK: fi,
+  Z_STREAM_END: _i,
+  Z_NEED_DICT: pi,
+  Z_STREAM_ERROR: gi,
+  Z_DATA_ERROR: wi,
+  Z_MEM_ERROR: mi,
+  Z_BUF_ERROR: bi,
+  Z_DEFLATED: vi
+} = Le, yi = 16180, ki = 16190, xi = 16191, Ai = 16192, Si = 16194, Ei = 16199, Bi = 16200, zi = 16206, Ri = 16209, Di = t => (t >>> 24 & 255) + (t >>> 8 & 65280) + ((65280 & t) << 8) + ((255 & t) << 24);
+
+function Ci() {
+  this.strm = null, this.mode = 0, this.last = !1, this.wrap = 0, this.havedict = !1, this.flags = 0, this.dmax = 0, this.check = 0, this.total = 0, this.head = null, this.wbits = 0, this.wsize = 0, this.whave = 0, this.wnext = 0, this.window = null, this.hold = 0, this.bits = 0, this.length = 0, this.offset = 0, this.extra = 0, this.lencode = null, this.distcode = null, this.lenbits = 0, this.distbits = 0, this.ncode = 0, this.nlen = 0, this.ndist = 0, this.have = 0, this.next = null, this.lens = new Uint16Array(320), this.work = new Uint16Array(288), this.lendyn = null, this.distdyn = null, this.sane = 0, this.back = 0, this.was = 0
+}
+const Oi = t => {
+    if (!t) return 1;
+    const e = t.state;
+    return !e || e.strm !== t || e.mode < yi || e.mode > 16211 ? 1 : 0
+  },
+  Mi = t => {
+    if (Oi(t)) return gi;
+    const e = t.state;
+    return t.total_in = t.total_out = e.total = 0, t.msg = "", e.wrap && (t.adler = 1 & e.wrap), e.mode = yi, e.last = 0, e.havedict = 0, e.flags = -1, e.dmax = 32768, e.head = null, e.hold = 0, e.bits = 0, e.lencode = e.lendyn = new Int32Array(852), e.distcode = e.distdyn = new Int32Array(592), e.sane = 1, e.back = -1, fi
+  },
+  Ni = t => {
+    if (Oi(t)) return gi;
+    const e = t.state;
+    return e.wsize = 0, e.whave = 0, e.wnext = 0, Mi(t)
+  },
+  Ti = (t, e) => {
+    let r;
+    if (Oi(t)) return gi;
+    const i = t.state;
+    return e < 0 ? (r = 0, e = -e) : (r = 5 + (e >> 4), e < 48 && (e &= 15)), e && (e < 8 || e > 15) ? gi : (null !== i.window && i.wbits !== e && (i.window = null), i.wrap = r, i.wbits = e, Ni(t))
+  },
+  Li = (t, e) => {
+    if (!t) return gi;
+    const r = new Ci;
+    t.state = r, r.strm = t, r.window = null, r.mode = yi;
+    const i = Ti(t, e);
+    return i !== fi && (t.state = null), i
+  };
+let Pi, Hi, Ui = !0;
+const Fi = t => {
+    if (Ui) {
+      Pi = new Int32Array(512), Hi = new Int32Array(32);
+      let e = 0;
+      for (; e < 144;) t.lens[e++] = 8;
+      for (; e < 256;) t.lens[e++] = 9;
+      for (; e < 280;) t.lens[e++] = 7;
+      for (; e < 288;) t.lens[e++] = 8;
+      for (li(1, t.lens, 0, 288, Pi, 0, t.work, {
+          bits: 9
+        }), e = 0; e < 32;) t.lens[e++] = 5;
+      li(2, t.lens, 0, 32, Hi, 0, t.work, {
+        bits: 5
+      }), Ui = !1
+    }
+    t.lencode = Pi, t.lenbits = 9, t.distcode = Hi, t.distbits = 5
+  },
+  Ii = (t, e, r, i) => {
+    let n;
+    const a = t.state;
+    return null === a.window && (a.wsize = 1 << a.wbits, a.wnext = 0, a.whave = 0, a.window = new Uint8Array(a.wsize)), i >= a.wsize ? (a.window.set(e.subarray(r - a.wsize, r), 0), a.wnext = 0, a.whave = a.wsize) : (n = a.wsize - a.wnext, n > i && (n = i), a.window.set(e.subarray(r - i, r - i + n), a.wnext), (i -= n) ? (a.window.set(e.subarray(r - i, r), 0), a.wnext = i, a.whave = a.wsize) : (a.wnext += n, a.wnext === a.wsize && (a.wnext = 0), a.whave < a.wsize && (a.whave += n))), 0
+  };
+var $i = {
+  inflateReset: Ni,
+  inflateReset2: Ti,
+  inflateResetKeep: Mi,
+  inflateInit: t => Li(t, 15),
+  inflateInit2: Li,
+  inflate: (t, e) => {
+    let r, i, n, a, s, o, c, l, h, d, u, f, _, p, g, w, m, b, v, y, k, x, A = 0;
+    const S = new Uint8Array(4);
+    let E, B;
+    const z = new Uint8Array([16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15]);
+    if (Oi(t) || !t.output || !t.input && 0 !== t.avail_in) return gi;
+    r = t.state, r.mode === xi && (r.mode = Ai), s = t.next_out, n = t.output, c = t.avail_out, a = t.next_in, i = t.input, o = t.avail_in, l = r.hold, h = r.bits, d = o, u = c, x = fi;
+    t: for (;;) switch (r.mode) {
+      case yi:
+        if (0 === r.wrap) {
+          r.mode = Ai;
+          break
+        }
+        for (; h < 16;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        if (2 & r.wrap && 35615 === l) {
+          0 === r.wbits && (r.wbits = 15), r.check = 0, S[0] = 255 & l, S[1] = l >>> 8 & 255, r.check = Ne(r.check, S, 2, 0), l = 0, h = 0, r.mode = 16181;
+          break
+        }
+        if (r.head && (r.head.done = !1), !(1 & r.wrap) || (((255 & l) << 8) + (l >> 8)) % 31) {
+          t.msg = "incorrect header check", r.mode = Ri;
+          break
+        }
+        if ((15 & l) !== vi) {
+          t.msg = "unknown compression method", r.mode = Ri;
+          break
+        }
+        if (l >>>= 4, h -= 4, k = 8 + (15 & l), 0 === r.wbits && (r.wbits = k), k > 15 || k > r.wbits) {
+          t.msg = "invalid window size", r.mode = Ri;
+          break
+        }
+        r.dmax = 1 << r.wbits, r.flags = 0, t.adler = r.check = 1, r.mode = 512 & l ? 16189 : xi, l = 0, h = 0;
+        break;
+      case 16181:
+        for (; h < 16;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        if (r.flags = l, (255 & r.flags) !== vi) {
+          t.msg = "unknown compression method", r.mode = Ri;
+          break
+        }
+        if (57344 & r.flags) {
+          t.msg = "unknown header flags set", r.mode = Ri;
+          break
+        }
+        r.head && (r.head.text = l >> 8 & 1), 512 & r.flags && 4 & r.wrap && (S[0] = 255 & l, S[1] = l >>> 8 & 255, r.check = Ne(r.check, S, 2, 0)), l = 0, h = 0, r.mode = 16182;
+      case 16182:
+        for (; h < 32;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        r.head && (r.head.time = l), 512 & r.flags && 4 & r.wrap && (S[0] = 255 & l, S[1] = l >>> 8 & 255, S[2] = l >>> 16 & 255, S[3] = l >>> 24 & 255, r.check = Ne(r.check, S, 4, 0)), l = 0, h = 0, r.mode = 16183;
+      case 16183:
+        for (; h < 16;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        r.head && (r.head.xflags = 255 & l, r.head.os = l >> 8), 512 & r.flags && 4 & r.wrap && (S[0] = 255 & l, S[1] = l >>> 8 & 255, r.check = Ne(r.check, S, 2, 0)), l = 0, h = 0, r.mode = 16184;
+      case 16184:
+        if (1024 & r.flags) {
+          for (; h < 16;) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          r.length = l, r.head && (r.head.extra_len = l), 512 & r.flags && 4 & r.wrap && (S[0] = 255 & l, S[1] = l >>> 8 & 255, r.check = Ne(r.check, S, 2, 0)), l = 0, h = 0
+        } else r.head && (r.head.extra = null);
+        r.mode = 16185;
+      case 16185:
+        if (1024 & r.flags && (f = r.length, f > o && (f = o), f && (r.head && (k = r.head.extra_len - r.length, r.head.extra || (r.head.extra = new Uint8Array(r.head.extra_len)), r.head.extra.set(i.subarray(a, a + f), k)), 512 & r.flags && 4 & r.wrap && (r.check = Ne(r.check, i, f, a)), o -= f, a += f, r.length -= f), r.length)) break t;
+        r.length = 0, r.mode = 16186;
+      case 16186:
+        if (2048 & r.flags) {
+          if (0 === o) break t;
+          f = 0;
+          do {
+            k = i[a + f++], r.head && k && r.length < 65536 && (r.head.name += String.fromCharCode(k))
+          } while (k && f < o);
+          if (512 & r.flags && 4 & r.wrap && (r.check = Ne(r.check, i, f, a)), o -= f, a += f, k) break t
+        } else r.head && (r.head.name = null);
+        r.length = 0, r.mode = 16187;
+      case 16187:
+        if (4096 & r.flags) {
+          if (0 === o) break t;
+          f = 0;
+          do {
+            k = i[a + f++], r.head && k && r.length < 65536 && (r.head.comment += String.fromCharCode(k))
+          } while (k && f < o);
+          if (512 & r.flags && 4 & r.wrap && (r.check = Ne(r.check, i, f, a)), o -= f, a += f, k) break t
+        } else r.head && (r.head.comment = null);
+        r.mode = 16188;
+      case 16188:
+        if (512 & r.flags) {
+          for (; h < 16;) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          if (4 & r.wrap && l !== (65535 & r.check)) {
+            t.msg = "header crc mismatch", r.mode = Ri;
+            break
+          }
+          l = 0, h = 0
+        }
+        r.head && (r.head.hcrc = r.flags >> 9 & 1, r.head.done = !0), t.adler = r.check = 0, r.mode = xi;
+        break;
+      case 16189:
+        for (; h < 32;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        t.adler = r.check = Di(l), l = 0, h = 0, r.mode = ki;
+      case ki:
+        if (0 === r.havedict) return t.next_out = s, t.avail_out = c, t.next_in = a, t.avail_in = o, r.hold = l, r.bits = h, pi;
+        t.adler = r.check = 1, r.mode = xi;
+      case xi:
+        if (e === di || e === ui) break t;
+      case Ai:
+        if (r.last) {
+          l >>>= 7 & h, h -= 7 & h, r.mode = zi;
+          break
+        }
+        for (; h < 3;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        switch (r.last = 1 & l, l >>>= 1, h -= 1, 3 & l) {
+          case 0:
+            r.mode = 16193;
+            break;
+          case 1:
+            if (Fi(r), r.mode = Ei, e === ui) {
+              l >>>= 2, h -= 2;
+              break t
+            }
+            break;
+          case 2:
+            r.mode = 16196;
+            break;
+          case 3:
+            t.msg = "invalid block type", r.mode = Ri
+        }
+        l >>>= 2, h -= 2;
+        break;
+      case 16193:
+        for (l >>>= 7 & h, h -= 7 & h; h < 32;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        if ((65535 & l) != (l >>> 16 ^ 65535)) {
+          t.msg = "invalid stored block lengths", r.mode = Ri;
+          break
+        }
+        if (r.length = 65535 & l, l = 0, h = 0, r.mode = Si, e === ui) break t;
+      case Si:
+        r.mode = 16195;
+      case 16195:
+        if (f = r.length, f) {
+          if (f > o && (f = o), f > c && (f = c), 0 === f) break t;
+          n.set(i.subarray(a, a + f), s), o -= f, a += f, c -= f, s += f, r.length -= f;
+          break
+        }
+        r.mode = xi;
+        break;
+      case 16196:
+        for (; h < 14;) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        if (r.nlen = 257 + (31 & l), l >>>= 5, h -= 5, r.ndist = 1 + (31 & l), l >>>= 5, h -= 5, r.ncode = 4 + (15 & l), l >>>= 4, h -= 4, r.nlen > 286 || r.ndist > 30) {
+          t.msg = "too many length or distance symbols", r.mode = Ri;
+          break
+        }
+        r.have = 0, r.mode = 16197;
+      case 16197:
+        for (; r.have < r.ncode;) {
+          for (; h < 3;) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          r.lens[z[r.have++]] = 7 & l, l >>>= 3, h -= 3
+        }
+        for (; r.have < 19;) r.lens[z[r.have++]] = 0;
+        if (r.lencode = r.lendyn, r.lenbits = 7, E = {
+            bits: r.lenbits
+          }, x = li(0, r.lens, 0, 19, r.lencode, 0, r.work, E), r.lenbits = E.bits, x) {
+          t.msg = "invalid code lengths set", r.mode = Ri;
+          break
+        }
+        r.have = 0, r.mode = 16198;
+      case 16198:
+        for (; r.have < r.nlen + r.ndist;) {
+          for (; A = r.lencode[l & (1 << r.lenbits) - 1], g = A >>> 24, w = A >>> 16 & 255, m = 65535 & A, !(g <= h);) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          if (m < 16) l >>>= g, h -= g, r.lens[r.have++] = m;
+          else {
+            if (16 === m) {
+              for (B = g + 2; h < B;) {
+                if (0 === o) break t;
+                o--, l += i[a++] << h, h += 8
+              }
+              if (l >>>= g, h -= g, 0 === r.have) {
+                t.msg = "invalid bit length repeat", r.mode = Ri;
+                break
+              }
+              k = r.lens[r.have - 1], f = 3 + (3 & l), l >>>= 2, h -= 2
+            } else if (17 === m) {
+              for (B = g + 3; h < B;) {
+                if (0 === o) break t;
+                o--, l += i[a++] << h, h += 8
+              }
+              l >>>= g, h -= g, k = 0, f = 3 + (7 & l), l >>>= 3, h -= 3
+            } else {
+              for (B = g + 7; h < B;) {
+                if (0 === o) break t;
+                o--, l += i[a++] << h, h += 8
+              }
+              l >>>= g, h -= g, k = 0, f = 11 + (127 & l), l >>>= 7, h -= 7
+            }
+            if (r.have + f > r.nlen + r.ndist) {
+              t.msg = "invalid bit length repeat", r.mode = Ri;
+              break
+            }
+            for (; f--;) r.lens[r.have++] = k
+          }
+        }
+        if (r.mode === Ri) break;
+        if (0 === r.lens[256]) {
+          t.msg = "invalid code -- missing end-of-block", r.mode = Ri;
+          break
+        }
+        if (r.lenbits = 9, E = {
+            bits: r.lenbits
+          }, x = li(1, r.lens, 0, r.nlen, r.lencode, 0, r.work, E), r.lenbits = E.bits, x) {
+          t.msg = "invalid literal/lengths set", r.mode = Ri;
+          break
+        }
+        if (r.distbits = 6, r.distcode = r.distdyn, E = {
+            bits: r.distbits
+          }, x = li(2, r.lens, r.nlen, r.ndist, r.distcode, 0, r.work, E), r.distbits = E.bits, x) {
+          t.msg = "invalid distances set", r.mode = Ri;
+          break
+        }
+        if (r.mode = Ei, e === ui) break t;
+      case Ei:
+        r.mode = Bi;
+      case Bi:
+        if (o >= 6 && c >= 258) {
+          t.next_out = s, t.avail_out = c, t.next_in = a, t.avail_in = o, r.hold = l, r.bits = h, ii(t, u), s = t.next_out, n = t.output, c = t.avail_out, a = t.next_in, i = t.input, o = t.avail_in, l = r.hold, h = r.bits, r.mode === xi && (r.back = -1);
+          break
+        }
+        for (r.back = 0; A = r.lencode[l & (1 << r.lenbits) - 1], g = A >>> 24, w = A >>> 16 & 255, m = 65535 & A, !(g <= h);) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        if (w && !(240 & w)) {
+          for (b = g, v = w, y = m; A = r.lencode[y + ((l & (1 << b + v) - 1) >> b)], g = A >>> 24, w = A >>> 16 & 255, m = 65535 & A, !(b + g <= h);) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          l >>>= b, h -= b, r.back += b
+        }
+        if (l >>>= g, h -= g, r.back += g, r.length = m, 0 === w) {
+          r.mode = 16205;
+          break
+        }
+        if (32 & w) {
+          r.back = -1, r.mode = xi;
+          break
+        }
+        if (64 & w) {
+          t.msg = "invalid literal/length code", r.mode = Ri;
+          break
+        }
+        r.extra = 15 & w, r.mode = 16201;
+      case 16201:
+        if (r.extra) {
+          for (B = r.extra; h < B;) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          r.length += l & (1 << r.extra) - 1, l >>>= r.extra, h -= r.extra, r.back += r.extra
+        }
+        r.was = r.length, r.mode = 16202;
+      case 16202:
+        for (; A = r.distcode[l & (1 << r.distbits) - 1], g = A >>> 24, w = A >>> 16 & 255, m = 65535 & A, !(g <= h);) {
+          if (0 === o) break t;
+          o--, l += i[a++] << h, h += 8
+        }
+        if (!(240 & w)) {
+          for (b = g, v = w, y = m; A = r.distcode[y + ((l & (1 << b + v) - 1) >> b)], g = A >>> 24, w = A >>> 16 & 255, m = 65535 & A, !(b + g <= h);) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          l >>>= b, h -= b, r.back += b
+        }
+        if (l >>>= g, h -= g, r.back += g, 64 & w) {
+          t.msg = "invalid distance code", r.mode = Ri;
+          break
+        }
+        r.offset = m, r.extra = 15 & w, r.mode = 16203;
+      case 16203:
+        if (r.extra) {
+          for (B = r.extra; h < B;) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          r.offset += l & (1 << r.extra) - 1, l >>>= r.extra, h -= r.extra, r.back += r.extra
+        }
+        if (r.offset > r.dmax) {
+          t.msg = "invalid distance too far back", r.mode = Ri;
+          break
+        }
+        r.mode = 16204;
+      case 16204:
+        if (0 === c) break t;
+        if (f = u - c, r.offset > f) {
+          if (f = r.offset - f, f > r.whave && r.sane) {
+            t.msg = "invalid distance too far back", r.mode = Ri;
+            break
+          }
+          f > r.wnext ? (f -= r.wnext, _ = r.wsize - f) : _ = r.wnext - f, f > r.length && (f = r.length), p = r.window
+        } else p = n, _ = s - r.offset, f = r.length;
+        f > c && (f = c), c -= f, r.length -= f;
+        do {
+          n[s++] = p[_++]
+        } while (--f);
+        0 === r.length && (r.mode = Bi);
+        break;
+      case 16205:
+        if (0 === c) break t;
+        n[s++] = r.length, c--, r.mode = Bi;
+        break;
+      case zi:
+        if (r.wrap) {
+          for (; h < 32;) {
+            if (0 === o) break t;
+            o--, l |= i[a++] << h, h += 8
+          }
+          if (u -= c, t.total_out += u, r.total += u, 4 & r.wrap && u && (t.adler = r.check = r.flags ? Ne(r.check, n, u, s - u) : Oe(r.check, n, u, s - u)), u = c, 4 & r.wrap && (r.flags ? l : Di(l)) !== r.check) {
+            t.msg = "incorrect data check", r.mode = Ri;
+            break
+          }
+          l = 0, h = 0
+        }
+        r.mode = 16207;
+      case 16207:
+        if (r.wrap && r.flags) {
+          for (; h < 32;) {
+            if (0 === o) break t;
+            o--, l += i[a++] << h, h += 8
+          }
+          if (4 & r.wrap && l !== (4294967295 & r.total)) {
+            t.msg = "incorrect length check", r.mode = Ri;
+            break
+          }
+          l = 0, h = 0
+        }
+        r.mode = 16208;
+      case 16208:
+        x = _i;
+        break t;
+      case Ri:
+        x = wi;
+        break t;
+      case 16210:
+        return mi;
+      default:
+        return gi
+    }
+    return t.next_out = s, t.avail_out = c, t.next_in = a, t.avail_in = o, r.hold = l, r.bits = h, (r.wsize || u !== t.avail_out && r.mode < Ri && (r.mode < zi || e !== hi)) && Ii(t, t.output, t.next_out, u - t.avail_out), d -= t.avail_in, u -= t.avail_out, t.total_in += d, t.total_out += u, r.total += u, 4 & r.wrap && u && (t.adler = r.check = r.flags ? Ne(r.check, n, u, t.next_out - u) : Oe(r.check, n, u, t.next_out - u)), t.data_type = r.bits + (r.last ? 64 : 0) + (r.mode === xi ? 128 : 0) + (r.mode === Ei || r.mode === Si ? 256 : 0), (0 === d && 0 === u || e === hi) && x === fi && (x = bi), x
+  },
+  inflateEnd: t => {
+    if (Oi(t)) return gi;
+    let e = t.state;
+    return e.window && (e.window = null), t.state = null, fi
+  },
+  inflateGetHeader: (t, e) => {
+    if (Oi(t)) return gi;
+    const r = t.state;
+    return 2 & r.wrap ? (r.head = e, e.done = !1, fi) : gi
+  },
+  inflateSetDictionary: (t, e) => {
+    const r = e.length;
+    let i, n, a;
+    return Oi(t) ? gi : (i = t.state, 0 !== i.wrap && i.mode !== ki ? gi : i.mode === ki && (n = 1, n = Oe(n, e, r, 0), n !== i.check) ? wi : (a = Ii(t, e, r, r), a ? (i.mode = 16210, mi) : (i.havedict = 1, fi)))
+  },
+  inflateInfo: "pako inflate (from Nodeca project)"
+};
+var Zi = function() {
+  this.text = 0, this.time = 0, this.xflags = 0, this.os = 0, this.extra = null, this.extra_len = 0, this.name = "", this.comment = "", this.hcrc = 0, this.done = !1
+};
+const ji = Object.prototype.toString,
+  {
+    Z_NO_FLUSH: Wi,
+    Z_FINISH: Yi,
+    Z_OK: Gi,
+    Z_STREAM_END: Xi,
+    Z_NEED_DICT: Ki,
+    Z_STREAM_ERROR: Vi,
+    Z_DATA_ERROR: qi,
+    Z_MEM_ERROR: Ji
+  } = Le;
+
+function Qi(t) {
+  this.options = Tr({
+    chunkSize: 65536,
+    windowBits: 15,
+    to: ""
+  }, t || {});
+  const e = this.options;
+  e.raw && e.windowBits >= 0 && e.windowBits < 16 && (e.windowBits = -e.windowBits, 0 === e.windowBits && (e.windowBits = -15)), !(e.windowBits >= 0 && e.windowBits < 16) || t && t.windowBits || (e.windowBits += 32), e.windowBits > 15 && e.windowBits < 48 && (15 & e.windowBits || (e.windowBits |= 15)), this.err = 0, this.msg = "", this.ended = !1, this.chunks = [], this.strm = new $r, this.strm.avail_out = 0;
+  let r = $i.inflateInit2(this.strm, e.windowBits);
+  if (r !== Gi) throw new Error(Te[r]);
+  if (this.header = new Zi, $i.inflateGetHeader(this.strm, this.header), e.dictionary && ("string" == typeof e.dictionary ? e.dictionary = Ur(e.dictionary) : "[object ArrayBuffer]" === ji.call(e.dictionary) && (e.dictionary = new Uint8Array(e.dictionary)), e.raw && (r = $i.inflateSetDictionary(this.strm, e.dictionary), r !== Gi))) throw new Error(Te[r])
+}
+
+function tn(t, e) {
+  const r = new Qi(e);
+  if (r.push(t), r.err) throw r.msg || Te[r.err];
+  return r.result
+}
+Qi.prototype.push = function(t, e) {
+  const r = this.strm,
+    i = this.options.chunkSize,
+    n = this.options.dictionary;
+  let a, s, o;
+  if (this.ended) return !1;
+  for (s = e === ~~e ? e : !0 === e ? Yi : Wi, "[object ArrayBuffer]" === ji.call(t) ? r.input = new Uint8Array(t) : r.input = t, r.next_in = 0, r.avail_in = r.input.length;;) {
+    for (0 === r.avail_out && (r.output = new Uint8Array(i), r.next_out = 0, r.avail_out = i), a = $i.inflate(r, s), a === Ki && n && (a = $i.inflateSetDictionary(r, n), a === Gi ? a = $i.inflate(r, s) : a === qi && (a = Ki)); r.avail_in > 0 && a === Xi && r.state.wrap > 0 && 0 !== t[r.next_in];) $i.inflateReset(r), a = $i.inflate(r, s);
+    switch (a) {
+      case Vi:
+      case qi:
+      case Ki:
+      case Ji:
+        return this.onEnd(a), this.ended = !0, !1
+    }
+    if (o = r.avail_out, r.next_out && (0 === r.avail_out || a === Xi))
+      if ("string" === this.options.to) {
+        let t = Ir(r.output, r.next_out),
+          e = r.next_out - t,
+          n = Fr(r.output, t);
+        r.next_out = e, r.avail_out = i - e, e && r.output.set(r.output.subarray(t, t + e), 0), this.onData(n)
+      } else this.onData(r.output.length === r.next_out ? r.output : r.output.subarray(0, r.next_out));
+    if (a !== Gi || 0 !== o) {
+      if (a === Xi) return a = $i.inflateEnd(this.strm), this.onEnd(a), this.ended = !0, !0;
+      if (0 === r.avail_in) break
+    }
+  }
+  return !0
+}, Qi.prototype.onData = function(t) {
+  this.chunks.push(t)
+}, Qi.prototype.onEnd = function(t) {
+  t === Gi && ("string" === this.options.to ? this.result = this.chunks.join("") : this.result = Lr(this.chunks)), this.chunks = [], this.err = t, this.msg = this.strm.msg
+};
+var en = {
+  Inflate: Qi,
+  inflate: tn,
+  inflateRaw: function(t, e) {
+    return (e = e || {}).raw = !0, tn(t, e)
+  },
+  ungzip: tn
+};
+const {
+  Deflate: rn,
+  deflate: nn,
+  deflateRaw: an,
+  gzip: sn
+} = ei, {
+  Inflate: on,
+  inflate: cn,
+  inflateRaw: ln,
+  ungzip: hn
+} = en;
+var dn = {
+  Deflate: rn,
+  deflate: nn,
+  deflateRaw: an,
+  gzip: sn,
+  Inflate: on,
+  inflate: cn,
+  inflateRaw: ln,
+  ungzip: hn,
+  constants: Le
+};
+const un = Gt.enc.Utf8.parse("e82ckenh8dichen8"),
+  fn = {
+    mode: Gt.mode.ECB,
+    padding: Gt.pad.Pkcs7
+  };
+
+function _n(t) {
+  const e = [];
+  for (let r = 0; r < t.length; r++) e[r >>> 2] |= (255 & t[r]) << 24 - r % 4 * 8;
+  return Gt.lib.WordArray.create(e, t.length)
+}
+
+function pn(t) {
+  const e = new Uint8Array(t.sigBytes);
+  for (let r = 0; r < t.sigBytes; r++) e[r] = t.words[r >>> 2] >>> 24 - r % 4 * 8 & 255;
+  return e
+}
+
+function gn(t) {
+  return t.length >= 2 && 31 === t[0] && 139 === t[1]
+}
+
+function wn(t) {
+  let r, i;
+  if (t instanceof Uint8Array) r = t, i = "Uint8Array";
+  else if (t instanceof ArrayBuffer) r = new Uint8Array(t), i = "ArrayBuffer";
+  else {
+    if ("string" != typeof t) return e.error("[WYY/Crypto] body 类型未知: " + typeof t), null;
+    r = new Uint8Array(t.length);
+    for (let e = 0; e < t.length; e++) r[e] = 255 & t.charCodeAt(e);
+    i = "string"
+  }
+  if (!r.length) return e.error("[WYY/Crypto] body 为空"), null;
+  const n = [],
+    a = function(t, e = 16) {
+      const r = Math.min(t.length, e);
+      let i = "";
+      for (let e = 0; e < r; e++) i += t[e].toString(16).padStart(2, "0"), e < r - 1 && (i += " ");
+      return i
+    }(r);
+  let s = !1;
+  if (gn(r)) try {
+    r = dn.ungzip(r), s = !0
+  } catch (t) {
+    n.push(`http-ungzip: ${t?.message||t}`)
+  }
+  try {
+    const t = pn(Gt.AES.decrypt(Gt.lib.CipherParams.create({
+      ciphertext: _n(r)
+    }), un, fn));
+    if (t.length > 0) {
+      const e = gn(t) ? new TextDecoder("utf-8").decode(dn.ungzip(t)) : new TextDecoder("utf-8").decode(t),
+        r = JSON.parse(e);
+      if (r && "object" == typeof r) return r;
+      n.push("aes: 解出非对象")
+    } else n.push("aes: 解出空字节")
+  } catch (t) {
+    n.push(`aes: ${t?.message||t}`)
+  }
+  try {
+    const t = new TextDecoder("utf-8").decode(r),
+      e = JSON.parse(t);
+    if (e && "object" == typeof e) return e;
+    n.push("plain: 解出非对象")
+  } catch (t) {
+    n.push(`plain: ${t?.message||t}`)
+  }
+  return wn.lastError = `kind=${i} len=${r.length} httpUngzip=${s} head=[${a}] | ${n.join(" | ")}`, e.error(`[WYY/Crypto] 解密失败 ${wn.lastError}`), null
+}
+
+function mn(t) {
+  const e = JSON.stringify(t);
+  return pn(Gt.AES.encrypt(e, un, fn).ciphertext)
+}
+
+function bn(t, e) {
+  for (const r in t) {
+    const i = t[r];
+    t[r] = "object" == typeof i && null !== i ? bn(i, e) : e(r, i)
+  }
+  return t
+}
+
+function vn(t, e) {
+  if ("boolean" == typeof e) return e ? 1 : 0;
+  if ("string" == typeof e) switch (e) {
+    case "true":
+      return 1;
+    case "false":
+      return 0;
+    case "[]":
+      return [];
+    default:
+      return /^\d+$/.test(r = e) && (r = Number.parseInt(r, 10)), r
+  }
+  var r;
+  return e
+}
+
+function yn(t, e) {
+  if (null == t || "" === t) return e;
+  const r = vn(0, t);
+  return "number" == typeof r && Number.isFinite(r) ? r : e
+}
+
+function kn(t) {
+  e.debug("☑️ setENV");
+  const i = s?.LogLevel ?? a.getItem("wyy_LogLevel", null);
+  i && (e.logLevel = i);
+  const n = function(t, e) {
+      const r = {};
+      for (const i of Object.keys(t)) {
+        const n = e?.[i];
+        null != n && "" !== n && ("string" == typeof n && n === `{${i}}` || ("string" != typeof t[i] || "0" !== n && 0 !== n) && (r[i] = n))
+      }
+      return r
+    }(t, s || {}),
+    o = function(t) {
+      const e = {};
+      for (const r of Object.keys(t)) {
+        const i = a.getItem(`wyy_${r}`, null);
+        null !== i && "" !== i && ("string" == typeof t[r] && "0" === i || (e[r] = i))
+      }
+      return e
+    }(t);
+  let c;
+  switch (s?.Storage) {
+    case "Argument":
+    case "$argument":
+      c = r.merge({}, t, o, n);
+      break;
+    case "BoxJs":
+    case "boxjs":
+    case "PersistentStore":
+    case "$persistentStore":
+      c = r.merge({}, t, o);
+      break;
+    case "database":
+      c = {
+        ...t
+      };
+      break;
+    default:
+      c = r.merge({}, t, n, o)
+  }
+  return bn(c, vn), e.debug(`[WYY/setENV] $argument override: ${JSON.stringify(n)}`), e.debug(`[WYY/setENV] BoxJS override: ${JSON.stringify(o)}`), e.debug(`[WYY/setENV] Settings: ${JSON.stringify(c)}`), e.debug("✅ setENV"), c
+}
+const xn = 4092599349e3;
+
+function An(t, e) {
+  if (t) {
+    for (const r of ["musicPackage", "associator", "voiceBookVip", "albumVip", "familyVip"]) t[r] && (t[r].expireTime = xn, t[r].vipLevel = e);
+    t.redplus = {
+      vipCode: 300,
+      expireTime: xn,
+      iconUrl: null,
+      dynamicIconUrl: null,
+      vipLevel: e,
+      isSignDeduct: !1,
+      isSignIap: !1,
+      isSignIapDeduct: !1,
+      isSign: !1
+    }, t.redVipLevel && (t.redVipLevel = e), void 0 !== t.redVipAnnualCount && (t.redVipAnnualCount = 10)
+  }
+}
+const Sn = {
+  MY: "漫游",
+  DT: "笔记",
+  FX: "发现",
+  GZ: "关注",
+  SOU: "搜索"
+};
+const En = {
+  PRGG: "PAGE_RECOMMEND_GREETING",
+  PRDRD: "PAGE_RECOMMEND_DAILY_RECOMMEND",
+  PRSCVPT: "PAGE_RECOMMEND_SPECIAL_CLOUD_VILLAGE_PLAYLIST",
+  PRST: "PAGE_RECOMMEND_SHORTCUT",
+  HMPR: "HOMEPAGE_MUSIC_PARTNER",
+  PRRR: "PAGE_RECOMMEND_RADAR",
+  PRRK: "PAGE_RECOMMEND_RANK",
+  PRMST: "PAGE_RECOMMEND_MY_SHEET",
+  PRCN: "PAGE_RECOMMEND_COMBINATION"
+};
+
+function Bn(t) {
+  for (const e of t ?? []) e.summary && (e.summary = ""), e.extraMap && (e.extraMap = {}), e.trp_id && (e.trp_id = ""), e.log && (e.log = {}), e.icon && (e.icon = ""), e.actionUrl && (e.actionUrl = ""), e.s_ctrp && (e.s_ctrp = ""), e.resourceType && (e.resourceType = "")
+}
+
+function zn(t) {
+  return Object.keys(En).filter(e => 1 === t[e]).map(t => En[t])
+}
+
+function Rn(t) {
+  if (0 === t.settings.VipEnabled) return t.$response
+}
+
+function Dn(t, e) {
+  const r = Rn(e);
+  if (r) return r;
+  An(t.data, e.vipLv)
+}
+const Cn = {
+  "/batch": function(t, {
+    settings: e,
+    vipLv: r
+  }) {
+    const i = (e, r = {}) => {
+      t[e]?.data && (t[e].data = r)
+    };
+    i("/api/comment/tips/v2/get", {
+      count: 0,
+      offset: 0,
+      records: []
+    }), i("/api/social/event/bff/ad/resources"), i("/api/ad/get", {
+      code: 200,
+      ads: {}
+    });
+    const n = "/api/music-vip-membership/client/vip/info";
+    t[n]?.data && 0 !== e.VipEnabled && An(t[n].data, r);
+    for (const e of t["/api/v2/resource/comments"]?.data?.comments ?? []) !1 === e.user?.followed && (e.user.followed = !0), e.user && (e.user.vipRights = null, e.user.avatarDetail = null), e.userBizLevels = null, e.pendantData = null, e.tag && (e.tag.extDatas = [], e.tag.contentPicDatas = null);
+    const a = "/api/comment/feed/inserted/resources";
+    t[a]?.data && (t[a].data = {}, t[a].trp?.rules && (t[a].trp.rules = []));
+    const s = "/api/event/rcmd/topic/list";
+    t[s]?.data?.topicList && (t[s].data.topicList = []);
+    const o = "/api/platform/song/bff/grading/song/order/entrance";
+    t[o]?.data?.songOrderEntrance && (t[o].data.songOrderEntrance = {})
+  },
+  "/v2/resource/comment/floor/get": function(t) {
+    t.data?.ownerComment?.user && (t.data.ownerComment.user.vipRights = null, t.data.ownerComment.user.avatarDetail = {}, t.data.ownerComment.pendantData = null);
+    for (const e of t.data?.comments ?? []) !1 === e.user?.followed && (e.user.followed = !0), e.user && (e.user.vipRights = null, e.user.avatarDetail = null), e.userBizLevels = null, e.pendantData = null, e.tag && (e.tag.extDatas = [], e.tag.contentPicDatas = null)
+  },
+  "/music-vip-membership/client/vip/info": Dn,
+  "/music-vip-membership/front/vip/info": Dn,
+  "/vip-center-bff/float/data": function(t, e) {
+    const r = Rn(e);
+    if (r) return r;
+    t.data?.vipInfo && An(t.data.vipInfo, e.vipLv), t.data?.cashierData && (t.data.cashierData = {
+      isNotify: !1,
+      link: "",
+      cashierTab: null
+    }), t.data?.popupData && (t.data.popupData = null), t.data?.floatTip && (t.data.floatTip = null)
+  },
+  "/vip-center-bff/card/entry/list": function(t, e) {
+    const r = Rn(e);
+    if (r) return r;
+    if (Array.isArray(t.data))
+      for (const r of t.data) "level" === r.type && (r.level = e.vipLv, r.value = yn(e.settings.GrowthValue, 99999))
+  },
+  "/vipnewcenter/app/resource/newaccountpage": function(t, e) {
+    const r = Rn(e);
+    if (r) return r;
+    t.data?.mainTitle && (t.data.mainTitle.vipCurrLevel = e.vipLv, t.data.mainTitle.imgUrl = "", t.data.mainTitle.jumpUrl = "", t.data.mainTitle.reachMaxLevel = !0), t.data?.subTitle && (t.data.subTitle.carousels = []), t.data && (t.data.buttonTitle = {})
+  },
+  "/vipactivity/app/cashier/setting/get": function(t) {
+    t.data?.cashierTabPopup && (t.data.cashierTabPopup = {})
+  },
+  "/link/position/show/resource": function(t) {
+    "MyPageBar" === t.data?.crossPlatformResource?.positionCode && (t.data.crossPlatformResource = {})
+  },
+  "/user/follow/users/mixed/get/v2": function(t) {
+    for (const e of t.data?.records ?? []) null === e.mutualFollowDay && (e.showContent = {
+      message: "💢他/她,未关注你",
+      time: 1e12,
+      active: !0,
+      boxContent: {}
+    })
+  },
+  "/song/play/more/list/v2": function(t) {
+    const e = t.data?.bottomItem?.itemNodeList?.[0];
+    if (!Array.isArray(e)) return;
+    const r = e.find(t => "effect" === t.type),
+      i = r ? e.indexOf(r) : -1; - 1 !== i && (e.splice(i, 1), e.unshift(r))
+  },
+  "/link/home/framework/tab": function(t, {
+    settings: r
+  }) {
+    e.debug(`[WYY/bottomTab] settings: ${JSON.stringify({FX:r.FX,MY:r.MY,DT:r.DT,GZ:r.GZ,SOU:r.SOU,SY_NAME:r.SY_NAME,WD_NAME:r.WD_NAME,MY_NAME:r.MY_NAME,DT_NAME:r.DT_NAME,FX_NAME:r.FX_NAME})}`), e.debug(`[WYY/bottomTab] titles: ${JSON.stringify((t.data?.commonResourceList??[]).map(t=>t.title))}`);
+    const i = Object.keys(Sn).filter(t => 1 === r[t]).map(t => Sn[t]);
+    if (!t.data?.commonResourceList) return;
+    const n = t.data.commonResourceList.filter(t => !i.includes(t.title));
+    t.data.commonResourceList = n.length > 0 ? n : t.data.commonResourceList.slice(0, 1);
+    for (const e of t.data.commonResourceList) "首页" === e.title && r.SY_NAME && (e.title = r.SY_NAME), "我的" === e.title && r.WD_NAME && (e.title = r.WD_NAME), "漫游" === e.title && r.MY_NAME && (e.title = r.MY_NAME), "笔记" === e.title && r.DT_NAME && (e.title = r.DT_NAME), "发现" === e.title && (r.FX_NAME && (e.title = r.FX_NAME), e.subCommonResourceList && (e.subCommonResourceList = e.subCommonResourceList.filter(t => "直播" !== t.title)))
+  },
+  "/link/home/framework/top/tab": function(t, {
+    settings: e
+  }) {
+    if (t.data?.commonResourceList) {
+      const r = 1 === e.AIXG,
+        i = 1 === e.HDTAB;
+      t.data.commonResourceList = t.data.commonResourceList.filter(t => !("ai-generate-song" === t.resCode && !r) && !("musicTopTabIntervene" === t.trp_type && !i))
+    }
+    t.data?.adminList && (t.data.adminList = [])
+  },
+  "/homepage/block/page": function(t) {
+    if (Array.isArray(t.data?.blocks))
+      for (const e of t.data.blocks)
+        if ("BANNER" === e.showType && e.extInfo?.banners) {
+          e.extInfo.banners = e.extInfo.banners.filter(t => !["活动", "广告"].includes(t.typeTitle));
+          break
+        }
+  },
+  "/link/page/discovery/resource/show": function(t) {
+    if (t.data?.blockCodeOrderList) try {
+      t.data.blockCodeOrderList = JSON.stringify(JSON.parse(t.data.blockCodeOrderList).filter(t => "PAGE_DISCOVERY_BANNER" !== t))
+    } catch {}
+    Array.isArray(t.data?.blocks) && (t.data.blocks = t.data.blocks.filter(t => "PAGE_DISCOVERY_BANNER" !== t.bizCode))
+  },
+  "/link/page/rcmd/resource/show": function(t, {
+    settings: e
+  }) {
+    const r = zn(e);
+    if (t.data?.blocks) {
+      t.data.blocks = t.data.blocks.filter(t => r.includes(t.bizCode));
+      const e = t.data.blocks.find(t => "PAGE_RECOMMEND_GREETING" === t.bizCode);
+      if (e?.dslData)
+        for (const t of Object.values(e.dslData)) Bn(t.commonResourceList)
+    }
+    if (t.data?.blockCodeOrderList) try {
+      t.data.blockCodeOrderList = JSON.stringify(JSON.parse(t.data.blockCodeOrderList).filter(t => r.includes(t)))
+    } catch {}
+  },
+  "/link/page/rcmd/block/resource/multi/refresh": function(t, {
+    settings: e
+  }) {
+    if (!Array.isArray(t.data)) return;
+    const r = zn(e);
+    t.data = t.data.filter(t => r.includes(t.blockCode));
+    const i = t.data.find(t => "PAGE_RECOMMEND_GREETING" === t.blockCode);
+    if (i?.block?.dslData)
+      for (const t of Object.values(i.block.dslData)) Bn(t.commonResourceList)
+  }
+};
+(async () => {
+  $response = await async function(r, i) {
+    if (!r?.url || !i) return i;
+    const n = "Quantumult X" === t ? new Uint8Array(i.bodyBytes ?? []) : i.body ?? new Uint8Array;
+    if (!n.length) return i;
+    const a = function(t) {
+      const e = t.match(/(?:^https?:\/\/[^\/]+)\/(?:e?api)(\/[a-z0-9-/]+)(\?.*)?/);
+      return e ? e[1] : null
+    }(r.url);
+    if (!a) return i;
+    const s = Cn[a];
+    if (!s) return i;
+    const c = wn(n);
+    if (!c) return e.error(`[WYY] 解密失败: ${a} | ${wn.lastError??"无诊断信息"}`), i;
+    const l = kn(o),
+      h = {
+        settings: l,
+        vipLv: yn(l.VipLevel, 7),
+        $request: r,
+        $response: i
+      };
+    e.debug(`[WYY] ${a}`);
+    try {
+      return s(c, h) || {
+        ...i,
+        body: mn(c)
+      }
+    } catch (t) {
+      return e.error(`[WYY] 处理 ${a} 异常: ${t?.message||t}`), i
+    }
+  }($request, $response)
+})().catch(t => e.error(`[WYY] 脚本异常: ${t?.message||t}`)).finally(() => {
+  ! function(i = {}) {
+    switch (t) {
+      case "Surge":
+        i.policy && r.set(i, "headers.X-Surge-Policy", i.policy), e.log("🚩 执行结束!", `🕛 ${(new Date).getTime()/1e3-$script.startTime} 秒`), $done(i);
+        break;
+      case "Loon":
+        i.policy && (i.node = i.policy), e.log("🚩 执行结束!", `🕛 ${(new Date-$script.startTime)/1e3} 秒`), $done(i);
+        break;
+      case "Stash":
+        i.policy && r.set(i, "headers.X-Stash-Selected-Proxy", encodeURI(i.policy)), e.log("🚩 执行结束!", `🕛 ${(new Date-$script.startTime)/1e3} 秒`), $done(i);
+        break;
+      case "Egern":
+      case "Shadowrocket":
+        e.log("🚩 执行结束!"), $done(i);
+        break;
+      case "Quantumult X":
+        switch (i.policy && r.set(i, "opts.policy", i.policy), typeof(i = r.pick(i, ["status", "url", "headers", "body", "bodyBytes"])).status) {
+          case "number":
+            i.status = `HTTP/1.1 ${i.status} ${n[i.status]}`;
+            break;
+          case "string":
+          case "undefined":
+            break;
+          default:
+            throw new TypeError(`${Function.name}: 参数类型错误, status 必须为数字或字符串`)
+        }
+        i.body instanceof ArrayBuffer ? (i.bodyBytes = i.body, i.body = void 0) : ArrayBuffer.isView(i.body) ? (i.bodyBytes = i.body.buffer.slice(i.body.byteOffset, i.body.byteLength + i.body.byteOffset), i.body = void 0) : i.body && (i.bodyBytes = void 0), e.log("🚩 执行结束!"), $done(i);
+        break;
+      case "Worker":
+      default:
+        e.log("🚩 执行结束!");
+        break;
+      case "Node.js":
+        e.log("🚩 执行结束!"), process.exit(1)
+    }
+  }($response ?? {})
+});
```
</details>

**weibo.js**（新增） · +1615 / -0

<details>
<summary>展开差异（+1615 / -0）</summary>

```diff
@@ -0,0 +1,1615 @@
+// 2026-06-20 09:45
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
+          let newII = [];
+          for (let i of item.items) {
+            removeAvatar(i?.data); // 背景卡片
+            removeVoteInfo(i?.data); // 投票窗口
+            if (i?.data?.itemid === "" && i?.data?.card_type === "22") {
+              // 商家卡片
+              continue;
+            } else if (i?.data?.itemid === "Square_HotHuati" && i?.data?.card_type === 17) {
+              // 热门话题
+              continue;
+            } else if (i?.data?.title === "品牌话题" && i?.data?.card_type === 101) {
+              // 品牌话题
+              continue;
+            }
+            newII.push(i);
+          }
+          item.items = newII;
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
+            if ([19, 22, 101, 118, 206, 208, 217, 236, 249, 261].includes(item?.data?.card_type)) {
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
+                  if ([101, 118, 182, 192, 217, 247, 264].includes(ii?.data?.card_type)) {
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
+                    if ([19, 22, 101, 118, 206, 208, 217, 236, 249, 261].includes(item?.data?.card_type)) {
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
+                          // 101信息流热搜卡片 118横版广告图片 182热议话题 192横版好看视频 217错过了热词 247横版视频广告 264微博趋势
+                          if ([101, 118, 182, 192, 217, 247, 264].includes(ii?.data?.card_type)) {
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
+            if ([19, 22, 101, 118, 206, 208, 217, 236, 249, 261].includes(item?.data?.card_type)) {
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
+  if (item?.action_button_icon_dic) {
+    delete item.action_button_icon_dic; // 评论红包图标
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
+  if (item?.icons_material) {
+    delete item.icons_material; // 评论红包图标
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

**xiaohongshu.js**（新增） · +605 / -0

<details>
<summary>展开差异（+605 / -0）</summary>

```diff
@@ -0,0 +1,605 @@
+// 2026-06-15 15:20
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/v1/interaction/comment/video/download")) {
+  // 评论区实况照片去水印
+  let commitsCache = JSON.parse($persistentStore.read("redBookCommentLivePhoto")); // 读取持久化存储
+  if (commitsCache && commitsCache?.livePhotos?.length > 0 && obj?.data?.video) {
+    for (const item of commitsCache.livePhotos) {
+      if (item?.commentLivePhotoId === obj?.data?.video?.video_id) {
+        obj.data.video.video_url = item.commentLivePhotoUrl;
+        break;
+      }
+    }
+  }
+  // 评论区视频去水印
+  let commentVideosCache = JSON.parse($persistentStore.read("redBookCommentVideos"));
+  if (commentVideosCache && commentVideosCache?.videos?.length > 0 && obj?.data?.video) {
+    const videoId = obj?.data?.video?.video_id;
+    for (const item of commentVideosCache.videos) {
+      if (item?.commentVideoId === videoId) {
+        obj.data.video.video_url = item.commentVideoUrl;
+        break;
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
+      // 复制权限
+      const options = item.note_text_press_options;
+      if (Array.isArray(options)) {
+        const hasCopy = options.some((item) => item.key === "copy");
+        if (!hasCopy) {
+          options.push({
+            key: "copy",
+            extra: ""
+          });
+        }
+      }
+      // 处理帖子引用的标签
+      if (item?.hash_tag) {
+        item.hash_tag = item.hash_tag.filter((tag) => tag.type !== "interact_vote");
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
+              i?.live_photo_file_id !== "" &&
+              i?.live_photo?.media?.video_id !== "" &&
+              i?.live_photo?.media?.stream?.h265?.[0]?.master_url !== ""
+            ) {
+              let myData = {
+                noteLivePhotoFileId: i.live_photo_file_id,
+                noteLivePhotoId: i.live_photo.media.video_id,
+                noteLivePhotoUrl: i.live_photo.media.stream.h265[0].master_url
+              };
+              newDatas.push(myData);
+            }
+            $persistentStore.write(JSON.stringify(newDatas), "redBookLivePhoto"); // 写入持久化存储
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
+          if (itemB?.noteLivePhotoFileId === itemA?.file_id && itemA?.url !== "") {
+            itemA.url = itemA.url.replace(/^https?:\/\/.*\.mp4(\?[^"]*)?/g, itemB.noteLivePhotoUrl);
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
+      // 提取最佳视频流 (修复逻辑：分辨率相同优先选码率高的)
+      const h265List = item?.video_info_v2?.media?.stream?.h265 || [];
+      const h264List = item?.video_info_v2?.media?.stream?.h264 || [];
+      const selectedStream = selectBestStream(h265List, h264List);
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
+            url: selectedStream.master_url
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
+  // 评论列表处理
+  replaceRedIdWithFmz200(obj.data); // 评论ID格式转换
+  let commentLivePhotos = [];
+  let commentVideos = [];
+  let note_id = "";
+  if (obj?.data?.comments?.length > 0) {
+    note_id = obj.data.comments[0].note_id;
+    for (const comment of obj.data.comments) {
+      // comment_type: 0-文字，2-图片/live，3-表情包，5-视频
+      fixCommentType(comment);
+      extractLivePhotos(comment.pictures, livePhotos, comment.id);
+      // 子评论处理
+      if (comment.sub_comments?.length > 0) {
+        for (const sub_comment of comment.sub_comments) {
+          fixCommentType(sub_comment);
+          extractLivePhotos(sub_comment.pictures, livePhotos, comment.id, "_sub");
+        }
+      }
+      // 实况照片处理
+      if (comment?.pictures?.length > 0) {
+        for (const picture of comment.pictures) {
+          if (picture?.video_id) {
+            const picObj = JSON.parse(picture.video_info);
+            if (picObj?.stream?.h265?.[0]?.master_url) {
+              const videoData = {
+                commentLivePhotoId: picture.video_id,
+                commentLivePhotoUrl: picObj.stream.h265[0].master_url
+              };
+              commentLivePhotos.push(videoData);
+            }
+          }
+        }
+      }
+      // 评论视频处理
+      if (comment?.videos?.length > 0) {
+        for (const video of comment.videos) {
+          if (video?.video_id && video?.video_info) {
+            try {
+              const videoObj = JSON.parse(video.video_info);
+              // 选择最佳画质
+              const streams = selectBestStream(videoObj?.stream?.h265, videoObj?.stream?.h264);
+              if (streams?.master_url) {
+                commentVideos.push({
+                  commentVideoId: video.video_id,
+                  commentVideoUrl: streams.master_url,
+                  commentId: comment.id,
+                  noteId: note_id,
+                  width: streams.width,
+                  height: streams.height,
+                  bitrate: streams.video_bitrate,
+                  hdr: streams.hdr_type === 1
+                });
+              }
+            } catch (e) {}
+          }
+        }
+      }
+      // 子评论处理
+      if (comment?.sub_comments?.length > 0) {
+        for (const sub_comment of comment.sub_comments) {
+          if (sub_comment?.comment_type === 3) {
+            sub_comment.comment_type = 2;
+          }
+          if (sub_comment?.media_source_type === 1) {
+            sub_comment.media_source_type = 0;
+          }
+          if (sub_comment?.pictures?.length > 0) {
+            for (const picture of sub_comment.pictures) {
+              if (picture?.video_id) {
+                const picObj = JSON.parse(picture.video_info);
+                if (picObj?.stream?.h265?.[0]?.master_url) {
+                  const videoData = {
+                    commentLivePhotoId: picture.video_id,
+                    commentLivePhotoUrl: picObj.stream.h265[0].master_url
+                  };
+                  commentLivePhotos.push(videoData);
+                }
+              }
+            }
+          }
+          // 子评论视频处理
+          if (sub_comment?.videos?.length > 0) {
+            for (const video of sub_comment.videos) {
+              if (video?.video_id && video?.video_info) {
+                try {
+                  const videoObj = JSON.parse(video.video_info);
+                  const streams = videoObj?.stream?.h265;
+                  if (streams?.length > 0) {
+                    const bestStream = selectBestStream(streams);
+                    if (bestStream?.master_url) {
+                      commentVideos.push({
+                        commentVideoId: video.video_id,
+                        commentVideoUrl: bestStream.master_url,
+                        commentId: sub_comment.id,
+                        noteId: note_id,
+                        width: bestStream.width,
+                        height: bestStream.height,
+                        bitrate: bestStream.video_bitrate,
+                        hdr: bestStream.hdr_type === 1
+                      });
+                    }
+                  }
+                } catch (e) {}
+              }
+            }
+          }
+        }
+      }
+    }
+  }
+  // 存储评论实况照片
+  if (commentLivePhotos.length > 0) {
+    let commitsCache = JSON.parse($persistentStore.read("redBookCommentLivePhoto"));
+    if (commitsCache?.noteId === note_id) {
+      commitsCache = {
+        noteId: note_id,
+        livePhotos: deduplicateCommentLivePhotos([...commitsCache.livePhotos, ...commentLivePhotos])
+      };
+    } else {
+      commitsCache = {
+        noteId: note_id,
+        livePhotos: deduplicateCommentLivePhotos(commentLivePhotos)
+      };
+    }
+    $persistentStore.write(JSON.stringify(commitsCache), "redBookCommentLivePhoto"); // 评论区实况照片 写入持久化存储
+  }
+  // 存储评论视频信息
+  if (commentVideos.length > 0) {
+    commentVideos = deduplicateCommentVideos(commentVideos);
+    let videosCache = JSON.parse($persistentStore.read("redBookCommentVideos"));
+    videosCache = {
+      noteId: note_id,
+      videos: commentVideos
+    };
+    $persistentStore.write(JSON.stringify(videosCache), "redBookCommentVideos");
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
+// 评论ID转换函数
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
+
+// 实况照片去重函数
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
+// 评论实况照片去重函数
+function deduplicateCommentLivePhotos(livePhotos) {
+  const seen = new Map();
+  return livePhotos.filter((item) => {
+    if (seen.has(item.commentLivePhotoId)) {
+      return false;
+    }
+    seen.set(item.commentLivePhotoId, true);
+    return true;
+  });
+}
+
+// 评论视频去重函数
+function deduplicateCommentVideos(videos) {
+  const seen = new Map();
+  return videos.filter((item) => {
+    if (seen.has(item.commentVideoId)) {
+      return false;
+    }
+    seen.set(item.commentVideoId, true);
+    return true;
+  });
+}
+
+/**
+ * 从流列表中选择最佳流（优先 H265，降级 H264）
+ * @param {Array} h265List - H265 流列表
+ * @param {Array} h264List - H264 流列表
+ * @returns {Object|null} - 选中的流对象或 null
+ */
+function selectBestStream(h265List, h264List) {
+  // 排序函数：优先分辨率面积，其次平均码率
+  const sortStream = (a, b) => {
+    const resA = (a.width || 0) * (a.height || 0);
+    const resB = (b.width || 0) * (b.height || 0);
+    if (resB !== resA) return resB - resA;
+    return (b.avg_bitrate || 0) - (a.avg_bitrate || 0);
+  };
+
+  const selectFromList = (list) => {
+    if (!Array.isArray(list) || list.length === 0) return null;
+    const sorted = list.filter((v) => !!v.master_url).sort(sortStream);
+    return sorted.length > 0 ? sorted[0] : null;
+  };
+
+  return selectFromList(h265List) || selectFromList(h264List);
+}
+
+/**
+ * 修复评论类型（3->2, 1->0）
+ * @param {Object} comment - 评论对象
+ */
+function fixCommentType(comment) {
+  if (comment.comment_type === 3) {
+    comment.comment_type = 2;
+    console.log(`修改评论类型：3->2`);
+  }
+  if (comment.media_source_type === 1) {
+    comment.media_source_type = 0;
+    console.log(`修改媒体类型：1->0`);
+  }
+}
+
+/**
+ * 从图片列表中提取live照片
+ * @param {Array} pictures - 图片列表
+ * @param {Array} livePhotos - live照片数组（会被修改）
+ * @param {string} commentId - 评论ID（用于日志）
+ * @param {string} prefix - 日志前缀
+ */
+function extractLivePhotos(pictures, livePhotos, commentId, prefix = "") {
+  if (!pictures?.length > 0) return;
+  console.log(`${prefix}comment_id: ` + commentId);
+  for (const picture of pictures) {
+    if (picture.video_id) {
+      const picObj = JSON.parse(picture.video_info);
+      const bestStream = selectBestStream(picObj.stream?.h265, picObj.stream?.h264);
+      if (bestStream?.master_url) {
+        console.log(`${prefix}video_id：` + picture.video_id);
+        livePhotos.push({
+          videId: picture.video_id,
+          videoUrl: bestStream.master_url
+        });
+      }
+    }
+  }
+}
```
</details>

**zhihu.js**（新增） · +217 / -0

<details>
<summary>展开差异（+217 / -0）</summary>

```diff
@@ -0,0 +1,217 @@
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
+    obj.selected_sections = obj.selected_sections.filter((i) => ["recommend", "section"].includes(i?.tab_type));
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
+    obj.tab_list = obj.tab_list.filter((i) => ["follow", "hot", "recommend"].includes(i?.tab_type));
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

**pornhub.js**（新增） · +446 / -0

<details>
<summary>展开差异（+446 / -0）</summary>

```diff
@@ -0,0 +1,446 @@
+// 2026-11-02 14:25
+// Pornhub 去推广/广告 + 去年龄门（Loon http-response 脚本，独立版）
+// 按 home.html（首页）+ play.html（播放页）两份实测结构编写
+// 注意：广告容器的类名前缀会轮换（首页 rdisc5*、播放页 yv3wl*），不能认前缀——2e~2h 全部按结构（ins.adsbytrafficjunky 为首子元素）删
+// 做法与 myblockads 一致：正则删节点 + 掐掉触发脚本，不靠 CSS 硬压（站点内联样式特异性会压过 display:none）
+// 不写 accessAgeDisclaimerPH cookie——那等于替站点记下「已确认」，本脚本只是不让弹窗和模糊出现
+
+const url = $request.url;
+const isHtml = /^\s*<!DOCTYPE html>/i.test($response.body);
+// 整页广告插页 /interstitial?viewkey=X：本身就是广告落地页，不做任何处理、直接换成跳回该视频页的响应（与 2q 配套）
+const interMatch = url.match(/^https:\/\/cn\.pornhub\.com\/interstitial\?[^#]*\bviewkey=([A-Za-z0-9]+)/i);
+const interTarget = interMatch ? "https://cn.pornhub.com/view_video.php?viewkey=" + interMatch[1] : "";
+
+if (interTarget) {
+  $done({
+    body: '<!DOCTYPE html><html><head><meta charset="utf-8">' +
+      '<meta http-equiv="refresh" content="0;url=' + interTarget + '">' +
+      "<script>location.replace(" + JSON.stringify(interTarget) + ")</script>" +
+      "</head><body></body></html>",
+  });
+} else if (isHtml && /^https:\/\/cn\.pornhub\.com\//i.test(url)) {
+  let body = $response.body;
+
+  // ============ 0. 异步 CSS 转渲染阻塞（2026-11-02 修「出画约 1 秒样式错乱」） ============
+  // 机制（home/play 两样本 head 实查）：关键 CSS（main.css 等）本就是普通 stylesheet、渲染阻塞，没问题；
+  // 但另有 5 条被站点故意写成异步加载——media="print"/"none" 先让浏览器低优先级拿文件、onload 再把 media 切回 'all' 才生效：
+  // 首页 subscription-carousel / recommended-carousel / main-non-critical / modals_commons / premium-modals，播放页同构 5 条。
+  // 它们冷缓存下比首绘晚到约 1 秒，生效瞬间整页重排，就是看到的错乱；此前「CSS 走代理链路晚到」的判断到此钉死到这 5 条。
+  // 修法：认准「stylesheet + media 为 print/none + onload 是 media 切 'all'」这组异步签名，把 media 与 onload 两个属性摘掉，
+  // 让它们变回普通渲染阻塞样式表——浏览器等齐了才首绘，错乱在源头消失。它们在 head 解析期已被预加载扫描并行拉取，
+  // 代价只是首绘等最慢的一条到齐（与原先「先出画再错乱 1 秒」总时长相当，白屏可能略显长，但出画即成品）。
+  // 守卫：三个签名缺一不动；<noscript> 里的普通备份 link 无 media/onload、不受影响；JS 后加载的 pornhubX.css 不是 link 标签、不在这步范围。
+  body = body.replace(/<link\b[^>]*\brel="stylesheet"[^>]*>/g, (tag) => {
+    if (!/\bmedia="(?:print|none)"/.test(tag)) return tag;
+    if (!/\bonload="this\.(?:onload=null;this\.)?media='all'"/.test(tag)) return tag;
+    return tag
+      .replace(/\s*\bmedia="(?:print|none)"/, "")
+      .replace(/\s*\bonload="[^"]*"/, "");
+  });
+
+  // ============ 1. 年龄门 + 全页模糊 ============
+  body = body
+    // 1a. 删 <head> 里两段模糊样式：body.blurredAVModal{filter:blur(25px);opacity:.6}
+    //     以及 #ageDisclaimerOverlay 的 backdrop-filter + .is-blurred 下图片/视频的 blur
+    .replace(/<style>body\.blurredAVModal\{[^<]*?<\/style>/g, "")
+    .replace(
+      /<style>\s*#ageDisclaimerOverlay,#ageVerificationOverlay\{[\s\S]*?<\/style>/g,
+      ""
+    )
+    // 1b. <body> 标签去掉 blurredAVModal / is-blurred 类（服务端下发的初始模糊）
+    .replace(/<body\b[^>]*>/g, (tag) =>
+      tag.replace(/\s*\bblurredAVModal\b/g, "").replace(/\s*\bis-blurred\b/g, "")
+    )
+    // 1c. 删年龄弹窗的遮罩层（空 div）与弹窗本体
+    //     弹窗本体以其后紧跟的 avModalContent 数据脚本为锚：非贪婪到第一处「</div></div> + 该脚本」才是弹窗收尾，内部同类闭合不会误伤
+    .replace(/<div id="ageDisclaimerOverlay"[^>]*><\/div>/g, "")
+    .replace(
+      /<div id="js-ageDisclaimerModal"[\s\S]*?<\/div>\s*<\/div>\s*(?=<script>\s*var avModalContent)/g,
+      ""
+    )
+    // 1d. 掐掉弹窗的唯一调用点 initModal();（全页仅一处，函数定义是 initModal() { 不带分号、不会误伤）
+    //     万一 1c 因上游改版没删干净，MG_Modal 也不会被打开；其余函数（addClogCookieBanner 等）被别处 onclick 引用，故整段脚本保留不动
+    .replace(/\binitModal\(\);/, "/* initModal disabled */");
+
+  // ============ 2. 推广 / 广告（首页 + 播放页） ============
+  let navRemoved = false; // 2d 真删掉顶部付费标签行时置真，第 3 节据此给 #mobileContainer 补顶栏留位（见彼处注释）
+  // 广告样式块里登记过的轮换类名集合（供 2h 判空壳、是 2p 的识别逻辑前置）：认含 .ad-link 的 <style> 块，
+  // 抽其中以 aa/ab/ad 结尾的选择器类名。轮换类名不保证含数字（见 2h 注释的纯字母漏网案例），数字判据之外以此名单为准。
+  const adBlockClasses = new Set();
+  body.replace(/<style[^>]*>([\s\S]*?)<\/style>/g, (m, css) => {
+    if (/\.ad-link\b/.test(css)) {
+      css.replace(/\.([a-z0-9]+a[abd])(?=[\s.{,:])/g, (mm, cls) => {
+        adBlockClasses.add(cls);
+        return mm;
+      });
+    }
+    return m;
+  });
+  body = body
+    // 2a. 掐 TrafficJunky 预加载脚本（var tjPreloadAds = JSON.parse(...) + TJ_ADS_TAKEOVER，负责批量拉 /_xa/ads_batch）
+    .replace(/<script\b[^>]*>\s*var tjPreloadAds =[\s\S]*?<\/script>/g, "")
+    // 2b. 掐 TrafficJunky 加载器脚本（同一段里同时拉 embeddedads 与 popunder 两个外部脚本）
+    //     这是「点视频、播放页打开前先弹一个广告页」的源头：popunder.min.js 靠它注入，删它则全站（含播放页自身）不再武装弹窗
+    .replace(/<script\b[^>]*>\s*var tjEmbeddedAdsDuration =[\s\S]*?<\/script>/g, "")
+    // 2c. 删其余直引 trafficjunky 的外部脚本（如 media.trafficjunky.net 的 abp 探测）
+    .replace(/<script\b[^>]*\bsrc="[^"]*trafficjunky[^"]*"[^>]*>\s*<\/script>/g, "")
+    // 2d. 顶部付费标签行：<div class="bottomNav clearfix"> 内 4 个 gtm-event-header-paidtabs
+    //     （LIVE CAMS / AI JERK OFF / 查看附近炮友 / 今晚想约炮吗，首页与播放页共用同一头部）——用回调确认含 paidtabs 才整行删，避免误伤同名导航
+    //     注意：这行 div 自带 padding-top:60px，是给悬浮顶栏 #mobileHeader（position:absolute）留的位；整行删掉后正文会滑进顶栏底下，
+    //     故删除时置 navRemoved 标记，第 3 节给 #mobileContainer 补回这 60px（2026-10-30 实测两处症状的共同根因）
+    .replace(/<div class="bottomNav clearfix">[\s\S]*?<\/div>/g, (m) => {
+      if (m.includes("gtm-event-header-paidtabs")) {
+        navRemoved = true;
+        return "";
+      }
+      return m;
+    })
+    // 2e. 广告整卡 <li>：li 的第一个子 div 的首个元素就是 ins.adsbytrafficjunky 的，整 li 删、不留空位
+    //     覆盖两种形态：原生广告卡（首页 li.rdisc5 tjListItem、播放页相关列表 li.yv3wlaf.js-nativeTjMob，li>div>ins 后直接 </li>）
+    //     与横幅卡（首页 data-block-position=19 的 li>div.rdisc5aa，ins 后还有 tjLinksWrapper/去广告按钮，收尾 </div></li>）
+    //     非贪婪到第一处「</div> 后紧跟 </li>」即整卡收尾；正常视频 li 首子元素不是 ins，不会误伤
+    .replace(
+      /<li\b[^>]*>\s*<div\b[^>]*>\s*<ins\b[^>]*\badsbytrafficjunky\b[^>]*><\/ins>[\s\S]*?<\/div>\s*<\/li>/g,
+      ""
+    )
+    // 2f. 只装一个 ins 的容器：div.rdisc5k（首页顶栏下大横幅 576x240，ins 后直接 </div>）
+    //     必须排在 2g 前：若先跑 2g，它对这种单收尾容器会越过自身 </div> 继续吞到后面兄弟节点的第一处双收尾（首跑曾误吞 leftMenu 一截，被标签平衡测试抓出）
+    .replace(/<div\b[^>]*>\s*<ins\b[^>]*\badsbytrafficjunky\b[^>]*><\/ins>\s*<\/div>/g, "")
+    // 2g. 横幅容器 <div>：首子元素为 ins.adsbytrafficjunky 的 div 整块删
+    //     覆盖：首页顶部/中部/底部 div.rdisc5aa、播放页顶部 div.yv3wlaa.watchpageAd（截图里播放器上方那块带 Ad 标与「去广告」的黑框）与底部 ad-tabSplit
+    //     结构均为 div>(ins + tjLinksWrapper + adsRemoveButtonWrapper)，收尾是连续两个 </div>（内层按钮 div + 容器自身）
+    .replace(
+      /<div\b[^>]*>\s*<ins\b[^>]*\badsbytrafficjunky\b[^>]*><\/ins>[\s\S]*?<\/div>\s*<\/div>/g,
+      ""
+    )
+    // 2h. 清掉 2f/2g 删空后留下的外层空壳（随机串包装层）：类名认「随机串 + ad/ab 结尾」、内容全空（或只有注释）才删
+    //     类名长度也轮换、不能设上限：已见 yv3wlad(7)、gjd6ad(6)、rdisc5ab(8)、b3go6p8byuzkad(15)；壳被站点内联样式定高 154px，空着也占一整条
+    //     广告判据二选一：「含数字」（把 download/tab 这类无数字的正常单词类名排除在外）——但轮换也会出纯字母串：
+    //     实测 iixiucmoad（无数字）两道判据全漏、空壳带着 154px 高度站在播放器上方（无痕冷启首开出现、刷新换一串带数字的就好，
+    //     即「偶尔出现、刷新消失」的真身）。故加第二判据：类名被广告样式块登记过（adBlockClasses，见第 2 节开头）同样删
+    .replace(
+      /<div\b[^>]*\bclass="([a-z0-9]+a[bd])"[^>]*>(?:\s|<!--[\s\S]*?-->)*<\/div>/g,
+      (m, cls) =>
+      cls.length >= 6 && (/\d/.test(cls) || adBlockClasses.has(cls)) ? "" : m
+    )
+    // 2p. 样式层兜底（2026-10-30 追加）：站点每页有一整块内联 <style> 专给轮换广告类名定尺寸（顶部位 height/min-height 154px 出自这里），
+    //     整块的选择器全挂在广告类名下、不服务任何正文元素。DOM 删除与类名轮换赛跑偶尔漏网时，漏网的壳/容器就是靠这块样式撑出空白；
+    //     故识别出这块（两个广告专属标记：含 .ad-link、且有以 aa/ab/ad 结尾的轮换类名选择器）后，把块内全部
+    //     height/min-height/padding/margin 清零——不管哪种结构变体漏网，高度都塌成 0，刷新与否表现一致
+    //     第二标记原先要求类名含数字，与 2h 同因在纯字母轮换（iixiucmo*）上漏检，已去掉数字要求；.ad-link 是 TJ 广告专属类、仍是主签名
+    .replace(/(<style[^>]*>)([\s\S]*?)(<\/style>)/g, (m, open, css, close) => {
+      if (!/\.ad-link\b/.test(css) || !/\.[a-z0-9]+a[abd][\s.{,:]/.test(css)) return m;
+      const zeroed = css
+        .replace(/([;{]\s*(?:min-)?height\s*:\s*)\d+(?:\.\d+)?px/g, "$10px")
+        .replace(/([;{]\s*(?:padding|margin)(?:-[a-z]+)?\s*:\s*)[^;}]+/g, "$10");
+      return open + zeroed + close;
+    })
+    // 2i. 兜底：任何漏网的裸 <ins class='adsbytrafficjunky'> 占位本身删掉（class 有单/双引号两种写法）
+    .replace(/<ins\b[^>]*\badsbytrafficjunky\b[^>]*>[\s\S]*?<\/ins>/g, "")
+    // 2j. 去掉全部视频缩略图链接上的 popunder 触发类 js-popUnder / js-pop（首页 58 处、播放页相关列表 45 处）
+    //     popunder 脚本就是靠这两个类给链接挂点击弹窗的；与 2b 双断：脚本不来、来了也没挂载点
+    //     先删长的：js-pop 的 \b 在连字符后也成立，但 js-popUnder 中 pop 后是 U（单词字符）不会误匹配，顺序只是双保险
+    //     2026-10-30 性能修正：旧写法 /\s*\b…\b/ 以 \s* 开头，全文每个位置都要试匹配+回溯，两遍共约 137ms（955KB 首页、桌面 CPU），
+    //     占整脚本耗时一半还多（手机上更甚，冷启动白屏里有它一份）。改锚定写法：类名在 class 属性里必被引号/空格包围，
+    //     只认「前界是引号或空格、后界是引号或空格」的出现，替换保留前界字符，耗时降到个位数 ms；与旧写法功能等价
+    //     （js-pop 残留同为 0、四份样本仅 class 属性里多留个别空格、归一化后逐字节一致——class 匹配不认多余空格，无影响）
+    .replace(/(["' ])js-popUnder(?=["' ])/g, "$1")
+    .replace(/(["' ])js-pop(?=["' ]|$)/g, "$1")
+    // 2k. 播放页播放器贴片广告（顺手断掉）：flashvars 里的 adRollGlobalConfig 置空数组
+    //     站点自己的 appendScreenDimensionsToPreroll 对空数组有显式判空返回，属受支持状态
+    //     2026-10-30 修正：旧写法以「其后紧跟的 "embedCode" 键」为终点锚——flashvars 键序随页面变化时，排在 adRoll 与 embedCode 之间的
+    //     mediaDefinitions/defaultQuality 等键会被连带吞掉，实测播放器右上角清晰度选择与设置按钮因此消失。
+    //     改结构限定：数组元素只允许「普通字符 / 一层 [] / 一层 {}」的组合，匹配范围严格止于数组自身的 ]，与键序无关；
+    //     再加回调守卫（长度 <8000 且含广告拉取标记 _xa 才动手），不合条件原样保留——宁可漏删广告也不能伤播放器配置
+    .replace(/"adRollGlobalConfig":\[(?:[^\[\]{}]|\[[^\]]*\]|\{[^{}]*\})*\]/g, (m) =>
+      m.length < 8000 && m.includes("_xa") ? '"adRollGlobalConfig":[]' : m
+    )
+    //     adOutstreamGlobalConfig（outstream 视频广告）：只抽掉它的 json 拉取地址，对象其余字段原样保留
+    //     同样改结构限定（对象内只允许普通字符与一层 []）+ 长度守卫，避免 "json" 不在本对象时跨对象误伤
+    .replace(
+      /("adOutstreamGlobalConfig":\{(?:[^{}]|\[[^\]]*\])*"json":")[^"]*(")/,
+      (m, p1, p2) => (m.length < 3000 ? p1 + p2 : m)
+    )
+    // 2l. 播放页视频标签行（2026-10-30 用户追加）：播放器上方 div.abovePlayerButtons，内只有 33 个 div.videoCtaPill（标签/分类/明星药丸），无其他按钮
+    //     用「药丸 div 重复组 + 收尾 </div>」的自限定式写法：只吃药丸、吃完即停；上游若往里塞了非药丸子元素则整条不匹配、交由兜底 CSS 隐藏，不会误吞
+    .replace(
+      /<div class="abovePlayerButtons clearfix ctasActionMenu">(?:\s|<div class="clearfix videoCtaPill[^"]*">[\s\S]*?<\/a>\s*<\/div>)*\s*<\/div>/g,
+      ""
+    )
+    // 2m. 播放页顶部空白占位（2026-10-30 实测反馈）：2l 删掉标签行后，外层 div.abovePlayerButtonsWrapper 还留着（内只剩两个 blurredBackground 装饰 div，
+    //     自身带内边距、仍在播放器上方占一整条高度）——整层一并删，同样用自限定写法：只吃装饰 div、吃完即停
+    .replace(
+      /<div class="abovePlayerButtonsWrapper ctasActionMenuWrap">(?:\s|<div class="blurredBackground[^"]*"><\/div>)*\s*<\/div>/g,
+      ""
+    )
+    // 2n. 首页顶部残留（2026-10-30 实测反馈）：广告栈删掉后，「热门色情视频」标题 + 热门搜索药丸行（div.relatedSearchTermsWrapper > ul.trendingNowWrapper）
+    //     被顶栏压住只露出下半截——与播放页标签同类（站点推的词条、非正文），整段删干净，页面直接从「为您推荐」开始
+    //     2026-10-30 修正：旧写法以「第一处 </ul>」为终点锚——实测页面结构与样本有出入时（药丸行不是 ul 结构），会一路吞到后面无关的 </ul>，
+    //     把中间的「为您推荐」标题头（recommended-carousel-header）连带误伤。改自限定写法（与 2l/2m 同法）：
+    //     标题必须是「div > h1」形状才删；药丸段逐个吃 li.trendingNow（ul 内注释一并吃），吃完必须紧跟 </ul> + 装饰 div + 自身收尾才成立，
+    //     结构对不上就整条不匹配、交兜底 CSS 隐藏；再加回调守卫（不含 recommended 且长度 <40000）双保险
+    .replace(
+      /<div class="sectionTitle trendingPillsTitle">\s*<h1[^>]*>[\s\S]*?<\/h1>\s*<\/div>/g,
+      ""
+    )
+    .replace(
+      /<div class="[^"]*relatedSearchTermsWrapper[^"]*">(?:\s|<div class="blurredBackground[^"]*"><\/div>)*<ul class="trendingNowWrapper[^"]*">(?:\s|<!--[\s\S]*?-->|<li class="trendingNow"[^>]*>[\s\S]*?<\/li>)*\s*<\/ul>(?:\s|<div class="blurredBackground[^"]*"><\/div>)*\s*<\/div>/g,
+      (m) => (m.length < 40000 && !m.includes("recommended") ? "" : m)
+    );
+
+  // 2q. 删播放页的 interstitial 计数跳转脚本（2026-10-30 实测）：播放页内联脚本用 cookie 'views' 数观看次数，
+  //     每攒满一轮（配置 counter=7、first_show=3）就有一次在页面加载时直接 location.href 跳到
+  //     /interstitial?viewkey=<本视频>——整页广告插页，用户感知为「打开视频弹出广告」（攒满才触发，故偶发）。
+  //     整段自包含（计数与跳转都在这一个 IIFE 里、辅助函数是局部变量），整段删；回调守卫确认含跳转行且长度 <6000 才动手。
+  //     配套：万一仍落到插页本身（旧版脚本缓存等），入口处已把 /interstitial 的响应直接换成跳回视频页。
+  body = body.replace(/<script>\s*var interstitial = JSON\.parse\('[^']*'\)[\s\S]*?<\/script>/g, (m) =>
+    m.length < 6000 && m.includes("window.location.href = '/interstitial?viewkey=") ? "" : m
+  );
+
+  // 2r. 贴片/浮层残余根除（实测 play-2/home-2 钉死的三处漏网，目标是让页面自己不再发出任何 _xa 请求）：
+  // ① 浮层条本体：播放器占位区里的 var TEXTLINKS = [{campaignId, clickUrl, label, ...}]——播放器按它在左上角贴一条
+  //    可关的推广条（label 随活动变：英文「Tap here to see more of me」/ 中文「点击 here 观看完整场景！」等，认文案没用、认变量名）。
+  //    这是 PH 的 in-player 文字链广告位，置空数组即无浮层（与 2k 的 adRoll 置空同理、属播放器受支持状态）；整段删会让 TEXTLINKS 未定义，故只置空。
+  // ② 请求记录里 zone 2524521 的 /_xa/ads 出处：独立变量 var relatedAdRollConfig（与 flashvars 里的 adOutstream 同 zone 的另一份拷贝，
+  //    2k 只处理了 flashvars 里那份、这份一直漏网）。不逐个追配置名，改清扫：页面里任何 "json" 值仍指向 _xa 的一律抽空——
+  //    _xa 是 PH 广告系统命名空间、"json" 字段指它绝无正文用途；回调只认值里含 _xa 才动手，其余 json 字段原样。
+  // ③ ads_batch 的真正触发源（首页/播放页都有、2a 的 tjPreloadAds 是另一路）：独立的 header-bidding 内联脚本
+  //    <script async>function requestHb(url){...XHR...} + initialHBUrl='//cn.pornhub.com/_xa/ads_batch?...' + 当场调用。
+  //    整段自包含（定义与调用都在块内、别处不引用），整段删；守卫认 requestHb 定义 + ads_batch + 长度，三缺一不动。
+  body = body
+    .replace(/var TEXTLINKS\s*=\s*\[[\s\S]*?\];/g, (m) =>
+      m.length < 4000 && m.includes("campaignId") && m.includes("clickUrl") ?
+      "var TEXTLINKS = [];" :
+      m
+    )
+    .replace(/"json":"([^"]*)"/g, (m, u) => (u.includes("_xa") ? '"json":""' : m))
+    .replace(/<script\b[^>]*>\s*function requestHb\([\s\S]*?<\/script>/g, (m) =>
+      m.length < 6000 && m.includes("ads_batch") ? "" : m
+    );
+
+  // 2s. 关掉站方 popunder 弹窗源头（用户改走脚本路线、插件 www 跳转规则不动）：页面配置里 "noPopUnder":0 = 弹窗允许，
+  //     其外部 JS 周期性拿 www 根域名开后台页/框（请求记录里的 www.pornhub.com/ 与 /?utm=about:blank 成对刷屏即它，
+  //     无痕下无频控 cookie 压制、约 11 秒一轮）。配置键全站唯一、首页与播放页各一份，0 改 1 让弹窗逻辑自己不启动；
+  //     是否被外部 JS 严格遵守以实测请求记录为准（www 根请求应消失）。
+  body = body.replace(/"noPopUnder":\s*0/g, '"noPopUnder":1');
+
+  // 2t. 去掉整个「短片」（Shorties）栏目（列表页，用户点名）：栏目是两个兄弟块——标题头 #shortiesListSection（519 字节级）
+  //     与卡片轮播 #modelShortiesVideos（内含 shortiesBox 卡片、约 15KB），都用固定 id 锚定、各带长度与内容守卫整段删。
+  //     播放页的 clipsEditor（短片剪辑工具）与操作行「短片」按钮与本栏目无关、不动。第 3 节 CSS 另给两个 id 加 display:none 兜底，
+  //     防结构变体下 DOM 删除漏网时栏目复现。
+  body = body
+    .replace(/<div\b[^>]*\bid="shortiesListSection"[^>]*>[\s\S]*?<\/div>\s*<\/div>/g, (m) =>
+      m.length < 2000 && m.includes("modelShorties__title") ? "" : m
+    )
+    .replace(/<div\b[^>]*\bid="modelShortiesVideos"[^>]*>[\s\S]*?<\/ul>\s*<\/div>/g, (m) =>
+      m.length < 60000 && m.includes("shortiesBox") ? "" : m
+    );
+
+  // 2u. 相关推荐列表里混着的信息流广告位（实测 play-4 钉死）：<li class="relatedOutstream js-outstreamTJ">，内含空的
+  //     #relatedOutstreamPlayer 容器，运行时由 outstream 逻辑（数据来自 relatedAdRollConfig）往里建一台完整播放器播贴片广告。
+  //     2r 把配置 json 抽空后广告虽加载不出，播放器外壳（静音/设置/进度条/全屏）仍被建出来、黑屏 00:00 钉在列表里去不掉——
+  //     因为外壳是运行时 JS 生成的、静态 HTML 里只有这个 li 占位。类名与 id 都是固定语义名（不轮换），整条 li 删除；
+  //     第 3 节 CSS 再给 .relatedOutstream 加 display:none 兜底，防类名变体漏网。
+  body = body.replace(
+    /<li\b[^>]*\bclass="[^"]*relatedOutstream[^"]*"[^>]*>[\s\S]*?<\/li>/g,
+    (m) => (m.length < 2000 && m.includes("relatedOutstreamPlayer") ? "" : m)
+  );
+
+  // ============ 3. 兜底 CSS（上游改版导致上面某个锚点失效时的第二道） ============
+  // 顶栏留位补偿（仅当 2d 真删了付费标签行时才加）：#mobileHeader 是 position:absolute 的悬浮层、自身不占流内高度，
+  // 原页面靠 bottomNav 的 padding-top:60px 给它让位；标签行删掉后正文整体上移、顶部约 60px 被不透明顶栏盖住——
+  // 首页表现为「为您推荐」标题不见（源码里还在、是被顶栏压在底下），播放页表现为播放器上方一条黑带。给 #mobileContainer 补回 60px 即复位。
+  const navFixCss = navRemoved ?
+    `
+      #mobileContainer {
+        padding-top: 60px;
+      }` :
+    "";
+  const cssBlock = `
+    <style>
+      #ageDisclaimerOverlay,
+      #ageVerificationOverlay,
+      #js-ageDisclaimerModal,
+      .ageDisclaimer,
+      ins.adsbytrafficjunky,
+      div.rdisc5k,
+      div.rdisc5aa,
+      div.watchpageAd,
+      li.rdisc5,
+      li.js-nativeTjMob,
+      .abovePlayerButtons,
+      .abovePlayerButtonsWrapper,
+      div.trendingPillsTitle,
+      .relatedSearchTermsWrapper,
+      .adsRemoveButtonWrapper,
+      .gtm-event-header-paidtabs {
+        display: none !important;
+      }
+      body.blurredAVModal,
+      body.is-blurred {
+        filter: none !important;
+        opacity: 1 !important;
+      }
+      .is-blurred #mobileContainer img,
+      .is-blurred #mobileContainer iframe,
+      .is-blurred #mobileContainer video {
+        filter: none !important;
+      }
+      /* 播放页 tab 栏（相关/推荐视频/评论/片单）取消悬停：站点样式给 .tabFilterWrapper 设了 position:sticky
+         （带药丸时 top:116px），滑动看相关列表时它一直浮在固定位置挡视线（2026-10-30 用户反馈）；
+         改 static 让它随页面滚走，tab 本身与切换功能保留不动 */
+      div.tabWrapper .tabFilterWrapper {
+        position: static !important;
+      }
+      /* 「短片」栏目兜底（2t 已整段删除，此处防结构变体漏网复现） */
+      #shortiesListSection,
+      #modelShortiesVideos {
+        display: none !important;
+      }
+      /* 信息流广告位兜底（2u 已删 li 本体，此处防类名变体漏网） */
+      .relatedOutstream {
+        display: none !important;
+      }${navFixCss}
+    </style>
+  </head>`;
+  body = body.replace(/<\/head>/i, cssBlock);
+
+  // ============ 4. 返回位置逻辑（参考 pornhub-old.js 第四、五层，按实测失效模式改进） ============
+  // 旧版两层思路：列表页存滚动位置、pageshow 时恢复；点视频链接强制 target=_blank，让列表页根本不卸载。
+  // 实测失效点与本版改进：
+  // ① 旧版恢复只认 event.persisted（bfcache 恢复）——但本机实测返回时页面是整页重载（persisted=false），旧逻辑根本不触发、位置照丢。
+  //    改为认「点过视频链接」的标记：30 分钟内、且确属后退到达（persisted / 导航类型 back_forward）才恢复，
+  //    重载也救得回；恢复带 100ms×12 次重试，等内容长够高再定位，避免没长齐时滚不到位。
+  //    注意后退判定不认 referrer：从播放页点站点 logo 回首页时 referrer 同样是播放页，但那是主动导航——
+  //    误判成返回会白藏一遍页面（打开变慢）还把人拽回旧位置（2026-10-30 实测反馈后收紧）。
+  // ② 新标签隔离两类页面都开（2026-10-30 用户选定，取代此前「播放页同标签跳转」的设计）：点视频链接一律新标签打开，
+  //    原页面不卸载，「返回」实际是关掉新标签、切回还活着的原页，位置天然还在、零重建，播放页和列表页一样丝滑；
+  //    代价是连着点会攒标签页。若浏览器把 _blank 开在同标签（原页被卸载），存位+标记保留，正好走下面的重载恢复兜底。
+  // ③ 旧版给播放页设 scrollRestoration='manual'，等于关掉浏览器自带的返回恢复——本版两类页面统一 'auto'，与本节恢复双保险。
+  // ④ 标记读时不消费：前进落地的新页面靠导航类型跳过、不抢标记，多级返回链（播放→播放→返回→返回）逐级都能恢复，标记只靠 30 分钟新鲜度过期；
+  //    列表页新标签真打开时（5 秒后列表页还活着且仍可见）清标记，避免之后手动刷新被误拽回旧位置。
+  // ⑤ 滚动位置按 pathname 分开存，播放页另加 query（viewkey 不同是不同视频、不能共用一个位置）；pagehide 时补存一次，快点视频时最后位置不丢。
+  // ⑥ 防闪烁（2026-10-30 实测反馈）：重载返回时页面先在顶部渲染出来、pageshow 才触发恢复，必然先回顶部闪一下。
+  //    改为 head 阶段就预判（标记+存位+后退导航），命中先把整页 visibility:hidden 藏起来，DOMContentLoaded 起定位、到位再揭示，
+  //    1200ms 兜底必揭示不会藏死；恢复未完成时存位跳过被浏览器 clamp 的中间值，防止把存好的目标位置冲掉。
+  // 整体 try/catch 包死：这段 JS 出任何错都不许影响页面本身；不写 cookie（与第一节原则一致）。
+  const returnJs = `
+    <script>
+      (function () {
+        try {
+          var isDetail = /view_video\\.php/.test(location.pathname) || /[?&]viewkey=/.test(location.search);
+          if ("scrollRestoration" in history) {
+            history.scrollRestoration = "auto";
+          }
+          var POS_KEY = "ph_scroll_" + location.pathname + (isDetail ? location.search : "");
+          var MARK_KEY = "ph_went_detail";
+          var saveTimer = null;
+          var restorePos = 0, restoreDone = false, revealed = true;
+          function saveNow() {
+            // 恢复进行中时，内容还没长齐、scrollTo 会被浏览器 clamp 到半途——这种中间值不许回写存位，免得把存好的目标冲掉
+            if (restorePos && !restoreDone && (window.scrollY || 0) < restorePos) return;
+            try { sessionStorage.setItem(POS_KEY, String(window.scrollY || 0)); } catch (e) {}
+          }
+          window.addEventListener("scroll", function () {
+            if (saveTimer) return;
+            saveTimer = setTimeout(function () { saveTimer = null; saveNow(); }, 150);
+          }, { passive: true });
+          window.addEventListener("pagehide", saveNow);
+          document.addEventListener("click", function (event) {
+            if (event.ctrlKey || event.metaKey) return;
+            var t = event.target;
+            var link = t && t.closest ? t.closest("a") : null;
+            if (!link || !link.href) return;
+            if (!/view_video\\.php/.test(link.href) && !/[?&]viewkey=/.test(link.href)) return;
+            saveNow();
+            try { sessionStorage.setItem(MARK_KEY, String(Date.now())); } catch (e) {}
+            link.setAttribute("target", "_blank");
+            setTimeout(function () {
+              if (!document.hidden) {
+                try { sessionStorage.removeItem(MARK_KEY); } catch (e) {}
+              }
+            }, 5000);
+          }, true);
+          // ---- 恢复侧 ----
+          // 闪烁的成因：整页重载时页面先在顶部渲染出来，pageshow 才触发恢复，第一帧必然是顶部。
+          // 改法：脚本在 <head> 里就预判（标记新鲜 + 存有位置 + 后退导航），命中先把整页藏起来（visibility:hidden），
+          // DOMContentLoaded 起开始定位、到位立刻揭示；1200ms 兜底必揭示，不会把页面藏死。
+          function readSaved() {
+            var mark = 0, pos = 0;
+            try {
+              mark = parseInt(sessionStorage.getItem(MARK_KEY) || "0", 10);
+              pos = parseInt(sessionStorage.getItem(POS_KEY) || "0", 10);
+            } catch (e) {}
+            if (!mark || !pos) return 0;
+            if (Date.now() - mark >= 30 * 60 * 1000) return 0;
+            return pos;
+          }
+          function navIsBack() {
+            var t = "";
+            try {
+              var entries = performance.getEntriesByType ? performance.getEntriesByType("navigation") : null;
+              if (entries && entries[0]) t = entries[0].type;
+              else if (performance.navigation && performance.navigation.type === 2) t = "back_forward";
+            } catch (e) {}
+            return t === "back_forward";
+          }
+          function reveal() {
+            if (!revealed) {
+              revealed = true;
+              try { document.documentElement.style.visibility = ""; } catch (e) {}
+            }
+          }
+          function tryRestore() {
+            if (!restorePos || restoreDone) return;
+            window.scrollTo(0, restorePos);
+            if (Math.abs((window.scrollY || 0) - restorePos) <= 2) {
+              restoreDone = true;
+              reveal();
+            }
+          }
+          function startRestore() {
+            tryRestore();
+            var tries = 0;
+            var timer = setInterval(function () {
+              tries++;
+              tryRestore();
+              if (restoreDone || tries >= 12) {
+                clearInterval(timer);
+                reveal();
+              }
+            }, 100);
+          }
+          var earlyPos = readSaved();
+          if (earlyPos && navIsBack()) {
+            restorePos = earlyPos;
+            revealed = false;
+            try { document.documentElement.style.visibility = "hidden"; } catch (e) {}
+            setTimeout(reveal, 1200);
+            document.addEventListener("DOMContentLoaded", startRestore);
+          }
+          window.addEventListener("pageshow", function (event) {
+            if (restorePos) {
+              tryRestore();
+              if (restoreDone) reveal();
+              return;
+            }
+            // head 阶段没判出后退时在这里补判：bfcache 恢复（persisted，浏览器已原生定位、只补一刀）
+            // 或此刻才读到 back_forward 的重载返回——不藏页（可能已出画），照常恢复
+            var p = readSaved();
+            if (!p) return;
+            if (event.persisted || navIsBack()) {
+              restorePos = p;
+              startRestore();
+            }
+          });
+        } catch (e) {}
+      })();
+    </script>`;
+  body = body.replace(/<\/head>/i, returnJs + "\n</head>");
+
+  $done({
+    body
+  });
+} else {
+  $done({});
+}
```
</details>

更新数量：24
**2026-11-30 00:54 · ru**

**amap.js**（新增） · +675 / -0

<details>
<summary>展开差异（+675 / -0）</summary>

```diff
@@ -0,0 +1,675 @@
+// 2026-07-21 17:50
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/aos/perception/publicTravel/beforeNavi")) {
+  if (obj?.data?.common_data?.bus_plan_bottom_event?.data?.length > 0) {
+    // 公交出行 底部卡路里数值
+    obj.data.common_data.bus_plan_bottom_event.data = [];
+  }
+  // 公交出行 底部营商推广
+  if (obj?.data?.common_data?.bus_plan_bottom_tips?.data?.length > 0) {
+    obj.data.common_data.bus_plan_bottom_tips.data = [];
+  }
+  if (obj?.data?.common_data?.bus_plan_segment_event?.data?.length > 0) {
+    // 公交出行 中转站 卡路里数值
+    obj.data.common_data.bus_plan_segment_event.data = [];
+  }
+  // 导航选择路线页面 左上角动图
+  if (obj?.data?.front_end?.assistant?.length > 0) {
+    obj.data.front_end.assistant = [];
+  }
+} else if (url.includes("/boss/car/order/content_info")) {
+  // 打车页面
+  if (obj?.data?.lubanData?.benefitsCard?.dataList?.length > 0) {
+    // 打车权益
+    obj.data.lubanData.benefitsCard.dataList = [];
+  }
+  if (obj?.data?.lubanData?.popup?.dataList?.length > 0) {
+    // 优惠弹窗
+    obj.data.lubanData.popup.dataList = [];
+  }
+  if (obj?.data?.lubanData?.skin?.dataList?.length > 0) {
+    // oss营销皮肤
+    obj.data.lubanData.skin.dataList = [];
+  }
+  if (obj?.data?.matrixData?.c3DiversionCard?.dataList?.length > 0) {
+    // 打车订单附近景点推荐列表
+    obj.data.matrixData.c3DiversionCard.dataList = [];
+  }
+  if (obj?.data?.matrixData?.DiversionCard?.dataList?.length > 0) {
+    // 打车订单附近景点推荐列表
+    obj.data.matrixData.DiversionCard.dataList = [];
+  }
+} else if (url.includes("/boss/order_web/friendly_information")) {
+  // 打车页面
+  const items = ["banners", "carouselTips", "integratedBanners", "integratedTips", "skins", "skinAndTips", "tips"];
+  if (obj?.data?.["105"]) {
+    for (let i of items) {
+      delete obj.data["105"][i];
+    }
+  }
+} else if (url.includes("/bus/plan/integrate")) {
+  // 公交列表
+  if (obj?.data?.banner_lists?.data?.length > 0) {
+    // 公交列表 顶部滚动横图
+    obj.data.banner_lists.data = [];
+  }
+  if (obj?.data?.banner_lists?.tips?.length > 0) {
+    obj.data.banner_lists.tips = [];
+  }
+  if (obj?.data?.mixed_plans?.data?.taxiPlans?.length > 0) {
+    // 公交列表 推广打车出行
+    obj.data.mixed_plans.data.taxiPlans = [];
+  }
+} else if (url.includes("/c3frontend/af-hotel/page/main")) {
+  // 酒店/民宿 景区门票 火车/飞机
+  if (obj?.data?.modules) {
+    if (obj?.data?.modules?.CouponPortalCard) {
+      delete obj.data.modules.CouponPortalCard; // 横幅推广
+    }
+    if (obj?.data?.modules?.CouponWidget) {
+      delete obj.data.modules.CouponWidget; // 右下角活动悬浮窗
+    }
+    if (obj?.data?.modules?.recommended_list) {
+      delete obj.data.modules.recommended_list; // 高德建议
+    }
+    if (obj?.data?.modules?.user_filter_card) {
+      const items = [
+        "banner", // 大横幅
+        "bannerList", // 滚动横幅推广
+        "service_data", // 全网比价 退订便捷 入住保障 资质规则
+        "sug_items_data" // 高德建议
+      ];
+      if (obj?.data?.modules?.user_filter_card?.data) {
+        if (obj?.data?.modules?.user_filter_card?.data?.search_button_data?.rightbgText) {
+          delete obj.data.modules.user_filter_card.data.search_button_data.rightbgText; // 查询按钮右上角角标
+        }
+        for (let i of items) {
+          delete obj.data.modules.user_filter_card.data[i];
+        }
+      }
+    }
+  }
+} else if (url.includes("/c3frontend/af-launch/page/main")) {
+  // 步行导航结束推广卡片
+  if (obj?.data?.modules?.C1EndNaviEngine?.data) {
+    obj.data.modules.C1EndNaviEngine.data = {};
+  }
+} else if (url.includes("/c3frontend/af-nearby/nearby")) {
+  // 附近页面
+  if (obj?.data?.modules?.banner) {
+    obj.data.modules.banner = {}; // 横版推广图片
+  }
+  if (obj?.data?.modules?.contentPoster) {
+    obj.data.modules.contentPoster = {}; // 写笔记
+  }
+} else if (url.includes("/faas/amap-navigation/card-service-plan-home")) {
+  // 路线规划页
+  if (obj?.data?.children?.length > 0) {
+    // 有schema参数的为推广
+    obj.data.children = obj.data.children.filter((i) => !i.hasOwnProperty("schema"));
+  }
+} else if (url.includes("/faas/amap-navigation/main-page")) {
+  // 首页底部卡片
+  if (obj?.data?.cardList?.length > 0) {
+    obj.data.cardList = obj.data.cardList.filter(
+      (i) =>
+      i?.dataKey === "ContinueNavigationCard" || // 继续导航
+      i?.dataKey === "FrequentLocation" || // 常去地点
+      i?.dataKey === "LoginCard" // 登陆卡片
+    );
+  }
+  if (obj?.data?.mapBizList?.length > 0) {
+    obj.data.mapBizList = obj.data.mapBizList.filter(
+      (i) => i?.dataKey === "FindCarVirtualCard" // 显示关联车辆位置
+    );
+  }
+} else if (url.includes("/perception/drive/routeInfo")) {
+  // 导航详情页
+  if (obj?.data?.tbt?.event?.length > 0) {
+    obj.data.tbt.event = obj.data.tbt.event.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+  if (obj?.data?.front_end) {
+    if (obj?.data?.front_end?.assistant) {
+      delete obj.data.front_end.assistant; // 助手皮肤
+    }
+    if (obj?.data?.front_end?.guide_tips?.length > 0) {
+      // 音乐底栏
+      obj.data.front_end.guide_tips = obj.data.front_end.guide_tips.filter((i) => i?.biz_type !== "music");
+    }
+    if (obj?.data?.front_end?.download?.length > 0) {
+      // 导航插播语音广告
+      obj.data.front_end.download = obj.data.front_end.download.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+    }
+  }
+} else if (url.includes("/perception/drive/routePlan")) {
+  // 路线规划页
+  const items = [
+    "assistant", // 左上角悬浮动图
+    "global_guide_data",
+    "route_search",
+    "start_button_tips" // 开始导航 悬浮提示 全国车道级
+  ];
+  if (obj?.data?.front_end) {
+    for (let i of items) {
+      delete obj.data.front_end[i];
+    }
+  }
+  if (obj?.data?.tbt?.event?.length > 0) {
+    // 导航插播语音广告
+    obj.data.tbt.event = obj.data.tbt.event.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+  if (obj?.data?.front_end?.download?.length > 0) {
+    // 导航插播语音广告
+    obj.data.front_end.download = obj.data.front_end.download.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+} else if (url.includes("/promotion-web/resource")) {
+  // 打车页面
+  const items = [
+    "alpha", // 出行优惠套餐
+    "banner",
+    "bravo", // 第三方推广 喜马拉雅月卡
+    "bubble",
+    "charlie", // 横版推广 单单立减 领专属优惠 体验问卷
+    "icon",
+    "other",
+    "popup",
+    "push", // 顶部通知 发单立享优惠
+    "tips"
+  ];
+  if (obj?.data) {
+    for (let i of items) {
+      delete obj.data[i];
+    }
+  }
+} else if (url.includes("/shield/dsp/profile/index/nodefaasv3")) {
+  // 我的页面
+  if (obj?.data) {
+    if (obj?.data?.tipData) {
+      delete obj.data.tipData;
+    }
+    // delete obj.data.footPrintV2; // 足迹
+    if (obj?.data?.memberInfo) {
+      delete obj.data.memberInfo; // 成就勋章 lv1见习达人
+    }
+    if (obj?.data?.topMixedCard) {
+      delete obj.data.topMixedCard; // 顶部足迹、贡献卡片
+    }
+    if (obj?.data?.cardList?.length > 0) {
+      obj.data.cardList = obj.data.cardList.filter((i) => i?.dataKey === "MyOrderCard");
+    }
+  }
+} else if (url.includes("/shield/frogserver/aocs/updatable/")) {
+  // 整体图层
+  const items = [
+    "EndNaviC3AdCard",
+    "Naviendpage_Searchwords",
+    "SplashScreenControl",
+    "TipsTaxiButton", // 选路线页面 打车图标
+    "amapCoin",
+    "favorites_info", // 收藏夹顶部横图推广
+    "feedback_banner", // 店主专属通道
+    "footprint", // 足迹
+    "his_input_tip",
+    "home_business_position_config", // 首页右上角动图
+    "hotel_activity",
+    "hotel_fillin_opt",
+    "hotel_loop",
+    // "hotel_portal", // 附近-酒店-页面布局
+    "hotel_tipsicon",
+    "hotsaleConfig", // 酒店限时抢购
+    "landing_page_info", // 发现吃喝玩乐好去处
+    "map_weather_switch", // 天气
+    "maplayers", // 赏花地图
+    "navi_end", // 导航结束 领油滴
+    "nearby_business_popup",
+    "nearby_map_entry_guide",
+    "nearby_map_pull_down_guide",
+    "operation_layer", // 首页右上角图层
+    "poi_rec",
+    // "preword",
+    "route_banner", // 搜索路线 免费抽机票
+    "routeresult_banner",
+    // "search_homepage",
+    // "search_keyword",
+    // "search_moni",
+    // "search_perf",
+    // "search_poi_recommend",
+    // "search_service_adcode",
+    // "search_word",
+    "sportsGroupConfig",
+    "sportsHealthConfig",
+    "sportsHomeConfig",
+    "sportsRouteConfig",
+    "sportsTaskConfig",
+    "sports_walk",
+    "small_biz_b2b_kb", // 入驻高德
+    "small_biz_case", // 推广
+    "small_biz_fun",
+    "small_biz_index",
+    "small_biz_news",
+    "splashscreen",
+    "splashview_config",
+    "sur_bar", // 十一特惠
+    "taxi_activity", // 打车活动
+    "testflight_adiu",
+    "tf_remind", // tf测试版
+    "tips_bar_black_list",
+    "vip"
+  ];
+  if (obj?.data) {
+    for (let i of items) {
+      if (obj?.data?.[i]) {
+        obj.data[i] = {
+          status: 1,
+          version: "",
+          value: ""
+        };
+      }
+    }
+  }
+} else if (url.includes("/shield/search/common/coupon/info")) {
+  if (obj?.data) {
+    obj.data = {};
+  }
+} else if (url.includes("/shield/search/nearbyrec_smart")) {
+  // 附近页面
+  const items = ["head", "search_hot_words", "feed_rec"];
+  if (obj?.data?.modules?.length > 0) {
+    if (obj?.data?.modules?.length > 0) {
+      obj.data.modules = obj.data.modules.filter((i) => items?.includes(i));
+    }
+  }
+} else if (url.includes("/shield/search/poi/detail")) {
+  // 搜索结果 模块详情
+  const items = [
+    "CouponBanner", // 高德红包
+    "CouponPush", // 团购优惠券
+    "activityRecommendation", // 高德快报
+    // "anchor",
+    "adStoreBigBannerModule", // 广告横幅 打车券之类的
+    "adv_compliance_info", // 服务提供方
+    "adv_gift",
+    // "base_info",
+    "bigListBizRec", // 周边景点推荐 三张景点大图
+    "bottomDescription", // 底部描述 高德酒店 全网比价
+    // "brand_introduction",
+    "brand_service", // 品牌服务
+    "brand_shop_bar",
+    // "brand_story",
+    "businessQualifications", // 服务须知
+    "carServiceCard", // 车主中心
+    "checkIn",
+    "check_in", // 足迹打卡
+    "cityCardFeed", // 景点卡片
+    // "cityPhoto", // 城市照片
+    "city_discount", // 专业老师在线答疑
+    "claim", // 立即认领 管理店铺
+    "co_branded_card",
+    "collector_guide", // 游玩的图文指南
+    "commonAiAgent", // ai门店助手
+    "commonGoodsShelf", // 商品信息
+    "commonHkfMiniPortal", // 订火车票
+    "common_coupon_bar", // 领券条幅 新客专享 省钱卡
+    "common_coupon_card", // 优惠券卡片
+    // "companyInfo", // 简介
+    "comprehensiveEditEntrance", // 编辑地点信息
+    // "consultancy",
+    "contributor", // 地点贡献
+    // "coupon_allowance",
+    // "coupon_entrance",
+    "cpt_service_shop", //买卖二手房
+    // "craftsman_entry",
+    // "crowd_index", // 人流量情况
+    "dayTripList", // 热门一日游
+    // "detailFeedCommodity",
+    // "detail_bottom_shop_service",
+    "discount_commodity", // 优惠团购
+    "divergentRecommendModule", // 你可能还喜欢
+    "enhanceCustomerServiceFixedBottom", // 品牌服务专区
+    "enhanceCustomerServicePoiModule", // 品牌服务专区
+    // "evaluate", // 高德出行评分
+    // "events",
+    "everyOneToSee", // 大家还在看
+    "feedback", // 问题反馈
+    "first_surround_estate_tab", // 周边小区
+    // "floor_guide_second", // 楼层导览
+    // "footer_logo",
+    "footer_tel_button",
+    // "foreclosurehouse",
+    // "gallery_info", // 现场照片
+    "ggc_entry", // 优惠券横幅
+    "hkfMiniPortal", // 订票页面 飞机 火车 汽车
+    "hkfCalendarRecommend", // 春节火车票
+    "horizontalGoodsShelf",
+    "hospital_strategy", // 就医攻略
+    "hotPlay", // 热门玩法
+    "hot_new_house_estate",
+    "hot_shop",
+    "hotelCoupon",
+    "hotelList", // 热门酒店
+    "hotelMustRead", // 订房必读
+    // "hotelRooms", // 酒店所有房间
+    // "hourHotelRooms", // 钟点房
+    "houseAgentService", // 买卖房屋经纪人
+    // "houseEvaluationInfo", // 小区居住指数
+    "houseList",
+    "houseOfficeBrandIntroduction",
+    "houseOfficeInfo",
+    "houseOfficeNotice",
+    "houseOfficeService",
+    "houseShelf", // 小区在售房源
+    "house_apart_info",
+    "house_buying_agent",
+    "house_coupon",
+    "house_cp_clues",
+    "house_cpt_coupon",
+    "house_cpt_grab",
+    "house_price",
+    "house_price_v2", // 小区房屋售价
+    "house_rent_sale_agency",
+    // "human_traffic", // 人流量情况 有统计图
+    "image_banner",
+    "kaMarketingCampaign", // 附近品牌动态
+    "kaProductMixServiceShelf", // 骑手送药上门
+    "ka_not_enter", // 移动办卡 套餐服务
+    "legSameIndustryRecEntrance", // 全城最热景点推荐
+    "legal_document", // 房源法律信息
+    "listBizRec_1",
+    "listBizRec_2", // 周边餐饮
+    "matrix_banner", // 高德车服
+    "merchantSettlement", // 商家店铺管理
+    "membership", // 高德菲住卡 会员项目
+    "mini_hook_shelf", // 购票迷你模块
+    "movie_info", // 优惠购票 景点宣传片
+    "multi_page_anchor", // 二级导航菜单 门票 评论 推荐
+    // "navbarMore", // 右上角三点
+    "nearbyGoodCar", // 附近热门新车
+    "nearbyRecommendModule", // 周边推荐
+    "nearby_house",
+    "nearby_new_house_estate",
+    "nearby_office_estate",
+    "nearby_old_sell_estate",
+    "nearby_play_rec", // 附近玩乐项目
+    "newGuest", // 新客专享
+    "newRelatedRecommends", // 探索周边
+    "new_operation_banner", // 精选活动 高德的推广
+    "newsellhouse",
+    // "normal_nav_bar", // 右上角图标 客服 反馈
+    // "notification",
+    "officerenthouse",
+    "officesellhouse",
+    "official_account", // 其他平台官方账号
+    "official_account_hospital", // 官方渠道 支付宝小程序
+    "oldsellhouse",
+    // "opentime", // 营业时间
+    "operation_banner", // 横版图片推广
+    "operator_card",
+    "packageShelf", // 附近酒景推荐
+    "parentBizRec",
+    "parentPoiRecEntrance", // 所在商圈
+    "platformCustomerCommonModule", // 众安保险赔付
+    "platformCustomerComplianceInfo", // 保险公司信息
+    "poiDetailBottomBar",
+    "poiDetailBottomBarOperation",
+    "poiDetailCommonConfig",
+    "poiDetailNewBeltCardV2",
+    "poiDetailNewBeltV2", // 金秋出行 横幅
+    "poiDetailWaterFeed", // 附近景点瀑布流 新
+    "poiDetailWaterFeedTitle", // 更多人气好去处 新
+    "poster_banner",
+    // "poi_intercept",
+    "portal_entrance", // 高德旅游版块 引流到旅游频道
+    // "question_answer_card", // 问问 地点附近的热门问题
+    "quickLink", // 地点详情页图标 酒店 景点 热榜
+    "quickLinksPortal", // 房产频道
+    "relatedRecommends", // 附近同类型酒店
+    // "realtorRealStep",
+    "renthouse",
+    "rentSaleHouse", // 小区买卖房屋
+    "rentsaleagencyv2",
+    "rentsaleagencyv3",
+    "rentsalehouse",
+    "residentialOwners", // 小区业主
+    "retainInfo", // 回收二手车
+    "reviews", // 用户评价
+    // "roomSelect", // 选择订房日期 悬浮菜单
+    "sameIndustryRecommendModule",
+    "sameIndustry2RecommendModule",
+    // "same_price_new_estate",
+    "scenic_coupon", // 优惠券过期提示
+    "scenic_filter", // 购票悬浮菜单 可定明日 随时退
+    // "scenic_guide",
+    // "scenic_helper", // 景区助手 开放时间 旺季 淡季
+    // "scenic_knowledge",
+    "scenic_lifeservices", // 吃住购娱 餐厅 购物
+    "scenic_mustplay", // 必游景点 四张景点大图
+    // "scenic_parking",
+    "scenic_play_guide", // 景区攻略 游玩攻略 交通攻略
+    "scenic_recommend", // 景点建议
+    // "scenic_route",
+    // "scenic_route_intelligent", // 推荐游玩线路
+    // "scenic_service",
+    // "scenic_ski", // 滑雪攻略 雪道数量 设施及服务
+    // "scenic_story",
+    // "scenic_ticket", // 购票
+    // "scenic_ticket_activity", // 购票活动
+    "scenic_voice", // 语音讲解 付费的项目
+    "searchPlaMap", // 周边推荐
+    "second_surround_estate_tab", // 周边房产
+    "service_shop", // 中介门店
+    "shopBaseCase", // 小区装修案例
+    "shopStdActivity", // 店铺活动
+    "shopStructGift", // 礼品广告位
+    // "shop_news",
+    "shoppingMallEvent", // 逛街必看
+    "similarShelfRecommend", // 看过这里的人也喜欢
+    "similarShopRecommend", // 附近相似店铺推荐
+    "smallListBizRec", // 周边热门酒店
+    "smallOrListBizRec",
+    "societyPublicExperience", // 地图共建
+    "subscription", // 商家号
+    // "surroundFacilityInfo", // 小区周边配套
+    "surroundHouseTab", //周边房源
+    "surroundOldSellHouse", // 同城二手房
+    "surroundRentHouse", // 附近租房
+    "surround_facility",
+    "surround_facility_new",
+    "surround_house_tab",
+    "surround_oldsellhouse",
+    "surround_renthouse",
+    "surround_rentoffice",
+    "surround_selloffice",
+    "thirdparty_info", // 第三方信息
+    // "traffic", // 交通出行 地铁站 公交站 停车场
+    "travelGuideRec", // 人气景点 路线 购票
+    "uploadBar",
+    "upload_bar", // 上传照片
+    "verification", // 商家已入驻
+    // "video",
+    "waistRecEntrance", // 更多人气好去处
+    "waterFallFeed", // 附近景点瀑布流
+    "waterFallFeedTitle", // 更多人气好去处
+    "yellowPageAdRecommendModule" //淘宝商品推荐
+  ];
+  if (obj?.data?.modules) {
+    if (obj?.data?.modules?.combineReviews?.data?.write_comment) {
+      // 写评论赢奖励
+      delete obj.data.modules.combineReviews.data.write_comment;
+    }
+    for (let i of items) {
+      delete obj.data.modules[i];
+    }
+  }
+} else if (url.includes("/shield/search_bff/hotword")) {
+  // 搜索框 热榜logo
+  if (obj?.data?.headerHotWord?.length > 0) {
+    obj.data.headerHotWord = [];
+  }
+} else if (url.includes("/shield/search_poi/search/sp") || url.includes("/shield/search_poi/mps")) {
+  if (obj?.data?.list_data) {
+    let list = obj.data.list_data.content[0];
+    // 详情页 底部 房产推广
+    if (list?.hookInfo) {
+      let hookData = list.hookInfo.data;
+      if (hookData?.header) {
+        delete hookData.header;
+      }
+      if (hookData?.house_info) {
+        delete hookData.house_info;
+      }
+    }
+    // 详情页 底部 订酒店
+    if (list?.map_bottom_bar?.hotel) {
+      delete list.map_bottom_bar.hotel;
+    }
+    if (list?.poi?.item_info?.tips_bottombar_button?.hotel) {
+      delete list.poi.item_info.tips_bottombar_button.hotel;
+    }
+    // 地图优惠推广
+    // if (list?.map?.main_point) {
+    //   delete list.map.main_point;
+    // }
+    if (list?.tips_operation_info) {
+      delete list.tips_operation_info;
+    }
+    if (list?.bottom?.bottombar_button?.hotel) {
+      delete list.bottom.bottombar_button.hotel;
+    }
+    // 搜索页 顶部卡片
+    if (list?.card?.card_id === "SearchCardBrand" && list?.item_type === "brandAdCard") {
+      delete list.card;
+    }
+    if (list?.card?.card_id === "NearbyGroupBuy" && list?.item_type === "toplist") {
+      delete list.card;
+    }
+    if (list?.card?.card_id === "ImageBanner" && list?.item_type === "ImageBanner") {
+      delete list.card;
+    }
+  } else if (obj?.data?.district?.poi_list) {
+    // 搜索列表详情页
+    let poi = obj.data.district.poi_list[0];
+    if (poi?.transportation) {
+      delete poi.transportation; // 订票横幅
+    }
+    if (poi?.feed_rec_tab) {
+      delete poi.feed_rec_tab; // 景点门票 酒店特惠 特色美食 休闲玩乐
+    }
+  } else if (obj?.data?.modules) {
+    if (obj?.data?.modules?.not_parse_result?.data?.list_data) {
+      let list = obj.data.modules.not_parse_result.data.list_data.content[0];
+      // 详情页 底部 房产推广
+      if (list?.hookInfo) {
+        let hookData = list.hookInfo.data;
+        if (hookData?.header) {
+          delete hookData.header;
+        }
+        if (hookData?.house_info) {
+          delete hookData.house_info;
+        }
+      }
+      // 详情页 底部 订酒店
+      if (list?.map_bottom_bar?.hotel) {
+        delete list.map_bottom_bar.hotel;
+      }
+      if (list?.poi?.item_info?.tips_bottombar_button?.hotel) {
+        delete list.poi.item_info.tips_bottombar_button.hotel;
+      }
+      // 地图优惠推广
+      // if (list?.map?.main_point) {
+      //   delete list.map.main_point;
+      // }
+      // 左上角动图推广
+      if (list?.tips_operation_info) {
+        delete list.tips_operation_info;
+      }
+      if (list?.bottom?.bottombar_button?.hotel) {
+        delete list.bottom.bottombar_button.hotel;
+      }
+    }
+    if (obj?.data?.modules?.list_data?.data) {
+      // 搜索列表
+      let list = obj.data.modules.list_data.data;
+      if (list?.content?.length > 0) {
+        // brandAdCard广告卡片 toplist_al人气榜单 高德指南
+        list.content = list.content.filter((i) => !["brandAdCard", "toplist_al"].includes(i?.item_type));
+      }
+    }
+  }
+} else if (url.includes("/shield/search_poi/sug")) {
+  if (obj?.tip_list) {
+    let newLists = [];
+    if (obj?.tip_list?.length > 0) {
+      for (let item of obj.tip_list) {
+        if (
+          ["12"].includes(item?.tip?.datatype_spec) || ["ad", "poi_ad", "toplist"].includes(item?.tip?.result_type) || ["ad", "exct_query_sug_merge_theme", "query_sug_merge_theme", "sp"].includes(item?.tip?.task_tag)
+        ) {
+          continue;
+        } else {
+          newLists.push(item);
+        }
+      }
+      obj.tip_list = newLists;
+    }
+  } else if (obj?.city_list) {
+    let newLists = [];
+    if (obj?.city_list?.length > 0) {
+      for (let item of obj.city_list) {
+        let newTips = [];
+        if (item?.tip_list?.length > 0) {
+          for (let ii of item.tip_list) {
+            if (["12"].includes(ii?.tip?.datatype_spec)) {
+              continue;
+            } else if (["ad", "poi_ad"].includes(ii?.tip?.result_type)) {
+              continue;
+            } else {
+              newTips.push(ii);
+            }
+          }
+          item.tip_list = newTips;
+        }
+        newLists.push(item);
+      }
+      obj.city_list = newLists;
+    }
+  }
+} else if (url.includes("/shield/search_poi/tips_operation_location")) {
+  // 搜索页面 底部结果上方窄横幅
+  if (obj?.data?.coupon) {
+    delete obj.data.coupon;
+  }
+  const items = [
+    "belt",
+    "common_float_bar",
+    "common_image_banner",
+    "coupon_discount_float_bar",
+    "coupon_float_bar",
+    "discount_coupon",
+    "image_cover_bar",
+    "mood_coupon_banner",
+    "operation_brand",
+    "promotion_wrap_card",
+    "tips_top_banner"
+  ];
+  if (obj?.data?.modules) {
+    for (let i of items) {
+      delete obj.data.modules[i];
+    }
+  }
+} else if (url.includes("/valueadded/alimama/splash_screen")) {
+  // 开屏广告
+  if (obj?.data?.ad?.length > 0) {
+    for (let item of obj.data.ad) {
+      item.set.setting.display_time = 0;
+      item.creative[0].start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+      item.creative[0].end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+    }
+  }
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
```
</details>

更新数量：1
**2026-11-30 00:45 · ru**

**amap.js**（新增） · +675 / -0

<details>
<summary>展开差异（+675 / -0）</summary>

```diff
@@ -0,0 +1,675 @@
+// 2026-07-21 17:50
+
+const url = $request.url;
+if (!$response.body) $done({});
+let obj = JSON.parse($response.body);
+
+if (url.includes("/aos/perception/publicTravel/beforeNavi")) {
+  if (obj?.data?.common_data?.bus_plan_bottom_event?.data?.length > 0) {
+    // 公交出行 底部卡路里数值
+    obj.data.common_data.bus_plan_bottom_event.data = [];
+  }
+  // 公交出行 底部营商推广
+  if (obj?.data?.common_data?.bus_plan_bottom_tips?.data?.length > 0) {
+    obj.data.common_data.bus_plan_bottom_tips.data = [];
+  }
+  if (obj?.data?.common_data?.bus_plan_segment_event?.data?.length > 0) {
+    // 公交出行 中转站 卡路里数值
+    obj.data.common_data.bus_plan_segment_event.data = [];
+  }
+  // 导航选择路线页面 左上角动图
+  if (obj?.data?.front_end?.assistant?.length > 0) {
+    obj.data.front_end.assistant = [];
+  }
+} else if (url.includes("/boss/car/order/content_info")) {
+  // 打车页面
+  if (obj?.data?.lubanData?.benefitsCard?.dataList?.length > 0) {
+    // 打车权益
+    obj.data.lubanData.benefitsCard.dataList = [];
+  }
+  if (obj?.data?.lubanData?.popup?.dataList?.length > 0) {
+    // 优惠弹窗
+    obj.data.lubanData.popup.dataList = [];
+  }
+  if (obj?.data?.lubanData?.skin?.dataList?.length > 0) {
+    // oss营销皮肤
+    obj.data.lubanData.skin.dataList = [];
+  }
+  if (obj?.data?.matrixData?.c3DiversionCard?.dataList?.length > 0) {
+    // 打车订单附近景点推荐列表
+    obj.data.matrixData.c3DiversionCard.dataList = [];
+  }
+  if (obj?.data?.matrixData?.DiversionCard?.dataList?.length > 0) {
+    // 打车订单附近景点推荐列表
+    obj.data.matrixData.DiversionCard.dataList = [];
+  }
+} else if (url.includes("/boss/order_web/friendly_information")) {
+  // 打车页面
+  const items = ["banners", "carouselTips", "integratedBanners", "integratedTips", "skins", "skinAndTips", "tips"];
+  if (obj?.data?.["105"]) {
+    for (let i of items) {
+      delete obj.data["105"][i];
+    }
+  }
+} else if (url.includes("/bus/plan/integrate")) {
+  // 公交列表
+  if (obj?.data?.banner_lists?.data?.length > 0) {
+    // 公交列表 顶部滚动横图
+    obj.data.banner_lists.data = [];
+  }
+  if (obj?.data?.banner_lists?.tips?.length > 0) {
+    obj.data.banner_lists.tips = [];
+  }
+  if (obj?.data?.mixed_plans?.data?.taxiPlans?.length > 0) {
+    // 公交列表 推广打车出行
+    obj.data.mixed_plans.data.taxiPlans = [];
+  }
+} else if (url.includes("/c3frontend/af-hotel/page/main")) {
+  // 酒店/民宿 景区门票 火车/飞机
+  if (obj?.data?.modules) {
+    if (obj?.data?.modules?.CouponPortalCard) {
+      delete obj.data.modules.CouponPortalCard; // 横幅推广
+    }
+    if (obj?.data?.modules?.CouponWidget) {
+      delete obj.data.modules.CouponWidget; // 右下角活动悬浮窗
+    }
+    if (obj?.data?.modules?.recommended_list) {
+      delete obj.data.modules.recommended_list; // 高德建议
+    }
+    if (obj?.data?.modules?.user_filter_card) {
+      const items = [
+        "banner", // 大横幅
+        "bannerList", // 滚动横幅推广
+        "service_data", // 全网比价 退订便捷 入住保障 资质规则
+        "sug_items_data" // 高德建议
+      ];
+      if (obj?.data?.modules?.user_filter_card?.data) {
+        if (obj?.data?.modules?.user_filter_card?.data?.search_button_data?.rightbgText) {
+          delete obj.data.modules.user_filter_card.data.search_button_data.rightbgText; // 查询按钮右上角角标
+        }
+        for (let i of items) {
+          delete obj.data.modules.user_filter_card.data[i];
+        }
+      }
+    }
+  }
+} else if (url.includes("/c3frontend/af-launch/page/main")) {
+  // 步行导航结束推广卡片
+  if (obj?.data?.modules?.C1EndNaviEngine?.data) {
+    obj.data.modules.C1EndNaviEngine.data = {};
+  }
+} else if (url.includes("/c3frontend/af-nearby/nearby")) {
+  // 附近页面
+  if (obj?.data?.modules?.banner) {
+    obj.data.modules.banner = {}; // 横版推广图片
+  }
+  if (obj?.data?.modules?.contentPoster) {
+    obj.data.modules.contentPoster = {}; // 写笔记
+  }
+} else if (url.includes("/faas/amap-navigation/card-service-plan-home")) {
+  // 路线规划页
+  if (obj?.data?.children?.length > 0) {
+    // 有schema参数的为推广
+    obj.data.children = obj.data.children.filter((i) => !i.hasOwnProperty("schema"));
+  }
+} else if (url.includes("/faas/amap-navigation/main-page")) {
+  // 首页底部卡片
+  if (obj?.data?.cardList?.length > 0) {
+    obj.data.cardList = obj.data.cardList.filter(
+      (i) =>
+      i?.dataKey === "ContinueNavigationCard" || // 继续导航
+      i?.dataKey === "FrequentLocation" || // 常去地点
+      i?.dataKey === "LoginCard" // 登陆卡片
+    );
+  }
+  if (obj?.data?.mapBizList?.length > 0) {
+    obj.data.mapBizList = obj.data.mapBizList.filter(
+      (i) => i?.dataKey === "FindCarVirtualCard" // 显示关联车辆位置
+    );
+  }
+} else if (url.includes("/perception/drive/routeInfo")) {
+  // 导航详情页
+  if (obj?.data?.tbt?.event?.length > 0) {
+    obj.data.tbt.event = obj.data.tbt.event.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+  if (obj?.data?.front_end) {
+    if (obj?.data?.front_end?.assistant) {
+      delete obj.data.front_end.assistant; // 助手皮肤
+    }
+    if (obj?.data?.front_end?.guide_tips?.length > 0) {
+      // 音乐底栏
+      obj.data.front_end.guide_tips = obj.data.front_end.guide_tips.filter((i) => i?.biz_type !== "music");
+    }
+    if (obj?.data?.front_end?.download?.length > 0) {
+      // 导航插播语音广告
+      obj.data.front_end.download = obj.data.front_end.download.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+    }
+  }
+} else if (url.includes("/perception/drive/routePlan")) {
+  // 路线规划页
+  const items = [
+    "assistant", // 左上角悬浮动图
+    "global_guide_data",
+    "route_search",
+    "start_button_tips" // 开始导航 悬浮提示 全国车道级
+  ];
+  if (obj?.data?.front_end) {
+    for (let i of items) {
+      delete obj.data.front_end[i];
+    }
+  }
+  if (obj?.data?.tbt?.event?.length > 0) {
+    // 导航插播语音广告
+    obj.data.tbt.event = obj.data.tbt.event.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+  if (obj?.data?.front_end?.download?.length > 0) {
+    // 导航插播语音广告
+    obj.data.front_end.download = obj.data.front_end.download.filter((i) => !/ads-\d+/.test(i?.dynamic_id_s));
+  }
+} else if (url.includes("/promotion-web/resource")) {
+  // 打车页面
+  const items = [
+    "alpha", // 出行优惠套餐
+    "banner",
+    "bravo", // 第三方推广 喜马拉雅月卡
+    "bubble",
+    "charlie", // 横版推广 单单立减 领专属优惠 体验问卷
+    "icon",
+    "other",
+    "popup",
+    "push", // 顶部通知 发单立享优惠
+    "tips"
+  ];
+  if (obj?.data) {
+    for (let i of items) {
+      delete obj.data[i];
+    }
+  }
+} else if (url.includes("/shield/dsp/profile/index/nodefaasv3")) {
+  // 我的页面
+  if (obj?.data) {
+    if (obj?.data?.tipData) {
+      delete obj.data.tipData;
+    }
+    // delete obj.data.footPrintV2; // 足迹
+    if (obj?.data?.memberInfo) {
+      delete obj.data.memberInfo; // 成就勋章 lv1见习达人
+    }
+    if (obj?.data?.topMixedCard) {
+      delete obj.data.topMixedCard; // 顶部足迹、贡献卡片
+    }
+    if (obj?.data?.cardList?.length > 0) {
+      obj.data.cardList = obj.data.cardList.filter((i) => i?.dataKey === "MyOrderCard");
+    }
+  }
+} else if (url.includes("/shield/frogserver/aocs/updatable/")) {
+  // 整体图层
+  const items = [
+    "EndNaviC3AdCard",
+    "Naviendpage_Searchwords",
+    "SplashScreenControl",
+    "TipsTaxiButton", // 选路线页面 打车图标
+    "amapCoin",
+    "favorites_info", // 收藏夹顶部横图推广
+    "feedback_banner", // 店主专属通道
+    "footprint", // 足迹
+    "his_input_tip",
+    "home_business_position_config", // 首页右上角动图
+    "hotel_activity",
+    "hotel_fillin_opt",
+    "hotel_loop",
+    // "hotel_portal", // 附近-酒店-页面布局
+    "hotel_tipsicon",
+    "hotsaleConfig", // 酒店限时抢购
+    "landing_page_info", // 发现吃喝玩乐好去处
+    "map_weather_switch", // 天气
+    "maplayers", // 赏花地图
+    "navi_end", // 导航结束 领油滴
+    "nearby_business_popup",
+    "nearby_map_entry_guide",
+    "nearby_map_pull_down_guide",
+    "operation_layer", // 首页右上角图层
+    "poi_rec",
+    // "preword",
+    "route_banner", // 搜索路线 免费抽机票
+    "routeresult_banner",
+    // "search_homepage",
+    // "search_keyword",
+    // "search_moni",
+    // "search_perf",
+    // "search_poi_recommend",
+    // "search_service_adcode",
+    // "search_word",
+    "sportsGroupConfig",
+    "sportsHealthConfig",
+    "sportsHomeConfig",
+    "sportsRouteConfig",
+    "sportsTaskConfig",
+    "sports_walk",
+    "small_biz_b2b_kb", // 入驻高德
+    "small_biz_case", // 推广
+    "small_biz_fun",
+    "small_biz_index",
+    "small_biz_news",
+    "splashscreen",
+    "splashview_config",
+    "sur_bar", // 十一特惠
+    "taxi_activity", // 打车活动
+    "testflight_adiu",
+    "tf_remind", // tf测试版
+    "tips_bar_black_list",
+    "vip"
+  ];
+  if (obj?.data) {
+    for (let i of items) {
+      if (obj?.data?.[i]) {
+        obj.data[i] = {
+          status: 1,
+          version: "",
+          value: ""
+        };
+      }
+    }
+  }
+} else if (url.includes("/shield/search/common/coupon/info")) {
+  if (obj?.data) {
+    obj.data = {};
+  }
+} else if (url.includes("/shield/search/nearbyrec_smart")) {
+  // 附近页面
+  const items = ["head", "search_hot_words", "feed_rec"];
+  if (obj?.data?.modules?.length > 0) {
+    if (obj?.data?.modules?.length > 0) {
+      obj.data.modules = obj.data.modules.filter((i) => items?.includes(i));
+    }
+  }
+} else if (url.includes("/shield/search/poi/detail")) {
+  // 搜索结果 模块详情
+  const items = [
+    "CouponBanner", // 高德红包
+    "CouponPush", // 团购优惠券
+    "activityRecommendation", // 高德快报
+    // "anchor",
+    "adStoreBigBannerModule", // 广告横幅 打车券之类的
+    "adv_compliance_info", // 服务提供方
+    "adv_gift",
+    // "base_info",
+    "bigListBizRec", // 周边景点推荐 三张景点大图
+    "bottomDescription", // 底部描述 高德酒店 全网比价
+    // "brand_introduction",
+    "brand_service", // 品牌服务
+    "brand_shop_bar",
+    // "brand_story",
+    "businessQualifications", // 服务须知
+    "carServiceCard", // 车主中心
+    "checkIn",
+    "check_in", // 足迹打卡
+    "cityCardFeed", // 景点卡片
+    // "cityPhoto", // 城市照片
+    "city_discount", // 专业老师在线答疑
+    "claim", // 立即认领 管理店铺
+    "co_branded_card",
+    "collector_guide", // 游玩的图文指南
+    "commonAiAgent", // ai门店助手
+    "commonGoodsShelf", // 商品信息
+    "commonHkfMiniPortal", // 订火车票
+    "common_coupon_bar", // 领券条幅 新客专享 省钱卡
+    "common_coupon_card", // 优惠券卡片
+    // "companyInfo", // 简介
+    "comprehensiveEditEntrance", // 编辑地点信息
+    // "consultancy",
+    "contributor", // 地点贡献
+    // "coupon_allowance",
+    // "coupon_entrance",
+    "cpt_service_shop", //买卖二手房
+    // "craftsman_entry",
+    // "crowd_index", // 人流量情况
+    "dayTripList", // 热门一日游
+    // "detailFeedCommodity",
+    // "detail_bottom_shop_service",
+    "discount_commodity", // 优惠团购
+    "divergentRecommendModule", // 你可能还喜欢
+    "enhanceCustomerServiceFixedBottom", // 品牌服务专区
+    "enhanceCustomerServicePoiModule", // 品牌服务专区
+    // "evaluate", // 高德出行评分
+    // "events",
+    "everyOneToSee", // 大家还在看
+    "feedback", // 问题反馈
+    "first_surround_estate_tab", // 周边小区
+    // "floor_guide_second", // 楼层导览
+    // "footer_logo",
+    "footer_tel_button",
+    // "foreclosurehouse",
+    // "gallery_info", // 现场照片
+    "ggc_entry", // 优惠券横幅
+    "hkfMiniPortal", // 订票页面 飞机 火车 汽车
+    "hkfCalendarRecommend", // 春节火车票
+    "horizontalGoodsShelf",
+    "hospital_strategy", // 就医攻略
+    "hotPlay", // 热门玩法
+    "hot_new_house_estate",
+    "hot_shop",
+    "hotelCoupon",
+    "hotelList", // 热门酒店
+    "hotelMustRead", // 订房必读
+    // "hotelRooms", // 酒店所有房间
+    // "hourHotelRooms", // 钟点房
+    "houseAgentService", // 买卖房屋经纪人
+    // "houseEvaluationInfo", // 小区居住指数
+    "houseList",
+    "houseOfficeBrandIntroduction",
+    "houseOfficeInfo",
+    "houseOfficeNotice",
+    "houseOfficeService",
+    "houseShelf", // 小区在售房源
+    "house_apart_info",
+    "house_buying_agent",
+    "house_coupon",
+    "house_cp_clues",
+    "house_cpt_coupon",
+    "house_cpt_grab",
+    "house_price",
+    "house_price_v2", // 小区房屋售价
+    "house_rent_sale_agency",
+    // "human_traffic", // 人流量情况 有统计图
+    "image_banner",
+    "kaMarketingCampaign", // 附近品牌动态
+    "kaProductMixServiceShelf", // 骑手送药上门
+    "ka_not_enter", // 移动办卡 套餐服务
+    "legSameIndustryRecEntrance", // 全城最热景点推荐
+    "legal_document", // 房源法律信息
+    "listBizRec_1",
+    "listBizRec_2", // 周边餐饮
+    "matrix_banner", // 高德车服
+    "merchantSettlement", // 商家店铺管理
+    "membership", // 高德菲住卡 会员项目
+    "mini_hook_shelf", // 购票迷你模块
+    "movie_info", // 优惠购票 景点宣传片
+    "multi_page_anchor", // 二级导航菜单 门票 评论 推荐
+    // "navbarMore", // 右上角三点
+    "nearbyGoodCar", // 附近热门新车
+    "nearbyRecommendModule", // 周边推荐
+    "nearby_house",
+    "nearby_new_house_estate",
+    "nearby_office_estate",
+    "nearby_old_sell_estate",
+    "nearby_play_rec", // 附近玩乐项目
+    "newGuest", // 新客专享
+    "newRelatedRecommends", // 探索周边
+    "new_operation_banner", // 精选活动 高德的推广
+    "newsellhouse",
+    // "normal_nav_bar", // 右上角图标 客服 反馈
+    // "notification",
+    "officerenthouse",
+    "officesellhouse",
+    "official_account", // 其他平台官方账号
+    "official_account_hospital", // 官方渠道 支付宝小程序
+    "oldsellhouse",
+    // "opentime", // 营业时间
+    "operation_banner", // 横版图片推广
+    "operator_card",
+    "packageShelf", // 附近酒景推荐
+    "parentBizRec",
+    "parentPoiRecEntrance", // 所在商圈
+    "platformCustomerCommonModule", // 众安保险赔付
+    "platformCustomerComplianceInfo", // 保险公司信息
+    "poiDetailBottomBar",
+    "poiDetailBottomBarOperation",
+    "poiDetailCommonConfig",
+    "poiDetailNewBeltCardV2",
+    "poiDetailNewBeltV2", // 金秋出行 横幅
+    "poiDetailWaterFeed", // 附近景点瀑布流 新
+    "poiDetailWaterFeedTitle", // 更多人气好去处 新
+    "poster_banner",
+    // "poi_intercept",
+    "portal_entrance", // 高德旅游版块 引流到旅游频道
+    // "question_answer_card", // 问问 地点附近的热门问题
+    "quickLink", // 地点详情页图标 酒店 景点 热榜
+    "quickLinksPortal", // 房产频道
+    "relatedRecommends", // 附近同类型酒店
+    // "realtorRealStep",
+    "renthouse",
+    "rentSaleHouse", // 小区买卖房屋
+    "rentsaleagencyv2",
+    "rentsaleagencyv3",
+    "rentsalehouse",
+    "residentialOwners", // 小区业主
+    "retainInfo", // 回收二手车
+    "reviews", // 用户评价
+    // "roomSelect", // 选择订房日期 悬浮菜单
+    "sameIndustryRecommendModule",
+    "sameIndustry2RecommendModule",
+    // "same_price_new_estate",
+    "scenic_coupon", // 优惠券过期提示
+    "scenic_filter", // 购票悬浮菜单 可定明日 随时退
+    // "scenic_guide",
+    // "scenic_helper", // 景区助手 开放时间 旺季 淡季
+    // "scenic_knowledge",
+    "scenic_lifeservices", // 吃住购娱 餐厅 购物
+    "scenic_mustplay", // 必游景点 四张景点大图
+    // "scenic_parking",
+    "scenic_play_guide", // 景区攻略 游玩攻略 交通攻略
+    "scenic_recommend", // 景点建议
+    // "scenic_route",
+    // "scenic_route_intelligent", // 推荐游玩线路
+    // "scenic_service",
+    // "scenic_ski", // 滑雪攻略 雪道数量 设施及服务
+    // "scenic_story",
+    // "scenic_ticket", // 购票
+    // "scenic_ticket_activity", // 购票活动
+    "scenic_voice", // 语音讲解 付费的项目
+    "searchPlaMap", // 周边推荐
+    "second_surround_estate_tab", // 周边房产
+    "service_shop", // 中介门店
+    "shopBaseCase", // 小区装修案例
+    "shopStdActivity", // 店铺活动
+    "shopStructGift", // 礼品广告位
+    // "shop_news",
+    "shoppingMallEvent", // 逛街必看
+    "similarShelfRecommend", // 看过这里的人也喜欢
+    "similarShopRecommend", // 附近相似店铺推荐
+    "smallListBizRec", // 周边热门酒店
+    "smallOrListBizRec",
+    "societyPublicExperience", // 地图共建
+    "subscription", // 商家号
+    // "surroundFacilityInfo", // 小区周边配套
+    "surroundHouseTab", //周边房源
+    "surroundOldSellHouse", // 同城二手房
+    "surroundRentHouse", // 附近租房
+    "surround_facility",
+    "surround_facility_new",
+    "surround_house_tab",
+    "surround_oldsellhouse",
+    "surround_renthouse",
+    "surround_rentoffice",
+    "surround_selloffice",
+    "thirdparty_info", // 第三方信息
+    // "traffic", // 交通出行 地铁站 公交站 停车场
+    "travelGuideRec", // 人气景点 路线 购票
+    "uploadBar",
+    "upload_bar", // 上传照片
+    "verification", // 商家已入驻
+    // "video",
+    "waistRecEntrance", // 更多人气好去处
+    "waterFallFeed", // 附近景点瀑布流
+    "waterFallFeedTitle", // 更多人气好去处
+    "yellowPageAdRecommendModule" //淘宝商品推荐
+  ];
+  if (obj?.data?.modules) {
+    if (obj?.data?.modules?.combineReviews?.data?.write_comment) {
+      // 写评论赢奖励
+      delete obj.data.modules.combineReviews.data.write_comment;
+    }
+    for (let i of items) {
+      delete obj.data.modules[i];
+    }
+  }
+} else if (url.includes("/shield/search_bff/hotword")) {
+  // 搜索框 热榜logo
+  if (obj?.data?.headerHotWord?.length > 0) {
+    obj.data.headerHotWord = [];
+  }
+} else if (url.includes("/shield/search_poi/search/sp") || url.includes("/shield/search_poi/mps")) {
+  if (obj?.data?.list_data) {
+    let list = obj.data.list_data.content[0];
+    // 详情页 底部 房产推广
+    if (list?.hookInfo) {
+      let hookData = list.hookInfo.data;
+      if (hookData?.header) {
+        delete hookData.header;
+      }
+      if (hookData?.house_info) {
+        delete hookData.house_info;
+      }
+    }
+    // 详情页 底部 订酒店
+    if (list?.map_bottom_bar?.hotel) {
+      delete list.map_bottom_bar.hotel;
+    }
+    if (list?.poi?.item_info?.tips_bottombar_button?.hotel) {
+      delete list.poi.item_info.tips_bottombar_button.hotel;
+    }
+    // 地图优惠推广
+    // if (list?.map?.main_point) {
+    //   delete list.map.main_point;
+    // }
+    if (list?.tips_operation_info) {
+      delete list.tips_operation_info;
+    }
+    if (list?.bottom?.bottombar_button?.hotel) {
+      delete list.bottom.bottombar_button.hotel;
+    }
+    // 搜索页 顶部卡片
+    if (list?.card?.card_id === "SearchCardBrand" && list?.item_type === "brandAdCard") {
+      delete list.card;
+    }
+    if (list?.card?.card_id === "NearbyGroupBuy" && list?.item_type === "toplist") {
+      delete list.card;
+    }
+    if (list?.card?.card_id === "ImageBanner" && list?.item_type === "ImageBanner") {
+      delete list.card;
+    }
+  } else if (obj?.data?.district?.poi_list) {
+    // 搜索列表详情页
+    let poi = obj.data.district.poi_list[0];
+    if (poi?.transportation) {
+      delete poi.transportation; // 订票横幅
+    }
+    if (poi?.feed_rec_tab) {
+      delete poi.feed_rec_tab; // 景点门票 酒店特惠 特色美食 休闲玩乐
+    }
+  } else if (obj?.data?.modules) {
+    if (obj?.data?.modules?.not_parse_result?.data?.list_data) {
+      let list = obj.data.modules.not_parse_result.data.list_data.content[0];
+      // 详情页 底部 房产推广
+      if (list?.hookInfo) {
+        let hookData = list.hookInfo.data;
+        if (hookData?.header) {
+          delete hookData.header;
+        }
+        if (hookData?.house_info) {
+          delete hookData.house_info;
+        }
+      }
+      // 详情页 底部 订酒店
+      if (list?.map_bottom_bar?.hotel) {
+        delete list.map_bottom_bar.hotel;
+      }
+      if (list?.poi?.item_info?.tips_bottombar_button?.hotel) {
+        delete list.poi.item_info.tips_bottombar_button.hotel;
+      }
+      // 地图优惠推广
+      // if (list?.map?.main_point) {
+      //   delete list.map.main_point;
+      // }
+      // 左上角动图推广
+      if (list?.tips_operation_info) {
+        delete list.tips_operation_info;
+      }
+      if (list?.bottom?.bottombar_button?.hotel) {
+        delete list.bottom.bottombar_button.hotel;
+      }
+    }
+    if (obj?.data?.modules?.list_data?.data) {
+      // 搜索列表
+      let list = obj.data.modules.list_data.data;
+      if (list?.content?.length > 0) {
+        // brandAdCard广告卡片 toplist_al人气榜单 高德指南
+        list.content = list.content.filter((i) => !["brandAdCard", "toplist_al"].includes(i?.item_type));
+      }
+    }
+  }
+} else if (url.includes("/shield/search_poi/sug")) {
+  if (obj?.tip_list) {
+    let newLists = [];
+    if (obj?.tip_list?.length > 0) {
+      for (let item of obj.tip_list) {
+        if (
+          ["12"].includes(item?.tip?.datatype_spec) || ["ad", "poi_ad", "toplist"].includes(item?.tip?.result_type) || ["ad", "exct_query_sug_merge_theme", "query_sug_merge_theme", "sp"].includes(item?.tip?.task_tag)
+        ) {
+          continue;
+        } else {
+          newLists.push(item);
+        }
+      }
+      obj.tip_list = newLists;
+    }
+  } else if (obj?.city_list) {
+    let newLists = [];
+    if (obj?.city_list?.length > 0) {
+      for (let item of obj.city_list) {
+        let newTips = [];
+        if (item?.tip_list?.length > 0) {
+          for (let ii of item.tip_list) {
+            if (["12"].includes(ii?.tip?.datatype_spec)) {
+              continue;
+            } else if (["ad", "poi_ad"].includes(ii?.tip?.result_type)) {
+              continue;
+            } else {
+              newTips.push(ii);
+            }
+          }
+          item.tip_list = newTips;
+        }
+        newLists.push(item);
+      }
+      obj.city_list = newLists;
+    }
+  }
+} else if (url.includes("/shield/search_poi/tips_operation_location")) {
+  // 搜索页面 底部结果上方窄横幅
+  if (obj?.data?.coupon) {
+    delete obj.data.coupon;
+  }
+  const items = [
+    "belt",
+    "common_float_bar",
+    "common_image_banner",
+    "coupon_discount_float_bar",
+    "coupon_float_bar",
+    "discount_coupon",
+    "image_cover_bar",
+    "mood_coupon_banner",
+    "operation_brand",
+    "promotion_wrap_card",
+    "tips_top_banner"
+  ];
+  if (obj?.data?.modules) {
+    for (let i of items) {
+      delete obj.data.modules[i];
+    }
+  }
+} else if (url.includes("/valueadded/alimama/splash_screen")) {
+  // 开屏广告
+  if (obj?.data?.ad?.length > 0) {
+    for (let item of obj.data.ad) {
+      item.set.setting.display_time = 0;
+      item.creative[0].start_time = 3818332800; // Unix 时间戳 2090-12-31 00:00:00
+      item.creative[0].end_time = 3818419199; // Unix 时间戳 2090-12-31 23:59:59
+    }
+  }
+}
+
+$done({
+  body: JSON.stringify(obj)
+});
```
</details>

更新数量：1
