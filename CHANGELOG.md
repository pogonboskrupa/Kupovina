# Changelog

Verzije: MAJOR.MINOR. Pri svakom izdanju ažuriraj `<meta name="app-version">`, `#app-version` u index.html i `CACHE_NAME` u sw.js.

## 1.9 — 2026-12-06
- Cijene po prodavnici (Bingo, Belamionix, DM, Konzum, Mercator, Pijaca): uče se iz skeniranih računa, kraja kupovine i ručnog unosa; pri dodavanju se prikazuje procjena (≈ cijena · prodavnica), uređivanje stavke pokazuje poznate cijene, Katalog javlja gdje je jeftinije; cijene se sinkronizuju između profila

## 1.8 — 2026-12-06
- Poruke između profila (ikona u zaglavlju i Više → Poruke): brze poruke, nepročitano, obavijest kad stigne nova

## 1.7 — 2026-12-06
- Uklonjeni prijedlozi "Možda trebate"

## 1.6 — 2026-12-06
- Popravljen scroll prstom (overflow-x na body + overscroll-behavior su blokirali dodirni scroll)

## 1.5 — 2026-12-05
- Responsive: zaglavlje se više ne prelijeva na ekranima ≤ 390px, ograničenje širine 480px vraćeno na većim ekranima, polja na Računima ne pucaju na 320px, `100dvh`, modali na niskim ekranima
- Sync: praznjenje liste/historije/računa sada se prenosi na drugi uređaj; vlastiti echo više ne prepisuje lokalne izmjene (klijentski ID umjesto vremenskog prozora)
- Svijetla tema: čitljiv hero (iznosi nisu bili vidljivi)

## 1.4 — 2026-12-05
- Prijedlozi dok kucaš u brzom unosu (iz zapamćenih proizvoda, jedan dodir dodaje)
- Dugi pritisak na stavku otvara uređivanje (naziv, količina, cijena, napomena, hitno)
- "Poništi" nakon brisanja stavke
- Sync traka se skriva kad je sve u redu

## 1.3 — 2026-12-05
- Izbačeno "Nedim/Azra kupuje": aktivan profil (N/A u zaglavlju) je ujedno i kupac
- Pri prvom pokretanju bira se profil
- Rad kao prava app: manifest `fullscreen` (bez Android navigacije), Back dugme ostaje u aplikaciji
- Brzi unos spiska je jedno polje koje ostaje fokusirano nakon dodavanja

## 1.2 — 2026-12-05
- Lista redizajnirana za zajedničku kupovinu: brzi unos spiska (više stavki odjednom), brojač "Još treba uzeti X od Y"
- Svaka stavka prikazuje ko ju je dodao i ko ju je uzeo; uzete stavke idu u zasebnu grupu "Uzeto"
- Prikaz po kategorijama ili po prodavnicama
- Uklonjeni sedmični budžet i sedmične namirnice

## 1.1 — 2026-12-05
- Redizajn: donja navigacija (Lista, Dodaj, Računi, Rekap, Više), SVG ikone
- Veći fontovi i touch ciljevi, bolji kontrast
- Animacije, blur modali, safe-area podrška
- Prikaz verzije u meniju "Više"
