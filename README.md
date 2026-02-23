# ⚡ Gold Quantum Flow Matrix v4.0
### *Institutional Order Flow Analysis for MetaTrader 5*

> **By M4DI~UciH4** · [github.com/RizkyEvory](https://github.com/RizkyEvory)

---

## 📸 Preview

<!-- Ganti dengan screenshot chart kamu -->
![Gold Quantum Flow Matrix](preview.png)

---

## 📖 Tentang Indikator Ini

**Gold Quantum Flow Matrix** adalah indikator MT5 berbasis konsep **Smart Money Concept (SMC)** dan **Institutional Order Flow** yang dirancang khusus untuk trading **XAUUSD (Gold)**, namun bisa digunakan di pair manapun.

Indikator ini menggabungkan beberapa elemen analisis sekaligus:
- 🔍 Deteksi **Market Structure** (BOS & CHoCH)
- 💧 **Liquidity Grab** — identifikasi sweep institusional
- 📦 **Order Blocks** dengan rating kekuatan (Normal / Strong / Premium)
- 📊 **Fair Value Gaps (FVG)** dengan filter ukuran otomatis
- 📈 **EMA Trend Confirmation** (fast & slow)
- 🎯 **Multi-confluence entry signal** yang non-repainting

---

## ✨ Fitur Utama

### 🏗️ Market Structure
- Deteksi **Break of Structure (BOS)** dengan konfirmasi candle close — tidak hanya wick
- Deteksi **Change of Character (CHoCH)** sebagai early reversal signal
- Minimum jarak antar label agar chart tidak penuh tulisan
- Auto-sesuaikan minimum swing size per timeframe

### 💧 Liquidity Grab
- Deteksi sweep di atas swing high / bawah swing low
- Konfirmasi via body candle minimal (persentase bisa diatur)
- Zona LG digambar sebagai rectangle dengan label arah (Bull/Bear)

### 📦 Order Blocks
- **3 Level Strength**: Normal → Strong → Premium (berdasarkan ukuran impulse)
- Warna berbeda per level kekuatan
- Zona otomatis fade (STYLE_DOT) setelah harga mitigation
- Filter impulse lebih ketat: min jumlah bar + min ukuran vs ATR

### 📊 Fair Value Gap
- Deteksi Bullish & Bearish FVG
- Filter minimum ukuran berbasis ATR (hilangkan FVG noise)
- Zona otomatis fade setelah terisi harga

### 🎯 Entry Signal
- Sinyal **BUY / SELL** hanya muncul saat ada **triple confluence**: LG + OB/FVG + EMA
- Strength rating: Moderate → Strong → Premium
- **Non-repainting**: dihitung dari bar confirmed, bukan bar live
- Efek glow 3-layer pada sinyal kuat
- Alert popup + optional **Push Notification** ke HP

### 🧹 Anti-Clutter System
- Batas maksimal drawing per zona (OB, FVG, LG)
- Filter jarak zona dari harga saat ini (x ATR)
- Toggle individual setiap elemen (`ShowSwingPoints`, `ShowBOSLabels`, dll)
- **Auto cleanup**: hapus object chart > N bar otomatis (tidak menumpuk)
- `ShowOnlyFreshZones`: sembunyikan zona yang sudah disentuh harga

### 📅 Session Filter *(Opsional)*
- Filter sinyal hanya saat **London** dan/atau **New York** session aktif
- Waktu sesi bisa dikustomisasi (GMT)
- Dashboard menampilkan status sesi aktif secara real-time

### 📊 Premium Dashboard
- Tampilan info lengkap: Trend, LG terakhir, Zone aktif, Signal strength
- Volume footprint vs rata-rata 20 bar
- ATR, Spread, EMA status
- Session info, Statistics, Cleanup counter
- Posisi dashboard bisa dipindah (4 sudut layar)
- Warna aksen bisa dikustomisasi

---

## ⚙️ Instalasi

1. **Download** file `Gold_Quantum_Flow_Matrix_v4.mq5`
2. Buka **MetaTrader 5** → Menu `File` → `Open Data Folder`
3. Masuk ke folder `MQL5/Indicators/`
4. **Copy** file `.mq5` ke folder tersebut
5. Kembali ke MetaTrader 5, buka **Navigator** panel
6. Klik kanan `Indicators` → `Refresh`
7. Double-click **Gold Quantum Flow Matrix v4** untuk pasang ke chart

---

## 🎛️ Parameter Input

### ⚙️ Market Structure
| Parameter | Default | Keterangan |
|-----------|---------|------------|
| `FractalPeriod` | 3 | Lookback kiri/kanan untuk deteksi fractal swing |
| `MinMovePoints` | 150 | Minimum pergerakan harga untuk swing valid (points) |
| `MaxSwingsToTrack` | 60 | Jumlah swing yang disimpan di memory |
| `BOSConfirmBars` | 1 | Jumlah bar close yang harus konfirmasi BOS |
| `MinLabelGapBars` | 5 | Minimum jarak bar antar label BOS/CHoCH |

### 💧 Liquidity Grab
| Parameter | Default | Keterangan |
|-----------|---------|------------|
| `LG_ConfirmationBars` | 3 | Max bar setelah sweep untuk konfirmasi |
| `LG_BodyMinPercent` | 35.0 | Minimum body % candle konfirmasi |
| `LG_MaxZones` | 10 | Max zona LG disimpan |

### 🎯 Entry & Order Blocks
| Parameter | Default | Keterangan |
|-----------|---------|------------|
| `UseOrderBlocks` | true | Aktifkan Order Block |
| `UseFVG` | true | Aktifkan Fair Value Gap |
| `FastEMAPeriod` | 8 | Periode EMA cepat |
| `SlowEMAPeriod` | 21 | Periode EMA lambat |
| `OB_MinImpulseBars` | 2 | Minimum bar impulse agar OB valid |
| `OB_MinImpulseATR` | 1.2 | Minimum ukuran impulse (x ATR) |
| `FVG_MinSizeATR` | 0.15 | Minimum ukuran FVG (x ATR) |

### 🧹 Anti-Clutter
| Parameter | Default | Keterangan |
|-----------|---------|------------|
| `MaxOBDraw` | 3 | Max OB yang digambar di chart |
| `MaxFVGDraw` | 3 | Max FVG yang digambar |
| `MaxLGDraw` | 3 | Max LG yang digambar |
| `ZoneATRMultiplier` | 4.0 | Zona hanya tampil jika dalam X×ATR dari harga |
| `ShowOnlyFreshZones` | true | Sembunyikan zona yang sudah kena harga |
| `MaxObjectAgeBars` | 200 | Hapus object chart lebih tua dari N bar |

### 📅 Session Filter
| Parameter | Default | Keterangan |
|-----------|---------|------------|
| `UseSessionFilter` | false | Aktifkan filter sesi |
| `LondonOpen/Close` | 7 / 16 | Jam buka/tutup London (GMT) |
| `NewYorkOpen/Close` | 12 / 21 | Jam buka/tutup New York (GMT) |

---

## 📐 Cara Baca Sinyal

```
✅ BUY Signal muncul ketika:
   └── Ada Bullish Liquidity Grab (sweep low + recovery)
   └── Harga masuk Bullish OB atau Bullish FVG
   └── EMA Fast > EMA Slow (trend bullish)

❌ SELL Signal muncul ketika:
   └── Ada Bearish Liquidity Grab (sweep high + rejection)
   └── Harga masuk Bearish OB atau Bearish FVG
   └── EMA Fast < EMA Slow (trend bearish)
```

### Signal Strength
| Level | Kondisi |
|-------|---------|
| 💪 **Moderate** | LG + OB atau FVG saja |
| ⚡ **Strong** | LG + Premium/Strong OB |
| ⚡⚡ **Premium** | LG + OB **dan** FVG sekaligus |

---

## 🖥️ Rekomendasi Penggunaan

- **Pair**: XAUUSD (Gold), bisa untuk pair lain
- **Timeframe terbaik**: M15, M30, H1
- **Broker**: Gunakan broker dengan spread rendah (< 20 pts untuk Gold)
- **Session**: Gunakan Session Filter aktif di London + New York overlap (19.00–21.00 WIB)

> ⚠️ **Disclaimer**: Indikator ini adalah alat bantu analisis, bukan sinyal trading otomatis. Selalu gunakan manajemen risiko yang baik. Past performance does not guarantee future results.

---

## 📋 Changelog

### v4.0 — Perfect Edition
- `[FIX]` BOS konfirmasi via candle close, bukan wick
- `[FIX]` Minimum jarak antar label BOS/CHoCH (anti-overlap)
- `[FIX]` Auto cleanup object lama — chart tidak lag seiring waktu
- `[FIX]` OB detection lebih ketat: min impulse bars + ATR filter
- `[FIX]` FVG minimum size filter — hilangkan FVG noise
- `[NEW]` OB Strength Rating: Normal / Strong / Premium
- `[NEW]` Session Filter: London & New York
- `[NEW]` Push Notification ke HP (AlertMode = 2)
- `[NEW]` Validasi input di OnInit

### v3.1 — Anti-Clutter Edition
- `[NEW]` MaxOBDraw / MaxFVGDraw / MaxLGDraw
- `[NEW]` ZoneATRMultiplier — filter zona jauh dari harga
- `[NEW]` ShowOnlyFreshZones
- `[NEW]` AutoATRMinMove per timeframe
- `[NEW]` Toggle individual semua elemen

### v3.0 — Initial Release
- Market Structure (BOS, CHoCH)
- Liquidity Grab detection
- Order Block & FVG
- EMA confluence signal
- Premium Dashboard

---

## 🤝 Kontribusi

Pull request dan issue sangat disambut. Kalau ada bug atau saran fitur, silakan buka [Issue](https://github.com/RizkyEvory/gold-quantum-flow-matrix/issues).

---

## 📜 Lisensi

MIT License — bebas digunakan dan dimodifikasi dengan menyertakan credit.

---

<div align="center">

**Made with ❤️ by M4DI~UciH4**

[GitHub](https://github.com/RizkyEvory) · *Quantum Trading Intelligence*

</div>
