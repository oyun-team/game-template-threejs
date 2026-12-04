# Oyun şablonu: Three.js (3D)

*English below.*

Bu şablonla yaptığın oyun, Oyunido sitesinde yayınlanır. Telefonda da bilgisayarda da çalışmalı.

[Three.js](https://threejs.org), tarayıcıda 3D çizmek için kullanılan kütüphanedir. Tarayıcıdaki OpenGL'in adı **WebGL**'dir ve Three.js onun üzerinde çalışır. Three.js 0.186.1 `game/lib/` klasöründe şablona eklenmiştir; internetten indirmen gerekmez.

- Belgeler: https://threejs.org/docs
- Örnekler: https://threejs.org/examples
- Telefonda akıcı olması için: az ışık, az sayıda nesne, küçük dokular (en fazla 1024×1024).

## Başlarken
1. Sitede (https://oyunido.com) giriş yap ve **Oyun Atölyem** sayfasını (`/ogrenci`) aç. Yeni bir oyun başlat, fikrini yaz, bu şablonu seç ve **başlangıç paketini** indir. Paket bu şablonun kendisi: `game.json` senin oyunun için kısmen doldurulmuş, içinde bir de `OGRENCI.md` notu var. GitHub hesabı gerekmez.
2. Paketi bir klasöre aç ve o klasörde çalış. Öğrenci değilsen bu sayfada **Code → Download ZIP** ile şablonu indir; bitince ZIP'i site sahibine gönder.
3. `game.json` dosyasını tamamla: `slug` (oyunun adresi) paketle hazır gelir, onu değiştirme. Sonra `title`, `author` (takma adın; gerçek adını yazmak zorunda değilsin), `category`, `orientation`.
   İstersen oyunun kimler için olduğunu da yaz; oyun sayfasında görünür: `age` (önerilen en küçük yaş: 3, 7, 12, 16 veya 18), `audience` (kimler için), `benefits` (oynayana ne kazandırır) ve `skills` (en fazla 4 beceri: `focus`, `reflexes`, `timing`, `rhythm`, `coordination`, `spatial`, `memory`, `planning`, `strategy`, `logic`, `patience`; ne anlama geldikleri sitedeki "Oyunlar neye iyi gelir?" sayfasında). Kategoriler: `arcade`, `puzzle`, `action`, `adventure`, `strategy`, `sports`, `racing`, `board`, `educational`, `other`.
4. Oyununu `game/` klasöründe yaz. `game/main.js` bir örnek oyun (Mücevher Avı); onu değiştirip kendi oyununu yazabilirsin. Modelleri (.glb), dokuları ve sesleri `game/assets/` klasörüne koy. `game/index.html` mutlaka olmalı.

## Bilgisayarında denemek
Oyunu bir yerel sunucuyla aç, örneğin:
```
npx serve game
```
ya da VS Code'da **Live Server** eklentisiyle `game/index.html`'i aç. Telefon görünümü için tarayıcıda geliştirici araçlarını açıp cihaz modunu kullan.
Doğrudan açıldığında oyun **önizleme modunda** çalışır: skorlar sadece senin tarayıcında tutulur. Adrese `?lang=en` ekleyerek İngilizceyi, `?player=Ali` ekleyerek giriş yapmış bir oyuncuyu deneyebilirsin.

Göndermeden önce kontrol et:
```
node scripts/check.mjs
```

## Siteyle konuşmak: OyunSDK
`oyun-sdk.js` dosyasını ve `game/lib/` klasörünü değiştirme; `oyun-sdk.js`, `index.html`'de oyun kodundan önce yüklenmeli.
```js
OyunSDK.getLanguage();             // "tr" veya "en"
await OyunSDK.getPlayer();         // { nickname } ya da giriş yapılmadıysa null
await OyunSDK.submitScore(42);     // oyun bitince skoru gönder → { saved, best }
OyunSDK.onPause(() => { ... });    // oyuncu sekmeyi değiştirdi: oyunu durdur
OyunSDK.onResume(() => { ... });
OyunSDK.measure("reaction_ms", 420); // bir denemenin ölçümü (aşağıda "Ölçüm")
```
Skor kullanmıyorsan `game.json`'da `"scores": false` yap.

## Ölçüm: aile çocuğun gelişimini görsün
Site, çocuğun bir oyunda zamanla nasıl geliştiğini ailesine gösterir; çocuk sadece kendi önceki oyunlarıyla karşılaştırılır. Skor bunu gösteremez, bu yüzden oyun her denemede çocuğun yaptığı tek bir şeyi ölçer. Skor ve liderlik tablosu aynen devam eder.

1. **[MEASURING.md](MEASURING.md)** dosyasındaki katalogdan 1-3 ölçüm seç ve `game.json`'daki `measures` listesine yaz (örnek oyunun `game.json`'una bak).
2. Her denemede bir kez gönder: `OyunSDK.measure("reaction_ms", 420)`. Zorluk değişiyorsa seviyeyi de ekle.
3. `node scripts/check.mjs` ile kontrol et.

Kurallar, katalog ve örnek kod MEASURING.md'de.

## Kurallar
- Her şey `game/` klasöründe olmalı; dışarıdan (CDN, başka site) dosya yükleme.
- Toplam boyut en fazla 60 MB.
- Dokunmatik ekranda oynanabilmeli (`pointerdown` gibi pointer olaylarını kullan).
- Uygunsuz içerik yok; site herkese açık.

## Teslim
1. `node scripts/check.mjs` çalıştır; "hazır / ready" demeli.
2. Oyun klasörünün tamamını ZIP yap (`game.json` dahil, `node_modules/` hariç).
3. **Oyun Atölyem**'de (`/ogrenci`) oyununun sayfasından ZIP'i yükle. Sayfa sonucu hemen gösterir: yayında, onay bekliyor ya da neyin düzeltilmesi gerektiği.

İlk sürümü site sahibi kontrol edip onaylar. Onaydan sonra yüklediğin her yeni sürüm kendiliğinden yayına girer. Repoyu kimseye vermen ya da GitHub'a taşıman gerekmez. Yapay zekâ asistanı kullanıyorsan ona "AGENTS.md 2. bölüme göre oyunu teslime hazırla" demen yeterli.

---

# Game template: Three.js (3D)

Games made from this template are published on the Oyunido site. They must work on phones and computers.

[Three.js](https://threejs.org) draws 3D in the browser. The browser's version of OpenGL is called **WebGL**, and Three.js runs on top of it. Three.js 0.186.1 is included in `game/lib/`, so nothing needs downloading. Docs: https://threejs.org/docs, examples: https://threejs.org/examples. For phones keep lights, objects and texture sizes (max 1024×1024) low.

**Getting started:** sign in on the Oyunido site (https://oyunido.com), open **Oyun Atölyem** (`/ogrenci`), start a game with this template and download its **starter package** (this template with `game.json` partly filled in, plus an `OGRENCI.md` note; no GitHub account needed). Not a student? Use **Code → Download ZIP** here and send the finished ZIP to the site owner. Finish `game.json` (keep the `slug` it came with; `title`, `author` as a nickname, `category`, `orientation`); optionally also `age` (3, 7, 12, 16 or 18), `audience` and `benefits` (who it suits and what it helps with, in `tr`/`en`) and up to 4 `skills`, which show on the game page, and write your game in `game/` (`game/main.js` is an example game, Gem Hunt, that you can replace; put models (.glb), textures and sounds in `game/assets/`; `game/index.html` is required).

**Testing:** run `npx serve game` (or VS Code Live Server). Opened directly, the game runs in **preview mode**, with scores kept only in your browser. Add `?lang=en` or `?player=Ali` to the address to test those cases. Run `node scripts/check.mjs` before handing in.

**OyunSDK:** see the code block above; `submitScore` when a round ends, `onPause`/`onResume` to pause, `getLanguage` for text. Don't edit `oyun-sdk.js` or `game/lib/`.

**Measuring (the parents' progress view):** parents see how their child improves in a game, compared only with the child's own earlier play. Pick 1 to 3 measures from the catalog in **[MEASURING.md](MEASURING.md)**, list them in `game.json` → `measures`, and call `OyunSDK.measure(id, value, level)` once per try. Scores and leaderboards stay as they are. MEASURING.md has the catalog, the rules and example code.

**Rules:** everything inside `game/`, no external files, 60 MB max, playable with touch, nothing inappropriate.

**Handing in:** run `node scripts/check.mjs`, zip the whole game folder (with `game.json`, without `node_modules/`) and upload it on your game's page in **Oyun Atölyem** (`/ogrenci`). The page shows the result at once: live, waiting for approval, or what to fix. The first version appears after the site owner approves it; after that, each new upload goes live by itself. No GitHub repo is moved or shared. Section 2 of [AGENTS.md](AGENTS.md) has the details; an AI coding assistant can follow it for you ("prepare this game for hand-in following AGENTS.md").
