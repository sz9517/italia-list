/* 義大利購物清單 — 離線快取
   改完 data.json 或 index.html 後，把 VERSION 加一，
   使用者下次連網開啟時就會自動更新。 */
const VERSION = "v34";
const CACHE = "italia-" + VERSION;

const CORE = [
  "./",
  "./index.html",
  "./data.json",
  "./manifest.json",
  "./icon.svg",
  "./apple-touch-icon.png"
];

// 安裝：抓下核心檔案
self.addEventListener("install", (e) => {
  e.waitUntil(
    caches.open(CACHE)
      .then((c) => c.addAll(CORE))
      .then(() => self.skipWaiting())
  );
});

// 啟用：清掉舊版快取
self.addEventListener("activate", (e) => {
  e.waitUntil(
    caches.keys()
      .then((keys) => Promise.all(
        keys.filter((k) => k !== CACHE).map((k) => caches.delete(k))
      ))
      .then(() => self.clients.claim())
  );
});

self.addEventListener("fetch", (e) => {
  const req = e.request;
  if (req.method !== "GET") return;

  const url = new URL(req.url);
  const sameOrigin = url.origin === self.location.origin;

  // 圖片：先用快取立刻顯示，同時在背景向網路要最新版
  // 新放的照片或換過的照片，下次連網開啟就會出現，不用改 VERSION。
  // 只快取成功的回應，所以「還沒放照片」的結果不會被記住。
  if (sameOrigin && /\.(jpe?g|png|webp|avif|gif)$/i.test(url.pathname)) {
    const hitP = caches.match(req);
    const netP = fetch(req)
      .then((res) => {
        if (res.ok) {
          const copy = res.clone();
          caches.open(CACHE).then((c) => c.put(req, copy));
        }
        return res;
      })
      .catch(() => hitP);
    e.waitUntil(netP.then(() => {}, () => {}));
    e.respondWith(hitP.then((hit) => hit || netP));
    return;
  }

  // 本站檔案：網路優先，失敗才用快取（這樣一連網就是最新的）
  if (sameOrigin) {
    e.respondWith(
      fetch(req)
        .then((res) => {
          if (res.ok) {
            const copy = res.clone();
            caches.open(CACHE).then((c) => c.put(req, copy));
          }
          return res;
        })
        .catch(() => caches.match(req).then((r) => r || caches.match("./index.html")))
    );
    return;
  }

  // 字型等外部資源：快取優先，省流量
  if (url.hostname.includes("fonts.googleapis.com") || url.hostname.includes("fonts.gstatic.com")) {
    e.respondWith(
      caches.match(req).then((hit) => hit || fetch(req).then((res) => {
        const copy = res.clone();
        caches.open(CACHE).then((c) => c.put(req, copy));
        return res;
      }).catch(() => hit))
    );
  }
});
