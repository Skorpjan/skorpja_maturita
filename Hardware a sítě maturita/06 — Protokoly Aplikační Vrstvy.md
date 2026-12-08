#maturita 
#HS 
#school 
#networks 
# Protokoly Aplikační Vrstvy
- účel, funkce a charakteristika protokolů aplikační vrstvy,
- přehled protokolů aplikační vrstvy,
- výběr transportního protokolu pro aplikace
# Účely a Funkce
- Rozhraní mezi aplikacemi
- V TCP/IP modelu zastupuje 3 vrstvy ISO OSI modelu
	- 5 — Relační
		- Udržuje spojení mezi aplikacemi
	- 6 — Prezentační
		- Definuje kompatibilní formáty dat
		- Komprese dat, šifrování
		- Standardy jako JPEG, GIF
	- 7 — Aplikační
		- Účelem může být sdílení souborů, přístup k síťovým službám...
# Charakteristika Protokolů
- Jsou nejblíž uživateli
- Pracují s celistvými daty
## Modely Sítě
### Klient-Server
- Centralizovaný model sítě
- Centralizovaný prvek představuje SPoF
- Centralizovaná správa, aktualizace...
### Peer-to-Peer (P2P)
- Zařízení může být i klientem i serverem
	- Počítače rovnocenné
	- Ztráta jednoho počítače nemusí znamenat výpadek celé služby
- Vhodné pro jednoduché úlohy nebo decentralizované aplikace
- Nižší cena pro provozovatele
- Nižší bezpečnost
- Například: bitTorrent, IPFS...
## Aplikační Vrstva a Porty
- Aplikace pro komunikaci potřebují porty
	- Některé aplikace využívají well-known porty (0 až 1023)
	- Některé aplikace mají registrované porty (1024 až 49151)
	- Jiné aplikace využívají dynamických portů (efemérních)
# Přehled Prokolů
## Webové Protokoly
### HTTP (HyperText Transfer Protocol)
- Port 80 TCP/UDP/SCTP
	- V dnešní době se využívá UDP a QUIC
- Jedná se o request-response protocol
- Hlavní protokol webových aplikací a služeb
- Pro lokaci a identifikaci zdrojů využívá URL (podtyp URI)
	- `http://www.ciscodisco.com:80/index.html?product=camera#Nadpis1`
		- Protokol/schéma — `http`
		- Doménové jméno — `www.ciscodisco.com`
		- Port — `80`
		- Jméno souboru — `index.html`
		- Query — `product=camera`
		- Anchor — `Nadpis1`
	- Query a anchor jsou součástí URL, ale nejsou součástí cesty
- HTTP metody
	- GET — Žádost o data
	- POST — Nahrávání dat
	- PUT — Náhrada dat
	- DELETE — Smazání dat
	- *PATCH, HEAD, OPTIONS...*
- HTTP má stavové kódy
	- Říkají, co se přibližně stalo
	- 1XX — Informace
		- `101` — Switching protocols
	- 2XX — Success
		- `200` — Success
	- 3XX — Redirection
	- 4XX — Chyba klienta
		- `400` — Bad request
		- `401` — Unauthorized
		- `403` — Forbidden
		- `404` — Not Found
		- `418` — Server is not a teapot
	- 5XX — Chyba serveru
		- `500` — Internal Server Error
- Má několik verzí
	- 1.0, 1.1, 2, 3
- HTTPS
	- Šifrovaná verze HTTP
		- Využívá SSL (Secure Socket Layer) nebo v dnešní době TLS (Transport Layer Security)
	- Port 443 (TCP/UDP/SCTP)
## Protokoly pro Sdílení Souborů
### FTP (File Transfer Protocol)
- Port 21 (TCP) řídí komunikaci
- Port 20 (TCP) pro přenos souborů
- Vhodný pro přenos dat mezi klientem a vzdáleným serverem
- Režimy
	- Aktivní — Klient otevírá ovládací spojení, server datové spojení
	- Pasivní — Obě spojení otevírá klient (lepší kvůli firewallu klienta)
- FTPS
	- FTP+SSL/TLS
### SMB (Server Message Block)
- Nativní pro OS Windows
- Port 139 (NetBIOS) pro kompatibilitu nebo 445 (TCP)
- Klienti navazují dlouhodobé připojení k serveru
	- Klienti mohou přistupovat k prostředkům serveru, jakoby se jednalo o prostředek místní pro hostitele klienta
### TFTP (Trivial Transfer Protocol)
- Port 69 (UDP)
- Jednodušší na implementaci než FTP
- Využit například u jednoduchých zařízení, na které by bylo FTP složité
## Protokoly Elektronické Pošty
- E-mail
	- Ukládání, předávání, odesílání a načítání elektronických zpráv
	- Zprávy ukládány do databází na poštovních serverech
	- Klienti komunikují s poštovními servery, odesílají a přijímají e-maily
- E-mailová adresa
	- `honse@uzlabina.cz`
		- Jméno mailboxu — `honse`
		- Jméno domény — `uzlabina.cz`
### SMPT (Simple Mail Transfer Protocol)
- Port 25 (TCP) (*nebo 465 pro SMTPS*)
- Doručování pošty
	- Klient odesílá poštu na server
	- Server poštu přeposílá jinému serveru, nebo ji umístí do místního účtu (pokud je příjemce místní)
### POP3 (Post Office Protocol v3)
- Port 110 (TCP) (*nebo port 995 pro šifrované*)
- Pro stažení pošty ze serveru klientem
	- Pošta ze serveru po stažení odstraněna
### IMAP (Internet Message Access Protocol)
- Port 143 (TCP) (*nebo port 993 pro šifrované*)
- Pro stažení pošty ze serveru klientem
	- Umožňuje synchronizaci mezi několika klienty
## Síťové Služby
### DHCP (Dynamic Host)
- Port 67 (UDP) — Server
- Port 68 (UDP) — Klient
- Dynamická konfigurace síťových rozhraní
	- IP adresa, maska podsítě, výchozí brána, DNS server, doména, hostname, NTP...
- Zprávy (verze 4)
	- DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK
- Existuje pro IPv4 i IPv6, ovšem DHCPv6 stále nemá moc velkou podporu
### DNS (Domain Name System)
- Port 53 (UDP i TCP)
- Překlad doménových jmen na IP adresy
- Hierarchický distribuovaný system
	- Existuje několik root serverů a spousta první, druhé a třetí úrovně
- Typy záznamů
	- A — Jméno na IPv4
	- AAAA — Jméno na IPv6
	- CNAME — Jméno na jméno
	- MX — Jméno na mail server
	- PTR — IP na jméno
	- TXT — Pro jiné aplikace
- Komponenty
	- Kořenová doména (`.`) — Vrchol DNS stromu
	- TLD (Top-Level Domains) (`.com`, `.cz`)
	- Domény druhé úrovně (autoritativní)
	- Domény třetí úrovně (subdomény)
- Proces
	1) Klient posílá dotaz na místní DNS
	2) Pokud server nezná odpověď dotazuje se postupně uzlů v DNS stromě
	3) DNS odpoví
## Pro Vzdálenou Správu
### Telnet
- Port 23 (TCP)
- Nešifrované připojení ke vzdálenému PC pomocí textového rozhraní
### SSH (Secure Shell)
- Port 22 (TCP)
- Šifrované připojení ke vzdálenému PC pomocí textového rozhraní (až na ty případy, kdy není textové)
### SNMP (Simple Network Management Protocol)
- Port 161 (agent), 162 (manager) (UDP)
- Správa síťové infrastruktury
# Výběr Transportního Protokolu
- Primárními faktory jsou spolehlivost a výkon
- TCP — Transmission Control Protocol
	- Spolehlivá spojová komunikace
	- Navazuje spojení, potvrzuje příjem dat (opakuje ztracená data), zaručuje pořadí
	- Nevýhodami jsou rychlost a odezva
	- Neumí broadcast a multicast
	- Náročnější na implementaci
	- Vhodné pro situace, kdy nesmí dojít ke ztrátě dat (vzdálená správa...)
- UDP — User Datagram Protocol
	- Nespolehlivá nespojová komunikace
	- Stateless (vhodný pro velký počet klientů)
	- Nízká režie (hry, VoIP, streaming videa)
	- Používá se u některých request-response protokolů (DHCP)
	- Nebo tak, kde si garanci doručení implementuje protokol sám (TFTP)
- *Někteří považují za transportní vrstvu TLS a SSL*
- *QUIC*