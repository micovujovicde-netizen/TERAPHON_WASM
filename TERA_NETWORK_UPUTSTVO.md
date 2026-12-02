# TERA NETWORK — instalacija i povezivanje

**TERA NETWORK ide na uređaj na kojem je otvoren web player.** Postojeći
TERAPHON Receiver pokreni na uređaju koji je spojen na zvučnike. Oba uređaja
treba da budu na istoj privatnoj Wi-Fi ili Ethernet mreži.

## Pokretanje

- **Windows x64** — u meniju **CAST** izaberi **DOWNLOAD TERA NETWORK FOR WINDOWS** i pokreni `TeraNetwork.exe` i ostavi prozor otvoren dok šalješ zvuk.
- **Android** — za probu instaliraj `TeraNetwork-test.apk`. Otvori TERA NETWORK,
  pritisni **START NETWORK**, pa **OPEN WEB PLAYER**. Android servis radi iz
  obavještenja i možeš ga tamo zaustaviti.
- **APK za distribuciju** — potpiši `TeraNetwork-unsigned.apk` prije objave.
  TERA NETWORK je samostalna aplikacija sa paketom `com.teraphon.network`.
  Ako prelaziš sa testnog APK-a na APK sa drugim potpisom, prethodno ukloni
  samo testnu instalaciju TERA NETWORK-a.

## Spajanje

1. Otvori [play.teraphonia.com](https://play.teraphonia.com/) nakon što novi WASM bude objavljen.
2. Otvori **CAST** i pritisni **REFRESH RECEIVERS**. Dozvoli pristup lokalnoj mreži
   sajtu ako browser to zatraži.
3. Kod željenog Receivera pritisni **CONNECT** i upiši njegov četvorocifreni PIN.
   Zeleni **ON** se pojavi kad Receiver zaista povlači MASTER PCM i potvrdi reprodukciju.
4. Ponovi **CONNECT** za drugi Receiver. **DISCONNECT** prekida pojedinačnu
   vezu. Nakon posljednjeg prekida browser vraća lokalni MASTER zvuk.
5. **MUTE EXT PLAYERS** je dostupno uz Receiver koji potvrđuje podršku za tu komandu.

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
