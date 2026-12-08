#maturita
#HS 
#school 
#networks 
# IPv4 Adresace a Subnetace
- účel IP adresace
- zápis, struktura a druhy IPv4 adres
- subnetace, VLSM.
# Účel IP Adresace
- Celá třetí vrstva nám umožňuje komunikaci mezi vzdálenými sítěmi
	- IP adresace nám tedy umožňuje při komunikaci unikátně identifikovat zdroj a cíl
	- IP adresace nám říká kde v síti se nějaký hostitel nachází
- Umožňuje přenos paketů mezi sítěmi
- Umožňuje nám zjistit náležitost nějakého prvku do nějaké sítě
	- Pomocí adresy prvku a masky podsítě jsme schopni zjistit, zda do dané podsítě patří nebo ne
# Zápis, Struktura a Druhy IPv4 Adres
## Zápis
- IPv4 adresy se zapisují v desítkové soustavě pomocí čtyřčíslí odděleného tečkami, kde každé číslo nabývá hodnot od 0 do 255
	- Formát tedy vypadá jako $X.X.X.X$ ($0\le{X}\le255$)
	- Každé číslo reprezentuje jeden bajt
## Struktura
- IPv4 adresa má 4 bajty, neboli 32 bitů
- IPv4 adresa se skládá ze dvou částí
	- Hostitelská část
		- Označuje část adresy, která je pro prvky v dané síti různá
		- Slouží k identifikaci hostitelů v dané síti
	- Síťová část (prefix)
		- Označuje část adresy, která je pro všechny prvky v dané síti stejná
		- Slouží k identifikaci sítě
- Síťová část je v adrese první a po ní následuje část hostitelská
- Jak velkou část adresy tvoří sítová část nám určuje maska sítě, což je hodnota o stejné bitové délce jako IPv4 adresa (tedy 32 bitů), která má na začátku $N$ jedniček a pak zbytek samé nuly.
	- Místo masky se tedy pro zápis občas používá *prefix-length* (/N)
	- Masku s adresou můžeme skombinovat pomocí operace AND (logický součin) a dostaneme adresu sítě (síťovou část hostitelské adresy)
		- Logický součin funguje tak, že se podíváme na jednotlivé bity v adrese a v masce, a do výsledné adresy sítě zapíšeme $1$ pouze pokud se $1$ nachází jak v adrese tak v masce.
Například:
Adresa: $00010011.11101110.00001111.11001100$
Mask: $11111111.11111111.11110000.00000000$
Síť: $00010011.11101110.00000000.00000000$
- Při subnetaci sítě lze IP adresu nadále dělit na číslo sítě, číslo podsítě a číslo hostitele.
	- Například u $\color{green}\mbox{sítě}$ $10.0.0.0/8$ a $\color{red}\mbox{subnetu}$ $10.0.0.0/16$ a $\color{blue}\mbox{hostitele}$ $10.0.0.1$ bychom měli
		- $\color{green}10.\color{red}0.\color{blue}0.1$
- Každá sít IPv4 má adresu sítě (hostitelská část je nulová), broadcast adresu (hostitelská část nabývá nejvyšší možné hodnoty — samých jedniček) a pak jednotlivé hostitelské adresy, které je možné přiřadit hostitelům v dané síti
## Druhy IPv4 Adres
### Obecné Rozdělení
Rozdělení podle počtu cílů
- Unicast
	- Adresuje pouze jednoho unikátního hostitele
	- Obecně se jedná o adresy z rozsahu $0.0.0.0$ až $223.255.255.255$
		- Některé adresy z tohoto rozsahu ovšem mají speciální význam
- Multicast
	- Cílem je specifická skupina hostitelů (například routery)
	- Obecně se jedná o adresy z rozsahu $224.0.0.0$ až $239.255.255.255$
		- Rozsah $224.0.0.0$ až $224.0.0.255$ je pak určen pouze pro místní síť a využívají ho tak protokoly v místní síti operující (OSPF, RIP...)
- Broadcast
	- Limited Broadcast
		- Speciální druh broacastu
		- Všichni hostitelé v místní síti
		- Adresa 255.255.255.255
		- Specifické potřeby (ARP, jmenný překlad NetBIOS...)
	- Directed Broadcast
		- Nejvyšší hodnota hostitelské části v dané síti
		- Například: $10.0.0.255/24$
Privátní vs Veřejné
- Privátní rozsahy
	- IP adresy z veřejného rozsahu jsou v internetu globálně směrovatelné
		- Pro IPv4 již byly vyčerpány (foreshadowing)
			- Kvůli tomu se začaly využívat privátní adresy a jejich překlad pomocí NAT
	- Máme tři rozsahy o různých velikostech
		- $10.0.0.0/8$
		- $172.16.0.0/12$
		- $192.168.0.0/16$
	- Nejsou globálně směrovatelné v internetu
		- Je třeba je překládat pomocí služby NAT
Speciální adresy
- Loopback
	- Cílem je aktuální hostitel (ten který se na danou IP adresu dotazuje)
	- $127.0.0.0/8$
- Link-Local
	- $169.254.0.0/16$
	- APIPA (Automatic Private IP Addressing)
	- Lze využít pouze v místní síti
	- Vhodné pro komunikaci peer-to-peer
	- Operační systémy mohou přiřadit automaticky, pokud se nepodaří přidělit nastavenou internetovou konfiguraci adresu nebo selže DHCP
- Test-Net adresy
	- $192.0.2.0/24$
	- Určeny pro výuku a studium
		- Dokumentace, příklady...
- Experimentální adresy
	- $240.0.0.0$ až $255.255.255.254$
	- Pro budoucí využití
### Classful Rozdělení
- Rozdělení celého IP rozsahu do několika tříd o různých délkách prefixu
	- Již zastaralé
- Class A
	- $0.0.0.0/8$ až $127.0.0.0/8$
	- Úvodní čtveřice bitů: 0000
- Class B
	- $128.0.0.0/8$ až $191.0.0.0/8$
	- Úvodní čtveřice bitů: 0010
- Class C
	- $192.0.0.0/8$ až $223.0.0.0/8$ (poslední unicast adresy)
	- Úvodní čtveřice bitů: 0110
- Class D
	- $224.0.0.0/8$ až $239.0.0.0/8$ (multicast adresy)
	- Úvodní čtveřice bitů: 1110
- Class E
	- $240.0.0.0/8$ až $255.0.0.0/8$ (experimentální adresy + limited broadcast)
	- Úvodní čtveřice bitů: 1111
### Classless Rozdělení (CIDR)
- Je úspornější v čerpání IP rozsahů
- Využívá se dnes
# Subnetace, VLSM (+ FLSM)
## Subnetace
- Proces rozdělování sítě do menších částí (podsítí)
	- Všechny podsítě mají společnou část (číslo sítě)
- Samotné sítě spravuje společnost IANA následně společnosti pro jednotlivé regiony na zemi (AfriNIC, ARIN, LACNIC...)
	- Nám síť přidělí internetový operátor (ISP)
## FLSM (Fixed Length Subnet Mask)
- Síť rozdělujeme na stejně velké podsítě (všechny mají stejně dlouhou masku podsítě)
- Tento způsob může být velice neefektivní, protože se nám může stát, že pro patnáct počítačů přidělíme podsíť, která by jich mohla mít více než 200
## VLSM (Variable Length Subnet Mask)
- Síť na podsítě rozdělujeme podle toho, kolik by jednotlivé podsítě měli mít hostitelů
	- Při přiřazování čísel podsítím začínáme od největší podsítě a postupně jdeme k té nejmenší
1) Vždy se podíváme na počet hostitelů v síti a k tomuto číslu přičteme dva (kvůli tomu, že má každá síť také svou adresu sítě a broadcast adresu)
2) Následně tento počet převedeme na nejbližší **vyšší** mocninu dvojky (mocnina pak označuje délku hostitelské části)
3) Délku hostitelské části odečteme od 32 a získáme tak délku prefixu