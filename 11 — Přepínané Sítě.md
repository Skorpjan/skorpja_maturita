#HS 
#school 
#maturita 
#networks 
# Přepínané Sítě
- switch – princip činnosti,
- přepínání rámců na switchi, popis, metody,
- virtuální sítě (VLAN) na switchích, - vlastnosti a realizace,
- Protokol DTP a jeho dopady na bezpečnost sítě.
# Switch
## Princip Činnosti
![[03 — Ethernet#Switch]]
# Virtuální Sítě na Switchích (VLAN)
## VLAN
- Virtual LAN (Local Area Network)
	- Virtuální linkový segment
- Dělení na vrstvě L2
	- Na logické úrovni switche
- Na switchi lze konfigurovat dva režimy pro práci s VLAN
	- Access
	- Trunk
- Účel existence VLAN
	- Zmenšení broadcast domén
	- Zvýšení bezpečnosti logickým rozdělením provozu
- VLAN identifikována pomocí ID (dává se do tagu v rámci)
- Rozsahy
	- Standard (1–1005)
		- Uloženy ve `vlan.dat`
	- Extended (1006–4094)
		- Uloženo v konfiguraci
	- Reserved 0 a 4095
## Druhy VLAN
- Rezervované
	- Default (1)
		- Nelze odstranit ani přejmenovat
	- 1002–1005
		- Rezervovány pro ostatní protokoly jako token ring
		- Platí pouze pro cisco switche
- Data
	- Data určená koncovým uzlům
- Native
	- Neotagovaný provoz přicházející na trunk
- Management
	- Určená pro administrátorské účely
- Voice
	- Pro VoIP telefony
## Realizace
- Vyžaduje prvky, které umí pracovat s VLANs
	- Možnost tagování provozu na základě rozhraní
		- Konfigurace access a přiřazení VLAN rozhraní
	- Možnost tvorby trunku
		- *Konfigurace použitého standardu pro trunk*
		- Konfigurace nativní VLAN
		- Konfigurace přenýšených VLANs
- Správu můžeme dělit podle
	- Port-based VLAN
		- Každý port na switchi je přiřazen ke specifické VLAN a podle toho jsou rámce následně tagovány
	- Protocol-based VLAN
		- Umožňuje přiřadit VLAN podle protokolu (voice, video...)
## Módy
### Access
- Rozhraní patří do specifické VLAN
	- Konfiguruje se pouze přiřazená VLAN (a také třeba voice...)
- Statické nastavení
### Trunk
- Provoz se zde taguje
	- Pokud nelze určit tag, nastaví se tag nativní VLAN
- Standardně se používá standard 802.1Q
	- *Na některých switchích se použití musí nastavit manuálně*
- Konfiguruje se
	- Povolené VLANs
	- Nativní VLAN
- Statický režim
#### Tag
- 4 bajty
- 2 bajty odpovídající políčku Ether type (hodnota `0x8100`)
- 3 bity priorita (pro QoS)
- 1 bit CFI (pro token ring — dnes 0)
- 12 bitů VID
# DTP (Dynamic Trunking Protocol)
- Proprietární Cisco Protocol
- Spolupracuje s VTP (VLAN Trunking Protocol)
	- Protokol pomáhající se synchronizací VLAN
- Protokol určený k automatické konfiguraci trunku na switchích
	- Obě strany vyjednávají, zda se nastaví trunk nebo access
	- Zasílá rámce obsahující stav portu pravidelně (výchoze každých 30 s)
## Stavy
- On
	- Trunk
- Off
	- Access
- Dynamic auto
	- Stav, ve kterém je rozhraní jedno, co bude mít za mód
	- Pokud je protějšek Dynamic auto, vznikne Access
	- Pokud je protějšek Dynamic Desirable, vznikne Trunk
- Dynamic desirable
	- Rozhraní chce nastolit trunk (pokud je to možné)
- *No-negotiate — vypnuté DTP*
	- *Moje teorie: port se nedomlouvá a místo toho chce specifickou konfiguraci*

|                       | Off                       | On                       | Dynamic Auto | Dynamic Desirable |
| --------------------- | ------------------------- | ------------------------ | ------------ | ----------------- |
| **Off**               | Access<br>(bez negociace) | X<br>(bez negociace)     | Access       | Access            |
| **On**                | X<br>(bez negociace)      | Trunk<br>(bez negociace) | Trunk        | Trunk             |
| **Dynamic Auto**      | Access                    | Trunk                    | Access       | Trunk             |
| **Dynamic Desirable** | Access                    | Trunk                    | Trunk        | Trunk             |

## Zneužití
- DTP je na mnohých switchích defaultně v režimu Dynamic auto
	- Stačí nám tedy, aby naše zařízení chtělo trunk a vyžádáme si negociaci trunku
	- **VLAN hopping** a přístup do všech VLAN
- Vypnout DTP
	- `switchport nonegotiate`