#SW 
#maturita 
# Operační Systémy — Základní Pojmy, Funkce, Licencování
- účel operačního systému, víceuživatelský (multiuser) operační systém, multitasking, multiprocessing, multithreading,
- základní funkce operačního systému,
- charakteristika a filozofie licencování operačních systémů a softwaru obecně.
# Účel OS
- Prostředník mezi HW a uživatelem
- Umožňuje běh programů
- Účely
	- Abstrakce HW
	- Správa a přidělování prostředků a zdrojů
	- Poskytování služeb
	- Poskytnutí uživatelského rozhraní pro práci s počítačem
# Rozdělení
## Víceuživatelský (Multiuser)
- Může být více aktivních uživatelů zároveň
	- Programy mohou běžet pod identitami různých uživatelů
	- Více lidí nemusí nutně sedět u jednoho počítače
- Každý uživatel má své prostředí, soubory a nastavení
- Multiuser: Linux, Unix, Windows 10/11 (limited), macOS
- Singleuser: MS-DOS, Windows 95/98
## Multitasking
- Schopnost spustit více aplikací současně
	- Dva procesy nemusí nutně probíhat zároveň, jde o rychlé střídání procesů (concurrency X parallelism)
- Typy
	- Kooperativní
		- Procesy dobrovolně předají řízení jinému procesu
			- Starší verze Windows
		- Proces může blokovat celý systém
	- Preemptivní
		- OS násilně přepíná mezi procesy podle časových intervalů
		- Všechny moderní OS
## Multiprocessing
- Schopnost využít více procesorů/jader pro skutečné paralelní zpracování úloh
- Typy
	- *SMP — Symetrické (všechny procesory jsou si rovnocenné)*
		- *Nejrozšířenější*
		- *Sdílená paměť a možnost spouštění libovolných procesů*
	- *AMP*
		- *Jeden procesor je hlavní a řídí ostatní*
- Problémy
	- Synchronizace přístupu ke sdíleným datům
	- Cache koherence mezi procesory
	- Škálovatelnost (ne vše lze efektivně paralelizovat)
## Multithreading
- Umožňuje aby jeden proces obsahoval více vláken, která běží současně

| Proces                              | Vákno                                  |
| ----------------------------------- | -------------------------------------- |
| Vlastní paměťový prostor            | Sdílí paměť s ostatními vlákny procesu |
| Vlastní zdroje (soubory, sokety...) | Sdílí zdroje procesu                   |
| Těžší vytvoření a přepínání         | Lehčí vytvoření a přepínání            |
| Izolovaný                           | Pád vlákna může shodit celý proces     |

### *Výhody*
- *Efektivnější využití více jader v rámci jedné aplikace*
- *Rychlejší komunikace mezi vlákny*
### *Problémy*
- *Data race*
	- *Pokud dvě vlákna přistupují k datům zároveň a alespoň jedna z operací je write*
- *Race condition*
	- *Když nastane problém s časováním a řazením jednotlivých procesů mezi vlákny*
- *Deadlock*
	- *Vlákna na sebe navzájem čekají*
- *Nutná synchronizace (mutex, semafor...)*
# Základní Funkce OS
## Komunikace mezi HW a Aplikacemi
- Využívány ovladače (drivers)
- Detekce HW a instalace ovladačů
	- Dnes většinou automatická pomocí PnP (Plug-and-Play)
## Správa Adresářové Struktury a Souborů
- OS vytváří diskovou strukturu pro ukládání dat v podobě souborů
	- Stromová struktura
## Uživatelské Rozhraní
- Komunikace uživatele s OS
- Typy
	- CLI — Command Line Interface
	- GUI — Graphical User Interface
## Správa Aplikací
- Přiděluje a mapuje RAM
- Přiděluje prostředky (CPU, GPU, disku, sítě...)
	- Aplikace pro přístup používají API
- *Spojení programů a dynamických knihoven*
- Komunikace s I/O
# Licence
## Základní Pojmy
- Licence
	- Právní dokument, který definuje podmínky použití SW
	- Co uživatel smí a co nesmí s programem dělat
- Copyright
	- Právní ochrana díla
	- Autor má výhradní právo rozhodovat o jeho použití
- EULA
	- Licenční smlouva s koncovým uživatelem
## Proprietární (Uzavřený) SW
- Uzavřený kód
- Uživatel souhlasí s EULA
## Komerční
- Za peníze
## Modely
- OEM — Vázáno na konkrétní HW
- Retail — Přenositelná mezi počítači
- Volume Licensing — Hromadná licence pro organizace
- Subscription — Předplatné
## Open Source
- Zdrojový kód je veřejně dostupný, lze jej studovat, upravovat a šířit
- Není za peníze
### Nabyvatel Licence Může
- Program používat k libovolnému účelu
- Pořizovat kopie programu a šířit je
- Vytvářet odvozená díla a ty pak šířit
- Mít přístup ke zdrojovému kódu
- Kombinovat program s jinými programy
### Hlavní Open Source Licence
- GNU GPL (GNU General Public License)
	- Copyleft — Odvozená díle musí být také pod GPL
	- GNU Linux, GNU GCC, GIMP
- LGPL (Lesser GPL)
	- Nemá copyleft
	- Může být kombinováno s proprietárním SW
	- Méně restriktivní
- MIT
	- Minimum omezení
- Apache
	- Podobná MIT
	- Explicitně řeší patentová práva
## Další Typy
- Freeware — Bezplatný SW
	- Zdrojový kód není dostupný
- Shareware
	- Zkušební verze zdarma, plná verze placená
- Public Domain
	- Autor se vzdal práv
	- Lze používat bez omezení
- *Creative Commons*
	- *Volně použitelné s podmínkami*
- *Dual Licensing*
	- *Software dostupný pod více licencemi*