#maturita 
#SW 
# Virtualizace a Kontejnery
- virtualizace a kontejnery – definice, základní pojmy, účel,
- virtualizace v OS Windows a v UNIX-like OS,
- konfigurace a správa kontejnerů.
# Virtualizace
## Definice
- Umožňuje současný provoz několika nezávislých virtuálních počítačů na jednom fyzickém
	- Sdílejí HW prostředky hostitelského PC
		- Omezený počet VMs
- Obraz virtuálního PC může být uložen jako soubor a může být restartován
## Základní Pojmy
- Hostitelský počítač (Host computer)
	- Fyzický počítač, jehož prostředky jsou sdíleny
- Hostitelský OS (Host OS)
	- Reálný OS fyzického počítače
- Hostovaný OS (Guest OS)
	- Virtualizovaný OS
### Hypervizor
- Program pro správu výpočetních prostředků pro jednotlivé VMs
- Dva druhy
	- Type 1 (native, bare-metal)
		- Přímo na HW bez závislosti na dalším OS
		- Může prostředky přidělovat přímo bez nutnosti sdílení s konvenčním OS
		- Typicky používán při virtualizaci serveru, v datacentrech a při cloud computingu
		- VMware vSphere, Hyper-V, Proxmox VE
	- Type 2 (hosted)
		- Provozován v rámci konvenčního OS stejně jako ostatní programy
		- VirtualBox, VMware Workstation, QEMU
		- Používán při virtualizaci na straně klienta
## Účel
- Virtualizace je potřebná pro dnešní cloud computing
	- Škálování, provozování různých typů a verzí operačních systémů a prostředí...
### Konsolidace Serverů
- Bez možnosti virtualizace bychom museli používat dedikovaný server pro každý systém
	- Nadbytečné výpočetní prostředky, maření energie
	- SPoF
	- Server sprawl
		- Nedostatek fyzického prostoru
- Lze server konsolidovat
	- Virtualizují se servery a umístí se na jeden nebo několik fyzických serverů
	- Prostředky pak lze rozdělovat podle potřeby mezi jednotlivé servery
- Výhody
	- Efektivnější využití prostředků
	- Méně potřebného fyzického prostoru
	- Nižší spotřeba elektrické energie
	- Nižší náklady
	- Rychlejší nasazení (a lepší škálovatelnost)
	- Možnost redundance (migrace, distribuce, přesun VMs...)
	- Jednodušší zotavení
	- Podpora starších systémů
### Virtualizace na Straně Klienta
- Vhodná pro správce systémů, SW vývojáře a testery, ke vzdělávacím účelům...
- Lze si vyzkoušet nové OS
- Umožňuje provozovat starší SW
- Umožňuje sandboxing
	- Izolované prostředí pro testování podezřelých souborů
# Kontejnery
## Definice
- Řešení pro nasazování aplikací s odděleným prostředím tak, aby nepotřebovaly vlastní OS
- Kontejnerizovaná aplikace komunikuje přímo s hostitelským OS bez nutnosti hypervizoru a hostovaného OS
- Při sestavování aplikace do kontejneru zahrnuta aplikace a další prostředky potřebné pro běh (databáze...)
## Účel
### Výhody
- Abstrahuje problémové součásti OS pro lepší přenosnost aplikace
#### Vůči VMs
- Efektivnější využití HW prostředků
- Méně místa na disku
- Vyšší výkon a rychlejší spuštění
### Nevýhody
- Kontejnerový engine musí běžet na systému a musí ovládat systémové prostředky
- Nepřenositelné mezi OS
	- Kontejnery pro Linux vyžadují Linux nebo jeho virtualizaci (*hehe WSL*)
#### Vůči VMs
- Přímo sdílí prostředky s OS
	- Náročnější segregace a udržení bezpečnosti
# Virtualizace na Windows a Linux
## *Požadavky*
- *Hostitelský počítač potřebuje výkonnější HW*
	- *Každá instalace potřebuje své prostředky pro běžné funkce*
- *Procesor*
	- *Třeba povolit možnost virtualizace*
	- *Vhodné použít více jádrové procesory (pro přidělení jednotlivých jader k VMs)*
- *Paměť RAM*
	- *Třeba dostatek RAM pro hostitelský OS (pokud je) i pro hostované OS*
- *Úložiště*
	- *Každá VM má svůj OS*
		- *Má své soubory*
	- *Třeba dostatek rychlého úložiště pro všechny OS*
- *Síťové požadavky*
	- *Závisí na typu VM*
	- *Bridged (VM vlastní data z fyzické karty), NAT, Host-only, Virtuální síť*
## Windows — Microsoft Hyper-V
- Nativní pro Windows (poprvé ve Windows Server 2008)
- Pro počítače s arch `x64`
- Instaluje se mezi HW a OS
- Vyžaduje Windows Pro nebo Enterprise nebo Windows Server
- Nutné povolit HW asistovanou virtualizaci v BIOSu/UEFI
- Správa v konzole Hyper-V Manager (Správce technologie Hyper-V)
- Actions (pane) -> New -> Virtual Machine
	- (New Virtual Machine Wizard)
	- Next
	- Name, Location... -> Next
### Integrační Služby
- Některé z ovladačů ve Windows nefungují příliš efektivně ve virtuálním prostředí
- Integrační služby obsahují základní ovladače pro OS
- *(?) Komponenty "Akce připojení virtuálního počítače" -> Vložit instalační disk pro integrační služby*
	- Akce -> Připojit (*se k VM*) -> Vložit instalační disk integračních služeb
![[Pasted image 20260420224909.png]]
### Konsolidace
- Microsoft System Center Virtual Machine Manager (VMN) umožňuje převod fyzických PC na virtuální
	- Physical-to-virtual (P2V)
### Správa Disků
- Při vytváření je možné
	- Definovat disk o pevné velikosti (zabere plnou kapacitu i když není plný)
	- Definovat dynamicky se zvětšující disk
### Snímky
- Dokáže dělat snímky
- Dokáže obnovit změny dělající problémy
### Virtuální Sítě
- Jedna nebo více VMs přistupujících k síťovým prostředkům
- Používají síťový adaptér fyzického PC
## Linux
- *Podporu virtualizace můžeme získat pomocí `grep -E 'vmx|svm' /proc/cpuinfo`*
	- *`vmx` a `svm` jsou příznaky virtualizace Intelu a AMD*
- Instalace balíčků QEMU
- Stažení obrazu ISO (`wget ...`)
- Vytvoření VM
```bash
virt-install \
	--name=centos7vm \
	--ram=1024 \
	--vcpus=1 \
	--cdrom=/home/user/CentOS-7-x86_64-Minimal-1804.iso \
	--os-type=linux \
	--os-variant=rhel7 \
	--network type=direct,source=eth0 \
	--disk path=/var/lib/libvirt/images/centos7vm.dsk,size=8
```
### Příkazy
- `virsh --list all`
- `virsh dominfo <vm-name>` — Informace o VM
- `virsh edit <vm-name>` — Úprava nastavení
- `virsh autostart [--disable] <vm-name>`
- `virsh shutdown <vm-name>`
- `virt-clone --original <vm-name> --auto-clone --name <clone-name>`
# Konfigurace a Správa Kontejnerů
## Platformy
- Docker
	- Nejrozšířenější platforma pro správu kontejnerů
	- *Open source projekt Cloud Native Computing Foundation*
## Docker
- Instalace pomocí instalačního skriptu `curl -fsSL https://get.docker.com | sh`
	- *Nebo balíček*
- Na Windows se oficiálně používá přes Docker Destop
	- Používá WSL2
- Automatické spouštění
	-  `systemctl enable docker` a `systemctl start docker`
- Jsou k dispozici standardní kontejnery
	- Obrazy v portálu Docker Hub
- Spuštění kontejneru
	- `docker run -dit --name test-web -p 8080:80 -v /home/user/website/:/usr/local/apache2/htdocs/ httpd:2.4`
		- Přesměrování 8080 (host) na 80 (guest)
		- Obsah `/home/user/website` bude připojen do kontejneru na `/usr/local/apache2/htdocs`
		- Obraz `httpd:2.4`
- Kontrola stavu kontejneru
	- `docker ps`
- Zastavení kontejneru
	- `docker stop test-web`
- Odstranění kontejneru
	- `docker rm test-web`
- Odstranění obrazu použitého kontejneru
	- `docker image remove httpd:2.4`
## Dockerfile
```dockerfile
# syntax=docker/dockerfile:1
FROM ubuntu:22.04

# install app dependencies
# RUN a command
RUN apt-get update && apt-get install -y python3 python3-pip
RUN pip install flask==3.0.*

# install app
COPY hello.py /

# final configuration
ENV FLASK_APP=hello
EXPOSE 8000
CMD ["flask", "run", "--host", "0.0.0.0", "--port", "8000"]
```
## Docker Compose
```yaml
services:
  web:
    image: myapp:latest
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      - APP_ENV=production
      - APP_DEBUG=false
      - DATABASE_URL=postgres://admin:secret@db:5432/mydb
    networks:
      - app_network

  db:
    image: postgres:13
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - app_network
```
