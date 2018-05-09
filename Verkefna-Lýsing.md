Verklýsing
Útgáfufyrirtækið Z sem er nýstofnað ætlar að hasla sér völl í tónlistabransanum. Fyrirtækið er búið að gera samstarfssamninga við efnilega tónlistarmenn og stefnir á frægð og frama í netheimum. 🚀

Útgáfan ætlar að bjóða notendum að spila lög tónlistarmannana á internetinu ókeypis! 
Markmið útgáfunnar er að ná til sem flestra og geta síðan boðið áskrifendum vildarkjör á tónleika ofl. Eftir því sem samfélag fyrirtækisins vex verður það verðmætara. 👍

Verkefnið gengur út á að hanna gagnagrunn sem geymir upplýsingar um tónlistamenn og tónlist þeirra.
Þið takið fyrir nokkra tónlistarmenn sem þið hafið áhuga á. Safnið saman upplýsingum um þá og lög þeirra til að fá hugmyndir að uppsetningu gagnagrunnsins. Byrjið á að ákveða hvaða gögn þið viljið geyma. Síðan ákveðið þið hve margar töflur þið þurfið (sjá neðar í lýsingunni) og hvaða dálka töflurnar eiga að hafa. Að lokum ákveðið þið hvernig þið ætlið að tengja töflurnar saman.

Teiknið upp töflurnar með aðkomulyklum (Foreign Key) og hvernig þær eiga að tengjast (venslin). Þegar teikningin er tilbúin þá getið þið byrjað að búa til grunn, töflur og setja inn gögn.

Öll gagnagrunnsvinna fer fram í WorkBench og gagnagrunnurinn á að vera vistaður á miðlaranum tsuts.tskoli.is

Skipulagning og hönnun gagnagrunns getur innihaldið eftirfarandi þætti:
dæmi: 0123456789_hopverk-Gagn1
Töflur:
flytjandi (artist)
lag (song)
tegund (genre)
utgefandi (publisher)
listalog (tracklist)
notandi (member)
notandalisti (playlist)
Val/option

tónleikar (show)
miðasala (ticketsale)
Hér að neðan er upptalning á þeim dálkum sem eiga að vera í hverri töflu. Þið ákveðið gagnategund dálkanna og bætið við dálkum t.d. fyrir aðkomulykla.

Taflan flytjandi verður að hafa eftirfarandi dálka:
flytjandi_ID (primary key)
nafn
stofndagur
lokadagur
lysing
aðrir dálkar.. eitthvað sem þið viljið bæta við
Taflan lag verður að hafa eftirfarandi dálka:
lag_ID (primary key)
heiti
lengd
texti
utgafudagur
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan tegund verður að hafa eftirfarandi dálka:
tegund_ID (primary key)
nafn
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan utgefandi verður að hafa eftirfarandi dálka:
utgefandi_ID(primary key)
nafn
netfang
stadsetning
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan notandi verður að hafa eftirfarandi dálka:
notandi_ID (primary key)
nafn
faedingardagur
netfang
heimili
aðrir dálkar.. eitthvað sem þið viljið bæta við
Taflan notandalisti
lagaval_ID (primary key)
heiti
stofndagur
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan listalog
listalag_PK (primary key)
rod
aðrir dálkar, eitthvað sem þið viljið bæta við
Val/option

Taflan tonleikar verður að hafa eftirfarandi dálka:
tonl_ID (primary key)
flytjandi_FK
stadur
dagsetning
dagskra
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan midasala
sala_ID
tonl_FK
notandiVP
aðrir dálkar, eitthvað sem þið viljið bæta við
Yfirlitsmynd af gagnagrunni
Setjið færslur í allar töflur að lágmarki:
flytjandi: 10 færslur
lag: 3 færslur pr. flytjanda
tegund: 5 færslur
notandi: 7 færslur
notandalisti: 5 færslur pr. notanda
utgefandi: 5 færslur
Gerið eftirfarandi fyrirspurnir:
Sýnið heiti og útgefanda allra laga tiltekins flytjanda (þið veljið flytjandann sjálf).
Sýnið nafn, heiti allra lagalista sem tiltekið lag er á (þið veljið lagið sjálf).
Sýnið heiti og lengd allra laga sem tilheyra tegundinni „rapp“.
Sýnið heiti, lengd, og útgáfudag allra laga sem taka meira en 5 mín í spilun, raðað eftir lengd.
Sýnið vinsælasta lag útgáfunnar (þeas mest valið af notendum).
Sýnið nafn notanda, heiti á lagalista notanda, útgáfudag lagalistans.
Sýnið heiti og nafn flytjanda á fimm lengstu lögunum.
Sýnið fjölda laga eftir tegund – birtið bara þær þrjár tegundir sem hafa flest lög.
Sýnið nöfn allra notanda og fjölda lagalista sem þeir eiga.
Sýnið hversu mörg lög byrja á bókstafnum A og hafa bókstafinn s í nafninu.
Sýndu heiti og útgefanda laga sem eru gefin út fyrir 2015
Sýndu meðallengd allra laganna.
Sýnið nafn og lýsingu allra flytjenda sem eiga fleiri en 4 lög.
Sýnið heiti allra flytjanda og fjölda laga sem hver og einn á
Bætið við 5 fyrirspurnum. Allar fyrirspurnirnar ykkar verða að vera úr að minnsta kosti 2 töflum
Útgáfustýring: Verkstjórn og greinargerð um vinnuferlið.
Efnisöflun og hugmyndavinna í "Project"
Skráið allar hugmyndir
Gerið grein fyrir hvaðan efnið er tilkomið í heimildaskrá. Notið WIKI skrá til þess
Skipulagsvinna í "Project"
Skráið hvað á að gera í verkefnaáætlun. Gerið tímaáætlun og skráið hver á að framkvæma tiltekna verkþætti.
Dagbók, notið Wiki
Kynning - nöfn ofl.
Skráið vinnuferlið, hvernig það gengur frá byrjun til enda
Nemendur eiga að nota Git samþáttun í hvert skipti sem unnið er í hópverkefninu. Ég mæli með því að nota GitHub Project bæði í hugmynda- og skipulagsvinnuna. Wiki er tilvalið til að halda dagbók og skrá inn framvindu verkefnisins ásamt heimildaskrá.

Það má samnýta efni úr lokaverkefni VEF2 og GAGN1.

Námsmat 20% af heildareinkunn
5% Útgáfustýring - Undirbúningsvinna
7% Hönnun gagnagrunns
8% Fyrirspurnir í gagnagrunn
Verkefnaskil
Öllum vinnugögnum er skilað í GitHub hópverkefnageymslunua (repository)
Greinargerð (Readme.md)
Verkáætlun (Project - milestones)
Hugmynda- og skissuvinna (Project)
Dagbók (Wiki)
Allar fyrirspurnir eru í .sql skrá. Þær eiga að vera með númeruðum spurningum og svörum
Tengli (link) á Github geymslu er skilað í INNU
Gagnagrunni er skilað á http://tsuts.tskoli.is/
Nemendur skila verkefninu hver fyrir sig vegna þess að einkunn er metin útfrá vinnuframlagi í Git og verkstjórnun í GitHub.

Athugið að hópverkefnið er lykilmatsþáttur.

Gangi ykkur vel 😉