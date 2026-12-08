#maturita 
#HS 
#networks 
#school 
# Služba NAT v IPv4
- význam služby NAT v IPv4
- varianty NAT v IPv4
- konfigurace služby NAT a PAT
# Význam Služby NAT v IPv4
- NAT — Network Address Translation
## Význam
- IPv4 adresa má 32 bitů, což znamená, že lze mít maximálně 2^32 unikátních adres. To je o něco více než 4 miliardy unikátních adres
	- Již v 20. století bylo jasné, že to není dost adres pro unikátní identifikaci zařízení v internetu
- "Dočasným" řešením je NAT
	- NAT využívá privátních rozsahů adres, které se překládají na adresy z veřejných rozsahů adres
		- Můžeme tím docílit toho, že se bude více zařízení s privátní adresou schovávat za menším počtem veřejných adres.
## Privátní Rozsahy
- Rozsahy adres, které nejsou globálně routovatelné v internetu
	- Nejsou unikátní — v internetu je může používat více zařízení najednou
- Rozsahy jsou
	- `10.0.0.0/8`
	- `172.16.0.0/12`
	- `192.168.0.0/16`
## Rozsahy Portů
- Well-known — `0–1023`
- Registered — `1024–49151`
- Dynamic (Ephemeral) — `49152–65535`
## Výhody
- NAT umí šetřit adresy pomocí PAT — více zařízení se schovává za jednou veřejnou adresou a několika porty
	- Port level multiplexing
- Zvyšuje flexibilitu připojení do veřejné sítě
	- Lze mít více rozsahů veřejných adres a docílit tak load balancingu
- Vnitřní a vnější adresace jsou odděleny
	- Lze zachovat vnitřní adresaci po změně vnější adresace
	- Z pohledu internetu nezáleží na vnitřní adresaci — lze změnit vnitřní adresaci aniž bychom ovlivnili vnějšek
- Diskutabilní prvek bezpečnosti
	- Skrývá vnitřní adresy v síti
	- Měla by být zajištěna jinými prvky (firewall...)
## Nevýhody
- Omezení výkonu
	- Vadí například real-time protokolům
	- Při změně paketu (nebo dokonce i segmentu/datagramu) se musí přepočítat kontrolní součet...
- Chybí end-to-end konektivita
	- Nemusí fungovat digitální podpisy
	- Některé aplikace bez ní nefungují
- Můžeme se setkat s dvojitou NAT, která ještě více omezuje výkon
	- NAT za NAT
	- Využívají někteří internetoví poskytovatelé
	- Carrier Grade NAT (CGN)
- Komplikuje využití tunelovacích protokolů jako IPsec
	- Kvůli tomu, že NAT zasahuje do hlavičky paketů
- Služby, které vyžadují počátek spojení mimo místní síť nebo bez stavové protokoly mohou být narušeny pokud není router nakonfigurován, aby je podporoval
	- Například FTP
- V některých případech může být nevýhoda skrývání skutečných adres za jednou veřejnou
	- Incidenty, které způsobí hostitel vnitřní sítě, musí řešit vlastník vnitřní sítě, místo toho aby je řešil ten, komu se něco stalo
## Způsob Fungování
### NAT Tabulka (Source PAT)
- Inside Local — Adresa reprezentující zdrojového hostitele ve vnitřní síti (většinou adresa privátní)
- Inside Global — Adresa reprezentující zdrojového hostitele ve vnější síti (většinou adresa veřejná)
- Outside Local — Adresa reprezentující cílového hostitele ve vnitřní síti (většinou stejná jako Outside Global)
- Outside Global — Adresa reprezentující cílového hostitele ve vnější síti (většinou adresa veřejná)

| Inside Local      | Inside Global       | Outside Local      | Outside Global     | Protocol |
| ----------------- | ------------------- | ------------------ | ------------------ | -------- |
| `10.0.0.10:50000` | `209.54.6.23:52000` | `209.169.67.10:80` | `209.169.67.10:80` | `TCP`    |

### Proces (Source, PAT)
- Když paket hostitele přijde na router, router se podívá na adresu hostitele a port, který používá ke komunikaci. Pokud záznam o této komunikaci ještě není v NAT tabulce, vytvoří se nový záznam.
	- Přidělí se mu port a adresa podle "first come, first served"
		- Nejdříve se přidělují porty u jedné z veřejných adres a pokud tento rozsah portů dojde, přidělí se další adresa a port z jejího rozsahu.
		- PAT se pokouší čísla portů zachovat, ovšem pokud už je daný port používán, přeloží daný port na jiný
- Při odpovědi cíle se router podívá na cílovou adresu a port a najde si jejich záznam v NAT. Následně paket modifikuje tak, aby odpovídal vnitřní adresaci a paket přepošle dotazujícímu se zařízení. 
- Záznamy mají nějakou životnost
	- Ve výchozím nastavení 24 hodin
## Vlastnosti
- Operuje na rozhraní stub sítí
	- Sítě, které mají jenom jedno propojení se zbytkem internetu
# Varianty NAT
## Source vs Destination
### Source
- Typ NAT, který se používá většinou
- Při používání se mění zdrojová adresa
	- Zdrojová adresa vnitřní sítě se překládá na adresu vnější sítě
### Destination
- Při používání se překládá cílová adresa
- Využívá se například u serverů přístupných z internetu
## Typ
### Statická NAT
- Nešetří adresy
- Překládá danou vnitřní adresu na danou vnější adresu
	- Konstantní překlad adres
- Vhodné pro servery — nechceme aby se měnily jejich adresy
- Poměr adres je 1:1
### Dynamická NAT
- Překládá N vnitřních adres na M vnějších
	- Ovšem pouze M nebo méně hostitelů může komunikovat najednou
- Adresy se přidělují dynamicky (nezůstávají stejné)
- Poměr adres je N:M
- Pro každého hostitele komunikujícího s vnější sítí je třeba mít unikátní adresu
### PAT
- Port Address Translation či NAT overload
- Překládá N vnitřních adres na M vnějších
- Skutečně šetří adresy, protože k identifikaci používá nejen adresy ale také porty
- Adresy a porty se přidělují dynamicky
- Poměr adres je N:M
- Pokud protokol přenášený pomocí PAT nevyužívá 4. vrstvy (nemá přidělený port), řeší se identifikace jinými způsoby
	- Například u ICMPv4 se využívá políčko Query ID
- Využívá se běžně u SOHO routerů
# Konfigurace
## Statická NAT
- Vytvoření mapování
	- `Router(config)# ip nat inside source static <inside_local> <inside_global>`
- Přiřazení rozhraní NAT a nastavení, zda jsou inside nebo outside
	- `Router(config-if)# ip nat outside/inside`
	- Konfiguruje se na rozhraní
## Dynamická NAT
- Vytvoření poolu adres, které se budou používat pro překlad
	- `Router(config)# ip nat pool <name> <start_ip_addres> <end_ip_address> netmask <mask>`
	- Maska — určuje, kolik bitů bude hostitelských
- Vytvoření ACL, které určuje, které adresy chceme překládat
- Vytvoření mapování ACL na pool
	- `ip nat inside source list {<acl_number> | <acl_name>} pool <pool_name>`
- Přiřazení rozhraní NAT a nastavení, zda jsou inside nebo outside
	- `Router(config-if)# ip nat outside/inside`
	- Konfiguruje se na rozhraní
## PAT
- U příkazů se na konec přidá slovíčko `overload`
	- Pro použití jedné veřejné adresy
		- `Router(config)# ip nat inside source list {<acl_number> | <acl_name>} interface <outside_interface> overload`
	- Pro použití více veřejných adres
		- `Router(config)# ip nat pool <name> <start_ip_addres> <end_ip_address> netmask <mask> overload`
		- `ip nat inside source list {<acl_number> | <acl_name>} pool <pool_name> overload`