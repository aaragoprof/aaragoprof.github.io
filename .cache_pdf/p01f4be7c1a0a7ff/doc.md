# Vulnerabilitats en Xarxes

## Vulnerabilitats en Xarxes

<p class="md-kicker">ASIX · SEGURETAT I ALTA DISPONIBILITAT</p>

Anàlisi d'atacs per capes TCP/IP, comandes modernes i mecanismes de mitigació

## Arquitectura en 4 Capes TCP/IP

<p class="md-kicker">FONAMENTS D'ENCAMINAMENT</p>

| Capa TCP/IP | Funció Principal | Protocols i Elements Clau |
|---|---|---|
| 4. Aplicació | Interfície amb programes i serveis | HTTPS, DNS, SMTP, SSH |
| 3. Transport | Comunicació extrem a extrem i ports | TCP (connexió) i UDP |
| 2. Internet | Adreçament lògic i encaminament (routers) | IPv4/IPv6, ICMP, IPSec |
| 1. Accés a xarxa | Transmissió física de trames (switches) | Ethernet (MAC), Wi-Fi, ARP |

## Atacs a la Capa d'Accés a Xarxa

<p class="md-kicker">CAPA 1 · COMMUTACIÓ I MAC</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Sniffing Promiscu

Captura de trames amb Wireshark o tcpdump.

</div>

<div class="md-card" markdown="1">

### MAC Flooding

Satura la taula CAM i força mode hub.

</div>

<div class="md-card" markdown="1">

### MAC Spoofing

Canvi d'adreça física per evadir filtres.

</div>

<div class="md-card" markdown="1">

### ARP Poisoning

Enverinament de cau ARP per MitM o DoS.

</div>

</div>

## MAC Spoofing i Contramesures de Capa 2

<p class="md-kicker">CAPA 1 · EINES I PROTECCIÓ DE SWITCHES</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Suite iproute2 (Linux Modern)

`ip link set dev eth0 down`   
 `ip link set dev eth0 address 00:11:22:33:44:55`   
 `ip link set dev eth0 up`

</div>

<div class="md-card" markdown="1">

### Protecció en Switches

**Port Security:** Limita les MAC apreses per port.

**DHCP Snooping + DAI:** Descarta paquets ARP falsificats.

**Autenticació 802.1X:** Validació amb certificats RADIUS.

</div>

</div>

## Atacs Vigents vs Històrics (IP i ICMP)

<p class="md-kicker">CAPA 2 · PROTOCOLS IP I ICMP</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Plenament Vigents

**IP Spoofing:** Falsificació d'origen per reflexió DDoS.

**Ping Flooding:** Saturació d'enllaç amb Echo-Request.

**Defensa BCP 38:** Filtratge uRPF i inspecció d'estat.

</div>

<div class="md-card" markdown="1">

### Històrics (Ja Corregits)

**Land Attack i Teardrop:** Fragments solapats o mateixa IP.

**Smurf Attack:** Broadcast bloquejat als routers actuals.

**Ping of Death:** Paquets &gt; 65.535 bytes dels anys 90.

</div>

</div>

## Vulnerabilitats del Protocol TCP

<p class="md-kicker">CAPA 3 · SESSIONS I 3-WAY HANDSHAKE</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### SYN Flooding

Esgota la cua backlog sense enviar l'ACK final.

</div>

<div class="md-card" markdown="1">

### Session Hijacking

Injecció de paquets en trànsit MitM no xifrat.

</div>

<div class="md-card" markdown="1">

### SYN Cookies i TLS

Evita reservar memòria i xifra la sessió.

</div>

</div>

## DNS Amplification i Botnets IoT

<p class="md-kicker">CAPA 4 · RESOLUCIÓ DE NOMS I BOTNETS</p>

<div class="md-card" markdown="1">

### 50×

**DNS Amplification Attack (EDNS0 / ANY)**

Consultes petites amb IP falsificada generen respostes massives contra la víctima.

**Factor d'amplificació**

</div>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Botnets IoT (Mirai)

Xarxes d'equips compromesos per DDoS multicapa.

</div>

<div class="md-card" markdown="1">

### DNSSEC, DoH i DoT

Signatura de zones i consultes DNS xifrades.

</div>

</div>

## Seguretat Perimetral i Xarxes Sense Fil

<p class="md-kicker">COMPLEMENT ASIX · DEFENSA EN PROFUNDITAT</p>

| Àmbit de Seguretat | Amenaces Habituals | Tecnologies de Defensa |
|---|---|---|
| Xarxes Wi-Fi | Evil Twin i captura de handshakes | WPA3 (802.11w) i 802.1X |
| Tallafocs (Firewalls) | Accessos interns i moviment lateral | nftables, pfSense o OPNsense |
| Segmentació i DMZ | Salt a la LAN des de servidors exposats | DMZ aïllada amb VLAN i doble firewall |
| Detecció (IDS/IPS) | Escanejos i trànsit aparentment legítim | Inspecció profunda amb Snort o Suricata |

## Arquitectura Segura per Capes

La protecció efectiva de la xarxa exigeix assegurar cada nivell TCP/IP: des de Port Security i DAI a Capa 2 fins a SYN Cookies, DNSSEC, segmentació DMZ i sensors IDS/IPS.
