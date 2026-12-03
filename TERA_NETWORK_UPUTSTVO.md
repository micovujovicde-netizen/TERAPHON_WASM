# TERA NETWORK — instalacija i povezivanje

**TERA NETWORK ide na uređaj na kojem je otvoren web player.** Postojeći
TERAPHON Receiver pokreni na uređaju koji je spojen na zvučnike. Oba uređaja
treba da budu na istoj privatnoj Wi-Fi ili Ethernet mreži.

## Pokretanje

- **Windows x64** — u meniju **CAST** izaberi **DOWNLOAD TERA NETWORK FOR WINDOWS** i pokreni `TeraNetwork.exe` i ostavi prozor otvoren dok šalješ zvuk.
- **Android** — instaliraj potpisani TERA NETWORK 1.1 na isti telefon ili tablet
  na kojem je otvoren web player. U **CAST** popupu pritisni **OPEN TERA NETWORK
  FOR ANDROID**, zatim u aplikaciji **START NETWORK**. Kad piše **Ready**,
  pritisni **RETURN TO PLAYER**. Servis ostaje aktivan u Android obavještenju.
- **APK za potpisivanje** — u [GitHub Actions](https://github.com/micovujovicde-netizen/TERAPHON_WASM/actions/workflows/tera-network.yml)
  otvori posljednji uspješni build i preuzmi **TERA-NETWORK-INSTALLERS**.
  Potpiši `TeraNetwork-unsigned.apk` svojim ključem. Za ažuriranje postojeće
  instalacije TERA NETWORK-a potreban je isti ključ. Paket je
  `com.teraphon.network`. Ako je prethodno korišćen testni APK s drugim
  potpisom, ukloni samo tu testnu instalaciju.

## Spajanje

1. Otvori [play.teraphonia.com](https://play.teraphonia.com/) nakon što novi WASM bude objavljen.
2. Otvori **CAST** i pritisni **ON**. Ako Chrome zatraži pristup lokalnoj
   mreži, dozvoli ga za ovaj sajt. Ako Chrome prijavi da je pristup blokiran,
   promijeni dozvolu za lokalnu mrežu u podešavanjima sajta pa ponovi **ON**.
3. Kod željenog Receivera pritisni **CONNECT** i upiši njegov četvorocifreni PIN.
   Zeleni **ON** se pojavi kad Receiver zaista povlači MASTER PCM i potvrdi reprodukciju.
4. Ponovi **CONNECT** za drugi Receiver. **DISCONNECT** prekida pojedinačnu
   vezu. Nakon posljednjeg prekida browser vraća lokalni MASTER zvuk.
5. **OFF** zaustavlja slanje i vraća lokalni zvuk. Receiver ostaje uključen.
6. **MUTE EXT PLAYERS** je dostupno uz Receiver koji potvrđuje podršku za tu komandu.

Ako Windows Firewall blokira zvuk, dozvoli dolazni TCP **17854** samo za **Private**
profil i **LocalSubnet**. Port **17853** služi browseru na istom uređaju.
Guest mreža sa izolovanim klijentima može blokirati otkrivanje i vezu.

## GitHub

Za postojeći WASM workflow arhiva se zove `TERAPHON_WASM_SOURCE.zip`.
Za novi workflow dodaju se `TERA_NETWORK_SOURCE.zip` i
`.github/workflows/tera-network.yml`. Workflow pravi EXE i nepotpisani APK kao
build artefakte. TERA NETWORK koristi zaseban servis i ne traži novi YouTube
helper.

Radio Classic reprodukuje zvuk lokalno. Kontrolne komande prema Receiverima
idu preko provjerenog TLS sertifikata. Postojeći Receiveri preuzimaju
nekomprimovani PCM preko HTTP-a na privatnoj mreži, uz nasumičnu adresu streama
i provjeru IP-a Receivera.
