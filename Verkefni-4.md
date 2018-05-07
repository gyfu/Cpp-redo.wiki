Skilaverkefni 4
Athugið að föllin lesaSkra(nafntxt) og skrifaISkra(listi, nafntxt) eru föll sem þið eigið að geta notað aftur og aftur
    1. Sléttar tölur
    a) Búið til fall sem býr til lista sem inniheldur allar sléttartölur frá 1-1001 og skilar listanum (return)
    b) Skrifið fall sem skrifar listan úr lið1 í skrá:  def skrifaiSkra(listi, nafntxt):   Fallið á að taka inn listann og nafnið á skránni.
Skráin gæti litið svona út:

    c) Búið til fall sem les skránna og skilar(return) innihaldinu í lista. 
def lesaSkra(nafnTxtSkra): 
    d) Gerið fall sem tekur listann sem lesinn var úr skránni og prentar hann út: 
def prenta(listi)
    e) Gerið fall sem tekur inn listann úr lið c og skilar (return) meðtalinu með tveim aukastöfum. Prentið út útkomuna
    f) Búið til fall sem tekur inn listann úr lið c og setur allar tölur sem 8 gengur upp í í annan lista, fallið skilar síðan nýja listanum (return)
    g) Skrifið listann úr lið f í nýja skrá (sumarslettartolur.txt). Hérna notið þið fallið úr lið b
    h) Búið til fall sem prentar út listann úr c  með bil milli talna og 10 tölur í línu
Hint  fyrir allan liðinn:   
listi=(skra.read().split(' ')) þessi skipun tekur það sem er í skránni og skiptir tölunum á bili og setur í lista
line.strip()- tekur bil sem gæti vrið fyrir og eftir línu í skrá
listi.remove('')hreinsar upp stak sem hefur ekki tölu tómt
listi=list(map(int,listi) breytir strengjalista í heiltölulista(til að geta fundið summu og meðaltal)

    2. Prímtölur
    a) Búið til fall sem býr til lista sem innheldur prímtölurnar upp að 100 og skilar listanum
    b) Notið fallið skrifaiSkra úr lið 1 til að skrifa prímtölulistann í skrá primtolur.txt
    c) Lesið skrána í lista. Hérna notið þið fallið úr lið 1  lesaSkra(nafnTxtSkra):
    d) Prentið út listan með innihaldi skráarinnar. Hérna notið þið fallið: prenta(listi) 
    e) Búið til fall sem tekur inn listann úr a og prentar út allar tölur sem innihalda 7
    f) Búið til fall sem tekur inn listann úr a finnur fjórðu hverja tölu og skilar þeim í lista
    g) Notið fallið skrifaiSkra(listi) úr lið 1 til að skrifa listann úr lið f í nýja skrá  fjorda.txt. 





    3. Tuple skrá





    a. Búið til fall býr til eitt tuple og skilar því (return)
    b. Búið til fall sem tekur inn tuple og skrifar það í skrá tuple.txt– þetta þarf síðan að gera 3 sinnum og því muna að passa hvaða mode þið notið þegar þið opnið skránna 
    c. Búið til fall sem les skránna og prentar út úr henni
    d. Búið til fall sem leyfir notanda að búa til sitt eigið tuple og skilar því svo (return)
    e. Notið fallið úr lið b til að skrifa notandatuple í sömu skrá og hin tuplin
    f. Búið til fall sem finnur summu fyrstu tupplunar og skilar henni (return)
    g. Prentið út samtölu fyrstu tuplunnar

    4. Dictionary

    a. Búið til fall sem býr til dictionary og skilar því .
    b. Búið til fall sem skrifar dictionary í skránna.
    c. Lesið úr skránni og prentið það út
    d. Bætið við tveimur dictionary í skránna með falli úr a
    e. Búið til fall sem prentar út dictionaryin eitt í einu. Eitt  sett(key,value) í sér línu.