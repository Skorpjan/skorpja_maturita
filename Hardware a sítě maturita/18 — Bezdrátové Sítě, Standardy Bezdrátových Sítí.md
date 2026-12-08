#maturita 
#HS 
#school 
#networks 
# Bezdrátové Sítě, Standardy Bezdrátových Sítí
- Charakteristika média, výhody a nevýhody, přístupové metody, dělení, aktuální technologie,
- 802.11 módy, topologie, struktura rámce, činnosti,
- 802.11 kanály, konfigurace, CAPWAP,
- útoky a zabezpečení 802.11.
# Charakteristika Bezdrátových Sítí
- Využívají jako médium vzduch
- Komunikace může využívat různých způsobů — Většinou elektromagnetické vlnění
	- Otevřené standardy využívají rádiových vln v nelicencovaných pásmech
	- Lze také využívat světla...
- U nás spravuje ČTÚ
## *Bezdrátové Síťové Prvky*
- *Bezdrátové síťové karty*
	- *Umožňují koncových uzlům se připojovat do bezdrátových sítí*
- *Bezdrátové domácí routery*
	- *Mnohoúčelové zařízení*
	- *Často AP, router, switch (modem)*
- *Access point*
	- *Umožňuje koncovým prvkům se připojit k LAN*
	- *Podobný jako switch, ale přemosťuje mezi Wi-Fi a ethernetem*
		- *Pouze pokud běží sám o sobě bez WLC (jinak převod řeší WLC)*
	- *Dva režimy*
		- *Autonomous/standalone AP*
			- *Konfigurován a spravován samostatně*
		- *Controller-based (lightweight AP)*
			- *Řízen a konfigurován pomocí WLC (Wireless LAN Controller)*
			- *Komunikuje s WLC pomocí CAPWAP*
## *Antény*
- *Směrová — Zvyšuje intenzitu signálu (větší dosah)*
- *Všesměrová*
- *SISO (Single Input Single Output)*
	- *Jedna anténa pro vysílání a příjem (v jednu chvíli max jedno zařízení)*
- *MIMO (Multiple Input Multiple Output)*
	- *Více antén pro větší propustnost (v jednu chvíli max jedno zařízení)*
- *MU-MIMO (Multi User MIMO)*
	- *Více antén (v jednu chvíli více zařízení)*
# Výhody & Nevýhody
## Výhody
- Snadné na instalaci — Stačí pořídit samotné prvky
	- Nižší náklady za nasazení
- Větší přizpůsobivost co se týče počtu zařízení
- Mobilita uživatelů (koncové uzly lze přenášet bez odpojení od internetu)
## Nevýhody
- Sdílené médium
	- Náchylné na rušení
		- EMI, RFI
	- Vyšší odezvy při komunikaci
	- Lze provádět odposlech
- Signál nelze efektivně limitovat (kam až má mít dosah)
# Přístupové Metody
- Existují metody CSMA/CA a CSMA/CD
	- CSMA/CD — Carrier Sense Multiple Access Collision Detecion
	- CSMA/CA — Carrier Sense Multiple Access Collision Avoidance
	- V 802.11 se využívá CSMA/CA
## CSMA/CA
- Koncový uzel čeká na volnost kanálu
- Koncový uzel pošle RTS (Request to Send)
- AP posílá CTS (Clear to Send)
	- Pokud AP nepošle, nebo ji neobdrží, čeká náhodnou dobu před zopakováním procesu
- Koncový uzel po přijetí začne posílat data
- AP na každou datovou zprávu posílá ACK
	- Pokud nedostane ACK, pošlou se data znovu
		- Předpokládá se, že došlo ke kolizi
# Dělení Podle Rozsahu
- WPAN
	- Bluetooh, Zigbee
- WLAN
	- Wi-Fi
- WMAN
	- Městské sítě
	- WiMAX...
- WWAN
	- Mobilní sítě
	- 4G, 5G, LTE, Satellite
# Technologie a Standardy
- Wi-Fi
	- IEEE 802.11
	- Wi-Fi alliance
	- Určeno pro středně velké sítě (WLAN)
	- Nejvýznamnější

| Standard | Generace | Frekvence (GHz) | Rychlost (Mbps) |
| -------- | -------- | --------------- | --------------- |
| 802.11   |          | 2.4             | 1–2             |
| 802.11b  |          | 2.4             | 1–11            |
| 802.11a  |          | 5               | 6–54            |
| 802.11g  |          | 2.4             | 6–54            |
| 802.11n  | Wi-Fi 4  | 2.4, 5          | 6,5–600         |
| 802.11ac | Wi-Fi 5  | 5               | 6,5–6'933       |
| 802.11ax | Wi-Fi 6  | 2.4, 5          | 0,4–9'608       |
| 802.11ax | Wi-Fi 6E | 6               | 0,4–9'608       |
| 802.11be | Wi-Fi 7  | 2.4, 5, 6       | 0,4–23'059      |
| 802.11bn | Wi-Fi 8  | 2.4, 5, 6       | 0,4–23'059      |

- Bluetooth
	- IEEE 802.15
	- Menší zařízení WPAN nebo IoT
- WiMAX
	- Určen pro WMAN/WWAN
- Cellular Broadband
	- WWAN
- Satellite Broadband
	- WWAN
# 802.11 Módy, Topologie, Struktura Rámce, Činnosti
## Módy
- Infrastructure mode
	- Klienti komunikují skrze AP
	- Může být v režimech BSS nebo ESS
- Ad-Hoc Mode
	- Přímá komunikace mezi koncovými uzly (PtP)
	- Nevyužívá AP
- Tethering
	- Hotspot
- *Mesh Mode*
	- *AP mezi sebou komunikují bezdrátově a vytvoří bezdrátovou mesh síť*
# Topologie
- BSS — Basic Service Set
	- Jedno AP s klienty
	- Jednotlivá BSS nemohou komunikovat
	- Jedno AP vysílá jedno SSID (Service Set ID)
- ESS — Extended Service Set
	- Klienti v jednotlivých BSS mohou komunikovat pomocí ESS
	- Více AP má jedno SSID
## Struktura Rámce
- *Může se lišit podle typu rámce*
	- *Management, Control, Data, Extension*
- Frame Control
	- Typ
	- Verze Protokolu
	- Typ Adres
	- Power management
	- Security
- Duration
	- Zbývající doba trvání pro příjem rámce
	- Počet bajtů
		- Udává čas v závislosti na rychlosti přenosu
- Address 1 (Receiver Address)
	- Z bezdrátového zařízení — Dest AP (MAC adresa AP)
	- Z AP — SRC (MAC odesílatele)
- Address 2 (Transmitter Address)
	- Z bezdrátového zařízení — SRC (MAC odesílatele)
	- Z AP — Dest AP (MAC adresa AP)
- Address 3 (SA/DA/BSSID)
	- Z bezdrátového zařízení — DEST (MAC adresa destinace (*bezdrátové/drátové zařízení*))
	- Z AP — DEST (MAC adresa destinace (*bezdrátové zařízení*))
- Sequence Control
- Address 4 — Pouze v režimu Ad Hoc
- Payload
- FCS
## Činnosti
- Autentizace — Ověření identity
	- SSID
	- Password
	- Network Mode (Standard...)
	- Security Mode (WEP, WPA, WPA 2, WPA 3)
	- Channel Settings
- Asociace — Připojení stanice k AP
- Roaming — Přechod mezi AP
- Deasociace — Odpojení klienta
# 802.11 Kanály, Konfigurace, CAPWAP
## Frekvence a Kanály
- 2,4 GHz
	- Celkem 14 kanálů
		- 13 v EU
		- 11 v USA
	- Ideálně používat 1, 6, 11 — nepřekrývají se
	- Šířka 20 MHz
- 5 GHz
	- Počet kanálů záleží na nastavení šířky kanálů
		- Šířka 20, 40, 80 nebo 160 MHz
	- Maximálně 20 kanálů v EU
- 6 GHz
- 50 a 60 GHz — WWAN
## CAPWAP (Control And Provisioning of Wireless Access Points)
- Používán mezi WLC a lightweight AP
- Enkapsulace dat
- Pro šifrování používá tunelu DTLS
	- Šifruje se pouze CAPWAP Control a ne Data
- Dojde k přesunu některých funkcí z AP na WLC

| Funkce AP                             | Funkce WLC                                     |
| ------------------------------------- | ---------------------------------------------- |
| Beacon a probe odpovědi               | Ověřování                                      |
| Přenášení paketů                      | Asociace a obnovení asociace u roaming klientů |
| QoS a řazení rámců                    | Překlad (Wi-Fi na ethernet...)                 |
| Šifrování a dešifrování na MAC vrstvě | Ukončení 802.11 provozu na drátovém rozhraní   |

- Účelem je
	- Centrální konfigurace AP
	- Distribuce firmware
	- Monitoring klientů
	- Bezpečnost
	- Řízení kanálů a výkon
- Proces komunikace AP a WLC
	1) AP získá IP
	2) Najde WLC
	3) Vytvoří CAPWAP tunel
	4) Dojde k převedení konfigurace z WLC na AP
- Konfigurace ve webovém rozhraní
	- AP jsou nalezeny automaticky, pokud je funkční síťová konektivita
	- *Vytvoření WLAN*
		- *WLAN na záložce WLANs*
		- *Povolit WLAN, napsat SSID a vybrat rozhraní nebo skupinu rozhraní*
		- *Nakonfigurovat zabezpečení*
# Útoky a Zabezpečení 802.11
## Útoky
- Odposlech provozu
	- Používat šifrované protokoly jako HTTPS
- DoS
	- Deauthentication attack
- Bruteforce útok na zabezpečení využívající PSK nebo crackování hesla
- MitM
	- Evil Twin
		- Rogue AP sdílí SSID s jiným AP
	- Rogue AP
		- AP připojené k sítí bez vědomí správce
## Zabezpečení
- Cloaking — Skrývá SSID
- Autentizace
	- WEP — Obsolete
	- Wi-Fi Protected Access (WPA, WPA 2, WPA 3)
		- Dva režimy (PSK — Pre-Shared Key, Enterprise — Oveření pomocí RADIUS)
	- *WPS*
		- *PIN režim je zranitelný*
		- *Autokonfigurace pro snazší přípojení pro některá zařízení*