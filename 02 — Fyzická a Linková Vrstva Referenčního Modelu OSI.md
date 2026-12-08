#maturita
#HS 
#school 
#networks 
# Fyzická a Linková Vrstva Referenčního Modelu OSI
- účel, funkce, standardy
- přenosové cesty, druhy spojů (linky)
- fyzická a logická topologie sítě LAN a WAN
- přístupové metody v LAN a WLAN.
# Fyzická Vrstva Základ
## Účel
- Přístup k fyzickému médiu
	- Řeší příjem a odesílání signálů
## Funkce
### Kódování a Dekódování
- Kódování zajišťuje úpravu signálu tak, aby jej druhá strana dokázala přijmout bez ztráty data z důvodů nepřesnosti elektroniky
	- Bit slippery
	- Zařízení nemusí mít správně synchronizované hodiny, které určují, kdy má dané zařízení vysílat nebo číst data ze signálu
		- Zařízení tedy může přečíst o pár bitů více nebo méně (například přečíst jeden bit jako dva nebo dva bity jako jeden)
- Kódování také zajišťuje vhodnou podobu signálu pro dané médium
### Příklady
- Manchaster (spojuje hodiny a data do jednoho — 10Mb ethernet)
- 4B5B (ze čtyř bitů udělá 5 — fastethernet)
- 8B10B (z osmi bitů udělá deset)
- NRZ-L (u jedničky jde HIGH a u nuly LOW)
- NRZ-M (u jedničky mění stav a u nuly jej ponechává)
- NRZ-S (u jedničky ponechává stav a u nuly jej mění)
- RZ (u jedničky jde na HIGH po polovinu periody a u nuly zůstává na LOW)
- AMI
- CMI
#### Manchaster
- Verze původní a verze IEEE 802.3
- Do poloviny intervalu se vloží hrana
	- Pokud jde hrana z LOW na HIGH, značí to $0$
	- Pokud jde hrana z HIGH na LOW, značí to $1$
- Hrana slouží pro synchronizaci zařízení
```tikz
\begin{document}
\begin{tikzpicture}

	\draw[very thin,color=gray] (0,-12) grid (16,4);
	
    \draw[->] (-0.2,0) -- (16.2,0) node[below] {t};
    \draw[->] (0,-0.2) -- (0,3.2) node[above] {U};
    \node at (0, 1) (a) {+};
    \node at (a) [left] {Clock 1};
    \node at (0, 0) [anchor=north east] {0};
	
	\draw[->] (-0.2,-4) -- (16.2,-4) node[below] {t};
    \draw[->] (0,-4.2) -- (0,-1.2) node[above] {U};
    \node at (0, -3) (b) {+};
    \node at (b) [left] {Data 1};
    \node at (0, -4) [anchor=north east] {0};
	
	\draw[->] (-0.2,-8) -- (16.2,-8) node[below] {t};
    \draw[->] (0,-8.2) -- (0,-5.2) node[above] {U};
    \node at (0, -7) (c) {+};
    \node at (c) [left] {1};
    \node at (0, -8) [anchor=north east] {0};
	
	\draw[->] (-0.2,-12) -- (16.2,-12) node[below] {t};
    \draw[->] (0,-12.2) -- (0,-9.2) node[above] {U};
    \node at (0, -11) (d) {+};
    \node at (d) [left] {802.3 1};
    \node at (0, -12) [anchor=north east] {0};
	
	
	\foreach \x in {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15} {
		\draw[color=orange]
		(\x,0) -- (\x,1) -- ({\x + 0.5},1) -- (\x + 0.5, 0) -- (\x + 1, 0);
	};
	
	\draw[color=orange]
	(0, -4) -- (2, -4) -- (2, -3) -- (5, -3) -- (5, -4) -- (6, -4) -- (6, -3) --
	(7, -3) -- (7, -4) -- (9, -4) -- (9, -3) -- (13, -3) -- (13, -4) -- (15, -4) -- (16, -4);
	
	
	
	\foreach \x in {0, 7, 13, 14, 15} {
		\draw[color=orange]
		(\x, -8) -- ({\x + 0.5}, -8) -- ({\x + 0.5}, -7) -- ({\x + 1}, -7) -- ({\x + 1}, -8);
	};
	\foreach \x in {3, 4, 10, 11, 12} {
		\draw[color=orange]
		(\x, -8) -- (\x, -7) -- ({\x + 0.5}, -7) -- ({\x + 0.5}, -8) -- ({\x + 1}, -8);
	};
	\foreach \x in {1, 5, 8} {
		\draw[color=orange]
		(\x, -8) -- ({\x + 0.5}, -8) -- ({\x + 0.5}, -7) -- ({\x + 1}, -7);
	};
	\foreach \x in {2, 6, 9} {
		\draw[color=orange]
		(\x, -7) -- ({\x + 0.5}, -7) -- ({\x + 0.5}, -8) -- ({\x + 1}, -8);
	};
	
	
	
	\foreach \x in {2, 3, 9, 10, 11} {
		\draw[color=orange]
		(\x, -12) -- ({\x + 0.5}, -12) -- ({\x + 0.5}, -11) -- ({\x + 1}, -11) -- ({\x + 1}, -12);
	};
	\foreach \x in {0, 1, 8, 14, 15} {
		\draw[color=orange]
		(\x, -12) -- (\x, -11) -- ({\x + 0.5}, -11) -- ({\x + 0.5}, -12) -- ({\x + 1}, -12);
	};
	\foreach \x in {4, 6, 12} {
		\draw[color=orange]
		(\x, -12) -- ({\x + 0.5}, -12) -- ({\x + 0.5}, -11) -- ({\x + 1}, -11);
	};
	\foreach \x in {5, 7, 13} {
		\draw[color=orange]
		(\x, -11) -- ({\x + 0.5}, -11) -- ({\x + 0.5}, -12) -- ({\x + 1}, -12);
	};
	
\end{tikzpicture}
\end{document}
```
### Modulace a Demodulace
- Převádí signály do jiné podoby
- Překonává fyzické překážky
	- Interference, útlum, velikost antény...
#### Výhody
- Větší dosah
- Multiplexace signálů
- Změny ve specifikacích antény (velikost...)
- Menší náchylnost proti rušení
##### Multiplexace
- Lze vysílat několik různých signálů po jednom společném médiu
	- Například u bezdrátu, koaxiálu ==?== nebo mnohovidového optického vlákna
#### Typy
##### Analogová Modulace
###### AM Modulace
- Modulace podle amplitudy
- Kódování signálu do amplitudy
```tikz
\begin{document}
\begin{tikzpicture}
	
	\draw[very thin,color=gray] (0,-10) grid (16,4);
	
	\draw[->] (-0.2,0) -- (16.2,0) node[below] {t};
    \draw[->] (0,-0.2) -- (0,3.2) node[above] {A};
    
	\draw[->] (-0.2,-4) -- (16.2,-4) node[below] {t};
    \draw[->] (0,-4.2) -- (0,-1.2) node[above] {A};
	
	\draw[->] (-0.2,-8) -- (16.2,-8) node[below] {t};
    \draw[->] (0,-8.2) -- (0,-5.2) node[above] {A};
	
	\draw[color=blue] plot[domain=0:16] (\x, {sin(\x r)});
	
	\foreach \i in {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15} {
		\draw[color=green] plot[domain={{\i}:{\i+1}}] (\x, {sin(16 * \x r) - 4});
	};
	
	\foreach \i in {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15} {
		\draw[color=green] plot[domain={{\i}:{\i+1}}] (\x, {sin(16 * \x r) * (sin(\x r) + 1) - 8});
	};
	
\end{tikzpicture}
\end{document}
```
###### FM Modulace
- Modulace podle frekvence
###### PM Modulace
- Modulace podle fáze
##### Digitální Modulace
###### PAM
- Pulse Amplitude Modulation
- PAM-3 (grafické karty), PAM-5 (ethernet)
- Využívá amplitud v několika úrovních (číslo udává počet amplitud)
- Pro převod se používá tabulky — například:

| Bity   | Amplituda 1 | Amplituda 2 |
| ------ | ----------- | ----------- |
| 000    | -1          | -1          |
| 001    | -1          | 0           |
| 010    | -1          | 1           |
| 011    | 0           | -1          |
| 100    | 0           | 1           |
| 101    | 1           | -1          |
| 110    | 1           | 0           |
| 111    | 1           | 1           |
| Unused | 0           | 0           |


![[Pasted image 20240922193413.png]]
## Standardy a Protokoly
- Například 100 BASE-TX 
	- 100 = fastethernet
	- BASE = druh média ==?==
	- T = kroucená dvojlinka (twisted pair)
	- X = počet párů nebo kódování
- fastethernet, gigabit, 10 gigabit...
### Standardizační Organizace
Na fyzické vrstvě hlavně
- IEEE
- OSI
- FCC
### Technologie
- Máme Ethernet, který funguje nezávisle na fyzickém médiu — metalika, optika, wireless
# Linková Vrstva Základ
## Účel
- Zajištění komunikace mezi dvěma uzly
## Funkce
### Adresace
- Využívá se adres MAC (fyzické adresace)
	- Slouží k definování cíle v jednom linkovém segmentu
	- Mají 48 bitů (6 bajtů)
	- Zapisují se v šestnáctkové soustavě
	- Dělí se na dvě části
		- OUI — Organizational Unique Identifier
			- Různé pro jednotlivé výrobce
			- Určuje zda se jedná o multicast, broadcast nebo unicast
				- Broadcast je `FF:FF:FF:FF:FF:FF`
				- Multicast je `01:00:5E:xx:xx:xx`
			- Určuje, zda se jedná o virtuální adresy
				- `x2:xx:xx:xx:xx:xx`
				- `x6:xx:xx:xx:xx:xx`
				- `xA:xx:xx:xx:xx:xx`
				- `xE:xx:xx:xx:xx:xx`
		- EUI — Extended Unique Identifier
			- Různý pro jednotlivé síťové karty
### Integrita
- Na konci rámců se nachází kontrolní součet
	- Většinou CRC32
		- Cyclic Redundancy Check 32
	- Musí se měnit pokaždé, když se v rámci něco změní (destination nebo source mac adress...)
### Řízení Přístupu k Médiu
- Řídí, kdy bude prvek vysílat a kdy naslouchat
- Obousměrnost spoje (simplex, half duplex, full duplex)
- Přístupové metody
#### Kolize
- Nastává tehdy, když dva prvky vysílají na sdíleném médiu najednou
- Existuje pouze u half-duplex, protože z full duplex má každý prvek vlastní médium a u simplex může povídat jen jeden prvek
#### Přístupové Metody
Příklady
 - CSMA (Carrier Sense Multiple Access)
	 - Práce se samotným vysíláním a nasloucháním
		 - /CD — Collision Detection (zjišťuje, zda nastala kolize)
		 - /CA — Collision Avoidance (zabraňuje vzniku kolizí)
- CDMA (Code-Division Multiple Access)
- FDMA (Frequency-Division Multiple Access)
##### CSMA/CD
1) Naslouchá, zda je médium volné (čeká na uvolnění)
2) Zahájí vysílání a současně s odesíláním zároveň naslouchá, zda přichází signál z jiného místa (detekuje kolize)
	1) Při kolizi ukončí vysílání a odešle jam, který umožní i ostatním stanicím rozpoznat kolizi
	2) Přejde k bodu 3
3) Stanice vybere náhodné číslo
	- Určuje délku čekající doby, po které stanice opakuje pokus o odesílání od bodu 1
### Řízení Toku (Flow Control)
- Snaha nezahltit kamaráda
- Proti congestion
#### Metody
##### Stop & Wait
- Prvek pošle rámec a čeká na ACK rámec, aby mohl poslat další
##### Sliding Window (Klouzavé Okénko)
- Prvek má vyhrazený počet rámců, které může poslat
- Pokud dostane ACK, sliding window se zvětší
##### Buffer
- Cílový prvek má buffer, kam dočasně ukládá rámce, které ještě nestihl zpracovat
##### Signalizace
- Exsitují například PAUSE rámce
	- Pozastaví na několik milisekund práci jiného prvku
## Standardy a Protokoly
- Protokoly jsou bezestavové (stateless), bez garance doručení a nespojové (connectionless)
- Ethernet — IEEE 802.3
- Ethernet II — IEEE 802.2
- Novell raw IEEE 802.3
- IEEE 802.2 Subnetwork Access Protocol (SNAP)
- Wi-Fi — IEEE 802.11
- Bluetooth — IEEE 802.15.4
- PPP — Point-to-Point Protocol
## Podvrstvy
- LLC — Link Logical Control
- MAC — Media Access Control
## PDU
- Rámec (frame)
## Prvky
- Switch
	- Plní si CAM (MAC) tabulku
# Spoje
- Spoje mohou být simplex, half-duplex nebo duplex
- Spoje mohou být point-to-point nebo multiaccess
### Fyzická Média
- Metalika
- Optika
- Bezdrát
# Topologie
## Druhy
- Bus (Sběrnice)
- Star (Hvězda)
- Ring (Kruh)
- Line (Linie) — point-to-point
- Tree (Strom)
- Mesh
	- Částečná
	- Plná (Full Mesh)
## Fyzická
- Skutečné zapojení uzlů, jejich umístění a typy médií...
## Logická
 - Způsob přenosu dat mezi uzly
 - V ethernetových sítích se většinou využívá topologií star nebo extended star
 - Ve WAN sítích se využívá topologií point-to-point, hub and spoke (centrální prvek), nebo mesh