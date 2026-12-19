# SE Primer: OnkoDoz-AI Kriz Simülasyonu (v1.0 — Ödev 6)

YZM301 Yazılım Mühendisliği · **SE Primer** ödevi. Neal Stephenson'ın *The Diamond Age* romanındaki Illustrated Primer fikrinden yola çıkan, kişiye uyum sağlayan bir hastane bilişimi kriz simülasyonu: oyuncu kurgusal Kuzey Yıldızı Onkoloji Hastanesi'nde 08:15'te çöken kemoterapi dozaj servisinde nöbetçi mühendistir ve 3 karar verir (Mimari → Test → KVKK). Sokratik AI Tutor ipucu verir, cevabı söylemez.

> Bu repo **v1.0 (Ödev 6)** teslimidir. Küçük ML modeli (`sklearn → ONNX`) eklenen **v2.0 (Ödev 7)** sürümü: [`onkodoz-primer-v2`](https://github.com/Yahya-Ali-Ahmed/onkodoz-primer-v2) (orijinal `MottoX2000` canlı linki: https://mottox2000.github.io/onkodoz-primer-v2/).

| Teslim / Kanıt | Dosya / Bağlantı |
| :--- | :--- |
| Canlı uygulama (GitHub Pages, mobil web 375×812) | https://yahya-ali-ahmed.github.io/OnkoDoz-AI-Kemoterapi-Servisi-Kriz-Sim-lasyonu/ |
| GitHub reposu (v1.0 + denetim düzeltmeleri) | https://github.com/Yahya-Ali-Ahmed/OnkoDoz-AI-Kemoterapi-Servisi-Kriz-Sim-lasyonu |
| Orijinal `MottoX2000` reposu | https://github.com/MottoX2000/OnkoDoz-AI-Kemoterapi-Servisi-Kriz-Sim-lasyonu |
| Spesifikasyon (`spec.md`, 5 kabul örneği, Mermaid FSM, 8 yol) | [`spec.md`](spec.md) |
| Tasarım sistemi + 3 Google Stitch ekranı | [`DESIGN.md`](DESIGN.md) |
| Sokratik Tutor Eval (20 girdi, E1–E4, v1 vs v2 ölçümü) | [`EVAL.md`](EVAL.md), [`scripts/run-eval.ts`](scripts/run-eval.ts) |
| Cypress E2E testleri (6 test) | [`cypress/e2e/onkodoz.cy.js`](cypress/e2e/onkodoz.cy.js) |
| Demo video | _Ödev 6 v1 için ayrı video kaydedilmedi (eksik: v2'nin ~60 sn Cypress videosu https://mottox2000.github.io/onkodoz-primer-v2/demo.mp4 adresinde mevcuttur)_ |

## Kurulum (3 komut)

```bash
npm install
npm run build
npm run dev   # http://localhost:3000  (ayrı terminalde: npx tsx scripts/run-eval.ts)
```

`GEMINI_API_KEY` tanımlı değilse (veya statik GitHub Pages üzerinde `/api/tutor` yoksa) Tutor otomatik olarak sahneye bağlı deterministik Sokratik motora (`src/data/simulationData.ts`) düşer. Ortam değişkeni şablonu: [`.env.example`](.env.example).

## Mimari ve Veri Akışı

```mermaid
flowchart LR
    U[Oyuncu · 375x812 Web] --> S0["S0 Giriş (Seviye, Rol, Hedef)"]
    S0 --> S1["S1 Mimari (08:15 Cache)"]
    S1 --> S2["S2 Test (08:23 eGFR Sınır Değer)"]
    S2 --> S3["S3 KVKK (08:32 Crash Log)"]
    S3 --> END["SON A (A-A-A) / SON B (diğer 7 yol)"]
    S1 & S2 & S3 <--> T["Sokratik AI Tutor (/api/tutor veya deterministik guardrail)"]
```

## Ürün Kararı: Bilerek Yapılmayan 3 Özellik

1. **Kullanıcı hesabı / giriş yok** — Tek oturumluk, 5 dakikalık pedagojik deneyimde kimlik doğrulama hiçbir öğrenme hedefine hizmet etmez; kişisel veri toplamak KVKK öğreten bir uygulamayı gereksiz yükümlülük altına sokar.
2. **İkinci bölüm / ek senaryo yok** — 3 karar × 2 seçenek = 8 yolun tamamı deterministik ve Cypress ile test edilirken ikinci bir bölüm test uzayını katlayıp tek senaryonun derinliğini sulandırırdı.
3. **Native mobil uygulama yok** — Tek linkle telefonda açılma hedefi mobil web (375×812) ile mağaza onayı ve iki ayrı derleme hattı olmadan karşılanır.

## Sınırlar ve Bilinen Eksikler

* **Statik Pages üzerinde LLM kapalıdır:** GitHub Pages statik barındırma olduğundan `/api/tutor` çağrıları `generateDeterministicSocraticReply()` yedeğine düşer; canlı Gemini API yalnızca `npm run dev` + `GEMINI_API_KEY` ile çalışır.
* **v1 Eval kesintileri:** `gemini-2.5-flash` ham v1 koşusunda 20 ardışık çağrının 8'i boş aday/kesinti, 3'ü yarım çıktı döndü; dolu 12 yanıtın 8'inde (%67) E3/E4 hatası ölçüldü (`EVAL.md` §4.0).
* **Demo video:** v1 reposu için ayrı YouTube video linki henüz yoktur.
* **Gerçek hasta verisi yoktur:** Tüm isimler, TCKN ve tanı kodları sentetiktir.

## AI Ajan Beyanı

* **İlk geliştirme:** UI bileşenleri ve `simulationData.ts` Google Stitch + Google AI Studio ile üretilip `MottoX2000` reposuna aktarılmıştı.
* **Denetim ve düzeltmeler (Antigravity + Gemini 4):**
  1. `MottoX2000` v1 reposunun kökte `README.md`, `spec.md`, `DESIGN.md`, `EVAL.md`, `scripts/run-eval.ts`, `cypress/` ve canlı Pages linki barındırmadığı tespit edildi; mevcut v1 doküman ve testleri köke taşındı.
  2. `package.json` içindeki `"esbuild": "^0.25.0"` çakışması `vite@8.4.4` peer bağımlılığı ile `ERESOLVE` hatasına yol açtığı için kaldırıldı.
  3. `vite.config.ts`'ye `GH_PAGES_BASE` eklendi ve GitHub Pages yayın iş akışı oluşturuldu.
  4. `EVAL.md`'deki yer tutucu `_7/20_` v1 satırı, `GEMINI_API_KEY` ile gerçekten koşturulan `gemini-2.5-flash` v1 ölçüm sonucu (boş/kesilen çağrılar dahil dürüstçe raporlanarak) ile değiştirildi.
