Námsmat

5% Git samþáttun og verkstjórn
10% Hönnun gagnagrunns
5% Fyrirspurnir í gagnagrunnin
Verklýsing
Útgáfufyrirtækið Z sem er nýstofnað ætlar að hasla sér völl í tónlistabransanum. Fyrirtækið er búið að gera samstarfssamninga við efnilega tónlistarmenn og stefnir á frægð og frama í netheimum. 🚀

Útgáfan ætlar að bjóða notendum að spila lög tónlistarmannana á internetinu ókeypis! 
Markmið útgáfunnar er að ná til sem flestra og geta síðan boðið áskrifendum vildarkjör á tónleika ofl. Eftir því sem samfélag fyrirtækisins vex verður það að verðmætara. 👍

Verkefnið gengur út á að hanna gagnagrunn sem geymir upplýsingar um tónlistamenn og tónlist þeirra.
Þið takið fyrir nokkra tónlistarmenn sem þið hafið áhuga á. Safnið saman upplýsingum um þá og lög þeirra til að fá hugmyndir að uppsetningu gagnagrunnsins. Byrjið á að ákveða hvaða gögn þið viljið geyma. Síðan ákveðið þið hve margar töflur þið þurfið (sjá neðar í lýsingunni) og hvaða dálka töflurnar eiga að hafa. Að lokum ákveðið þið hvernig þið ætlið að tengja töflurnar saman.

Teiknið upp töflurnar með aðkomulyklum (Foreign Key) og hvernig þær eiga að tengjast (venslin). Þegar teikningin er tilbúin þá getið þið byrjað að búa til grunn, töflur og setja inn gögn.

Öll gagnagrunnsvinna fer fram í WorkBench og gagnagrunnurinn á að vera vistaður á miðlaranum tsuts.tskoli.is nefnið gagangrunninn t.d.: _„kennitala“hopverk-Gagn1

Skipulagning og hönnun gagnagrunns getur innihaldið eftirfarandi þætti:
dæmi: 0123456789_hopverk-Gagn1

Töflur:
Flytjandi (band)
meðlimir (group) - nöfn
tegund (genre) – pop, rokk, jazz, diskó, etc.
lagalisti (track)
Útgefandi (publisher) - nafn, dagsetning, höfundaréttur
Áskrifandi (member) - nafn, tölvupóstur, heimili
lagaval (tracklist) - flytjandi, lag
Tónleikar (show) - flytjandi, staður, dagsetning
Miðasala (sale) - kaupandi, fjöldi-mida, staður, dagsetning
Þið ákveðið hvaða dálka þið notið og gagnategund dálkanna en hér að neðan er upptalning á þeim dálkum sem eiga að vera í hverri töflu.

Taflan flytjandi verður að hafa eftirfarandi dálka:

ID (primary key)
nofn
faedingardagur/stofndagur
danardagur/lokadagur
lysing/biography
aðrir dálkar.. eitthvað sem þið viljið bæta við
Taflan lagalisti verður að hafa eftirfarandi dálka:

ID (primary key)
nafn_lags
lengd
texti
utgafudagur
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan tegund verður að hafa eftirfarandi dálka:

ID (primary key)
tonl_tegund
flytjandi
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan utgefandi verður að hafa eftirfarandi dálka:

ID(primary key)
nafn
stefna
copyright
Staðsetning
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan askrifandi verður að hafa eftirfarandi dálka:

ID (primary key)
nafn
tolvupostfang
heimili
aðrir dálkar.. eitthvað sem þið viljið bæta við
Taflan lagaval

askrifandi
flytjandi
lag
dagsetning
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan tonleikar verður að hafa eftirfarandi dálka:

ID(primary key)
flytjendur_tonl
staðsetning
dagsetning
midasala
askrifendur_VP
dagskra
aðrir dálkar, eitthvað sem þið viljið bæta við
Taflan miðasala

fjöldi-mida
staður
flytjandi
dagsetning.
aðrir dálkar, eitthvað sem þið viljið bæta við
Setjið færslur í allar töflur að lágmarki:
flytjandi: 5 færslur
lagalisti: 10 færslur pr. flytjanda
tegund: 5 færslur
askrifandi: 5 færslur
lagaval: 10 færslur pr. áskrifanda
utgefandi: 2 færslur
tonleikar: 5 færslur
midasala: 10 færslur pr. tónleika
Gerið eftirfarandi fyrirspurnir:
Sýnið öll lög tiltekins flytjanda (þið veljið flytjandann sjálf).
Sýnið öll lög á tilteknum lagalista (þið veljið titilinn sjálf).
Sýnið öll lög tiltekinnar tegundar tónlistar (þið veljið tegundina sjálf).
Sýnið öll lög sem taka meira en 5 mín í spilun.
Sýnið söluhæsta lag útgáfunnar.
Sýnið nafn flytjanda, lagalista, útgáfudag og útgefanda.
Sýnið fimm lengstu lögin og nöfn flytjanda.
Sýnið fjölda laga eftir tegund – birtið bara þær tvær tegundir sem hafa flest lög.
Sýnið fjölda tónleika, hópað saman eftir flytjendum.
Sýnið nöfn allra áskrifenda, hópað saman eftir flytjendum.
Sýnið hversu mörg lög byrja á bókstafnum A og hversu mörg lög hafa bókstafinn s í nafninu.
Sýndu nöfn og aldur allra flytjanda.
Sýndu meðallengd allra laganna.
Sýndu hversu margir flytjendur eiga fleiri en 4 lög.
Sýndu fjöldra seldra miða á tónleika eins flytjandans.
Bætið við 5 fyrirspurnum þar sem þið notið dálka sem þið hafið bætt við töflurnar.

ALLAR fyrirspurninar ykkar verða að vera úr að minnsta kosti 2 töflum

Nemendur eiga að nota Git samþáttun í hvert skipti sem unnið er í hópverkefninu.
Afurð er metin útfrá vinnuframlagi í Git og verkstjórnun í GitHub.

Ég mæli með því að nota GitHub "Project" bæði í hugmynda- og skipulagsvinnuna. 
Wiki er tilvalið til að halda dagbók og skrá inn framvindu verkefnisins ásamt heimildaskrá.

Útgáfustýring: Verkstjórn og greinargerð um vinnuferlið.
Efnisöflun og hugmyndavinna í "Project"
Skráið allar hugmyndir
Gerið grein fyrir hvaðan efnið er tilkomið í heimildaskrá. Notið WIKI skrá til þess
Skipulagsvinna í "Project"
Skráið hvað á að gera í verkefnaáætlun. Gerið tímaáætlun og skráið hver á að framkvæma tiltekna verkþætti.
Dagbók, notið Wiki
Kynning - nöfn ofl.
Skráið vinnuferlið, hvernig það gengur frá byrjun til enda
Það má samnýta lokaverkefni VEF2 og GAGN1 og hafa eina geymslu fyrir bæði verkefnin. Miðað er við að nemendur séu saman í umræddum áföngum.

Námsmat
Nemendur skila verkefninu hver fyrir sig í INNU vegna þess að einkunn er metin útfrá vinnuframlagi í Git og verkstjórnun í GitHub.

5% Útgáfustýring - Undirbúningsvinna

Greinargerð (Readme.md)
Verkáætlun (Project - milestones)
Hugmynda- og skissuvinna (Project)
Dagbók (Wiki)
10% Hönnun gagnagrunns

gagnagrunnurinn er á tsuts.tskoli.is
5% Fyrirspurnir í gagnagrunn

Allar fyrirspurnir eru í .sql skrá sem skilað er í geymsluna
Verkefnaskil
Öllum vinnugögnum er skilað í GitHub hópverkefnageymslunua (repository)
Greinargerð og hugmyndavinna (skissur ofl).
Dagbók og Heimildaskrá
Gagnagrunni er skilað á http://tsuts.tskoli.is/
Tengli (link) á Github geymslu er skilað í INNU. 
Athugið að hópverkefnið er lykilmatsþáttur.