<p align="center">
  <img src="screenshots/01-landing.jpg" alt="Lacunio – pagina de prezentare" width="100%">
</p>

<h1 align="center">Lacunio</h1>
<p align="center"><b>Vezi lunar unde pierzi bani din facturi.</b></p>
<p align="center">
  <a href="https://lacunio.onrender.com"><b>▶ Demo live</b></a> &nbsp;·&nbsp;
  <a href="README.md">English</a> &nbsp;·&nbsp;
  <a href="#radarul-de-prețuri">Radarul de prețuri</a> &nbsp;·&nbsp;
  <a href="#capturi-de-ecran">Capturi de ecran</a> &nbsp;·&nbsp;
  <a href="#arhitectura">Arhitectura</a>
</p>

> **Codul sursă e privat.** Acest repository prezintă proiectul: ce face, cum e construit și cum arată. Accesul la cod
> se poate da la cerere (de exemplu pentru un interviu tehnic) – vezi [Contact](#contact).

---

## Ce este

Lacunio e o **automatizare a unui proces de business** pentru firmele din România: automatizează auditul lunar al
facturilor pe care firma le **emite și le primește prin e-Factura** (sistemul ANAF, UBL 2.1 / CIUS-RO). Compară fiecare lună cu cele dinainte, cu contractele
firmei și cu registrele publice și arată **unde se pierd bani** – fiecare constatare cu liniile de factură exacte din
care a fost calculată.

Când facturile nu pot lămuri singure un lucru (scumpirea aceasta a fost acceptată?), Lacunio întreabă – o singură dată.
Răspunsul devine regulă și întrebarea nu se mai pune. Când găsește o problemă, **propune** ce e de făcut (de exemplu un
email gata scris, prin care ceri furnizorului o notă de credit); nu trimite, nu emite și nu modifică nimic singur.

E gândită pentru firme cu multe facturi recurente: mentenanță, pază, curățenie, închirieri, IT, abonamente.

### Unde se folosește AI

- **Citește singură documentele:** contractele încărcate ca PDF, Word sau poze scanate sunt citite automat cu OCR pe
  rețele neuronale (Tesseract, modele LSTM, 8 limbi), inclusiv scanări strâmbe, cu zgomot sau întoarse; apoi tarifele,
  datele, indexarea și preavizul sunt extrase și legate de facturi.
- **Model de limbaj, opțional:** aceeași citire a contractelor poate trece printr-un LLM (API Anthropic, ieșire
  structurată), implementată și testată, oprită pe demo-ul public.
- **Nu pentru bani:** fiecare sumă vine din reguli fixe și SQL, verificabile rând cu rând – un model nu decide niciodată
  ce s-a pierdut.

## Încearcă

> **O prezentare a ideii, nu un serviciu public.** Site-ul e o prezentare funcțională a ideii, cu date fictive.
> Crearea de conturi e oprită intenționat: facturile reale conțin date personale și financiare, iar primirea lor ar
> cere un operator legal, un acord de prelucrare cu fiecare firmă și găzduire cu copii de siguranță (GDPR).

**[lacunio.onrender.com](https://lacunio.onrender.com) → „Încearcă demo”** – fără cont și fără email. Demo-ul deschide
două firme fictive, cu 15 luni de facturi, și un tur ghidat prin fiecare ecran, în română sau engleză.

<sub>Găzduit pe un plan gratuit: după 15 minute fără vizite serverul „adoarme”, iar prima deschidere durează cam un minut.
Toate firmele, partenerii și facturile din demo sunt fictive.</sub>

<p align="center"><img src="screenshots/03-report.png" alt="Raportul lunar" width="100%"></p>

## Ce găsește

Aproximativ **75 de verificări deterministe**, în cinci categorii:

| | Categoria | Exemple |
|---|---|---|
| **A** | **Bani neîncasați** | ai lucrat, dar lipsește de pe factură; o lună sărită; un client facturat sub contract sau sub ce plătesc ceilalți; o factură stornată și nefacturată din nou; virgula mutată pe factura ta |
| **B** | **Bani plătiți degeaba** | aceeași factură primită de două ori (și cu alt număr), aceeași perioadă facturată de două ori, un abonament anulat care tot vine, un avans nescăzut, un furnizor peste tariful din contract, același articol mai ieftin la alt furnizor |
| **C** | **Marjă erodată** | furnizorul s-a scumpit, prețul tău către client nu; un articol revândut sub cost; reduceri care tot cresc |
| **D** | **Risc** | cont bancar nou pe factura unui furnizor, furnizor sau client inactiv la ANAF, cote de TVA care nu se potrivesc cu data livrării, totaluri care nu se leagă, curs valutar departe de cel BNR, factură trimisă târziu în e-Factura sau respinsă |
| **E** | **Revizuire cerută** | prețuri neschimbate de mult timp deși inflația (IPC, INS) a crescut, un contract care se prelungește automat curând, un client care cumpără mai puțin, un client de care depinzi prea mult |

Fiecare constatare e urmărită prin **trei numere care nu se amestecă niciodată**: *Identificat* (calculat de Lacunio),
*Confirmat* (verificat de om) și, separat, *Se pierde încă, pe lună* (calculat: pierderile care se repetă și nu sunt încă
îndreptate, cu proiecția pe 12 luni, care ține cont de perioada de facturare a fiecărui articol și se oprește la sfârșitul
tarifului din contract; nimic de completat de mână). Nu există un total „recuperat”: facturile nu arată plățile. În schimb,
o problemă confirmată **se închide singură** când facturile lunilor următoare arată îndreptarea (o notă de credit, factura
lipsă, prețul revenit), cu documentul alături, pentru contabil; una rezolvată fără document se închide cu un clic („Am
rezolvat altfel”), iar o problemă care revine e semnalată din nou.

## Pe lângă constatări

- **Ce faci luna asta** – o singură listă de acțiuni făcută din constatări (întâi riscurile, apoi banii de cerut, de
  încasat sau de negociat), fiecare cu dovada și pasul următor: răspunde, copiază emailul propus, facturează sau verifică.
- **Unde poți scumpi** – clienții la care prețul a rămas în urma inflației, a celorlalți clienți sau a contractului, cu
  câștigul pe an, motivul în cifre, o simulare („+5% la prețurile sub inflație”) și emailul către client.
- **Furnizorii tăi și Cere banii înapoi** – cât ai plătit fiecărui furnizor, fiecare scumpire față de inflație și un
  singur email pe furnizor pentru tot ce ți-a facturat peste ce era datorat.
- **Clienții tăi** – facturat, partea din venit, reducerile, prețurile crescute sau scăzute, costul văzut în facturi.
- **Abonamente** – registrul a tot ce se plătește lunar sau periodic, suprapunerile și reînnoirile care urmează.
- **Marfă și licențe** – ce cumperi ca să vinzi mai departe față de ce ajunge pe facturile tale: licențe plătite
  și nefacturate nimănui, o achiziție pentru un client (după adresa de livrare sau comandă) nerefacturată, marfă care nu
  iese din stoc; același produs legat și sub alt nume sau în alt ambalaj (bax, rolă la metru), întrebat o dată când nu e sigur.
  Mai multe facturi se reconciliază deodată (flux maxim de cost minim, scris de mână), materialele unei lucrări sunt judecate
  împreună, întârzierea obișnuită a refacturării se învață pe client, iar orice învață Lacunio se poate corecta sau anula.
- **Scadențe** – ce ai de încasat și de plătit în următoarele 30 de zile, pe săptămâni.
- **Contracte** – tarifele din contracte (cu indexare anuală) verificate față de facturi; contractele se pot **citi
  automat** din PDF, Word sau scanări (OCR în 8 limbi), cu părțile nesigure semnalate.
- **Pachetul lunii** – un PDF pentru contabil cu tot ce s-a confirmat; câte un dosar PDF și Excel pentru fiecare constatare.
- **Evoluție** – cifrele lună de lună și bilanțul anului.

## Radarul de prețuri

Lacunio verifică și, în mod automat, dacă produsele de pe facturile furnizorilor se găsesc mai ieftin în altă parte. Un
robot separat, **radarul de prețuri**, caută același produs în magazinele online din România și în achizițiile publice din
**SEAP** (ce a plătit statul), iar ecranul Furnizori arată prețul pieței, economia pe an și argumentul gata scris pentru
furnizor.

- **Același produs, nu unul asemănător.** Fiecare denumire de produs primește o amprentă: cod de bare, cod de model,
  marcă, mărime și pachet, original sau compatibil, parfum sau variantă. O potrivire e *identică* (același cod de bare),
  *sigură* (același cod de model puternic, aceeași marcă și stare) sau *probabilă* – și doar atunci utilizatorul e
  întrebat o dată: „E același produs?”.
- **Gândit să meargă gratuit.** Indexul de produse se face din hărțile site-urilor, cataloagele publice ale magazinelor
  (WooCommerce, Gomag) și arhiva Common Crawl (interogată cu DuckDB), stă într-o bază SQLite comprimată și se caută local;
  un magazin e întrebat doar de prețul de azi al unui produs anume. Prețurile se citesc doar din datele structurate
  schema.org, pe bucată și fără TVA, ca pe factură.
- **Privat din proiectare.** Din Lacunio pleacă doar codurile produselor (marca, codul de model, codul de bare) –
  niciodată denumirea de pe factură, firma, furnizorul, prețul sau cantitatea. Un job GitHub Actions actualizează
  săptămânal prețurile și le publică în baza de date; când deschizi pagina, nu pleacă nicio cerere spre magazine.
- **Politicos și legal.** Respectă robots.txt, lasă pauze între cereri, are un buget săptămânal pe magazin, nu folosește
  proxy-uri sau deghizări, respectă rezervarea pentru extragerea de date (TDM) din legea europeană, iar pagina publică
  `/radar` explică cum îl poate opri un site.

## Capturi de ecran

| | |
|---|---|
| ![Constatări](screenshots/04-findings.png) **Constatări**, fiecare cu dovada alături | ![Întrebări](screenshots/05-questions.png) **Întrebări** – puse o dată, apoi ținute minte |
| ![Unde poți scumpi](screenshots/06-where-to-raise-prices.png) **Unde poți scumpi**, cu simulare | ![Furnizori](screenshots/07-suppliers-claims.png) **Furnizori** și banii de cerut înapoi |
| ![Abonamente](screenshots/08-subscriptions.png) **Registrul abonamentelor** | ![Evoluție](screenshots/09-trends.png) **Evoluția** lună de lună |
| ![Contracte](screenshots/10-contracts.png) **Contractele**, verificate față de facturi | ![Tur ghidat](screenshots/11-guided-tour.png) **Turul ghidat** pentru cine intră prima dată |
| ![Marfă și licențe](screenshots/16-goods-and-licences.png) **Marfă și licențe** – ce cumperi față de ce facturezi | |
| ![Aspect întunecat](screenshots/12-report-dark.png) **Aspect întunecat** | ![Engleză](screenshots/15-report-english.png) Interfața în **engleză** |

<p align="center">
  <img src="screenshots/13-mobile-report.png" alt="Telefon – raport" width="32%">
  &nbsp;
  <img src="screenshots/14-mobile-questions.png" alt="Telefon – întrebări" width="32%">
</p>
<p align="center"><sub>Merge de la telefoane de 360 px până la cele mai mari ecrane.</sub></p>

## Arhitectura

```mermaid
flowchart LR
    SPV["ANAF e-Factura (SPV)<br/>OAuth 2.0"] --> API
    Upload["Încărcare XML / ZIP"] --> API
    UI["Aplicația web<br/>React + TypeScript"] <--> API["Serverul API<br/>Python · FastAPI"]
    API --> Engine["Motorul de audit<br/>reguli fixe + SQL"]
    Engine --> DB[("PostgreSQL<br/>Row-Level Security<br/>pe firmă")]
    API --> Reg["Registre publice<br/>ANAF · cursuri BNR · inflație INS"]
    API --> Docs["PDF și Excel<br/>dosare, pachetul lunii, export"]
    API --> OCR["Cititorul de contracte<br/>PDF · Word · OCR (Tesseract)"]
    Radar["Radarul de prețuri<br/>magazine online · SEAP<br/>job săptămânal"] -->|prețurile pieței| DB
```

- **Determinist, prin construcție.** Fiecare verificare e o regulă fixă aplicată datelor din facturi, verificabilă rând cu
  rând: aceleași facturi dau mereu aceleași constatări. Sumele nu sunt calculate niciodată de un model de limbaj.
- **Izolarea o face baza de date, nu codul.** Fiecare cerere rulează cu un rol restrâns, cu firma curentă pusă pe
  conexiune; politicile Row-Level Security din PostgreSQL filtrează fiecare tabel.
- **Un singur motor, două baze de date.** Aceleași verificări rulează pe SQLite (linia de comandă, teste) și pe PostgreSQL
  (server); un test verifică dacă dau aceleași constatări.

## Tehnologii

| Zona | Tehnologii |
|---|---|
| Server | Python, FastAPI, Uvicorn, psycopg 3, lxml, Jinja2 |
| Baza de date | PostgreSQL 17 (Row-Level Security, triggere, funcții SECURITY DEFINER), SQLite |
| Interfața | React, TypeScript, Vite – fără bibliotecă de componente, sistem de design propriu (luminos/întunecat) |
| Documente | ReportLab (PDF), openpyxl (Excel) |
| AI și documente | Tesseract OCR (modele LSTM pe rețele neuronale, 8 limbi), extragere opțională cu LLM (API Anthropic, ieșire structurată), PDFium, extragere pe bază de reguli |
| Integrări | ANAF e-Factura prin OAuth 2.0 (implementată și testată cu un server ANAF simulat), registrul public ANAF, cursurile BNR, indicele prețurilor de consum INS |
| Securitate | scrypt, criptare Fernet, CSP/HSTS, Have I Been Pwned (k-anonimitate) |
| Infrastructură | Docker, Render (Frankfurt), Neon PostgreSQL (Frankfurt), GitHub Actions |
| Radarul de prețuri | SQLite, DuckDB (indexul Common Crawl), Playwright, hărțile site-urilor, date structurate schema.org, GitHub Actions |
| Teste și calitate | pytest, fuzzing, Bandit, pip-audit, npm audit, Gitleaks, OWASP ZAP |

## Ce merită remarcat tehnic

- **Securitate**
  - parolele, păstrate ca amprentă scrypt; parolele slabe și cele scurse sunt refuzate (listă locală + verificare prin
    k-anonimitate);
  - cookie-uri de sesiune `HttpOnly`, `Secure`, `SameSite=Strict`, cu prefixul `__Host-`; Content-Security-Policy strictă
    și HSTS;
  - frânele împotriva ghicitului parolelor țin în baza de date; conturile bancare de pe facturi sunt păstrate criptat;
  - rolurile bazei de date întărite (fără acces public, fără tabele temporare, limite de timp și de conexiuni pe rol), iar
    un test verifică că fiecare tabel cu date de firmă are Row-Level Security;
  - Gitleaks caută în fiecare noapte secrete scăpate în tot istoricul Git;
  - un jurnal de activitate pe cont, în care se poate doar adăuga: aplicația nu-l poate modifica;
  - citirea XML/ZIP întărită (fără DTD sau entități externe, limite de mărime și împotriva „bombelor” de dezarhivare),
    încercată cu mii de fișiere stricate și răuvoitoare;
  - teste automate care verifică dacă **fiecare** adresă a API-ului are paznic și refuză străinii, inclusiv autorizarea
    la nivel de obiect (OWASP API1 / BOLA);
  - CUI-ul unei firme nu ajunge niciodată: fiecare firmă e legată de contul care a adăugat-o, iar conectarea automată la
    e-Factura întreabă ANAF, înainte să păstreze vreo cheie, dacă certificatul folosit are drept pe SPV-ul acelui CUI – fără
    drept nu se păstrează nimic, nu se aduce nicio factură, iar încercarea rămâne în jurnal.
- **Protecția datelor (GDPR)** – exportul datelor în JSON și Excel, ștergerea contului sau a unei firme, politica de confidențialitate,
  termenii și acordul de prelucrare; administratorul vede conturile, niciodată firmele sau facturile altora.
- **Teste** – 737 de teste automate, un generator de facturi fictive cu probleme plantate (și îndreptările lor din lunile
  următoare) și o probă de volum cu 7.560 de facturi, ca alarmele false să rămână puține.
- **Integrare continuă** – în fiecare noapte în care s-a schimbat codul Python (testele pe PostgreSQL 17, Bandit, pip-audit, Gitleaks),
  săptămânal o scanare OWASP ZAP, iar npm audit și construirea interfeței când se schimbă interfața; sarcini programate țin la zi cursurile BNR și indicele inflației INS.
- **Viteză** – rezultatele ținute minte pe firmă și invalidate de triggere la orice schimbare; la o firmă cu 7.560 de
  facturi, primul raport a scăzut de la 139 s la circa 1 s; verificările unei luni fac acum cu o treime mai puține drumuri
  până la baza de date (281 → 183).
- **Detalii de produs** – română și engleză peste tot (inclusiv emailuri și PDF-uri), aspect luminos și întunecat, tur
  ghidat și „Anulează” pentru un răspuns sau o încărcare făcute din greșeală.

## În cifre

| | |
|---|---|
| Verificări | ~75 |
| Adrese API | 75 |
| Teste automate | 737 |
| Python | ~37.000 de rânduri |
| TypeScript | ~16.400 de rânduri |
| Limbile interfeței | 2 (română, engleză) |
| Limbile contractelor | 8 |

## Contact

**Robert Serban** – serbanrobert43@yahoo.com

Codul sursă e privat. Pentru un interviu tehnic pot da acces de citire la repository.

---

<sub>© 2026 Robert Serban. Toate drepturile rezervate. Vezi [LICENSE](LICENSE).</sub>
