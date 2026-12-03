# TERAPHON WEB — centralna kontrolna lista

Stanje 3. decembra 2026. Kandidat za objavu je u [PR-u #5](https://github.com/micovujovicde-netizen/TERAPHON_WASM/pull/5).

| Stavka | Fizički uređaj / produkcija | Automatizovana ili tehnička provjera |
|---|---|---|
| Reprodukcija muzike | 🟢 Korisnik potvrdio | Ranije provjere ostaju važeće |
| Aktivacija licence u TERA APK | 🟢 Korisnik prethodno potvrdio | Objavljeni potpisani APK upućuje na `play.teraphonia.com` i prihvata licencne pozive sa te adrese |
| SEARCH, MIX, FX u FREE režimu | 🔴 Otključani u staroj produkcijskoj verziji | Chromium na kandidatu provjerava da svaka kontrola otvara licencni popup. Worker pretrage odbija neautorizovan zahtjev sa 403 |
| SETUP licencni popup | 🔴 Stari popup u produkciji | Chromium na kandidatu otvara licencni popup iz zupčanika |
| START FREE TRIAL | 🔴 Korisnik prijavio kvar | Prošao uz simulirani servis. Worker testira isti sedmodnevni rok kroz web i Android |
| ENTER LICENCE | 🔴 Korisnik prijavio kvar u browseru | Unos koda i aktivacija prošli uz simulirani servis |
| BUY LICENCE | 🔴 Korisnik prijavio kvar | Otvaranje ponude prošlo uz simulirane servise. Stvarna kupovina nije izvršena |
| CHECK TERA / sakrivanje banera | 🔴 Korisnik prijavio kvar | Chromium povezuje kandidata, sakriva baner i ne traži APK uz simulirani odgovor Tere |
| Samsung Internet ponovo preuzima APK | 🔴 Korisnik potvrdio kvar | Za potvrdu potreban Samsung Internet sa instaliranim i pokrenutim TERA APK-om |
| HELP | 🔴 Stari sadržaj u produkciji | Lokalizovano uputstvo je u kandidatu. Chromium otvara kompletan HELP |
| HOME iznad loadera | 🔴 Nedostaje u produkciji | Lokalizovano dugme je u kandidatu. Chromium potvrđuje odredište |
| Prenos licence između browsera | 🟡 Nepotvrđeno na uređaju | Worker testira povezivanje bez trošenja dodatnog slota |
| Limit tri fizička uređaja | 🟡 Nepotvrđeno na uređajima | Worker automatski testira odbijanje četvrtog uređaja i opoziv browsera |
| Tera.exe | ⏳ Microsoftova validacija | Postojeći EXE |

## Mjesto nastavka

1. Objavljena verzija licencnog Workera sada prihvata produkcijski origin, ali web endpoint još vraća 404 jer je `WEB_DEVICE_LINK_ENABLED` isključen. Postojeći [workflow licencnog Workera](https://github.com/micovujovicde-netizen/TERAPHON-CF/actions/workflows/teraphon-license-deploy.yml) ima ručni unos za aditivnu D1 migraciju i uključivanje licence. Automatska provjera nije dozvolila njegovo pokretanje zbog produkcijske promjene prije završnih provjera i zasebnog odobrenja.
2. Nakon odobrenja pokrenuti taj unos, provjeriti CORS i odgovor za novi neaktivni browser bez kreiranja triala. Nakon ciljanih licencnih provjera objaviti WASM kroz postojeći workflow i provjeriti stvarni sadržaj na `play.teraphonia.com`.
3. Fizički provjeriti Chrome i Samsung Internet na istom Android uređaju, stvarni trial, aktivaciju, otvaranje naplate i limit uređaja prije zatvaranja liste.
