<div align="center">
  <img src="docs/vipring-logo.png" alt="VIP Ring logotip" width="150">

  <h1>VIP Ring</h1>
  <p><strong>Važni pozivi, čak i kada je telefon utišan.</strong></p>

  <p>
    <img alt="Verzija 0.2.1" src="https://img.shields.io/badge/verzija-0.2.1-2563EB">
    <img alt="Android 10+" src="https://img.shields.io/badge/VIP_re%C5%BEim-Android_10%2B-3DDC84">
    <img alt="Srpski i engleski" src="https://img.shields.io/badge/jezik-SR%20%7C%20EN-64748B">
  </p>

  <p><a href="https://github.com/jovannedeljkovicatvss/VIPRing-Downloads/releases/latest"><strong>PREUZMI VIP RING ZA ANDROID</strong></a></p>
  <p>Potpisani APK · verzija 0.2.1 · 32,26 MiB</p>
</div>

---

## Šta je VIP Ring?

VIP Ring omogućava da važne dolazne telefonske pozive izdvojite od ostalih. Odaberite VIP kontakte, uključite globalni VIP režim i aplikacija će pokušati da aktivira zvono pri dolaznom VIP pozivu čak i kada je telefon utišan.

Aplikacija koristi zapamćenu sistemsku jačinu zvona umesto automatskog pojačavanja na maksimum. Nakon poziva pokušava da vrati prethodno audio stanje. Pozive koji nisu na VIP listi obrađuje sistem bez audio intervencije aplikacije.

## Funkcionalnosti

- Dodavanje, izmena, pretraga i brisanje VIP kontakata.
- Globalni VIP prekidač i pojedinačno aktiviranje kontakata.
- Privremeno aktiviranje zvona pri podržanim VIP pozivima.
- Povratak na prethodno audio stanje nakon poziva.
- Prioritetno zvučno obaveštenje u podržanom DND režimu.
- Lokalni režim ili opciono prijavljivanje Google nalogom.
- Zasebne lokalne liste za različite korisničke profile.
- Šifrovana lokalna baza VIP kontakata.
- Svetla, tamna i sistemska tema.
- Srpski, engleski i sistemski jezik.
- Pregled dozvola i audio dijagnostika.

## Slike aplikacije

### Svetla i tamna tema

| Svetla tema | Tamna tema |
| :---: | :---: |
| <img src="docs/screenshots/contacts-light.webp" alt="VIP kontakti u svetloj temi" width="240"> | <img src="docs/screenshots/contacts-dark.webp" alt="VIP kontakti u tamnoj temi" width="240"> |

### Podešavanja, dozvole i audio dijagnostika

| Podešavanja | Dozvole | Audio dijagnostika |
| :---: | :---: | :---: |
| <img src="docs/screenshots/settings.webp" alt="Podešavanja aplikacije" width="220"> | <img src="docs/screenshots/permissions.webp" alt="Dozvole aplikacije" width="220"> | <img src="docs/screenshots/diagnostics.webp" alt="Audio dijagnostika" width="220"> |

## Preuzimanje i instalacija

**1.** Otvorite [najnovije izdanje aplikacije](https://github.com/jovannedeljkovicatvss/VIPRing-Downloads/releases/latest).

**2.** U odeljku **Assets** preuzmite datoteku `VIPRing-v0.2.1.apk` (ili noviju verziju kada bude objavljena).

**3.** Otvorite preuzetu APK datoteku na Android telefonu. Ako Android zatraži dozvolu za instaliranje iz izabranog izvora, proverite da je datoteka sa ove zvanične stranice i odobrite instalaciju. Po završetku možete isključiti tu dozvolu.

**4.** Pokrenite VIP Ring. U odeljku **Podešavanja → Dozvole** odobrite potrebne dozvole.

**5.** Dodajte VIP kontakt, uključite globalni VIP režim i proverite ponašanje poziva na svom telefonu.

### Sistemski zahtevi

- Android telefon sa funkcijom mobilnog telefoniranja.
- Android 10 (API 29) ili noviji za obradu VIP poziva. Instalacija je moguća i na Androidu 8 i 9, ali je VIP intervencija na tim verzijama isključena.
- Za opciono prijavljivanje Google nalogom potrebna je internet veza.

### Ažuriranje aplikacije

Ako već koristite originalnu potpisanu verziju VIP Ring v0.2.0, novu verziju instalirajte preko postojeće aplikacije, uz isti potpisni ključ. Nemojte je prethodno deinstalirati: deinstalacija briše lokalne podatke.

## Dozvole i ograničenja

VIP Ring koristi sistemske dozvole za prepoznavanje poziva, stanje telefona i kontakte. Pristup režimu **Ne uznemiravaj** (DND) i obaveštenjima potreban je za odgovarajuće audio funkcije.

Za običan tihi režim aplikacija pokušava da privremeno aktivira zvono. U režimu DND sa dozvoljenim prioritetnim prekidima koristi podržani kanal zvučnih obaveštenja. U režimu samo alarma ili potpune zabrane prekida ne vrši audio intervenciju.

Ponašanje zavisi od proizvođača telefona, verzije Androida, dodeljenih dozvola, sistemskih ograničenja i DND podešavanja. Na nekim uređajima može biti potrebno prilagoditi ograničenja rada aplikacija u pozadini.

> [!IMPORTANT]
> VIP Ring ne blokira i ne odbija pozive. Zvučno upozorenje nije garantovano u svim sistemskim režimima. Proverite funkcionalnost na svom uređaju pre nego što se oslonite na nju za važne pozive. Aplikacija nije zamena za namenski sistem hitnih obaveštenja.

## Privatnost

- VIP kontakti čuvaju se na uređaju u šifrovanoj lokalnoj bazi.
- Prijavljivanje Google nalogom nije obavezno.
- Google profili imaju odvojene lokalne VIP liste i stanje VIP prekidača.
- U verziji 0.2.1 nije dostupna sinhronizacija VIP kontakata između uređaja.
- Aplikacija ne snima telefonske razgovore.

## Najnovija verzija — v0.2.1

U izdanju v0.2.1 lokalizovani su ekrani **Dozvole** i **Audio dijagnostika**, uključujući poznate rezultate audio testova. Sistemski dijalozi i servisna obaveštenja mogu prikazivati tekst na drugom jeziku.

| Podatak | Vrednost |
| --- | --- |
| Verzija | 0.2.1 |
| Broj verzije | 3 |
| Identifikator aplikacije | `com.vipring.app` |
| APK | `VIPRing-v0.2.1.apk` |
| Veličina | 33.828.593 bajta (32,26 MiB) |

SHA-256 kontrolni zbir potpisanog APK paketa v0.2.1:

```text
7D042665F0A5A8A6E62A82463E8BC5BFB03FD15412C708B066F66E96A557E865
```

Na Windowsu možete proveriti integritet preuzete datoteke komandom:

```powershell
Get-FileHash .\VIPRing-v0.2.1.apk -Algorithm SHA256
```

Vrednost treba da odgovara objavljenom kontrolnom zbiru za isto izdanje.

## Podrška

Probleme i predloge prijavite na [GitHub Issues](https://github.com/jovannedeljkovicatvss/VIPRing-Downloads/issues). Navedite model telefona, verziju Androida, verziju aplikacije i kratak opis problema, bez brojeva telefona ili drugih privatnih podataka.

MIT licenca ovog repozitorijuma odnosi se na javnu
dokumentaciju, a ne na APK paket ili privatni izvorni
kod VIP Ring aplikacije.

**Autor:** Jovan Nedeljković

Ovaj repozitorijum namenjen je opisu i distribuciji aplikacije. Izvorni kod aplikacije nije uključen.

---

<p align="center"><strong>VIP Ring · Važni pozivi na prvom mestu.</strong></p>
<p align="center"><a href="https://github.com/jovannedeljkovicatvss/VIPRing-Downloads/releases/latest">Preuzmi najnovije izdanje</a></p>
