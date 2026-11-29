# 更新记录

**2026-11-29 20:01 · D**

**test.js**（修改） · +4887 / -403

<details>
<summary>展开差异（+4887 / -403）</summary>

```diff
--- 旧版
+++ 新版
@@ -1,430 +1,4914 @@
-// Generated from modules/youtube/src/ and assets/; run npm run build --workspace youtube.
-(() => {
-  const CONFIG_KEY = "YouTubeConfig";
-  const QUALITY_KEY = "YouTubeQuality";
-
-  function readConfig(key = CONFIG_KEY, limit = Infinity) {
-    // I/O errors must propagate: a failed read is not an empty configuration.
-    const stored = $persistentStore.read(key);
-    if (typeof stored === "string" && stored.length > limit) return {};
-    try {
-      const value = JSON.parse(stored || "{}");
-      return value && typeof value === "object" && !Array.isArray(value) ? value : {};
-    } catch {
-      return {};
-    }
-  }
-
-  function writeConfig(config, key = CONFIG_KEY) {
-    return $persistentStore.write(JSON.stringify(config), key);
-  }
-
-  function concatBytes(chunks) {
-    const result = new Uint8Array(chunks.reduce((n, b) => n + b.length, 0));
-    let offset = 0;
-    for (const bytes of chunks) {
-      result.set(bytes, offset);
-      offset += bytes.length;
-    }
-    return result;
-  }
-
-  function sameBytes(a, b) {
-    return a === b || (a.length === b.length && a.every((value, i) => value === b[i]));
-  }
-
-  function varint(value) {
-    const bytes = [];
-    do {
-      bytes.push((value % 128) | (value > 127 ? 128 : 0));
-      value = Math.floor(value / 128);
-    } while (value);
-    return new Uint8Array(bytes);
-  }
-
-  function wireFields(bytes) {
-    const fields = [];
-    let offset = 0;
-
-    function read() {
-      let value = 0,
-        scale = 1;
-      for (let i = 0; i < 5; i++) {
-        if (offset >= bytes.length) throw new Error("Truncated protobuf varint");
-        const byte = bytes[offset++];
-        value += (byte & 127) * scale;
-        if (!(byte & 128)) {
-          if (value > 0xffffffff) throw new Error("Protobuf length/tag overflow");
-          return value;
-        }
-        scale *= 128;
-      }
-      throw new Error("Invalid protobuf varint");
-    }
-    while (offset < bytes.length) {
-      const start = offset,
-        tag = read(),
-        no = Math.floor(tag / 8),
-        wire = tag % 8;
-      if (!no) throw new Error("Invalid protobuf field");
-      let payloadStart = offset;
-      if (wire === 2) {
-        const length = read();
-        payloadStart = offset;
-        offset += length;
-      } else if (wire === 1) offset += 8;
-      else if (wire === 5) offset += 4;
-      else if (wire === 0) {
-        let count = 0,
-          byte;
-        do {
-          if (offset >= bytes.length || count++ === 10) throw new Error("Invalid protobuf integer");
-          byte = bytes[offset++];
-          if (count === 10 && byte > 1) throw new Error("Protobuf integer overflow");
-        } while (byte & 128);
-      } else throw new Error("Unsupported protobuf wire type " + wire);
-      if (offset > bytes.length) throw new Error("Truncated protobuf field");
-      fields.push({
-        no,
-        wire,
-        data: bytes.subarray(payloadStart, offset),
-        raw: bytes.subarray(start, offset),
-      });
-    }
-    return fields;
-  }
-
-  function readInteger(bytes) {
-    let value = 0,
-      scale = 1;
-    for (const byte of bytes) {
-      value += (byte & 127) * scale;
-      scale *= 128;
-    }
-    return value;
-  }
-
-  function readOptions(defaults = {}) {
-    return {
-      ...defaults,
-      ...parseArguments()
+// Built at: 2026/11/5 22:23:03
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
+function Pn(a) {
+  return typeof a != "object" || a === null ? String(a) : a instanceof Error ? `${a.toString()} ${JSON.stringify({stack:a.stack})}` : Array.isArray(a) ? JSON.stringify(a) : typeof a.toString == "function" && a.toString !== Object.prototype.toString ? a.toString() : JSON.stringify(a)
+}
+
+function xn() {
+  let a = "";
+  return typeof $environment < "u" && $environment["device-model"] ? a = $environment["device-model"] : typeof $loon < "u" && (a = $loon), a
+}
+
+function be(a) {
+  return $utils.ungzip(a)
+}
+var On = (i => (i[i.DEBUG = 1] = "DEBUG", i[i.INFO = 2] = "INFO", i[i.WARN = 3] = "WARN", i[i.ERROR = 4] = "ERROR", i[i.OFF = 5] = "OFF", i))(On || {}),
+  P = class {
+    static level = 4;
+    static setLevel(e) {
+      this.level = Number(e) || On[e.toUpperCase()] || 4
+    }
+    static log(...e) {
+      console.log(e.map(t => Pn(t)).join(" "))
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
+      this.setVal(e, JSON.stringify(t))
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
+        e.code !== 0 && P.error(e.toString());
+        return
+      }
+      P.error(e, this.toString())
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
+    setupArgument(e) {
+      if (Object.assign(this.argument, e), typeof $argument == "string") try {
+        Object.assign(this.argument, JSON.parse($argument))
+      } catch (t) {
+        P.log(t)
+      }
+    }
+    getVal(e) {
+      return $persistentStore.read(e)
+    }
+    setVal(e, t) {
+      $persistentStore.write(t, e)
+    }
+    fetch(e) {
+      let {
+        method: t,
+        body: n,
+        timeout: r = 5,
+        ...i
+      } = e;
+      return new Promise((f, o) => {
+        $httpClient[t.toLowerCase()]({
+          ...i,
+          body: n,
+          "binary-mode": he(n),
+          timeout: r
+        }, (s, l, d) => {
+          if (s) return o(s);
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
+        mediaUrl: o,
+        dismiss: s,
+        sound: l = !0
+      } = r, d = {
+        url: i,
+        text: f,
+        "media-url": o,
+        "auto-dismiss": s,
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
+    setupArgument(e) {
+      super.setupArgument(e), typeof $argument == "object" && Object.assign(this.argument, $argument)
+    }
+    fetch(e) {
+      return e.timeout = (e.timeout ?? 5) * 1e3, e.alpn = "h2", super.fetch(e)
+    }
+    notify(e = "", t = "", n = "", r = {}) {
+      let {
+        openUrl: i,
+        mediaUrl: f,
+        clipboard: o,
+        delay: s
+      } = r, l = {
+        openUrl: i,
+        mediaUrl: f,
+        clipboard: o
+      };
+      $notification.post(e, t, n, l, s)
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
+var Un = (a, e) => e().then(() => {
+  a.state.type = "response"
+});
+var Wn = async (a, e) => {
+  let t = a.response.bodyBytes;
+  a.response.bodyBytes = t[0] ? be(t.subarray(5)) : t.subarray(5), await e(), t = a.response.bodyBytes;
+  let n = t.length,
+    r = new Uint8Array(5 + n);
+  r[0] = 0, r[1] = n >>> 24, r[2] = n >>> 16 & 255, r[3] = n >>> 8 & 255, r[4] = n & 255, r.set(t, 5), a.response.bodyBytes = r
+};
+var Vn = a => (e, t) => (e.setupArgument(a), P.setLevel(String(e.argument.logLevel)), P.debug("[Argument]", e.argument), t());
+var L = Vn({
+    displayUpList: "show",
+    purifyComment: !0,
+    sponsorBlock: !0
+  }),
+  we = (a, e) => {
+    a.state.biliVariant = "universal", a.state.biliVersion = 0, a.state.isDanmakuAirborneEffective = !1;
+    let n = (a.request.headers["user-agent"] || "").match(/bili-(?<variant>[^/]+)\/(?<version>\d+)/);
+    return n?.groups && (a.state.biliVariant = n.groups.variant, a.state.biliVersion = Number(n.groups.version)), a.state.biliVersion < 917e5 && (a.state.isDanmakuAirborneEffective = !0), e()
+  },
+  En = (a, e) => e().then(() => {
+    if (a.response.h2_trailers !== void 0 || a.request.headers.te !== "trailers") return;
+    let t = a.response.headers;
+    Object.hasOwn(t, "grpc-status") || (a.response.headers = {
+      ...t,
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
+var Pi = (a, e) => e.path === a.path,
+  Cn = (a, e) => e.request.url.endsWith(a.path);
+var J = class {
+  stack = [];
+  matchPath;
+  constructor(e = {}) {
+    this.matchPath = e.matchPath || Pi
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
+  notFound() {
+    return (e, t) => t().then(() => {
+      if (!e.state.route) throw new Error("Unexpected request")
+    })
+  }
+  match(e) {
+    let t = {
+      path: [],
+      pathAndMethod: [],
+      route: !1
     };
+    for (let n of this.stack)(n.path === "" || this.matchPath(n, e)) && (t.path.push(n), (n.methods.length === 0 || n.methods.includes(e.method)) && (t.pathAndMethod.push(n), n.methods.length > 0 && (t.route = !0)));
+    return t
+  }
+  register(e, t, n) {
+    if (Array.isArray(e))
+      for (let r of e) this.stack.push(new M(r, t, n));
+    else this.stack.push(new M(e, t, n));
+    return this
   }
-  // $argument is a string in Surge (JSON), an object in Loon ($argument.xxx).
-  function parseArguments() {
-    if (typeof $argument === "string") {
-      if (!$argument || $argument.includes("{{{")) return {};
-      try {
-        return coerceValues(JSON.parse($argument));
-      } catch {
-        return {};
-      }
-    }
-    if ($argument && typeof $argument === "object") return coerceValues({
-      ...$argument
-    });
-    return {};
-  }
-  // Loon passes every value as a string; "false" must not stay truthy.
-  function coerceValues(values) {
-    const result = {};
-    for (const [key, value] of Object.entries(values)) {
-      if (typeof value !== "string") {
-        result[key] = value;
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
+function An(a) {
+  return a !== null && typeof a == "object" && !Array.isArray(a)
+}
+var O = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/".split(""),
+  Y = [];
+for (let a = 0; a < O.length; a++) Y[O[a].charCodeAt(0)] = a;
+Y[45] = O.indexOf("+");
+Y[95] = O.indexOf("/");
+
+function Sn(a) {
+  let e = a.length * 3 / 4;
+  a[a.length - 2] == "=" ? e -= 2 : a[a.length - 1] == "=" && (e -= 1);
+  let t = new Uint8Array(e),
+    n = 0,
+    r = 0,
+    i, f = 0;
+  for (let o = 0; o < a.length; o++) {
+    if (i = Y[a.charCodeAt(o)], i === void 0) switch (a[o]) {
+      case "=":
+        r = 0;
+      case `
+`:
+      case "\r":
+      case "	":
+      case " ":
         continue;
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
+function Fn(a) {
+  let e = "",
+    t = 0,
+    n, r = 0;
+  for (let i = 0; i < a.length; i++) switch (n = a[i], t) {
+    case 0:
+      e += O[n >> 2], r = (n & 3) << 4, t = 1;
+      break;
+    case 1:
+      e += O[r | n >> 4], r = (n & 15) << 2, t = 2;
+      break;
+    case 2:
+      e += O[r | n >> 6], e += O[n & 63], t = 0;
+      break
+  }
+  return t && (e += O[r], e += "=", t == 1 && (e += "=")), e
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
+        data: o
       }
-      const text = value.trim().toLowerCase();
-      if (text === "true") result[key] = true;
-      else if (text === "false") result[key] = false;
-      else if (text !== "" && !Number.isNaN(Number(text))) result[key] = Number(text);
-      else result[key] = value;
-    }
-    return result;
-  }
-
-  function platformKey(request) {
-    return Object.entries(request.headers ?? {}).some(
-        ([name, value]) => name.toLowerCase() === "user-agent" && /music/i.test(value),
-      ) ?
-      "youtubeMusic" :
-      "youtube";
-  }
-
-  function keyCandidates(stored) {
-    if (!stored) return [];
-    return [stored, ...(Array.isArray(stored.previous) ? stored.previous.slice(0, 3) : [])].filter(
-      (pair) =>
-      pair &&
-      typeof pair.clientKey === "string" &&
-      typeof pair.encryptKey === "string" &&
-      pair.clientKey.length > 0 &&
-      pair.clientKey.length <= 5500 &&
-      pair.encryptKey.length > 0 &&
-      pair.encryptKey.length <= 5500,
-    );
-  }
-
-  function clearKeys(platform, expected) {
-    if (platform === undefined || expected === undefined) return;
-    const config = readConfig();
-    if (!Object.hasOwn(config, platform)) return;
-    const current = config[platform];
-    const snapshot = expected;
-    if (JSON.stringify(current) === JSON.stringify(snapshot)) {
-      delete config[platform];
-      return writeConfig(config);
-    }
-  }
-
-  function bytesField(bytes, number, unique = false) {
-    let first;
-    for (const field of wireFields(bytes)) {
-      if (field.no !== number || field.wire !== 2) continue;
-      if (!unique) return field.data;
-      if (first) return;
-      first = field.data;
-    }
-    return first;
-  }
-
-  function decodeBase64(value) {
-    const normalized = value.replace(/[-_\s=]/g, (character) => (character === "-" ? "+" : character === "_" ? "/" : ""));
-    // Preserve the existing decoder's ignored final six bits; validate that character too.
-    const partial = normalized.length % 4 === 1;
-    const bytes = Uint8Array.fromBase64(partial ? normalized + "A" : normalized);
-    return partial ? bytes.subarray(0, -1) : bytes;
-  }
-
-  const QUALITY_LIMIT = 64 * 1024;
-
-  function validQuality(value) {
-    const record = value;
-    return !!(
-      record &&
-      typeof record === "object" &&
-      !Array.isArray(record) &&
-      Number.isInteger(record.height) &&
-      record.height > 0 &&
-      record.height <= 0x7fffffff &&
-      Array.isArray(record.itags) &&
-      record.itags.length > 0 &&
-      record.itags.length <= 256 &&
-      record.itags.every((itag) => Number.isInteger(itag) && itag > 0 && itag <= 0xffffffff) &&
-      new Set(record.itags).size === record.itags.length &&
-      (record.premiumItags === undefined ||
-        (Array.isArray(record.premiumItags) &&
-          record.premiumItags.length <= record.itags.length &&
-          new Set(record.premiumItags).size === record.premiumItags.length &&
-          record.premiumItags.every((itag) => record.itags.includes(itag))))
-    );
-  }
-
-  function setQuality(bytes, quality) {
-    // A fresh manual selection plus sticky resolution prevents ABR downgrades.
-    // Without a matching catalogue, retain the higher-quality preference.
-    const values = new Map(
-        quality ? [
-          [13, 0],
-          [14, 2],
-          [16, quality.height],
-          [21, quality.height],
-          [26, 3],
-          [30, 0],
-        ] : [
-          [16, 4320],
-          [26, 1],
-          [30, 0],
-        ],
-      ),
-      seen = new Set(),
-      chunks = [];
-    let changed = false;
-    for (const field of wireFields(bytes)) {
-      const value = field.wire === 0 ? values.get(field.no) : undefined;
-      if (value !== undefined) {
-        if (readInteger(field.data) === value) chunks.push(field.raw);
-        else {
-          chunks.push(varint(field.no * 8), varint(value));
-          changed = true;
-        }
-        seen.add(field.no);
-      } else chunks.push(field.raw);
-    }
-    for (const [no, value] of values)
-      if (!seen.has(no)) {
-        chunks.push(varint(no * 8), varint(value));
-        changed = true;
-      }
-    return changed ? concatBytes(chunks) : bytes;
-  }
-
-  function preferInitialQuality(bytes) {
-    // OnesieRequest carries ClientAbrState at field 2, before initial media.
-    // Keep the encrypted request and signed configuration byte-for-byte intact.
-    const fields = wireFields(bytes);
-    const states = fields.filter((field) => field.no === 2 && field.wire === 2);
-    if (states.length !== 1) return bytes;
-    const state = states[0];
-    const output = setQuality(state.data, undefined);
-    return output === state.data ?
-      bytes :
-      concatBytes(
-        fields.map((field) => (field === state ? concatBytes([varint(18), varint(output.length), output]) : field.raw)),
-      );
+      of a.list(n)) r.tag(i, f).raw(o)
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
+function Dn() {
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
   }
+  throw new Error("invalid varint")
+}
 
-  function selectQuality(fields, url) {
-    try {
-      const match = /[?&]id=([^&]+)/.exec(url);
-      if (!match) return;
-      const config = fields.find((field) => field.no === 5 && field.wire === 2);
-      const signed = config && bytesField(config.data, 1);
-      if (!signed?.length) return;
-      const quality = readConfig(QUALITY_KEY, QUALITY_LIMIT)?.[decodeURIComponent(match[1])];
-      if (!validQuality(quality)) return;
-      // Copy complete IDs from this request's allowed list; never invent an
-      // itag, timestamp, tag or authorization, nor modify the signed config.
-      const formats = [],
-        premium = [];
-      for (const field of wireFields(signed)) {
-        if (field.no !== 6 || field.wire !== 2) continue;
-        const itag = wireFields(field.data).find((field) => field.no === 1 && field.wire === 0);
-        if (!itag) continue;
-        const id = readInteger(itag.data);
-        if (!quality.itags.includes(id)) continue;
-        formats.push(field.data);
-        if (quality.premiumItags?.includes(id)) premium.push(field.data);
-      }
-      return formats.length ? {
-          height: quality.height,
-          formats: premium.length ? premium : formats,
-        } :
-        undefined;
-    } catch {
-      return undefined;
+function z(a, e, t) {
+  for (let i = 0; i < 28; i = i + 7) {
+    let f = a >>> i,
+      o = !(!(f >>> 7) && e == 0),
+      s = (o ? f | 128 : f) & 255;
+    if (t.push(s), !o) return
+  }
+  let n = a >>> 28 & 15 | (e & 7) << 4,
+    r = e >> 3 != 0;
+  if (t.push((r ? n | 128 : n) & 255), !!r) {
+    for (let i = 3; i < 31; i = i + 7) {
+      let f = e >>> i,
+        o = !!(f >>> 7),
+        s = (o ? f | 128 : f) & 255;
+      if (t.push(s), !o) return
     }
+    t.push(e >>> 31 & 1)
+  }
+}
+var Z = 65536 * 65536;
+
+function ke(a) {
+  let e = a[0] == "-";
+  e && (a = a.slice(1));
+  let t = 1e6,
+    n = 0,
+    r = 0;
+
+  function i(f, o) {
+    let s = Number(a.slice(f, o));
+    r *= t, n = n * t + s, n >= Z && (r = r + (n / Z | 0), n = n % Z)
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
+    o = r * 2,
+    s = 1e7;
+  i >= s && (f += Math.floor(i / s), i %= s), f >= s && (o += Math.floor(f / s), f %= s);
+
+  function l(d, g) {
+    let b = d ? String(d) : "";
+    return g ? "0000000".slice(b.length) + b : b
   }
+  return l(o, 0) + l(f, o) + l(i, 1)
+}
 
-  function forceHighestQuality(bytes, url) {
-    const fields = wireFields(bytes),
-      quality = selectQuality(fields, url);
-    const selected = fields.filter((field) => field.no === 17 && field.wire === 2);
-    const replaceFormats =
-      quality &&
-      (selected.length !== quality.formats.length || selected.some((field, i) => !sameBytes(field.data, quality.formats[i])));
-    const chunks = [];
-    let found = false,
-      changed = !!replaceFormats;
-    for (const field of fields) {
-      if (field.no === 1 && field.wire === 2) {
-        const state = setQuality(field.data, quality);
-        if (state === field.data) chunks.push(field.raw);
-        else {
-          chunks.push(varint(10), varint(state.length), state);
-          changed = true;
+function Be(a, e) {
+  if (a >= 0) {
+    for (; a > 127;) e.push(a & 127 | 128), a = a >>> 7;
+    e.push(a)
+  } else {
+    for (let t = 0; t < 9; t++) e.push(a & 127 | 128), a = a >> 7;
+    e.push(1)
+  }
+}
+
+function Ln() {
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
+function xi() {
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
+xi();
+
+function Mn(a) {
+  if (!a) throw new Error("BigInt unavailable, see https://github.com/timostamm/protobuf-ts/blob/v1.0.8/MANUAL.md#bigint-support")
+}
+var vn = /^-?[0-9]+$/,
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
+          if (e = e.trim(), !vn.test(e)) throw new Error("string is no integer");
+          let [t, n, r] = ke(e);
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
+      return Mn(w), w.V.setInt32(0, this.lo, !0), w.V.setInt32(4, this.hi, !0), w.V.getBigUint64(0, !0)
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
+        if (e = e.trim(), !vn.test(e)) throw new Error("string is no integer");
+        let [t, n, r] = ke(e);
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
+    return Mn(w), w.V.setInt32(0, this.lo, !0), w.V.setInt32(4, this.hi, !0), w.V.getBigInt64(0, !0)
+  }
+};
+k.ZERO = new k(0, 0);
+var $n = {
+  readUnknownField: !0,
+  readerFactory: a => new Re(a)
+};
+
+function jn(a) {
+  return a ? Object.assign(Object.assign({}, $n), a) : $n
+}
+var Re = class {
+  constructor(e, t) {
+    this.varint64 = Dn, this.uint32 = Ln, this.buf = e, this.len = e.length, this.pos = 0, this.view = new DataView(e.buffer, e.byteOffset, e.byteLength), this.textDecoder = t ?? new TextDecoder("utf-8", {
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
+var Oi = 34028234663852886e22,
+  Ui = -34028234663852886e22,
+  Wi = 4294967295,
+  Vi = 2147483647,
+  Ei = -2147483648;
+
+function U(a) {
+  if (typeof a != "number") throw new Error("invalid int 32: " + typeof a);
+  if (!Number.isInteger(a) || a > Vi || a < Ei) throw new Error("invalid int 32: " + a)
+}
+
+function W(a) {
+  if (typeof a != "number") throw new Error("invalid uint 32: " + typeof a);
+  if (!Number.isInteger(a) || a > Wi || a < 0) throw new Error("invalid uint 32: " + a)
+}
+
+function V(a) {
+  if (typeof a != "number") throw new Error("invalid float 32: " + typeof a);
+  if (Number.isFinite(a) && (a > Oi || a < Ui)) throw new Error("invalid float 32: " + a)
+}
+var _n = {
+  writeUnknownFields: !0,
+  writerFactory: () => new Ie
+};
+
+function qn(a) {
+  return a ? Object.assign(Object.assign({}, _n), a) : _n
+}
+var Ie = class {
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
+    return U(e), Be(e, this.buf), this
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
+    U(e);
+    let t = new Uint8Array(4);
+    return new DataView(t.buffer).setInt32(0, e, !0), this.raw(t)
+  }
+  sint32(e) {
+    return U(e), e = (e << 1 ^ e >> 31) >>> 0, Be(e, this.buf), this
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
+var Kn = {
+    emitDefaultValues: !1,
+    enumAsInteger: !1,
+    useProtoFieldName: !1,
+    prettySpaces: 0
+  },
+  Gn = {
+    ignoreUnknownFields: !1
+  };
+
+function Hn(a) {
+  return a ? Object.assign(Object.assign({}, Gn), a) : Gn
+}
+
+function Jn(a) {
+  return a ? Object.assign(Object.assign({}, Kn), a) : Kn
+}
+var ie = Symbol.for("protobuf-ts/message-type");
+
+function Te(a) {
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
+var v;
+(function(a) {
+  a[a.NO = 0] = "NO", a[a.PACKED = 1] = "PACKED", a[a.UNPACKED = 2] = "UNPACKED"
+})(v || (v = {}));
+
+function Xn(a) {
+  var e, t, n, r;
+  return a.localName = (e = a.localName) !== null && e !== void 0 ? e : Te(a.name), a.jsonName = (t = a.jsonName) !== null && t !== void 0 ? t : Te(a.name), a.repeat = (n = a.repeat) !== null && n !== void 0 ? n : v.NO, a.opt = (r = a.opt) !== null && r !== void 0 ? r : a.repeat || a.oneof ? !1 : a.kind == "message", a
+}
+
+function Yn(a) {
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
+      let o = e[f];
+      if (!Yn(o)) return !1;
+      if (o.oneofKind === void 0) continue;
+      let s = this.fields.find(l => l.localName === o.oneofKind);
+      if (!s || !this.field(o[o.oneofKind], s, n, t)) return !1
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
         }
-        found = true;
-      } else if (replaceFormats && field.no === 17 && field.wire === 2) {
-        continue;
-      } else chunks.push(field.raw);
+        break
     }
-    if (!found) {
-      const state = setQuality(new Uint8Array(), quality);
-      chunks.push(varint(10), varint(state.length), state);
-      changed = true;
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
     }
-    if (replaceFormats)
-      for (const format of quality.formats) chunks.push(varint(17 * 8 + 2), varint(format.length), format);
-    return changed ? concatBytes(chunks) : bytes;
+    return !0
   }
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
 
-  function requestMain() {
-    let path;
-    try {
-      path = $request.url.split("?")[0];
-      let result;
-      if (path.endsWith("/player/ad_break")) result = emptyPlayback();
-      else if (path.endsWith("/log_event")) result = prepareLogEvent($request);
-      else if (path.endsWith("/initplayback")) {
-        // Redirect discovery uses bodyless GETs on the same endpoint.
-        if ($request.method !== "GET" && $request.method !== "HEAD") {
-          const body = binaryRequestBody($request);
-          result = preparePlayback(body, platformKey($request));
-          if (!result && body?.length && readOptions().autoHd !== false) {
-            const output = preferInitialQuality(body);
-            if (output !== body) result = {
-              body: output
-            };
+function T(a, e) {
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
+      let o = this.fMap[i];
+      if (!o) {
+        if (!n.ignoreUnknownFields) throw new Error(`Found unknown field while reading ${this.info.typeName} from JSON format. JSON key: ${i}`);
+        continue
+      }
+      let s = o.localName,
+        l;
+      if (o.oneof) {
+        if (f === null && (o.kind !== "enum" || o.T()[0] !== "google.protobuf.NullValue")) continue;
+        if (r.includes(o.oneof)) throw new Error(`Multiple members of the oneof group "${o.oneof}" of ${this.info.typeName} are present in JSON.`);
+        r.push(o.oneof), l = t[o.oneof] = {
+          oneofKind: s
+        }
+      } else l = t;
+      if (o.kind == "map") {
+        if (f === null) continue;
+        this.assert(An(f), o.name, f);
+        let d = l[s];
+        for (let [g, b] of Object.entries(f)) {
+          this.assert(b !== null, o.name + " map value", null);
+          let N;
+          switch (o.V.kind) {
+            case "message":
+              N = o.V.T().internalJsonRead(b, n);
+              break;
+            case "enum":
+              if (N = this.enum(o.V.T(), b, o.name, n.ignoreUnknownFields), N === !1) continue;
+              break;
+            case "scalar":
+              N = this.scalar(b, o.V.T, o.V.L, o.name);
+              break
           }
+          this.assert(N !== void 0, o.name + " map value", b);
+          let x = g;
+          o.K == c.BOOL && (x = x == "true" ? !0 : x == "false" ? !1 : x), x = this.scalar(x, o.K, I.STRING, o.name).toString(), d[x] = N
         }
-      } else if (path.endsWith("/videoplayback")) {
-        const options = readOptions();
-        const body = options.autoHd === false ? undefined : binaryRequestBody($request);
-        if (body?.length) {
-          const output = forceHighestQuality(body, $request.url);
-          if (output !== body) result = {
-            body: output
-          };
-        }
-      }
-      $done(result ?? {});
-    } catch (error) {
-      console.log("YouTube request: " + error);
-      if (path?.endsWith("/initplayback")) {
-        $done(emptyPlayback());
-      } else $done();
+      } else if (o.repeat) {
+        if (f === null) continue;
+        this.assert(Array.isArray(f), o.name, f);
+        let d = l[s];
+        for (let g of f) {
+          this.assert(g !== null, o.name, null);
+          let b;
+          switch (o.kind) {
+            case "message":
+              b = o.T().internalJsonRead(g, n);
+              break;
+            case "enum":
+              if (b = this.enum(o.T(), g, o.name, n.ignoreUnknownFields), b === !1) continue;
+              break;
+            case "scalar":
+              b = this.scalar(g, o.T, o.L, o.name);
+              break
+          }
+          this.assert(b !== void 0, o.name, f), d.push(b)
+        }
+      } else switch (o.kind) {
+        case "message":
+          if (f === null && o.T().typeName != "google.protobuf.Value") {
+            this.assert(o.oneof === void 0, o.name + " (oneof member)", null);
+            continue
+          }
+          l[s] = o.T().internalJsonRead(f, n, l[s]);
+          break;
+        case "enum":
+          if (f === null) continue;
+          let d = this.enum(o.T(), f, o.name, n.ignoreUnknownFields);
+          if (d === !1) continue;
+          l[s] = d;
+          break;
+        case "scalar":
+          if (f === null) continue;
+          l[s] = this.scalar(f, o.T, o.L, o.name);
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
+          let o;
+          if (typeof e == "number" ? o = e : e === "" ? i = "empty string" : typeof e == "string" && (e.trim().length !== e.length ? i = "extra whitespace" : o = Number(e)), o === void 0) break;
+          return t == c.UINT32 ? W(o) : U(o), o;
+        case c.INT64:
+        case c.SFIXED64:
+        case c.SINT64:
+          if (e === null) return T(k.ZERO, n);
+          if (typeof e != "number" && typeof e != "string") break;
+          return T(k.from(e), n);
+        case c.FIXED64:
+        case c.UINT64:
+          if (e === null) return T(B.ZERO, n);
+          if (typeof e != "number" && typeof e != "string") break;
+          return T(B.from(e), n);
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
+          } catch (s) {
+            s = "invalid UTF8";
+            break
+          }
+          return e;
+        case c.BYTES:
+          if (e === null || e === "") return new Uint8Array(0);
+          if (typeof e != "string") break;
+          return Sn(e)
+      }
+    } catch (f) {
+      i = f.message
+    }
+    this.assert(!1, r + (i ? " - " + i : ""), e)
+  }
+};
+var oe = class {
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
+      let o = i.kind == "scalar" || i.kind == "enum" ? Object.assign(Object.assign({}, t), {
+          emitDefaultValues: !0
+        }) : t,
+        s = this.field(i, f[i.localName], o);
+      h(s !== void 0), n[t.useProtoFieldName ? i.name : i.jsonName] = s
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
+          for (let [s, l] of Object.entries(t)) {
+            let d = this.scalar(e.V.T, l, e.name, !1, !0);
+            h(d !== void 0), i[s.toString()] = d
+          }
+          break;
+        case "message":
+          let f = e.V.T();
+          for (let [s, l] of Object.entries(t)) {
+            let d = this.message(f, l, e.name, n);
+            h(d !== void 0), i[s.toString()] = d
+          }
+          break;
+        case "enum":
+          let o = e.V.T();
+          for (let [s, l] of Object.entries(t)) {
+            h(l === void 0 || typeof l == "number");
+            let d = this.enum(o, l, e.name, !1, !0, n.enumAsInteger);
+            h(d !== void 0), i[s.toString()] = d
+          }
+          break
+      }(n.emitDefaultValues || Object.keys(i).length > 0) && (r = i)
+    } else if (e.repeat) {
+      h(Array.isArray(t));
+      let i = [];
+      switch (e.kind) {
+        case "scalar":
+          for (let s = 0; s < t.length; s++) {
+            let l = this.scalar(e.T, t[s], e.name, e.opt, !0);
+            h(l !== void 0), i.push(l)
+          }
+          break;
+        case "enum":
+          let f = e.T();
+          for (let s = 0; s < t.length; s++) {
+            h(t[s] === void 0 || typeof t[s] == "number");
+            let l = this.enum(f, t[s], e.name, e.opt, !0, n.enumAsInteger);
+            h(l !== void 0), i.push(l)
+          }
+          break;
+        case "message":
+          let o = e.T();
+          for (let s = 0; s < t.length; s++) {
+            let l = this.message(o, t[s], e.name, n);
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
     }
+    return r
   }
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
+        return t === 0 ? f ? 0 : void 0 : (U(t), t);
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
+        let o = B.from(t);
+        return o.isZero() && !f ? void 0 : o.toString();
+      case c.INT64:
+      case c.SFIXED64:
+      case c.SINT64:
+        h(typeof t == "number" || typeof t == "string" || typeof t == "bigint");
+        let s = k.from(t);
+        return s.isZero() && !f ? void 0 : s.toString();
+      case c.BYTES:
+        return h(t instanceof Uint8Array), t.byteLength ? Fn(t) : f ? "" : void 0
+    }
+  }
+};
 
-  function binaryRequestBody(request) {
-    const body = request.body;
-    // Native JSC byte views need not share the script's Uint8Array constructor.
-    if (ArrayBuffer.isView(body)) return new Uint8Array(body.buffer, body.byteOffset, body.byteLength);
-    if (body?.length) throw new Error("YouTube requires binary-body-mode for request bodies");
-    const length = Object.entries(request.headers ?? {}).find(([name]) => name.toLowerCase() === "content-length")?.[1];
-    if (Number(length) > 0) throw new Error("YouTube request body unavailable; requires-body must be enabled");
-  }
-
-  function emptyPlayback() {
-    return {
-      response: {
-        status: 200,
-        headers: {
-          "Content-Type": "application/x-protobuf"
-        },
-        body: new Uint8Array(),
-      },
-    };
+function $(a, e = I.STRING) {
+  switch (a) {
+    case c.BOOL:
+      return !1;
+    case c.UINT64:
+    case c.FIXED64:
+      return T(B.ZERO, e);
+    case c.INT64:
+    case c.SFIXED64:
+    case c.SINT64:
+      return T(k.ZERO, e);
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
+var se = class {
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
+      let [f, o] = e.tag(), s = this.fieldNoToField.get(f);
+      if (!s) {
+        let b = n.readUnknownField;
+        if (b == "throw") throw new Error(`Unknown field ${f} (wire type ${o}) for ${this.info.typeName}`);
+        let N = e.skip(o);
+        b !== !1 && (b === !0 ? u.onRead : b)(this.info.typeName, t, f, o, N);
+        continue
+      }
+      let l = t,
+        d = s.repeat,
+        g = s.localName;
+      switch (s.oneof && (l = l[s.oneof], l.oneofKind !== g && (l = t[s.oneof] = {
+          oneofKind: g
+        })), s.kind) {
+        case "scalar":
+        case "enum":
+          let b = s.kind == "enum" ? c.INT32 : s.T,
+            N = s.kind == "scalar" ? s.L : void 0;
+          if (d) {
+            let j = l[g];
+            if (o == p.LengthDelimited && b != c.STRING && b != c.BYTES) {
+              let me = e.uint32() + e.pos;
+              for (; e.pos < me;) j.push(this.scalar(e, b, N))
+            } else j.push(this.scalar(e, b, N))
+          } else l[g] = this.scalar(e, b, N);
+          break;
+        case "message":
+          if (d) {
+            let j = l[g],
+              me = s.T().internalBinaryRead(e, e.uint32(), n);
+            j.push(me)
+          } else l[g] = s.T().internalBinaryRead(e, e.uint32(), n, l[g]);
+          break;
+        case "map":
+          let [x, Ii] = this.mapEntry(s, e, n);
+          l[g][x] = Ii;
+          break
+      }
+    }
+  }
+  mapEntry(e, t, n) {
+    let r = t.uint32(),
+      i = t.pos + r,
+      f, o;
+    for (; t.pos < i;) {
+      let [s, l] = t.tag();
+      switch (s) {
+        case 1:
+          e.K == c.BOOL ? f = t.bool().toString() : f = this.scalar(t, e.K, I.STRING);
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
+          throw new Error(`Unknown field ${s} (wire type ${l}) in map entry for ${this.info.typeName}#${e.name}`)
+      }
+    }
+    if (f === void 0) {
+      let s = $(e.K);
+      f = e.K == c.BOOL ? s.toString() : s
+    }
+    if (o === void 0) switch (e.V.kind) {
+      case "scalar":
+        o = $(e.V.T, e.V.L);
+        break;
+      case "enum":
+        o = 0;
+        break;
+      case "message":
+        o = e.V.T().create();
+        break
+    }
+    return [f, o]
   }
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
+        return T(e.int64(), n);
+      case c.UINT64:
+        return T(e.uint64(), n);
+      case c.FIXED64:
+        return T(e.fixed64(), n);
+      case c.FIXED32:
+        return e.fixed32();
+      case c.BYTES:
+        return e.bytes();
+      case c.UINT32:
+        return e.uint32();
+      case c.SFIXED32:
+        return e.sfixed32();
+      case c.SFIXED64:
+        return T(e.sfixed64(), n);
+      case c.SINT32:
+        return e.sint32();
+      case c.SINT64:
+        return T(e.sint64(), n)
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
+      let f, o, s = i.repeat,
+        l = i.localName;
+      if (i.oneof) {
+        let d = e[i.oneof];
+        if (d.oneofKind !== l) continue;
+        f = d[l], o = !0
+      } else f = e[l], o = !1;
+      switch (i.kind) {
+        case "scalar":
+        case "enum":
+          let d = i.kind == "enum" ? c.INT32 : i.T;
+          if (s)
+            if (h(Array.isArray(f)), s == v.PACKED) this.packed(t, d, i.no, f);
+            else
+              for (let g of f) this.scalar(t, d, i.no, g, !0);
+          else f === void 0 ? h(i.opt) : this.scalar(t, d, i.no, f, o || i.opt);
+          break;
+        case "message":
+          if (s) {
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
+    let [f, o, s] = this.scalarInfo(t, r);
+    (!s || i) && (e.tag(n, f), e[o](r))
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
 
-  function prepareLogEvent(request) {
-    const names = Object.keys(request.headers ?? {}).filter((name) => name.toLowerCase() === "x-youtube-hot-hash-data");
-    if (!names.length || readConfig()[platformKey(request)]?.clientKey) return;
-    const headers = {
-      ...request.headers
-    };
-    for (const name of names) delete headers[name];
-    return {
-      headers
-    };
+function Zn(a) {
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
+        e[n] = $(t.T, t.L);
+        break;
+      case "enum":
+        e[n] = 0;
+        break;
+      case "map":
+        e[n] = {};
+        break
+    }
   }
+  return e
+}
 
-  function preparePlayback(body, platform) {
-    if (body === undefined || body.length === 0) return;
-    const expected = readConfig()[platform];
-    const encrypted = bytesField(body, 3);
-    const clientKey = encrypted && bytesField(encrypted, 5);
-    if (!clientKey?.length) return emptyPlayback();
-    for (const pair of keyCandidates(expected)) {
-      try {
-        if (sameBytes(clientKey, decodeBase64(pair.encryptKey))) return;
-      } catch {
-        // A malformed entry must not discard another in-flight key.
+function y(a, e, t) {
+  let n, r = t,
+    i;
+  for (let f of a.fields) {
+    let o = f.localName;
+    if (f.oneof) {
+      let s = r[f.oneof];
+      if (s?.oneofKind == null) continue;
+      if (n = s[o], i = e[f.oneof], i.oneofKind = s.oneofKind, n == null) {
+        delete i[o];
+        continue
       }
+    } else if (n = r[o], i = e, n == null) continue;
+    switch (f.repeat && (i[o].length = n.length), f.kind) {
+      case "scalar":
+      case "enum":
+        if (f.repeat)
+          for (let l = 0; l < n.length; l++) i[o][l] = n[l];
+        else i[o] = n;
+        break;
+      case "message":
+        let s = f.T();
+        if (f.repeat)
+          for (let l = 0; l < n.length; l++) i[o][l] = s.create(n[l]);
+        else i[o] === void 0 ? i[o] = s.create(n) : s.mergePartial(i[o], n);
+        break;
+      case "map":
+        switch (f.V.kind) {
+          case "scalar":
+          case "enum":
+            Object.assign(i[o], n);
+            break;
+          case "message":
+            let l = f.V.T();
+            for (let d of Object.keys(n)) i[o][d] = l.create(n[d]);
+            break
+        }
+        break
     }
-    clearKeys(platform, expected);
-    return emptyPlayback();
   }
+}
+
+function ei(a, e, t) {
+  if (e === t) return !0;
+  if (!e || !t) return !1;
+  for (let n of a.fields) {
+    let r = n.localName,
+      i = n.oneof ? e[n.oneof][r] : e[r],
+      f = n.oneof ? t[n.oneof][r] : t[r];
+    switch (n.kind) {
+      case "enum":
+      case "scalar":
+        let o = n.kind == "enum" ? c.INT32 : n.T;
+        if (!(n.repeat ? zn(o, i, f) : ti(o, i, f))) return !1;
+        break;
+      case "map":
+        if (!(n.V.kind == "message" ? Qn(n.V.T(), fe(i), fe(f)) : zn(n.V.kind == "enum" ? c.INT32 : n.V.T, fe(i), fe(f)))) return !1;
+        break;
+      case "message":
+        let s = n.T();
+        if (!(n.repeat ? Qn(s, i, f) : s.equals(i, f))) return !1;
+        break
+    }
+  }
+  return !0
+}
+var fe = Object.values;
+
+function ti(a, e, t) {
+  if (e === t) return !0;
+  if (a !== c.BYTES) return !1;
+  let n = e,
+    r = t;
+  if (n.length !== r.length) return !1;
+  for (let i = 0; i < n.length; i++)
+    if (n[i] != r[i]) return !1;
+  return !0
+}
 
-  requestMain();
-})();
+function zn(a, e, t) {
+  if (e.length !== t.length) return !1;
+  for (let n = 0; n < e.length; n++)
+    if (!ti(a, e[n], t[n])) return !1;
+  return !0
+}
+
+function Qn(a, e, t) {
+  if (e.length !== t.length) return !1;
+  for (let n = 0; n < e.length; n++)
+    if (!a.equals(e[n], t[n])) return !1;
+  return !0
+}
+var ni = Object.getOwnPropertyDescriptors(Object.getPrototypeOf({})),
+  Ci = ni[ie] = {},
+  m = class {
+    constructor(e, t, n) {
+      this.defaultCheckDepth = 16, this.typeName = e, this.fields = t.map(Xn), this.options = n ?? {}, Ci.value = this, this.messagePrototype = Object.create(null, ni), this.refTypeCheck = new re(this), this.refJsonReader = new ae(this), this.refJsonWriter = new oe(this), this.refBinReader = new se(this), this.refBinWriter = new le(this)
+    }
+    create(e) {
+      let t = Zn(this);
+      return e !== void 0 && y(this, t, e), t
+    }
+    clone(e) {
+      let t = this.create();
+      return y(this, t, e), t
+    }
+    equals(e, t) {
+      return ei(this, e, t)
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
+      let n = jn(t);
+      return this.internalBinaryRead(n.readerFactory(e), e.byteLength, n)
+    }
+    fromJson(e, t) {
+      return this.internalJsonRead(e, Hn(t))
+    }
+    fromJsonString(e, t) {
+      let n = JSON.parse(e);
+      return this.fromJson(n, t)
+    }
+    toJson(e, t) {
+      return this.internalJsonWrite(e, Jn(t))
+    }
+    toJsonString(e, t) {
+      var n;
+      let r = this.toJson(e, t);
+      return JSON.stringify(r, null, (n = t?.prettySpaces) !== null && n !== void 0 ? n : 0)
+    }
+    toBinary(e, t) {
+      let n = qn(t);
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
+        let [o, s] = e.tag();
+        switch (o) {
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
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Ae = new Oe,
+  Ue = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.DynamicList", [{
+        no: 1,
+        name: "list",
+        kind: "message",
+        repeat: 2,
+        T: () => Pe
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.list.push(Pe.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.list.length; i++) Pe.internalBinaryWrite(e.list[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Ne = new Ue,
+  We = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.cardType = e.int32();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Pe = new We,
+  Ve = class extends m {
+    constructor() {
+      super("bilibili.app.dynamic.v2.CardVideoUpList", [{
+        no: 2,
+        name: "list",
+        kind: "message",
+        repeat: 2,
+        T: () => E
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
+        T: () => E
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 2:
+            i.list.push(E.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 4:
+            i.showLiveNum = e.int32();
+            break;
+          case 10:
+            i.listSecond.push(E.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.list.length; i++) E.internalBinaryWrite(e.list[i], t.tag(2, p.LengthDelimited).fork(), n).join();
+      e.showLiveNum !== 0 && t.tag(4, p.Varint).int32(e.showLiveNum);
+      for (let i = 0; i < e.listSecond.length; i++) E.internalBinaryWrite(e.listSecond[i], t.tag(10, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  xe = new Ve,
+  Ee = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 11:
+            i.separator = e.bool();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  E = new Ee;
+var Fe = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            this.binaryReadMap1(i.arcConfs, e, n);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    binaryReadMap1(e, t, n) {
+      let r = t.uint32(),
+        i = t.pos + r,
+        f, o;
+      for (; t.pos < i;) {
+        let [s, l] = t.tag();
+        switch (s) {
+          case 1:
+            f = t.int32();
+            break;
+          case 2:
+            o = pe.internalBinaryRead(t, t.uint32(), n);
+            break;
+          default:
+            throw new globalThis.Error("unknown map entry field for bilibili.playershared.PlayArcConf.arc_confs")
+        }
+      }
+      e[f ?? 0] = o ?? pe.create()
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i of globalThis.Object.keys(e.arcConfs)) t.tag(1, p.LengthDelimited).fork().tag(1, p.Varint).int32(parseInt(i)), t.tag(2, p.LengthDelimited).fork(), pe.internalBinaryWrite(e.arcConfs[i], t, n), t.join().join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  de = new Fe,
+  De = class extends m {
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
+        T: () => Se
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.isSupport = e.bool();
+            break;
+          case 2:
+            i.disabled = e.bool();
+            break;
+          case 3:
+            i.extraContent = Se.internalBinaryRead(e, e.uint32(), n, i.extraContent);
+            break;
+          case 4:
+            if (s === p.LengthDelimited)
+              for (let g = e.int32() + e.pos; e.pos < g;) i.unsupportScene.push(e.int32());
+            else i.unsupportScene.push(e.int32());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      if (e.isSupport !== !1 && t.tag(1, p.Varint).bool(e.isSupport), e.disabled !== !1 && t.tag(2, p.Varint).bool(e.disabled), e.extraContent && Se.internalBinaryWrite(e.extraContent, t.tag(3, p.LengthDelimited).fork(), n).join(), e.unsupportScene.length) {
+        t.tag(4, p.LengthDelimited).fork();
+        for (let i = 0; i < e.unsupportScene.length; i++) t.int32(e.unsupportScene[i]);
+        t.join()
+      }
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  pe = new De,
+  Le = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.disableReason = e.string();
+            break;
+          case 2:
+            i.disableCode = e.int64().toString();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Se = new Le;
+var Me = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 2:
+            i.promptBar = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  ue = new Me;
+var ve = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 2:
+            i.playArcConf = de.internalBinaryRead(e, e.uint32(), n, i.playArcConf);
+            break;
+          case 9:
+            i.viewInfo = ue.internalBinaryRead(e, e.uint32(), n, i.viewInfo);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  $e = new ve;
+var qe = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 5:
+            i.playArc = je.internalBinaryRead(e, e.uint32(), n, i.playArc);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Je = new qe,
+  Ke = class extends m {
+    constructor() {
+      super("bilibili.app.playurl.v1.PlayArcConf", [{
+        no: 1,
+        name: "background_play_conf",
+        kind: "message",
+        T: () => C
+      }, {
+        no: 3,
+        name: "cast_conf",
+        kind: "message",
+        T: () => C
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.backgroundPlayConf = C.internalBinaryRead(e, e.uint32(), n, i.backgroundPlayConf);
+            break;
+          case 3:
+            i.castConf = C.internalBinaryRead(e, e.uint32(), n, i.castConf);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.backgroundPlayConf && C.internalBinaryWrite(e.backgroundPlayConf, t.tag(1, p.LengthDelimited).fork(), n).join(), e.castConf && C.internalBinaryWrite(e.castConf, t.tag(3, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  je = new Ke,
+  Ge = class extends m {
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
+        T: () => _e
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.isSupport = e.bool();
+            break;
+          case 2:
+            i.disabled = e.bool();
+            break;
+          case 3:
+            i.extraContent = _e.internalBinaryRead(e, e.uint32(), n, i.extraContent);
+            break;
+          case 4:
+            if (s === p.LengthDelimited)
+              for (let g = e.int32() + e.pos; e.pos < g;) i.unsupportScene.push(e.int64().toString());
+            else i.unsupportScene.push(e.int64().toString());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      if (e.isSupport !== !1 && t.tag(1, p.Varint).bool(e.isSupport), e.disabled !== !1 && t.tag(2, p.Varint).bool(e.disabled), e.extraContent && _e.internalBinaryWrite(e.extraContent, t.tag(3, p.LengthDelimited).fork(), n).join(), e.unsupportScene.length) {
+        t.tag(4, p.LengthDelimited).fork();
+        for (let i = 0; i < e.unsupportScene.length; i++) t.int64(e.unsupportScene[i]);
+        t.join()
+      }
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  C = new Ge,
+  He = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.disabledReason = e.string();
+            break;
+          case 2:
+            i.disabledCode = e.int64().toString();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  _e = new He;
+var Ze = class extends m {
+    constructor() {
+      super("bilibili.app.card.v1.Card", [{
+        no: 1,
+        name: "small_cover_v5",
+        kind: "message",
+        oneof: "item",
+        T: () => Xe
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.item = {
+              oneofKind: "smallCoverV5",
+              smallCoverV5: Xe.internalBinaryRead(e, e.uint32(), n, i.item.smallCoverV5)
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
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.item.oneofKind === "smallCoverV5" && Xe.internalBinaryWrite(e.item.smallCoverV5, t.tag(1, p.LengthDelimited).fork(), n).join(), e.item.oneofKind === "rcmdOneItem" && t.tag(10, p.LengthDelimited).bytes(e.item.rcmdOneItem), e.item.oneofKind === "smallCoverV5Ad" && t.tag(11, p.LengthDelimited).bytes(e.item.smallCoverV5Ad), e.item.oneofKind === "topicList" && t.tag(12, p.LengthDelimited).bytes(e.item.topicList);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ce = new Ze,
+  ze = class extends m {
+    constructor() {
+      super("bilibili.app.card.v1.SmallCoverV5", [{
+        no: 1,
+        name: "base",
+        kind: "message",
+        T: () => Ye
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.base = Ye.internalBinaryRead(e, e.uint32(), n, i.base);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.base && Ye.internalBinaryWrite(e.base, t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Xe = new ze,
+  Qe = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 12:
+            i.adInfo = e.bytes();
+            break;
+          case 14:
+            i.fromType = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Ye = new Qe;
+var et = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.items.push(ce.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  tt = new et;
+var at = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.ViewReply", [{
+        no: 4,
+        name: "req_user",
+        kind: "message",
+        T: () => nt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 4:
+            i.reqUser = nt.internalBinaryRead(e, e.uint32(), n, i.reqUser);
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
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.reqUser && nt.internalBinaryWrite(e.reqUser, t.tag(4, p.LengthDelimited).fork(), n).join();
+      for (let i = 0; i < e.relates.length; i++) A.internalBinaryWrite(e.relates[i], t.tag(10, p.LengthDelimited).fork(), n).join();
+      e.label !== void 0 && t.tag(23, p.LengthDelimited).bytes(e.label);
+      for (let i = 0; i < e.cms.length; i++) t.tag(30, p.LengthDelimited).bytes(e.cms[i]);
+      e.cmConfig !== void 0 && t.tag(31, p.LengthDelimited).bytes(e.cmConfig), e.cmIpad !== void 0 && t.tag(41, p.LengthDelimited).bytes(e.cmIpad);
+      for (let i = 0; i < e.specialCellNew.length; i++) t.tag(50, p.LengthDelimited).bytes(e.specialCellNew[i]);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ut = new at,
+  ot = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 9:
+            i.elecPlusBtn = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  nt = new ot,
+  st = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 28:
+            i.cm = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  A = new st;
+var lt = class extends m {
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
+        T: () => rt
+      }, {
+        no: 4,
+        name: "points",
+        kind: "message",
+        repeat: 2,
+        T: () => it
+      }, {
+        no: 6,
+        name: "point_permanent",
+        kind: "scalar",
+        T: 8
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.points = [], t.pointPermanent = !1, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.videoGuide = e.bytes();
+            break;
+          case 2:
+            i.chronos = rt.internalBinaryRead(e, e.uint32(), n, i.chronos);
+            break;
+          case 4:
+            i.points.push(it.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 6:
+            i.pointPermanent = e.bool();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.videoGuide !== void 0 && t.tag(1, p.LengthDelimited).bytes(e.videoGuide), e.chronos && rt.internalBinaryWrite(e.chronos, t.tag(2, p.LengthDelimited).fork(), n).join();
+      for (let i = 0; i < e.points.length; i++) it.internalBinaryWrite(e.points[i], t.tag(4, p.LengthDelimited).fork(), n).join();
+      e.pointPermanent !== !1 && t.tag(6, p.Varint).bool(e.pointPermanent);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ct = new lt,
+  ft = class extends m {
+    constructor() {
+      super("bilibili.app.view.v1.VideoPoint", [{
+        no: 1,
+        name: "type",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 2,
+        name: "from",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 3,
+        name: "to",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 4,
+        name: "content",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 5,
+        name: "cover",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.type = 0, t.from = "0", t.to = "0", t.content = "", t.cover = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.type = e.int32();
+            break;
+          case 2:
+            i.from = e.int64().toString();
+            break;
+          case 3:
+            i.to = e.int64().toString();
+            break;
+          case 4:
+            i.content = e.string();
+            break;
+          case 5:
+            i.cover = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, p.Varint).int32(e.type), e.from !== "0" && t.tag(2, p.Varint).int64(e.from), e.to !== "0" && t.tag(3, p.Varint).int64(e.to), e.content !== "" && t.tag(4, p.LengthDelimited).string(e.content), e.cover !== "" && t.tag(5, p.LengthDelimited).string(e.cover);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  it = new ft,
+  pt = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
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
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  rt = new pt;
+var dt = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.list.push(A.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  yt = new dt;
+var ii = (t => (t[t.TAB_NONE = 0] = "TAB_NONE", t[t.TAB_INTRODUCTION = 1] = "TAB_INTRODUCTION", t))(ii || {}),
+  Kt = (s => (s[s.UNKNOWN = 0] = "UNKNOWN", s[s.UGC_HEADLINE = 3] = "UGC_HEADLINE", s[s.ACTIVITY = 18] = "ACTIVITY", s[s.RELATED_RECOMMEND = 28] = "RELATED_RECOMMEND", s[s.PAY_BAR = 29] = "PAY_BAR", s[s.SPECIALTAG = 37] = "SPECIALTAG", s[s.MERCHANDISE = 55] = "MERCHANDISE", s[s.VIDEO_MENTIONS = 63] = "VIDEO_MENTIONS", s))(Kt || {}),
+  Gt = (o => (o[o.CARD_TYPE_UNKNOWN = 0] = "CARD_TYPE_UNKNOWN", o[o.AV = 1] = "AV", o[o.GAME = 4] = "GAME", o[o.CM_TYPE = 5] = "CM_TYPE", o[o.LIVE = 6] = "LIVE", o[o.AI_RECOMMEND = 7] = "AI_RECOMMEND", o[o.COURSE = 11] = "COURSE", o))(Gt || {}),
+  xt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ViewReply", [{
+        no: 3,
+        name: "req_user",
+        kind: "message",
+        T: () => mt
+      }, {
+        no: 5,
+        name: "tab",
+        kind: "message",
+        T: () => ht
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 3:
+            i.reqUser = mt.internalBinaryRead(e, e.uint32(), n, i.reqUser);
+            break;
+          case 5:
+            i.tab = ht.internalBinaryRead(e, e.uint32(), n, i.tab);
+            break;
+          case 7:
+            i.cm = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.reqUser && mt.internalBinaryWrite(e.reqUser, t.tag(3, p.LengthDelimited).fork(), n).join(), e.tab && ht.internalBinaryWrite(e.tab, t.tag(5, p.LengthDelimited).fork(), n).join(), e.cm !== void 0 && t.tag(7, p.LengthDelimited).bytes(e.cm);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Ht = new xt,
+  Ot = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 7:
+            i.elecPlusBtn = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  mt = new Ot,
+  Ut = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Tab", [{
+        no: 1,
+        name: "tab_module",
+        kind: "message",
+        repeat: 2,
+        T: () => bt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.tabModule.push(bt.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.tabModule.length; i++) bt.internalBinaryWrite(e.tabModule[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  ht = new Ut,
+  Wt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.TabModule", [{
+        no: 1,
+        name: "tab_type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.TabType", ii]
+      }, {
+        no: 2,
+        name: "introduction",
+        kind: "message",
+        oneof: "tab",
+        T: () => gt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.tabType = e.int32();
+            break;
+          case 2:
+            i.tab = {
+              oneofKind: "introduction",
+              introduction: gt.internalBinaryRead(e, e.uint32(), n, i.tab.introduction)
+            };
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.tabType !== 0 && t.tag(1, p.Varint).int32(e.tabType), e.tab.oneofKind === "introduction" && gt.internalBinaryWrite(e.tab.introduction, t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  bt = new Wt,
+  Vt = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 2:
+            i.modules.push(S.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  gt = new Vt,
+  Et = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.Module", [{
+        no: 1,
+        name: "type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.ModuleType", Kt]
+      }, {
+        no: 5,
+        name: "head_line",
+        kind: "message",
+        oneof: "data",
+        T: () => wt
+      }, {
+        no: 22,
+        name: "relates",
+        kind: "message",
+        oneof: "data",
+        T: () => kt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.type = e.int32();
+            break;
+          case 5:
+            i.data = {
+              oneofKind: "headLine",
+              headLine: wt.internalBinaryRead(e, e.uint32(), n, i.data.headLine)
+            };
+            break;
+          case 22:
+            i.data = {
+              oneofKind: "relates",
+              relates: kt.internalBinaryRead(e, e.uint32(), n, i.data.relates)
+            };
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, p.Varint).int32(e.type), e.data.oneofKind === "headLine" && wt.internalBinaryWrite(e.data.headLine, t.tag(5, p.LengthDelimited).fork(), n).join(), e.data.oneofKind === "relates" && kt.internalBinaryWrite(e.data.relates, t.tag(22, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  S = new Et,
+  Ct = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.label = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  wt = new Ct,
+  At = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.cards.push(F.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  kt = new At,
+  St = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.RelateCard", [{
+        no: 1,
+        name: "relate_card_type",
+        kind: "enum",
+        T: () => ["bilibili.app.viewunite.v1.RelateCardType", Gt]
+      }, {
+        no: 11,
+        name: "cm_stock",
+        kind: "scalar",
+        T: 12
+      }, {
+        no: 12,
+        name: "basic_info",
+        kind: "message",
+        T: () => Bt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.relateCardType = e.int32();
+            break;
+          case 11:
+            i.cmStock = e.bytes();
+            break;
+          case 12:
+            i.basicInfo = Bt.internalBinaryRead(e, e.uint32(), n, i.basicInfo);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.relateCardType !== 0 && t.tag(1, p.Varint).int32(e.relateCardType), e.cmStock.length && t.tag(11, p.LengthDelimited).bytes(e.cmStock), e.basicInfo && Bt.internalBinaryWrite(e.basicInfo, t.tag(12, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  F = new St,
+  Ft = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 6:
+            i.uniqueId = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Bt = new Ft;
+var Dt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.ViewProgressReply", [{
+        no: 1,
+        name: "video_guide",
+        kind: "message",
+        T: () => Rt
+      }, {
+        no: 2,
+        name: "chronos",
+        kind: "message",
+        T: () => Nt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.videoGuide = Rt.internalBinaryRead(e, e.uint32(), n, i.videoGuide);
+            break;
+          case 2:
+            i.chronos = Nt.internalBinaryRead(e, e.uint32(), n, i.chronos);
+            break;
+          case 4:
+            i.dm = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.videoGuide && Rt.internalBinaryWrite(e.videoGuide, t.tag(1, p.LengthDelimited).fork(), n).join(), e.chronos && Nt.internalBinaryWrite(e.chronos, t.tag(2, p.LengthDelimited).fork(), n).join(), e.dm !== void 0 && t.tag(4, p.LengthDelimited).bytes(e.dm);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Jt = new Dt,
+  Lt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.VideoGuide", [{
+        no: 2,
+        name: "video_point",
+        kind: "message",
+        T: () => It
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 2:
+            i.videoPoint = It.internalBinaryRead(e, e.uint32(), n, i.videoPoint);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.videoPoint && It.internalBinaryWrite(e.videoPoint, t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Rt = new Lt,
+  Mt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.VideoViewPoint", [{
+        no: 1,
+        name: "points",
+        kind: "message",
+        repeat: 2,
+        T: () => Tt
+      }, {
+        no: 3,
+        name: "point_permanent",
+        kind: "scalar",
+        T: 8
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.points = [], t.pointPermanent = !1, e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.points.push(Tt.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 3:
+            i.pointPermanent = e.bool();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.points.length; i++) Tt.internalBinaryWrite(e.points[i], t.tag(1, p.LengthDelimited).fork(), n).join();
+      e.pointPermanent !== !1 && t.tag(3, p.Varint).bool(e.pointPermanent);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  It = new Mt,
+  vt = class extends m {
+    constructor() {
+      super("bilibili.app.viewunite.v1.VideoPoint", [{
+        no: 1,
+        name: "type",
+        kind: "scalar",
+        T: 5
+      }, {
+        no: 2,
+        name: "from",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 3,
+        name: "to",
+        kind: "scalar",
+        T: 3
+      }, {
+        no: 4,
+        name: "content",
+        kind: "scalar",
+        T: 9
+      }, {
+        no: 5,
+        name: "cover",
+        kind: "scalar",
+        T: 9
+      }])
+    }
+    create(e) {
+      let t = globalThis.Object.create(this.messagePrototype);
+      return t.type = 0, t.from = "0", t.to = "0", t.content = "", t.cover = "", e !== void 0 && y(this, t, e), t
+    }
+    internalBinaryRead(e, t, n, r) {
+      let i = r ?? this.create(),
+        f = e.pos + t;
+      for (; e.pos < f;) {
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.type = e.int32();
+            break;
+          case 2:
+            i.from = e.int64().toString();
+            break;
+          case 3:
+            i.to = e.int64().toString();
+            break;
+          case 4:
+            i.content = e.string();
+            break;
+          case 5:
+            i.cover = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.type !== 0 && t.tag(1, p.Varint).int32(e.type), e.from !== "0" && t.tag(2, p.Varint).int64(e.from), e.to !== "0" && t.tag(3, p.Varint).int64(e.to), e.content !== "" && t.tag(4, p.LengthDelimited).string(e.content), e.cover !== "" && t.tag(5, p.LengthDelimited).string(e.cover);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Tt = new vt,
+  $t = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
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
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Nt = new $t,
+  jt = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.relates.push(F.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Xt = new jt,
+  _t = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.modules.push(S.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Pt = new _t,
+  qt = class extends m {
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
+        T: () => Pt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.cm = e.bytes();
+            break;
+          case 2:
+            i.module = Pt.internalBinaryRead(e, e.uint32(), n, i.module);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cm !== void 0 && t.tag(1, p.LengthDelimited).bytes(e.cm), e.module && Pt.internalBinaryWrite(e.module, t.tag(2, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  Yt = new qt;
+var zt = class extends m {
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
+        T: () => Zt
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 18:
+            i.activityMeta.push(e.string());
+            break;
+          case 22:
+            i.command = Zt.internalBinaryRead(e, e.uint32(), n, i.command);
+            break;
+          case 25:
+            i.qoe = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.activityMeta.length; i++) t.tag(18, p.LengthDelimited).string(e.activityMeta[i]);
+      e.command && Zt.internalBinaryWrite(e.command, t.tag(22, p.LengthDelimited).fork(), n).join(), e.qoe !== void 0 && t.tag(25, p.LengthDelimited).bytes(e.qoe);
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  en = new zt,
+  Qt = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.commandDms.push(e.bytes());
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  Zt = new Qt;
+var pn = (s => (s[s.UNKNOWN = 0] = "UNKNOWN", s[s.OGV_GRADE = 1] = "OGV_GRADE", s[s.UP_PROTECTION = 2] = "UP_PROTECTION", s[s.CM = 3] = "CM", s[s.UP_SELECTION = 4] = "UP_SELECTION", s[s.OPERATION = 5] = "OPERATION", s[s.VOTE = 6] = "VOTE", s[s.ESPORTS_GRADE = 7] = "ESPORTS_GRADE", s))(pn || {}),
+  an = class extends m {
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
+        T: () => tn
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
+        T: () => rn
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 11:
+            i.cm = e.bytes();
+            break;
+          case 14:
+            i.topReplies.push(tn.internalBinaryRead(e, e.uint32(), n));
+            break;
+          case 27:
+            i.mixedCards.push(e.bytes());
+            break;
+          case 28:
+            i.subjectTopCards.push(rn.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.cm !== void 0 && t.tag(11, p.LengthDelimited).bytes(e.cm);
+      for (let i = 0; i < e.topReplies.length; i++) tn.internalBinaryWrite(e.topReplies[i], t.tag(14, p.LengthDelimited).fork(), n).join();
+      for (let i = 0; i < e.mixedCards.length; i++) t.tag(27, p.LengthDelimited).bytes(e.mixedCards[i]);
+      for (let i = 0; i < e.subjectTopCards.length; i++) rn.internalBinaryWrite(e.subjectTopCards[i], t.tag(28, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  dn = new an,
+  on = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.ReplyInfo", [{
+        no: 12,
+        name: "content",
+        kind: "message",
+        T: () => nn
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 12:
+            i.content = nn.internalBinaryRead(e, e.uint32(), n, i.content);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.content && nn.internalBinaryWrite(e.content, t.tag(12, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  tn = new on,
+  sn = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.message = e.string();
+            break;
+          case 5:
+            this.binaryReadMap5(i.urls, e, n);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    binaryReadMap5(e, t, n) {
+      let r = t.uint32(),
+        i = t.pos + r,
+        f, o;
+      for (; t.pos < i;) {
+        let [s, l] = t.tag();
+        switch (s) {
+          case 1:
+            f = t.string();
+            break;
+          case 2:
+            o = ye.internalBinaryRead(t, t.uint32(), n);
+            break;
+          default:
+            throw new globalThis.Error("unknown map entry field for bilibili.main.community.reply.v1.Content.urls")
+        }
+      }
+      e[f ?? ""] = o ?? ye.create()
+    }
+    internalBinaryWrite(e, t, n) {
+      e.message !== "" && t.tag(1, p.LengthDelimited).string(e.message);
+      for (let i of globalThis.Object.keys(e.urls)) t.tag(5, p.LengthDelimited).fork().tag(1, p.LengthDelimited).string(i), t.tag(2, p.LengthDelimited).fork(), ye.internalBinaryWrite(e.urls[i], t, n), t.join().join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  nn = new sn,
+  ln = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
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
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  ye = new ln,
+  fn = class extends m {
+    constructor() {
+      super("bilibili.main.community.reply.v1.SubjectTopCard", [{
+        no: 1,
+        name: "type",
+        kind: "enum",
+        T: () => ["bilibili.main.community.reply.v1.Type", pn]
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.type = e.int32();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  rn = new fn;
+var mn = class extends m {
+    constructor() {
+      super("bilibili.pgc.gateway.player.v2.PlayViewReply", [{
+        no: 5,
+        name: "view_info",
+        kind: "message",
+        T: () => un
+      }, {
+        no: 6,
+        name: "play_ext_conf",
+        kind: "message",
+        T: () => cn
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 5:
+            i.viewInfo = un.internalBinaryRead(e, e.uint32(), n, i.viewInfo);
+            break;
+          case 6:
+            i.playExtConf = cn.internalBinaryRead(e, e.uint32(), n, i.playExtConf);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.viewInfo && un.internalBinaryWrite(e.viewInfo, t.tag(5, p.LengthDelimited).fork(), n).join(), e.playExtConf && cn.internalBinaryWrite(e.playExtConf, t.tag(6, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  wn = new mn,
+  hn = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 8:
+            i.tryWatchPromptBar = e.bytes();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  un = new hn,
+  bn = class extends m {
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
+        T: () => yn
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.allowCloseSubtitle = e.bool();
+            break;
+          case 3:
+            i.castTips = yn.internalBinaryRead(e, e.uint32(), n, i.castTips);
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      e.allowCloseSubtitle !== !1 && t.tag(1, p.Varint).bool(e.allowCloseSubtitle), e.castTips && yn.internalBinaryWrite(e.castTips, t.tag(3, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  cn = new bn,
+  gn = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 1:
+            i.code = e.int32();
+            break;
+          case 2:
+            i.message = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  yn = new gn;
+var Bn = class extends m {
+    constructor() {
+      super("bilibili.polymer.app.search.v1.SearchAllResponse", [{
+        no: 4,
+        name: "item",
+        kind: "message",
+        repeat: 2,
+        T: () => kn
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 4:
+            i.item.push(kn.internalBinaryRead(e, e.uint32(), n));
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
+        }
+      }
+      return i
+    }
+    internalBinaryWrite(e, t, n) {
+      for (let i = 0; i < e.item.length; i++) kn.internalBinaryWrite(e.item[i], t.tag(4, p.LengthDelimited).fork(), n).join();
+      let r = n.writeUnknownFields;
+      return r !== !1 && (r == !0 ? u.onWrite : r)(this.typeName, e, t), t
+    }
+  },
+  In = new Bn,
+  Rn = class extends m {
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
+        let [o, s] = e.tag();
+        switch (o) {
+          case 4:
+            i.linktype = e.string();
+            break;
+          default:
+            let l = n.readUnknownField;
+            if (l === "throw") throw new globalThis.Error(`Unknown field ${o} (wire type ${s}) for ${this.typeName}`);
+            let d = e.skip(s);
+            l !== !1 && (l === !0 ? u.onRead : l)(this.typeName, i, o, s, d)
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
+  kn = new Rn;
+
+function Ai(a) {
+  if (a.length === 0) return !0;
+  if (a[0].from !== "0") return !1;
+  for (let e = 1; e < a.length; e++)
+    if (a[e - 1].to !== a[e].from) return !1;
+  return !0
+}
+
+function Tn(a, e, t) {
+  let n = [];
+  Ai(a) || (a = []);
+  let r = 0,
+    i = 0,
+    f = 0;
+  for (; i < a.length || f < e.length;) {
+    if (f < e.length && r >= e[f][0]) {
+      let [o, s] = e[f];
+      if (r >= s) {
+        f++;
+        continue
+      }
+      n.push({
+        type: 2,
+        from: String(Math.max(r, o)),
+        to: String(s),
+        content: "\u5E7F\u544A",
+        cover: ""
+      }), r = s, f++;
+      continue
+    }
+    if (i < a.length) {
+      let o = a[i],
+        s = Number(o.to);
+      if (r >= s) {
+        i++;
+        continue
+      }
+      if (f < e.length && e[f][0] < s) {
+        let l = e[f][0];
+        l > r && (n.push({
+          ...o,
+          from: String(r),
+          to: String(l)
+        }), r = l)
+      } else n.push({
+        ...o,
+        from: String(r),
+        to: String(s)
+      }), r = s, i++
+    } else {
+      let o = e[f][0];
+      r < o && (n.push({
+        type: 2,
+        from: String(r),
+        to: String(o),
+        content: "\u6B63\u7247",
+        cover: ""
+      }), r = o)
+    }
+  }
+  return a.length === 0 && r < t && n.push({
+    type: 2,
+    from: String(r),
+    to: String(t),
+    content: "\u6B63\u7247",
+    cover: ""
+  }), n
+}
+var ri = (a, e) => {
+  let {
+    displayUpList: t
+  } = a.argument, n = Ae.fromBinary(a.response.bodyBytes);
+  if (n.topicList = void 0, n.dynamicList) {
+    let r = [15, 18];
+    n.dynamicList.list = n.dynamicList.list.filter(i => !r.includes(i.cardType))
+  }
+  return Si(n, t), a.response.bodyBytes = Ae.toBinary(n), e()
+};
+
+function Si(a, e) {
+  if (e === "show" || xn().startsWith("iPad")) return;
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
+var ai = (a, e) => {
+    let t = $e.fromBinary(a.response.bodyBytes);
+    return t.viewInfo && (t.viewInfo.promptBar = void 0), t.playArcConf?.arcConfs && Object.values(t.playArcConf.arcConfs).forEach(n => {
+      n.isSupport && n.disabled && (n.disabled = !1, n.extraContent = void 0, n.unsupportScene.length = 0)
+    }), a.response.bodyBytes = $e.toBinary(t), e()
+  },
+  oi = (a, e) => {
+    let t = Je.fromBinary(a.response.bodyBytes),
+      {
+        backgroundPlayConf: n,
+        castConf: r
+      } = t.playArc || {};
+    return [n, r].forEach(i => {
+      i && (!i.isSupport || i.disabled) && (i.isSupport = !0, i.disabled = !1, i.extraContent = void 0, i.unsupportScene.length = 0)
+    }), a.response.bodyBytes = Je.toBinary(t), e()
+  },
+  si = (a, e) => {
+    let t = tt.fromBinary(a.response.bodyBytes),
+      n = ["rcmdOneItem", "smallCoverV5Ad", "topicList"];
+    return t.items = t.items.filter(r => {
+      if (r.item.oneofKind === "smallCoverV5") {
+        let i = r.item.smallCoverV5;
+        return i.base?.fromType === "recommend" && !i.base.adInfo.length
+      }
+      return !n.includes(r.item.oneofKind)
+    }), a.response.bodyBytes = tt.toBinary(t), e()
+  },
+  li = (a, e) => {
+    let t = ut.fromBinary(a.response.bodyBytes);
+    return t.label = void 0, t.cmIpad = void 0, t.cmConfig = void 0, t.reqUser && (t.reqUser.elecPlusBtn = void 0), t.cms.length = 0, t.specialCellNew.length = 0, t.relates = t.relates.filter(n => !n.cm.length), a.response.bodyBytes = ut.toBinary(t), e()
+  },
+  fi = (a, e) => {
+    let {
+      sponsorBlock: t
+    } = a.argument, n = ct.fromBinary(a.response.bodyBytes);
+    return n.videoGuide = void 0, ui(t) && (a.state.isDanmakuAirborneEffective && n.chronos && ci(n.chronos, a.state.biliVariant), a.state.segments && a.state.videoDuration && (n.points = Tn(n.points, a.state.segments, a.state.videoDuration), n.pointPermanent = !0)), a.response.bodyBytes = ct.toBinary(n), e()
+  },
+  pi = (a, e) => {
+    let t = yt.fromBinary(a.response.bodyBytes);
+    return t.list = t.list.filter(n => !n.cm.length), a.response.bodyBytes = yt.toBinary(t), e()
+  };
+var di = (a, e) => {
+  let {
+    sponsorBlock: t
+  } = a.argument, n = Jt.fromBinary(a.response.bodyBytes);
+  return n.dm = void 0, ui(t) && (a.state.isDanmakuAirborneEffective && n.chronos && ci(n.chronos, a.state.biliVariant), a.state.segments && a.state.videoDuration && (n.videoGuide || (n.videoGuide = {}), n.videoGuide.videoPoint || (n.videoGuide.videoPoint = {
+    points: [],
+    pointPermanent: !0
+  }), n.videoGuide.videoPoint.points = Tn(n.videoGuide.videoPoint.points, a.state.segments, a.state.videoDuration), n.videoGuide.videoPoint.pointPermanent = !0)), a.response.bodyBytes = Jt.toBinary(n), e()
+};
+
+function ui(a) {
+  return !!(a && a !== "#")
+}
+
+function ci(a, e) {
+  let t = Fi(),
+    n = t[a.md5];
+  n || (n = t[e] || t.universal, P.warn(`MD5 mismatch detected. Received: ${a.md5}; File: ${a.file}.`, "Please update the app or script to the latest version.", "If you are already using the latest version, please contact the author for adjustments.")), a.md5 = n, a.file = `https://raw.githubusercontent.com/kokoryh/chronos/refs/heads/master/${n}.zip`, a.sign = void 0
+}
+
+function Fi() {
+  return {
+    universal: "106d21a147f49e9d4ef86e2e8523474f",
+    hd2: "e5a968f1a5055bbe5c12e67b100a6dcb",
+    inter: "8c3feda2e92bf60e8a7aeade1a231586",
+    "5bca6725b04c018358e69be749f0ee11": "106d21a147f49e9d4ef86e2e8523474f",
+    "45b564f5ba1fdd3746406937059addd8": "e5a968f1a5055bbe5c12e67b100a6dcb",
+    "325e7073ffc6fb5263682fecdcd1058f": "932002070dc1b51241198a074d2279fc",
+    "3a14beddd23328eaddfe9f0eb048d713": "8c3feda2e92bf60e8a7aeade1a231586"
+  }
+}
+var yi = (a, e) => {
+    let t = Xt.fromBinary(a.response.bodyBytes);
+    return t.relates = gi(t.relates), a.response.bodyBytes = Xt.toBinary(t), e()
+  },
+  mi = (a, e) => {
+    let t = Ht.fromBinary(a.response.bodyBytes);
+    return t.cm = void 0, t.reqUser && (t.reqUser.elecPlusBtn = void 0), t.tab?.tabModule.forEach(n => {
+      n.tab.oneofKind === "introduction" && (n.tab.introduction.modules = bi(n.tab.introduction.modules))
+    }), a.response.bodyBytes = Ht.toBinary(t), e()
+  },
+  hi = (a, e) => {
+    let t = Yt.fromBinary(a.response.bodyBytes);
+    return t.cm = void 0, t.module && (t.module.modules = bi(t.module.modules)), a.response.bodyBytes = Yt.toBinary(t), e()
+  };
+
+function bi(a) {
+  let e = [18, 29, 37, 55, 63];
+  return a.filter(t => e.includes(t.type) ? !1 : (t.type === 3 && t.data.oneofKind === "headLine" ? t.data.headLine.label = void 0 : t.type === 28 && t.data.oneofKind === "relates" && (t.data.relates.cards = gi(t.data.relates.cards)), !0))
+}
+
+function gi(a) {
+  let e = [4, 5, 6, 7, 11];
+  return a.filter(t => !e.includes(t.relateCardType) && !t.cmStock.length && !t.basicInfo?.uniqueId)
+}
+var wi = (a, e) => {
+    let t = en.fromBinary(a.response.bodyBytes);
+    return t.qoe = void 0, t.activityMeta.length = 0, t.command?.commandDms.length && (t.command.commandDms.length = 0), a.response.bodyBytes = en.toBinary(t), e()
+  },
+  ki = (a, e) => {
+    let {
+      purifyComment: t
+    } = a.argument, n = dn.fromBinary(a.response.bodyBytes);
+    n.cm = void 0, n.mixedCards.length = 0;
+    let r = [3, 5];
+    if (n.subjectTopCards = n.subjectTopCards.filter(i => !r.includes(i.type)), t) {
+      let i = /https:\/\/b23\.tv\/(?:cm|mall)/,
+        f = /淘宝|某宝|天猫|京东|狗东|拼多多|饿了么|美团|转转|妙界|神气小鹿/;
+      n.topReplies = n.topReplies.filter(o => {
+        let s = o.content?.urls || {},
+          l = o.content?.message || "";
+        return !Object.keys(s).some(d => i.test(d)) && !i.test(l) && !f.test(l)
+      })
+    }
+    return a.response.bodyBytes = dn.toBinary(n), e()
+  },
+  Bi = (a, e) => {
+    let t = wn.fromBinary(a.response.bodyBytes);
+    return t.viewInfo && (t.viewInfo.tryWatchPromptBar = void 0), t.playExtConf?.castTips && (t.playExtConf.castTips = {
+      code: 0,
+      message: ""
+    }), a.response.bodyBytes = wn.toBinary(t), e()
+  },
+  Ri = (a, e) => {
+    let t = In.fromBinary(a.response.bodyBytes),
+      n = /_ad_?/;
+    return t.item = t.item.filter(r => !n.test(r.linktype)), a.response.bodyBytes = In.toBinary(t), e()
+  };
+var R = new J({
+  matchPath: Cn
+});
+R.post("v2.Dynamic/DynAll", L, ri);
+R.post("playerunite.v1.Player/PlayViewUnite", ai);
+R.post("playurl.v1.PlayURL/PlayView", oi);
+R.post("v1.Popular/Index", si);
+R.post("view.v1.View/View", li);
+R.post("view.v1.View/ViewProgress", L, we, fi);
+R.post("view.v1.View/RelatesFeed", pi);
+R.post("viewunite.v1.View/ViewProgress", L, we, di);
+R.post("viewunite.v1.View/RelatesFeed", yi);
+R.post("viewunite.v1.View/View", mi);
+R.post("viewunite.v1.View/AIRelateAsync", hi);
+R.post("v1.DM/DmView", wi);
+R.post("v1.Reply/MainList", L, ki);
+R.post("v2.PlayURL/PlayView", Bi);
+R.post("v1.Search/SearchAll", Ri);
+var Nn = new H;
+Nn.use(Un).use(En).use(Wn).use(R.routes()).use(R.notFound());
+Nn.run();
```
</details>

更新数量：1
**2026-11-29 19:51 · D**

**test.js**（修改） · +214 / -1701

<details>
<summary>展开差异（+214 / -1701）</summary>

```diff
--- 旧版
+++ 新版
@@ -1,354 +1,10 @@
-// Build: bun run build youtube
+// Generated from modules/youtube/src/ and assets/; run npm run build --workspace youtube.
 (() => {
-  const ON_THE_GO_BUNDLE_TEMPLATE = "on_the_go_controls.eml-fe|f87c8ecdb154dadd";
-  const ON_THE_GO_RESOURCES_BASE64 =
-    "CteBAdqBiO8Fz4EBCj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OBKJgQGyx86HBYGBARLzgAEKBAgGEAkKBAgHEAUKBAgKEAgKBAgYEA4KBAgZEAIKBAgfEA4KBAggEA4KBAgoEA4KBAgtEA4KBAgwEA4KBAgxEA4KBAgyEA4KBAg0EA4KBAg6EA4KBAg/EA4KBAhMEA4KBAhREA4KBAhUEA4KBAhVEA4KBAhZEA4SBAgBGAESiGIIAhgCIoFiGv5hChEIARINGgsKCQjEyOFMEgIaAAofCAISGxoZChcI65i9UBIQGg4KDAgHEggILTIECgIIAwrHYQgDEsJhWr9hCAESumEat2EKEQgBEg0aCwoJCKeU3EsSAhoACoEBCAISfRp7CnkIhIu9UBJyGnAKDAgKEggIMDIECgIIAQoMCAsSCAgxMgQKAggFCgwIDBIICDIyBAoCCAQKEAgCEgwaCgoICAESBBICCBAKDAgTEggINDIECgIIAQokCAkSIBoeChwIBxIYGhYKFAgBEhASDggEEgIIBBICCAESAggECp1gCAMSmGBalWAIARK6FiK3Fgq0FgoKUggIARIEEgIIFRKlFhqiFgoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBArdFQgDEtgVWtUVCAES0BUazRUKtREIARKwERqtEQqqEQi5lNxLEqIRGp8RCpwRCAESlxEalBEKDAgCEggIOjIECgIIAgqzCQgBEq4JIqsJCjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIARICCDMSEBIOCAYSAggBEgIIMxICCAES6gha5wgIARLiCCLfCArmBwrMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMIgwMSlAEikQEKjgEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIqGigKJggGEiIaIAoeCOoHEhkaFwoVCAESERoPCg0IARIJCCgyBQoDCIMDEnQacgpwCAMSbBpqChAIAhIMEgoIBhICCAESAggCCiIIAxIeIhwKFAoMEgoIARICCAQSAggLEgQSAggIEgQSAggLCjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAArNBwgDEsgHGsUHCsIHCPmj3EkSugcatwcKtAcIBhKvByKsBwqpBwr+Blr7BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAESAggzEswGWskGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIlUiMIARIfSh0IARIICAcyBAoCCAAaD1INCAISCQgoMgUKAwiDAxImGiQKIggBEh4iHAoUCgwSCggBEgIIBBICCAsSBBICCAgSBBICCAsKkgQIAhKNBBqKBApcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKzQEIuZe9UBLFARrCAQq/AQgBEroBIrcBCrQBCgwSCggBEgIIBBICCAsSowEaoAEKnQEI4KqfURKVARqSAQqPAQgBEooBWocBCAESdSJzCnEKLhIsCAESAggDEgIIARINGgsIBzIHCgUI/5zcexICCAESDRoLCAcyBwoFCJuNpXMSPxo9CjsIm42lcxI0GjIKDAgBEggITDIECgIIAQoQCAMSDBIKCAYSAggBEgIIBgoQCAISDBIKCAYSAggBEgIICBIMEgoIBhICCAESAggECj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCggIAhIEEgIIAwoMCAMSCAgKMgQKAggACggIARIEEgIICgp9COuYvVASdhp0CkAIBRI8IjoKHgoMEgoIARICCAQSAggLEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHChAIARIMEgoIBhICCAESAggFChAIBBIMEgoIBhICCAESAggRCgwIBhIICAoyBAoCCAEKGwiWkelQEhQaEgoQCAESDBIKCAYSAggBEgIICBLfFSLcFQrZFQoKUggIARIEEgIIFRLKFRrHFQoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBAqCFQgDEv0UWvoUCAES9RQa8hQK6hAIARLlEBriEArfEAi5lNxLEtcQGtQQCtEQCAESzBAayRAKDAgCEggIOjIECgIIAgqHCQgBEoIJIv8ICjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIAhICCDMSEBIOCAYSAggCEgIIMxICCAESvghauwgIARK2CCKzCArcBwrHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEo8BIowBCokBCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSJRojCiEIBhIdGhsKGQjqBxIUGhIKEAgBEgwaCgoICAESBBICCBkSUhpQCk4IAxJKGkgKCAgCEgQSAggYCggIAxIEEgIICAoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKrgcIAxKpBxqmBwqjBwj5o9xJEpsHGpgHCpUHCAYSkAcijQcKigcK+QZa9gYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggCEgIIMxLHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEgwaCgoICAESBBICCAgKggQIAhL9Axr6AwpcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKyQEIuZe9UBLBARq+AQq7AQgBErYBIrMBCrABCggICjIECgIIARKjARqgAQqdAQjgqp9REpUBGpIBCo8BCAESigFahwEIARJ1InMKcQouEiwIARICCAMSAggBEg0aCwgHMgcKBQj/nNx7EgIIARINGgsIBzIHCgUIm42lcxI/Gj0KOwibjaVzEjQaMgoMCAESCAhMMgQKAggBChAIAxIMEgoIBhICCAISAggGChAIAhIMEgoIBhICCAISAggIEgwSCggGEgIIAhICCAQKPgiVl71QEjcaNQozCAYSLxotCisI3KCKWhIkGiIKCAgCEgQSAggDCgwIAxIICAoyBAoCCAAKCAgBEgQSAggKCnEI65i9UBJqGmgKPAgFEjgiNgoaCggICjIECgIIARIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoICAESBBICCBYKEAgEEgwSCggGEgIIAhICCBEKDAgGEggICjIECgIIAQobCJaR6VASFBoSChAIARIMEgoIBhICCAISAggIEtIHGs8HChEIARINGgsKCQinlNxLEgIaAApfCAISWxpZClcIhIu9UBJQGk4KDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECgwICxIICDEyBAoCCAMKEAgDEgwaCgoICAESBBICCBIKEAgCEgwaCgoICAESBBICCBIK2AYIAxLTBlrQBggBEtcDItQDCtEDCgQSAggHEsgDGsUDChEIARINGgsKCQinlNxLEgIaAAqvAwgCEqoDGqcDCjsIhIu9UBI0GjIKDAgREggIVDIECgIIAgoQCAMSDBoKCggIARIEEgIIDgoQCAISDBoKCggIARIEEgIIDgrnAgiVl71QEt8CGtwCCggIBRIEEgIIDwrPAggBEsoCIscCCrABChpKGAgBEgoIVRIGCAQSAggGGggIVTIECgIIAhKRASKOAQpECihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBBICCAcSAghsEhgSFggEEgIIBxICCGwSChoICAcyBAoCCC8SRiJECjQKJFIiCAESHkocCAESCAgHMgQKAggAGg5SDAgCEggSBggEEgIIBxIMEgoIBBICCAcSAggvEgwSCggEEgIIARICCDcSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggqEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIKhIMEgoIBBICCAESAghJEvECGu4CCrABCAESqwEaqAEKpQEIoLrkpQESnAEamQEKEAgDEgwSCggBEgIIBBICCAcKKwgEEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAEKKwgFEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAIKKwgGEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAcKuAEIAhKzARqwAQotCISLvVASJhokChAIAxIMGgoKCAgBEgQSAggMChAIAhIMGgoKCAgBEgQSAggMCj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCgwIAxIICAoyBAoCCAAKCAgCEgQSAggNCggIARIEEgIICgo/COuYvVASOBo2ChIIBRIOWgwIARIICFEyBAoCCAIKDAgGEggICjIECgIIAQoICAESBBICCBMKCAgEEgQSAggUEt8VItwVCtkVCgpSCAgBEgQSAggVEsoVGscVChEIARINGgsKCQinlNxLEgIaAAotCAISKRonCiUIhIu9UBIeGhwKDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECoIVCAMS/RRa+hQIARL1FBryFArqEAgBEuUQGuIQCt8QCLmU3EsS1xAa1BAK0RAIARLMEBrJEAoMCAISCAg6MgQKAggCCocJCAESggki/wgKPAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggDEgIIMxIQEg4IBhICCAMSAggzEgIIARK+CFq7CAgBErYIIrMICtwHCscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSjwEijAEKiQEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIlGiMKIQgGEh0aGwoZCOoHEhQaEgoQCAESDBoKCggIARIEEgIIGxJSGlAKTggDEkoaSAoICAISBBICCBoKCAgDEgQSAggICjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAAquBwgDEqkHGqYHCqMHCPmj3EkSmwcamAcKlQcIBhKQByKNBwqKBwr5Blr2BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAMSAggzEscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSDBoKCggIARIEEgIICAqCBAgCEv0DGvoDClwIhIu9UBJVGlMKGAgCEhQaEgoQCAESDFIKCAUSBggHEgIIAwoYCAMSFBoSChAIARIMUgoIBRIGCAcSAggDCg8IDhILCBkyBwoFDQAAAAAKDAgQEggIMjIECgIIAgrJAQi5l71QEsEBGr4BCrsBCAEStgEiswEKsAEKCAgKMgQKAggBEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIAxICCAYKEAgCEgwSCggGEgIIAxICCAgSDBIKCAYSAggDEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKcQjrmL1QEmoaaAo8CAUSOCI2ChoKCAgKMgQKAggBEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHCggIARIEEgIIFwoQCAQSDBIKCAYSAggDEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIAxICCAgSuhYitxYKtBYKClIICAESBBICCBUSpRYaohYKEQgBEg0aCwoJCKeU3EsSAhoACi0IAhIpGicKJQiEi71QEh4aHAoMCAoSCAgwMgQKAggDCgwIDBIICDIyBAoCCAQK3RUIAxLYFVrVFQgBEtAVGs0VCrURCAESsBEarREKqhEIuZTcSxKiERqfEQqcEQgBEpcRGpQRCgwIAhIICDoyBAoCCAIKswkIARKuCSKrCQo8CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAQSAggzEhASDggGEgIIBBICCDMSAggBEuoIWucICAES4ggi3wgK5gcKzAZayQYIAhKdBlqaBggCEoEBWn8IAhJgWl4IAhIsEioIARICCAMSAggBEg4aDAgHMggKBgij05+OAhICCAESChoICAcyBAoCCAYSLBIqCAESAggDEgIIARINGgsIBzIHCgUInti/RhICCAESCxoJCAcyBQoDCOoHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCIoCEpEFWo4FCAMSzgRaywQIAxKLBFqIBAgDEsgDWsUDCAMShQNaggMIAxLCAlq/AggDEv8BWvwBCAMSvAFauQEIAxJ6WngIAxI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggBEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAISGRIXCAESAggHEgYIiJfhpwESAggBEgMIqQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAxIZEhcIARICCAcSBgiIl+GnARICCAESAwiqAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggEEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCLMCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAUSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBhIZEhcIARICCAcSBgiIl+GnARICCAESAwi/AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMQCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAgSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICRIZEhcIARICCAcSBgiIl+GnARICCAESAwjGAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggKEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCOECEiVSIwgBEh9KHQgBEggIBzIECgIIABoPUg0IAhIJCCgyBQoDCPMCEpQBIpEBCo4BCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSKhooCiYIBhIiGiAKHgjqBxIZGhcKFQgBEhEaDwoNCAESCQgoMgUKAwjzAhJ0GnIKcAgDEmwaagoQCAISDBIKCAYSAggEEgIIAgoiCAMSHiIcChQKDBIKCAESAggEEgIIChIEEgIICBIEEgIICwoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKzQcIAxLIBxrFBwrCBwj5o9xJEroHGrcHCrQHCAYSrwcirAcKqQcK/gZa+wYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggEEgIIMxLMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMI8wISJhokCiIIARIeIhwKFAoMEgoIARICCAQSAggKEgQSAggIEgQSAggLCpIECAISjQQaigQKXAiEi71QElUaUwoYCAISFBoSChAIARIMUgoIBRIGCAcSAggDChgIAxIUGhIKEAgBEgxSCggFEgYIBxICCAMKDwgOEgsIGTIHCgUNAAAAAAoMCBASCAgyMgQKAggCCs0BCLmXvVASxQEawgEKvwEIARK6ASK3AQq0AQoMEgoIARICCAQSAggKEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIBBICCAYKEAgCEgwSCggGEgIIBBICCAgSDBIKCAYSAggEEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKfQjrmL1QEnYadApACAUSPCI6Ch4KDBIKCAESAggEEgIIChIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoQCAESDBIKCAYSAggEEgIIBQoQCAQSDBIKCAYSAggEEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIBBICCAgSEAgDEAcYBCIICAcyBAoCCCQSVAgEGAQiTiJMCkAKLFIqCAESJkokCAESCAgHMgQKAggAGhZSFAgCEhASDggBEgIIBxIGCMul76cBEhASDggBEgIIBxIGCMul76cBEggSBggBEgIIAhIsCAUQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAkSnAIIBhgEIpUCIpICCoUCCiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUS3AEa2QEKIwgBEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIARIGCP/C7NsBCiMIAhIfUh0IBBIZEhcIARICCAUSAwiZEhICCAISBgj/wuzbAQojCAMSH1IdCAQSGRIXCAESAggFEgMImRISAggDEgYI/8Ls2wEKIwgEEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIBBIGCP/C7NsBChUIBRIREg8IARICCAUSAwiZEhICCAUKFQgGEhESDwgBEgIIBRIDCJkSEgIIBgoVCAcSERIPCAESAggFEgMImRISAggHEggSBggBEgIIARIsCAcQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUSmAEICBgEIpEBIo4BCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIIBxICCGwSGBIWCAQSAggHEgIIbBIKGggIBzIECgIIRhJGIkQKNAokUiIIARIeShwIARIICAcyBAoCCAAaDlIMCAISCBIGCAQSAggHEgwSCggEEgIIBxICCEYSDBIKCAQSAggBEgIITxIrCAkQChgEIiNKIQgBEhMIGBIPCAESAggHEgMI7wcSAggBGggIGDIECgIIHRKnAQgKGAQioAEinQEKmgEKBBICCAkSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggBEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIARIMEgoIBBICCAESAghWEhIICxgEIgwSCggEEgIIARICCA4SkgEIDBAZGAQiiQEihgEKEwoEEgIIBxILCBkyBwoFDQAAMEISbyJtCl4KBBICCAUSViJUCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIICRICCCYSGBIWCAQSAggJEgIIJhIKGggIBzIECgIIAhIMEgoIBBICCAkSAggCEgsIGTIHCgUNAABgQhImCA0QBxgEIh4iHAoQCgQSAggHEggIBzIECgIIJBIICAcyBAoCCCwSEwgOEBkYBCILCBkyBwoFDQAAkEISEwgPEBkYBCILCBkyBwoFDQAAEEISEwgQEBkYBCILCBkyBwoFDQAAtEISHwgREAoYBCIXEhUIARICCAcSAwj+BxICCB8SBAjp0x0SJAgSEBkYBCIcIhoKGAoQWg4IAhIEEgIIERIEEgIIBxIEEgIIDhLHAQgTEAYYBCK+ASK7AQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAISCBIGCAYSAggGCioKHkocCAESDggfEgoIARICCAQSAggHGggIHzIECgIIAxIIEgYIBhICCAUKKgoeShwIARIOCB8SCggBEgIIBBICCAcaCAgfMgQKAggHEggSBggGEgIIBQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAYSCBIGCAYSAggHEgkIBjIFCgMKASASMggUEAYYBCIqCAYyJgokCiJpZC5wbGF5ZXJfY29udHJvbHMucGxheWJhY2suYnV0dG9uEhQIFRAKGAQiDBIKCAESAggEEgIIHhJSCBYQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggREgwSCggBEgIIBBICCBESDBIKCAYSAggCEgIIBRJSCBcQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggSEgwSCggBEgIIBBICCBISDBIKCAYSAggDEgIIBRL0AggYEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI2AMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJcBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjZAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI2gMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCNsDCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjcAxINEgsIBBICCAMSAwiXARLHBQgZECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwipAxIJCCgyBQoDCKkDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKEDEgkIKDIFCgMIoQMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIowMSCQgoMgUKAwijAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwilAxIJCCgyBQoDCKUDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKcDEgkIKDIFCgMIpwMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIqwMSCQgoMgUKAwirAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIoQMSCQgoMgUKAwihAxL0AggaEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI3QMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJgBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjeAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI3wMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCOADCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjhAxINEgsIBBICCAMSAwiYARLHBQgbECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwiqAxIJCCgyBQoDCKoDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKIDEgkIKDIFCgMIogMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcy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YrECEqMCGqACChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECsMBCAUSvgEauwEKqgEIBRKlASKiAQpMCixSKggBEiZKJAgBEggIGDIECgIIABoWUhQIAhIQEg4IARICCAQSAggHEgIIbBIcEhoIARICCAQSAggHEgIIbBIKGggIGDIECgIIRhJSIlAKPAooUiYIARIiSiAIARIICBgyBAoCCAAaElIQCAISDBIKCAESAggEEgIIBxIQEg4IARICCAQSAggHEgIIRhIQEg4IARICCAQSAggBEgIITwoMCAESCAglMgQKAggAKJaakduv9ezy3AES3AIq2QIISBIMEgoIAxICCAESAggFGsICYr8CErECGq4CChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECtEBCAUSzAEayQEKDAgBEggSBghIEgIIAQoMCAISCBIGCEgSAggCCqoBCAUSpQEiogEKTAosUioIARImSiQIARIICBgyBAoCCAAaFlIUCAISEBIOCAESAggEEgIIBxICCGwSHBIaCAESAggEEgIIBxICCGwSChoICBgyBAoCCAYSUiJQCjwKKFImCAESIkogCAESCAgYMgQKAggAGhJSEAgCEgwSCggBEgIIBBICCAcSEBIOCAESAggEEgIIBxICCAYSEBIOCAESAggEEgIIARICCDgolpqR26/17PLcASBJKEoKFAgFEhAaDgoMCAMSCAhpMgQKAggFKMqn+8eRyseEOQoiCAISHiIcChAKBBICCAoSCAglMgQKAggDEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAMKDAgQEggISTIECgIIAhK8Axq5AwrrAggBEuYCGuMCCuACCNyU3EsS2AIa1QIKxAIIARK/AmK8AhKuAhqrAgoRCAESDRILCAESAggDEgMI8gcKEQgCEg0SCwgBEgIIAxIDCO8HCgwIAxIIEgYIARICCAYKDAgEEggSBggDEgIIAgqqAQgFEqUBIqIBCkwKLFIqCAESJkokCAESCAgYMgQKAggAGhZSFAgCEhASDggBEgIIBBICCAcSAghsEhwSGggBEgIIBBICCAcSAghsEgoaCAgYMgQKAghIElIiUAo8CihSJggBEiJKIAgBEggIGDIECgIIABoSUhAIAhIMEgoIARICCAQSAggHEhASDggBEgIIBBICCAcSAghIEhASDggBEgIIBBICCAESAghOCggIBxIEEgIIMQoMCAgSCAhVMgQKAggZCgwICRIIEgYIARICCAQKFAgGEhAaDgoMCAMSCAhpMgQKAggFKNiMkrnOnfLviQEKDAgCEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAEKDAgQEggISTIECgIIAhLQDSLNDQrKDQoQWg4IAxIEEgIIGxIEEgIIHBK1DRqyDQoRCAESDRoLCgkIp5TcSxICGgAKcAgCEmwaagpoCISLvVASYRpfCgwIChIICEYyBAoCCAEKDAgQEggISTIECgIIBApBCAgSPRo7CjkIARI1GjMKMQgBEi0iKwoTCgQSAggaEgsIHzIHCgUNAAAAABIUEhIIARICCAQSAggEEgIIARICCAMKqgwIAxKlDFqiDAgBEo0GIooGCocGCgQSAggbEv4FGvsFCssFCAESxgUawwUKwAUIua29UBK4BRq1BQo8CAMSOBo2CjQIspmEUhItGisKKQgBEiUIBjIhCh8KHWJhZGdlLmVtbC1mZXw1MjkxY2ZlYWJjZTM4YjJmCi0IBRIpGicKJQjH9N1cEh4aHAoMCAcSCBIGCAMSAggPCgwIBBIIEgYIARICCAMKxQQIBhLABBq9BAqrAgj3wvBZEqMCGqACCg8IAhILCBgyBwoFCMf03VwKjAIIARKHAjqEAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggFChAIAxIMOgoKCAgYMgQKAggFCg0IBhIJCIIBMgQKAggCCo8BCJX+m7gBEoYBGoMBCg8IAhILCBgyBwoFCMf03VwKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKewiW/pu4ARJzGnEKDwgCEgsIGDIHCgUIx/TdXApeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIIBQorCAISJxolCiMIhIu9UBIcGhoKGAgJEhQaEgoQCAcSDBoKCggIARIEEgIIHRKNBiKKBgqHBgoEEgIIHBL+BRr7BQrLBQgBEsYFGsMFCsAFCLmtvVASuAUatQUKPAgDEjgaNgo0CLKZhFISLRorCikIARIlCAYyIQofCh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZgotCAUSKRonCiUIx/TdXBIeGhwKDAgHEggSBggDEgIIEAoMCAQSCBIGCAESAggDCsUECAYSwAQavQQKqwII98LwWRKjAhqgAgoPCAISCwgYMgcKBQjH9N1cCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIIBQoQCAMSDDoKCggIGDIECgIIBQoNCAYSCQiCATIECgIIAgqPAQiV/pu4ARKGARqDAQoPCAISCwgYMgcKBQjH9N1cCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCnsIlv6buAEScxpxCg8IAhILCBgyBwoFCMf03VwKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAUKKwgCEicaJQojCISLvVASHBoaChgICRIUGhIKEAgHEgwaCgoICAESBBICCB0Sjg4iiw4KiA4KBBICCBAS/w0a/A0KEQgBEg0aCwoJCKeU3EsSAhoACiIIAhIeGhwKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/CsINCAMSvQ1aug0IARKZAxqWAwoRCAESDRoLCgkIp5TcSxICGgAKygEIAhLFARrCAQqmAQiEi71QEp4BGpsBCgwIChIICEYyBAoCCAMKDAgMEggISTIECgIIBAolCAMSIRofCg8IARILCB8yBwoFDQAAgD8KDAgCEggISjIECgIIAgoQCAISDBoKCggIARIEEgIIEwpECAkSQBo+CjwIARI4GjYKNAgBEjAiLgosCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCAgSBBICCBIKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACrMBCAMSrgFaqwEIARKmARqjAQpVCAESURpPCk0InKzQ+AESRRpDCkEIARI9IjsKOQosEioIARICCAYSAggBEg4aDAgYMggKBgjijtGxAhICCAESChoICBgyBAoCCAESCQiJATIECgIIAQpKCAISRhpECkIIhIu9UBI7GjkKEAgCEgwaCgoICAESBBICCBEKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAISmQoilgoKkwoKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICBLqCRrnCQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIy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iAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCMiPqfUBCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCMiPqfUBCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggDCjsIAhI3GjUKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/ChcIlZe9UBIQGg4KDAgHEggIETIECgIIABKlLxqiLwoRCAESDRoLCgkIp5TcSxICGgAKlwEIAhKSARqPAQp0CISLvVASbRprCgwIChIICEYyBAoCCAEKDAgLEggIRzIECgIIBQoMCAwSCAhJMgQKAggCCg0IExIJCJEBMgQKAggBCg8IDRILCB8yBwoFDQAAgD4KHwgJEhsaGQoXCAcSExoRCg8IARILCB8yBwoFDQAAwEEKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACvItCAMS7S1a6i0IARKZByKWBwqTBwokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggNEuoGGucGChEIARINGgsKCQinlNxLEgIaAApVCAISURpPCk0IhIu9UBJGGkQKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCB8KEAgCEgwaCgoICAESBBICCB8KDAgMEggISTIECgIIBAr6BQgDEvUFWvIFCAES7QUa6gUK5wUIARLiBRrfBQrcBQi5rb1QEtQFGtEFCkYIAxJCGkAKPgiymYRSEjcaNQozCAESLwgGMisKKQonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5CjwIBRI4GjYKNAjEosiCARIsGioKDAgKEggSBggDEgIIDQoMCAMSCBIGCAESAggECgwIBhIIEgYIARICCAMKyAQIBhLDBBrABAqsAgj3wvBZEqQCGqECChAIAhIMCBgyCAoGCMSiyIIBCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBgoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICQoQCAMSDDoKCggIGDIECgIICQoNCAYSCQiCATIECgIIAgqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgjEosiCAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAYKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgjEosiCAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICRKvCRqsCQrRBwgBEswHGskHCsYHCLmtvVASvgcauwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKdggFEnIacApuCLr3oK0BEmYaZAoQCAUSDBoKCggIEBIEEgIIQgo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAESCBIGCAESAggECgwICxIIEgYIARICCAMK9QUIBhLwBRrtBQrZAwj3wvBZEtEDGs4DChAIAhIMCBgyCAoGCLr3oK0BCrkDCAEStAM6sQMKqgEipwEKpAEKSEpGCAYSOAgYUjQIAxIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5GggIGDIECgIIABJYGlYKNAgBEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgCEggIGDIECgIIBgoQCAMSDDoKCggIGDIECgIIBgp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAgKEAgDEgw6CgoICBgyBAoCCAgKDQgGEgkIggEyBAoCCAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCLr3oK0BCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCLr3oK0BCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggICjUIBBIxCAYyLQorCilhdWRpb190b2dnbGVfb25seV92aWRlb19hY3Rpb25fYnV0dG9uX2tleQqeAQgCEpkBGpYBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAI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ZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAotCAQSKQgGMiUKIwohdmFyaXNwZWVkX3ZpZGVvX2FjdGlvbl9idXR0b25fa2V5CrIBCAISrQEaqgEKSQiEi71QEkIaQAoICA4SBBICCEUKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCEcKEAgCEgwaCgoICAESBBICCB4KXQiVl71QElYaVApSCAYSThpMCkoIkKzckgESQhpACjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggJEgYI/8Ls2wESAggECggIAxIEEgIIIBK7CRq4CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAcKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAopCAQSJQgGMiEKHwodcXVldWVfdmlkZW9fYWN0aW9uX2J1dHRvbl9rZXkKsgEIAhKtARqqAQpJCISLvVASQhpACggIDhIEEgIIRQoQCAQSDBoKCggIARIEEgIIRgoQCAMSDBoKCggIARIEEgIIRwoQCAISDBoKCggIARIEEgIIHgpdCJWXvVASVhpUClIIBhJOGkwKSgiQrNySARJCGkAKNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAcSBgj/wuzbARICCAQKCAgDEgQSAgggEhMIAxgEIg0SCwgBEgIIARIDCJUSEjkIBBAGGAQiMQgGMi0KKwopL3lvdXR1YmUvYXBwL29uX3RoZV9nb19tZW51X3RyaWdnZXJfc3RhdGUSNwgFEAYYBCIvCAYyKwopCicveW91dHViZS9hcHAvb25fdGhlX2dvX2F1ZGlvX29ubHlfc3RhdGUSQAgGEAsYBCI4GjYKNAjWlelQEi0aKwopCLXhn48BEiEaHwodCAISGRoXChUIAxIRCAYyDQoLCglvbi10aGUtZ28SJggHEBEYBCIeShwIARIOCBASCggBEgIIBRICCAUaCAgQMgQKAggAEiYICBARGAQiHkocCAESDggQEgoIARICCAUSAggFGggIEDIECgIIARImCAkQERgEIh5KHAgBEg4IEhIKCAESAggFEgIIBhoICBIyBAoCCAESVAgKEBEYBCJMWkoIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIBBJUCAsQERgEIkxaSggDEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggBEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggCEhgIDBARGAQiEFoOCAISBBICCAsSBBICCAgSZwgNEBEYBCJfIl0KUQorEikIARICCAYSAggBEg0aCwgYMgcKBQjd5bR7EgIIARIKGggIGDIECgIIChIiSiAIARISCB0SDggBEgIIBRICCAoSAggDGggIHTIECgIIAxIICBEyBAoCCAASGAgOEB8YBCIQEg4IARICCAUSAggEEgIIAhIyCA8QERgEIipKKAgEEhIIHxIOCAESBgj+3cLgARICCAEaEBIOCAESBgj+3cLgARICCAMSNwgQEBEYBCIvEi0IARICCAYSAggBEg0aCwgYMgcKBQjdrbJ1EgIIARIOGgwIGDIICgYInKzQ+AESEwgREB8YBCILCB8yBwoFDQAANEISEwgSEB8YBCILCB8yBwoFDQAAcEESWwgTEB8YBCJTIlEKSQokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggIEiEIH1odCAQSDQgGMgkKBwoFYSBiICsSBBICCBESBBICCBISBBICCBESLAgUEB8YBCIkIiIKEwoEEgIICRILCB8yBwoFDQAASEMSCwgfMgcKBQ0AAIJDEhMIFRAfGAQiCwgfMgcKBQ0AAFBAEkgIFhAfGAQiQAgfWjwIBBIPCAYyCwoJCgdhIGIgbWF4EiEIH1odCAQSDQgGMgkKBwoFYSBiIC8SBBICCA4SBBICCBUSBBICCBQSNwgXEB8YBCIvCB9aKwgEEg8IBjILCgkKB2EgYiBtYXgSEBIOCAESBgj+3cLgARICCAESBBICCBYSEwgYEB8YBCILCB8yBwoFDQAAcEISygEIGRAfGAQiwQEIH1q8AQgEEg8IBjILCgkKB2EgYiBtYXgSoAEIH1qbAQgEEg0IBjIJCgcKBWEgYiAtEoEBCB9afQgEEg0IBjIJCgcKBWEgYiAtEhASDggBEgIIBRICCAQSAggCElgIH1pUCAQSDQgGMgkKBwoFYSBiICoSLwgfWisIBBINCAYyCQoHCgVhIGIgLxILCB8yBwoFDQAAEEESCwgfMgcKBQ0AAIBBEhASDggBEgIIBRICCAQSAggBEgQSAggYEgQSAggUEiYIGhARGAQiHkocCAQSEggfEg4IARIGCP7dwuABEgIIARoEEgIIFBJECBsQERgEIjxaOggCEhASDggBEgYI/93C4AESAggWEiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCA8SRAgcEBEYBCI8WjoIAhIQEg4IARIGCP/dwuABEgIIGBIkUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggQEhwIHRAfGAQiFBISCAESAggEEgIIBBICCAESAggBEhMIHhAfGAQiCwgfMgcKBQ0AAChCEhMIHxAfGAQiCwgfMgcKBQ0AAIhCEhAIIBAlGAQiCAglMgQKAggVEhMIIRAfGAQiCwgfMgcKBQ2BleM/Eh8IIhARGAQiFxIVCAESAggDEgMI/gcSAggfEgQIk4seEhMIIxAfGAQiCwgfMgcKBQ1mZqY/EjwIJBAfGAQiNAgfWjAIBBINCAYyCQoHCgVhIGIgKhIQEg4IARIGCP7dwuABEgIIAxILCB8yBwoFDQAAYD8SPAglEB8YBCI0CB9aMAgEEg0IBjIJCgcKBWEgYiAqEhASDggBEgYI/t3C4AESAggDEgsIHzIHCgUNAAAAPxITCCYQHxgEIgsIHzIHCgUNAADSQxI1CCcQHxgEIi0IH1opCAQSDQgGMgkKBwoFYSBiIC0SEBIOCAESAggFEgIIBBICCAISBBICCBgSNwgoEB8YBCIvCB9aKwgEEg8IBjILCgkKB2EgYiBtaW4SEBIOCAESBgj+3cLgARICCAESBBICCCcSTwgpEB8YBCJHCB9aQwgEEg8IBjILCgkKB2EgYiBtYXgSIQgfWh0IBBINCAYyCQoHCgVhIGIgLRIEEgIIKBIEEgIIJhILCB8yBwoFDQAAAAASKQgqEB8YBCIhCB9aHQgEEg0IBjIJCgcKBWEgYiAqEgQSAggpEgQSAgghEisIKxAfGAQiIwgfWh8IBBIPCAYyCwoJCgdhIGIgbWluEgQSAggkEgQSAggqEn0ILBAfGAQidSJzCmQKP1o9CAISJVojCAISBBICCCISGUoXCAYSBggfEgIIJBoLCB8yBwoFDQAAAAASEkoQCAQSBggfEgIIKxoEEgIIJBIhCB9aHQgEEg0IBjIJCgcKBWEgYiAvEgQSAggrEgQSAggkEgsIHzIHCgUNAACAPxKcAQgtEBEYBCKTASKQAQpHCgQSAggiEj9aPQgCEiVKIwgGEhIIHxIOCAESBgj+3cLgARICCAMaCwgfMgcKBQ0AAAAAEhJKEAgHEgYIHxICCCsaBBICCCUSRUpDCAQSLQgfWikIBBINCAYyCQoHCgVhIGIgKhIQEg4IARIGCP7dwuABEgIIAxIEEgIIIxoQEg4IARIGCP7dwuABEgIIARJSCC4QERgEIkoiSApACiwSKggBEgIIBhICCAESDhoMCBgyCAoGCN2ki6kBEgIIARIKGggIGDIECgIICBIQEg4IARIGCP7dwuABEgIICBIEEgIILRIkCC8QERgEIhxaGggCEhBaDggCEgQSAggtEgQSAgguEgQSAggKEiQIMBgEIh4aHAoMCAESCAgqMgQKAggCCgwIAhIICCsyBAoCCAISJAgxGAQiHhocCgwIARIICCoyBAoCCAMKDAgCEggIKzIECgIIAxJFCDIQCxgEIj0aOwo5CICrn1ESMhowCggIARIEEgIIBAokCAISIFIeCAQSGhoYCggIARIEEgIIBAoMCAISCAgRMgQKAggAEkUIMxALGAQiPRo7CjkIgKufURIyGjAKCAgBEgQSAggFCiQIAhIgUh4IBBIaGhgKCAgBEgQSAggFCgwIAhIICBEyBAoCCAASdAg0EAsYBCJsGmoKaAjgqp9REmEaXwpdCAESWVpXCAESFBISCAMSAggGEgYI/8Ls2wESAggEEj0aOwo5CICrn1ESMhowCggIARIEEgIIBQokCAISIFIeCAQSGhoYCggIARIEEgIIBQoMCAISCAgRMgQKAggBEjsINRALGAQiMxoxCi8I4KqfURIoGiYKJAgBEiBaHggBEhQSEggDEgIIDBIGCP/C7NsBEgIIBBIEEgIIMxJsCDYQERgEImRaYggDEiZKJAgBEhYIMRISCAMSAggGEgYI/8Ls2wESAggOGggIMTIECgIIAxI2UjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggGEgYI/8Ls2wESAggEEmwINxARGAQiZFpiCAMSJkokCAESFggxEhIIAxICCAwSBgj/wuzbARICCA4aCAgxMgQKAggDEjZSNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAwSBgj/wuzbARICCAQSBAg4GAMSBgg5EDIYAxIGCDoQMBgDEgYIOxAyGAMSagg8GAQiZCJiClYKClIICAESBBICCDYSSEJGCDgSCBIGCAMSAggGGjYaNAoyCP/C7NsBEioIMEImCDoSEBIOCAMSAggGEgYI/8Ls2wEaDhoMCgoIBBIGCAsSAgg0IDsgORIIEgYIAxICCAYSBAg9GAMSBgg+EDIYAxIGCD8QMBgDEgYIQBAyGAMSaghBGAQiZCJiClYKClIICAESBBICCDcSSEJGCD0SCBIGCAMSAggMGjYaNAoyCP/C7NsBEioIMEImCD8SEBIOCAMSAggMEgYI/8Ls2wEaDhoMCgoIBBIGCAsSAgg1IEAgPhIIEgYIAxICCAwSkAEIQhgEIokBIoYBCmQKBBICCAwSXCJaClIKSlpICAISLVIrCAESJ0olCAESCAgYMgQKAggAGhdSFQgCEhESDwgBEgIIARIDCJUSEgIIEhIVEhMIARICCAESAwiVEhICCBISAggCEgQSAghBEgQSAgg8Eh4iHAoQCgQSAgguEggSBggDEgIIDBIIEgYIAxICCAYScghDEAsYBCJqImgKZgoVEhMIARICCAESAwiVEhICCA4SAggCEk0aSwpJCOCqn1ESQhpACj4IARI6WjgIARIcIhoKGAoQWg4IAxIEEgIICxIEEgIIDRIEEgIIBhIQIg4KDAoEEgIIDBIEEgIIMxIEEgIIMhIfCEQQERgEIhcSFQgBEgIIAxIDCP4HEgIIHxIECOnTHRIfCEUQHxgEIhciFQoTCgQSAghEEgsIHzIHCgUNAACAPxIYCEYQHxgEIhAiDgoMCgQSAghEEgQSAggeEh4IRxAfGAQiFiIUCgwKBBICCEQSBBICCB8SBBICCB4SBAhIGAMSBghJEBgYAxIGCEoQGBgDGIz3tbWrvsOEkgEg3bXTitvZo774ASonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5Kj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OCoqdmlkZW9fYWN0aW9uX2J1dHRvbi5lbWwtZmV8YTk2ZWNjYjY3ODZlYTMzKh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZioQMzkwOTFlNTExOGZlZDNjYSoQODlkZmM4ZWNlNzI0ODY1OCoQZGNlNWIzYWFmYjY0NGQxNjAB";
-
-  const textEncoder = new TextEncoder();
-  const utf8 = new TextDecoder("utf-8", {
-    fatal: true
-  });
-  const schema = {
-    Browse: [
-      [9, "content", "BrowseContent"],
-      [10, "onResponseReceivedAction", "BrowseContent"],
-    ],
-    BrowseContent: [
-      [58173949, "singleColumnResultsRenderer", "SingleColumnResultsRenderer"],
-      [153515154, "elementRenderer", "ElementRenderer"],
-      [49399797, "sectionListRenderer", "SectionListRenderer"],
-    ],
-    SingleColumnResultsRenderer: [
-      [1, "tabs", "BrowseTabSupportedRenderer", true]
-    ],
-    BrowseTabSupportedRenderer: [
-      [58174010, "tabRenderer", "TabRenderer"]
-    ],
-    TabRenderer: [
-      [1, "endpoint", "TabEndpoint"],
-      [4, "content", "BrowseContent"],
-    ],
-    TabEndpoint: [
-      [48687626, "browse", "TabBrowseEndpoint"]
-    ],
-    TabBrowseEndpoint: [
-      [3, "params", "string"]
-    ],
-    ElementRenderer: [
-      [172660663, "videoRendererContent", "VideoRendererContent"]
-    ],
-    VideoRendererContent: [
-      [1, "richItemContents", "VideoInfo", true],
-      [2, "renderInfo", "RenderInfo"],
-    ],
-    VideoInfo: [
-      [168777401, "videoContext", "VideoContext"]
-    ],
-    VideoContext: [
-      [3, "layout", "ElementLayout"],
-      [5, "videoContent", "VideoContent"],
-    ],
-    ElementLayout: [
-      [172035250, "layoutRender", "LayoutRender"]
-    ],
-    VideoContent: [
-      [413471385, "element", "ElementModel"],
-      [512694658, "smartSkipButton", "SmartSkipButton"],
-      [232954548, "videoLockup", "VideoLockup"],
-      [454362329, "sponsoredVideo", "bytes"],
-      [491441836, "sponsoredDisplay", "bytes"],
-    ],
-    ElementModel: [
-      [1, "data", "ElementData"]
-    ],
-    ElementData: [
-      [1829, "shoppingShelf", "bytes"]
-    ],
-    SmartSkipButton: [
-      [1, "actions", "SmartSkipActions"],
-      [13, "controller", "SmartSkipController"],
-      [17, "displayLimit", "uint"],
-    ],
-    SmartSkipActions: [
-      [3, "items", "SmartSkipAction", true]
-    ],
-    SmartSkipAction: [
-      [9, "displayLimit", "uint"]
-    ],
-    SmartSkipController: [
-      [7, "promotionMode", "bool"]
-    ],
-    VideoLockup: [
-      [33, "attachments", "Attachment", true],
-      [34, "attachmentStateKey", "bytes"],
-    ],
-    Attachment: [
-      [9, "products", "bytes", true]
-    ],
-    RenderInfo: [
-      [183314536, "layoutRender", "LayoutRender"]
-    ],
-    LayoutRender: [
-      [1, "eml", "string"]
-    ],
-    SectionListRenderer: [
-      [1, "sectionListSupportedRenderers", "SectionListSupportedRenderer", true],
-      [32, "promotedContents", "bytes", true],
-    ],
-    SectionListSupportedRenderer: [
-      [50195462, "itemSectionRenderer", "ItemSectionRenderer"],
-      [51845067, "shelfRenderer", "ShelfRenderer"],
-    ],
-    ItemSectionRenderer: [
-      [1, "richItemContents", "RichItemContent", true]
-    ],
-    RichItemContent: [
-      [153515154, "videoWithContextRenderer", "ElementRenderer"]
-    ],
-    ShelfRenderer: [
-      [5, "richSectionContent", "RichSectionContent"]
-    ],
-    RichSectionContent: [
-      [51431404, "reelShelfRenderer", "ReelShelfRenderer"]
-    ],
-    ReelShelfRenderer: [
-      [1, "richItemContents", "RichItemContent", true]
-    ],
-    Next: [
-      [7, "content", "NextContent"],
-      [8, "onResponseReceivedAction", "BrowseContent"],
-      [14, "playerOverlays", "PlayerOverlays"],
-      [25, "engagementPanels", "EngagementPanel", true],
-      [777, "frameworkUpdates", "bytes"],
-    ],
-    EngagementPanel: [
-      [138681066, "renderer", "EngagementPanelRenderer"]
-    ],
-    EngagementPanelRenderer: [
-      [3, "content", "BrowseContent"]
-    ],
-    NextContent: [
-      [51779735, "nextResult", "NextResult"]
-    ],
-    NextResult: [
-      [1, "content", "BrowseContent"]
-    ],
-    PlayerOverlays: [
-      [78882851, "renderer", "PlayerOverlayRenderer"]
-    ],
-    PlayerOverlayRenderer: [
-      [2, "overflowMenu", "bytes"],
-      [3, "related", "RelatedOverlay"],
-      [42, "overlayCollections", "OverlayCollection", true],
-    ],
-    OverlayCollection: [
-      [401855120, "renderer", "OverlayCollectionRenderer"]
-    ],
-    OverlayCollectionRenderer: [
-      [2, "overlays", "OverlayItem", true]
-    ],
-    OverlayItem: [
-      [401855122, "content", "OverlayContent"]
-    ],
-    OverlayContent: [
-      [1, "item", "RichItemContent"]
-    ],
-    RelatedOverlay: [
-      [29209665, "contents", "RelatedOverlayContents"]
-    ],
-    RelatedOverlayContents: [
-      [2, "contents", "RichItemContent", true]
-    ],
-    Player: [
-      [15, "playerConfig", "PlayerConfig"],
-      [60, "overlayCollections", "OverlayCollection", true],
-      [61, "paidPromotion", "bytes"],
-      [7, "adPlacements", "bytes", true],
-      [2, "playabilityStatus", "PlayabilityStatus"],
-      [9, "playbackTracking", "PlaybackTracking"],
-      [68, "adSlots", "bytes", true],
-    ],
-    PlayerConfig: [
-      [1, "granularVariableSpeedConfig", "PlaybackSpeedConfig"]
-    ],
-    PlaybackSpeedConfig: [
-      [1, "minimumPlaybackRate", "uint"],
-      [2, "maximumPlaybackRate", "uint"],
-    ],
-    PlayabilityStatus: [
-      [21, "pictureInPictureRender", "PictureInPictureSupportedRenderer"],
-      [11, "backgroundPlayerRender", "BackgroundSupportedRenderer"],
-    ],
-    PictureInPictureSupportedRenderer: [
-      [151635310, "pictureInPictureAbility", "PictureInPictureAbility"]
-    ],
-    PictureInPictureAbility: [
-      [1, "active", "bool"],
-      [4, "f4", "uint"],
-      [6, "f6", "uint"],
-      [8, "f8", "uint"],
-    ],
-    BackgroundSupportedRenderer: [
-      [64657230, "backgroundAbility", "BackgroundAbility"]
-    ],
-    BackgroundAbility: [
-      [1, "active", "bool"]
-    ],
-    PlaybackTracking: [
-      [18, "pageadViewthroughconversion", "bytes"]
-    ],
-    Search: [
-      [4, "content", "BrowseContent"],
-      [7, "onResponseReceivedCommand", "OnResponseReceivedCommand"],
-    ],
-    OnResponseReceivedCommand: [
-      [50195462, "itemSectionRenderer", "ItemSectionRenderer"],
-      [49399797, "appendContinuationItemsAction", "SectionListRenderer"],
-    ],
-    Shorts: [
-      [2, "entries", "Entry", true]
-    ],
-    Entry: [
-      [1, "command", "Command"]
-    ],
-    Command: [
-      [139608561, "reelWatchEndpoint", "ReelWatchEndpoint"]
-    ],
-    ReelWatchEndpoint: [
-      [16, "adClientParams", "AdClientParams"]
-    ],
-    AdClientParams: [
-      [1, "isAd", "bool"]
-    ],
-    Guide: [
-      [4, "labelItems", "GuideItem", true],
-      [6, "iconItems", "GuideItem", true],
-    ],
-    GuideItem: [
-      [117866661, "guideSectionRenderer", "GuideSectionRenderer"]
-    ],
-    GuideSectionRenderer: [
-      [1, "rendererItems", "RendererItem", true]
-    ],
-    RendererItem: [
-      [318370163, "iconRender", "guideEntryRenderer"],
-      [117501096, "labelRender", "guideEntryRenderer"],
-    ],
-    guideEntryRenderer: [
-      [1, "browseId", "string"]
-    ],
-    Setting: [
-      [6, "settingItems", "SettingItem", true],
-      [7, "collectionItems", "SettingItem", true],
-    ],
-    SettingItem: [
-      [88478200, "backgroundPlayBackSettingRenderer", "BackgroundPlayBackSettingRenderer"],
-      [66930374, "settingCategoryCollectionRenderer", "SettingCategoryCollectionRenderer"],
-    ],
-    BackgroundPlayBackSettingRenderer: [
-      [2, "backgroundPlayback", "bool"],
-      [14, "icon", "Icon"],
-    ],
-    Icon: [
-      [1, "iconType", "uint"]
-    ],
-    SettingCategoryCollectionRenderer: [
-      [3, "subSettings", "SubSetting", true],
-      [4, "categoryId", "uint"],
-    ],
-    SubSetting: [
-      [61331416, "settingBooleanRenderer", "SettingBooleanRenderer"]
-    ],
-    SettingBooleanRenderer: [
-      [5, "enableServiceEndpoint", "ServiceEndpoint"],
-      [6, "disableServiceEndpoint", "ServiceEndpoint"],
-      [15, "itemId", "uint"],
-    ],
-    ServiceEndpoint: [
-      [81212182, "setClientSettingEndpoint", "SetClientSettingEndpoint"]
-    ],
-    SetClientSettingEndpoint: [
-      [1, "settingData", "SettingData"]
-    ],
-    SettingData: [
-      [1, "clientSettingEnum", "ClientSettingEnum"],
-      [3, "boolValue", "bool"],
-    ],
-    ClientSettingEnum: [
-      [1, "item", "uint"]
-    ],
-    Watch: [
-      [1, "contents", "WatchContent", true]
-    ],
-    ResolveUrl: [
-      [2, "endpoint", "NavigationEndpoint"]
-    ],
-    NavigationEndpoint: [
-      [48687757, "watch", "NavigationWatch"]
-    ],
-    NavigationWatch: [
-      [68146959, "embedded", "EmbeddedPlayer"]
-    ],
-    EmbeddedPlayer: [
-      [68202535, "response", "EmbeddedPlayerBody"]
-    ],
-    EmbeddedPlayerBody: [
-      [1, "player", "Player"]
-    ],
-    WatchContent: [
-      [2, "player", "Player"],
-      [3, "next", "Next"],
-    ],
-  };
-  const contentTypes = new Set([
-    "Browse",
-    "BrowseContent",
-    "BrowseTabSupportedRenderer",
-    "ElementRenderer",
-    "EmbeddedPlayer",
-    "EmbeddedPlayerBody",
-    "EngagementPanel",
-    "EngagementPanelRenderer",
-    "ItemSectionRenderer",
-    "NavigationEndpoint",
-    "NavigationWatch",
-    "Next",
-    "NextContent",
-    "NextResult",
-    "OnResponseReceivedCommand",
-    "OverlayCollection",
-    "OverlayCollectionRenderer",
-    "OverlayContent",
-    "OverlayItem",
-    "Player",
-    "PlayerOverlayRenderer",
-    "PlayerOverlays",
-    "ReelShelfRenderer",
-    "RelatedOverlay",
-    "RelatedOverlayContents",
-    "ResolveUrl",
-    "RichItemContent",
-    "RichSectionContent",
-    "Search",
-    "SectionListRenderer",
-    "SectionListSupportedRenderer",
-    "ShelfRenderer",
-    "SingleColumnResultsRenderer",
-    "TabRenderer",
-    "VideoContent",
-    "VideoContext",
-    "VideoInfo",
-    "VideoLockup",
-    "VideoRendererContent",
-    "Watch",
-    "WatchContent",
-  ]);
-
   const CONFIG_KEY = "YouTubeConfig";
   const QUALITY_KEY = "YouTubeQuality";
 
   function readConfig(key = CONFIG_KEY, limit = Infinity) {
-    // Propagate read errors; do not treat them as empty config.
+    // I/O errors must propagate: a failed read is not an empty configuration.
     const stored = $persistentStore.read(key);
     if (typeof stored === "string" && stored.length > limit) return {};
     try {
@@ -359,8 +15,8 @@
     }
   }
 
-  function writeConfig(config) {
-    return $persistentStore.write(JSON.stringify(config), CONFIG_KEY);
+  function writeConfig(config, key = CONFIG_KEY) {
+    return $persistentStore.write(JSON.stringify(config), key);
   }
 
   function concatBytes(chunks) {
@@ -486,15 +142,54 @@
     return result;
   }
 
-  function numberValue(bytes) {
-    const value = readInteger(bytes);
-    if (!Number.isSafeInteger(value)) throw new Error("Unsafe decoded integer");
-    return value;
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
+    const current = config[platform];
+    const snapshot = expected;
+    if (JSON.stringify(current) === JSON.stringify(snapshot)) {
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
   }
 
   function decodeBase64(value) {
     const normalized = value.replace(/[-_\s=]/g, (character) => (character === "-" ? "+" : character === "_" ? "/" : ""));
-    // Validate the final character even when its six bits are ignored.
+    // Preserve the existing decoder's ignored final six bits; validate that character too.
     const partial = normalized.length % 4 === 1;
     const bytes = Uint8Array.fromBase64(partial ? normalized + "A" : normalized);
     return partial ? bytes.subarray(0, -1) : bytes;
@@ -524,1394 +219,212 @@
     );
   }
 
-  function sameQuality(a, b) {
-    return (
-      a !== undefined &&
-      a.height === b.height &&
-      a.itags.length === b.itags.length &&
-      b.itags.every((itag) => a.itags.includes(itag)) &&
-      (a.premiumItags?.length ?? 0) === (b.premiumItags?.length ?? 0) &&
-      (b.premiumItags ?? []).every((itag) => a.premiumItags?.includes(itag))
-    );
-  }
-
-  function cacheQuality(players) {
-    if (!players.length) return;
-    const streams = players
-      .map((player) => unknownFields(player).find((field) => field.no === 4 && field.wire === 2)?.data)
-      .filter(Boolean);
-    if (!streams.length) return;
-    let stored;
-    try {
-      stored = readConfig(QUALITY_KEY, QUALITY_LIMIT);
-    } catch (error) {
-      console.log("YouTube quality read: " + error);
-      return;
-    }
-    const cache = Object.create(null);
-    let changed = false;
-    const keys = Object.keys(stored);
-    if (keys.length > 16) changed = true;
-    for (const id of keys.slice(-16)) {
-      const record = stored[id];
-      if (id.length > 256 || !validQuality(record)) {
-        changed = true;
-        continue;
-      }
-      cache[id] = {
-        height: record.height,
-        itags: record.itags
-      };
-      if (record.premiumItags?.length) cache[id].premiumItags = record.premiumItags;
-      if (Object.keys(record).length !== Object.keys(cache[id]).length) changed = true;
-    }
-    for (const stream of streams) {
-      try {
-        const fields = wireFields(stream);
-        const url = fields.find((field) => field.no === 15 && field.wire === 2);
-        const match = url && /[?&]id=([^&]+)/.exec(utf8.decode(url.data));
-        if (!match) continue;
-        const id = decodeURIComponent(match[1]),
-          quality = {
-            height: 0,
-            itags: []
-          };
-        if (id.length > 256) continue;
-        const itags = new Set();
-        let overflow = false;
-        for (const field of fields) {
-          if (field.no !== 3 || field.wire !== 2) continue;
-          const format = wireFields(field.data);
-          const mime = format.find((field) => field.no === 5 && field.wire === 2);
-          if (!mime || !utf8.decode(mime.data).startsWith("video/")) continue;
-          const value = (no) => {
-            const field = format.find((field) => field.no === no && field.wire === 0);
-            return field ? numberValue(field.data) : 0;
-          };
-          const height = Math.min(value(7), value(8)),
-            itag = value(1);
-          if (!itag || !height || height > 0x7fffffff || height < quality.height) continue;
-          if (height > quality.height) {
-            quality.height = height;
-            quality.itags = [];
-            delete quality.premiumItags;
-            itags.clear();
-            overflow = false;
-          }
-          if (overflow || itags.has(itag)) continue;
-          if (itags.size === 256) {
-            overflow = true;
-            continue;
-          }
-          itags.add(itag);
-          quality.itags.push(itag);
-          const label = format.find((field) => field.no === 26 && field.wire === 2);
-          if (label && /\bPremium\b/i.test(utf8.decode(label.data)))(quality.premiumItags ??= []).push(itag);
-        }
-        if (overflow || !validQuality(quality) || sameQuality(cache[id], quality)) continue;
-        delete cache[id];
-        cache[id] = quality;
-        changed = true;
-      } catch (error) {
-        console.log("YouTube quality metadata: " + error);
-      }
-    }
-    if (changed) {
-      const keys = Object.keys(cache);
-      for (const key of keys.slice(0, Math.max(0, keys.length - 16))) delete cache[key];
-      try {
-        let serialized = JSON.stringify(cache);
-        while (textEncoder.encode(serialized).length > QUALITY_LIMIT) {
-          delete cache[Object.keys(cache)[0]];
-          serialized = JSON.stringify(cache);
-        }
-        if (!$persistentStore.write(serialized, QUALITY_KEY)) console.log("YouTube quality write failed");
-      } catch (error) {
-        console.log("YouTube quality cache: " + error);
-      }
-    }
-  }
-
-  const AI_PANEL = textEncoder.encode("PAyouchat");
-  const AI_SUMMARY = textEncoder.encode("ai_summary_");
-
-  function aiPathMatches(bytes, path, target = AI_PANEL, prefix = false) {
-    if (!path.length) return prefix ? sameBytes(bytes.subarray(0, target.length), target) : sameBytes(bytes, target);
-    return wireFields(bytes).some(
-      (field) => field.no === path[0] && field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
-    );
-  }
-  const AI_CARD = [8, 2, 169495254, 138681778, 1];
-
-  function dropAiFields(bytes, no, path, target = AI_PANEL, prefix = false) {
-    return rewriteFields(bytes, no, (data) => (aiPathMatches(data, path, target, prefix) ? undefined : data));
-  }
-
-  function removeAiActionBar(bytes) {
-    return rewriteFields(bytes, 1, (button) =>
-      aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
-      undefined :
-      rewriteBinaryPath(button, [10, 37098], (menu) =>
-        dropAiFields(menu, 3, [489973921, 997, 3, 3, 169495254, 138681778, 1]),
+  function setQuality(bytes, quality) {
+    // A fresh manual selection plus sticky resolution prevents ABR downgrades.
+    // Without a matching catalogue, retain the higher-quality preference.
+    const values = new Map(
+        quality ? [
+          [13, 0],
+          [14, 2],
+          [16, quality.height],
+          [21, quality.height],
+          [26, 3],
+          [30, 0],
+        ] : [
+          [16, 4320],
+          [26, 1],
+          [30, 0],
+        ],
       ),
-    );
-  }
-
-  function removeAiQuickActions(bytes) {
-    return rewriteFields(bytes, 10, (button) => {
-      if (aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1])) return;
-      const primary = rewriteBinaryPath(button, [15, 37098], (menu) =>
-        dropAiFields(menu, 3, [461054335, 4, 169495254, 138681778, 1]),
-      );
-      return rewriteBinaryPath(primary, [6], (menu) => dropAiFields(menu, 3, [4, 16, 461054335, 4, 169495254, 138681778, 1]));
-    });
-  }
-
-  function carouselParts(bytes) {
-    const fields = wireFields(bytes);
-    const part = (no) => fields.filter((field) => field.no === no && field.wire === 2);
-    return {
-      fields,
-      headers: part(1),
-      cards: part(2)
-    };
-  }
-
-  function removeAiCarousel(bytes) {
-    return rewriteBinaryPath(bytes, [1], (carousel) => {
-      const {
-        fields,
-        headers,
-        cards
-      } = carouselParts(carousel);
-      // Keep header/card indices aligned (Comments vs Ask).
-      if (headers.length !== cards.length) return carousel;
-      const removed = new Set();
-      cards.forEach((card, index) => {
-        if (aiPathMatches(card.data, AI_CARD)) {
-          removed.add(card);
-          removed.add(headers[index]);
-        }
-      });
-      return removed.size ? concatBytes(fields.filter((field) => !removed.has(field)).map((field) => field.raw)) : carousel;
-    });
-  }
-
-  function isAiOnlyCarousel(object) {
-    try {
-      return unknownFields(object).some((field) => {
-        if (field.no !== 408379376 || field.wire !== 2) return false;
-        const bodies = wireFields(field.data).filter((field) => field.no === 1 && field.wire === 2);
-        if (bodies.length !== 1) return false;
-        const {
-          headers,
-          cards
-        } = carouselParts(bodies[0].data);
-        return cards.length > 0 && cards.length === headers.length && cards.every((card) => aiPathMatches(card.data, AI_CARD));
-      });
-    } catch {
-      return false;
-    }
-  }
-
-  function removeAiElement(bytes) {
-    return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
-      let result = rewriteFields(content, 386137609, removeAiQuickActions);
-      result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteFields(data, 2185, removeAiActionBar));
-      result = rewriteBinaryPath(result, [389155117, 17], removeAiActionBar);
-      return rewriteFields(result, 408379376, removeAiCarousel);
-    });
-  }
-
-  function removeAiSummary(bytes) {
-    const result = dropAiFields(bytes, 45, [], AI_SUMMARY, true);
-    // Remove summary updates; keep inline playback commands.
-    return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
-      dropAiFields(playback, 31, [1, 204158123, 194114827, 1], AI_SUMMARY, true),
-    );
-  }
-
-  function removeAi(object) {
+      seen = new Set(),
+      chunks = [];
     let changed = false;
-    try {
-      const next = object;
-      if (next.engagementPanels?.length) {
-        const keep = next.engagementPanels.filter((panel) => {
-          const renderer = panel.renderer;
-          return (
-            !renderer ||
-            !unknownFields(renderer).some((field) => field.no === 1 && field.wire === 2 && sameBytes(field.data, AI_PANEL))
-          );
-        });
-        changed = setField(next, "engagementPanels", keep) || changed;
-        for (const panel of keep) {
-          if (!panel.renderer) continue;
-          changed =
-            rewriteUnknownField(panel.renderer, 10, (footer) =>
-              aiPathMatches(
-                footer,
-                [
-                  260791572, 1, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 2553, 997, 3, 3, 170382688, 1, 169495254,
-                  138681778, 1,
-                ],
-              ) ?
-              undefined :
-              footer,
-            ) || changed;
-        }
-      }
-      if (next.playerOverlays?.renderer)
-        changed = rewriteUnknownField(next.playerOverlays.renderer, 37, removeAiElement) || changed;
-      changed =
-        rewriteUnknownField(object, 216561405, (metadata) => rewriteBinaryPath(metadata, [1], removeAiElement)) || changed;
-      changed = rewriteUnknownField(object, 386137609, removeAiQuickActions) || changed;
-      changed = rewriteUnknownField(object, 408379376, removeAiCarousel) || changed;
-      const content = object;
-      if (content.element?.data) changed = rewriteUnknownField(content.element.data, 2185, removeAiActionBar) || changed;
-      if (content.videoLockup) changed = rewriteUnknownField(content.videoLockup, 18, removeAiSummary) || changed;
-      if (object.videoContent?.videoLockup)
-        changed =
-        rewriteUnknownField(object, 6, (bindings) =>
-          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)),
-        ) || changed;
-    } catch (error) {
-      console.log("YouTube AI controls: " + error);
-    }
-    return changed;
-  }
-
-  function bytesField(bytes, number, unique = false) {
-    let first;
     for (const field of wireFields(bytes)) {
-      if (field.no !== number || field.wire !== 2) continue;
-      if (!unique) return field.data;
-      if (first) return;
-      first = field.data;
-    }
-    return first;
-  }
-  // Follow unique length-delimited fields; undefined if any hop is absent or repeated.
-  function binaryAt(bytes, path) {
-    let current = bytes;
-    for (const no of path) {
-      current = bytesField(current, no, true);
-      if (!current) return;
-    }
-    return current;
-  }
-
-  // Action schema: YouTube iOS 21.41.5 captures.
-  function nativeField(no, value) {
-    return encodeField([no, "", typeof value === "number" ? "uint" : typeof value === "string" ? "string" : "bytes"], value);
-  }
-
-  function nativePath(path, value) {
-    for (let i = path.length - 1; i >= 0; i--) value = nativeField(path[i], value);
-    return value;
-  }
-  const ON_THE_GO_ID = "on-the-go";
-  const ON_THE_GO_MENU_ID = "/youtube/app/player_overflow_menu/menu_item_on_the_go";
-  const MENU_MODEL_PATH = [153515154, 172660663, 1, 168777401, 5, 407694004];
-  const MENU_CONTEXT_PATH = [153515154, 172660663, 1, 168777401];
-
-  function panelIdentifier(panel) {
-    if (!panel.renderer) return;
-    const fields = unknownFields(panel.renderer);
-    const structured = fields.find((f) => f.no === 18 && f.wire === 2);
-    const id = (structured && binaryAt(structured.data, [3])) ?? fields.find((f) => f.no === 1 && f.wire === 2)?.data;
-    return id && utf8.decode(id);
-  }
-
-  function onTheGoAction() {
-    // Log, dismiss, set trigger, open panel. Template observes trigger.
-    const state = "/youtube/app/on_the_go_menu_trigger_state";
-    return nativeField(
-      170382688,
-      concatBytes([
-        nativePath([1, 241780379, 1], 1),
-        nativePath([1, 169495254, 423731020], new Uint8Array()),
-        nativePath(
-          [1, 169495254, 204158123, 170382688],
-          concatBytes([
-            nativePath(
-              [1, 170382720],
-              concatBytes([nativeField(1, state), nativeField(2, concatBytes([nativeField(1, state), nativeField(2, 1)]))]),
-            ),
-            nativePath([1, 169495254, 138681778, 10], concatBytes([nativeField(1, 1), nativeField(3, ON_THE_GO_ID)])),
-          ]),
-        ),
-      ]),
-    );
-  }
-
-  function onTheGoButton(icon, label, command, id) {
-    return nativeField(
-      461054335,
-      concatBytes([
-        nativeField(2, icon),
-        nativeField(4, command),
-        nativeField(5, label),
-        ...(id ? [nativeField(17, "id.player_controls." + id + ".button")] : [nativeField(28, 1), nativeField(29, 1)]),
-      ]),
-    );
-  }
-
-  function makeOnTheGoPanel(message, sourceItem, template, speedCommand) {
-    const nextResult = message.content?.nextResult;
-    if (!nextResult) return;
-    const raw = unknownFields(nextResult).find((f) => f.no === 4 && f.wire === 2);
-    const metadata = raw && binaryAt(raw.data, [61479009]);
-    const endpoint = unknownFields(message).find((f) => f.no === 9 && f.wire === 2);
-    const video = endpoint && binaryAt(endpoint.data, [48687757, 1]);
-    const metadataVideo = metadata && binaryAt(metadata, [17]);
-    const title = metadata && binaryAt(metadata, [1, 1, 1]);
-    const author = metadata && binaryAt(metadata, [10, 1, 1]);
-    const thumbnails = metadata && bytesField(metadata, 2, true);
-    if (
-      !video ||
-      !metadataVideo ||
-      !sameBytes(video, metadataVideo) ||
-      !/^[\w-]{11}$/.test(utf8.decode(video)) ||
-      !title ||
-      !thumbnails
-    )
-      return;
-    const context = binaryAt(sourceItem, MENU_CONTEXT_PATH);
-    const theme = context && binaryAt(context, [6, 386334485, 1, 1, 1]);
-    const capabilities = context && binaryAt(context, [6, 386334486, 1, 1]);
-    if (!theme || !capabilities) return;
-    const transport = [
-      [1, 6, 176991, "youtube_fill_experimental/skip_previous_24pt", "Previous video", "previous"],
-      [2, 4, 176993, "youtube_outline_experimental/skip10_back_24pt", "Rewind", "seek.backward"],
-      [3, 3, 176994, "youtube_outline_experimental/skip10_forward_24pt", "Fast forward", "seek.forward"],
-      [4, 5, 176988, "youtube_fill_experimental/skip_next_24pt", "Next video", "next"],
-    ];
-    const panelTarget = concatBytes([nativeField(1, 1), nativeField(3, ON_THE_GO_ID)]);
-    const thumbnailModel = concatBytes(
-      wireFields(thumbnails).map((field) => {
-        if (field.no !== 1 || field.wire !== 2) return field.raw;
-        return nativeField(
-          1,
-          concatBytes(
-            wireFields(field.data).map((part) =>
-              part.wire === 0 && (part.no === 2 || part.no === 3) ? nativeField(part.no + 2, numberValue(part.data)) : part.raw,
-            ),
-          ),
-        );
-      }),
-    );
-    const models = [
-      nativePath([1, 1], title),
-      ...(author ? [nativeField(2, author)] : []),
-      nativePath(
-        [3, 2329],
-        concatBytes([
-          ...transport.map(([no, action, ve, icon, label, id]) =>
-            nativeField(
-              no,
-              onTheGoButton(
-                icon,
-                label,
-                nativePath([169495254, 327511066], concatBytes([nativeField(1, action), nativeField(2, ve)])),
-                id,
-              ),
-            ),
-          ),
-          nativeField(5, "Play"),
-          nativeField(6, "Pause"),
-          nativeField(7, "Replay"),
-        ]),
-      ),
-      nativeField(5, thumbnailModel),
-      nativeField(
-        6,
-        onTheGoButton(
-          "youtube_outline_experimental/headset_24pt",
-          "Switch to audio mode",
-          nativePath([169495254, 300135747, 2], panelTarget),
-        ),
-      ),
-      nativeField(
-        12,
-        onTheGoButton(
-          "youtube_outline_experimental/video_24pt",
-          "Switch to video mode",
-          nativePath([169495254, 300413109, 2], panelTarget),
-        ),
-      ),
-    ];
-    if (speedCommand)
-      models.push(
-        nativeField(9, onTheGoButton("youtube_outline_experimental/speedometer_24pt", "Playback speed", speedCommand)),
-      );
-    const chapters = message.engagementPanels
-      .map(panelIdentifier)
-      .find(
-        (id) =>
-        id === "engagement-panel-macro-markers-auto-chapters" || id === "engagement-panel-macro-markers-description-chapters",
-      );
-    if (chapters)
-      models.push(
-        nativeField(
-          8,
-          onTheGoButton(
-            "youtube_outline_experimental/view_list_24pt",
-            "Chapters",
-            nativePath(
-              [169495254, 138681778],
-              concatBytes([
-                nativeField(3, ON_THE_GO_ID),
-                nativeField(10, concatBytes([nativeField(1, 1), nativeField(3, chapters)])),
-              ]),
-            ),
-          ),
-        ),
-      );
-    const subscriptions = [
-      nativeField(
-        1,
-        concatBytes([nativeField(1, "/youtube/app/engagement_panel"), nativeField(2, 470855422), nativeField(3, 470855422)]),
-      ),
-      nativeField(
-        1,
-        concatBytes([nativeField(1, "/youtube/app/player_overlay"), nativeField(2, 470855423), nativeField(3, 470855423)]),
-      ),
-      ...[
-        ["menu_trigger", 14],
-        ["audio_only", 18],
-      ].map(([name, no]) =>
-        nativeField(
-          1,
-          concatBytes([
-            nativeField(1, "/youtube/app/on_the_go_" + name + "_state"),
-            nativeField(3, 1),
-            nativeField(3, 2325),
-            nativeField(3, Number(no)),
-          ]),
-        ),
-      ),
-      nativeField(2, 413471385),
-    ];
-    const bindings = concatBytes([
-      nativeField(188490103, concatBytes(subscriptions)),
-      nativeField(212323971, concatBytes([nativeField(1, 413471385), nativeField(2, 5)])),
-      nativeField(
-        386334485,
-        concatBytes([nativeField(1, concatBytes([nativePath([1, 1], theme), nativeField(2, 4)])), nativeField(2, 413471385)]),
-      ),
-      nativeField(
-        386334486,
-        concatBytes([
-          nativeField(1, concatBytes([nativeField(1, capabilities), nativeField(2, 6)])),
-          nativeField(2, 413471385),
-        ]),
-      ),
-    ]);
-    return codec("EngagementPanel").fromBinary(
-      nativeField(
-        138681066,
-        concatBytes([
-          nativePath([2, 138681548, 1, 1, 1], "On-the-go"),
-          nativePath(
-            [3, 49399797, 1, 50195462, 1, 153515154, 172660663],
-            concatBytes([
-              nativePath(
-                [1, 168777401],
-                concatBytes([
-                  nativePath([3, 172035250, 1], template),
-                  nativePath([5, 413471385, 1, 2325], concatBytes(models)),
-                  nativeField(6, bindings),
-                ]),
-              ),
-              nativePath([2, 183314536, 1], template),
-            ]),
-          ),
-          nativeField(5, 282218),
-          nativeField(6, 1),
-          nativeField(15, 1),
-          nativeField(17, 3),
-          nativeField(18, panelTarget),
-          nativeField(20, 1),
-          nativeField(21, 2),
-          nativeField(21, 1),
-          nativeField(36, 2),
-        ]),
-      ),
-    );
-  }
-
-  function enableOnTheGo(message) {
-    const overlay = message.playerOverlays?.renderer;
-    if (!overlay?.overflowMenu || !Array.isArray(message.engagementPanels)) return false;
-    let panel = message.engagementPanels.find((p) => panelIdentifier(p) === ON_THE_GO_ID);
-    const menu = binaryAt(overlay.overflowMenu, [66439850]);
-    if (!menu) return false;
-    const fields = wireFields(menu);
-    let source, speed;
-    let replacement;
-    let insertion = fields.length;
-    for (const [index, item] of fields.entries()) {
-      if (item.no !== 1 || item.wire !== 2) continue;
-      const model = binaryAt(item.data, MENU_MODEL_PATH);
-      const state = model && bytesField(model, 10, true);
-      if (!model || !state) continue;
-      const id = utf8.decode(state);
-      if (id === ON_THE_GO_MENU_ID) {
-        // Native entries can advertise the feature but open a Premium offer.
-        if (!containsMarker(model, PREMIUM_UPSELL)) return false;
-        replacement = index;
-        source = item.data;
-      }
-      if (id.endsWith("/menu_item_additional_settings")) insertion = index;
-      source ??= item.data;
-      if (id.endsWith("/menu_item_playback_speed")) {
-        const commands = binaryAt(model, [4, 4, 170382688]);
-        if (commands)
-          for (const command of wireFields(commands))
-            if (command.no === 1 && binaryAt(command.data, [169495254, 443434441])) speed = command.data;
-      }
-    }
-    if (!source || (panel && replacement === undefined)) return false;
-    const resources = panel ? undefined : prepareOnTheGoResources(message);
-    if (!panel) {
-      if (!resources) return false;
-      panel = makeOnTheGoPanel(message, source, resources.template, speed);
-      if (!panel) return false;
-    }
-    let entry = rewriteBinaryPath(source, MENU_MODEL_PATH, (model) =>
-      concatBytes([
-        ...wireFields(model)
-        .filter((f) => [1, 2, 13, 17].includes(f.no))
-        .map((f) => f.raw),
-        nativeField(
-          4,
-          concatBytes([
-            nativeField(2, "youtube_outline_experimental/headset_24pt"),
-            nativeField(3, "On-the-go"),
-            nativeField(4, onTheGoAction()),
-          ]),
-        ),
-        nativeField(10, ON_THE_GO_MENU_ID),
-        nativeField(12, 1),
-      ]),
-    );
-    entry = rewriteBinaryPath(entry, [...MENU_CONTEXT_PATH, 6, 188490103, 1, 1], () => textEncoder.encode(ON_THE_GO_MENU_ID));
-    entry = rewriteBinaryPath(entry, [153515154, 3, 396644439, 1], () => textEncoder.encode("menu_item_on_the_go"));
-    const chunks = fields.map((field) => field.raw);
-    chunks.splice(replacement ?? insertion, replacement === undefined ? 0 : 1, nativeField(1, entry));
-    const output = rewriteBinaryPath(overlay.overflowMenu, [66439850], () => concatBytes(chunks));
-    if (resources) {
-      setField(message, "frameworkUpdates", resources.framework);
-      setField(message, "engagementPanels", [...message.engagementPanels, panel]);
-    }
-    return setField(overlay, "overflowMenu", output);
-  }
-
-  // Bundle two missing layouts; resolve shared components from the response.
-  function onTheGoResourceId(update) {
-    const resource = binaryAt(update, [196886555]) ?? binaryAt(update, [426171394]);
-    const id = resource && bytesField(resource, 1, true);
-    return id && utf8.decode(id);
-  }
-
-  function bindTemplateReferences(bytes, replacements, depth = 0) {
-    for (const [before, after] of replacements)
-      if (sameBytes(bytes, before)) return after;
-    if (depth === 96) return bytes;
-    let fields;
-    try {
-      fields = wireFields(bytes);
-    } catch {
-      return bytes; // Literal text and opaque data are not nested messages.
-    }
-    let changed = false;
-    const chunks = fields.map((field) => {
-      if (field.wire !== 2) return field.raw;
-      const data = bindTemplateReferences(field.data, replacements, depth + 1);
-      if (data === field.data) return field.raw;
-      changed = true;
-      return nativeField(field.no, data);
-    });
-    return changed ? concatBytes(chunks) : bytes;
-  }
-
-  function prepareOnTheGoResources(message) {
-    if (unknownFields(message).some((field) => field.no === 777)) return;
-    const framework = message.frameworkUpdates;
-    const updates = framework && binaryAt(framework, [2]);
-    if (!updates) return;
-    const available = new Set(),
-      defined = new Set();
-    for (const field of wireFields(updates)) {
-      if (field.no !== 1 || field.wire !== 2) continue;
-      const id = onTheGoResourceId(field.data);
-      if (id) {
-        available.add(id);
-        defined.add(id);
-      }
-      const report = binaryAt(field.data, [328964737]);
-      if (!report) continue;
-      for (const item of wireFields(report)) {
-        if (item.no !== 1 || item.wire !== 2) continue;
-        const name = binaryAt(item.data, [1]);
-        const status = wireFields(item.data).find((f) => f.no === 2 && f.wire === 0);
-        // 1 = client has it; 2 = attached to response.
-        if (name && status && [1, 2].includes(numberValue(status.data))) available.add(utf8.decode(name));
-      }
-    }
-    const bundled = wireFields(decodeBase64(ON_THE_GO_RESOURCES_BASE64));
-    const bundledIds = new Set(bundled.map((field) => onTheGoResourceId(field.data)));
-    const missing = [];
-    let template = ON_THE_GO_BUNDLE_TEMPLATE;
-    for (const entry of bundled) {
-      let resource = binaryAt(entry.data, [196886555]);
-      let id = onTheGoResourceId(entry.data);
-      const replacements = [];
-      for (const dep of wireFields(resource).filter((f) => f.no === 5 && f.wire === 2)) {
-        const name = utf8.decode(dep.data);
-        if (bundledIds.has(name) || available.has(name)) continue;
-        // Match public component names; fragment IDs are version-specific.
-        const prefix = name.slice(0, name.indexOf("|") + 1);
-        const matches = prefix ? [...available].filter((value) => value.startsWith(prefix)) : [];
-        if (matches.length !== 1) return;
-        replacements.push([dep.data, textEncoder.encode(matches[0])]);
-      }
-      if (replacements.length) {
-        resource = bindTemplateReferences(resource, replacements);
-        if (replacements.some(([before]) => containsMarker(resource, before))) return;
-        const bound = binaryAt(resource, [2]);
-        // Hash each rebound layout for its cache ID.
-        let hash = 2166136261;
-        for (const byte of bound) hash = Math.imul(hash ^ byte, 16777619);
-        id = id.split("|")[0] + "|" + (hash >>> 0).toString(16);
-        resource = concatBytes(
-          wireFields(resource).flatMap((field) => {
-            if (field.no === 4) return [];
-            if (field.no === 1 && field.wire === 2) return [nativeField(1, id)];
-            return [field.raw];
-          }),
-        );
-        if (onTheGoResourceId(entry.data) === template) template = id;
-      }
-      if (!defined.has(id)) missing.push(nativePath([1, 196886555], resource));
-    }
-    return {
-      template,
-      framework: missing.length ? rewriteBinaryPath(framework, [2], () => concatBytes([updates, ...missing])) : framework,
-    };
-  }
-
-  const AD_LAYOUT =
-    /^(?:inline_injection_entrypoint_layout|video_display_button_group_layout|full_width_portrait_image_layout|full_width_square_image_layout|video_display_full_buttoned_layout)\.eml(?:-js)?(?:-fe)?$/;
-  // Match shopping components, not titles or URLs.
-  const SHOPPING_LAYOUT = /^(?:shopping_|products?_in_video_)[a-z0-9_]+\.eml(?:-js)?(?:-fe)?$/;
-  const AD_TRACKING = textEncoder.encode("/pagead/");
-  const GAME_CARD = textEncoder.encode("mini_game_card.eml");
-  const STORE_CARD = textEncoder.encode("shopping_item_card_list.eml");
-  const STORE_TAB = textEncoder.encode("store");
-  const LIVE_BADGE = textEncoder.encode("youtube_outline_experimental/live_24pt");
-  const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
-  const PREMIUM_UPSELL = textEncoder.encode("PApremium_upsell");
-  const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
-
-  function isAdLayout(eml, blockStore) {
-    const layout = eml?.split("|")[0];
-    return !!layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)));
-  }
-
-  function containsMarker(bytes, marker = AD_TRACKING) {
-    if (!marker.length) return true;
-    const end = bytes.length - marker.length;
-    let probes = 0,
-      windowStart = 0;
-    for (let i = bytes.indexOf(marker[0]); i >= 0 && i <= end; i = bytes.indexOf(marker[0], i + 1)) {
-      let matched = true;
-      for (let j = 1; j < marker.length; j++)
-        if (bytes[i + j] !== marker[j]) {
-          matched = false;
-          break;
+      const value = field.wire === 0 ? values.get(field.no) : undefined;
+      if (value !== undefined) {
+        if (readInteger(field.data) === value) chunks.push(field.raw);
+        else {
+          chunks.push(varint(field.no * 8), varint(value));
+          changed = true;
         }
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
+        seen.add(field.no);
+      } else chunks.push(field.raw);
     }
-    return false;
-  }
-
-  function hasVerticalLiveTarget(lockup) {
-    let bytes = unknownFields(lockup).find((field) => field.no === 18 && field.wire === 2)?.data;
-    // Use primary tap target; avatars may link to another live stream.
-    try {
-      for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
-        if (!bytes) return false;
-        bytes = bytesField(bytes, no);
+    for (const [no, value] of values)
+      if (!seen.has(no)) {
+        chunks.push(varint(no * 8), varint(value));
+        changed = true;
       }
-      return !!bytes && sameBytes(bytes, IMMERSIVE_LIVE);
-    } catch {
-      return false;
-    }
+    return changed ? concatBytes(chunks) : bytes;
   }
 
-  function isStoreTab(item) {
-    const params = item.tabRenderer?.endpoint?.browse?.params;
-    if (!params) return false;
-    try {
-      const target = wireFields(decodeBase64(decodeURIComponent(params))).find((field) => field.no === 2 && field.wire === 2);
-      return !!target && sameBytes(target.data, STORE_TAB);
-    } catch {
-      return false;
-    }
+  function preferInitialQuality(bytes) {
+    // OnesieRequest carries ClientAbrState at field 2, before initial media.
+    // Keep the encrypted request and signed configuration byte-for-byte intact.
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
   }
 
-  function isPremiumBanner(bytes) {
-    // Match banner CTA browse ID across locales.
-    const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
-
-    function matches(bytes, depth) {
-      if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
-      const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
-      // Executor has multiple commands; other hops are singletons.
-      return (depth === 5 || fields.length === 1) && fields.some((field) => matches(field.data, depth + 1));
-    }
+  function selectQuality(fields, url) {
     try {
-      return matches(bytes, 0);
+      const match = /[?&]id=([^&]+)/.exec(url);
+      if (!match) return;
+      const config = fields.find((field) => field.no === 5 && field.wire === 2);
+      const signed = config && bytesField(config.data, 1);
+      if (!signed?.length) return;
+      const quality = readConfig(QUALITY_KEY, QUALITY_LIMIT)?.[decodeURIComponent(match[1])];
+      if (!validQuality(quality)) return;
+      // Copy complete IDs from this request's allowed list; never invent an
+      // itag, timestamp, tag or authorization, nor modify the signed config.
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
+      return formats.length ? {
+          height: quality.height,
+          formats: premium.length ? premium : formats,
+        } :
+        undefined;
     } catch {
-      return false;
+      return undefined;
     }
   }
 
-  function isBlockedObject(object, blockGames, blockVerticalLive, blockStore) {
-    if (
-      isAdLayout(object.layoutRender?.eml, blockStore) ||
-      (blockStore && object.shoppingShelf) ||
-      object.sponsoredVideo ||
-      object.sponsoredDisplay ||
-      (blockVerticalLive && object.videoLockup && hasVerticalLiveTarget(object.videoLockup))
-    )
-      return true;
-    return unknownFields(object).some(
-      (field) =>
-      field.wire === 2 &&
-      (containsMarker(field.data) ||
-        (field.no === 325515470 && isPremiumBanner(field.data)) ||
-        (blockStore && field.no === 400157044) ||
-        field.no === 455507059 ||
-        (blockVerticalLive && field.no === 519005951 && containsMarker(field.data, LIVE_BADGE)) ||
-        (field.no === 312131490 &&
-          ((blockGames && containsMarker(field.data, GAME_CARD)) || (blockStore && containsMarker(field.data, STORE_CARD))))),
-    );
-  }
-
-  function transformContent(
-    message, {
-      blockGames = true,
-      blockVerticalLive = false,
-      jumpAhead = true,
-      blockStore = true,
-      blockAi = true,
-      onTheGo = true
-    } = {},
-  ) {
-    let changed = transformMenus(message);
-    if (onTheGo)
-      try {
-        changed = enableOnTheGo(message) || changed;
-      } catch (error) {
-        console.log("YouTube On-the-go: " + error);
-      }
-    const BLOCKED = 1,
-      EMPTY = 2;
-    const filtered = new Set(["richItemContents", "overlays"]);
-    const pruned = new Set(["richItemContents", "contents", "sectionListSupportedRenderers", "overlayCollections"]);
-    const wrappers = new Set([
-      "videoWithContextRenderer",
-      "videoRendererContent",
-      "itemSectionRenderer",
-      "shelfRenderer",
-      "richSectionContent",
-      "reelShelfRenderer",
-      "renderer",
-      "content",
-      "item",
-    ]);
-
-    function visit(object, classify = false) {
-      if (!object || typeof object !== "object" || ArrayBuffer.isView(object)) return 0;
-      if (Array.isArray(object)) {
-        let flags = 0;
-        for (const child of object) flags |= visit(child, classify) & BLOCKED;
-        return flags;
-      }
-      // Classify before edits.
-      let blocked =
-        classify &&
-        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
-      let empty = isAdLayout(object.renderInfo?.layoutRender?.eml, blockStore);
-      if (classify && (blocked || empty)) return BLOCKED;
-      if (blockAi) changed = removeAi(object) || changed;
-      const state = object[wireState];
-      for (const name of Object.keys(object)) {
-        if (!classify && state?.deferred) {
-          const spec = schema[state.type].find(([, key]) => key === name);
-          if (
-            spec &&
-            !contentTypes.has(spec[2]) &&
-            !filtered.has(name) &&
-            !pruned.has(name) &&
-            name !== "promotedContents" &&
-            !(blockStore && (name === "tabs" || name === "attachments"))
-          )
-            continue;
-        }
-        const child = object[name];
-        if (!child || typeof child !== "object" || ArrayBuffer.isView(child)) continue;
-        if (!Array.isArray(child)) {
-          const flags = visit(child, classify);
-          if (classify && flags & BLOCKED) return BLOCKED;
-          blocked = !!(flags & BLOCKED) || blocked;
-          if (flags & EMPTY && wrappers.has(name)) empty = true;
-          continue;
-        }
-        let keep;
-        const filterItems = filtered.has(name),
-          pruneItems = pruned.has(name);
-        const filterTabs = blockStore && name === "tabs",
-          filterAttachments = blockStore && name === "attachments";
-        const filterPromoted = name === "promotedContents";
-        for (let index = 0; index < child.length; index++) {
-          const item = child[index];
-          const direct =
-            (filterTabs && isStoreTab(item)) ||
-            (filterAttachments && item.products?.length) ||
-            (filterPromoted && containsMarker(item));
-          const flags = direct && !classify ? 0 : visit(item, classify || filterItems);
-          if (classify && flags & BLOCKED) return BLOCKED;
-          // Propagate blocked state before deleting children.
-          blocked = !!(flags & BLOCKED) || blocked;
-          const remove = direct || (filterItems && flags & BLOCKED) || (pruneItems && flags & EMPTY);
-          if (remove) keep ??= child.slice(0, index);
-          else if (keep) keep.push(item);
-        }
-        if (keep) {
-          setField(object, name, keep);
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
           changed = true;
-          if (!keep.length && (filterItems || pruneItems)) empty = true;
         }
-        if (blockStore && name === "attachments" && !(keep ?? child).length && object.attachmentStateKey !== undefined)
-          changed = removeField(object, "attachmentStateKey") || changed;
-      }
-      if (jumpAhead && object.smartSkipButton) changed = unlockJumpAhead(object.smartSkipButton) || changed;
-      return (blocked ? BLOCKED : 0) | (empty ? EMPTY : 0);
+        found = true;
+      } else if (replaceFormats && field.no === 17 && field.wire === 2) {
+        continue;
+      } else chunks.push(field.raw);
     }
-    visit(message);
-    return changed;
-  }
-
-  function unlockJumpAhead(button) {
-    let changed = false;
-    const controller = button.controller;
-    // Field 7: true = promo, false = timely_action. Preserve native seek behavior.
-    if (controller?.promotionMode === true) {
-      setField(controller, "promotionMode", false);
+    if (!found) {
+      const state = setQuality(new Uint8Array(), quality);
+      chunks.push(varint(10), varint(state.length), state);
       changed = true;
     }
-    // 0x7fffffff = unlimited; apply to button and action counters.
-    if (button.actions?.items?.length)
-      for (const target of [button, ...button.actions.items]) {
-        if (target.displayLimit === 0x7fffffff) continue;
-        setField(target, "displayLimit", 0x7fffffff);
-        changed = true;
-      }
-    return changed;
+    if (replaceFormats)
+      for (const format of quality.formats) chunks.push(varint(17 * 8 + 2), varint(format.length), format);
+    return changed ? concatBytes(chunks) : bytes;
   }
 
-  function transformMenus(message) {
-    const overlay = message.playerOverlays?.renderer;
-    if (!overlay?.overflowMenu) return false;
+  function requestMain() {
+    let path;
     try {
-      const menu = unlockSpeedMenu(overlay.overflowMenu);
-      const changed = !sameBytes(menu, overlay.overflowMenu);
-      if (changed) setField(overlay, "overflowMenu", menu);
-      return changed;
-    } catch (error) {
-      console.log("YouTube speed menu: " + error);
-      return false;
-    }
-  }
-
-  function unlockSpeedMenu(bytes) {
-    // Overflow item → inline panel → playback-rate selector model (1602).
-    return rewriteBinaryPath(
-      bytes,
-      [
-        66439850, 1, 153515154, 172660663, 1, 168777401, 5, 407694004, 4, 4, 170382688, 1, 169495254, 443434441, 1, 1,
-        441573002, 4, 153515154, 172660663, 1, 168777401, 5, 413471385, 1, 1602,
-      ],
-      (selector) => {
-        const fields = wireFields(selector);
-        const maximum = fields.find((field) => field.no === 5 && field.wire === 5);
-        if (!maximum) return selector;
-        const rate = new DataView(maximum.data.buffer, maximum.data.byteOffset, 4).getFloat32(0, true);
-        if (!(rate > 0)) return selector; // Keep disabled/live controls disabled.
-        let expanded = selector;
-        if (rate < 4) {
-          const limit = new Uint8Array(4);
-          new DataView(limit.buffer).setFloat32(0, 4, true);
-          expanded = concatBytes(fields.map((field) => (field === maximum ? concatBytes([varint(45), limit]) : field.raw)));
+      path = $request.url.split("?")[0];
+      let result;
+      if (path.endsWith("/player/ad_break")) result = emptyPlayback();
+      else if (path.endsWith("/log_event")) result = prepareLogEvent($request);
+      else if (path.endsWith("/initplayback")) {
+        // Redirect discovery uses bodyless GETs on the same endpoint.
+        if ($request.method !== "GET" && $request.method !== "HEAD") {
+          const body = binaryRequestBody($request);
+          result = preparePlayback(body, platformKey($request));
+          if (!result && body?.length && readOptions().autoHd !== false) {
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
         }
-        // Field 3 overrides the rate action with the Premium panel.
-        return rewriteBinaryPath(expanded, [10, 1674], (preset) => {
-          const fields = wireFields(preset);
-          const keep = fields.filter(
-            (field) => field.no !== 3 || field.wire !== 2 || !containsMarker(field.data, PREMIUM_UPSELL),
-          );
-          return keep.length === fields.length ? preset : concatBytes(keep.map((field) => field.raw));
-        });
-      },
-    );
-  }
-
-  function transformPlayer(player, parameters) {
-    let changed = transformContent(player, parameters);
-    changed = removeField(player, "paidPromotion") || changed;
-    for (const name of ["adPlacements", "adSlots"])
-      if (player[name]?.length) {
-        setField(player, name, []);
-        changed = true;
       }
-    const speed = player.playerConfig?.granularVariableSpeedConfig;
-    if (speed?.maximumPlaybackRate !== undefined && speed.maximumPlaybackRate > 0 && speed.maximumPlaybackRate < 400) {
-      setField(speed, "maximumPlaybackRate", 400);
-      changed = true;
-    }
-    if (player.playbackTracking) changed = removeField(player.playbackTracking, "pageadViewthroughconversion") || changed;
-    const status = player.playabilityStatus;
-    if (status) {
-      const pip = status.pictureInPictureRender ?? {};
-      setField(status, "pictureInPictureRender", pip);
-      const ability = pip.pictureInPictureAbility ?? {};
-      setField(pip, "pictureInPictureAbility", ability);
-      changed = setField(ability, "active", true) || changed;
-      changed = setField(ability, "f4", 0) || changed;
-      changed = setField(ability, "f6", 0) || changed;
-      changed = setField(ability, "f8", 1) || changed;
-      const background = status.backgroundPlayerRender ?? {};
-      setField(status, "backgroundPlayerRender", background);
-      const backgroundAbility = background.backgroundAbility ?? {};
-      setField(background, "backgroundAbility", backgroundAbility);
-      changed = setField(backgroundAbility, "active", true) || changed;
-    }
-    return changed;
-  }
-
-  function removeField(message, name) {
-    if (message[name] === undefined) return false;
-    delete message[name];
-    if (message[wireState]) markChanged(message[wireState], name);
-    return true;
-  }
-
-  function visitObjects(root, callback) {
-    const stack = [root];
-    while (stack.length) {
-      const object = stack.pop();
-      if (!object || typeof object !== "object" || ArrayBuffer.isView(object)) continue;
-      callback(object);
-      stack.push(...Object.values(object));
-    }
-  }
-
-  function responsePlayers(type, message) {
-    if (type === "Player") return [message];
-    if (type === "Watch") return message.contents.map((content) => content.player).filter(Boolean);
-    if (type === "ResolveUrl") {
-      const player = message.endpoint?.watch?.embedded?.response?.player;
-      return player ? [player] : [];
+      $done(result ?? {});
+    } catch (error) {
+      console.log("YouTube request: " + error);
+      if (path?.endsWith("/initplayback")) {
+        $done(emptyPlayback());
+      } else $done();
     }
-    return [];
   }
 
-  function removeShortsAds(message) {
-    const keep = message.entries.filter((entry) => !entry.command?.reelWatchEndpoint?.adClientParams?.isAd);
-    const changed = keep.length !== message.entries.length;
-    if (changed) setField(message, "entries", keep);
-    return changed;
+  function binaryRequestBody(request) {
+    const body = request.body;
+    // Native JSC byte views need not share the script's Uint8Array constructor.
+    if (ArrayBuffer.isView(body)) return new Uint8Array(body.buffer, body.byteOffset, body.byteLength);
+    if (body?.length) throw new Error("YouTube requires binary-body-mode for request bodies");
+    const length = Object.entries(request.headers ?? {}).find(([name]) => name.toLowerCase() === "content-length")?.[1];
+    if (Number(length) > 0) throw new Error("YouTube request body unavailable; requires-body must be enabled");
   }
 
-  function filterGuide(message, parameters) {
-    const blocked = new Set(["SPunlimited"]);
-    if (parameters.blockUpload) blocked.add("FEuploads");
-    if (parameters.blockShorts) blocked.add("FEshorts");
-    let changed = false;
-    visitObjects(message, (object) => {
-      const items = object.rendererItems;
-      if (!Array.isArray(items)) return;
-      const keep = items.filter((item) => !blocked.has(item.iconRender?.browseId ?? item.labelRender?.browseId));
-      if (keep.length !== items.length) {
-        setField(object, "rendererItems", keep);
-        changed = true;
-      }
-    });
-    return changed;
-  }
-
-  function addPremiumSettings(message) {
-    let changed = false;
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
-          },
-        },
-      });
-      if (
-        !category.subSettings.some(
-          (item) =>
-          item.settingBooleanRenderer?.enableServiceEndpoint?.setClientSettingEndpoint?.settingData?.clientSettingEnum
-          ?.item === 151,
-        )
-      ) {
-        changed = true;
-        setField(category, "subSettings", [
-          ...category.subSettings,
-          {
-            settingBooleanRenderer: {
-              itemId: 0,
-              enableServiceEndpoint: endpoint(true),
-              disableServiceEndpoint: endpoint(false),
-            },
-          },
-        ]);
-      }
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
-            },
-          },
+  function emptyPlayback() {
+    return {
+      response: {
+        status: 200,
+        headers: {
+          "Content-Type": "application/x-protobuf"
         },
-      ]);
-    }
-    return changed;
-  }
-
-  function transformNavigation(message, parameters) {
-    const player = message.endpoint?.watch?.embedded?.response?.player;
-    return player ? transformPlayer(player, parameters) : false;
-  }
-
-  function transformWatch(message, parameters) {
-    let changed = false;
-    for (const content of message.contents) {
-      if (content.player) changed = transformPlayer(content.player, parameters) || changed;
-      if (content.next) changed = transformContent(content.next, parameters) || changed;
-    }
-    return changed;
-  }
-
-  const fieldSpecs = Object.create(null);
-  const wireState = Symbol("wireState");
-
-  function markChanged(state, name) {
-    while (state) {
-      (state.changed ??= new Set()).add(name);
-      name = state.parentName;
-      state = state.parent;
-    }
-  }
-
-  function readField(field, depth, state) {
-    const [, name, kind] = field.spec;
-    return kind === "bytes" ?
-      field.data :
-      kind === "string" ?
-      utf8.decode(field.data) :
-      kind === "bool" ?
-      numberValue(field.data) !== 0 :
-      kind === "uint" ?
-      numberValue(field.data) :
-      decodeMessage(kind, field.data, depth + 1, state, name);
-  }
-
-  function decodeMessage(type, bytes, depth = 0, parent, parentName) {
-    if (depth > 64) throw new Error("Protobuf nesting limit");
-    const message = {},
-      fields = wireFields(bytes);
-    const counts = fields.length > 1 ? new Map() : null;
-    const state = {
-      bytes,
-      fields,
-      parent,
-      parentName
+        body: new Uint8Array(),
+      },
     };
-    const specs = (fieldSpecs[type] ??= new Map(schema[type].map((spec) => [spec[0], spec])));
-    Object.defineProperty(message, wireState, {
-      value: state
-    });
-    for (const [, name, , repeated] of schema[type])
-      if (repeated) message[name] = [];
-    if (counts)
-      for (const field of fields) {
-        const spec = specs.get(field.no);
-        if (!spec || field.wire !== (spec[2] === "bool" || spec[2] === "uint" ? 0 : 2)) continue;
-        field.spec = spec;
-        if (!spec[3]) counts.set(spec[1], (counts.get(spec[1]) ?? 0) + 1);
-      }
-    let lazyNames;
-    for (const field of fields) {
-      const spec = counts ? field.spec : specs.get(field.no);
-      if (!spec || field.wire !== (spec[2] === "bool" || spec[2] === "uint" ? 0 : 2)) continue;
-      field.spec = spec;
-      const [, name, kind, repeated] = spec;
-      if (!repeated && (counts?.get(name) ?? 0) > 1) {
-        delete field.spec;
-        continue;
-      }
-      // Decode present optional branches lazily; keep content eager.
-      if (schema[kind] && !contentTypes.has(kind)) {
-        if (lazyNames?.has(name)) continue;
-        (lazyNames ??= new Set()).add(name);
-        const records = fields.filter((candidate) => candidate.spec?.[1] === name);
-        state.type = type;
-        state.deferred = true;
-        Object.defineProperty(message, name, {
-          enumerable: true,
-          configurable: true,
-          get() {
-            const value = repeated ?
-              records.map((record) => readField(record, depth, state)) :
-              readField(records[0], depth, state);
-            Object.defineProperty(message, name, {
-              value,
-              enumerable: true,
-              writable: true,
-              configurable: true,
-            });
-            return value;
-          },
-        });
-      } else {
-        const value = readField(field, depth, state);
-        if (repeated) message[name].push(value);
-        else message[name] = value;
-      }
-    }
-    return message;
   }
 
-  function setField(message, name, value) {
-    const previous = message[name];
-    const same =
-      Array.isArray(previous) && Array.isArray(value) ?
-      previous.length === value.length && previous.every((item, i) => item === value[i]) :
-      previous === value;
-    if (same) return false;
-    message[name] = value;
-    if (message[wireState]) markChanged(message[wireState], name);
-    return true;
-  }
-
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
-  }
-
-  function encodeMessage(type, message) {
-    const state = message[wireState];
-    if (state && !state.changed) return state.bytes;
-    // Filter or append repeated values; preserve survivor order.
-    const chunks = [],
-      remaining = new Map(),
-      handled = new Set();
-    const identity = (value, kind) => (schema[kind] ? (value[wireState]?.bytes ?? value) : value);
-
-    function values(spec) {
-      const [, name, , repeated] = spec;
-      return repeated ? (message[name] ?? []) : message[name] === undefined ? [] : [message[name]];
-    }
-    for (const spec of schema[type]) {
-      const [, name, kind, repeated] = spec;
-      if (!repeated || !state?.changed?.has(name)) continue;
-      remaining.set(name, new Map(values(spec).map((value) => [identity(value, kind), value])));
-    }
-    for (const field of state?.fields ?? []) {
-      if (!field.spec || !state.changed.has(field.spec[1])) {
-        chunks.push(field.raw);
-        continue;
-      }
-      const [, name, kind, repeated] = field.spec;
-      handled.add(name);
-      if (repeated) {
-        const pending = remaining.get(name);
-        if (!pending.has(field.data)) continue;
-        const value = pending.get(field.data);
-        pending.delete(field.data);
-        chunks.push(!schema[kind] || !value[wireState]?.changed ? field.raw : encodeField(field.spec, value));
-      } else {
-        const value = message[name];
-        if (value !== undefined)
-          chunks.push(
-            identity(value, kind) === field.data && (!schema[kind] || !value[wireState]?.changed) ?
-            field.raw :
-            encodeField(field.spec, value),
-          );
-      }
-    }
-    for (const spec of schema[type]) {
-      const [, name, , repeated] = spec;
-      if (state && !state.changed.has(name)) continue;
-      if (repeated && remaining.has(name)) {
-        for (const value of remaining.get(name).values()) chunks.push(encodeField(spec, value));
-      } else if (!handled.has(name))
-        for (const value of values(spec)) chunks.push(encodeField(spec, value));
-    }
-    const output = concatBytes(chunks);
-    return state && sameBytes(output, state.bytes) ? state.bytes : output;
-  }
-
-  function codec(type) {
+  function prepareLogEvent(request) {
+    const names = Object.keys(request.headers ?? {}).filter((name) => name.toLowerCase() === "x-youtube-hot-hash-data");
+    if (!names.length || readConfig()[platformKey(request)]?.clientKey) return;
+    const headers = {
+      ...request.headers
+    };
+    for (const name of names) delete headers[name];
     return {
-      fromBinary: (bytes) => decodeMessage(type, bytes),
-      toBinary: (message) => encodeMessage(type, message),
+      headers
     };
   }
-  const EMPTY_FIELDS = [];
 
-  function unknownFields(message) {
-    const state = message[wireState];
-    if (!state) return EMPTY_FIELDS;
-    if (state.unknown) return state.unknown;
-    if (!state.fields.length || (state.fields.length === 1 && state.fields[0].spec)) return EMPTY_FIELDS;
-    let unknown;
-    for (const field of state.fields)
-      if (!field.spec)(unknown ??= []).push(field);
-    return (state.unknown = unknown ?? EMPTY_FIELDS);
-  }
-  // Patch opaque fields without adding them to the content schema.
-  function rewriteUnknownField(message, no, transform) {
-    let edits;
-    for (const field of unknownFields(message)) {
-      if (field.no !== no || field.wire !== 2) continue;
-      const data = transform(field.data);
-      if (data && sameBytes(data, field.data)) continue;
-      (edits ??= []).push({
-        field,
-        data
-      });
-    }
-    if (!edits) return false;
-    const state = message[wireState];
-    for (const {
-        field,
-        data
-      }
-      of edits) {
-      if (data) {
-        field.data = data;
-        field.raw = encodeField([no, "", "bytes"], data);
-      } else {
-        state.fields.splice(state.fields.indexOf(field), 1);
+  function preparePlayback(body, platform) {
+    if (body === undefined || body.length === 0) return;
+    const expected = readConfig()[platform];
+    const encrypted = bytesField(body, 3);
+    const clientKey = encrypted && bytesField(encrypted, 5);
+    if (!clientKey?.length) return emptyPlayback();
+    for (const pair of keyCandidates(expected)) {
+      try {
+        if (sameBytes(clientKey, decodeBase64(pair.encryptKey))) return;
+      } catch {
+        // A malformed entry must not discard another in-flight key.
       }
     }
-    state.unknown = undefined;
-    // No declared field changed; propagate via parentName.
-    markChanged(state, "");
-    return true;
-  }
-  // Rewrite every length-delimited field `no`; undefined drops it.
-  // Preserve siblings and repeated fields.
-  function rewriteFields(bytes, no, transform) {
-    let changed = false;
-    const chunks = wireFields(bytes).flatMap((field) => {
-      if (field.no !== no || field.wire !== 2) return [field.raw];
-      const data = transform(field.data);
-      if (data && sameBytes(data, field.data)) return [field.raw];
-      changed = true;
-      return data ? [encodeField([no, "", "bytes"], data)] : [];
-    });
-    return changed ? concatBytes(chunks) : bytes;
-  }
-
-  function rewriteBinaryPath(bytes, path, transform) {
-    return path.length ?
-      rewriteFields(bytes, path[0], (data) => rewriteBinaryPath(data, path.slice(1), transform)) :
-      transform(bytes);
-  }
-
-  const ROUTES = {
-    "navigation/resolve_url": ["ResolveUrl", transformNavigation],
-    browse: ["Browse", transformContent],
-    next: ["Next", transformContent],
-    player: ["Player", transformPlayer],
-    search: ["Search", transformContent],
-    "reel/reel_watch_sequence": ["Shorts", removeShortsAds],
-    guide: ["Guide", filterGuide],
-    "account/get_setting": ["Setting", addPremiumSettings],
-    get_watch: ["Watch", transformWatch],
-  };
-
-  function apiMain() {
-    try {
-      const endpoint = $request.url.split("?")[0].split("/youtubei/v1/")[1];
-      const route = Object.hasOwn(ROUTES, endpoint) && ROUTES[endpoint];
-      if (!route || Number($response.status) >= 300 || !$response.body?.length) return $done();
-      const [type, transform] = route,
-      messageCodec = codec(type);
-      const message = messageCodec.fromBinary($response.body);
-      const options = readOptions({
-        blockUpload: true,
-        blockShorts: false,
-      });
-      if (options.autoHd !== false) cacheQuality(responsePlayers(type, message));
-      $done(transform(message, options) ? {
-        body: messageCodec.toBinary(message)
-      } : {});
-    } catch (error) {
-      console.log("YouTube response: " + error);
-      $done();
-    }
+    clearKeys(platform, expected);
+    return emptyPlayback();
   }
 
-  apiMain();
+  requestMain();
 })();
```
</details>

更新数量：1
**2026-11-29 19:31 · D**

**test.js**（修改） · +126 / -116

<details>
<summary>展开差异（+126 / -116）</summary>

```diff
--- 旧版
+++ 新版
@@ -1,4 +1,4 @@
-// Generated from modules/youtube/src/ and assets/; run npm run build --workspace youtube.
+// Build: bun run build youtube
 (() => {
   const ON_THE_GO_BUNDLE_TEMPLATE = "on_the_go_controls.eml-fe|f87c8ecdb154dadd";
   const ON_THE_GO_RESOURCES_BASE64 =
@@ -348,7 +348,7 @@
   const QUALITY_KEY = "YouTubeQuality";
 
   function readConfig(key = CONFIG_KEY, limit = Infinity) {
-    // I/O errors must propagate: a failed read is not an empty configuration.
+    // Propagate read errors; do not treat them as empty config.
     const stored = $persistentStore.read(key);
     if (typeof stored === "string" && stored.length > limit) return {};
     try {
@@ -359,8 +359,8 @@
     }
   }
 
-  function writeConfig(config, key = CONFIG_KEY) {
-    return $persistentStore.write(JSON.stringify(config), key);
+  function writeConfig(config) {
+    return $persistentStore.write(JSON.stringify(config), CONFIG_KEY);
   }
 
   function concatBytes(chunks) {
@@ -494,7 +494,7 @@
 
   function decodeBase64(value) {
     const normalized = value.replace(/[-_\s=]/g, (character) => (character === "-" ? "+" : character === "_" ? "/" : ""));
-    // Preserve the existing decoder's ignored final six bits; validate that character too.
+    // Validate the final character even when its six bits are ignored.
     const partial = normalized.length % 4 === 1;
     const bytes = Uint8Array.fromBase64(partial ? normalized + "A" : normalized);
     return partial ? bytes.subarray(0, -1) : bytes;
@@ -641,53 +641,54 @@
       (field) => field.no === path[0] && field.wire === 2 && aiPathMatches(field.data, path.slice(1), target, prefix),
     );
   }
+  const AI_CARD = [8, 2, 169495254, 138681778, 1];
 
-  function rewriteAiFields(bytes, no, transform) {
-    let changed = false;
-    const chunks = wireFields(bytes).flatMap((field) => {
-      if (field.no !== no || field.wire !== 2) return [field.raw];
-      const data = transform(field.data);
-      if (data && sameBytes(data, field.data)) return [field.raw];
-      changed = true;
-      return data ? [encodeField([no, "", "bytes"], data)] : [];
-    });
-    return changed ? concatBytes(chunks) : bytes;
+  function dropAiFields(bytes, no, path, target = AI_PANEL, prefix = false) {
+    return rewriteFields(bytes, no, (data) => (aiPathMatches(data, path, target, prefix) ? undefined : data));
   }
 
   function removeAiActionBar(bytes) {
-    return rewriteAiFields(bytes, 1, (button) =>
+    return rewriteFields(bytes, 1, (button) =>
       aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
       undefined :
       rewriteBinaryPath(button, [10, 37098], (menu) =>
-        rewriteAiFields(menu, 3, (item) =>
-          aiPathMatches(item, [489973921, 997, 3, 3, 169495254, 138681778, 1]) ? undefined : item,
-        ),
+        dropAiFields(menu, 3, [489973921, 997, 3, 3, 169495254, 138681778, 1]),
       ),
     );
   }
 
   function removeAiQuickActions(bytes) {
-    return rewriteAiFields(bytes, 10, (button) =>
-      aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1]) ?
-      undefined :
-      rewriteBinaryPath(button, [6], (menu) =>
-        rewriteAiFields(menu, 3, (item) =>
-          aiPathMatches(item, [4, 16, 461054335, 4, 169495254, 138681778, 1]) ? undefined : item,
-        ),
-      ),
-    );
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
   }
 
   function removeAiCarousel(bytes) {
     return rewriteBinaryPath(bytes, [1], (carousel) => {
-      const fields = wireFields(carousel);
-      const headers = fields.filter((field) => field.no === 1 && field.wire === 2);
-      const cards = fields.filter((field) => field.no === 2 && field.wire === 2);
-      // Parallel header/card arrays must retain matching indices (Comments vs Ask).
+      const {
+        fields,
+        headers,
+        cards
+      } = carouselParts(carousel);
+      // Keep header/card indices aligned (Comments vs Ask).
       if (headers.length !== cards.length) return carousel;
       const removed = new Set();
       cards.forEach((card, index) => {
-        if (aiPathMatches(card.data, [8, 2, 169495254, 138681778, 1])) {
+        if (aiPathMatches(card.data, AI_CARD)) {
           removed.add(card);
           removed.add(headers[index]);
         }
@@ -702,14 +703,11 @@
         if (field.no !== 408379376 || field.wire !== 2) return false;
         const bodies = wireFields(field.data).filter((field) => field.no === 1 && field.wire === 2);
         if (bodies.length !== 1) return false;
-        const fields = wireFields(bodies[0].data);
-        const headers = fields.filter((field) => field.no === 1 && field.wire === 2);
-        const cards = fields.filter((field) => field.no === 2 && field.wire === 2);
-        return (
-          cards.length > 0 &&
-          cards.length === headers.length &&
-          cards.every((card) => aiPathMatches(card.data, [8, 2, 169495254, 138681778, 1]))
-        );
+        const {
+          headers,
+          cards
+        } = carouselParts(bodies[0].data);
+        return cards.length > 0 && cards.length === headers.length && cards.every((card) => aiPathMatches(card.data, AI_CARD));
       });
     } catch {
       return false;
@@ -718,19 +716,18 @@
 
   function removeAiElement(bytes) {
     return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
-      let result = rewriteAiFields(content, 386137609, removeAiQuickActions);
-      result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteAiFields(data, 2185, removeAiActionBar));
-      return rewriteAiFields(result, 408379376, removeAiCarousel);
+      let result = rewriteFields(content, 386137609, removeAiQuickActions);
+      result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteFields(data, 2185, removeAiActionBar));
+      result = rewriteBinaryPath(result, [389155117, 17], removeAiActionBar);
+      return rewriteFields(result, 408379376, removeAiCarousel);
     });
   }
 
   function removeAiSummary(bytes) {
-    const result = rewriteAiFields(bytes, 45, (key) => (aiPathMatches(key, [], AI_SUMMARY, true) ? undefined : key));
-    // Only remove the summary update command; keep inline playback commands.
+    const result = dropAiFields(bytes, 45, [], AI_SUMMARY, true);
+    // Remove summary updates; keep inline playback commands.
     return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
-      rewriteAiFields(playback, 31, (command) =>
-        aiPathMatches(command, [1, 204158123, 194114827, 1], AI_SUMMARY, true) ? undefined : command,
-      ),
+      dropAiFields(playback, 31, [1, 204158123, 194114827, 1], AI_SUMMARY, true),
     );
   }
 
@@ -775,11 +772,7 @@
       if (object.videoContent?.videoLockup)
         changed =
         rewriteUnknownField(object, 6, (bindings) =>
-          rewriteBinaryPath(bindings, [188490103], (collection) =>
-            rewriteAiFields(collection, 1, (binding) =>
-              aiPathMatches(binding, [1], AI_SUMMARY, true) ? undefined : binding,
-            ),
-          ),
+          rewriteBinaryPath(bindings, [188490103], (collection) => dropAiFields(collection, 1, [1], AI_SUMMARY, true)),
         ) || changed;
     } catch (error) {
       console.log("YouTube AI controls: " + error);
@@ -797,8 +790,17 @@
     }
     return first;
   }
+  // Follow unique length-delimited fields; undefined if any hop is absent or repeated.
+  function binaryAt(bytes, path) {
+    let current = bytes;
+    for (const no of path) {
+      current = bytesField(current, no, true);
+      if (!current) return;
+    }
+    return current;
+  }
 
-  // Native action shapes verified against YouTube iOS 21.41.5 captures.
+  // Action schema: YouTube iOS 21.41.5 captures.
   function nativeField(no, value) {
     return encodeField([no, "", typeof value === "number" ? "uint" : typeof value === "string" ? "string" : "bytes"], value);
   }
@@ -807,15 +809,6 @@
     for (let i = path.length - 1; i >= 0; i--) value = nativeField(path[i], value);
     return value;
   }
-
-  function binaryAt(bytes, path) {
-    let current = bytes;
-    for (const no of path) {
-      current = bytesField(current, no, true);
-      if (!current) return;
-    }
-    return current;
-  }
   const ON_THE_GO_ID = "on-the-go";
   const ON_THE_GO_MENU_ID = "/youtube/app/player_overflow_menu/menu_item_on_the_go";
   const MENU_MODEL_PATH = [153515154, 172660663, 1, 168777401, 5, 407694004];
@@ -830,8 +823,7 @@
   }
 
   function onTheGoAction() {
-    // Native serial action: log the click, dismiss the menu, set the trigger
-    // entity, then open the panel. Its template observes the trigger entity.
+    // Log, dismiss, set trigger, open panel. Template observes trigger.
     const state = "/youtube/app/on_the_go_menu_trigger_state";
     return nativeField(
       170382688,
@@ -1051,11 +1043,12 @@
   function enableOnTheGo(message) {
     const overlay = message.playerOverlays?.renderer;
     if (!overlay?.overflowMenu || !Array.isArray(message.engagementPanels)) return false;
-    if (message.engagementPanels.some((p) => panelIdentifier(p) === ON_THE_GO_ID)) return false;
+    let panel = message.engagementPanels.find((p) => panelIdentifier(p) === ON_THE_GO_ID);
     const menu = binaryAt(overlay.overflowMenu, [66439850]);
     if (!menu) return false;
     const fields = wireFields(menu);
     let source, speed;
+    let replacement;
     let insertion = fields.length;
     for (const [index, item] of fields.entries()) {
       if (item.no !== 1 || item.wire !== 2) continue;
@@ -1063,7 +1056,12 @@
       const state = model && bytesField(model, 10, true);
       if (!model || !state) continue;
       const id = utf8.decode(state);
-      if (id === ON_THE_GO_MENU_ID) return false;
+      if (id === ON_THE_GO_MENU_ID) {
+        // Native entries can advertise the feature but open a Premium offer.
+        if (!containsMarker(model, PREMIUM_UPSELL)) return false;
+        replacement = index;
+        source = item.data;
+      }
       if (id.endsWith("/menu_item_additional_settings")) insertion = index;
       source ??= item.data;
       if (id.endsWith("/menu_item_playback_speed")) {
@@ -1073,11 +1071,13 @@
             if (command.no === 1 && binaryAt(command.data, [169495254, 443434441])) speed = command.data;
       }
     }
-    if (!source) return false;
-    const resources = prepareOnTheGoResources(message);
-    if (!resources) return false;
-    const panel = makeOnTheGoPanel(message, source, resources.template, speed);
-    if (!panel) return false;
+    if (!source || (panel && replacement === undefined)) return false;
+    const resources = panel ? undefined : prepareOnTheGoResources(message);
+    if (!panel) {
+      if (!resources) return false;
+      panel = makeOnTheGoPanel(message, source, resources.template, speed);
+      if (!panel) return false;
+    }
     let entry = rewriteBinaryPath(source, MENU_MODEL_PATH, (model) =>
       concatBytes([
         ...wireFields(model)
@@ -1098,15 +1098,16 @@
     entry = rewriteBinaryPath(entry, [...MENU_CONTEXT_PATH, 6, 188490103, 1, 1], () => textEncoder.encode(ON_THE_GO_MENU_ID));
     entry = rewriteBinaryPath(entry, [153515154, 3, 396644439, 1], () => textEncoder.encode("menu_item_on_the_go"));
     const chunks = fields.map((field) => field.raw);
-    chunks.splice(insertion, 0, nativeField(1, entry));
+    chunks.splice(replacement ?? insertion, replacement === undefined ? 0 : 1, nativeField(1, entry));
     const output = rewriteBinaryPath(overlay.overflowMenu, [66439850], () => concatBytes(chunks));
-    setField(message, "frameworkUpdates", resources.framework);
-    setField(message, "engagementPanels", [...message.engagementPanels, panel]);
+    if (resources) {
+      setField(message, "frameworkUpdates", resources.framework);
+      setField(message, "engagementPanels", [...message.engagementPanels, panel]);
+    }
     return setField(overlay, "overflowMenu", output);
   }
 
-  // Only the two missing layouts are bundled. Shared components come from the
-  // response's definitions or its resource-availability report, never our cache.
+  // Bundle two missing layouts; resolve shared components from the response.
   function onTheGoResourceId(update) {
     const resource = binaryAt(update, [196886555]) ?? binaryAt(update, [426171394]);
     const id = resource && bytesField(resource, 1, true);
@@ -1154,7 +1155,7 @@
         if (item.no !== 1 || item.wire !== 2) continue;
         const name = binaryAt(item.data, [1]);
         const status = wireFields(item.data).find((f) => f.no === 2 && f.wire === 0);
-        // 1 = already available to the client; 2 = attached in this response.
+        // 1 = client has it; 2 = attached to response.
         if (name && status && [1, 2].includes(numberValue(status.data))) available.add(utf8.decode(name));
       }
     }
@@ -1169,7 +1170,7 @@
       for (const dep of wireFields(resource).filter((f) => f.no === 5 && f.wire === 2)) {
         const name = utf8.decode(dep.data);
         if (bundledIds.has(name) || available.has(name)) continue;
-        // Match a public component by name. Fragment IDs have no interchangeable version.
+        // Match public component names; fragment IDs are version-specific.
         const prefix = name.slice(0, name.indexOf("|") + 1);
         const matches = prefix ? [...available].filter((value) => value.startsWith(prefix)) : [];
         if (matches.length !== 1) return;
@@ -1179,7 +1180,7 @@
         resource = bindTemplateReferences(resource, replacements);
         if (replacements.some(([before]) => containsMarker(resource, before))) return;
         const bound = binaryAt(resource, [2]);
-        // Separate cache identity for each rebound layout; no account data is involved.
+        // Hash each rebound layout for its cache ID.
         let hash = 2166136261;
         for (const byte of bound) hash = Math.imul(hash ^ byte, 16777619);
         id = id.split("|")[0] + "|" + (hash >>> 0).toString(16);
@@ -1202,7 +1203,7 @@
 
   const AD_LAYOUT =
     /^(?:inline_injection_entrypoint_layout|video_display_button_group_layout|full_width_portrait_image_layout|full_width_square_image_layout|video_display_full_buttoned_layout)\.eml(?:-js)?(?:-fe)?$/;
-  // Match active shopping components, not product words in titles or URLs.
+  // Match shopping components, not titles or URLs.
   const SHOPPING_LAYOUT = /^(?:shopping_|products?_in_video_)[a-z0-9_]+\.eml(?:-js)?(?:-fe)?$/;
   const AD_TRACKING = textEncoder.encode("/pagead/");
   const GAME_CARD = textEncoder.encode("mini_game_card.eml");
@@ -1210,8 +1211,14 @@
   const STORE_TAB = textEncoder.encode("store");
   const LIVE_BADGE = textEncoder.encode("youtube_outline_experimental/live_24pt");
   const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
+  const PREMIUM_UPSELL = textEncoder.encode("PApremium_upsell");
   const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
 
+  function isAdLayout(eml, blockStore) {
+    const layout = eml?.split("|")[0];
+    return !!layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)));
+  }
+
   function containsMarker(bytes, marker = AD_TRACKING) {
     if (!marker.length) return true;
     const end = bytes.length - marker.length;
@@ -1226,7 +1233,7 @@
         }
       if (matched) return true;
       if (++probes === 8) {
-        // Native search wins for sparse candidates; dense prefixes favor direct scanning.
+        // Sparse candidates: native search. Dense prefixes: direct scan.
         if (i - windowStart < 256) return scanMarkerTail(bytes, marker, i + 1);
         windowStart = i;
         probes = 0;
@@ -1246,11 +1253,11 @@
 
   function hasVerticalLiveTarget(lockup) {
     let bytes = unknownFields(lockup).find((field) => field.no === 18 && field.wire === 2)?.data;
-    // Primary tap target only; a channel avatar may link to a different live.
+    // Use primary tap target; avatars may link to another live stream.
     try {
       for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
         if (!bytes) return false;
-        bytes = wireFields(bytes).find((field) => field.no === no && field.wire === 2)?.data;
+        bytes = bytesField(bytes, no);
       }
       return !!bytes && sameBytes(bytes, IMMERSIVE_LIVE);
     } catch {
@@ -1270,13 +1277,13 @@
   }
 
   function isPremiumBanner(bytes) {
-    // Statement banner's CTA browse ID; independent of localized display text.
+    // Match banner CTA browse ID across locales.
     const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
 
     function matches(bytes, depth) {
       if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
       const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
-      // The executor contains a list of commands; other hops are singletons.
+      // Executor has multiple commands; other hops are singletons.
       return (depth === 5 || fields.length === 1) && fields.some((field) => matches(field.data, depth + 1));
     }
     try {
@@ -1287,9 +1294,8 @@
   }
 
   function isBlockedObject(object, blockGames, blockVerticalLive, blockStore) {
-    const layout = object.layoutRender?.eml?.split("|")[0];
     if (
-      (layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)))) ||
+      isAdLayout(object.layoutRender?.eml, blockStore) ||
       (blockStore && object.shoppingShelf) ||
       object.sponsoredVideo ||
       object.sponsoredDisplay ||
@@ -1349,12 +1355,11 @@
         for (const child of object) flags |= visit(child, classify) & BLOCKED;
         return flags;
       }
-      // Local and descendant blocking facts describe the pre-edit tree.
+      // Classify before edits.
       let blocked =
         classify &&
         (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
-      const layout = object.renderInfo?.layoutRender?.eml?.split("|")[0];
-      let empty = !!layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)));
+      let empty = isAdLayout(object.renderInfo?.layoutRender?.eml, blockStore);
       if (classify && (blocked || empty)) return BLOCKED;
       if (blockAi) changed = removeAi(object) || changed;
       const state = object[wireState];
@@ -1394,7 +1399,7 @@
             (filterPromoted && containsMarker(item));
           const flags = direct && !classify ? 0 : visit(item, classify || filterItems);
           if (classify && flags & BLOCKED) return BLOCKED;
-          // Aggregate before deletion: an outer candidate still contains its original ad.
+          // Propagate blocked state before deleting children.
           blocked = !!(flags & BLOCKED) || blocked;
           const remove = direct || (filterItems && flags & BLOCKED) || (pruneItems && flags & EMPTY);
           if (remove) keep ??= child.slice(0, index);
@@ -1418,15 +1423,12 @@
   function unlockJumpAhead(button) {
     let changed = false;
     const controller = button.controller;
-    // smart_skip_button.eml selects a promo placeholder when field 7 is
-    // true, and the client's timely_action button when false. Keep every
-    // timing, gesture, entity binding and native seek action unchanged.
+    // Field 7: true = promo, false = timely_action. Preserve native seek behavior.
     if (controller?.promotionMode === true) {
       setField(controller, "promotionMode", false);
       changed = true;
     }
-    // The client checks both total and per-action display counters. Use
-    // YouTube's existing unlimited sentinel without resetting client state.
+    // 0x7fffffff = unlimited; apply to button and action counters.
     if (button.actions?.items?.length)
       for (const target of [button, ...button.actions.items]) {
         if (target.displayLimit === 0x7fffffff) continue;
@@ -1451,7 +1453,6 @@
   }
 
   function unlockSpeedMenu(bytes) {
-    const upsell = textEncoder.encode("PApremium_upsell");
     // Overflow item → inline panel → playback-rate selector model (1602).
     return rewriteBinaryPath(
       bytes,
@@ -1471,11 +1472,12 @@
           new DataView(limit.buffer).setFloat32(0, 4, true);
           expanded = concatBytes(fields.map((field) => (field === maximum ? concatBytes([varint(45), limit]) : field.raw)));
         }
-        // Presets already contain the real rate action; field 3 overrides it
-        // with the Premium panel. Remove only that preset-specific override.
+        // Field 3 overrides the rate action with the Premium panel.
         return rewriteBinaryPath(expanded, [10, 1674], (preset) => {
           const fields = wireFields(preset);
-          const keep = fields.filter((field) => field.no !== 3 || field.wire !== 2 || !containsMarker(field.data, upsell));
+          const keep = fields.filter(
+            (field) => field.no !== 3 || field.wire !== 2 || !containsMarker(field.data, PREMIUM_UPSELL),
+          );
           return keep.length === fields.length ? preset : concatBytes(keep.map((field) => field.raw));
         });
       },
@@ -1558,8 +1560,10 @@
       const items = object.rendererItems;
       if (!Array.isArray(items)) return;
       const keep = items.filter((item) => !blocked.has(item.iconRender?.browseId ?? item.labelRender?.browseId));
-      changed = keep.length !== items.length || changed;
-      if (keep.length !== items.length) setField(object, "rendererItems", keep);
+      if (keep.length !== items.length) {
+        setField(object, "rendererItems", keep);
+        changed = true;
+      }
     });
     return changed;
   }
@@ -1693,7 +1697,7 @@
         delete field.spec;
         continue;
       }
-      // Normal content stays eager; only present optional branches get a getter.
+      // Decode present optional branches lazily; keep content eager.
       if (schema[kind] && !contentTypes.has(kind)) {
         if (lazyNames?.has(name)) continue;
         (lazyNames ??= new Set()).add(name);
@@ -1756,7 +1760,7 @@
   function encodeMessage(type, message) {
     const state = message[wireState];
     if (state && !state.changed) return state.bytes;
-    // Repeated edits filter existing values or append new ones; survivors keep wire order.
+    // Filter or append repeated values; preserve survivor order.
     const chunks = [],
       remaining = new Map(),
       handled = new Set();
@@ -1824,7 +1828,7 @@
       if (!field.spec)(unknown ??= []).push(field);
     return (state.unknown = unknown ?? EMPTY_FIELDS);
   }
-  // Patch a verified opaque field without teaching the content walker its schema.
+  // Patch opaque fields without adding them to the content schema.
   function rewriteUnknownField(message, no, transform) {
     let edits;
     for (const field of unknownFields(message)) {
@@ -1851,24 +1855,30 @@
       }
     }
     state.unknown = undefined;
-    // No declared field changed here; ancestors still use parentName.
+    // No declared field changed; propagate via parentName.
     markChanged(state, "");
     return true;
   }
-  // Edit a declared binary path; keep all siblings and repeated occurrences.
-  function rewriteBinaryPath(bytes, path, transform) {
-    if (!path.length) return transform(bytes);
+  // Rewrite every length-delimited field `no`; undefined drops it.
+  // Preserve siblings and repeated fields.
+  function rewriteFields(bytes, no, transform) {
     let changed = false;
-    const chunks = wireFields(bytes).map((field) => {
-      if (field.no !== path[0] || field.wire !== 2) return field.raw;
-      const data = rewriteBinaryPath(field.data, path.slice(1), transform);
-      if (sameBytes(data, field.data)) return field.raw;
+    const chunks = wireFields(bytes).flatMap((field) => {
+      if (field.no !== no || field.wire !== 2) return [field.raw];
+      const data = transform(field.data);
+      if (data && sameBytes(data, field.data)) return [field.raw];
       changed = true;
-      return encodeField([field.no, "", "bytes"], data);
+      return data ? [encodeField([no, "", "bytes"], data)] : [];
     });
     return changed ? concatBytes(chunks) : bytes;
   }
 
+  function rewriteBinaryPath(bytes, path, transform) {
+    return path.length ?
+      rewriteFields(bytes, path[0], (data) => rewriteBinaryPath(data, path.slice(1), transform)) :
+      transform(bytes);
+  }
+
   const ROUTES = {
     "navigation/resolve_url": ["ResolveUrl", transformNavigation],
     browse: ["Browse", transformContent],
```
</details>

更新数量：1
**2026-11-29 19:29 · D**

**test.js**（修改） · +1907 / -39

<details>
<summary>展开差异（+1907 / -39）</summary>

```diff
--- 旧版
+++ 新版
@@ -1,39 +1,1907 @@
-if (/(?:answers|articles|pins)\/v\d\//.test(url)) {
-  //回答页 /answers/v2/
-  //回答页 /articles/v2/
-  //回答页 /pins/v2/
-  //允许复制
-  o.can_copy = true;
-  //徽章
-  clMs(o);
-  o.third_business?.comment?.result?.forEach(clMs);
-  //赞赏
-  delete o.reward_info;
-  //搜索框预置词
-  delete o.search_word;
-  //搜索词条浮窗
-  delete o.float_search_word;
-  //评论权限
-  if (o.comment_config) o.comment_config.can_reply = true;
-  //评论预置词
-  if (o.comment_config) o.comment_config.place_holder = "写评论";
-  //评论预置词
-  o.interaction_bar_plugins?.forEach((i) => i.comment && (i.comment.placeholder = "写评论"));
-  //送礼物
-  o.structured_content?.segments?.forEach((s) => !["link-card", "matrix-image-card"].includes(s.card?.card_type) && delete s.card);
-  const t = o.third_business || {};
-  //评论预置词
-  if (t.comment) t.comment.place_holder = "写评论";
-  //相关圈子
-  delete t.ring;
-  //相关圈子
-  delete t.ring_pin_info;
-  //相关提问
-  delete t.related_queries;
-  //投票横幅
-  delete t.topic;
-  //送礼物 👌👌👌
-  delete t.gift_reward_info;
-  //谢邀 右边的Tips
-  o.endorsement && (o.endorsement = o.endorsement.filter((e) => (delete e.za, e.background_color?.group !== "MapHighlight")));
-}
+// Generated from modules/youtube/src/ and assets/; run npm run build --workspace youtube.
+(() => {
+  const ON_THE_GO_BUNDLE_TEMPLATE = "on_the_go_controls.eml-fe|f87c8ecdb154dadd";
+  const ON_THE_GO_RESOURCES_BASE64 =
+    "CteBAdqBiO8Fz4EBCj5lbmdhZ2VtZW50X3BhbmVsX2xhcmdlX3BsYXllcl9jb250cm9scy5lbWwtZmV8ZWFhNmUwNWM5MmU2ZWU3OBKJgQGyx86HBYGBARLzgAEKBAgGEAkKBAgHEAUKBAgKEAgKBAgYEA4KBAgZEAIKBAgfEA4KBAggEA4KBAgoEA4KBAgtEA4KBAgwEA4KBAgxEA4KBAgyEA4KBAg0EA4KBAg6EA4KBAg/EA4KBAhMEA4KBAhREA4KBAhUEA4KBAhVEA4KBAhZEA4SBAgBGAESiGIIAhgCIoFiGv5hChEIARINGgsKCQjEyOFMEgIaAAofCAISGxoZChcI65i9UBIQGg4KDAgHEggILTIECgIIAwrHYQgDEsJhWr9hCAESumEat2EKEQgBEg0aCwoJCKeU3EsSAhoACoEBCAISfRp7CnkIhIu9UBJyGnAKDAgKEggIMDIECgIIAQoMCAsSCAgxMgQKAggFCgwIDBIICDIyBAoCCAQKEAgCEgwaCgoICAESBBICCBAKDAgTEggINDIECgIIAQokCAkSIBoeChwIBxIYGhYKFAgBEhASDggEEgIIBBICCAESAggECp1gCAMSmGBalWAIARK6FiK3Fgq0FgoKUggIARIEEgIIFRKlFhqiFgoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBArdFQgDEtgVWtUVCAES0BUazRUKtREIARKwERqtEQqqEQi5lNxLEqIRGp8RCpwRCAESlxEalBEKDAgCEggIOjIECgIIAgqzCQgBEq4JIqsJCjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIARICCDMSEBIOCAYSAggBEgIIMxICCAES6gha5wgIARLiCCLfCArmBwrMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMIgwMSlAEikQEKjgEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIqGigKJggGEiIaIAoeCOoHEhkaFwoVCAESERoPCg0IARIJCCgyBQoDCIMDEnQacgpwCAMSbBpqChAIAhIMEgoIBhICCAESAggCCiIIAxIeIhwKFAoMEgoIARICCAQSAggLEgQSAggIEgQSAggLCjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAArNBwgDEsgHGsUHCsIHCPmj3EkSugcatwcKtAcIBhKvByKsBwqpBwr+Blr7BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAESAggzEswGWskGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIlUiMIARIfSh0IARIICAcyBAoCCAAaD1INCAISCQgoMgUKAwiDAxImGiQKIggBEh4iHAoUCgwSCggBEgIIBBICCAsSBBICCAgSBBICCAsKkgQIAhKNBBqKBApcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKzQEIuZe9UBLFARrCAQq/AQgBEroBIrcBCrQBCgwSCggBEgIIBBICCAsSowEaoAEKnQEI4KqfURKVARqSAQqPAQgBEooBWocBCAESdSJzCnEKLhIsCAESAggDEgIIARINGgsIBzIHCgUI/5zcexICCAESDRoLCAcyBwoFCJuNpXMSPxo9CjsIm42lcxI0GjIKDAgBEggITDIECgIIAQoQCAMSDBIKCAYSAggBEgIIBgoQCAISDBIKCAYSAggBEgIICBIMEgoIBhICCAESAggECj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCggIAhIEEgIIAwoMCAMSCAgKMgQKAggACggIARIEEgIICgp9COuYvVASdhp0CkAIBRI8IjoKHgoMEgoIARICCAQSAggLEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHChAIARIMEgoIBhICCAESAggFChAIBBIMEgoIBhICCAESAggRCgwIBhIICAoyBAoCCAEKGwiWkelQEhQaEgoQCAESDBIKCAYSAggBEgIICBLfFSLcFQrZFQoKUggIARIEEgIIFRLKFRrHFQoRCAESDRoLCgkIp5TcSxICGgAKLQgCEikaJwolCISLvVASHhocCgwIChIICDAyBAoCCAMKDAgMEggIMjIECgIIBAqCFQgDEv0UWvoUCAES9RQa8hQK6hAIARLlEBriEArfEAi5lNxLEtcQGtQQCtEQCAESzBAayRAKDAgCEggIOjIECgIIAgqHCQgBEoIJIv8ICjwKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggGEgIIAhICCDMSEBIOCAYSAggCEgIIMxICCAESvghauwgIARK2CCKzCArcBwrHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEo8BIowBCokBCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSJRojCiEIBhIdGhsKGQjqBxIUGhIKEAgBEgwaCgoICAESBBICCBkSUhpQCk4IAxJKGkgKCAgCEgQSAggYCggIAxIEEgIICAoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKrgcIAxKpBxqmBwqjBwj5o9xJEpsHGpgHCpUHCAYSkAcijQcKigcK+QZa9gYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggCEgIIMxLHBlrEBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISIFIeCAESGkoYCAESCAgHMgQKAggAGgpSCAgCEgQSAggZEgwaCgoICAESBBICCAgKggQIAhL9Axr6AwpcCISLvVASVRpTChgIAhIUGhIKEAgBEgxSCggFEgYIBxICCAMKGAgDEhQaEgoQCAESDFIKCAUSBggHEgIIAwoPCA4SCwgZMgcKBQ0AAAAACgwIEBIICDIyBAoCCAIKyQEIuZe9UBLBARq+AQq7AQgBErYBIrMBCrABCggICjIECgIIARKjARqgAQqdAQjgqp9REpUBGpIBCo8BCAESigFahwEIARJ1InMKcQouEiwIARICCAMSAggBEg0aCwgHMgcKBQj/nNx7EgIIARINGgsIBzIHCgUIm42lcxI/Gj0KOwibjaVzEjQaMgoMCAESCAhMMgQKAggBChAIAxIMEgoIBhICCAISAggGChAIAhIMEgoIBhICCAISAggIEgwSCggGEgIIAhICCAQKPgiVl71QEjcaNQozCAYSLxotCisI3KCKWhIkGiIKCAgCEgQSAggDCgwIAxIICAoyBAoCCAAKCAgBEgQSAggKCnEI65i9UBJqGmgKPAgFEjgiNgoaCggICjIECgIIARIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoICAESBBICCBYKEAgEEgwSCggGEgIIAhICCBEKDAgGEggICjIECgIIAQobCJaR6VASFBoSChAIARIMEgoIBhICCAISAggIEtIHGs8HChEIARINGgsKCQinlNxLEgIaAApfCAISWxpZClcIhIu9UBJQGk4KDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECgwICxIICDEyBAoCCAMKEAgDEgwaCgoICAESBBICCBIKEAgCEgwaCgoICAESBBICCBIK2AYIAxLTBlrQBggBEtcDItQDCtEDCgQSAggHEsgDGsUDChEIARINGgsKCQinlNxLEgIaAAqvAwgCEqoDGqcDCjsIhIu9UBI0GjIKDAgREggIVDIECgIIAgoQCAMSDBoKCggIARIEEgIIDgoQCAISDBoKCggIARIEEgIIDgrnAgiVl71QEt8CGtwCCggIBRIEEgIIDwrPAggBEsoCIscCCrABChpKGAgBEgoIVRIGCAQSAggGGggIVTIECgIIAhKRASKOAQpECihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBBICCAcSAghsEhgSFggEEgIIBxICCGwSChoICAcyBAoCCC8SRiJECjQKJFIiCAESHkocCAESCAgHMgQKAggAGg5SDAgCEggSBggEEgIIBxIMEgoIBBICCAcSAggvEgwSCggEEgIIARICCDcSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggqEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIKhIMEgoIBBICCAESAghJEvECGu4CCrABCAESqwEaqAEKpQEIoLrkpQESnAEamQEKEAgDEgwSCggBEgIIBBICCAcKKwgEEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAEKKwgFEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAIKKwgGEicaJQojCNaV6VASHBoaChgImtiVnAESEBoOCgwIARIICFkyBAoCCAcKuAEIAhKzARqwAQotCISLvVASJhokChAIAxIMGgoKCAgBEgQSAggMChAIAhIMGgoKCAgBEgQSAggMCj4IlZe9UBI3GjUKMwgGEi8aLQorCNygiloSJBoiCgwIAxIICAoyBAoCCAAKCAgCEgQSAggNCggIARIEEgIICgo/COuYvVASOBo2ChIIBRIOWgwIARIICFEyBAoCCAIKDAgGEggICjIECgIIAQoICAESBBICCBMKCAgEEgQSAggUEt8VItwVCtkVCgpSCAgBEgQSAggVEsoVGscVChEIARINGgsKCQinlNxLEgIaAAotCAISKRonCiUIhIu9UBIeGhwKDAgKEggIMDIECgIIAwoMCAwSCAgyMgQKAggECoIVCAMS/RRa+hQIARL1FBryFArqEAgBEuUQGuIQCt8QCLmU3EsS1xAa1BAK0RAIARLMEBrJEAoMCAISCAg6MgQKAggCCocJCAESggki/wgKPAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggDEgIIMxIQEg4IBhICCAMSAggzEgIIARK+CFq7CAgBErYIIrMICtwHCscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSjwEijAEKiQEKYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIlGiMKIQgGEh0aGwoZCOoHEhQaEgoQCAESDBoKCggIARIEEgIIGxJSGlAKTggDEkoaSAoICAISBBICCBoKCAgDEgQSAggICjIIARIuIiwKKgoeUhwIARIYShYIARIICAYyBAoCCgAaCAgGMgQKAgoAEggIBjIECgIKAAquBwgDEqkHGqYHCqMHCPmj3EkSmwcamAcKlQcIBhKQByKNBwqKBwr5Blr2BggDEihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAMSAggzEscGWsQGCAISnQZamgYIAhKBAVp/CAISYFpeCAISLBIqCAESAggDEgIIARIOGgwIBzIICgYIo9OfjgISAggBEgoaCAgHMgQKAggGEiwSKggBEgIIAxICCAESDRoLCAcyBwoFCJ7Yv0YSAggBEgsaCQgHMgUKAwjqBxIZEhcIARICCAcSBgiIl+GnARICCAESAwiKAhKRBVqOBQgDEs4EWssECAMSiwRaiAQIAxLIA1rFAwgDEoUDWoIDCAMSwgJavwIIAxL/AVr8AQgDErwBWrkBCAMSelp4CAMSOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIARIZEhcIARICCAcSBgiIl+GnARICCAESAwimAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggCEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKkCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAMSGRIXCAESAggHEgYIiJfhpwESAggBEgMIqgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBBIZEhcIARICCAcSBgiIl+GnARICCAESAwizAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggFEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL0CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAYSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvwISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBxIZEhcIARICCAcSBgiIl+GnARICCAESAwjEAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggIEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMUCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAkSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIChIZEhcIARICCAcSBgiIl+GnARICCAESAwjhAhIgUh4IARIaShgIARIICAcyBAoCCAAaClIICAISBBICCBsSDBoKCggIARIEEgIICAqCBAgCEv0DGvoDClwIhIu9UBJVGlMKGAgCEhQaEgoQCAESDFIKCAUSBggHEgIIAwoYCAMSFBoSChAIARIMUgoIBRIGCAcSAggDCg8IDhILCBkyBwoFDQAAAAAKDAgQEggIMjIECgIIAgrJAQi5l71QEsEBGr4BCrsBCAEStgEiswEKsAEKCAgKMgQKAggBEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIAxICCAYKEAgCEgwSCggGEgIIAxICCAgSDBIKCAYSAggDEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKcQjrmL1QEmoaaAo8CAUSOCI2ChoKCAgKMgQKAggBEg5aDAgBEggIUTIECgIIAhIYWhYIARIICFEyBAoCCAISCAhRMgQKAggHCggIARIEEgIIFwoQCAQSDBIKCAYSAggDEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIAxICCAgSuhYitxYKtBYKClIICAESBBICCBUSpRYaohYKEQgBEg0aCwoJCKeU3EsSAhoACi0IAhIpGicKJQiEi71QEh4aHAoMCAoSCAgwMgQKAggDCgwIDBIICDIyBAoCCAQK3RUIAxLYFVrVFQgBEtAVGs0VCrURCAESsBEarREKqhEIuZTcSxKiERqfEQqcEQgBEpcRGpQRCgwIAhIICDoyBAoCCAIKswkIARKuCSKrCQo8CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIBhICCAQSAggzEhASDggGEgIIBBICCDMSAggBEuoIWucICAES4ggi3wgK5gcKzAZayQYIAhKdBlqaBggCEoEBWn8IAhJgWl4IAhIsEioIARICCAMSAggBEg4aDAgHMggKBgij05+OAhICCAESChoICAcyBAoCCAYSLBIqCAESAggDEgIIARINGgsIBzIHCgUInti/RhICCAESCxoJCAcyBQoDCOoHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCIoCEpEFWo4FCAMSzgRaywQIAxKLBFqIBAgDEsgDWsUDCAMShQNaggMIAxLCAlq/AggDEv8BWvwBCAMSvAFauQEIAxJ6WngIAxI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggBEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAISGRIXCAESAggHEgYIiJfhpwESAggBEgMIqQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAxIZEhcIARICCAcSBgiIl+GnARICCAESAwiqAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggEEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCLMCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAUSGRIXCAESAggHEgYIiJfhpwESAggBEgMIvQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBhIZEhcIARICCAcSBgiIl+GnARICCAESAwi/AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggHEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMQCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAgSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxQISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICRIZEhcIARICCAcSBgiIl+GnARICCAESAwjGAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggKEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCOECEiVSIwgBEh9KHQgBEggIBzIECgIIABoPUg0IAhIJCCgyBQoDCPMCEpQBIpEBCo4BCmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSKhooCiYIBhIiGiAKHgjqBxIZGhcKFQgBEhEaDwoNCAESCQgoMgUKAwjzAhJ0GnIKcAgDEmwaagoQCAISDBIKCAYSAggEEgIIAgoiCAMSHiIcChQKDBIKCAESAggEEgIIChIEEgIICBIEEgIICwoyCAESLiIsCioKHlIcCAESGEoWCAESCAgGMgQKAgoAGggIBjIECgIKABIICAYyBAoCCgAKzQcIAxLIBxrFBwrCBwj5o9xJEroHGrcHCrQHCAYSrwcirAcKqQcK/gZa+wYIAxIoUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAYSAggEEgIIMxLMBlrJBggCEp0GWpoGCAISgQFafwgCEmBaXggCEiwSKggBEgIIAxICCAESDhoMCAcyCAoGCKPTn44CEgIIARIKGggIBzIECgIIBhIsEioIARICCAMSAggBEg0aCwgHMgcKBQie2L9GEgIIARILGgkIBzIFCgMI6gcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIigISkQVajgUIAxLOBFrLBAgDEosEWogECAMSyANaxQMIAxKFA1qCAwgDEsICWr8CCAMS/wFa/AEIAxK8AVq5AQgDEnpaeAgDEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAESGRIXCAESAggHEgYIiJfhpwESAggBEgMIpgISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIAhIZEhcIARICCAcSBgiIl+GnARICCAESAwipAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggDEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCKoCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAQSGRIXCAESAggHEgYIiJfhpwESAggBEgMIswISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIIBRIZEhcIARICCAcSBgiIl+GnARICCAESAwi9AhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggGEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCL8CEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAcSGRIXCAESAggHEgYIiJfhpwESAggBEgMIxAISOVo3CAISGEoWCAESCAg/MgQKAggDGggIPzIECgIICBIZEhcIARICCAcSBgiIl+GnARICCAESAwjFAhI5WjcIAhIYShYIARIICD8yBAoCCAMaCAg/MgQKAggJEhkSFwgBEgIIBxIGCIiX4acBEgIIARIDCMYCEjlaNwgCEhhKFggBEggIPzIECgIIAxoICD8yBAoCCAoSGRIXCAESAggHEgYIiJfhpwESAggBEgMI4QISJVIjCAESH0odCAESCAgHMgQKAggAGg9SDQgCEgkIKDIFCgMI8wISJhokCiIIARIeIhwKFAoMEgoIARICCAQSAggKEgQSAggIEgQSAggLCpIECAISjQQaigQKXAiEi71QElUaUwoYCAISFBoSChAIARIMUgoIBRIGCAcSAggDChgIAxIUGhIKEAgBEgxSCggFEgYIBxICCAMKDwgOEgsIGTIHCgUNAAAAAAoMCBASCAgyMgQKAggCCs0BCLmXvVASxQEawgEKvwEIARK6ASK3AQq0AQoMEgoIARICCAQSAggKEqMBGqABCp0BCOCqn1ESlQEakgEKjwEIARKKAVqHAQgBEnUicwpxCi4SLAgBEgIIAxICCAESDRoLCAcyBwoFCP+c3HsSAggBEg0aCwgHMgcKBQibjaVzEj8aPQo7CJuNpXMSNBoyCgwIARIICEwyBAoCCAEKEAgDEgwSCggGEgIIBBICCAYKEAgCEgwSCggGEgIIBBICCAgSDBIKCAYSAggEEgIIBAo+CJWXvVASNxo1CjMIBhIvGi0KKwjcoIpaEiQaIgoICAISBBICCAMKDAgDEggICjIECgIIAAoICAESBBICCAoKfQjrmL1QEnYadApACAUSPCI6Ch4KDBIKCAESAggEEgIIChIOWgwIARIICFEyBAoCCAISGFoWCAESCAhRMgQKAggCEggIUTIECgIIBwoQCAESDBIKCAYSAggEEgIIBQoQCAQSDBIKCAYSAggEEgIIEQoMCAYSCAgKMgQKAggBChsIlpHpUBIUGhIKEAgBEgwSCggGEgIIBBICCAgSEAgDEAcYBCIICAcyBAoCCCQSVAgEGAQiTiJMCkAKLFIqCAESJkokCAESCAgHMgQKAggAGhZSFAgCEhASDggBEgIIBxIGCMul76cBEhASDggBEgIIBxIGCMul76cBEggSBggBEgIIAhIsCAUQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAkSnAIIBhgEIpUCIpICCoUCCiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUS3AEa2QEKIwgBEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIARIGCP/C7NsBCiMIAhIfUh0IBBIZEhcIARICCAUSAwiZEhICCAISBgj/wuzbAQojCAMSH1IdCAQSGRIXCAESAggFEgMImRISAggDEgYI/8Ls2wEKIwgEEh9SHQgEEhkSFwgBEgIIBRIDCJkSEgIIBBIGCP/C7NsBChUIBRIREg8IARICCAUSAwiZEhICCAUKFQgGEhESDwgBEgIIBRIDCJkSEgIIBgoVCAcSERIPCAESAggFEgMImRISAggHEggSBggBEgIIARIsCAcQChgEIiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIARICCAUSmAEICBgEIpEBIo4BCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIIBxICCGwSGBIWCAQSAggHEgIIbBIKGggIBzIECgIIRhJGIkQKNAokUiIIARIeShwIARIICAcyBAoCCAAaDlIMCAISCBIGCAQSAggHEgwSCggEEgIIBxICCEYSDBIKCAQSAggBEgIITxIrCAkQChgEIiNKIQgBEhMIGBIPCAESAggHEgMI7wcSAggBGggIGDIECgIIHRKnAQgKGAQioAEinQEKmgEKBBICCAkSkQEijgEKRAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAQSAggHEgIIbBIYEhYIBBICCAcSAghsEgoaCAgHMgQKAggBEkYiRAo0CiRSIggBEh5KHAgBEggIBzIECgIIABoOUgwIAhIIEgYIBBICCAcSDBIKCAQSAggHEgIIARIMEgoIBBICCAESAghWEhIICxgEIgwSCggEEgIIARICCA4SkgEIDBAZGAQiiQEihgEKEwoEEgIIBxILCBkyBwoFDQAAMEISbyJtCl4KBBICCAUSViJUCkQKKFImCAESIkogCAESCAgHMgQKAggAGhJSEAgCEgwSCggEEgIICRICCCYSGBIWCAQSAggJEgIIJhIKGggIBzIECgIIAhIMEgoIBBICCAkSAggCEgsIGTIHCgUNAABgQhImCA0QBxgEIh4iHAoQCgQSAggHEggIBzIECgIIJBIICAcyBAoCCCwSEwgOEBkYBCILCBkyBwoFDQAAkEISEwgPEBkYBCILCBkyBwoFDQAAEEISEwgQEBkYBCILCBkyBwoFDQAAtEISHwgREAoYBCIXEhUIARICCAcSAwj+BxICCB8SBAjp0x0SJAgSEBkYBCIcIhoKGAoQWg4IAhIEEgIIERIEEgIIBxIEEgIIDhLHAQgTEAYYBCK+ASK7AQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAISCBIGCAYSAggGCioKHkocCAESDggfEgoIARICCAQSAggHGggIHzIECgIIAxIIEgYIBhICCAUKKgoeShwIARIOCB8SCggBEgIIBBICCAcaCAgfMgQKAggHEggSBggGEgIIBQoqCh5KHAgBEg4IHxIKCAESAggEEgIIBxoICB8yBAoCCAYSCBIGCAYSAggHEgkIBjIFCgMKASASMggUEAYYBCIqCAYyJgokCiJpZC5wbGF5ZXJfY29udHJvbHMucGxheWJhY2suYnV0dG9uEhQIFRAKGAQiDBIKCAESAggEEgIIHhJSCBYQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggREgwSCggBEgIIBBICCBESDBIKCAYSAggCEgIIBRJSCBcQBhgEIkoiSAo4CihSJggBEiJKIAgBEggIBzIECgIIABoSUhAIAhIMEgoIARICCAQSAggSEgwSCggBEgIIBBICCBISDBIKCAYSAggDEgIIBRL0AggYEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI2AMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJcBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjZAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI2gMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCNsDCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjcAxINEgsIBBICCAMSAwiXARLHBQgZECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwipAxIJCCgyBQoDCKkDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKEDEgkIKDIFCgMIoQMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIowMSCQgoMgUKAwijAwpgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwilAxIJCCgyBQoDCKUDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBRI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKcDEgkIKDIFCgMIpwMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggGEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIqwMSCQgoMgUKAwirAwo6Ci0SKwgBEgIIAxICCAESDhoMCAcyCAoGCIuX4OMCEgIIARILGgkIBzIFCgMIoQMSCQgoMgUKAwihAxL0AggaEAYYBCLrAiLoAgrWAgooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxKpAiKmAgovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESDRILCAQSAggDEgMI3QMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggCEg0SCwgEEgIIAxIDCJgBCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAxINEgsIBBICCAMSAwjeAwovCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAQSDRILCAQSAggDEgMI3wMKLwoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggFEg0SCwgEEgIIAxIDCOADCi8KHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIBhINEgsIBBICCAMSAwjhAxINEgsIBBICCAMSAwiYARLHBQgbECgYBCK+BSK7BQr8BAooUiYIARIiSiAIARIICAcyBAoCCAAaElIQCAISDBIKCAESAggEEgIIDxLPBCLMBApgCh5KHAgBEg4IIBIKCAESAggEEgIIDxoICCAyBAoCCAESPiI8CjoKLRIrCAESAggDEgIIARIOGgwIBzIICgYIi5fg4wISAggBEgsaCQgHMgUKAwiqAxIJCCgyBQoDCKoDCmAKHkocCAESDgggEgoIARICCAQSAggPGggIIDIECgIIAhI+IjwKOgotEisIARICCAMSAggBEg4aDAgHMggKBgiLl+DjAhICCAESCxoJCAcyBQoDCKIDEgkIKDIFCgMIogMKYAoeShwIARIOCCASCggBEgIIBBICCA8aCAggMgQKAggDEj4iPAo6Ci0SKwgBEgIIAxICCAESDhoMCAcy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YrECEqMCGqACChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECsMBCAUSvgEauwEKqgEIBRKlASKiAQpMCixSKggBEiZKJAgBEggIGDIECgIIABoWUhQIAhIQEg4IARICCAQSAggHEgIIbBIcEhoIARICCAQSAggHEgIIbBIKGggIGDIECgIIRhJSIlAKPAooUiYIARIiSiAIARIICBgyBAoCCAAaElIQCAISDBIKCAESAggEEgIIBxIQEg4IARICCAQSAggHEgIIRhIQEg4IARICCAQSAggBEgIITwoMCAESCAglMgQKAggAKJaakduv9ezy3AES3AIq2QIISBIMEgoIAxICCAESAggFGsICYr8CErECGq4CChEIARINEgsIARICCAMSAwjyBwoRCAISDRILCAESAggDEgMI7wcKDAgDEggSBggBEgIIBgoICAQSBBICCDAKDAgGEggIVTIECgIIQQoMCAcSCBIGCAESAggECtEBCAUSzAEayQEKDAgBEggSBghIEgIIAQoMCAISCBIGCEgSAggCCqoBCAUSpQEiogEKTAosUioIARImSiQIARIICBgyBAoCCAAaFlIUCAISEBIOCAESAggEEgIIBxICCGwSHBIaCAESAggEEgIIBxICCGwSChoICBgyBAoCCAYSUiJQCjwKKFImCAESIkogCAESCAgYMgQKAggAGhJSEAgCEgwSCggBEgIIBBICCAcSEBIOCAESAggEEgIIBxICCAYSEBIOCAESAggEEgIIARICCDgolpqR26/17PLcASBJKEoKFAgFEhAaDgoMCAMSCAhpMgQKAggFKMqn+8eRyseEOQoiCAISHiIcChAKBBICCAoSCAglMgQKAggDEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAMKDAgQEggISTIECgIIAhK8Axq5AwrrAggBEuYCGuMCCuACCNyU3EsS2AIa1QIKxAIIARK/AmK8AhKuAhqrAgoRCAESDRILCAESAggDEgMI8gcKEQgCEg0SCwgBEgIIAxIDCO8HCgwIAxIIEgYIARICCAYKDAgEEggSBggDEgIIAgqqAQgFEqUBIqIBCkwKLFIqCAESJkokCAESCAgYMgQKAggAGhZSFAgCEhASDggBEgIIBBICCAcSAghsEhwSGggBEgIIBBICCAcSAghsEgoaCAgYMgQKAghIElIiUAo8CihSJggBEiJKIAgBEggIGDIECgIIABoSUhAIAhIMEgoIARICCAQSAggHEhASDggBEgIIBBICCAcSAghIEhASDggBEgIIBBICCAESAghOCggIBxIEEgIIMQoMCAgSCAhVMgQKAggZCgwICRIIEgYIARICCAQKFAgGEhAaDgoMCAMSCAhpMgQKAggFKNiMkrnOnfLviQEKDAgCEggIJTIECgIIAQpJCAISRRpDCkEIhIu9UBI6GjgKKAgIEiQaIgogCAESHBoaChgIARIUEhIIARICCAQSAggEEgIIARICCAEKDAgQEggISTIECgIIAhLQDSLNDQrKDQoQWg4IAxIEEgIIGxIEEgIIHBK1DRqyDQoRCAESDRoLCgkIp5TcSxICGgAKcAgCEmwaagpoCISLvVASYRpfCgwIChIICEYyBAoCCAEKDAgQEggISTIECgIIBApBCAgSPRo7CjkIARI1GjMKMQgBEi0iKwoTCgQSAggaEgsIHzIHCgUNAAAAABIUEhIIARICCAQSAggEEgIIARICCAMKqgwIAxKlDFqiDAgBEo0GIooGCocGCgQSAggbEv4FGvsFCssFCAESxgUawwUKwAUIua29UBK4BRq1BQo8CAMSOBo2CjQIspmEUhItGisKKQgBEiUIBjIhCh8KHWJhZGdlLmVtbC1mZXw1MjkxY2ZlYWJjZTM4YjJmCi0IBRIpGicKJQjH9N1cEh4aHAoMCAcSCBIGCAMSAggPCgwIBBIIEgYIARICCAMKxQQIBhLABBq9BAqrAgj3wvBZEqMCGqACCg8IAhILCBgyBwoFCMf03VwKjAIIARKHAjqEAgqIASKFAQqCAQooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABJWGlQKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAxIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKDQgEEgkIgQEyBAoCCAEKDQgGEgkIggEyBAoCCAEKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggFChAIAxIMOgoKCAgYMgQKAggFCg0IBhIJCIIBMgQKAggCCo8BCJX+m7gBEoYBGoMBCg8IAhILCBgyBwoFCMf03VwKcAgBEmw6agpoImYKZAooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMe0vuABGggIGDIECgIIABI4GjYKFAgBEhASDggBEgIIAxIGCMe0vuABCh4IAhIaOhgKCAgYMgQKAggECgwIGDIICgYIy6XvpwEKewiW/pu4ARJzGnEKDwgCEgsIGDIHCgUIx/TdXApeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIIBQorCAISJxolCiMIhIu9UBIcGhoKGAgJEhQaEgoQCAcSDBoKCggIARIEEgIIHRKNBiKKBgqHBgoEEgIIHBL+BRr7BQrLBQgBEsYFGsMFCsAFCLmtvVASuAUatQUKPAgDEjgaNgo0CLKZhFISLRorCikIARIlCAYyIQofCh1iYWRnZS5lbWwtZmV8NTI5MWNmZWFiY2UzOGIyZgotCAUSKRonCiUIx/TdXBIeGhwKDAgHEggSBggDEgIIEAoMCAQSCBIGCAESAggDCsUECAYSwAQavQQKqwII98LwWRKjAhqgAgoPCAISCwgYMgcKBQjH9N1cCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIIBQoQCAMSDDoKCggIGDIECgIIBQoNCAYSCQiCATIECgIIAgqPAQiV/pu4ARKGARqDAQoPCAISCwgYMgcKBQjH9N1cCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBAoMCBgyCAoGCMul76cBCnsIlv6buAEScxpxCg8IAhILCBgyBwoFCMf03VwKXggBEloiWApWCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEioaKAoUCAESEBIOCAESAggDEgYIwuKu9gEKEAgCEgw6CgoICBgyBAoCCAUKKwgCEicaJQojCISLvVASHBoaChgICRIUGhIKEAgHEgwaCgoICAESBBICCB0Sjg4iiw4KiA4KBBICCBAS/w0a/A0KEQgBEg0aCwoJCKeU3EsSAhoACiIIAhIeGhwKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/CsINCAMSvQ1aug0IARKZAxqWAwoRCAESDRoLCgkIp5TcSxICGgAKygEIAhLFARrCAQqmAQiEi71QEp4BGpsBCgwIChIICEYyBAoCCAMKDAgMEggISTIECgIIBAolCAMSIRofCg8IARILCB8yBwoFDQAAgD8KDAgCEggISjIECgIIAgoQCAISDBoKCggIARIEEgIIEwpECAkSQBo+CjwIARI4GjYKNAgBEjAiLgosCiRSIggBEh5KHAgBEggIGDIECgIIABoOUgwIAhIIEgYIAxICCAgSBBICCBIKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACrMBCAMSrgFaqwEIARKmARqjAQpVCAESURpPCk0InKzQ+AESRRpDCkEIARI9IjsKOQosEioIARICCAYSAggBEg4aDAgYMggKBgjijtGxAhICCAESChoICBgyBAoCCAESCQiJATIECgIIAQpKCAISRhpECkIIhIu9UBI7GjkKEAgCEgwaCgoICAESBBICCBEKJQgDEiEaHwoPCAESCwgfMgcKBQ0AAIA/CgwIAhIICEoyBAoCCAISmQoilgoKkwoKJFIiCAESHkocCAESCAgYMgQKAggAGg5SDAgCEggSBggDEgIICBLqCRrnCQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIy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iAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCMiPqfUBCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIIBwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCMiPqfUBCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggDCjsIAhI3GjUKGgiEi71QEhMaEQoPCA0SCwgfMgcKBQ0AAIA/ChcIlZe9UBIQGg4KDAgHEggIETIECgIIABKlLxqiLwoRCAESDRoLCgkIp5TcSxICGgAKlwEIAhKSARqPAQp0CISLvVASbRprCgwIChIICEYyBAoCCAEKDAgLEggIRzIECgIIBQoMCAwSCAhJMgQKAggCCg0IExIJCJEBMgQKAggBCg8IDRILCB8yBwoFDQAAgD4KHwgJEhsaGQoXCAcSExoRCg8IARILCB8yBwoFDQAAwEEKFwjrmL1QEhAaDgoMCAYSCAgRMgQKAggACvItCAMS7S1a6i0IARKZByKWBwqTBwokUiIIARIeShwIARIICBgyBAoCCAAaDlIMCAISCBIGCAMSAggNEuoGGucGChEIARINGgsKCQinlNxLEgIaAApVCAISURpPCk0IhIu9UBJGGkQKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCB8KEAgCEgwaCgoICAESBBICCB8KDAgMEggISTIECgIIBAr6BQgDEvUFWvIFCAES7QUa6gUK5wUIARLiBRrfBQrcBQi5rb1QEtQFGtEFCkYIAxJCGkAKPgiymYRSEjcaNQozCAESLwgGMisKKQonZG93bmxvYWRfYnV0dG9uLmVtbC1mZXwxMzUyNjFhZDcwMjU4NDM5CjwIBRI4GjYKNAjEosiCARIsGioKDAgKEggSBggDEgIIDQoMCAMSCBIGCAESAggECgwIBhIIEgYIARICCAMKyAQIBhLDBBrABAqsAgj3wvBZEqQCGqECChAIAhIMCBgyCAoGCMSiyIIBCowCCAEShwI6hAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIIBgoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCncidQpzCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIwuKu9gEaCAgYMgQKAggAEkcaRQoUCAESEBIOCAESAggDEgYIwuKu9gEKDAgCEggIGDIECgIICQoQCAMSDDoKCggIGDIECgIICQoNCAYSCQiCATIECgIIAgqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgjEosiCAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAYKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgjEosiCAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICRKvCRqsCQrRBwgBEswHGskHCsYHCLmtvVASvgcauwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKdggFEnIacApuCLr3oK0BEmYaZAoQCAUSDBoKCggIEBIEEgIIQgo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAESCBIGCAESAggECgwICxIIEgYIARICCAMK9QUIBhLwBRrtBQrZAwj3wvBZEtEDGs4DChAIAhIMCBgyCAoGCLr3oK0BCrkDCAEStAM6sQMKqgEipwEKpAEKSEpGCAYSOAgYUjQIAxIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5GggIGDIECgIIABJYGlYKNAgBEjAIBjIsCioKKG9uX3RoZV9nb19jb250cm9sc19lbmFibGVtZW50X2VudGl0eV9rZXkKDAgCEggIGDIECgIIBgoQCAMSDDoKCggIGDIECgIIBgp3InUKcwooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABJHGkUKFAgBEhASDggBEgIIAxIGCMLirvYBCgwIAhIICBgyBAoCCAgKEAgDEgw6CgoICBgyBAoCCAgKDQgGEgkIggEyBAoCCAIKiAEihQEKggEKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASVhpUChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAMSGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCg0IBBIJCIEBMgQKAggBCg0IBhIJCIIBMgQKAggBCpABCJX+m7gBEocBGoQBChAIAhIMCBgyCAoGCLr3oK0BCnAIARJsOmoKaCJmCmQKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjHtL7gARoICBgyBAoCCAASOBo2ChQIARIQEg4IARICCAMSBgjHtL7gAQoeCAISGjoYCggIGDIECgIICwoMCBgyCAoGCMul76cBCnwIlv6buAESdBpyChAIAhIMCBgyCAoGCLr3oK0BCl4IARJaIlgKVgooSiYIBhIYCBhSFAgDEhASDggBEgIIAxIGCMLirvYBGggIGDIECgIIABIqGigKFAgBEhASDggBEgIIAxIGCMLirvYBChAIAhIMOgoKCAgYMgQKAggICjUIBBIxCAYyLQorCilhdWRpb190b2dnbGVfb25seV92aWRlb19hY3Rpb25fYnV0dG9uX2tleQqeAQgCEpkBGpYBCkkIhIu9UBJCGkAKCAgOEgQSAghFChAIBBIMGgoKCAgBEgQSAghGChAIAxIMGgoKCAgBEgQSAghHChAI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ZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAotCAQSKQgGMiUKIwohdmFyaXNwZWVkX3ZpZGVvX2FjdGlvbl9idXR0b25fa2V5CrIBCAISrQEaqgEKSQiEi71QEkIaQAoICA4SBBICCEUKEAgEEgwaCgoICAESBBICCEYKEAgDEgwaCgoICAESBBICCEcKEAgCEgwaCgoICAESBBICCB4KXQiVl71QElYaVApSCAYSThpMCkoIkKzckgESQhpACjQIARIwUi4IARIqSigIARIICBgyBAoCCAAaGlIYCAISFBISCAMSAggJEgYI/8Ls2wESAggECggIAxIEEgIIIBK7CRq4CQrVBwgBEtAHGs0HCsoHCLmtvVASwgcavwcKSQgDEkUaQwpBCLKZhFISOho4CjYIARIyCAYyLgosCip2aWRlb19hY3Rpb25fYnV0dG9uLmVtbC1mZXxhOTZlY2NiNjc4NmVhMzMKeggFEnYadApyCLr3oK0BEmoaaAoUCAUSEBoOCgwIEBIIEgYIAxICCAcKDAgBEggSBggBEgIIBAo0CAcSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleQoMCAsSCBIGCAESAggDCvUFCAYS8AUa7QUK2QMI98LwWRLRAxrOAwoQCAISDAgYMggKBgi696CtAQq5AwgBErQDOrEDCqoBIqcBCqQBCkhKRggGEjgIGFI0CAMSMAgGMiwKKgoob25fdGhlX2dvX2NvbnRyb2xzX2VuYWJsZW1lbnRfZW50aXR5X2tleRoICBgyBAoCCAASWBpWCjQIARIwCAYyLAoqCihvbl90aGVfZ29fY29udHJvbHNfZW5hYmxlbWVudF9lbnRpdHlfa2V5CgwIAhIICBgyBAoCCAYKEAgDEgw6CgoICBgyBAoCCAYKdyJ1CnMKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASRxpFChQIARIQEg4IARICCAMSBgjC4q72AQoMCAISCAgYMgQKAggIChAIAxIMOgoKCAgYMgQKAggICg0IBhIJCIIBMgQKAggCCogBIoUBCoIBCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAElYaVAoUCAESEBIOCAESAggDEgYIx7S+4AEKHggDEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQoNCAQSCQiBATIECgIIAQoNCAYSCQiCATIECgIIAQqQAQiV/pu4ARKHARqEAQoQCAISDAgYMggKBgi696CtAQpwCAESbDpqCmgiZgpkCihKJggGEhgIGFIUCAMSEBIOCAESAggDEgYIx7S+4AEaCAgYMgQKAggAEjgaNgoUCAESEBIOCAESAggDEgYIx7S+4AEKHggCEho6GAoICBgyBAoCCAsKDAgYMggKBgjLpe+nAQp8CJb+m7gBEnQacgoQCAISDAgYMggKBgi696CtAQpeCAESWiJYClYKKEomCAYSGAgYUhQIAxIQEg4IARICCAMSBgjC4q72ARoICBgyBAoCCAASKhooChQIARIQEg4IARICCAMSBgjC4q72AQoQCAISDDoKCggIGDIECgIICAopCAQSJQgGMiEKHwodcXVldWVfdmlkZW9fYWN0aW9uX2J1dHRvbl9rZXkKsgEIAhKtARqqAQpJCISLvVASQhpACggIDhIEEgIIRQoQCAQSDBoKCggIARIEEgIIRgoQCAMSDBoKCggIARIEEgIIRwoQCAISDBoKCggIARIEEgIIHgpdCJWXvVASVhpUClIIBhJOGkwKSgiQrNySARJCGkAKNAgBEjBSLggBEipKKAgBEggIGDIECgIIABoaUhgIAhIUEhIIAxICCAcSBgj/wuzbARICCAQKCAgDEgQSAgggEhMIAxgEIg0SCwgBEgIIARIDCJUSEjkIBBAGGAQiMQgGMi0KKwopL3lvdXR1YmUvYXBwL29uX3RoZV9nb19tZW51X3RyaWdnZXJfc3RhdGUSNwgFEAYYBCIvCAYyKwopCicveW91dHViZS9hcHAvb25fdGhlX2dvX2F1ZGlvX29ubHlfc3RhdGUSQAgGEAsYBCI4GjYKNAjWlelQEi0aKwopCLXhn48BEiEaHwodCAISGRoXChUIAxIRCAYyDQoLCglvbi10aGUtZ28SJggHEBEYBCIeShwIARIOCBASCggBEgIIBRICCAUaCAgQMgQKAggAEiYICBARGAQiHkocCAESDggQEgoIARICCAUSAggFGggIEDIECgIIARImCAkQERgEIh5KHAgBEg4IEhIKCAESAggFEgIIBhoICBIyBAoCCAESVAgKEBEYBCJMWkoIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIAxIiSiAIARISCBQSDggBEgIIBRICCAMSAggBGggIFDIECgIIBBJUCAsQERgEIkxaSggDEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggBEiJKIAgBEhIIFBIOCAESAggFEgIIAxICCAEaCAgUMgQKAggCEhgIDBARGAQiEFoOCAISBBICCAsSBBICCAgSZwgNEBEYBCJfIl0KUQorEikIARICCAYSAggBEg0aCwgYMgcKBQjd5bR7EgIIARIKGggIGDIECgIIChIiSiAIARISCB0SDggBEgIIBRICCAoSAggDGggIHTIECgIIAxIICBEyBAoCCAASGAgOEB8YBCIQEg4IARICCAUSAggEEgIIAhIyCA8QERgEIipKKAgEEhIIHxIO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";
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
+    // I/O errors must propagate: a failed read is not an empty configuration.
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
+  function writeConfig(config, key = CONFIG_KEY) {
+    return $persistentStore.write(JSON.stringify(config), key);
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
+    // Preserve the existing decoder's ignored final six bits; validate that character too.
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
+
+  function rewriteAiFields(bytes, no, transform) {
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
+  function removeAiActionBar(bytes) {
+    return rewriteAiFields(bytes, 1, (button) =>
+      aiPathMatches(button, [10, 461054335, 4, 169495254, 138681778, 1]) ?
+      undefined :
+      rewriteBinaryPath(button, [10, 37098], (menu) =>
+        rewriteAiFields(menu, 3, (item) =>
+          aiPathMatches(item, [489973921, 997, 3, 3, 169495254, 138681778, 1]) ? undefined : item,
+        ),
+      ),
+    );
+  }
+
+  function removeAiQuickActions(bytes) {
+    return rewriteAiFields(bytes, 10, (button) =>
+      aiPathMatches(button, [15, 461054335, 4, 169495254, 138681778, 1]) ?
+      undefined :
+      rewriteBinaryPath(button, [6], (menu) =>
+        rewriteAiFields(menu, 3, (item) =>
+          aiPathMatches(item, [4, 16, 461054335, 4, 169495254, 138681778, 1]) ? undefined : item,
+        ),
+      ),
+    );
+  }
+
+  function removeAiCarousel(bytes) {
+    return rewriteBinaryPath(bytes, [1], (carousel) => {
+      const fields = wireFields(carousel);
+      const headers = fields.filter((field) => field.no === 1 && field.wire === 2);
+      const cards = fields.filter((field) => field.no === 2 && field.wire === 2);
+      // Parallel header/card arrays must retain matching indices (Comments vs Ask).
+      if (headers.length !== cards.length) return carousel;
+      const removed = new Set();
+      cards.forEach((card, index) => {
+        if (aiPathMatches(card.data, [8, 2, 169495254, 138681778, 1])) {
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
+        const fields = wireFields(bodies[0].data);
+        const headers = fields.filter((field) => field.no === 1 && field.wire === 2);
+        const cards = fields.filter((field) => field.no === 2 && field.wire === 2);
+        return (
+          cards.length > 0 &&
+          cards.length === headers.length &&
+          cards.every((card) => aiPathMatches(card.data, [8, 2, 169495254, 138681778, 1]))
+        );
+      });
+    } catch {
+      return false;
+    }
+  }
+
+  function removeAiElement(bytes) {
+    return rewriteBinaryPath(bytes, [153515154, 172660663, 1, 168777401, 5], (content) => {
+      let result = rewriteAiFields(content, 386137609, removeAiQuickActions);
+      result = rewriteBinaryPath(result, [413471385, 1], (data) => rewriteAiFields(data, 2185, removeAiActionBar));
+      return rewriteAiFields(result, 408379376, removeAiCarousel);
+    });
+  }
+
+  function removeAiSummary(bytes) {
+    const result = rewriteAiFields(bytes, 45, (key) => (aiPathMatches(key, [], AI_SUMMARY, true) ? undefined : key));
+    // Only remove the summary update command; keep inline playback commands.
+    return rewriteBinaryPath(result, [1, 19, 1, 1, 4, 424915055, 1], (playback) =>
+      rewriteAiFields(playback, 31, (command) =>
+        aiPathMatches(command, [1, 204158123, 194114827, 1], AI_SUMMARY, true) ? undefined : command,
+      ),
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
+          rewriteBinaryPath(bindings, [188490103], (collection) =>
+            rewriteAiFields(collection, 1, (binding) =>
+              aiPathMatches(binding, [1], AI_SUMMARY, true) ? undefined : binding,
+            ),
+          ),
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
+
+  // Native action shapes verified against YouTube iOS 21.41.5 captures.
+  function nativeField(no, value) {
+    return encodeField([no, "", typeof value === "number" ? "uint" : typeof value === "string" ? "string" : "bytes"], value);
+  }
+
+  function nativePath(path, value) {
+    for (let i = path.length - 1; i >= 0; i--) value = nativeField(path[i], value);
+    return value;
+  }
+
+  function binaryAt(bytes, path) {
+    let current = bytes;
+    for (const no of path) {
+      current = bytesField(current, no, true);
+      if (!current) return;
+    }
+    return current;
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
+    // Native serial action: log the click, dismiss the menu, set the trigger
+    // entity, then open the panel. Its template observes the trigger entity.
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
+    if (message.engagementPanels.some((p) => panelIdentifier(p) === ON_THE_GO_ID)) return false;
+    const menu = binaryAt(overlay.overflowMenu, [66439850]);
+    if (!menu) return false;
+    const fields = wireFields(menu);
+    let source, speed;
+    let insertion = fields.length;
+    for (const [index, item] of fields.entries()) {
+      if (item.no !== 1 || item.wire !== 2) continue;
+      const model = binaryAt(item.data, MENU_MODEL_PATH);
+      const state = model && bytesField(model, 10, true);
+      if (!model || !state) continue;
+      const id = utf8.decode(state);
+      if (id === ON_THE_GO_MENU_ID) return false;
+      if (id.endsWith("/menu_item_additional_settings")) insertion = index;
+      source ??= item.data;
+      if (id.endsWith("/menu_item_playback_speed")) {
+        const commands = binaryAt(model, [4, 4, 170382688]);
+        if (commands)
+          for (const command of wireFields(commands))
+            if (command.no === 1 && binaryAt(command.data, [169495254, 443434441])) speed = command.data;
+      }
+    }
+    if (!source) return false;
+    const resources = prepareOnTheGoResources(message);
+    if (!resources) return false;
+    const panel = makeOnTheGoPanel(message, source, resources.template, speed);
+    if (!panel) return false;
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
+    chunks.splice(insertion, 0, nativeField(1, entry));
+    const output = rewriteBinaryPath(overlay.overflowMenu, [66439850], () => concatBytes(chunks));
+    setField(message, "frameworkUpdates", resources.framework);
+    setField(message, "engagementPanels", [...message.engagementPanels, panel]);
+    return setField(overlay, "overflowMenu", output);
+  }
+
+  // Only the two missing layouts are bundled. Shared components come from the
+  // response's definitions or its resource-availability report, never our cache.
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
+        // 1 = already available to the client; 2 = attached in this response.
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
+        // Match a public component by name. Fragment IDs have no interchangeable version.
+        const prefix = name.slice(0, name.indexOf("|") + 1);
+        const matches = prefix ? [...available].filter((value) => value.startsWith(prefix)) : [];
+        if (matches.length !== 1) return;
+        replacements.push([dep.data, textEncoder.encode(matches[0])]);
+      }
+      if (replacements.length) {
+        resource = bindTemplateReferences(resource, replacements);
+        if (replacements.some(([before]) => containsMarker(resource, before))) return;
+        const bound = binaryAt(resource, [2]);
+        // Separate cache identity for each rebound layout; no account data is involved.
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
+  // Match active shopping components, not product words in titles or URLs.
+  const SHOPPING_LAYOUT = /^(?:shopping_|products?_in_video_)[a-z0-9_]+\.eml(?:-js)?(?:-fe)?$/;
+  const AD_TRACKING = textEncoder.encode("/pagead/");
+  const GAME_CARD = textEncoder.encode("mini_game_card.eml");
+  const STORE_CARD = textEncoder.encode("shopping_item_card_list.eml");
+  const STORE_TAB = textEncoder.encode("store");
+  const LIVE_BADGE = textEncoder.encode("youtube_outline_experimental/live_24pt");
+  const IMMERSIVE_LIVE = textEncoder.encode("immersive_live");
+  const PREMIUM_BROWSE_ID = textEncoder.encode("SPunlimited");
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
+        // Native search wins for sparse candidates; dense prefixes favor direct scanning.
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
+    // Primary tap target only; a channel avatar may link to a different live.
+    try {
+      for (const no of [4, 169495254, 462702848, 1, 139608561, 50, 7, 3]) {
+        if (!bytes) return false;
+        bytes = wireFields(bytes).find((field) => field.no === no && field.wire === 2)?.data;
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
+    // Statement banner's CTA browse ID; independent of localized display text.
+    const path = [2, 11, 1, 4, 170382656, 1, 169495254, 48687626, 2];
+
+    function matches(bytes, depth) {
+      if (depth === path.length) return sameBytes(bytes, PREMIUM_BROWSE_ID);
+      const fields = wireFields(bytes).filter((field) => field.no === path[depth] && field.wire === 2);
+      // The executor contains a list of commands; other hops are singletons.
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
+    const layout = object.layoutRender?.eml?.split("|")[0];
+    if (
+      (layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)))) ||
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
+      // Local and descendant blocking facts describe the pre-edit tree.
+      let blocked =
+        classify &&
+        (isBlockedObject(object, blockGames, blockVerticalLive, blockStore) || (blockAi && isAiOnlyCarousel(object)));
+      const layout = object.renderInfo?.layoutRender?.eml?.split("|")[0];
+      let empty = !!layout && (AD_LAYOUT.test(layout) || (blockStore && SHOPPING_LAYOUT.test(layout)));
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
+          // Aggregate before deletion: an outer candidate still contains its original ad.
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
+    // smart_skip_button.eml selects a promo placeholder when field 7 is
+    // true, and the client's timely_action button when false. Keep every
+    // timing, gesture, entity binding and native seek action unchanged.
+    if (controller?.promotionMode === true) {
+      setField(controller, "promotionMode", false);
+      changed = true;
+    }
+    // The client checks both total and per-action display counters. Use
+    // YouTube's existing unlimited sentinel without resetting client state.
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
+    const upsell = textEncoder.encode("PApremium_upsell");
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
+        // Presets already contain the real rate action; field 3 overrides it
+        // with the Premium panel. Remove only that preset-specific override.
+        return rewriteBinaryPath(expanded, [10, 1674], (preset) => {
+          const fields = wireFields(preset);
+          const keep = fields.filter((field) => field.no !== 3 || field.wire !== 2 || !containsMarker(field.data, upsell));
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
+      changed = keep.length !== items.length || changed;
+      if (keep.length !== items.length) setField(object, "rendererItems", keep);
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
+      // Normal content stays eager; only present optional branches get a getter.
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
+    // Repeated edits filter existing values or append new ones; survivors keep wire order.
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
+  // Patch a verified opaque field without teaching the content walker its schema.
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
+    // No declared field changed here; ancestors still use parentName.
+    markChanged(state, "");
+    return true;
+  }
+  // Edit a declared binary path; keep all siblings and repeated occurrences.
+  function rewriteBinaryPath(bytes, path, transform) {
+    if (!path.length) return transform(bytes);
+    let changed = false;
+    const chunks = wireFields(bytes).map((field) => {
+      if (field.no !== path[0] || field.wire !== 2) return field.raw;
+      const data = rewriteBinaryPath(field.data, path.slice(1), transform);
+      if (sameBytes(data, field.data)) return field.raw;
+      changed = true;
+      return encodeField([field.no, "", "bytes"], data);
+    });
+    return changed ? concatBytes(chunks) : bytes;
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

更新数量：1
**2026-11-29 19:25 · D**

**test.js**（修改） · +2 / -2

<details>
<summary>展开差异（+2 / -2）</summary>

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
</details>

更新数量：1
**2026-11-29 19:16 · D**

**test.js**（修改） · +1 / -1

<details>
<summary>展开差异（+1 / -1）</summary>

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
</details>
更新数量：1

**2026-11-29 19:00 · D**

**test.js**（修改） · +38 / -5

<details>
<summary>展开差异（+38 / -5）</summary>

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
</details>
更新数量：1
