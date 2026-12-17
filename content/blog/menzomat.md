+++
title = 'Kako sam napravio Menzomat i rešio veliki problem studenata'
date = 2026-12-17T20:00:00+01:00
draft = false
description = 'Studenti su do sada stajali u redovima u menzi da bi na aparatu očitali stanje studentske kartice, a nisu ni bili svesni da čitač zapravo nose u svom džepu svaki dan.'
tags = ['menzomat', 'release', 'announcement']
ShowToc = true
[cover]
image = '/menzomat/release-post/tablet-screenshot.png'
alt = 'Menzomat baner'
+++

## Uvod

Svaki student je barem jednom jeo u menzi. Realno, jako je zgodno da se za stotinak dinara na brzaka pojede nešto kuvano, pogotovu nama domcima.
Možda hrana nije baš najukusnija, ali šta znam, koliko para toliko i muzike. \
_khm khm menze dobijaju i od države neke subvencije tako da može to i dosta bolje_

No nazad na temu, ko god da ide u menzu češće od jednom u životu (a možda i tad) se sigurno susreo sa gužvama, kilometarskim redovima, nepotrebnom komplikacijom oko kupovanja obroka (npr. sa posebnim pravilima za kupovinu za Beograđane) i aparatima koji se kvare češće nego Alfa Romeo i ponekad progutaju pare (znači opet Alfa Romeo).

Jako se često dešava da imam neku kratku pauzu između predavanja i da mi tada svaki minut znači, odem do menze da nešto prezalogajim i zaboravim da li imam kupljen ručak. Stanem u red i sačekam 5 kolega da pouplaćuju obroke da bih onda video da imam uplaćeno već i da nisam morao da čekam.

Nisam jedini sa tim problemom, zar ne?

Još gora situacija se desila kada su se tokom vikenda sva 3 aparata pokvarila, pa niko nije mogao ništa ni uplatiti ni proveriti. Ja sam bio ubeđen da imam uplaćen ručak i otišao sam do menze, i onda su mi tetkice probušile balon. Nisam imao ručak :(

Kad smo već kod aparata i sistema, jeste li čuli da je i [Državna revizorska institucija juče utvrdila da kompanija koja je napravila sistem ima pristup svim podacima o studentima, i to bez ikakvog nadzora?](https://www.dri.rs/aktuelnost/dri-nedovoljna-zastita-podataka-o-studentima-u-cetiri-studentska-centra) 

Ovo me je sve podstaklo da napravim **Menzomat**, aplikaciju koja može pročitati studentsku karticu i prikazati podatke sa nje!

<!-- {{< figure src="/menzomat/release-post/menzomat-screenshot.png" alt="Screenshot aplikacije" width="300" align="center" >}} -->

Aplikacija je besplatna i za sada dostupna samo za Android, a može da se preuzme sa Google Play prodavnice ili preko Obtainium-a:
{{< rawhtml >}}
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 8px;">
  <a href="https://play.google.com/store/apps/details?id=st.misa.menzomat" style="box-shadow: none;"><img src="/menzomat/release-post/google-play.png" alt="Preuzmi na Google Play" width="200" style="margin: 0;"></a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522st.misa.menzomat%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252FMikMik1011%252Fmenzomat%2522%252C%2522author%2522%253A%2522MikMik1011%2522%252C%2522name%2522%253A%2522Menzomat%2522%252C%2522preferredApkIndex%2522%253A0%252C%2522additionalSettings%2522%253A%2522%257B%255C%2522includePrereleases%255C%2522%253Atrue%257D%2522%257D" style="box-shadow: none;"><img src="/menzomat/release-post/obtainium.png" alt="Preuzmi preko Obtainium-a" width="200" style="margin: 0;"></a>
</div>
{{< /rawhtml >}}

A sada, dobrodošli na moj TED Talk gde ću ispričati kako i zašto je sve ovo moguće:

## Beskontaktne kartice

Studentske kartice su ranije radile pomoću kontaktnih čipova, poput onih na ličnim kartama.

Pre 2-3 godine te kartice su zamenjene novim, beskontaktnim. Razloge za zamenu ne znam niti bih mogao da pretpostavim, budući da je način korišćenja ostao isti.

Studenti su nastavili da dopunjuju obroke ubacujući karticu u aparat, a tetkice su i dalje same očitavale obroke prislanjajući karticu na čitač (od tada jako često i po 2-3 puta, jer novi, unapređeni sistem ne očita karticu iz prve 🤷‍♂️).

Ni aparati za uplaćivanje nisu postali pouzdaniji, jer se i dalje jako često dešava da čitanje kartice jednostavno ne uspe i da aparat izbaci grešku na ekranu.

## Istraživanje kartica

Budući da se prešlo na beskontaktnu komunikaciju sa karticom, zanimalo me je da li ona ide preko NFC-ja i da li telefon sa NFC-jem može da je uspostavi.

Prošle godine, negde oko novembra, odlučio sam da to i proverim. Skidao sam redom razne NFC čitače sa Play prodavnice koji nisu uspeli da skeniraju karticu, dok nisam naleteo na NXP TagInfo, zvaničnu aplikaciju kompanije NXP Semiconductors, koja je jedan od najvećih proizvođača čipova za pametne kartice.

Skenirao sam karticu i, gle čuda, dobio sam memory dump na tacni i video svoje podatke, kao što su ime, prezime, JMBG i broj indeksa.

{{< figure src="/menzomat/release-post/taginfo-dump.png" caption="Dump memorije kartice za menzu" width="1052" height="1097" align="center" >}}

Krenuo sam dublje da čitam hex dump i video bajtove koji označavaju datume i količine obroka, ali nisam mogao precizno da znam šta koji bajt tačno predstavlja, te sam odlučio da se time ozbiljnije pozabavim.

Počeo sam svakodnevno da vršim eksperimente: pre i posle svakog korišćenja skenirao sam karticu u TagInfo aplikaciji i sačuvao dump. Onda sam te dumpove ubacivao u diff checker i gledao jedan pored drugog šta se promenilo i te promene sam zapisivao u Markdown fajl.

Skenirao sam i kartice od mojih drugara sa fakulteta i iz doma, pa sam uspeo da tako zaključim koji bajt označava fakultete i godine.

Nakon nekih mesec dana već sam imao izmapirano nekih 90% kartice i znao šta koji bajt otprilike predstavlja. Taj fajl sam na kraju i objavio kao [GitHub Gist](https://gist.github.com/MikMik1011/0a923f203c2ce98c4b5bf1537de42fe7).

## Kako studentska kartica funkcioniše

Kartica koju studentski centri koriste je MIFARE DESFire EV3. Ta kartica nije samo običan komad plastike sa memorijom, već mali računar koji ima svoj procesor i memoriju, a pošto nema bateriju, struju dobija bežično, od čitača na koji je prislonjena.

Zaštićena je AES enkripcijom i tajnim ključevima. Čip ima i bezbednosni sertifikat Common Criteria EAL5+, kakav se traži za bankovne kartice i pasoše, tako da kartica sama po sebi jeste sigurna. Ostalo zavisi od toga kako je podesi onaj ko je izdaje.

Podaci su organizovani u fajlove, a za svaki fajl se posebno podešava ko sme da ga čita, ko sme da piše u njega i ko sme da menja ta podešavanja.

Kod studentskih kartica fajlovi su podešeni tako da svako može da pročita šta se nalazi u memoriji, bez ikakvog ključa. Za pisanje su, međutim, potrebni specijalni ključevi koje poseduju samo studentski centri, i to poseban za svaki fajl, pa studenti ne mogu sami sebi da upisuju obroke na karticu (osim ako ne saznaju te ključeve).\
Iako u TagInfo-u piše da je komunikacija šifrovana, to važi samo kada se čitač prijavi ključem. Pošto je čitanje slobodno, kartica podatke bez ključa šalje nešifrovane.

Studentska kartica ima 11 fajlova, označenih od `0x00` do `0x0A`, i svaki čuva drugačije podatke:

- **`0x00`**: ime, prezime i JMBG.
- **`0x01`**: šifra grada (1 je Beograd, 2 je Novi Sad, za ostale gradove još uvek ne znam), broj kartice i jedan datum. U Novom Sadu je to datum isteka kartice, a u Beogradu datum prve overe, jer zašto bi sistemi bili usaglašeni 🤷‍♂️.
- **`0x02`**: nama najvažniji fajl, stanje obroka. Tu pišu trenutna godina i mesec, koliko je ostalo doručkova, ručkova i večera, koliko još može da se uplati i koliko je uplaćeno za sledeći mesec.
- **`0x03`**: brojač koji raste kako se kartica koristi. Ne znam još uvek kako ga studentski centri koriste, ali sam primetio da brojač skače za 2 kada se uplate novac i obroci, a za 3 kada se obroci konzumiraju.\
Budući da to možemo tretirati kao neku vrstu poena, u aplikaciji sam taj broj nazvao Menza XP.
- **`0x04`**: poslednja transakcija, odnosno datum i broj doručkova, ručkova i večera.
- **`0x05`**: izgleda da se ne koristi, pošto su tu samo nule.
- **`0x06`**: datum izdavanja, iz nekog razloga upisan dva puta, i datum do kog kartica važi nakon overe. Beograd overu nigde ni ne beleži.
- **`0x07`**: fakultet, godina studija i broj indeksa. Fakultet je upisan kao broj, a svaki grad ima svoje brojeve: npr. 6 je u Novom Sadu Poljoprivredni, a u Beogradu ETF. Godina se pri overi ne menja, pa je na overenoj kartici treba uvećati za 1, a master je iz nekog razloga upisan kao 10.
- **`0x08`**: stanje novca na kartici u dinarima.
- **`0x09`**: datum poslednjeg sistematskog pregleda i podatak o tome da li je urađen. Beograd ni ovo ne beleži.
- **`0x0A`**: iskreno, nemam pojma šta bi ovo moglo da predstavlja. Imamo 2 bajta koji kod većine studenata označavaju jedinicu (`01 01`), ali kod nekih piše nula. Nisam uspeo još uvek da saznam po čemu se oni dodeljuju, tako da je to ostavljeno po strani.

Sve ovo zajedno zauzima manje od pola kilobajta.

## Izrada aplikacije

Iako sam sve ove podatke izmapirao prošle godine i želeo da nekako ovaj pronalazak iskoristim, ipak nisam ništa radio sa njima zbog drugih obaveza.

U oktobru ove godine sam diplomirao na PMF-u i u istom periodu sam uspeo i da završim u bolnici na nekih desetak dana. Kako nisam imao šta da radim dok sam bio tamo, u dokolici sam odlučio da pošaljem Claudeu link do Gista i sve moje dumpove i da vidim da li bi Claude mogao od toga da napravi aplikaciju koja je zapravo upotrebljiva.

{{< figure src="/menzomat/release-post/first-claude-message.png" caption="Prvi chat sa Claudeom oko kartica za menzu" width="810" height="914" align="center" >}}

Nakon par iteracija planiranja, gde smo pregovarali o arhitekturi i dizajnu koda, dizajnu aplikacije i smernicama tokom same izrade, došli smo do nekog plana sa kojim sam bio zadovoljan i rekao sam mu da ga implementira. Rezultat koji sam dobio je izgledao otprilike ovako:

{{< figure src="/menzomat/release-post/prototype-screenshot.png" caption="Prototip aplikacije" width="300" height="531" align="center" >}}

Nije bilo baš nešto lepo, ali je radilo! _(graphic design is my passion momenat)_

Pokazao sam ovo svom društvu i bili su oduševljeni do te mere da su mi gotovo svakodnevno tražili da je skinu. Odlučio sam da aplikaciju malo doteram i podelim instalaciju alpha verzije u grupnom četu.

{{< figure src="/menzomat/release-post/0.1.0-alpha-screenshot.png" caption="Prva alpha verzija aplikacije" width="300" height="428" align="center" >}}

Nakon par dana su mi se javile i neke kolege kojima nisam pričao o Menzomatu. Ispostavilo se da je instalacija krenula da kruži od čoveka do čoveka i da se širi kao korona. Tada sam shvatio da nema nazad i da ću morati zvanično da objavim aplikaciju na Play prodavnici kako bi mogli svi korisnici da dobiju ažuriranja (koja su tada bila preko potrebna jer je aplikacija bila daleko od gotove).

Platio sam 25 dolara Google Play-u i dobio pristup. Ali, tu me je sačekala jedna začkoljica: naime, Google traži da aplikacija prođe 2 nedelje kroz proces testiranja kako bi bila dostupna svima.

Napisao sam (moj prvi) post na ovom blogu gde sam objasnio problematiku, šta je potrebno da se proveri i kako zainteresovane kolege mogu da pomognu sa testiranjem. Prosledio sam screenshot i link do objave u par studentskih grupa i legao da spavam.

## Testiranje

Kada sam sutradan ušao u statistiku, imao sam šta i da vidim! Za samo 24 sata se skoro 200 ljudi pridružilo testerima i preuzelo aplikaciju, a link objave na blogu se proširio toliko da su mi čak i drugovi iz Beograda slali screenshotove kako drugi studenti dele objavu u svojim grupama smera!

{{< figure src="/menzomat/release-post/closed-beta-stats.png" caption="Statistika closed bete" width="1670" height="436" align="center" >}}

Dobio sam dosta povratnih informacija, kako o numeraciji fakulteta, tako i o nekim bugovima koje smo ispeglali. \
Poseban shoutout ide za Mariju sa MATF-a, koja mi je poslala oko desetak dumpova i pomogla da skontam razlike između novosadskih i beogradskih kartica :D

Tokom tog perioda se i aplikacija dosta usavršavala, ubacio sam poseban mod za Beograd, UI je prolepšan, dodati su vidžeti, automatsko skeniranje i još raznorazne sitnice.

Jedan momenat koji mi je ostavio jak utisak je bio kada sam čekao u redu u menzi i čuo kolege pored mene kako pričaju o Menzomatu. Skupio sam feedback od njih i tada sam zapravo shvatio koliko će nam ovo pomoći, ne samo na individualnom nivou što se tiče pregleda stanja, već i kolektivno, jer će sada na aparatu samo čekati ljudi koji uplaćuju obroke, pa će i gužva biti dosta manja.

### Tražio bug u aplikaciji, pronašao bug u Androidu

Jedna zanimljiva stvar koja mi se desila jeste kada mi je prijavljen bug da aplikacija ne registruje uključivanje NFC-ja preko quick settingsa. Taj bug sam odmah rešio i istovremeno sam i ažurirao svoj telefon na Android 17 QPR 2 verziju.

Sutradan sam primetio da imam štucanje NFC-a, gde aplikacija nije htela da očita karticu dok nisam zaključao i otključao telefon. Dao sam Claudeu da mi to popravi i našao je neki bug u našoj NFC logici.

Problem i dalje nije nestao, pa sam mu opet dao da pogleda i onda je iz logova primetio da problem uopšte nije u aplikaciji, već u samom Androidu. Sistem je ponekad posle otključavanja telefona samo „zaboravio“ da ponovo uključi čitanje kartica. Našao je i Googleovu izmenu koja je to verovatno izazvala, a koja je stigla baš uz QPR 2.

Onda je čak i sastavio bug report koji sam poslao programerima Androida i GrapheneOS-a. Prijave su prihvaćene, Google je svoju već prosledio svojim programerima, i nadam se da će uskoro biti ispravljeno.

## Menzomat danas

Danas, 3 nedelje nakon što sam pokrenuo testiranje na Google Play-u, sa zadovoljstvom mogu da kažem da je Menzomat i zvanično spreman i dostupan svima koji imaju Android telefon sa NFC-jem! 

Za sada su testirane kartice studentskih centara u Novom Sadu i Beogradu, ali bi i ostali gradovi trebalo da rade. Ako ne rade, obavezno mi prijavite bug u podešavanjima da i to rešimo :D

Sada moram da razočaram deo studenata koji mi svakodnevno postavlja ovakva pitanja: \
**Menzomat ne može da dopuni obroke**. \
On karticu samo čita (pod uslovom da je čitanje uopšte omogućeno) i na nju ne upisuje ništa, niti je to ikada bio cilj. 

Cilj je bio da se stanje na kartici vidi za sekund, bilo kada i bilo gde, umesto da se ljudi cimaju do menze i stoje ispred aparata koji možda čak i ne radi u tom trenutku.

Pošto se na kartici nalaze ime, prezime, broj indeksa, pa čak i JMBG, privatnost mi je od početka bila na prvom mestu, tako da:

- Aplikacija nema nikakvog pristupa internetu.
- Podaci ostaju na telefonu.
- JMBG se ne prikazuje. 
- Vidžeti ne otkrivaju ništa lično.
- Nema naloga, reklama ni praćenja.

Naravno, sve ovo može da tvrdi bilo ko, pa je zato Menzomat otvorenog koda. Ceo kod je na [GitHub-u](https://github.com/MikMik1011/menzomat) pod AGPL-3.0 licencom i svako može da proveri da li sam ja nešto slagao.

Voleo bih i da Menzomat ne ostane samo moj lični projekat. Napravljen je od studenta za studente, pa bi bilo super da ga i ostali studenti razvijaju. \
Ako neko želi da popravi bug, doda novu funkcionalnost ili samo vidi kako izgleda prava Android aplikacija iznutra, vrata su širom otvorena! Kod, uputstvo za pokretanje i spisak problema su na [GitHub-u](https://github.com/MikMik1011/menzomat).

Ko ne programira, može da pomogne i prijavom greške ili nepoznatog fakulteta direktno iz aplikacije. Uz prijavu ide i poslednja očitana kartica, zajedno sa ličnim podacima, ali se ništa ne šalje dok korisnik sam ne pošalje mejl. Na kraju krajeva, i sama ocena na Play prodavnici mi jako puno znači!


## Dalji planovi

Ovo nikako nije kraj priče o Menzomatu, već je u neku ruku tek početak. Pre svega, plan mi je da aplikaciju izbacim i za iPhone, što će se najverovatnije desiti tek za mesec-dva, jer ovi lopovi iz Apple-a traže 100 dolara godišnje (i bubreg usput) da bih uopšte mogao praviti aplikacije za njih.

Paralelno sa tim, imam dosta ideja o novim funkcionalnostima u aplikaciji pored samog čitanja kartice, kao što su istorija kartica, statistika i histogrami potrošnje obroka, a možda čak i neki načini informisanja o gužvama u menzi kako bi studenti mogli bolje da se organizuju i planiraju dolazak.

Naravno, sve ovo zavisi od dobre volje studentskih centara i firme koja im razvija softver da kartica ostane otvorena za čitanje, jer ako se čitanje onemogući, aplikacija praktično gubi funkcionalnost. 

Tako da:
## Molba za studentske centre

Poštovani studentski centri i firmo koja im razvija softver,

Molim vas da studentske kartice ostanu otvorene za čitanje.

Menzomat ne menja ništa na kartici, ne zaobilazi nikakvu zaštitu i ne povezuje se na vaš sistem. On samo prikazuje studentu ono što već piše na njegovoj kartici. To je korisno i vama: ko proveri stanje na telefonu neće stajati u redu ispred aparata, tako da će i opterećenje samih aparata biti dosta manje.

Nakon izveštaja DRI verujem da će se o zaštiti podataka ozbiljno razgovarati, i to je odlično. Samo vas molim da rešenje ne bude da se zaključa cela kartica za čitanje, jer nije problem u tome što student može da vidi koliko mu je ostalo ručkova.

Ako nešto na kartici treba zaštititi ili, još bolje, ukloniti, to je JMBG. Njega trenutno može da pročita bilo ko ko prisloni telefon na tuđu karticu, a za izdavanje obroka verovatno nije ni potreban.

Takođe, voleo bih da sarađujemo. Rado ću podeliti sve što sam saznao o karticama, ispraviti ono što sam pogrešno protumačio i pomoći koliko mogu. Dovoljan je mejl na [contact@misa.st](mailto:contact@misa.st).

Ne tražimo mnogo, samo da svako može da vidi šta piše na njegovoj kartici. Gužve u menzi će uvek biti, ali neka bar ti redovi budu samo zbog hrane.

Unapred hvala,\
Miša, student koji je predugo čekao u redu