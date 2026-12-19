# Traženje recenzija za male obrte (n8n) / Review Requests for Small Businesses (n8n)

> Part of my broader [n8n Automation Portfolio (8 production-grade workflows)](https://github.com/silvio-meter/n8n-portfolio).

Samostalni n8n workflow koji nekoliko dana nakon obavljenog posla pošalje pristojan poziv na Google recenziju. Čita retke iz Google tablice, šalje poruku klijentu preko Gmaila i rezultat upisuje u isti redak, tako da se nikome ne šalje dvaput.

Ako za posao u zadanom roku nema ispravnog emaila, workflow ne nagađa. Javi vlasniku i redak označi s `ZA PROVJERU` da to netko pregleda.

A self-hosted n8n workflow that emails a polite Google review request a few days after a completed job. It reads rows from a Google Sheet, emails the client by Gmail, and writes the result back to the same row so nobody is asked twice.

If a job in the chosen window has no valid email, the workflow does not guess. It emails the owner and marks the row `ZA PROVJERU` for a person to check.

## Kako radi / How it works

1. **Schedule Trigger** radi svaki dan u 10:00 po `Europe/Zagreb`. **Manual Trigger** omogućuje jednokratno pokretanje u editoru (**Execute workflow**) ili naredbom `n8n execute --id=<workflow-id>`. / **Schedule Trigger** runs every day at 10:00 in `Europe/Zagreb`. **Manual Trigger** lets you click **Execute workflow** in the editor, or run `n8n execute --id=<workflow-id>` from the CLI, to run it once immediately.
2. **Ucitaj poslove** čita sve retke s kartice `Recenzije`. / **Ucitaj poslove** reads every row from the Google Sheet tab `Recenzije`.
3. **Filtriraj za recenziju** zadržava samo retke kod kojih vrijedi sve ovo / keeps only rows where all of this is true:
   - `datum_usluge` je prije 1 do 3 dana (računato u `Europe/Zagreb`, kao `YYYY-MM-DD`). Raspon mijenjate konstantama `DANA_OD` i `DANA_DO` na vrhu čvora. / `datum_usluge` is 1 to 3 days ago (computed in `Europe/Zagreb`, as `YYYY-MM-DD`). Change the window with the `DANA_OD` and `DANA_DO` constants at the top of the node.
   - `recenzija_poslana` (ošišano, velikim slovima) nije `DA` i nije `ZA PROVJERU` / `recenzija_poslana` (trimmed, uppercase) is not `DA` and not `ZA PROVJERU`
   Zatim provjerava format polja `email`, postavlja `kontakt_valjan` na `true` ili `false` i (kad je email ispravan) slaže kratki formalni poziv na hrvatskom (`Vi`) s imenom klijenta, uslugom, datumom (`DD.MM.YYYY.`), imenom obrta i poveznicom na Google recenziju. / It then checks the `email` format, sets `kontakt_valjan` to `true` or `false`, and (when the email is valid) builds a short formal Croatian request (`Vi`) with the client name, service, date (`DD.MM.YYYY.`), the business name and the Google review link.
4. **Ima li valjan email?** dijeli rad na dva kraka / splits the work in two:
   - Ako je email ispravan, **Posalji zahtjev** šalje Gmail klijentu, zatim **Oznaci kao poslano** ažurira taj redak (`recenzija_poslana = DA`, `vrijeme_slanja` = vrijeme u `Europe/Zagreb`). / If the email is valid, **Posalji zahtjev** sends the Gmail message to the client, then **Oznaci kao poslano** updates that row (`recenzija_poslana = DA`, `vrijeme_slanja` = the time in `Europe/Zagreb`).
   - Ako email nedostaje ili nije ispravan, **Obavijest za provjeru** šalje poruku na `YOUR_OWNER_EMAIL` s ID-om posla, imenom, datumom i razlogom, zatim **Oznaci za provjeru** ažurira redak (`recenzija_poslana = ZA PROVJERU`, `napomena = Nedostaje ili nije ispravan email`). / If the email is missing or invalid, **Obavijest za provjeru** emails `YOUR_OWNER_EMAIL` with the job ID, client name, date and the reason, then **Oznaci za provjeru** updates that row (`recenzija_poslana = ZA PROVJERU`, `napomena = Nedostaje ili nije ispravan email`).
5. Retci već označeni s `DA` ili `ZA PROVJERU`, te retci izvan prozora od 1 do 3 dana, ostaju netaknuti. Zato se zahtjev nikome ne šalje dvaput. / Rows already marked `DA` or `ZA PROVJERU`, and rows outside the 1 to 3 day window, are left untouched. That is what stops a second request.

Čvorovi za ažuriranje Google tablice `id_posla` uvijek čitaju iz **Filtriraj za recenziju**, ne iz Gmail izlaza. Gmail send zamijeni JSON stavke vlastitim odgovorom, pa sljedeći čvor ne smije ovisiti o `$json.id_posla`. / The Google Sheets update nodes always read `id_posla` from **Filtriraj za recenziju**, not from the Gmail output. Gmail send replaces the item JSON with its own response, so a later node must not rely on `$json.id_posla`.

## Primjerni podaci / Sample data

Datoteke u `samples/` jasno su izmišljene i označene s `PRIMJER / TESTNI PODACI`. To nisu stvarni poslovi. Imena i adrese `@example.com` su zamjenski podaci. / The files in `samples/` are clearly fictional and labelled `PRIMJER / TESTNI PODACI`. They are not real jobs. The names and `@example.com` addresses are placeholders.

Uzoračni datumi tretiraju **30.11.2026.** kao "danas", pa je **29.11.2026.** prije 1 dan, **27.11.2026.** prije 3 dana, a **30.11.2026.** je prestariji (još danas). Kad testirate na drugi dan, pomaknite datume u tablici prema stvarnom danu u `Europe/Zagreb`. / The sample dates treat **30.11.2026.** as "today", so **29.11.2026.** is 1 day ago, **27.11.2026.** is 3 days ago, and **30.11.2026.** is too recent (still today). When you test this live on another day, change those dates in the sheet to match the real date in `Europe/Zagreb`.

- `samples/recenzije-primjer.csv`: pet početnih redaka za karticu `Recenzije`. / five starting rows to paste into the `Recenzije` tab.
  - `R-001` i `R-002`: obavljeni poslovi prije 1 odnosno 3 dana, s ispravnim emailom (`recenzija_poslana = NE`). Workflow treba poslati zahtjev i postaviti `DA`. / completed jobs 1 and 3 days ago, with a valid email (`recenzija_poslana = NE`). The workflow should email the client and set `DA`.
  - `R-003`: posao u prozoru, ali je `recenzija_poslana = DA` već postavljeno. Preskače se, da se vidi da se zahtjev ne šalje dvaput. / in the window, but `recenzija_poslana = DA` already. Skipped, to show that a request is never sent twice.
  - `R-004`: posao u prozoru, s neispravnim emailom. Vlasnik dobije obavijest, a redak postaje `ZA PROVJERU`. / in the window, with an invalid email. The owner gets an alert and the row becomes `ZA PROVJERU`.
  - `R-005`: ispravan email, ali je usluga obavljena danas. Preskače se jer je prestarija. / a valid email, but the job was completed today. Skipped, because it is too recent.
- `samples/primjer-izlaza.csv`: istih pet redaka nakon pokretanja u 10:00 na 30.11.2026. U živom testu `vrijeme_slanja` bit će stvarno vrijeme izvršenja. / the same five rows after a run at 10:00 on 30.11.2026. In a live test, `vrijeme_slanja` will be the actual run time.

Adrese `@example.com` ne stižu u pravi sandučić. Za test od kraja do kraja privremeno stavite vlastitu adresu u `R-001` i `R-002`, vlasničku u `YOUR_OWNER_EMAIL`, a stvarnu Google poveznicu u `YOUR_GOOGLE_REVIEW_LINK`. / `@example.com` addresses will not reach a real inbox. For an end-to-end test, temporarily put your own address in `R-001` and `R-002`, your owner address in `YOUR_OWNER_EMAIL`, and your real Google review link in `YOUR_GOOGLE_REVIEW_LINK`.

## Pokretanje / Run it yourself

1. Pokrenite n8n u Dockeru / Start n8n with Docker:
   ```
   docker run -d --name n8n -p 5678:5678 -e GENERIC_TIMEZONE=Europe/Zagreb -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. Otvorite http://localhost:5678 i uvezite `workflow.json`. / Open http://localhost:5678 and import `workflow.json`.
3. Napravite Google tablicu s karticom `Recenzije` i točno ovim zaglavljem / Create a Google Sheet with a tab named `Recenzije` and this exact header row:
   ```
   id_posla, ime_klijenta, email, datum_usluge, usluga, recenzija_poslana, vrijeme_slanja, napomena
   ```
   Zalijepite retke iz `samples/recenzije-primjer.csv` (i prilagodite datume ako ne testirate prema 30.11.2026.). / Paste the rows from `samples/recenzije-primjer.csv` (and adjust the dates if you are not testing against 30.11.2026.).
4. Dodajte vlastite vjerodajnice i zamijenite placeholdere / Add your own credentials and replace the placeholders:
   - Google Sheets OAuth račun. ID tablice stavite u `YOUR_GOOGLE_SHEET_ID` (u **Ucitaj poslove**, **Oznaci kao poslano** i **Oznaci za provjeru**). / Google Sheets OAuth account. Put the spreadsheet ID in `YOUR_GOOGLE_SHEET_ID` (in **Ucitaj poslove**, **Oznaci kao poslano** and **Oznaci za provjeru**).
   - Gmail OAuth račun (za poruku klijentu i vlasniku). / Gmail OAuth account (used to email the client and the owner).
   - Vlastitu adresu za pregled stavite u `YOUR_OWNER_EMAIL` u **Obavijest za provjeru**. / Put your own review address in `YOUR_OWNER_EMAIL` in **Obavijest za provjeru**.
   - Vidljivi naziv obrta stavite u `YOUR_BUSINESS_NAME` na vrhu **Filtriraj za recenziju**. / Put the visible business name in `YOUR_BUSINESS_NAME` at the top of **Filtriraj za recenziju**.
   - Poveznicu na Google recenziju stavite u `YOUR_GOOGLE_REVIEW_LINK` na vrhu istog čvora. / Put the Google review link in `YOUR_GOOGLE_REVIEW_LINK` at the top of the same node.
5. Kliknite **Execute workflow**. Ne morate čekati 10:00. Usporedite karticu `Recenzije` s `samples/primjer-izlaza.csv` i provjerite poslane Gmail poruke. / Click **Execute workflow**. You do not have to wait until 10:00. Check the `Recenzije` tab against `samples/primjer-izlaza.csv`, and check the sent Gmail messages.

Za automatski jutarnji rad spremite i objavite workflow. / To run every morning automatically, save and publish the workflow.

## Dodatne mogućnosti u produkciji / Optional production changes

Jednostavan sljedeći korak je jedan podsjetnik nakon npr. 7 dana, ali samo ako klijent još nije odgovorio. Za to dodajte stupac (npr. `odgovor_zaprimljen` ili datum prvog slanja već imate u `vrijeme_slanja`) i drugi, uži filter koji šalje kraću poruku samo redcima s `DA` kojima je od `vrijeme_slanja` prošlo dovoljno dana, a odgovor još nije zabilježen. U ovom demu to namjerno nije uključeno, da tok ostane pregledan i da se nikome ne šalje dvaput bez jasnog pravila. / A simple next step is one follow-up after e.g. 7 days, but only if the client has not answered yet. Add a column (for example `odgovor_zaprimljen`, or use `vrijeme_slanja` as the first send time) and a second, narrower filter that sends a shorter message only to `DA` rows where enough days have passed and no reply has been recorded. This demo leaves that out on purpose, so the flow stays easy to follow and nobody is messaged twice without a clear rule.

Prozor od 1 do 3 dana možete suziti ili proširiti konstantama `DANA_OD` i `DANA_DO`. / You can narrow or widen the 1 to 3 day window with the `DANA_OD` and `DANA_DO` constants.

## Alati / Tools

n8n (self-hosted, Docker), Schedule Trigger, Manual Trigger, Google Sheets, Code nodes, If logic, Gmail.

## Autor / Author

Silvio Meter, LOGOSOM, Osijek, Croatia. [LinkedIn](https://www.linkedin.com/in/silviometer/)
