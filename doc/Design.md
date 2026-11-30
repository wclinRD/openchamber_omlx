# Design: oMLX Live Stream Prefill & Generate Monitor

## 1. 需求與目標

模仿 `/Users/wclin/openchamber/lmstudio_monitor` 的架構與體驗，實作一個針對 **oMLX server** 的即時監控工具，但資料來源改為 oMLX Admin API。

目標：
- 取得 oMLX server 上每個模型的 **load/unload/ready** 狀態。
- 取得當前所有 active 請求的 **prefill progress**（處理 token / 總 token / 速度 / ETA）。
- 取得當前所有 **generate** 請求的狀態（已產生 token / tokens per second / elapsed）。
- 取得等待中的請求（queue position, elapsed, prompt tokens）。
- 提供與 LM Studio Monitor 類似的 UI (panel/status) 與 SSE 即時更新。
- 可透過 OpenChamber 擴展或獨立本地服務運行。

---

## 2. oMLX Admin API 資料來源調查

根據 oMLX 原始碼與 [docs/admin-api.md](https://github.com/jundot/omlx/blob/main/docs/admin-api.md)：

### 2.1 模型列表與狀態

- `GET /admin/api/models`：回傳所有發現的模型（載入狀態、大小、設定）。  
  需 `Authorization: Bearer $OMLX_API_KEY`。

- `POST /admin/api/models/{model_id}/load`、`unload`：手動載入/卸載模型。

### 2.2 活躍請求狀態（推薦）

- `GET /admin/api/activity`：輕量端點，適合高頻 polling（500ms）。  
  回傳 `active_models` 物件，包含：
  - `active_models.models`: 所有模型與活動請求（`prefilling`, `generating`, `waiting` 陣列）。
  - `active_models.total_active_requests`、`active_models.total_waiting_requests`。
  - `active_models.model_memory_used`、`active_models.memory_pressure`。

- `GET /admin/api/models`：完整模型列表與狀態（載入狀態、設定）。需 `Authorization: Bearer $OMLX_API_KEY`。

- `GET /admin/api/stats?scope=session&model=`：完整服務統計（token 計數、速度、快取、memory_guard、engines），較耗費，可作備援或儀表板摘要。

### 2.3 請求中斷 API

- `POST /admin/api/models/{model_id}/requests/{request_id}/abort`：中斷特定等待/prefill/generate 請求，不卸載模型。

### 2.4 Runtime Cache Observability 與清理 API

- `GET /admin/api/stats`：回傳 `active_models`（含 `memory_pressure`）與 `runtime_cache` 物件。`runtime_cache` 提供 SSD 快取容量與熱快取統計：
  - `base_path`、`ssd_cache_dir`、`ssd_cache_unavailable`、`response_state_dir`
  - `total_num_files`、`total_size_bytes`、`effective_block_sizes`、`disk_max_bytes`
  - `hot_cache_max_bytes`、`hot_cache_size_bytes`、`hot_cache_entries`
  - `models[]`（每個模型的 SSD 快取統計）
- `POST /admin/api/ssd-cache/clear`：清除 SSD 快取（回傳 `{ total_deleted, bytes_reclaimed, ... }`）。**需 POST**，GET 不會執行清理。
- `POST /admin/api/hot-cache/clear`：清除熱快取（回傳 `{ cleared, entries_removed, ... }`）。**需 POST**。
- `POST /admin/api/models/{model_id}/unload`：卸載指定模型。200 `{"status":"ok"}`（立即卸載）；202 `{"status":"unloading"}`（先中止活躍請求後卸載）；400 模型未載入；404 不存在；409 仍在載入中；503 engine pool 未初始化。

### 2.5 驗證與頭部

- 所有 Admin API 需 Bearer token。可在 `omlx serve --api-key xxx` 或 `~/.omlx/settings.json` 設定。
- `/v1/chat/completions` 串流的 `X-oMLX-Request-ID` header 可與 activity 中的 `request_id` 對應。

---

## 3. 系統架構

```
OpenChamber (panel/status)
    |
    | GET /snapshot, SSE /omlx-events
    v
oMLX Monitor Service (Node.js, run by OpenChamber)
    |
    | HTTP GET poll every 2s
    v
oMLX Server Admin API (http://127.0.0.1:8000/admin/api/activity)
    |
    v
Active Model Data -> transformed -> Snapshot / Events
```

### 3.1 兩個端點設計

1. `/snapshot`：返回一份快照，供 Panel 和 Status 同時繪製與讀取。
   - `at`, `intervalMs`
   - `omlx.host`, `omlx.port`, `omlx.authenticated`
   - `omlx.active_models`: `[ { id, loaded, state, memory_used, prefilling, generating, waiting, total_active_requests, total_waiting_requests } ]`
   - `omlx.summary`: `{ total_prefilling, total_generating, total_waiting, total_active_requests, total_waiting_requests }`
   - `omlx.memory_pressure`: `{ enabled, current_bytes, soft_bytes, hard_bytes, current_formatted, soft_formatted, hard_formatted, pressure_level }`（oMLX 服務端提供的記憶體壓力狀態）
   - `omlx.runtime_cache`: `{ base_path, ssd_cache_dir, ssd_cache_unavailable, response_state_dir, total_num_files, total_size_bytes, effective_block_sizes, disk_max_bytes, hot_cache_max_bytes, hot_cache_size_bytes, hot_cache_entries, models }`（oMLX 服務端提供的 runtime cache 統計）
   - `history`: 歷史數據點（過去 90 次）
   - `warnings`: 若 API unreachable、未設定 key、401/503

2. `/omlx-events`：SSE 端點，在 omlx server 狀態變動時推播。
   - 類型：`'prefill-progress'`, `'generate-tokens'`, `'chat-start'`, `'chat-end'`, `'model-load'`, `'model-unload'`
   - 每次 `/snapshot` polling 後，與前一次比較，只推播變動的模型與請求。

### 3.2 資料轉換邏輯

對 oMLX Admin API 的 `active_models`，轉換為以下內部結構：

```ts
export interface OmlxModelStatus {
  id: string;
  loaded: boolean;
  state: 'loaded' | 'unloaded' | 'loading' | 'error';
  memory_used: number;
  prefilling: OmlxRequestStatus[];
  generating: OmlxRequestStatus[];
  waiting: OmlxWaitingStatus[];
  total_active_requests: number;
  total_waiting_requests: number;
}

export interface OmlxRequestStatus {
  request_id: string;
  elapsed_seconds: number | null;
  processed: number | null;
  total: number | null;
  generated_tokens: number | null;
  tokens_per_second: number | null;
  speed: number | null; // for prefill
  eta: number | null;
}

export interface OmlxWaitingStatus {
  request_id: string;
  queue_position: number;
  elapsed_seconds: number;
  prompt_tokens: number;
}
```

**狀態推斷**：
- 若 `prefilling.length > 0`，該模型狀態視為 `prefill`（仍為 loaded）。
- 若 `generating.length > 0`，狀態為 `generate`。
- 若 `waiting.length > 0`，狀態為 `waiting`（已載入）。
- `loaded === true` 時，`state` 可以是 `loaded`。

**TPS / PPS 計算**：
- oMLX 的 `prefilling` 已提供 `speed`（tokens/sec），可直接使用。
- `generating` 已提供 `tokens_per_second`。
- 若需累計 TPS：自 `request_id` 首次出現記錄 elapsed，計算 `generated_tokens / elapsed_seconds` 作為備援顯示。

### 3.3 輪詢與緩衝

- 使用 `/admin/api/activity` 每 2 秒 poll。
- 若無任何 client 連接到 `/snapshot` 或 `/omlx-events`，服務可停止（Idle 20 秒後停止），類似 LM Studio Monitor。
- 歷史數據保存最多 90 點（3 分鐘）。

---

## 4. 實作計畫與檔案結構

### 4.1 專案位置

現在整個 repo 根目錄即為 OpenChamber 擴展根目錄，已移除 `omlx-monitor/` 中間層（與 `lmstudio_monitor` 結構相同）。架構如下：

```
/
├── package.json
├── tsconfig.json
├── bun.lock
├── DESIGN.md (此文件)
├── README.md
├── service/main.ts
├── service/omlx-api.ts
├── service/omlx-events.ts
├── service/omlx-sampler.ts
├── service/snapshot.ts
├── shared/snapshot.ts
├── shared/style.ts
├── shared/client.ts
├── panel/index.html
├── panel/main.ts
├── status/index.html
├── status/main.ts
├── scripts/build.ts
└── service/main.js (build 後)
```

> 注意：`status/main.ts` 是 Status Panel 的唯一 TypeScript 來源，由 `scripts/build.ts` 編譯為 `status/main.js`。過去曾存在 `src/status/main.ts`，但與 `status/main.ts` 重複且未被使用，已移除以維持單一來源之一致性。`service/main.ts` 為 Service 來源，編譯為 `service/main.js`。

### 4.2 核心模組說明

| 檔案 | 職責 |
|---|---|
| `omlx-api.ts` | 連接 oMLX Admin API，執行 `GET /admin/api/activity`、`GET /admin/api/stats`、`POST /admin/api/models/.../abort`、`POST /admin/api/models/{id}/unload`、`POST /admin/api/ssd-cache/clear`、`POST /admin/api/hot-cache/clear`，處理 Bearer key 與錯誤。 |
| `omlx-sampler.ts` | 定期 polling，將 oMLX `active_models` 轉換為 `OmlxModelStatus[]`，計算歷史數據與警告。 |
| `omlx-events.ts` | 管理 SSE clients，比較前後 snapshot，只推播變動的事件。 |
| `service/main.ts` | 類似 LM Studio Monitor，處理 `/health`, `/snapshot`, `/omlx-events`, `/abort`, `/model/unload`, `/cache/clear-ssd`, `/cache/clear-hot`, `/stop` 等，控制 polling 啟動/停止。 |
| `shared/snapshot.ts` | 定義 `Snapshot`, `OmlxModelStatus`, `OmlxRequestStatus`, `LmStudioEvent`-like event types。 |
| `panel/main.ts` / `status/main.ts` | OpenChamber SDK 組件，顯示模型卡片、prefill/generate 列表、歷史曲線與 Runtime Cache 區塊（Cache 列 + Unload/Clear SSD/Clear Hot 按鈕）。 |

### 4.3 實作階段

**Stage 1：API 與 Service**
- [x] 建立專案骨架與 `package.json`
- [x] 實作 `omlx-api.ts`，支援 Bearer key（從環境 `OMLX_API_KEY` 或 `~/.omlx/settings.json` 讀取）
- [x] 實作 `omlx-sampler.ts`，每 2 秒 poll `/admin/api/activity`
- [x] 實作 `service/main.ts`，提供 `/snapshot`、`/omlx-events`、`/health`
- [x] 編譯為 JS，測試 `/snapshot` 回傳。

**Stage 2：Panel & Status UI**
- [x] 設計面板卡片：各模型的 loaded/prefilling/generating/waiting 狀態。
- [x] 顯示 active request 列表（prefill progress、generated tokens、tps）。
- [x] 提供中斷請求按鈕（`POST /admin/api/models/.../requests/.../abort`）。
- [x] Status section 短報（總數、目前模型、最大 TPS）。

**Stage 3：SSE Live Events**
- [x] 比較 snapshot，產生 `prefill-progress`、`generate-tokens`、`model-load`、`model-unload` 事件。
- [x] 在 panel/status 即時更新。

**Stage 4：整合 OpenChamber**
- [x] 透過 `openchamber contribute` 設定 `panel`、`statusSection`、`service`。
- [x] 安裝測試。

**Stage 5：系統資源監控整合**
- [x] 在 `Snapshot` 加入 `system: SystemStats`、`app: AppStats` 與 `history.system`、`history.app: Series`，維持 90 點 history
- [x] `OmlxSampler` 加入系統 CPU/Memory/Network 採樣（參考 lmstudio_monitor，5 秒一次）
- [x] `OmlxSampler` 加入 OpenChapper/OpenCode 進程樹採樣（`collectTree`、`computeAppStats`）與 `app`、`history.app`
- [x] `status/main.ts` 增加 CPU/Memory/Network 三行、OpenChamber 行與線圖，以及現有 oMLX 指標
- [x] 更新 `doc/Design.md` 記錄系統資源與 OpenChamber 行整合規範

**Stage 6：Runtime Cache Observability 與模型卸載**
- [x] `OmlxApi.getStats()` 取 `/admin/api/stats`，`runtime_cache` 合併進 `Snapshot.omlx.runtime_cache`
- [x] `OmlxSampler` 每次 poll 後更新 `lastStatsResponse`，讓 `runtime_cache` 隨 snapshot 推送
- [x] `omlx-api.ts` 新增 `unloadModel()`、`clearSsdCache()`、`clearHotCache()`（皆 POST，含 `postJson()`）
- [x] `service/main.ts` 新增 `/model/unload`、`/cache/clear-ssd`、`/cache/clear-hot` 端點
- [x] `status/main.ts` 新增 Runtime Cache 區塊：Cache 列（SSD X / Y）+ Unload/Clear SSD/Clear Hot 按鈕
- [x] Unload 按鈕改為 header 右上角（`setStatusControls`，參考 openchamber_git Refresh 按鈕實作），舊 host 回退到 body 按鈕
- [x] 更新 `doc/Design.md` 記錄 Runtime Cache Observability 與 Unload 整合規範

---

### 4.4 系統資源整合設計（Stage 5）

從 lmstudio_monitor 的 `Sampler` 整合系統與 OpenChamber 資源：

- **SystemStats**：`hostname`, `platform`, `release`, `arch`, `cpuModel`, `cores`, `cpu`（0~100 百分比），`load`（macOS/Linux），`memoryTotal`, `memoryUsed`, `uptimeSeconds`, `networkSpeedUp`, `networkSpeedDown`。
- **AppStats**：`rootPid`, `rootName`, `cpu`（0~100 百分比，所有核心總和）, `memory`。從 `process.ppid` 作為 OpenChamber 根進程，從 `process.pid` 排除服務自身及其子進程後收集所有子樹記憶與 CPU。
- **history.system**：`cpu`、`memory` 兩條數列，各 90 點（3 分鐘）；`history.app`：`cpu`、`memory` 兩條數列，各 90 點。目前 UI 顯示即時數值與 `history.app` 線圖。
- **採樣方式**：
  - CPU：`os.cpus()` 計算系統 CPU；各進程 CPU 由 `cpuSeconds` 前後采樣差值得出，每 2 秒一次。
  - Memory：macOS 使用 `vm_stat`，Linux 使用 `/proc/meminfo`，均與 lmstudio_monitor 完全相同。進程記憶體來自 `ps -A -o pid=,ppid=,rss=,cputime=,tty=,comm=` 的 RSS（KB × 1024）。
  - Network：macOS `netstat -ib`，Linux `/proc/net/dev`，計算前後采樣差值的 byte/sec，跳過 `lo0`/`lo`。
  - **頻率**：系統資源每 5 秒採樣一次，低於 oMLX 的 2 秒週期，減少 UI 跳動；進程樹每 2 秒隨 oMLX 采樣更新。
- **Status UI 顯示（依序）**：
  - **OpenChamber 行**：標籤 OpenChamber，圖表為 18px 高的線圖（`mountChart`），數值格式「已用記憶體 · CPU 百分比」。提示：「Memory and CPU of OpenChamber, OpenCode, and everything they started. CPU counts 100% per core.」。
  - **系統三行**：CPU（進度條 `var(--oc-info)`）、Memory（進度條 `var(--oc-success)`，格式「已用 / 總容量 · 記憶體使用率」）、Network（數值，無進度條）。
  - **oMLX 四行**：Model、Prefill（進度條）、Generate、Pressure（進度條）。
  - **Runtime Cache 區塊**：Cache 列（SSD 容量）+ 按鈕列（Clear SSD/Clear Hot，置中）；Unload 按鈕放在 header 右上角（`setStatusControls`，舊 host 回退 body 按鈕）。
- **高度與捲動設定**：
  - `package.json` 中 `statusSection.height` 設為 `220`（預留空間，避免首次渲染或動態調整前的子像素裁切）。實際內容高度約 200px：OpenChamber 行 18px + 7 行 × 16.8px + Runtime Cache 區塊（Cache 列 16.8px + 按鈕列 26px + 間距），含行間 margin-bottom: 3px。
  - 行間距 `gap` 設為 `4px`，`.line` 最小高度 `12px`（OpenChamber 行因圖表 `height: 18px` 保持 18px），並在各行之間加上 `margin-bottom: 3px` 以增加垂直間距。總共 8 行，動態計算後不會產生捲動。
  - `status/main.ts` 以 `ResizeObserver` 監聽 `root` 實際內容高度，呼叫 `host.setHeight(height)` 讓 host 依內容自動調整框架高度（`height < 1` 時略過，避免初始空 root 把框架縮到最小）。host 依 `clampStatusSectionHeight` 限制在 24–480px；超過 480px 時頁面於框架內捲動。

---

### 4.5 Runtime Cache Observability 與模型卸載設計（Stage 6）

- **資料來源**：`GET /admin/api/stats` 的 `runtime_cache` 物件（由 `OmlxApi.getStats()` 取回，與 `getActivity()` 平行；`getStats()` 失敗時只記 warning，不影響 `/snapshot`）。`OmlxSampler` 每次 poll 後把 `runtime_cache` 合併進 snapshot，供 panel/status 顯示。
- **Runtime Cache 區塊**：
  - Cache 列：標籤 `Cache`，數值 `SSD <total_size_bytes> / <disk_max_bytes>`（不顯示檔案數）。
  - 按鈕列（置中，`flex-wrap:nowrap`，11px 字體）：Clear SSD Cache、Clear Hot Cache。
- **Unload 按鈕**：放在 Status Panel header 右上角（紅框位置），使用 host 的 `setStatusControls` 機制（同 `openchamber_git` 的 Refresh 按鈕實作）：
  - `host.onStatusControl` 監聽 `header-unload` 事件 → 呼叫 `unloadModel()`。
  - `publishStatusControls()` 依 signature 去重後發布 `[{ kind: 'button', id: 'header-unload', label: 'Unload', disabled: !active_models?.length }]`，發布成功後才標記 `statusControlsActive = true`。
  - 舊 host 不支援 header 控制項時（`features.statusControls` 缺席），body 保留 Unload 按鈕（無載入模型時灰化停用）。
  - 每次 snapshot 後重新發布，header 按鈕的 `disabled` 狀態隨載入模型更新；`onDirectory` 專案切換時清除並重新發布。
  - Unload 目標：`active_models[0].id`（與「Model」列顯示的模型相同）。
- **動作按鈕回應解析**：`serviceRequest` 回傳 `{ status, body: string }`（body 是字串，需 `JSON.parse`）；`service/main.ts` 回傳 `{ ok, body }` 或 `{ ok: false, error }`。UI 依實際回應顯示訊息：200 + `status:'unloading'` → `Unloading <model>...`，200 正常 → `Unloaded <model>.`，錯誤 → `Failed to ...`。
- **端點設計**：
  - `POST /model/unload`（body `{ modelId }`）→ `POST /admin/api/models/{id}/unload`，200 立即卸載，202 `status:'unloading'` 先中止活躍請求再卸載。
  - `POST /cache/clear-ssd` → `POST /admin/api/ssd-cache/clear`（回傳 `total_deleted`、`bytes_reclaimed`）。
  - `POST /cache/clear-hot` → `POST /admin/api/hot-cache/clear`（回傳 `cleared`、`entries_removed`）。
  - 清除端點與 unload 端點皆為 POST-only，GET 不會執行對應動作。

---

## 5. 與 oMLX 原生儀表板的差異

oMLX 已提供 `/admin` Web UI，但：
- 原生 UI 只在瀏覽器中操作，不易與其他 OpenChamber 工作區整合。
- 我們需要的是 **OpenChamber Extension 級的即時資訊**，可在 Chat Work Status 或 Resource Monitor 旁顯示。
- 此工具作為「外掛」，不影響 oMLX server，也避免在瀏覽器端直接管理。

---

## 6. 參考資料

- oMLX Admin API：https://github.com/jundot/omlx/blob/main/docs/admin-api.md
- oMLX GitHub README（streaming & return_progress）：https://github.com/jundot/omlx
- LM Studio Monitor：https://github.com/wclin/lmstudio_monitor
