#maturita 
#SW 
# Služby WWW, FTP
- obecná charakteristika služeb WWW a FTP
- konfigurace a správa služby WWW v OS Windows a v UNIX-like OS
- konfigurace a správa služby FTP v OS Windows a v UNIX-like OS.
# Služba WWW
- World Wide Web
- Systém navzájem propojených hypertextových dokumentů, které lze prohlížet pomocí internetového prohlížeče
- Obsahuje
	- Text
	- Obrázky
	- Videa
	- Multimediální obsah
- Protokoly
	- HTTP
	- HTTPS
		- SSL/TLS — Zabezpečení (Secure Sockets Layer / Transport Layer Security)
- Hypertextové dokumenty
	- Webové stránky
# Služba FTP
- File Transfer Protocol
- Standardní síťový protokol pro přenos souborů mezi uzly v síti
- Port 20 pro přenos dat, 21 pro řízení
- Typy přístupu
	- Jméno a heslo
	- Anonymní (běžné pro downloads)
- Bezpečnost
	- FTP je nešifrovaný
	- FTPS (FTP over SSL)
	- SFTP (SSH FTP)
# Konfigurace a Správa WWW
## Windows
- Je třeba nainstalovat roli **Web Server (ISS)** a přidat funkci **Application Development**
- IIS — Internet Information Services
	- Podporuje HTTP(S), FTP(S), SMTP
- Více webů na jednom serveru
	- Lze pomocí individuálních IP adres
	- Pomocí různých portů
	- Pomocí jména domény
		- V requestu
- Site Binding
	- Definice vazby webu, IP adresy, portu a názvy domény
- Obor aplikací
	- Application pool
	- Root webu
		- Běží jedna nebo více aplikací
	- Izolované z důvodu bezpečnosti
	- Při pádu aplikace ostatní weby v jiných oborech aplikací dál fungují
	- Alokuje prostředky
	- Obor aplikací dovoluje více hostovaným webům se navzájem ovlivňovat
- Výchozí soubory
	- `default.htm`, `default.asp`, `default.aspx`
	- `index.htm`, `index.html`, `isstart.htm`
- Ověření v IIS
	- Ověření identity klientů
	- IIS 7.0+
		- Anonymní
		- Basic Authentication (pls don't)
		- AD Client Certificate Authentication
		- Windows Authentication
### Konfigurace
- Přidání rolí
	- Web Server (IIS)
- Funkce
	- Application Development
- Spravujeme přes `Internet Information Services (IIS) Manager`
- Správa obsahu Webů
	- Kliknout na Sites (vlevo)
	- Kliknout na stránku
	- Dole lze přepínat mezi funkcemi serveru (feature view) a prohlížením souborů (content view)
		- V content view lze nechat zobrazit Explorer s umístěním pro soubory
- Konfigurace SSL (HTTPS)
	- Třeba certifikát
		- Můžeme i self-signed
		- Server Certificates -> Create Self-Signed Certificate
			- Pojmenujeme a proklikáme
	- Vazba HTTPS ke stránce
		- Binding
			- Vybereme HTTPS
		- Dáme certifikát
		- Port 443
- Pro fungování třeba záznam DNS
## Linux
- Instalace
	- `httpd` (CentOS) nebo `apache2` (Ubuntu) nebo `apache` (Arch)
- Konfigurace
	- `/etc/httpd/conf/httpd.conf` (CentOS)
	- `/etc/apache2/apache2.conf` (Ubuntu)
- DocumentRoot
	- Místo, kde se nachází stránky
	- `/var/www/html`
- Virtuální hostitelé
	- Provoz více webů na jedné IP
	- Konfigurace pomocí bloků `<VirtualHost *:80>`
		- Definice ServerName a DocumentRoot
- U apache správu ulehčuje
	- `a2ensite` (apache 2 enable site) a `a2dissite`
### Konfigurace
```
sudo apt install apache2 libapache2-mod-php
sudo a2dissite 000-default.conf
sudo a2enmod ssl
sudo rm -R /var/www/html
nano /etc/apache2/sites-available/www.i4c.cz.conf
sudo mkdir -p /var/www/i4c.cz
sudo a2ensite www.i4c.cz.conf
sudo systemctl restart apache2
```
# Konfigurace a Správa FTP
## Windows
- Je třeba nainstalovat roli **FTP Server** a přidat **FTP Extensibility** pro podporu ASP
- IIS 7.5+
- Především pro stahování souborů
- Především anonymní ověřování
### Konfigurace
- Přidání rolí
	- Web Server (IIS)
		- Application Development
	- FTP Server 
		- FTP Extensibility
	- *IIS Management Compatibility/IIS 6 Scripting Tools*
- Lze přidat FTP stránku na již existující webovou stránku
- Lze přidat samostatně
	- Sites -> Actions -> Add FTP Site
- Actions -> Add FTP Publishing/Allows SSL
- Vybereme certifikát
- Musíme povolit uživatele
	- `Authentication-Basic/Allow access to Specified users`
	- Zadáme uživatele s permissions
- Objeví se nová sekce s FTP
	- `Authentication/Basic Authentication/Edit`
		- Přidáme doménu (adresu)
		- Zkontrolujeme, zda se nám propsal uživatel a práva
	- Sekce FTP `Firewall Support` pole `External IP Address`
		- Zadat veřejnou IP
- Možná bude třeba zkontrolovat firewall a nastavená pravidla
## Linux
- `vsftpd` (Very Secure FTP Daemon)
### Konfigurace
- `/etc/vsftpd/vsftpd.conf`
	- `anonymous_enable=YES/NO`
	- `local_enable=YES` — Povolení přihlášení místních uživatelů systému
	- `write_enable=YES/NO`
- Zabezpečení
	- Nutné povolit porty ve firewall (`iptables`)
```
sudo apt install iptables
...

sudo apt install vsftpd
sudo nano /etc/vsftpd.conf
sudo usermod -a -G www-data webAdmin
sudo chown -R webAdmin:www-data /var/www/i4c.cz
sudo chmod -R 755 /var/www/i4c.cz
sudo systemctl restart vsftpd
```