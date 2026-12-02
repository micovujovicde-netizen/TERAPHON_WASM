# TERAPHON WASM i TERA NETWORK — izvještaj o testovima

WASM je izgrađen komandom `./gradlew wasmJsBrowserDistribution`. Kao baza je korišćen priloženi `TERAPHON_WASM_WELCOME.zip`, jer zasebni `TERAPHON_WASM_AUDIOPHILES.zip` nije bio dostupan. Vraćeno je traženo AUDIOPHILES obavještenje sa aktivnim linkom. Referenca za mrežni protokol je Android TERAPHON 0.2.247. Test Windows protokola koristi Go Receiver iz `TERA_SOURCE.zip` za TERA 1.13. Nema promjena na objavljenom sajtu.

| Provjera | Rezultat |
|---|---|
| WASM build i Chromium na 800 × 1160 i 390 × 844 | Prošli prikaz, Billboard, Cloud playlist/BMQ, lokalni folderi, radio, MIX/AUTOMIX, FX, ANNOUNCER i CAST/NETWORK UI. |
| CAST do Receivera | Chromium je preko stvarnog TERA NETWORK servisa unio PIN, prikazao ON i poslao obrađeni PCM originalnoj Windows Go implementaciji Receiver protokola. Receiver je pokrenut na Linuxu sa zamjenskim audio izlazom za test. |
| MASTER, AUTOMIX, FX i ANNOUNCER | Test je provjerio PCM uz aktivne FX, prelaz između dva WAV izvora i zaseban signal ANNOUNCER-a. Nakon prekida posljednje veze provjeren je povrat lokalnog zvuka. |
| Dva Receivera i sigurnost | Dva simulirana Receivera sa TLS-om primila su isti PCM. Testovi su odbili pogrešan PIN, fingerprint, origin i token. Prošao je prekid jedne veze bez prekida druge i ponovno povezivanje zapamćenim tokenom. |
| MUTE EXT PLAYERS | Provjereno na simuliranom Receiveru koji podržava owner API. Provjerena Windows Go verzija nema taj API. Kontrola se prikazuje samo za Receiver koji potvrdi podršku. |
| Windows EXE i Android APK | Izgrađeni Windows amd64 EXE, testni APK i APK za potpisivanje. Testni APK ima razvojni potpis. |
| Fizički Windows i Android Receiveri | SSDP/mDNS otkrivanje, preuzimanje Receivera od drugog pošiljaoca i izlaz na stvarni uređaj čekaju provjeru na fizičkoj mreži. Test je otkrivanje pokrio ubacivanjem opisa Receivera. |
| Pozadinska reprodukcija i produkcija | Zaključavanje ekrana i dugotrajni rad EXE/APK na Windowsu i Androidu nijesu testirani. HTTPS integracioni test koristi lokalno testno okruženje i prosljeđuje loopback zahtjeve stvarnom servisu. Produkcijski tok dozvole za lokalnu mrežu treba provjeriti na uređajima. |

Kontrolne komande prema Receiverima koriste TLS uz provjeru fingerprinta. PCM prema postojećim Receiverima ide preko lokalnog HTTP-a zbog kompatibilnosti s njihovim protokolom. RADIO CLASSIC koji zbog CORS-a zaobilazi Web Audio ostaje lokalni. Napomena AUDIOPHILES upućuje korisnika na Android aplikaciju.
