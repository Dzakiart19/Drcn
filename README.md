Anda adalah AI Agent yang akan mengimplementasikan API aggregator untuk 16 platform drama streaming. API ini **open source** milik komunitas Dramabos (https://dramabos.asia). Tugas Anda adalah mengintegrasikan semua endpoint yang sudah 100% stabil dan teruji.

---

## ⚙️ **KONFIGURASI GLOBAL**

```javascript
const CONFIG = {
  baseURL: "https://dramabos.asia/api",
  timeout: 10000,
  rateLimit: {
    requestsPerSecond: 5, // Jangan lebih dari 10 req/s per platform
    burstLimit: 20
  },
  headers: {
    "Accept": "application/json",
    "User-Agent": "DramaAggregator-Client/1.0",
    "Origin": "https://dramabos.asia"
  },
  cache: {
    ttl: 300, // 5 menit untuk HOME, 10 menit untuk DETAIL
    redis: "redis://localhost:6379"
  }
};
```

---

## 📊 **MATRIKS SUPPORT 16 PLATFORM**

| Platform | HOME | SEARCH | DETAIL | EPISODES | PLAY | CATEGORIES | RANK | RECOMMEND | HEALTH | Total |
|----------|------|--------|--------|----------|------|------------|------|-----------|--------|-------|
| **RadReel** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | **8/9** |
| **FlickReels** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | **6/9** |
| **DotDrama** | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | **7/9** |
| **NetShort** | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | **6/9** |
| **ShortMax** | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | **6/9** |
| **StarShort** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | **6/9** |
| **StardustTV** | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | **3/9** |
| **DramaDash** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | **5/9** |
| **DramaWave** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | **6/9** |
| **DramaBox** | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | **7/9** |
| **Viglo** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | **6/9** |
| **Micro** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | **4/9** |
| **Melolo** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | **5/9** |
| **MeloShort** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | **6/9** |
| **Reelife** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | **5/9** |
| **HiShort** | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | **5/9** |

---

## 🔌 **ENDPOINT PER PLATFORM (100% STABIL)**

### **1️⃣ RADREEL (8 ENDPOINT)**

```javascript
// ✅ SEMUA ENDPOINT STABIL - Rate Limit: 10 req/s
const RADREEL = {
  health: {
    path: "/radreel/health",
    method: "GET",
    description: "Health check - status API",
    example: "https://dramabos.asia/api/radreel/health",
    response: { status: "ok", languages: ["en","id","th","vi","pt","es","ar","hi","zh"] }
  },
  home: {
    path: "/radreel/api/v1/home",
    method: "GET",
    description: "20 drama di homepage",
    cache: 300,
    response: [{ compilationsId: 620, title: "Cinta Tak Pernah Usai", ... }]
  },
  search: {
    path: "/radreel/api/v1/search?q=:query",
    method: "GET",
    description: "Highlight search drama",
    params: { q: "string (required)" },
    example: "https://dramabos.asia/api/radreel/api/v1/search?q=cinta",
    response: [{ compilationsId: 515, title: "Dendam Cinta", ... }]
  },
  rank: {
    path: "/radreel/api/v1/rank",
    method: "GET",
    description: "Ranking trending drama",
    response: { rankCode: ["hot","search"], compilationsInfoList: [...] }
  },
  dramaDetail: {
    path: "/radreel/api/v1/drama/:fakeId",
    method: "GET",
    description: "Detail lengkap drama",
    params: { fakeId: "string (contoh: VYmk)" },
    example: "https://dramabos.asia/api/radreel/api/v1/drama/VYmk"
  },
  episodes: {
    path: "/radreel/api/v1/episodes/:fakeId",
    method: "GET",
    description: "List semua episode drama",
    params: { fakeId: "string" },
    response: [{ id: 194704, sequence: 0, title: "01", lock: false, duration: "160.3927" }]
  },
  play: {
    path: "/radreel/api/v1/play/:fakeId",
    method: "GET",
    description: "**STREAMING URL m3u8**",
    priority: "CRITICAL",
    response: { videoUrl: "https://cfvideo.wolftv.online/.../sd.m3u8?auth_key=...", sequence: 0 }
  },
  recommend: {
    path: "/radreel/api/v1/recommend",
    method: "GET",
    description: "Rekomendasi drama personalized",
    response: { forYoucompilationsList: [{ compilationsId: 3104, title: "...", videoUrl: "..." }] }
  }
  // ❌ MISSING: Categories endpoint
};
```

---

### **2️⃣ FLICKREELS (7 ENDPOINT)**

```javascript
const FLICKREELS = {
  home: {
    path: "/flick/home",
    method: "GET",
    description: "31 drama homepage",
    cache: 300
  },
  latest: {
    path: "/flick/latest",
    method: "GET",
    description: "32 drama terbaru"
  },
  trending: {
    path: "/flick/trending",
    method: "GET",
    description: "17 drama trending"
  },
  search: {
    path: "/flick/search?q=:query",
    method: "GET",
    description: "Search drama (18 hasil)",
    params: { q: "string" }
  },
  drama: {
    path: "/flick/drama/:id",
    method: "GET",
    description: "Detail drama + 63 episode",
    params: { id: "number (contoh: 3108)" }
  },
  nexthome: {
    path: "/flick/nexthome",
    method: "GET",
    description: "Home layout alternatif"
  },
  exchange: {
    path: "/flick/exchange",
    method: "GET",
    description: "Data exchange/status"
  }
  // ❌ MISSING: PLAY, CATEGORIES, HEALTH, RECOMMEND
};
```

---

### **3️⃣ DOTDRAMA (10 ENDPOINT)**

```javascript
const DOTDRAMA = {
  health: { path: "/dotdrama/health", method: "GET" },
  dramaList: {
    path: "/dotdrama/api/drama/list",
    method: "GET",
    description: "50 drama lengkap"
  },
  search: {
    path: "/dotdrama/api/search?q=:query&lang=id",
    method: "GET",
    params: { q: "string", lang: "id" },
    description: "Search 50 hasil"
  },
  dramaDetail: {
    path: "/dotdrama/api/drama/:id",
    method: "GET",
    params: { id: "bigint (contoh: 2008052547485241345)" }
  },
  episodes: {
    path: "/dotdrama/api/drama/:id/:episode",
    method: "GET",
    params: { id: "bigint", episode: "number" },
    description: "Detail episode spesifik"
  },
  collections: { path: "/dotdrama/api/collections", method: "GET" },
  categories: {
    path: "/dotdrama/api/categories",
    method: "GET",
    description: "13 kategori drama"
  },
  languages: { path: "/dotdrama/api/languages", method: "GET" },
  info: { path: "/dotdrama/api/v1/info", method: "GET" },
  cacheStats: {
    path: "/dotdrama/api/cache/stats",
    method: "GET",
    description: "Monitoring cache"
  }
  // ❌ MISSING: PLAY, RANK, RECOMMEND
};
```

---

### **4️⃣ NETSHORT (10 ENDPOINT)**

```javascript
const NETSHORT = {
  find: {
    path: "/netshort/api/drama/find?q=:query&page=1&size=10",
    method: "GET",
    params: { q: "string", page: "number", size: "number" }
  },
  discover: { path: "/netshort/api/drama/discover", method: "GET" },
  explore: { path: "/netshort/api/drama/explore", method: "GET" },
  categories: { path: "/netshort/api/drama/categories", method: "GET" },
  metaTags: { path: "/netshort/api/drama/meta/tags", method: "GET", description: "200+ tags" },
  metaRegions: { path: "/netshort/api/drama/meta/regions", method: "GET", description: "10 region" },
  metaAudio: { path: "/netshort/api/drama/meta/audio", method: "GET", description: "11 audio options" },
  configConstants: { path: "/netshort/api/drama/config/constants", method: "GET" },
  dramaInfo: { path: "/netshort/api/drama/info/:id", method: "GET", params: { id: "bigint" } },
  dramaView: { path: "/netshort/api/drama/view/:id/ep/:episode", method: "GET", params: { id: "bigint", episode: "number" } }
  // ❌ MISSING: PLAY, RANK, HEALTH, RECOMMEND
};
```

---

### **5️⃣ SHORTMAX (9 ENDPOINT)**

```javascript
const SHORTMAX = {
  health: { path: "/shortmax/health", method: "GET" },
  languages: { path: "/shortmax/api/v1/languages", method: "GET" },
  home: { path: "/shortmax/api/v1/home", method: "GET" },
  foryou: { path: "/shortmax/api/v1/foryou", method: "GET", description: "For You Page" },
  homeTab: {
    path: "/shortmax/api/v1/home/tab/:id",
    method: "GET",
    params: { id: "number (contoh: 2)" }
  },
  search: { path: "/shortmax/api/v1/search?q=:query", method: "GET" },
  episodes: { path: "/shortmax/api/v1/episodes/:id", method: "GET", params: { id: "number" } },
  play: { path: "/shortmax/api/v1/play/:id", method: "GET", params: { id: "number" } },
  batch: { path: "/shortmax/api/v1/batch/:id", method: "GET" }
  // ❌ MISSING: DETAIL, CATEGORIES, RANK
};
```

---

### **6️⃣ STARSHORT (9 ENDPOINT)**

```javascript
const STARSHORT = {
  health: { path: "/starshort/health", method: "GET" },
  languages: { path: "/starshort/api/v1/languages", method: "GET" },
  home: { path: "/starshort/api/v1/home", method: "GET" },
  search: { path: "/starshort/api/v1/search?q=:query", method: "GET" },
  drama: { path: "/starshort/api/v1/drama/:id", method: "GET", params: { id: "string (contoh: myn)" } },
  episodes: { path: "/starshort/api/v1/episodes/:id", method: "GET" },
  play: { path: "/starshort/api/v1/play/:id", method: "GET" },
  rank: { path: "/starshort/api/v1/rank", method: "GET" },
  unlock: { path: "/starshort/api/v1/unlock/:id", method: "GET", description: "Unlock premium" }
  // ❌ MISSING: CATEGORIES, RECOMMEND
};
```

---

### **7️⃣ STARDUSTTV (3 ENDPOINT)**

```javascript
const STARDUSTTV = {
  home: { path: "/stardusttv/home", method: "GET" },
  search: { path: "/stardusttv/search?q=:query", method: "GET" },
  episodes: { path: "/stardusttv/episodes/:id", method: "GET", params: { id: "number" } }
  // ❌ MISSING: DETAIL, PLAY, CATEGORIES, RANK, RECOMMEND, HEALTH, LANGUAGES
};
```

---

### **8️⃣ DRAMADASH (8 ENDPOINT)**

```javascript
const DRAMADASH = {
  health: { path: "/dramadash/health", method: "GET" },
  home: { path: "/dramadash/api/home", method: "GET" },
  tabs: { path: "/dramadash/api/tabs/:id", method: "GET", params: { id: "number" } },
  drama: { path: "/dramadash/api/drama/:id", method: "GET", params: { id: "number" } },
  search: { path: "/dramadash/api/search/:query", method: "GET" },
  episode: { path: "/dramadash/api/episode/:dramaId/:episode", method: "GET" },
  cacheStats: { path: "/dramadash/api/cache/stats", method: "GET" },
  endpoints: { path: "/dramadash/api/endpoints", method: "GET", description: "List all endpoints" }
  // ❌ MISSING: PLAY, CATEGORIES, RANK, RECOMMEND
};
```

---

### **9️⃣ DRAMAWAVE (9 ENDPOINT)**

```javascript
const DRAMAWAVE = {
  health: { path: "/dramawave/health", method: "GET" },
  languages: { path: "/dramawave/api/v1/languages", method: "GET" },
  searchHot: { path: "/dramawave/api/v1/search/hot", method: "GET" },
  search: { path: "/dramawave/api/v1/search?q=:query", method: "GET" },
  feedPopular: { path: "/dramawave/api/v1/feed/popular", method: "GET" },
  feedFree: { path: "/dramawave/api/v1/feed/free", method: "GET" },
  feedNew: { path: "/dramawave/api/v1/feed/new", method: "GET" },
  dramaDetail: { path: "/dramawave/api/v1/dramas/:id", method: "GET", params: { id: "string" } },
  dramaPlay: { path: "/dramawave/api/v1/dramas/:id/play/:episode", method: "GET", params: { id: "string", episode: "number" } }
  // ❌ MISSING: CATEGORIES, RANK, RECOMMEND
};
```

---

### **🔟 DRAMABOX (9 ENDPOINT)**

```javascript
const DRAMABOX = {
  foryou: { path: "/dramabox/api/foryou/:page", method: "GET", params: { page: "number" } },
  new: { path: "/dramabox/api/new/:page", method: "GET" },
  suggest: { path: "/dramabox/api/suggest/:query", method: "GET" },
  rank: { path: "/dramabox/api/rank/:page", method: "GET" },
  classify: { path: "/dramabox/api/classify", method: "GET", description: "28 kategori" },
  chapters: { path: "/dramabox/api/chapters/:id", method: "GET", params: { id: "bigint" } },
  drama: { path: "/dramabox/api/drama/:id", method: "GET" },
  player: {
    path: "/dramabox/api/watch/player",
    method: "GET",
    params: { bookId: "bigint", index: "number", lang: "string" },
    description: "**STREAMING URL**"
  },
  monitor: { path: "/dramabox/api/monitor", method: "GET" }
  // ❌ MISSING: EPISODES (use chapters), HEALTH, RECOMMEND
};
```

---

### **1️⃣1️⃣ VIGLO (10 ENDPOINT)**

```javascript
const VIGLO = {
  health: { path: "/viglo/health", method: "GET" },
  home: { path: "/viglo/api/v1/home", method: "GET" },
  search: { path: "/viglo/api/v1/search?q=:query", method: "GET" },
  rank: { path: "/viglo/api/v1/rank", method: "GET" },
  program: { path: "/viglo/api/v1/program/:id", method: "GET", params: { id: "number" } },
  seasons: { path: "/viglo/api/v1/program/:id/seasons", method: "GET" },
  poolStatus: { path: "/viglo/api/v1/pool/status", method: "GET" },
  poolAccounts: { path: "/viglo/api/v1/pool/accounts", method: "GET" },
  poolPlay: {
    path: "/viglo/api/v1/pool/play",
    method: "GET",
    params: { seasonId: "number", ep: "number" },
    description: "**STREAMING URL**"
  },
  proxyStatus: { path: "/viglo/api/v1/proxy/status", method: "GET" }
  // ❌ MISSING: CATEGORIES, RECOMMEND
};
```

---

### **1️⃣2️⃣ MICRO (4 ENDPOINT)**

```javascript
const MICRO = {
  health: { path: "/micro/health", method: "GET" },
  list: { path: "/micro/api/v1/list", method: "GET", description: "50+ drama" },
  search: { path: "/micro/api/v1/search?q=:query", method: "GET" },
  drama: { path: "/micro/api/v1/drama/:id", method: "GET", params: { id: "bigint" } }
  // ❌ MISSING: EPISODES, PLAY, CATEGORIES, RANK, RECOMMEND
};
```

---

### **1️⃣3️⃣ MELOLO (5 ENDPOINT)**

```javascript
const MELOLO = {
  health: { path: "/melolo/health", method: "GET" },
  home: { path: "/melolo/api/v1/home", method: "GET", description: "20 drama" },
  search: { path: "/melolo/api/v1/search?q=:query", method: "GET" },
  detail: { path: "/melolo/api/v1/detail/:id", method: "GET", params: { id: "bigint" } },
  video: { path: "/melolo/api/v1/video/:id", method: "GET", params: { id: "bigint" } }
  // ❌ MISSING: PLAY, CATEGORIES, RANK, RECOMMEND
};
```

---

### **1️⃣4️⃣ MELOSHORT (8 ENDPOINT)**

```javascript
const MELOSHORT = {
  home: { path: "/meloshort/api/home", method: "GET", description: "41 drama" },
  topn: { path: "/meloshort/api/topn", method: "GET" },
  ranking: { path: "/meloshort/api/ranking", method: "GET" },
  recommend: { path: "/meloshort/api/recommend", method: "GET" },
  search: { path: "/meloshort/api/search?q=:query", method: "GET" },
  drama: { path: "/meloshort/api/drama/:id", method: "GET", params: { id: "string" } },
  play: {
    path: "/meloshort/api/play/:dramaId/:episode",
    method: "GET",
    params: { dramaId: "string", episode: "number" },
    description: "**STREAMING URL**"
  },
  episode: {
    path: "/meloshort/api/episode/:dramaId/:episodeId",
    method: "GET",
    params: { dramaId: "string", episodeId: "string" }
  }
  // ❌ MISSING: HEALTH, CATEGORIES
};
```

---

### **1️⃣5️⃣ REELIFE (10 ENDPOINT)**

```javascript
const REELIFE = {
  init: { path: "/reelife/v1/init", method: "GET" },
  home: { path: "/reelife/v1/home", method: "GET" },
  browse: { path: "/reelife/v1/browse", method: "GET" },
  search: { path: "/reelife/v1/search?q=:query", method: "GET" },
  suggest: { path: "/reelife/v1/suggest?q=:query", method: "GET" },
  rank: { path: "/reelife/v1/rank", method: "GET" },
  book: { path: "/reelife/v1/book/:id", method: "GET", params: { id: "bigint" } },
  chapters: { path: "/reelife/v1/book/:id/chapters", method: "GET" },
  episode: { path: "/reelife/v1/book/:id/episode/:num", method: "GET" },
  play: {
    path: "/reelife/v1/play/:bookId/:chapter",
    method: "GET",
    description: "**STREAMING URL**"
  }
  // ❌ MISSING: HEALTH, CATEGORIES, RECOMMEND
};
```

---

### **1️⃣6️⃣ HISHORT (7 ENDPOINT)**

```javascript
const HISHORT = {
  tabs: { path: "/hishort/api/v1/tabs", method: "GET", description: "7 tabs" },
  modules: { path: "/hishort/api/v1/modules", method: "GET", description: "5 modules" },
  home: { path: "/hishort/api/v1/home", method: "GET", description: "20 drama" },
  search: { path: "/hishort/api/v1/search?q=:query", method: "GET" },
  searchRecommend: { path: "/hishort/api/v1/search/recommend", method: "GET" },
  video: { path: "/hishort/api/v1/video/:id", method: "GET", params: { id: "number" } },
  playlist: { path: "/hishort/api/v1/video/:id/playlist", method: "GET", description: "82 items" }
  // ❌ MISSING: PLAY, RANK, HEALTH, RECOMMEND
};
```

---

## 🎯 **KODE IMPLEMENTASI LANGSUNG**

```javascript
// ==================================================
// SERVICE WRAPPER - COPY PASTE LANGSUNG
// ==================================================

import axios from 'axios';
import Redis from 'ioredis';

class DramaService {
  constructor(platform, config) {
    this.platform = platform;
    this.config = config;
    this.redis = new Redis(CONFIG.cache.redis);
    this.client = axios.create({
      baseURL: CONFIG.baseURL,
      timeout: CONFIG.timeout,
      headers: CONFIG.headers
    });
  }

  // Rate Limiter
  async throttledRequest(path, ttl = 300) {
    const key = `drama:${this.platform}:${path}`;
    const cached = await this.redis.get(key);
    if (cached) return JSON.parse(cached);

    // Rate limit: max 5 concurrent requests
    await this.acquireToken();
    
    try {
      const response = await this.client.get(path);
      await this.redis.setex(key, ttl, JSON.stringify(response.data));
      return response.data;
    } catch (error) {
      this.handleError(error, path);
    }
  }

  async acquireToken() {
    const tokenKey = `rate:${this.platform}`;
    const count = await this.redis.incr(tokenKey);
    if (count === 1) await this.redis.expire(tokenKey, 1);
    if (count > CONFIG.rateLimit.requestsPerSecond) {
      await new Promise(r => setTimeout(r, 1000));
      return this.acquireToken();
    }
  }

  handleError(error, path) {
    if (error.response?.status === 404) {
      throw new Error(`[${this.platform}] ${path} → NOT_FOUND`);
    }
    console.error(`💥 [${this.platform}] ${path} → ${error.message}`);
    return null;
  }
}

// ==================================================
// RADREEL IMPLEMENTATION (CONTOH LENGKAP)
// ==================================================

class RadReelService extends DramaService {
  constructor() {
    super('radreel', RADREEL);
  }

  async getHealth() {
    return await this.throttledRequest('/radreel/health', 60);
  }

  async getHome() {
    return await this.throttledRequest('/radreel/api/v1/home', 300);
  }

  async search(query) {
    return await this.throttledRequest(`/radreel/api/v1/search?q=${encodeURIComponent(query)}`, 180);
  }

  async getDramaDetail(fakeId) {
    return await this.throttledRequest(`/radreel/api/v1/drama/${fakeId}`, 600);
  }

  async getEpisodes(fakeId) {
    return await this.throttledRequest(`/radreel/api/v1/episodes/${fakeId}`, 300);
  }

  async getPlayUrl(fakeId) {
    return await this.throttledRequest(`/radreel/api/v1/play/${fakeId}`, 60);
  }

  async getRank() {
    return await this.throttledRequest('/radreel/api/v1/rank', 300);
  }

  async getRecommend() {
    return await this.throttledRequest('/radreel/api/v1/recommend', 300);
  }
}

// Export semua services
export const Platforms = {
  radreel: new RadReelService(),
  flickreels: new FlickReelsService(),
  dotdrama: new DotDramaService(),
  netshort: new NetShortService(),
  shortmax: new ShortMaxService(),
  starshort: new StarShortService(),
  stardusttv: new StardustTVService(),
  dramadash: new DramaDashService(),
  dramawave: new DramaWaveService(),
  dramabox: new DramaBoxService(),
  viglo: new VigloService(),
  micro: new MicroService(),
  melolo: new MeloloService(),
  meloshort: new MeloShortService(),
  reelife: new ReelifeService(),
  hishort: new HiShortService()
};
```

---

## 📋 **PANDUAN ERROR HANDLING**

```javascript
// ❌ Error Codes & Solusi
const ERROR_MAP = {
  404: {
    message: "Endpoint tidak ditemukan",
    action: "Periksa path dan parameter platform",
    retry: false
  },
  429: {
    message: "Rate limit terlampaui",
    action: "Turunkan requestsPerSecond atau tambahkan delay",
    retry: true,
    delay: 2000
  },
  500: {
    message: "Server error",
    action: "Coba lagi setelah 5 detik atau skip platform",
    retry: true,
    delay: 5000
  }
};

// Implementasi:
async function safeRequest(service, method, ...args) {
  try {
    return await service[method](...args);
  } catch (error) {
    console.error(`[${service.platform}] ${error.message}`);
    return { error: error.message, platform: service.platform, status: "FAILED" };
  }
}
```

---

## 🔔 **RATE LIMITING & BEST PRACTICES**

```javascript
// ⚠️ Batas keras (JANGAN LEWATI!)
const HARD_LIMITS = {
  maxConcurrent: 5, // Jangan >5 request bersamaan
  maxPerSecond: 10, // Jangan >10 req/s per platform
  maxPerMinute: 60, // Jangan >60 req/min per platform
  cacheTtl: {
    home: 300, // 5 menit
    search: 180, // 3 menit
    detail: 600, // 10 menit
    play: 60 // 1 menit (URL kadaluarsa cepat)
  }
};

// 🎯 Strategy:
// 1. Cache semua response di Redis
// 2. Implement exponential backoff
// 3. Gunakan priority queue untuk PLAY requests
// 4. Log semua 404 & 500 ke file terpisah
```

---

## ⚖️ **LEGAL & TOS**

```markdown
# PENTING: API Dramabos adalah OPEN SOURCE

- **Base URL**: https://dramabos.asia/api
- **Owner**: Komunitas DramaBos (bukan milik Anda/pengguna)
- **TOS**: Gunakan secara bertanggung jawab, patuhi rate limit
- **Peringatan**: JANGAN gunakan untuk scraping massal (>1000 req/hour)
- **Best Practice**: Cache semua response, implement exponential backoff
- **Kontak**: Jika API bermasalah, hubungi owner Dramabos

## Rate Limit Resmi (Patuhi!):
- Request: Max 10 req/s per platform
- Burst: Max 20 request dalam 1 detik
- Cache: Wajib cache response selama 5 menit
```

---

## 🚀 **MULAI SEKARANG! ACTION ITEMS**

```bash
# LANGKAH 1: Setup Project (5 menit)
mkdir drama-aggregator && cd drama-aggregator
npm init -y
npm install axios redis ioredis winston dotenv
mkdir src/services src/utils src/config

# LANGKAH 2: Buat file config (copy CONFIG di atas)
touch src/config/drama.js

# LANGKAH 3: Buat utils base service (copy DramaService di atas)
touch src/utils/base-service.js

# LANGKAH 4: Buat platform pertama (contoh: RadReel)
touch src/services/radreel.service.js
# Copy kode RadReelService di atas

# LANGKAH 5: Test run
node -e "import('./src/services/radreel.service.js').then(s => 
  s.default.getHome().then(console.log).catch(console.error))"
```

