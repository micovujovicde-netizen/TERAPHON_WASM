# TERAPHON WEB — centralna kontrolna lista

Stanje 4. decembra 2026. TERAPHON WEB je objavljen na https://play.teraphonia.com. [Produkcijski deploy](https://github.com/micovujovicde-netizen/TERAPHON_WASM/actions/runs/47247915758).

| Stavka | Fizički uređaj / produkcija | Automatizovana ili tehnička provjera |
|---|---|---|
| Reprodukcija muzike | 🟢 Korisnik potvrdio | Ranije provjere ostaju važeće |
| Aktivacija licence u TERA APK | 🟢 Korisnik prethodno potvrdio | Objavljeni potpisani APK upućuje na `play.teraphonia.com` i prihvata licencne pozive sa te adrese |
| SEARCH, MIX, FX u FREE režimu | 🟢 Zaključavanje potvrđeno u desktop Chromiumu na produkcijskim fajlovima | Chromium na kandidatu provjerava da svaka kontrola otvara licencni popup. Worker pretrage odbija neautorizovan zahtjev sa 403 |
| SETUP licencni popup | 🟢 Novi popup potvrđen u desktop Chromiumu | Chromium na kandidatu otvara licencni popup iz zupčanika |
| START FREE TRIAL | 🟡 Stvarni početak triala čeka provjeru na uređaju | Dugme potvrđeno u objavljenoj verziji. Prošao uz simulirani servis. Worker testira isti sedmodnevni rok kroz web i Android |
| ENTER LICENCE | 🟡 Aktivacija u browseru čeka provjeru na uređaju | Polje potvrđeno u objavljenoj verziji. Unos koda i aktivacija prošli uz simulirani servis |
| BUY LICENCE | 🟡 Stvarna kupovina čeka provjeru | Otvaranje ponude potvrđeno u objavljenoj verziji. Stvarna kupovina nije izvršena |
| CHECK TERA / sakrivanje banera | 🔴 Korisnik prijavio kvar | Chromium povezuje kandidata, sakriva baner i ne traži APK uz simulirani odgovor Tere |
| Samsung Internet ponovo preuzima APK | 🔴 Korisnik potvrdio kvar | Za potvrdu potreban Samsung Internet sa instaliranim i pokrenutim TERA APK-om |
| HELP | 🟡 Objavljeno, čeka fizički uređaj | Lokalizovano uputstvo je u kandidatu. Chromium otvara kompletan HELP |
| HOME iznad loadera | 🟢 Dugme potvrđeno u objavljenoj verziji | Lokalizovano dugme je u kandidatu. Chromium potvrđuje odredište |
| Prenos licence između browsera | 🟡 Nepotvrđeno na uređaju | Worker testira povezivanje bez trošenja dodatnog slota |
| Limit tri fizička uređaja | 🟡 Nepotvrđeno na uređajima | Worker automatski testira odbijanje četvrtog uređaja i opoziv browsera |
| Tera.exe | ⏳ Microsoftova validacija | Postojeći EXE |

## Mjesto nastavka

Licencni Worker radi na produkciji. Aditivna D1 migracija i objava Workera su prošle. Njegov GitHub Action je prijavio grešku u završnoj health provjeri, a zasebne provjere produkcije potvrdile su zdrav Worker, CORS i pristup novog neaktivnog browsera. WASM Action je prošao, a objavljeni fajlovi su provjereni u Chromiumu. Produkcijska pretraga bez licence vraća HTTP 403.

Na fizičkom uređaju još provjeriti CHECK TERA u Chromeu i Samsung Internetu, stvarni trial, postojeću licencu u oba browsera, otvaranje naplate i limit uređaja.
