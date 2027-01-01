# X08 Hub — Public Production Distribution

<div align="center">
  <img src="assets/x08-logo.png" alt="X08 Hub Logo" width="160" />
  <h3>Universal & Game-Specific Script Suite for Roblox</h3>
  <p>Production distribution repository for <strong>X08 Hub</strong>, optimized for high-speed multi-CDN delivery via jsDelivr, Raw GitHub, and Statically.</p>
</div>

---

## ⚡ How to Run in Roblox Executors

Copy any of the following loadstrings into your Roblox executor (Delta Mobile, Codex, Arceus X, Fluxus, Hydrogen, Synapse Z, Xeno, Wave):

### Option 1: Fast CDN (jsDelivr — High-Speed Edge Delivery)
```lua
loadstring(game:HttpGet("https://cdn.jsdelivr.net/gh/Xnoname008/X08-HUB@main/loader.lua"))()
```

### Option 2: Official GitHub Raw (Instant 0s Updates)
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Xnoname008/X08-HUB/main/loader.lua"))()
```

### Option 3: Statically Edge CDN
```lua
loadstring(game:HttpGet("https://cdn.statically.io/gh/Xnoname008/X08-HUB/main/loader.lua"))()
```

---

## 🌟 Key Features
- **Instant Clean Startup:** Zero-stall initialization without screen-blocking splash animations (<0.05s startup).
- **Game-Exclusive Mode:** Allocates 100% execution resources to the active game (saves up to ~70% RAM on mobile).
- **Universal Exploit Suite (On-Demand):** Silent Aim, 2D/3D ESP, Tracers, Fly, Speed, Noclip, Click TP, Anti-AFK, Auto Clicker.
- **Airflow UI Framework:** Elegant dark-plum UI powered by 1,715+ official Lucide icons with 60 FPS mobile optimization.
- **Automated Multi-Language Localization:** Automatic OS/client locale detection supporting 12 languages (English, Indonesian, Spanish, Portuguese, Russian, Japanese, Korean, etc.).
- **Multi-CDN Checksum Invalidation:** Automated Adler-32 checksums ensure updates invalidate cached scripts in the background without freezing.

---

<!-- AUTO_GAMES_START -->

## 🎮 Supported Experiences (30 Games)

| No | Game Title | Place ID | Status |
|:---|:---|:---|:---|
| 1 | **
-- -- Place ID: 80635699394381
-- -- Architecture: Object-Oriented Programming (OOP) with Airflow UI (X08 Hub)
-- -- Standard: Zero-Cost When Inactive, Fidelity 1:1 & Prometheus AST Compatible
-- -- =============================================================================

-- local Players = game:GetService(** | `80635699394381` | 🟢 Active |
| 2 | **Auto Mine** | `132715320554365` | 🟢 Active |
| 3 | **Bajaj Simulator** | `97864461343730` | 🟢 Active |
| 4 | **Basketball Duels** | `134954408729617` | 🟢 Active |
| 5 | **Bengkel Simulator** | `106768055167369` | 🟢 Active |
| 6 | **Chess Duels** | `89083628291452` | 🟢 Active |
| 7 | **Demonology** | `18199615050` | 🟢 Active |
| 8 | **Desert Detectors** | `73010525850196` | 🟢 Active |
| 9 | **Dueling Grounds** | `94217045453265` | 🟢 Active |
| 10 | **Eat Ice Cream** | `74316683163991` | 🟢 Active |
| 11 | **Farm a Fish** | `91296119701853` | 🟢 Active |
| 12 | **Grow an Apartment** | `120936826455871` | 🟢 Active |
| 13 | **Illegal Soccer** | `126987974021910` | 🟢 Active |
| 14 | **Juragan Kost** | `80903798759215` | 🟢 Active |
| 15 | **Main** | `104950695908342` | 🟢 Active |
| 16 | **Mie Gadoan** | `137277501859604` | 🟢 Active |
| 17 | **Murder Mystery 2** | `142823291` | 🟢 Active |
| 18 | **My Ramen** | `124885349108814` | 🟢 Active |
| 19 | **Net a Fish** | `93898234979111` | 🟢 Active |
| 20 | **NGOBROL** | `120454553075568` | 🟢 Active |
| 21 | **Ojol Life Simulator** | `108300041026770` | 🟢 Active |
| 22 | **Pentolan** | `115968176356639` | 🟢 Active |
| 23 | **Ragdoll Physics** | `121868512253414` | 🟢 Active |
| 24 | **Run A Farm** | `79496881832552` | 🟢 Active |
| 25 | **Sell a Million Sushi** | `125866884667103` | 🟢 Active |
| 26 | **Sell Lemons** | `79268393072444` | 🟢 Active |
| 27 | **Velo** | `140143617091915` | 🟢 Active |
| 28 | **Violence District** | `93978595733734` | 🟢 Active |
| 29 | **Warnetopia** | `106267220422944` | 🟢 Active |
| 30 | **Warung Madura** | `96009840368144` | 🟢 Active |

<!-- AUTO_GAMES_END -->

---

<!-- AUTO_CHANGELOG_START -->

## 📝 Latest Changelog & Updates

### v2.8.5 — My Ramen Restaurant! Full Auto Kaitun AFK Farm, Perfect Gold Cooking & Live Testing Standard (2027-01-01)
- My Ramen Restaurant! — Full Auto Kaitun (DECODE/games-ori/124885349108814-ori.lua): Memperbaiki deteksi makanan yang dibawa (CarryingDish / CarryFor / CarryHint / CarriedDish) agar langsung diantar ke pelanggan yang sesuai tanpa macet di ServingTray.
- My Ramen Restaurant! — Auto Quests, BattlePass, Shop Free, Upgrades, Sushi Floor, Staff & Fishermen: Menambahkan SafeRequest() dengan retry otomatis terhadap rate-limit server ('Slow down!'); AutoQuests untuk klaim Daily (D), Weekly (W), Season (S), bonus tab, Beginner (N via indeks 1..16), dan ClaimAllPass; AutoRewards termasuk klaim Shop Free Rewards (TrailStep + ShopRewards.Steps non-paid); AutoUpgrades dengan BuySushiFloor; AutoStaff dengan ClaimIndex, rekrut papan StaffInfo, BuySlot, dan EquipBest(); serta AutoFishing dengan FisherRoll, FisherReady, dan FisherWork untuk equip Fisherman rarity/bintang terbaik.
- My Ramen Restaurant! — Perfect Gold Minigame Solver: Menghubungkan autoCook bawaan CookStationClient via getgc (dengan fallback CookScripts.forRecipe + stepInfo.timing) serta memangkas Intro/Opening menjadi 0.05s saat AutoCook aktif agar Boil/Fry/Pour/Pick/Drag selesai cepat di zona emas Perfect.
- My Ramen Restaurant! — Smart AI Investment Planner & Zero-Lag (DECODE/games-ori/124885349108814-ori.lua): Menambahkan ComputeSmartPlan() berbasis ROI untuk memprioritaskan Taste, Expand Plot, Fame, Stoves, +1 Slot Staff termurah (via Economy.slotMax/slotPrice), menabung otomatis untuk Sushi Floor ($5M), menghentikan roll Fisherman setelah mendapat Legendary+, serta global pacing SafeRequest (>=0.25s) & reuse RaycastParams.
- Standar Agen AI (.agents/AGENTS.md Rule #18 & #19): Menambahkan aturan wajib full work + live testing via Lynx sebelum selesai serta wajib menyertakan Smart AI Investment Planner (ROI & prioritas progres) pada setiap script game.

### v2.8.4 — Warung Madura Apartemen & Seasonal Event AI, MalingBesi Mandor Fix, Loader AST Hardening & Zero-Alloc Memory (2026-12-30)
- Fix Startup Loader & Prometheus AST (DECODE/loader-ori.lua): Memperbaiki error ':1: attempt to perform arithmetic (sub) on nil and number' dan ':1: attempt to call a nil value' pada fase LoadAirflow dengan menjaga seluruh operand pengurangan memakai (tonumber(...) or 0), membungkus background task.spawn (SyncWithServer & LoadAirflowIcons) dengan pcall, menambahkan sub-fase LoadAirflow:<step>, serta mengganti 23 ekspresi #str > 0 / #str == 0 menjadi str ~= '' / str == '' agar lolos WeAreDevs Prometheus AST.
- Warung Madura Tycoon — Auto Apartemen & Safe Restock Reserve (DECODE/games-ori/96009840368144-ori.lua): Menambahkan AutoApartemen (MenaraAction:InvokeServer('buy', roomId)) untuk Kamar Studio (Rp2.500.000), Kamar Deluxe (Rp10.000.000, Cabang >= 1), dan Penthouse (Rp50.000.000, Cabang >= 3, cek eksklusif PenthouseHolder server), disertai GetCabangPriceMult() (1.25^Cabang) dan GetFullRestockReserve() agar kas restock seluruh warung/cabang + upah pekerja tetap aman.
- Warung Madura Tycoon — Pelayanan Pelanggan, Kurir Ojol & Kue Natal (DECODE/games-ori/96009840368144-ori.lua): Memperbaiki antrean pelanggan macet pada es_teh/sate_madura dengan prioritas pembelian bahan kritis (Item_teh & Item_daging) di StepRestock & StepCraft + guard TryCraftStation agar tidak memicu dialog 'Butuh Daging Sate'; memperbaiki pengiriman Kurir Ojol (StepPhoneSpecial) dengan teleport ke Counter sebelum 'deliver' (cooldown 0.65s); serta menambahkan status Kue Natal (Chickens) dan Auto Tukar Kue Natal -> +3 Gems (AutoExchangeEvent).
- Warung Madura Tycoon — MalingBesi Mandor & Minigame Gergaji (DECODE/games-ori/96009840368144-ori.lua): Mewajibkan Mandor GuardState == 'sleep' sebelum mengambil tembaga/besi/pipa agar tidak terkena usir siang hari, mengunci posisi (_prepBusy) selama 2.7 detik saat MalingCutGui terbuka + auto-complete MalingCut:FireServer('result', true) & cleanup UI, serta auto-jual barang curian (CarryPipe) ke Penadah.SellPrompt.
- Optimasi Client Memory Usage (DECODE/games-ori/96009840368144-ori.lua): Melepas referensi modul besar UiAssets & ShopCatalog setelah init, memakai ulang buffer _neededBuf (table.clear), mengganti string.split di OwnsApartemen dengan iterator string.gmatch (zero-alloc), mempercepat collectgarbage('step', 256) tiap 4 detik di StartMainLoop, serta pembersihan total seluruh cache/buffer di Destroy().

### v2.8.3 — Bajaj Simulator Kaitun & Copet AI, Custom Toast Fix, Repo Cleanup & Low-Memory Optimization (2026-12-29)
- Game Baru — Velo [Release] (140143617091915): Menambahkan modul OOP Auto Kaitun lengkap (Auto Join Race, Auto Vote Track Tercepat, Auto Drive & Steer mengikuti Course.sample, Auto Claim Quests, Auto Daily & Spin Wheel, serta Auto Beli & Pakai Sepeda terbaik).
- Game Baru — Bajaj Simulator (97864461343730): Menambahkan modul OOP Auto Kaitun lengkap (Auto Spawn & Duduk, Auto Cari & Tawar NPC pintar termasuk Turis/Sultan/Kakek, Auto Online & Terima semua Order App & Langganan/Telp STOP, Auto Jemput & Antar BSTujuan dengan Sky-Hop anti-nabrak bangunan, Auto Jawab Obrolan +Tip, Auto Kejar Maling/Copet & Kembalikan Dompet + Jalan Banjir, Auto Jaga Buff Warung, Auto Terima Kernet, Auto Pindah Kota, Auto Beli/Upgrade Bajaj, Auto Klaim Misi).
- Bajaj Simulator Anti-Lag & Low Client Memory: Memperbaiki error console 'Sit : This Seat is occupied', men-throttle RequestStreamAroundAsync (>180 studs, cooldown 2.5s) agar RAM client tidak melonjak ke ~3.9GB, menambahkan cache part Bajaj & weak-key prompt cache, loop watchdog self-healing, serta menghapus fitur Smart AFK / Black Overlay dari script game baru & Aturan #16-#17 (.agents/AGENTS.md).
- Fix Custom Toast & Loader AST (loader-ori.lua): Memperbaiki tinggi notifikasi custom _x08ShowCustomToast (1066px → 47px), memperbaiki kompatibilitas WeAreDevs AST pada getScriptIdByAlias, dan membersihkan 28 game script usang dari GameRegistry, DECODE/, dan ENCODE/ (tersisa 27 game aktif).

### v2.8.2 — Auto-Update Manifest Fix, Quick Search Jump-to-Feature, Header Search Icon & Concise Logs (2026-12-29)
- Fix Auto-Update Cache (loader-ori.lua): Memperbaiki false-positive pada SyncWithServer() karena pengecekan substring '404' menolak manifest.json yang berisi hash Adler-32 '8404a85f'; kini memakai pengecekan spesifik '404: Not Found' dan 'SECURITY FAILURE' agar cache otomatis ter-update tanpa klik manual.
- Home Tab & Log Ringkas (loader-ori.lua): Memperbaiki Executor (membaca return ke-2 pcall(identifyexecutor)), mengambil nama game resmi via MarketplaceService:GetProductInfo().Name (tanpa closure berlebih), memperbarui versi ke v2.8.1+, serta meringkas log console startup menjadi 1 baris.
- Universal Deduplication & AST Fix (DECODE/core/src/ui.lua): Melewati section duplikat X08 Hub / Welcome saat HomeTab sudah ada dan mengganti judul tab Info & Profile → Profile; mengekstrak helper OOP reusable UIManager:Subtab(tab, name) agar universal-ori.lua lolos WeAreDevs API (HTTP 200).
- Airflow UI QuickSearch & Hover Fix (Source.luau & main.lua): Menambahkan tombol QuickSearchBtn (ikon Lucide 'search') di header atas, memperbaiki TweenService ImageColor3 pada Frame ikon dengan mengambil child ImageLabel, serta meng-upgrade ToggleQuickSearch() (jumpToCtrl) agar langsung pindah tab & subtab, membuka section tertutup, scroll tepat ke fitur, dan menyorot border Accent 1.1s.
- Build Minify 1 Baris (scripts/build.js): Mengubah join('\n') menjadi join(' ') saat me-minify DECODE/modules/airflow/main.lua ke ENCODE/modules/airflow/main.lua.

### v2.8.1 — Airflow UI 6-Feature Upgrade & Beautify, Universal Subtabs, Linter, AST Cleanup & Loader Polish (2026-12-29)
- Airflow UI Panel (Source.luau & main.lua): Memperbaiki default theme mismatch (Theme = Mono), menambahkan 6 fitur baru — Global Quick Search (Ctrl+K), filter chip 'Active', tombol '± All' (expand/collapse semua section), drag resize handle sudut kanan bawah, mini notification history (capped 25 entri + GetNotifyLog/ClearNotifyLog), dan Window:ResetTab(tabName) — serta merapikan kode menjadi multi-line berindentasi (3.574 baris, identik di Source.luau & main.lua).
- Build Minify Airflow (scripts/build.js): Otomatis me-minify DECODE/modules/airflow/main.lua ke ENCODE/modules/airflow/main.lua saat build agar tetap ringan & cepat diunduh CDN (WeAreDevs API menolak AST main.lua dengan HTTP 400).
- Loader AFK, CDN & Cleanup (loader-ori.lua): Menambahkan live uptime & RAM readout (Stats:GetTotalMemoryUsageMb()) tiap 5s pada overlay hitam X08_AFK, memprioritaskan raw.githubusercontent.com untuk aset logo & AutoReconnect, menghapus blok telemetry ScriptBlox (-33 baris, -1.3 KB), dan menghapus file duplikat DECODE/security_core-ori.lua (14/14 fungsi sudah aktif di-inline di loader-ori.lua).
- Home Tab Terpusat (loader-ori.lua): Menambahkan X08Hub:AddHomeTab() (Icon 'house') yang otomatis muncul di paling atas sidebar untuk semua 53 game terdeteksi — menampilkan Script Info (Author: Xnoname008, Game, Executor), Session & Device (Player, RAM MB, Ping ms, shortcut RCtrl & Ctrl+K), tombol Refresh Stats (on-demand, tanpa loop), dan Copy Server Info.
- Universal/Core UX (DECODE/core/src/ui.lua): Mengelompokkan tab besar ke subtabs (Combat: Aim/Hitbox/Defense, Movement: Mobility/Character, Visuals & ESP: ESP/Radar & FX/World, Teleport: Waypoints/Players/World), menutup default section Control Menu, merapikan notifikasi ke English, lalu re-bundle universal-ori.lua.
- Static Rule Linter & AST Cleanup (scripts/test-lua.js + 24 file): Menambahkan linter otomatis untuk Aturan #15-#17 (blokir Set3dRenderingEnabled(false), SetCore('SendNotification'), Drawing.new tanpa :Remove(), dan warning #tbl == 0 / > 0). Membersihkan 68 ekspresi #tbl di 24 file (warning turun 30 → 7).
- Template & Aturan #17: Memperbarui templates/game-template-ori.lua (WeakCache, _spendSig, _failedPickCd, Guard _G.X08_LowPowerMode, BindToggle, WithTeleport) serta menetapkan Aturan #17 (OOP, reusable, optimized, fast load & low client memory usage) di GEMINI.md & .agents/AGENTS.md.

### v2.8.0 — Black AFK Screen (Zero RAM Spike), Anti-Leak Audit, Grow an Apartment Auto-Design & Juragan Kost AI Brain (2026-12-29)
- Fix RAM Spike 2GB → 7GB & Layar Putih (loader-ori.lua): Mengganti RunService:Set3dRenderingEnabled(false) pada Disable 3D Rendering dengan overlay hitam pekat X08_AFK (IgnoreGuiInset, DisplayOrder 10, teks tengah 'X08 HUB - AFK MODE') + otomatis setfpscap(5) & collectgarbage('step', 128), lalu restore FPS semula saat OFF dan destroy overlay di CleanupHub().
- Audit Memory Leak Menyeluruh (Core, Loader & 53 Game): Menghapus panggilan Set3dRenderingEnabled(false) di Mie Gadoan (137277501859604) dan mendelegasikannya ke _G.X08_Hub:SetDisable3DRendering, mengubah AntiLagStore.Parts & Effects menjadi weak-key table (__mode = 'k'), serta menambahkan prioritas d.ring:Remove() pada objek Drawing di Volleyball Legends (73956553001240).
- Grow an Apartment [BETA] (120936826455871): Memperbaiki CleanMesses() (pemisah koma & argumen nama ruangan t.Name), menambahkan Auto Buy & Design Rooms (antrean prioritas 5-tier + tata letak grid 24x21 auto-mirror untuk kamar pintu Utara/Selatan), memperbaiki GetOwnedPets() agar membaca key dictionary JSON (beli & equip pet tanpa TP), serta menambahkan WithTeleport() akurat (offset +1.5Y, velocity zero, jeda replikasi 0.65s) untuk validasi jarak GA_Shop.
- Juragan Kost Simulator (80903798759215): Upgrade otak Human-AI Global ROI (GetNextBestInvestment) dengan buffer otomatis 1x Salary, ambang tabungan cerdas 80%, cooldown _failedPickCd 10s agar kandidat gagal tidak memblokir upgrade lain, prioritas upgrade kamar berpenghuni (menghilangkan banner 'Upgrade isi kamar supaya sewanya naik'), integrasi RoomRules.roomCost/floorCost/lotCost (fix Kamar 21-24 & multiplier 1.5x Lot 2+), guard prasyarat Floor (cnt >= curF * 8), fix lot tujuan Errands.Dump, dan fix cooldown Party.
- Dokumentasi & Aturan Baru: Menambahkan Aturan #16 (Standar Anti-Lag, Anti-Memory-Leak, Black AFK Screen & Smart Kaitun AI) pada GEMINI.md dan .agents/AGENTS.md, serta menyinkronkan seluruh README.md & updates.txt.

### v2.7.9 — Juragan Kost Simulator, Smart Per-Game Configs, Share Config & Memory/AST Hardening (2026-12-28)
- Game Baru — Juragan Kost Simulator (80903798759215): Menambahkan modul OOP Auto Farm + Auto Kaitun (Auto Check KTP, Auto Collect Rent + validasi uang palsu, Auto Repair, Auto Evict, Auto Clean, Auto Catch Thief, Auto Errands, Auto Hangout, Auto Phone, Smart ROI Spending, Parkir/Taman/Laundry/Party) dan mendaftarkannya ke GameRegistry loader-ori.lua.
- Juragan Kost Event-Driven & Fix Prometheus AST: Menghapus polling State 3 detik (murni event KostChanged.OnClientEvent + backoff/cooldown per aksi), mengganti perbandingan boolean operator # (#marks == 0, #er.Packages > 0, #er.Bins > 0) yang menyebabkan Accept=0, merapikan AutoExpandFloor pada TryExpandLots(), memusatkan KAITUN_KEYS, dan membungkus setiap fase spending dengan pcall.
- Fix RAM Leak 2GB → 6GB (Juragan Kost): Menghapus mutasi permanen self.State.Full = true dan 4 pemanggilan SyncClientUI() berulang di tengah RunFarmTick(); kini dibatasi throttle 2.0s sekali di akhir tick dan dilewati saat _G.X08_LowPowerMode aktif.
- Airflow Smart Per-Game Config & Auto-Load Fix: Isolasi folder config ke X08Hub/configs/<PlaceId>/, helper _mkDir rekursif langsung di dalam ConfigManager (fix bug global nil aG), hapus fallback #_cfgs == 1, persistensi _autosave.txt & _autoload.txt per game, non-destructive merge pada SaveConfig(), pengecualian tab Universal saat auto-save, dan deferred auto-hydration (_pendingFlags + _hydrateFlag) untuk semua game dan Universal/Core.
- Airflow Cross-Device Share Config & Sidebar Pin: Menambahkan ExportConfig() & ImportConfig() berformat X08:<base64> (validasi PlaceId, clipboard copy, zero backend) di Settings -> System -> Configuration, serta memin tab Settings di posisi paling bawah sidebar (LayoutOrder = 999999).
- Loader Hardening & Quick Low Graphics: Mengganti seluruh getClock dengan getSafeClock di helper checksum/RC4 untuk mencegah arithmetic (sub) on nil and number, guard type(g) == 'table' pada X08_SERVER_TIME_OFFSET, upgrade tombol Quick Low Graphics (One-Shot) (QualityLevel Level01, GlobalShadows, FogEnd, PostEffect, Terrain, SmoothPlastic, Beam/Light), dan pembersihan _frameSteps/_toggles/_toasts/_pendingFlags/_inputListeners + collectgarbage step di Window:Destroy().

### v2.7.8 — Universal Unload Fix, English Core/Universal, Default Open Sections & Custom Notifications (2026-12-26)
- Fix Unload Hub Freeze (Universal): Menambahkan re-entrancy guard self._unloading pada UnloadHub() dan memulihkan origAirflowDestroy di universal-main.lua untuk memutus rekursi tak berujung UnloadHub ↔ Airflow:Destroy.
- UX Open/Close Section Universal: Menetapkan DefaultOpen = true pada section utama tiap tab Universal (Info, Combat, Movement, Visuals, Teleport, System, Quick) sementara section sekunder tetap tertutup.
- English Default Core & Universal: Menerjemahkan seluruh teks UI, tab, section, dropdown, placeholder, dan notifikasi pada DECODE/core/src/* (ui.lua, universal-main.lua, world.lua, player.lua, waypoint.lua) ke Bahasa Inggris dan menghapus section Configuration duplikat.
- Custom Animated Notifications: Mengganti seluruh pemanggilan StarterGui:SetCore('SendNotification') di loader-ori.lua dan 5 game script (142823291, 18199615050, 70575351571626, 76285745979410, 91296119701853) dengan sistem notifikasi kustom _G.X08_Notify (Airflow:Notify + fallback toast X08_CustomNotifyGui dengan animasi slide-in/slide-out).
- Dokumentasi: Memperbarui .agents/rules/ui-airflow.md, GEMINI.md, templates/game-template-ori.lua, README.md, DECODE/README.md, dan ENCODE/README.md.

### v2.7.7 — Airflow UI Modern Overhaul, Sticky Sections, Auto-Load Fix & Loader Reliability (2026-12-26)
- Airflow UI (Mono Default & Compact Sidebar): Tema default diubah ke Mono dengan radius standar md (6px), sidebar ramping (Header 64px, logo 22x22, title 13, tab 30px, icon 14x14, label 12, footer 20px), serta mode collapse icon-only (170px ↔ 56px) dan Compact Mode.
- Subtabs & Collapsible Sections: Menambahkan dukungan tab:AddSubtab() dan section collapsible default tertutup (+ / -, auto-count N) dengan background Surface3 solid, border StrokeHover, garis aksen kiri, serta StickySecHeader otomatis saat scroll.
- Fix Active Counter (● N active): Indikator status sidebar kini melacak window._toggles secara langsung dan diperbarui instan setiap toggle berubah.
- Fix ConfigManager Auto-Load: Guard _alReady mencegah overwrite _autoload.txt saat startup; otomatis memilih config tersimpan pada Config name & Saved configs serta memperbarui _autoload.txt saat select/save/load.
- Fix Cache Auto-Update & Single GUI (loader-ori.lua): Mengosongkan X08_REMOTE_MANIFEST saat Init(), menurunkan isFresh ke 10s, cache-busting ?t=<unix>&r=<random> untuk semua module & manifest, sapuan penuh listfiles saat PurgeAll(), Run Token singleton (X08_RUN_TOKEN), dan _x08PurgeAllHubGuis() agar maksimal hanya 1 GUI aktif.
- Fix Auto Reconnect Default OFF: Mengubah default AutoReconnectEnabled ke false (juga pada Reset All Settings), membatalkan queue_on_teleport lama saat OFF, dan mewajibkan flag == '1' agar GUI tidak otomatis jalan saat keluar game.
- Dokumentasi & Template: Memperbarui templates/game-template-ori.lua, .agents/rules/ui-airflow.md (§6), dan GEMINI.md (#15).

### v2.7.6 — Bengkel Simulator Auto Farm Support (OOP + Airflow UI) (2026-12-24)
- Game Baru: Dukungan skrip khusus Bengkel Simulator (Place ID 106768055167369 / Universe ID 10162918822) dengan arsitektur OOP dan Airflow UI.
- Auto Produksi: Auto Service/Order (pilih part sesuai syarat job, mulai, lalu selesaikan), Auto Beli Part saat stok kosong, Auto Isi Rak, Auto Checkout pelanggan, Auto Unbox paket, Auto Warkop (stok + serve minuman), dan Auto Bayar Gaji Staf.
- Auto Klaim: Daily reward, misi, chest misi, spin, stay reward (pemain baru), dan hadiah grup.
- Keamanan Runtime: Pause saat State.busy/karakter tidak siap, teleport otomatis ke Drinks Kiosk untuk beli stok warkop lalu kembali ke garage, cooldown per aksi, batas pembelian, pembacaan atribut secara aman, dan cleanup koneksi lewat Airflow.Unloaded serta X08_CleanupEvent.
- Registrasi GameRegistry pada loader-ori.lua untuk Place ID 106768055167369.

### v2.7.5 — Perbaikan Crash Loader & Mie Gadoan (Prometheus AST Safe) (2026-12-01)
- Perbaikan Fatal: Menghilangkan error `attempt to call a nil value` saat loader dijalankan dengan memindahkan coroutine Mie Gadoan dari anonymous closure menjadi method reference (`task.spawn(self.Method, self)`).
- Anti-Lag Aman: Scan anti-lag 8-bit dan handler `DescendantAdded` kini memakai method bernama (`AntiLagScanWorker`, `HandleWorkspaceAdded`) dengan `pcall(self.ProsesObjek8Bit, ...)`, tanpa nested closure di dalam `task.spawn`/`task.defer`.
- Worker Loop: Loop Idle, Auto Claim Quest, dan Auto Farm dipisah menjadi `IdleWorker`, `QuestWorker`, dan `FarmWorker` yang dijalankan via `SafeSpawn(self.Method, self)`.
- Loader Init Shield: Blok eksekusi utama loader memakai `X08Hub:RunSafeInit()` + `task.spawn(Hub.RunSafeInit, Hub)` tanpa closure anonim, dilengkapi traceback untuk diagnosis.
- Eksekusi Modul Game: `pcall(fnToRun, self.Window, self.Airflow)` tanpa closure anonim, dan telemetry startup dikirim via `task.spawn(pcall, SendStartupTelemetry)`.

### v2.7.4 — Mie Gadoan Tycoon Support (OOP + Airflow UI) (2026-12-01)
- Game Baru: Dukungan skrip khusus Mie Gadoan Tycoon (137277501859604) dengan arsitektur OOP dan Airflow UI.
- Fitur Lengkap 1:1: Auto Farm Resto (layani meja, masak kompor/kukusan/dispenser, antar delivery, bersihkan meja), Auto Claim Quest, Layani Pelanggan Kritis (1x), Anti-Lag (8-Bit), Disable 3D Render, dan FPS Cap (5-999).
- Registrasi GameRegistry pada loader-ori.lua untuk Place ID 137277501859604.

### v2.7.3 — Auto Translate Engine Deep Fix & Multi-Source Omni-Directional Localization (2026-11-24)
- Perbaikan Fatal Loader i18n: Memperbaiki bug early return pada LoadI18nModule() yang sebelumnya mengembalikan proxy fallback tanpa memuat modul, kini modul i18n 12 bahasa dimuat dan diaktifkan 100%.
- Deteksi Multi-Sumber Akurat: Memperbaiki API Geo-Region menggunakan LocalizationService:GetCountryRegionForPlayerAsync(LocalPlayer) sehingga deteksi bahasa otomatis mengenali region pemain secara tepat.
- Kamus Omni-Directional 12 Bahasa: Indexing seluruh 12 kolom bahasa pada I18N_MAP dan penambahan entri game script (Warnetopia, Rivals, Blade Ball, Arsenal, dll).
- Pembersih Emoji & Normalizer: Fitur normalisasi otomatis pada Translate() untuk judul dengan prefix emoji/simbol dan keterangan dalam kurung.
- Sinkronisasi Modul Otomatis: Pipeline build kini otomatis menyinkronkan DECODE/modules/ dan aset statis ke ENCODE/.

### v2.7.2 — Warnetopia Anti-Conflict Coordinator & Independent Worker Loops (2026-11-24)
- Anti-Bentrok Teleportasi: Koordinasi eksklusif antara Auto Farm Gift dan Auto Buka/Tutup Warnet agar tidak saling berebut CFrame dan ProximityPrompt.
- Independent Worker Loop: Pemisahan session ID (GiftSid dan WarnetSid) sehingga kedua fitur dapat berjalan simultan tanpa saling mematikan.
- Proximity Bypass: Interaksi instan tanpa teleportasi jika karakter sudah berada di dekat papan warnet.

### v2.7.1 — Warnetopia Open/Close Multi-Layer Detection & Auto-Reconciliation Engine (2026-11-24)
- Deteksi Multi-Layer: Deteksi status Buka/Tutup cerdas berbasis ProximityPrompt (ActionText & ObjectText), atribut lot, dan HUD.
- Auto-Reconciliation: Sinkronisasi aktif berkelanjutan menjaga status warnet selalu sinkron dengan toggle secara real-time.
- Safe Positioning: Offset teleportasi aman di depan papan sign mencegah karakter menembus dinding.

### v2.7.0 — Warnetopia Simulator Support & Loader Obfuscation Optimization (2026-11-23)
- Game Baru: Dukungan skrip khusus Warnetopia: Warnet Simulator (106267220422944).
- Loader AST: Optimasi GameRegistry dan pembersihan alias redundant untuk kompatibilitas WeAreDevs AST.
- Kompilasi: 100% lulus obfuscasi pada Standalone Unified Hub Loader dan seluruh 44 game.

### v2.6.5 — Minimalist Console Logs & Streamlined Text Interface (2026-11-22)
- Console (F9): Format ringkas 2 baris tanpa emoji.
- Prefix: Standarisasi log [X08 Hub] & [X08 Universal].
- Performa: Optimasi kecepatan emisi log & hemat memori.
- UI & Updates: Teks update dan notifikasi lebih singkat & jelas.
- Dual-Repo: Otomatisasi push ke X08-HUB-DECODE & X08-HUB.

### v2.6.4 — Airflow UI Notification Anti-Spam & Zero-Lag Engine (2026-11-22)
- Anti-Spam Deduplication: Identical notifications (Title + Content) within 2.0s are completely suppressed, preventing toast floods from repetitive events.
- Global Cadence & Rate Limiter: Enforced 0.35s minimum interval between notification popups with a smooth burst queue (max 2 slots) and overflow dropping to prevent GPU stalls.
- Screen Toast Cap: Enforced MaxNotifications = 3 on Airflow window configuration to eliminate CanvasGroup and shadow rendering bottlenecks.
- Hitlog Throttling: Added per-victim 0.3s cooldown on Hit Registered notifications in PlayerManager to prevent automatic weapon spray from lagging the UI.

### v2.6.3 — Coin Claim Merging, Tab Deduplication, and Universal Freeze/Lag Elimination (2026-11-21)
- NGOBROL Coin Claim Fix: Character now merges directly into the coin hitbox (continuous Stepped noclip & CanCollide disabled on coin and all limbs) eliminating physics bounce-off onto coin surface; triggers multi-part TouchInterest, ProximityPrompt, and ClickDetector.
- Tab Deduplication Guard: Enforced singleton tab verification in universal-main.lua and loader-ori.lua to completely prevent duplicate Universal Utilities tabs or dual downloads in Settings.
- Deprecation Warning Elimination: Silenced TextChatMessage.Text deprecation warnings in Developer Console by delegating chat monitoring cleanly to player.Chatted.
- Universal Suite Performance: Eliminated framedrops and freezes by throttling WallWalk raycasts (30 FPS), caching RaycastParams across PlayerManager, and introducing sliced non-blocking traversal in WorldManager (FreezeNPCs, FPSBoost restore, Radar).

### v2.6.2 — Comprehensive Security Hardening & Zero-RCE Architecture (2026-11-21)
- Supply Chain Defense: Eliminated remote dynamic loadstring execution; converted analytics to zero-execution safe HTTP POST.
- Third-Party Isolation: Removed untrusted external UI fallbacks; enforced 100% internal multi-CDN mirrors.
- Cryptographic Salt Encapsulation: Removed X08_SERVER_SALT from global scopes (_G and getgenv()); encapsulated in private SecurityCore closure.
- Anti-Tamper Cache Engine: Protected _G.X08_CacheEngine with table freezing and immutable X08_Protected proxy metatable.

### v2.6.1 — Framedrop Elimination, High-Throughput Startup & Engine Optimization (2026-11-21)
- Startup Speed Acceleration: Added 0.00ms in-memory cache hit, tuned initial crypto budget to 25ms, and reduced sync timeout to 0.15s.
- Framedrop Fixes: Throttled ESP and unthrottled loops in Universal Suite, MM2, BedWars, Blox Fruits, and Arsenal.
- Character Stability: Fixed upright standing physics & anti-ragdoll motor joints in NGOBROL (120454553075568).
- Bug Fix: Fixed duplicate tab download bug when clicking Universal Utilities in Settings.

### v2.6.0 — Standalone Multi-CDN Release & Airflow UI Framework (2026-11-20)
- Multi-CDN Distribution: Distributed across jsDelivr, GitHub Raw, and Statically with instant background invalidation.
- Airflow UI: Integrated dark-plum UI framework with 1,715 official Lucide icons & 60 FPS mobile optimization.
- Localization Engine: Added automatic language detection supporting 12 languages.
- Zero-Stall Manifest: Introduced Adler-32 fastChecksum verification manifest.

<!-- AUTO_CHANGELOG_END -->

---

## 🛡️ Executor Compatibility
🟢 Delta Mobile, Codex, Arceus X, Fluxus, Hydrogen, Xeno, Wave, Synapse Z (100% Compatible).
