# Baltic Cooler Service Management System – viena HTML faila versija

**Versija 2.1.0 · Firebase / lokālais režīms · 2026. gada novembris**

## 1. Komplekta saturs

| Fails | Kam tas vajadzīgs |
|---|---|
| `baltic-cooler-service-management.html` | Visa lietotne vienā failā: 11 moduļi, Excel eksports, demo dati, logotips un fonti. Instalācija nav vajadzīga. |
| `firestore.rules` | Datubāzes drošības noteikumi. Tos vienu reizi ielīmē Firebase konsolē. |
| `INSTRUKCIJA.md` | Šī instrukcija. |

Lietotnei ir divi darba režīmi:

- **Firebase režīms** ir domāts reālam darbam. Dati glabājas Google Cloud Firestore datubāzē, un visi datori, kas izmanto vienu un to pašu Firebase projektu, redz izmaiņas reāllaikā (parasti 1 sekundes laikā).
- **Lokālais demo režīms** ir domāts izmēģināšanai un apmācībai. Dati glabājas tikai šī datora pārlūkā.

## 2. Ātra izmēģināšana (2 minūtes, bez Firebase)

1. Atveriet `baltic-cooler-service-management.html` ar Chrome vai Edge (dubultklikšķis).
2. Izvēlieties **Use local demo mode**.
3. Izveidojiet administratora kontu. Parolei jābūt vismaz 10 rakstzīmes garai.
4. Atveriet **Admin › Data & backup › Load demo data**. Tiek ielādēti 2026. gada 41.–45. nedēļas dati un demo lietotāji, piemēram, `manager`, `lead.tech` un `tv.adazi` ar paroli `Culligan2026!`.
5. Ja atverat to pašu failu otrā cilnē, abas cilnes sinhronizējas reāllaikā. Uz cita datora lokālie dati nav redzami.

## 3. Firebase iestatīšana (vienu reizi, ~15 minūtes)

### 3.1. Izveidojiet projektu

1. Atveriet <https://console.firebase.google.com> un piesakieties ar Google kontu. Ieteicams izmantot uzņēmuma kontu, nevis personīgo.
2. Nospiediet **Create a project** un ievadiet nosaukumu, piemēram, `bcs-adazi`. Google Analytics nav vajadzīgs.
3. Projekts sākas ar bezmaksas **Spark** plānu. Maksājumu karti nepievienojiet. Tad pārsniegt bezmaksas limitu nav iespējams, un rēķins nekad neatnāks.

### 3.2. Ieslēdziet pieteikšanos

1. Kreisajā izvēlnē atveriet **Build › Authentication › Get started**.
2. Cilnē **Sign-in method** izvēlieties **Email/Password**, ieslēdziet **Enable** un nospiediet **Save**. Opciju "Email link" ieslēgt nevajag.

### 3.3. Izveidojiet datubāzi

1. Atveriet **Build › Firestore Database › Create database**.
2. Kā atrašanās vietu izvēlieties Eiropu, piemēram, `eur3 (europe)` vai `europe-north1`. Vēlāk to mainīt nevar.
3. Izvēlieties **Start in production mode**.
4. Atveriet cilni **Rules**, izdzēsiet esošo tekstu, ielīmējiet visu `firestore.rules` saturu un nospiediet **Publish**.

> Ja pēc savienošanās lietotne rāda "Database rules missing", noteikumi nav publicēti. Pārbaudiet šo soli.

### 3.4. Paņemiet savienojuma iestatījumus

1. Nospiediet zobratu (**Project settings**) un atveriet cilni **General**.
2. Sadaļā **Your apps** nospiediet `</>` (Web), ievadiet nosaukumu, piemēram, `bcs-web`, un nospiediet **Register app**. Hosting atzīmēt nevajag.
3. Nokopējiet parādīto `firebaseConfig` bloku, kas sākas ar `const firebaseConfig = { apiKey: "...", ... }`.

`apiKey` nav slepena parole, jo Firebase to paredz publiskām lapām. Datus aizsargā pieteikšanās un drošības noteikumi.

### 3.5. Pirmais starts

1. Atveriet HTML failu, ielīmējiet `firebaseConfig` laukā **Firebase** un nospiediet **Connect to Firebase**.
2. Parādās ekrāns **First start**. Izveidojiet administratoru, piemēram, ar lietotājvārdu `admin` vai savu e-pastu.
3. Sistēma automātiski izveido 5 dzesētāju modeļus, 6 darbiniekus, 3 valstis, KPI standartus un bonusa līmeņus.

### 3.6. Otrs dators un TV

Ir divi veidi, kā pievienot citus datorus:

- **A. Ielīmēt konfigurāciju katrā datorā.** Nokopējiet HTML failu uz otru datoru, atveriet to, ielīmējiet to pašu `firebaseConfig` un piesakieties ar savu kontu.
- **B. Iestrādāt konfigurāciju failā (ieteicams).** Atveriet HTML failu ar Notepad un atrodiet rindu `const FIREBASE_CONFIG = null;`. Aizstājiet `null` ar ielīmēto objektu, piemēram:
  ```
  const FIREBASE_CONFIG = { apiKey: "AIza...", authDomain: "bcs-adazi.firebaseapp.com", projectId: "bcs-adazi", storageBucket: "...", messagingSenderId: "...", appId: "..." };
  ```
  Saglabājiet failu. Tagad šis fails vienmēr savienojas ar jūsu projektu, un iestatīšanas ekrāns vairs neparādās.

TV ekrānam izveidojiet lietotāju ar lomu **TV display**. Uz TV datora piesakieties ar to, un tiks atvērts tikai rindas ekrāns.

### 3.7. Ja fails, atvērts no diska, nesavienojas ar Firebase

Šajā darba vidē tīkls bija izslēgts, tāpēc Firebase režīmu nevarēju pārbaudīt ar īstu Firebase. Tas tika pārbaudīts ar Firebase SDK imitāciju (sk. 9. nodaļu). Dažas pārlūku versijas ierobežo savienojumus no lapām, kas atvērtas tieši no diska (`file://`). Ja savienojums vai pieteikšanās neizdodas, ievietojiet failu tīmekļa adresē:

1. Pārdēvējiet failu par `index.html` un ielieciet to atsevišķā mapē.
2. Atveriet <https://app.netlify.com/drop>, ievelciet mapi un izveidojiet bezmaksas kontu, lai lapa saglabātos.
3. Saņemsiet adresi, piemēram, `https://bcs-adazi.netlify.app`. To atver visos datoros un TV.

Jebkura cita statiska mitināšana arī der, piemēram, GitHub Pages, uzņēmuma iekšējais web serveris vai Firebase Hosting (pēdējam vajag Firebase CLI).

## 4. Lietotāji un tiesības

Lietotājus pārvalda **Admin › Users & roles**:

- **Lietotājvārds vai e-pasts.** Ja ievadāt lietotājvārdu bez `@`, piemēram, `lead.tech`, Firebase to saglabā kā `lead.tech@bcs.local`, bet pieteikties var ar īso vārdu.
- **Lomas:**
  - Administrator / Manager: visi moduļi.
  - Service Centre / Warehouse: tikai atzīmētie moduļi.
  - TV display: tikai rindas ekrāns.
- **Jaunam lietotājam** pirmajā pieteikšanās reizē jānomaina parole.
- **Deaktivizēšana.** Ja kontu deaktivizē, lietotājs tiek izrakstīts uzreiz, arī tad, ja viņš tobrīd strādā citā datorā.
- **Aizmirsta parole:**
  - Ja kontam ir īsts e-pasts, izmantojiet **Forgot password?** pieteikšanās ekrānā vai **Send reset e-mail** administratora logā.
  - Ja kontam ir tikai lietotājvārds, atveriet Firebase konsolē **Authentication › Users**, izdzēsiet kontu un izveidojiet to no jauna lietotnē. Var arī deaktivizēt veco kontu un izveidot jaunu.

## 5. Kas ir jauns salīdzinājumā ar Node versiju

| Iespēja | Kur |
|---|---|
| **Jauni modeļi**: pievienot, rediģēt, deaktivizēt | Admin › Cooler master |
| **Jauni dzesētāju tipi** (piem., POU) ar savu "vienības uz FTE" standartu. KPI, grafiki, plāns un Excel automātiski iegūst jaunu kolonnu | Admin › KPI & cooler types |
| **Jaunas valstis / sadalījumi** (piem., Somija). Var arī deaktivizēt | Admin › Countries & activities |
| **Jaunas darba stundu aktivitātes**. FTE tiek skaitīts tikai no "Refurbishment" | Admin › Countries & activities |
| **+N poga**: vairāku vienību reģistrācija ar vienu darbību (līdz 50) | Service Center |
| **Jauni bonusa līmeņi** | Bonus |
| **Pilns JSON backup / atjaunošana** un demo dati | Admin › Data & backup |
| **Lokālais demo režīms** bez interneta | Sākuma ekrāns |

Visi biznesa noteikumi ir saglabāti un pārbaudīti ar tiem pašiem demo datiem kā oriģinālā:

- Ražošana bez bojātas vienības tiek atteikta.
- Ražošana virs atlikušā pieprasījuma tiek atteikta.
- Krājumi nekad nekļūst negatīvi.
- Ja stundas atšķiras no 8, ir obligāts komentārs.
- FTE tiek skaitīts tikai no Refurbishment stundām.
- Pārvietojumi netiek skaitīti divreiz.
- Vēsture un audita žurnāls netiek dzēsti.

## 6. Ko šīs papildu iespējas maina Firestore vidē

### 6.1. Datu struktūra

| Kolekcija | Saturs | Augšana |
|---|---|---|
| `config/settings` | KPI standarti, tipi, valstis, aktivitātes | 1 dokuments |
| `models/{kods}`, `employees/{ID}` | Pamatdati | Daži dokumenti |
| `demand/{DEM-0001}` | Pieprasījums. Daudzuma izmaiņas glabājas tajā pašā dokumentā sarakstā `changes` | ~15 nedēļā |
| `production/{pieprasījuma-id}` | Katrs +1 / +N | ~60–80 nedēļā |
| `hours/{darbinieks_datums_aktivitāte}` | Darba stundas. Dokumenta ID pats novērš dublikātus | ~30 nedēļā |
| `stock/{modelis__valsts__kategorija}` | Pašreizējais atlikums katrai kombinācijai | ~modeļi × valstis × 5 |
| `movements/{auto}` | Katra krājumu kustība (žurnāls) | ~150–200 nedēļā |
| `transfers/{TRF-0001}` | Pārvietojumi | Maz |
| `weekly/{2026-W44}` | **Nedēļas kopsummas**: vienības pa dienām × valsts × modelis, Refurbishment stundas pa dienām un darbiniekiem, nedēļas pieprasījums un ražošana | 1 nedēļā |
| `plans/{2026-W44}` | Nedēļas plāns | 1 nedēļā |
| `counters/*` | Secīgi numuri DEM- / PRD- / TRF- | 3 dokumenti |
| `audit/{auto}` | Audita žurnāls | ~1 katrai darbībai |
| `bonus/config`, `bonus/assignments` | Bonusa likmes, apstiprinājums, līmeņi | 2 dokumenti |

Svarīgākais ir tas, ka KPI, informācijas panelis, plāns un bonuss tiek rēķināti no **nedēļas kopsummu dokumentiem**, nevis no visas vēstures. Tāpēc atvērt paneli maksā ~50 lasījumus gadā sakrātiem datiem, nevis tūkstošus. Kopsummas tiek atjaunotas tajā pašā transakcijā kā pats ieraksts, tāpēc tās vienmēr sakrīt ar detaļām.

> **Nekad nelabojiet datus tieši Firebase konsolē.** Konsole neatjauno kopsummas, krājumus un audita žurnālu. Kļūdas labojiet lietotnē ar korekcijām, piemēram, ar krājumu korekciju vai pieprasījuma daudzuma izmaiņu ar iemeslu.

### 6.2. Ko maina katra papildu iespēja

**Jauns modelis.** Tas ir viens dokuments `models/{kods}`. Krājumu dokumenti tiek izveidoti automātiski pirmajā kustībā. Ierobežojumu nav. Modeli dzēst nevar, var tikai deaktivizēt, jo vēsture uz to atsaucas.

> **Uzmanību:** Ja maināt esoša modeļa tipu (BWC → BFC), mainās arī **vēsturiskie** KPI, jo kopsummas glabā modeli, nevis tipu. Ja modelis tiešām ir cita tipa, labāk izveidojiet jaunu modeļa kodu un veco deaktivizējiet.

**Jauns dzesētāju tips.** Tas ir ieraksts sarakstā `config/settings.types` ar savu "units per FTE" standartu. Lietotne KPI aprēķinu, tabulas, grafiku un Excel kolonnas veido dinamiski. Tipu nevar izdzēst, jo vēsture to izmanto. "Units per FTE" var mainīt, un tad visi KPI, arī vēsturiskie, tiek pārrēķināti ar jauno standartu, tāpat kā oriģinālā.

**Jauna valsts.** Tas ir ieraksts sarakstā `config/settings.countries`. Valsts nosaukums ir daļa no krājumu dokumentu ID, tāpēc **valsti nevar pārdēvēt**, var tikai pievienot vai deaktivizēt. Deaktivizēta valsts saglabā vēsturi un krājumus, un tās krājumus joprojām var pārvietot.

**Daudzumi (+N, pieprasījuma izmaiņas).** +N tiek ierakstīts kā viena transakcija. Drošības noteikumi serverī pārbauda, ka pieprasījuma `completed` palielinās tieši par ražošanas daudzumu un nepārsniedz `required`. Pieprasījuma daudzuma izmaiņas nekad nepārraksta sākotnējo daudzumu: tās tiek pievienotas sarakstam `changes` ar iemeslu, lietotāju un laiku.

**Jaunas aktivitātes.** Tās tiek glabātas `config/settings.activities`. FTE tiek skaitīts tikai no "Refurbishment".

**Jauni bonusa līmeņi.** Tie tiek glabāti `bonus/config`. Bonusa datus var lasīt tikai administratori, un to nodrošina drošības noteikumi.

### 6.3. Bezmaksas limiti (Spark plāns)

Limiti ir 50 000 lasījumu, 20 000 ierakstu un 20 000 dzēšanu dienā, kā arī 1 GiB datu. Ja limitu pārsniedz, Firestore līdz nākamajai dienai pārstāj darboties, bet rēķins netiek izrakstīts.

| Darbība | Ieraksti | Piezīmes |
|---|---|---|
| +1 / +N | ~9–11 | Ražošana, pieprasījums, 2–3 krājumi, 2–3 kustības, nedēļas kopsumma, numurs, audits |
| Darba stundas | 3–4 | |
| Jauns pieprasījums | 4 | |
| Pārvietojums | 6–8 | |

**Tipiska diena** (20 × +1, 7 stundu ieraksti, 2 pieprasījumi, 1 pārvietojums) ir ~300 ierakstu (1,5 % no limita) un ~3 000–6 000 lasījumu (6–12 %), ieskaitot 2 datorus un TV visu dienu. Atvērts ekrāns lasa tikai izmaiņas, nevis visu no jauna.

**Lielākie lasījumu patērētāji:**

| Darbība | Lasījumi |
|---|---|
| Inventory ekrāna atvēršana | 150 pēdējās kustības |
| History ar "Refresh" | Visi ieraksti izvēlētajā periodā |
| **Pilns backup** | Katrs ieraksts vienreiz: pēc gada ~20 000, pēc diviem ~40 000 |

Pilnu backup izpildiet dienas beigās. Kad dati pieaug, apsveriet Blaze plānu, kurā pieejams automātisks Firestore eksports. Pie tik maza apjoma tas maksā centus mēnesī, taču tad vajag maksājumu karti.

**Datu apjoms:** gadā mazāk nekā 50 MB no pieejamā 1 GiB.

### 6.4. Drošība: kas tiek pārbaudīts serverī un kas lietotnē

**Firestore noteikumi serverī** pārbauda:

- pieteikšanos un aktīvu kontu;
- moduļu tiesības katram lasījumam un ierakstam;
- ka krājums nav negatīvs un ir vesels skaitlis;
- ražošanas daudzumu 1–50, kuram jāsakrīt ar pieprasījuma pieaugumu;
- ka `completed` nepārsniedz `required` un `required` nav mazāks par `completed`;
- darba stundas 0–16 un komentāru, ja stundas nav standarta dienas garumā;
- ka secīgie numuri aug tikai par 1;
- ka ražošanu, kustības un auditu nevar labot vai dzēst;
- ka bonusu redz tikai administratori.

**Lietotnē** (pārlūkā, transakcijas iekšienē) tiek pārbaudīts:

- no kura sadalījuma ņemt bojāto vienību (valsts → Unallocated);
- pārvietojumu statusu secība;
- dublikātu pārbaude pēc darbinieka vārda;
- KPI aprēķini.

Lietotājs ar attiecīgajām tiesībām teorētiski varētu apiet lietotni un ierakstīt nekonsekventus datus tieši caur Firebase API. Krājumi tomēr nekad nekļūtu negatīvi, un katrs ieraksts paliktu audita žurnālā ar lietotāja ID. Iekšējai darbnīcas sistēmai tas parasti ir pieņemami. Pilnīgai servera pusei vajag Cloud Functions, kas pieejamas Blaze plānā.

### 6.5. Citi praktiski aspekti

- **Bez interneta izmaiņas netiek saglabātas.** Transakcijām vajag savienojumu ar serveri. Lietotne parāda skaidru kļūdu, un datus nekas nesabojā. Rādījums "Live" / "Offline" ir redzams katra ekrāna augšā.
- **Datumi un nedēļas** tiek ņemti no datora laika joslas, tāpēc visiem datoriem jābūt iestatītiem uz Latvijas laiku.
- **Vienlaicīgi lietotāji.** Ja divi cilvēki spiež +1 uz pēdējās bojātās vienības, Firestore transakcija pieņem tikai vienu, bet otrs saņem paziņojumu "No faulty stock". Lokālajā režīmā tas tika pārbaudīts divās cilnēs: 4 vienlaicīgi +1 ar 3 vienībām krājumā deva 3 pieņemtus un 1 atteiktu.
- **Lietotāju pievienošana neprasa administratora izrakstīšanos.** Lietotne kontu izveido caur otru Firebase savienojumu.

## 7. Atšķirības no Node.js versijas

| Node versija | Šī versija |
|---|---|
| Visa validācija serverī | Validācija lietotnes transakcijās + Firestore drošības noteikumi (sk. 6.4.) |
| Automātisks backup katru dienu (30 kopijas) | Firestore glabā datus Google mākonī. Pašu kopiju lejupielādē ar pogu **Download full backup (JSON)**, ieteicams katru nedēļu |
| Konta bloķēšana pēc 5 kļūdainām parolēm | Firebase pats ierobežo minēšanu ("Too many failed attempts") |
| Lietotājvārds + parole serverī | Firebase Authentication. Bez `@` → `lietotājs@bcs.local` |
| Excel ar ExcelJS serverī | Excel tiek ģenerēts pārlūkā, ar tādu pašu formatējumu, filtriem un iesaldētām galvenēm |
| Paroles maiņa administratoram | Lietotājs pats (Account) vai e-pasta atjaunošana. Sk. 4. nodaļu |

## 8. Pārbaudes saraksts pirms ieviešanas

- [ ] Firebase projekts ir izveidots, Email/Password ieslēgts, Firestore datubāze izveidota Eiropā, noteikumi publicēti.
- [ ] Pirmais starts ir izdarīts, administratora parole droši saglabāta.
- [ ] Ieslēgts **testa projekts** ar demo datiem, kurā darbinieki apmācīti. Reālajā projektā demo datus neielādējiet.
- [ ] Ir izveidoti īstie lietotāji ar vajadzīgajām tiesībām un TV konts.
- [ ] Pārbaudīts, ka otrs dators redz +1 reāllaikā.
- [ ] Ievadīti sākuma atlikumi (**Inventory › Opening balance**) katram modelim un sadalījumam.
- [ ] Izmēģināts **Download full backup** un noteikta atbildīgā persona un biežums.
- [ ] Vadībai jāapstiprina bonusa formula, līdz tam izmaksājamā summa ir €0.

## 9. Kā šī versija tika pārbaudīta

**Lokālajā režīmā (Chrome)** tika pārbaudīts:

- pirmais starts un demo datu ielāde;
- KPI sakrīt ar oriģinālās versijas testa rezultātiem: W44 238 BWC / 14 BFC / 147 h / 101,6 %, W43 105,1 %, W42 91,9 %, W41 103,0 %, W45 brought forward 127, W44 bonusa fonds €93,34;
- +1 un +N;
- 4 vienlaicīgi +1 divās cilnēs;
- dublikātu, pārsnieguma un negatīvu krājumu atteikumi;
- 8 stundu noteikums;
- pārvietojumi;
- jauns tips, valsts un modelis;
- operatora tiesības, obligātā paroles maiņa un deaktivizēšana tiešsaistē;
- Excel faili (atvērti ar openpyxl), backup;
- visi ekrāni bez JavaScript kļūdām.

**Firebase režīmā** tika pārbaudīts ar Firebase SDK imitāciju (tie paši funkciju nosaukumi un transakciju noteikumi). Pārbaudīts pirmais starts, demo dati (807 transakcijas, 4 363 ieraksti), KPI, lietotāju izveide un operatora darbs.

**Nav pārbaudīts** pret īstu Firebase serveri. Tāpat nav pārbaudīti drošības noteikumi Firebase Rules Playground vidē, jo šajā darba vidē nebija interneta. Pirmā palaišana testa projektā to apstiprinās.

## 10. Nedēļas cikls: noliktavu pieteikumi → sapulce → nosūtīšana (v2.2)

Šis cikls aizstāj tiešsaistes Excel failu ar pasūtījumiem. Diena vienmēr ir **kraušanas diena Ādažos**, kad coolerim jau jābūt gatavam. Saremontētajiem cooleriem Service Center termiņš "jābūt gatavam līdz" ir kraušanas diena mīnus 1 darba diena. Dienu skaitu var mainīt sadaļā Admin › KPI & cooler types.

### 10.1. Noliktavas pieteikums (ekrāns "Depot requests")

- Tabulā rindās ir modeļi, kolonnās pirmdiena–piektdiena. Sākumā redzami tikai šonedēļ jau pieteiktie modeļi. Citu modeli pievieno ar **+ add a model…**, vai atzīmē **Show all models**.
- Ieraksta daudzumus, izvēlas mērķi (Stock / Tender / Installation / Technical), pievieno komentāru un nospiež **Save requests**.
- Kamēr rinda nav apstiprināta, noliktava to var mainīt. 0 vai tukšs lauks pieteikumu atsauc.
- **Noliktavas konts** (loma **Depot**) redz tikai šo ekrānu. Kontam var piešķirt vienu vai vairākas noliktavas (Admin › Users, ķeksīši pie noliktavām). Ja noliktavu ir vairākas, augšā ir izvēle. Citas noliktavas datus konts neredz un nevar ievadīt; to pārbauda arī Firestore noteikumi.

### 10.2. Noliktavu atlikumu augšupielāde (ERP) pirms sapulces

Katrai valstij ir sava ERP datubāze, tāpēc katru nedēļu pirms sapulces augšupielādē **3 failus – katrai valstij savu**.
1. Krājumi › sadaļa **"Atlikumi valstīs un noliktavās (ERP)"** › poga **⬆ LV / ⬆ LT / ⬆ EE** (to pašu var izdarīt sapulcē ar "⬆ Augšupielādēt krājumu").
2. Izvēlieties Excel (.xlsx) vai CSV failu un spiediet **Nolasīt** (vai ielīmējiet tabulu). Kolonnas (materiāla kods, noliktava, daudzums) tiek atrastas automātiski, arī latviešu, lietuviešu un igauņu nosaukumiem.
3. Katru faila noliktavu piesaistiet sistēmas noliktavai (piem., "RIGA CENTRS" → Riga Center) vai atstājiet "tikai valsts krājums". **Piesaiste tiek atcerēta** – nākamajā nedēļā tā jau būs aizpildīta.
4. **Saglabāt krājumu.** Jaunā augšupielāde aizstāj iepriekšējo šīs valsts datu kopu. Ja kādas valsts dati ir vecāki par 7 dienām, tas tiek izcelts.

Kur atlikumi tiek rādīti:
- **Noliktavas pieteikumu ekrānā** – kolonna "Atlikums tagad": noliktava redz savu pašreizējo atlikumu, pirms pasūta.
- **Nedēļas sapulcē** – pie katras noliktavas rindas "noliktavas krājums X"; ja noliktavā jau ir vismaz pieprasītais daudzums, tas ir izcelts dzeltenā krāsā. Lēmuma logā – brīdinājums "Noliktavā jau ir pieprasītais daudzums". Pie modeļa – atlikums pa valstīm (LV / LT / EE).
- **Krājumos** – tabula modelis × noliktava katrai valstij.

Šie faili **neietekmē Ādažu krājumu** – tam ir inventarizācija (13. sadaļa). Failos tiek ņemts kopējais daudzums (bez dalījuma bojāts / saremontēts).

### 10.3. Nedēļas sapulce (ekrāns "Weekly meeting")

**Slodzes tabula** pārvērš saremontējamo daudzumu FTE (15 BWC vai 5 BFC = 1 FTE) un salīdzina ar pieejamo FTE. Standarts ir 6 FTE dienā, konkrētai dienai to var mainīt. Sarkana starpība nozīmē, ka limits ir pārsniegts.

**Rindu tabula** ir tādā pašā izkārtojumā kā Excel. Krāsas:

| Krāsa | Nozīme |
|---|---|
| Dzeltena | nav apstiprināts |
| Zaļa | apstiprināts |
| Tumši zaļa | viss nosūtīts |
| Sarkana | nav nosūtīts |
| Pelēka | atlikts / noraidīts |

"12(10)" nozīmē, ka apstiprināti 12 un nosūtīti 10.

**Vairāku rindu apstiprināšana uzreiz:** atzīmējiet ķeksīšus šūnās, pie noliktavas rindas (visas tās dienas) vai pie modeļa (visas noliktavas), vai spiediet **Select all not approved**. Tad izvēlieties **✓ Approve – refurbished**, **✓ Approve – new**, **Postpone** vai **Reject**. Apstiprinot tiek apstiprināts pieprasītais daudzums.

**Klikšķis uz šūnas** atver detalizētu lēmumu vienai rindai: sadalīt saremontētos un jaunos, mainīt daudzumu vai dienu, prioritāti, atlikt vai noraidīt.

### 10.3a. Vajadzība pa modeļiem un valstīm

Katram modelim vienā rindā redzams, cik vēl jāsaremontē Latvijai, Lietuvai un Igaunijai, un līdz kuram datumam ("by" ir agrākais datums "jābūt gatavam līdz" šai valstij; sarkans nozīmē, ka termiņš jau pagājis). Tur redzams arī kopējais skaits un bojātie cooleri Ādažos.
- **Service Centre TV** pēc noklusējuma rāda šo skatu. Apakšā ir saite "Show individual lines", ar kuru var pārslēgt uz rindu sarakstu un atpakaļ.
- **Service Center** ekrāna augšā ir tabula "Need by model and country". Uzklikšķinot uz modeļa, rindu sarakstā zemāk paliek tikai šī modeļa rindas.
- **Weekly meeting:** laukā "Rows under each model" var izvēlēties "Countries (LV / LT / EE)". Tad zem katra modeļa ir valstu rindas, nevis noliktavas; ķeksīši un apstiprināšana darbojas tāpat. Ekrāna apakšā ir tabula ar visu vēl nesaremontēto pa modeļiem un valstīm.

### 10.4. Nosūtīšana (ekrāns "Dispatch")

Noliktavas vadītājam (tiesība **Dispatch – mark what was sent**):
- Izvēlas nedēļu un kraušanas dienu. Redz, kas jānosūta, sagrupēts pa noliktavām, ar saremontēto progresu un Ādažu krājumu.
- **Picking list** (Excel) vai **Print** – saraksts noliktavai.
- Ieraksta, cik saremontēto un jauno tiešām nosūtīts, un spiež **Confirm sent – <noliktava>** vai **Confirm all**. Saremontētie tiek noņemti no Ādažu krājumiem. Iztrūkums ("nav nosūtīts", sarkans) pēc izvēles automātiski atgriežas nākamajā sapulcē kā jauns pieteikums.
- **Week summary:** apstiprināts / nosūtīts / nav nosūtīts / vēl jānosūta pa valstīm, noliktavām vai modeļiem, ar Excel eksportu (4 lapas).

### 10.5. Modeļu saraksts

Admin › Cooler master › **⬆ Import list**: ielīmējiet sarakstu – grupas rinda (BWC COOLERS, BFC COOLERS, PUREZZA …), zem tās rindas "kods nosaukums". Grupa nosaka tipu (un FTE normu). Esošie kodi tiek atjaunināti, jauni izveidoti, nekas netiek dzēsts. Ja viens kods ir divās grupās (piem., MIRAGE 2 un DANU – BWC un BFC), tas ir **universāls cooleris**: tiek izveidotas divas versijas, piem., 577121 (BWC) un 577121-BFC (BFC). Noliktava pieteikumā izvēlas vajadzīgo versiju; slodze rēķinās pēc versijas (15 BWC vai 5 BFC = 1 FTE). Bojātie cooleri un augšupielādētais krājums ir kopīgi pēc materiāla koda, saremontētie – pa versijām. Jaunu tipu (piem., PUREZZA) vispirms pievieno Admin › KPI & cooler types ar normu "vienības uz 1 FTE".

### 10.6. Iestatījumi un tiesības

- **Noliktavas un mērķi:** Admin › Countries, depots & lists.
- **Tiesības:** "Weekly meeting – approve and plan" (sapulce, krājumu augšupielāde) un "Dispatch – mark what was sent" (noliktava).
- Fūru sadaļa no v2.2 ir izņemta.
- **Firestore noteikumi** ir papildināti (v2.2). Pēc atjaunināšanas tie jāpublicē no jauna.

## 11. Valoda (LV / EN)

Lietotni var lietot latviski vai angliski. Pārslēdzējs **EN | LV** ir pieteikšanās ekrānā (apakšā zilajā daļā) un kreisajā izvēlnē zem lietotāja vārda. Izvēle tiek atcerēta šajā pārlūkā; katrs dators / lietotājs var izvēlēties savu valodu (piem., Lietuvas un Igaunijas noliktavas – angļu, Ādaži – latviešu). Ja valoda nav izvēlēta, tiek ņemta pārlūka valoda (latviešu pārlūkam – LV, citiem – EN).

Tulkoti tiek visi ekrāni, paziņojumi, kļūdu ziņojumi un Excel eksporti (virsraksti, kolonnas, statusi). Datubāzē dati glabājas vienādi abām valodām, tāpēc valodas maiņa neietekmē datus. Modeļu, noliktavu un darbinieku nosaukumi netiek tulkoti.

## 12. Pieteikumu termiņš un nedēļas slēgšana (v2.4)

- **Termiņš:** pieteikumus nākamajai nedēļai noliktavas var ievadīt un mainīt līdz noteiktai iepriekšējās nedēļas dienai un laikam. Sākumā tā ir **ceturtdiena 12:00**; to var mainīt vai izslēgt sadaļā Admin › KPI un coolera tipi. Pēc termiņa noliktavas pieteikumus redz, bet mainīt nevar. Plānotājs joprojām var pievienot pieteikumu noliktavas vārdā (ekrāns "Noliktavu pieprasījumi" vai "+ Rinda" sapulcē).
- **Nedēļas slēgšana:** ekrānā "Nedēļas sapulce" ir poga **🔒 Slēgt nedēļu**. Pēc sapulces nospiediet to – noliktavas redz sarkanu paziņojumu "Nedēļa ir slēgta", un izmaiņas iespējamas tikai caur plānotāju. Ja vajag, nedēļu var atkal atvērt (**Atvērt nedēļu**). Slēgšanu pārbauda arī Firebase drošības noteikumi.
- Noliktavu ekrānā vienmēr redzams, līdz kuram brīdim pieteikumi tiek pieņemti.

## 13. Ādažu inventarizācija (v2.4)

Krājumi › **⬆ Inventarizācija (Ādaži)**:
1. Augšupielādējiet saskaitījumu (Excel vai CSV) vai ielīmējiet to: materiāla kods, daudzums un, ja ir, kategorija (bojāts / saremontēts / jauns / rezervēts – atpazīst arī latviski un angliski). Ja kategorijas kolonnas nav, izvēlieties vienu kategoriju visam failam.
2. Pārbaudiet salīdzinājumu: sistēmā / saskaitīts / starpība.
3. **Grāmatot atšķirības.** Katra starpība kļūst par kustību "Inventarizācijas korekcija" ar atsauci INV-GGGGMMDD (redzama Krājumos un Vēsturē). Pārpalikums tiek grāmatots uz "Nepiešķirts", iztrūkums vispirms tiek ņemts no "Nepiešķirts", tad no valstīm.
Ja atzīmē "Modeļi, kuru nav failā, saskaitīti kā 0", modeļi, kuru failā nav, tiek nolīdzināti uz 0 (tikai skaitītajām kategorijām).

## 14. Pieprasījumu imports no plānošanas Excel (v2.6)

Nedēļas sapulce › **⬆ Importēt pieprasījumus**:
1. Izvēlieties plānošanas failu (Excel vai CSV) vai ielīmējiet tabulu ar kolonnām **Material, Material description, WH, Monday … Friday**. Rindas virs tabulas (TOTAL LOAD, MAX LOAD, DIFFERENCE) netiek ņemtas vērā; ja virs dienām ir datumi, nedēļa tiek noteikta pēc tiem, citādi to izvēlas.
2. Pārbaudiet noliktavu piesaisti (WH → sistēmas noliktava). Noliktavu, kuras nav sistēmā (piem., Tartu), var piesaistīt citai vai izlaist; jaunu noliktavu pievieno Administrēšana › Valstis, noliktavas un saraksti. Piesaiste tiek atcerēta.
3. Pēc izvēles atzīmējiet **"Uzreiz apstiprināt kā saremontētus"**; citādi rindas ienāk kā "nav apstiprināts" sapulcei.
4. **Importēt pieprasījumus.** Vēl neapstiprinātas rindas tiek atjauninātas (failu var importēt atkārtoti), jau izlemtās netiek mainītas. Materiāli, kuru nav cooleru sarakstā, tiek izlaisti un parādīti sarakstā.

## 15. Servisa darba vieta (v2.6)

Jauns ekrāns **Servisa darba vieta** (tiesība "Servisa centrs – reģistrēt saremontētos") – skārienekrānam vai planšetei servisa centrā:
- Augšā izvēlas **tehniķi** (izvēle tiek atcerēta šajā ierīcē).
- Katram modelim ir kartīte ar LV / LT / EE: cik vēl jāsaremontē un līdz kuram datumam. **+1** reģistrē vienu gatavu cooleri pret steidzamāko šī modeļa un valsts rindu (pelēks +1 = nav bojāto krājumā).
- **+ Ārpus saraksta** – cooleris, kas saremontēts, lai gan nav pieprasījumu sarakstā: izvēlas modeli, valsti un daudzumu. Tas tiek pārgrāmatots no bojātajiem uz saremontētajiem un ieskaitīts KPI, bet neietekmē pieprasījuma rindas.
- Augšā redzams: šodien gatavi no saraksta / ārpus saraksta / kopā / izvēlētā tehniķa skaits / vēl jāsaremontē. Apakšā – šodienas reģistrāciju saraksts (arī Servisa centra ekrānā ārpus saraksta rindas ir atzīmētas).
- **+ Ārpus saraksta** (v2.6.5): atveras saraksts ar meklēšanu – var atrast vairākus modeļus un katram ievadīt daudzumu LV / LT / EE, tad **Reģistrēt visu**. Zem katra lauka redzams pieejamo bojāto skaits.
- **− Norakstīts** (v2.7): bojātie cooleri, kas paņemti servisā, bet tiek norakstīti. Tāpat ar meklēšanu un LV / LT / EE daudzumiem, iemeslu var ierakstīt komentārā. Tie tiek noņemti no bojāto krājuma (kustība "Norakstīšana", atsauce SCR-…), **netiek** skaitīti kā saremontēti un neietekmē pieprasījuma rindas. Augšā redzams "Šodien norakstīti", ieraksti – šodienas sarakstā ar sarkanu atzīmi un Krājumu kustību vēsturē.

## 16. Divas zonas: netīrā un tīrā (v2.8)

Process: **K − 2** netīrajā zonā bojāto cooleri paņem servisā → **K − 1** tīrajā zonā to saliek, iepako, nodod noliktavai un noskenē Power Apps → **K** kraušana. Termiņus maina Administrēšana › KPI un coolera tipi ("Sagatavošanas laiks pirms kraušanas" = 1, "Paņemt servisā pirms gatavības" = 1).

Krājumā ir jauns statuss **Darbā** (starp Bojāts un Saremontēts). Katrai pieprasījuma rindai ir divi skaitļi: paņemts servisā un gatavs.

**Servisa darba vieta** – augšā izvēlas zonu (ierīce atceras):
- **Netīrā zona – paņemt servisā:** kartītes ar to, kas jāpaņem un līdz kurai dienai. **Skenēšanas lauks**: noskenējot sērijas numuru, sistēma pēc sērijas numuru saraksta atrod modeli, pēc sērijas numura – valsti, un ieskaita steidzamākajā rindā (Bojāts → Darbā). Ja tāda nav vajadzīgs, jautā, vai paņemt ārpus saraksta. To pašu var izdarīt ar **+1 / +N** uz kartītes. "− Norakstīts" – bojāti, kas iet norakstīšanā pirms paņemšanas.
- **Tīrā zona – gatavs / nodots:** kas jāpabeidz un cik ir darbā. **⬆ Power Apps skenējumi** – augšupielādējiet Power Apps Excel: "Refurbished" = gatavs (Darbā → Saremontēts, ieskaita KPI pareizajā dienā pēc skenēšanas laika), "To Scrap" = norakstīts. Jau importētie skenējumi tiek izlaisti (pēc PowerAppsId), tāpēc failu var augšupielādēt atkārtoti. Var arī +1 / +N, "+ Ārpus saraksta" un "− Norakstīts" (no darbā esošajiem – rindai cooleris atkal jāpaņem).

**Sērijas numuru saraksts** tiek saglabāts, augšupielādējot Ādažu krājumu sarakstu ar sērijas numuriem (Krājumi › Inventarizācija – atzīme "Saglabāt sērijas numurus skenēšanai"). Atjaunojiet to pēc katras inventarizācijas, lai jaunie cooleri tiktu atpazīti.

**TV:** "Netīrā zona · Jāpaņem servisā" un "Tīrā zona · Jāpabeidz" (pārslēgšana apakšā).

**Bezmaksas Firebase limits:** viens notikums (paņemts / gatavs / norakstīts) ir ~8–11 ierakstu. Pie 100 cooleriem dienā un 2 notikumiem uz katru tas ir ~2 000 ierakstu dienā no 20 000 bezmaksas limita (kopīgs ar inventarizācijas lietotni, kas lielākajā dienā izmanto ~8 000). Lasījumi atkarīgi no atvērto ekrānu skaita: ~6 ekrāni → ~10 000 dienā no 50 000.

**Nezināmi sērijas numuri (v2.8.1).** Sērijas numuru sarakstu papildina katra inventarizācija (vecie numuri netiek dzēsti). Ja netīrajā zonā noskenē numuru, kura nav sarakstā, sistēma prasa izvēlēties modeli, un tas tiek atcerēts. Power Apps importā numuri, kas jau skenēti netīrajā zonā vai iepriekš importēti, tiek atpazīti automātiski; pārējiem modeli var izvēlēties katram sērijas numuram atsevišķi vai vienu visam tipam.

## 17. Krājumu kontrole servisa centrā (v2.9)

Administrēšana › KPI un coolera tipi › **"Krājumu kontrole servisa centrā"** (pēc noklusējuma **izslēgta**).
- **Izslēgta:** paņemšana servisā, gatavs un norakstīts tikai tiek reģistrēti – pieprasījuma rindas, KPI, prēmijas, TV, vēsture. Ādažu krājumi netiek pārbaudīti un mainīti, tāpēc nav jāatjauno katru dienu, un nekas netiek bloķēts ar "Nav pieejamu bojātu". "Darbā" tiek rēķināts no pieprasījuma rindām (paņemts − gatavs).
- **Ieslēgta:** kā iepriekš – bojāts → darbā → saremontēts tiek kustināts krājumos.
Krājumu sadaļa (inventarizācija, pārvietošanas) darbojas abos režīmos.

## 18. Skenēšana ar rokas skeneri un telefona kameru, mobilā versija (v3.0)

Servisa darba vietā **abās zonās** augšā ir skenēšanas lauks:
- **Netīrā zona:** noskenēts sērijas numurs = paņemts servisā.
- **Tīrā zona:** noskenēts sērijas numurs = gatavs / nodots (ieskaita KPI). Ja šis cooleris tika paņemts servisā netīrajā zonā, tas tiek ieskaitīts tajā pašā pieprasījuma rindā.

Sistēma pati atrod modeli (sērijas numuru saraksts vai iepriekšējie skenējumi) un valsti (LV / LT / EE sērijas numura sākumā) un ieskaita steidzamākajā rindā. Ja cooleris nav vajadzīgs sarakstā, jautā, vai reģistrēt ārpus saraksta. Atkārtots skenējums tajā pašā dienā netiek ieskaitīts; ja cooleris jau iepriekš paņemts / pabeigts, sistēma prasa apstiprinājumu. Pēc katra skenējuma – skaņa un vibrācija (zaļš = ieskaitīts, sarkans = nē).

- **Rokas skeneris (HH):** skenējiet laukā vai jebkur lapā (skeneris darbojas kā klaviatūra, beigās Enter vai Tab).
- **Telefona kamera:** poga 📷 atver kameru pa visu ekrānu; turiet svītrkodu (vai QR kodu) rāmī – var skenēt vienu pēc otra, līdz nospiež "Aizvērt". Pirmo reizi pārlūks prasa atļauju kamerai. Tumšā vietā – poga "Gaisma" (ja telefonam ir zibspuldze).
- **Telefonā** skats ir pielāgots: skenēšanas josla paliek augšā, ekrāna klaviatūra neparādās (ja vajag ierakstīt ar roku – poga ⌨).

Power Apps imports izlaiž cooleri, kas tajā pašā dienā jau noskenēts tīrajā zonā BCMS – dubultā netiek skaitīts.

## 19. Sērijas numuru datubāze (v3.1)

Krājumi › **Sērijas numuru datubāze** › "⬆ Augšupielādēt datubāzi (LV / LT / EE)". Var izvēlēties vairākus failus uzreiz (katras valsts izgūšanu). Sistēma pati atrod sērijas numura un materiāla koda kolonnu (var mainīt), parāda, cik sērijas numuru ir katrā failā un cik no tiem ir BCMS cooleru modeļi. Tiek saglabāts tikai sērijas numurs → materiāla kods; atlikumu daudzumi netiek izmantoti. Jauni numuri tiek pievienoti, nekas netiek dzēsts – failus var augšupielādēt atkārtoti, kad pienāk jauni cooleri.

Turpat var pārbaudīt jebkuru sērijas numuru ("Pārbaudīt sērijas numuru"). Servisa darba vietā skenējot sistēma modeli atrod šajā datubāzē.

Noliktavu atlikumu (ERP) augšupielāde un tabula ir noņemta.

Bezmaksas limits: datubāze glabājas gabalos pa 7 000 numuriem – 35 000 numuru = 5 dokumenti; augšupielāde ~6 ieraksti, ielāde ierīcē ~6 lasījumi.

## 20. Power Apps importa atcelšana (v3.2)

Servisa darba vieta › Tīrā zona › **"↶ Atcelt importu"** (tikai administratoram). Sarakstā ir katrs Power Apps imports: kad un kas importēja, cik gatavu ieskaitīts rindās, cik ārpus saraksta, cik norakstīts un no kurām dienām bija skenējumi. "Atcelt" izdzēš šī importa ierakstus un atņem tos no pieprasījuma rindām un KPI – kā bija pirms augšupielādes. Citādi reģistrētie cooleri (skenēšana, +1) netiek aiztikti.

Aizsardzība importā:
- Skenējumi, kas vecāki par 14 dienām, pēc noklusējuma netiek importēti (tos var atzīmēt).
- Gatavs cooleris tiek ieskaitīts tikai tādā pieprasījuma rindā, kuras darba laiks atbilst skenēšanas dienai (no nedēļas pirms paņemšanas dienas līdz kraušanas dienai); citādi – ārpus saraksta.

Firestore noteikumi: tikai administrators var dzēst gatavo / norakstīto ierakstus un labot pabeigto skaitu rindās.

## 21. Servisa krājums (v3.3)

Izvēlne › **Servisa krājums** – cik cooleru pašlaik ir servisā: paņemti netīrajā zonā un vēl nav pabeigti vai norakstīti. Sagrupēts pa tipiem (BWC, BFC, HOD …) un modeļiem, ar LV / LT / EE un kopā; "Vecākais" – cik dienas vecākais cooleris ir servisā (sarkans – ilgāk par 3 dienām). Noklikšķinot uz modeļa, redz sērijas numurus, paņemšanas dienu, dienas servisā, pieprasījuma rindu un kas paņēma. Filtrs pa tipiem, periods (14 / 30 / 60 dienas), lejupielāde Excel.

Kā rēķina: paņemts servisā (skenējot vai +1) pieskaita; gatavs (skenējot, +1 vai Power Apps) un norakstīts no darba atņem. Skenētos coolerus sasaista pēc sērijas numura; paņemtos ar +1 (bez numura) atņem pēc kārtas – vecāko vispirms – tā paša modeļa un valsts ietvaros.

Lasījumi: atverot lapu, tiek nolasīti perioda notikumi (paņemti + gatavi + norakstīti); dati netiek atjaunoti automātiski – poga "↻ Atjaunot".

**TV (v3.3.1):** Servisa centra TV ir skats "Servisa krājums · Cooleri servisā tagad" (pārslēgšana apakšā: netīrā zona → tīrā zona → servisa krājums → pa modeļiem → rindas). Pa tipiem un modeļiem, LV / LT / EE, kopā un vecākais (zaļš ≤ 1 d., dzeltens 2–3 d., sarkans > 3 d.). Atjaunojas uzreiz pēc katra paņemšanas / gatavā / norakstīšanas notikuma (pēdējo 14 dienu dati; pirmā ielāde nolasa tos vienreiz, pēc tam – tikai jaunos notikumus).

## 22. Klientu remonts – maksas remonta zona (v3.4)

Izvēlne › **Klientu remonts** (tiesība "Klientu remonts (maksas remonta zona)"; administratoram – vienmēr). Klientu iekārtām, kas tiek remontētas par maksu.

1. **"+ Pieņemt iekārtu"** – klients (uzņēmums vai persona, rekvizīti; iepriekšējos klientus piedāvā automātiski), iekārta (sērijas numurs – var skenēt ar 📷; modeli atrod sērijas numuru sarakstā, vai "cita iekārta"), komplektācija, ārējais stāvoklis, klienta pieteiktais bojājums, garantija. Saglabājot piedāvā izdrukāt **pieņemšanas–nodošanas aktu** klienta parakstam.
2. **Defektācija** – konstatētie defekti, iemesls, nepieciešamie darbi, secinājums un **izmaksu tāme**: rindas no cenrāža vai brīvas rindas (daudzums, mērvienība, cena), PVN un kopsumma. Drukā **defektācijas aktu**.
3. **Saskaņošana** – "Klients piekrīt" / "Klients atsakās" (kas, kā).
4. **Remonts** – "Sākt remontu", "Remonts pabeigts – gatavs" (veiktie darbi).
5. **Nodošana** – kas saņēma, datums; drukā **nodošanas aktu**.
6. **Iekšējais rēķins** – "Sagatavot rēķinu" piešķir numuru (IR-2026-0001 …), drukā rēķinu ar atzīmi "Iekšējai lietošanai – nodot grāmatvedībai", pēc nosūtīšanas – "Atzīmēt kā nosūtītu grāmatvedībai".

Dokumenti tiek drukāti pārlūkā – lai iegūtu PDF, drukāšanas logā izvēlieties "Saglabāt kā PDF". Cilnē **Rēķini** – visi rēķini, statuss (nosūtīts / nē) un lejupielāde Excel grāmatvedībai.

Administrators: **Cenrādis** (kods, nosaukums, mērvienība, cena bez PVN, veids; PVN likme) un **Rekvizīti** (uzņēmuma nosaukums, reģ. nr., PVN nr., adrese, banka, konts, kontakti, noteikumi pieņemšanas aktā). Dzēst remontu var tikai administrators.

## 23. Kļūdaina ieraksta atcelšana, "+…", ārpus saraksta (v3.4.1)

- **Atcelt kļūdainu ierakstu:** Servisa darba vietā sadaļā "Šodien reģistrēts" pie katra ieraksta ir poga **↶**. Tā izdzēš ierakstu (paņemts servisā / gatavs / norakstīts) un atņem to no pieprasījuma rindas un KPI. Katrs lietotājs var atcelt tikai **savus šodienas** ierakstus; administrators – jebkurus. Power Apps importu atceļ administrators ar "↶ Atcelt importu".
- Poga **"+N"** pārdēvēta par **"+…"** (ievadīt vairākus uzreiz).
- **Ārpus saraksta:** ievadot "+ Ārpus saraksta" (netīrajā vai tīrajā zonā), sistēma vispirms ieskaita pieprasījumu sarakstā visu, kas no šī modeļa un valsts tur vēl vajadzīgs, un tikai atlikumu – ārpus saraksta. Paziņojumā redz, cik ieskaitīts sarakstā un cik ārpus.

