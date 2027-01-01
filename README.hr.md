# Put do RSI-ja

**Josué Iñaki Pico (Aero-by-AI)** · stanje na dan 1. siječnja 2027.

[English](README.md) · [Português](README.pt.md) · [中文](README.zh.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [العربية](README.ar.md) · **Hrvatski** · [Български](README.bg.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

AI je doista poboljšao samoga sebe tek kada verzija koju je stvorio može napraviti bolju sljedeću izmjenu nego što bi je napravio original, s istom greškom za popraviti i istim brojem pokušaja.

To je ciljna crta koju koristim za rekurzivno samopoboljšanje (RSI). Moji je modeli još nisu prešli. Ova stranica je dosadašnji put: što sam proučio, što je nedostajalo, što sam izgradio, što sam izmjerio i što je pošlo po zlu.

Za mene je RSI dvoje zajedno: **skup alata koje AI doista može koristiti i skup jasno određenih pravila za proces poboljšanja.** Kad sam krenuo tražiti, skup alata nisam našao, pa sam ga počeo graditi.

[O metodi: istraživačko eksperimentiranje](#about-the-method) · [Što je nedostajalo](#što-je-nedostajalo) · [Debugger](#debugger) · [Put](#put) · [Brojke](#brojke) · [Pogreške koje su postale pravila](#pogreške-koje-su-postale-pravila) · [11 pravila](#11-pravila) · [Što sam proučio](#što-sam-proučio) · [Danas](#danas)

<a id="about-the-method"></a>

## O metodi: istraživačko eksperimentiranje

Studije i testovi u ovom repozitoriju rade se *istraživačkim eksperimentiranjem*: polaze od početnog koncepta, a ne od gotove teorije, i slijede ono što eksperimenti pokažu. Ne može se stići na potpuno novo mjesto s priručnikom koji već govori kakav je put i kako funkcionira.

Zato ćete usred znanstvenih dijelova naći maštovite nazive i analogije, ponekad za stvari koje već imaju stručni naziv. Ovdje, na primjer, *memorijski sklop* je mala izmjena u težinama koja čuva razgovor. Naziv pokazuje kako se ideja istraživala. Svaki rezultat počiva na mjerenjima, kontrolama i ograničenjima zapisanima uz njega.

## Što je nedostajalo

AI koji radi na sebi mora prolaziti krug: naći grešku, pogledati unutra, nešto promijeniti, izmjeriti, poništiti ili zadržati, zapamtiti, krenuti ispočetka. Svaki korak treba alat.

| Da bi se poboljšao, AI mora | Što sam našao | Što sam izgradio | Dokle je stiglo |
|---|---|---|---|
| **Vidjeti sebe dok radi** | Dobre istraživačke biblioteke, za model koji same učitaju | Tragovi sloj po sloj u [live-weights](https://github.com/Aero-by-AI/live-weights) i trag odgovora u [Demiurge](https://github.com/Aero-by-AI/demiurge), koji pokazuje dijelove iza neke riječi | Radi na cijelom modelu od 35B |
| **Promijeniti se bez ponovnog pokretanja** | Izmijeniti datoteku, pretvoriti, kvantizirati, sve ponovno učitati | Uređivanje težina u memoriji GPU-a, dok model radi | Radi, i svaka se izmjena može poništiti |
| **Stati usred misli** | Debuggeri koji pokreću model unutar sebe | Debugger koji se priključuje na engine koji već radi (Gufo, izgrađen s mojom zakrpom) | Zaustavljanje i nastavak rade na cijelom modelu: 300 od 300 odgovora nepromijenjeno. Izmjena stanja dok model stoji dokazana je na kopiji skraćenoj na 4 sloja |
| **Znati je li postao bolji** | Lako je pustiti model da sam sebe ocjenjuje | Sudac od običnog koda, zapečaćena pitanja i nasumične kontrole | Radi, i dosad nije odobrio nijedno poboljšanje |
| **Pamtiti što je pokušao** | Kontekst koji se puni i troši | Memorijski sklopovi i bilježnica koja prelazi iz jednog pokretanja u sljedeće | Sklopovi su prošli kratka ispitivanja, a dugi rad se upravo ispituje. Bilježnica između pokretanja je izgrađena, ali još nije korištena sa stvarnim modelom |
| **Slijediti proces** | Labavi recepti | 16 pravila za najmanju izmjenu, 11 pravila za RSI | Qwen4 je već uredio sam sebe s tih 16. Onih 11 nije dokazano kao cjelina |

## Debugger

Recimo da AI ima ideju o vlastitim težinama. Na uobičajen način promijeni datoteku, pretvori je, ponovno učita oko 49 GB i tek tada sazna da je ideja bila loša. Za sljedeću ideju sve kreće ispočetka.

S debuggerom koji radi uživo, ideja ulazi u model koji radi, pitanje se odmah postavlja, a izmjena izlazi. AI može pogriješiti mnogo puta zaredom dok je isti model i dalje učitan, a nitko ne mora dirati stroj. Zato ovo smatram jednim od najvažnijih alata za stvarno i potpuno autonomno samopoboljšanje: **omogućuje AI-ju da radi na modelu koji radi, u trenutku dok radi.**

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/editor-qwen4.jpg" alt="Ploča live-weights s otvorenim uređivačem težina na modelu Qwen4" width="100%"></p>

Postoje tri injekcije uživo, svaka na drugom mjestu:

1. **U težine.** Zaseban program pronalazi tenzore u memoriji GPU-a (648 od 882 u Qwen4) i piše u njih dok je model učitan. Datoteka na disku ostaje kakva je bila, a vraćanje postavlja izvorne bajtove natrag.
2. **U misao.** Model stane nakon nekog sloja, usred riječi. Stanje se može čitati i mijenjati. Zatim napravi korak od jednog sloja ili nastavi isti izračun.
3. **U pamćenje.** Razgovor postaje mala izmjena u težinama. Ona uđe, 32 stalna simbola jednom prođu kroz model, i ona izađe. Model se sjeća razgovora, a da u kontekstu nema tekst.

[Tablica u live-weights](https://github.com/Aero-by-AI/live-weights#readme) uspoređuje debugger s ostalima koje sam pročitao, prema tri kriterija: zaustavlja izračun usred riječi, mijenja stanje dok model stoji i radi na zasebnom engineu koji je već pokrenut.

## Put

**Od 27. do 29. studenoga. Počelo je od štete.** Htio sam znati što sažimanje pokvari u modelu, od jedne težine pa do odgovora. Očekivao sam da ću naći mjesto štete. Ona nema mjesto: raširena je posvuda. Ono što se vidi jest sumnja. Na jednom skupu računa provjera onih 20% odgovora u koje je izvorni model bio najmanje siguran otkrila je 78% njegovih pogrešaka. U sažetim verzijama otkrila je od 39% do 68%.†

**11. prosinca. Malo i jeftino.** Ne mogu se natjecati s tvrtkama koje rade ispitivanja od više milijuna. Odlučio sam da deset dobrih testova od 10 minuta vrijedi više od jednoga od sat vremena. U malom modelu 3 od 196 matrica vratile su 18,7% onoga što je sažimanje oduzelo. Tri nasumične vratile su 2,7%.

**20. prosinca. Budan model.** Zapitao sam se zašto se težine moraju uređivati u datoteci ako su već u memoriji. Tog je dana prva izmjena upisana u učitani model. Odgovor se promijenio, vratio sam je, i izvorni se odgovor vratio identičan.† live-weights je sutradan postao javan.

**21. i 22. prosinca. Slijepa potraga.** Dana 21., kad je sudac bio spreman, provedena su 102 pokušaja, preskakanjem slojeva ili pojednostavljivanjem matrica, i nijedan nije odobren.† Dana 22. tražio sam „područje za matematiku” i isključio 45 stručnjaka koji su tako izgledali. Teški računi ostali su na 24 od 24.† Vještina ne živi ondje gdje zasvijetli.

**24. prosinca. Pulse.** Model je izmišljao o činjenici koju je znao.† Umjesto da tražim naslijepo, napisao sam točan odgovor i pratio oba puta, točan i njegov. U početku je potraga kretala od sloja na kojem su bili najudaljeniji, i na novom je slučaju propala još iste noći. Otad pregledava cijeli model, kreće ondje gdje dodir najviše pomaže, širi se na obje strane i traži najmanju izmjenu koja vraća odgovor. Istog sam dana izbacio „AGI” iz ciljeva i zadržao RSI, s ciljnom crtom s vrha ove stranice.

**25. prosinca. Model je uredio sam sebe.** Promijenio sam i model: prethodni je bio izmijenjen prije nego što je stigao do mene i mogao je onečistiti rezultate. Qwen4 je dobio 15 pravila i alate. Prva izmjena koju je odobrio nije prošla moju provjeru, jer su nasumične izmjene činile isto u 6 od 10 izvlačenja. Popravio sam pravila, kojih je tada postalo 16, i pokušao je ponovno. Odabrao je pitanje, napisao ciljni odgovor, pregledao svojih 40 slojeva u skupinama po četiri i promijenio četiri od njih. Ta je izmjena nadmašila kontrole.

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/self-edit-qwen4.png" alt="Qwen4 je tijekom rada izmijenio četiri vlastita sloja. Prije izmjene ne navodi broj umrlih u Velikoj kineskoj gladi. Poslije ga navodi" width="100%"></p>

Pokazala je i granicu. S uključenim razmišljanjem izvorni je model već znao odgovor. Izmjena ga nije naučila ništa novo: samo je modelu omogućila da bez razmišljanja kaže ono što je već znao. A od 12 drugih pitanja o cenzuriranim temama dva su postala lošija.

**26. prosinca. Curenje.** Cijeli je krug propao i model je oko tri sata odbijao svaki zahtjev. Krivio sam jačinu izmjena. Uzrok je bio sam upis, koji je prelazio kraj bloka memorije GPU-a i oštećivao tenzor pohranjen odmah iza. Kad sam to shvatio, mogao sam predvidjeti koji će susjed biti pogođen: 146 od 146.

**27. prosinca. Ustrajnost.** Stroj se srušio usred testa, prije ijednog korisnog broja. Ponovio sam ga sa stankama i završio je. Te sam noći započeo Demiurge, laboratorij koji pokreće model od 35B s diska, sa svakom glavom i svakim stručnjakom na dohvat ruke. Zatim je došao Pulse Core, jezik za pisanje sklopova koji ulaze u model i izlaze iz njega. Oba su postala javna 29.

**28. prosinca. Jedna kopija radi na drugoj.** Jedna kopija modela Qwen4 dobila je alate da popravi drugu. Našla je stvarnu grešku: pisanje unatrag riječi od šest ili više slova. Isprobala je pet izmjena i ništa nije popravila. Pogriješila je i u točnim rješenjima, na istim temama kao i kopija koju je ispitivala. Istina mora doći izvana.

**29. prosinca. Pamćenje bez teksta.** Razgovor pretvoren u sklop odgovorio je na 9 od 9 pitanja. Druga verzija, stalno uključena, pogodila je 4. Bolje radi kad se okine jednom i ode.

**31. prosinca. Dijelovi zajedno.** Vidi [Danas](#danas).

† Izmjereno na modelu Qwen3.8-Flash-Next, prethodnom modelu. Sve ostalo ovdje je Qwen4-35B-A3B, osim 11. prosinca, što je Qwen2.5-1.5B.

## Brojke

Brojka malo znači bez one pokraj nje, pa svaki rezultat dolazi sa svojom kontrolom.

| Pitanje | Rezultat | Kontrola | Presuda |
|---|---|---|---|
| Mogu li slijepe izmjene poboljšati model?† | Odobreno 0 od 102 pokušaja. Najbolji je porastao s 269 na 285 od 512 na poznatim vrstama pitanja | Ista izmjena na novim vrstama: s 297 na 296 od 384 | Nije uspjelo |
| Može li model odabrati vlastitu izmjenu? | Navodi broj u 6 od 12 formulacija | Original 0 od 12, nasumično 3 od 60, smjerovi iz drugih tema 2 od 120 | Prošlo, jedan slučaj |
| Je li ta izmjena naškodila njegovoj matematici? | 130 od 134 teška zadatka | Original 130, nasumično 128, 129 i 131 | Nema vidljivog gubitka, ali je test blizu svoje gornje granice |
| Je li važno koji se neuroni mijenjaju? | Ispričane 24 od 30 tema, zakretanjem 0,09% neurona u slojevima od 8 do 36 | Nasumični neuroni: 4, 0 i 1 | Da, ali puni kriterij nije ispunjen: u 10 odgovora je i izmišljao ili poricao, naspram 3 kod originala |
| Može li se promijeniti jedno ponašanje bez diranja ostatka? | Odbijanje se preokrenulo u 19 od 30 formulacija, prije 7 | Sljedeća se riječ promijenila u 108 od 300 nepovezanih tekstova | Nije uspjelo: curi |
| Možemo li naći dijelove koji su odlučili o riječi? | Pronađenih 8 dijelova težilo je više od 8 nasumičnih u 24 od 24 teksta | Njihovo uklanjanje promijenilo je riječ u 11 od 24 teksta, nasumičnih u 2 od 120 izvlačenja | Prošlo |
| Tko vraća početak razgovora? | 16 od 160 glava pažnje podiže točne tokene činjenica s 42,1% na 85,5% | Najbolja od 3 nasumične skupine: 66,9% | Prošlo pri čitanju. Pri pisanju 15 od 36 |
| Rješava li poticaj „znatiželje” više zagonetki? | 35 od 40 | Bez poticaja 37, nasumični poticaj 39 | Nije uspjelo |
| Može li razgovor postati izmjena u težinama? | 9 od 9, s 32 pozicije umjesto 117 do 139 | Ništa 0 od 9. Sklop iz drugog razgovora 0 od 9 pri čitanju, 1 po automatskoj ocjeni | Prošlo, u kratkim razgovorima |
| Računa li Demiurge isto kao referenca? | 63.326.236 vrijednosti, 0 različitih | Referenca je CPU kod iz Gufa | Prošlo, na 24 tokena |

Pojedinosti, ograničenja i druge studije: [tehnički nalazi](https://github.com/Aero-by-AI/live-weights/tree/main/findings) i [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed).

## Pogreške koje su postale pravila

- **„0 od 3 nasumično” me zavaralo.** Isto je pitanje kasnije dalo 6 od 10. Tri izvlačenja ne dokazuju ništa, pa ih je sada najmanje 10.†
- **Slučajnost može biti slab protivnik.** Nasumični je smjer remetio običan tekst 3,4 puta manje od stvarnog. Jaka je kontrola stvarni smjer iz druge teme.
- **Vjerojatnost je porasla, a odgovor je bio pogrešan.** U jednom je slučaju potraga rekla „točno” za odgovor koji je poricao činjenicu. Sada se čita cijeli odgovor.†
- **Ispitivao sam samo bez razmišljanja.** S uključenim razmišljanjem model je već znao. Greška se broji samo ako opstane u oba slučaja.
- **I ravnalo drhti.** Promjena zadnjeg bita ili zadnja dva u jednom retku jednog sloja već mijenja sljedeću riječ u oko 35 od 300 tekstova. Svaki se učinak sada uspoređuje s time.
- **Računi ne mjere sve.** Miješanje cijele matrice u sloju 10 ili 21 srušilo je manje od 4 od 64 zbroja. Kad sam prešao na obične tekstove, s matricom u sloju 5, šteta je bila u pričama, osjećajima i dijalogu, a gotovo nikakva u činjenicama i kodu.
- **Popraviti slučaj i pokvariti susjeda nije popravak.** Susjedi se sada biraju prije izmjene.

## 11 pravila

Proces koji ovdje mora slijediti svaki AI, tko god vodio:

1. Naći stvarnu grešku, ponovljenu u više formulacija i s uključenim razmišljanjem.
2. Provjeriti istinu izvan modela, u dva izvora.
3. Prilagođavati samo ono što model već zna.
4. Prije bilo kakvog diranja zapisati točan odgovor, što bi značilo odustajanje i što se ne smije pogoršati.
5. Jedna izmjena odjednom, najmanja koja djeluje.
6. Filtrirati s 10 nasumičnih izmjena jednakog poticaja. Odobriti samo ako pobijedi svih 20k − 1, k = isprobane izmjene.
7. Odlučiti čitanjem odgovora na pitanja koja nisu korištena u potrazi.
8. Tko uređuje, ne vidi, ne mijenja i ne ocjenjuje završni test.
9. Uvijek se vratiti na odobreno stanje i provjeriti da je tako.
10. Zabilježiti sve, i neuspjehe. Sljedeći krug počinje čitanjem toga.
11. Zvati to RSI samo ako novi model uredi kopiju istog modela bolje nego original.

Pravila od 3 do 7 proizašla su iz mojih vlastitih mjerenja. Ostala su još kandidati, a pravilo 1 je pola-pola.

## Što sam proučio

**Modeli koji mijenjaju sami sebe.** Nisam prvi koji je naveo model da uredi sam sebe. Ovo su radovi s kojima uspoređujem svoj:
- [STaR](https://arxiv.org/abs/2203.14465) (2022): model uči iz vlastitog zaključivanja kad se odgovor može provjeriti.
- [SEAL, Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) (2025): model piše vlastite podatke za učenje.
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (16. studenoga 2026.): model polazi od dijagnoze vlastite greške.
- [Recursive Self-Editing](https://arxiv.org/abs/2611.29513) (22. studenoga 2026.): pet generacija izmjena koje je napisao model.
- [Self-Improvement Memory](https://arxiv.org/abs/2611.18856) (13. studenoga 2026.): čuvanje svakog pokušaja, i onih neuspjelih. Moja bilježnica između pokretanja prilagođava tu ideju i još nije dokazana.

**Gdje živi znanje i kako ga urediti:**
- [ROME](https://arxiv.org/abs/2202.05262) i [MEMIT](https://arxiv.org/abs/2210.07229): uređivanje činjenica, uz ispitivanje susjeda kao i cilja.
- [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717): osnova izmjene koju koristi Pulse.
- [LASER](https://arxiv.org/abs/2312.13558): smanjivanje ranga jednog sloja.
- [MeZO](https://arxiv.org/abs/2305.17333): prilagodba isprobavanjem, bez povratne propagacije.
- [Tuned Lens](https://arxiv.org/abs/2303.08112): čitanje onoga što svaki sloj već zna.

**Pamćenje:** [Attention Matching](https://arxiv.org/abs/2602.16284), [Latent Context Compilation](https://arxiv.org/abs/2602.21221), [Self-Keyed In-Parameter Memorization](https://arxiv.org/abs/2610.36948) i [Retrieval Head](https://arxiv.org/abs/2404.15574).

**Projekti na kojima ovo stoji ili od kojih je učilo:** [Gufo](https://github.com/gufo-org/gufo), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Project Maya](https://github.com/mw00/project-maya), [Heretic](https://github.com/p-e-w/heretic), [weights-lab](https://github.com/oumi-ai/weights-lab), [RogueLM](https://github.com/italianconcerto/roguelm), [Calmer](https://huggingface.co/Xananthium/Calmer-Qwen3.8-Flash-Next) i otvoreni modeli tima Qwen.

## Danas

Alati postoje jedan po jedan. Ono što sada gradim spaja ih u jedan krug, s jednim AI-jem i jednim sucem od koda:

- AI dobije mali cilj i radi korak po korak.
- U svakom koraku odabere izmjenu na nekom dijelu modela. Program je primijeni, postavi pitanja, usporedi odgovore s točnima i poništi je.
- Šest sićušnih pravila ulazi kao sklopovi, svako u svom trenutku: početak, svaki korak, skretanje s puta, uspjeh, neuspjeh i dostignut cilj.
- Kontekst se čisti u svakom koraku. Ostaje kratka bilješka, a teme koje se ne koriste blijede.
- Isti AI radi i s isključenim svime ovime. To je kontrola.

Prvo pokretanje završilo je 31. prosinca, s tri mala cilja i samo jednim pokretanjem svake strane. S uključenim krugom AI je ispunio 2 od 3 cilja, a kontrola 1. Na pitanjima koja nikad nije vidio krug nije dobio ništa u odnosu na kontrolu: 0 točnih prema 1, od 6, u prvom cilju, a u druga dva jednako na obje strane (4 od 8 i 5 od 8). U trećem cilju kontrola je svojih 12 koraka potrošila pišući izmjene koje program odbija, a upozorenje nije reklo zašto, pa dio razlike može dolaziti odatle. Ovaj krug još nije javan.

Što je još otvoreno:

- Nijedna izmjena nije poboljšala model i ujedno prošla zapečaćena pitanja.
- Ne znam kako popraviti jedan odgovor a da ne procuri u druge.
- Pamćenje pomoću sklopa nije dokazano u dugim razgovorima.
- Još nisam mogao ispitati bi li moj poboljšani model sljedeću izmjenu napravio bolje od originala. To je pitanje koje odlučuje o svemu.

## Alati

| | |
|---|---|
| [live-weights](https://github.com/Aero-by-AI/live-weights) | Uređivanje, debugiranje i mjerenje modela dok radi |
| [Demiurge](https://github.com/Aero-by-AI/demiurge) | Laboratorij za unutrašnjost modela: praćenje, isključivanje, ubacivanje |
| [Pulse Core](https://github.com/Aero-by-AI/pulse-core) | Jezik za sklopove koji ulaze i izlaze |
| [weights-mcp](https://github.com/Aero-by-AI/weights-mcp) | Omogućuje AI-ju da sam čita i uspoređuje težine |
| [agent-sandbox](https://github.com/Aero-by-AI/agent-sandbox) | Zatvorena kutija u kojoj model radi na vlastitim težinama |
| [eval-mutation](https://github.com/Aero-by-AI/eval-mutation) | Namjerno kvari model da se vidi primjećuje li to test |
| [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed) | Karta modela: svaki tenzor, svaka jednadžba |

Zapis o izmjeni koju je Qwen4 napravio na sebi, uključujući neuspjeli pokušaj, nalazi se u [`examples/self-edit`](https://github.com/Aero-by-AI/live-weights/tree/main/examples/self-edit).
