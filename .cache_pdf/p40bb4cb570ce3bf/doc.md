# Atacs Informàtics

## Resum dels Atacs Informàtics

<p class="md-kicker">CIBERSEGURETAT EN XARXES</p>

Fonaments, vectors d'atac clàssics i evolucions actuals de defensa

## Les 4 Amenaces Clàssiques sobre les Dades

<p class="md-kicker">FONAMENTS DE SEGURETAT</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Interrupció

Atac contra la disponibilitat dels recursos.

</div>

<div class="md-card" markdown="1">

### Intercepció

Vulneració de la confidencialitat i escolta.

</div>

<div class="md-card" markdown="1">

### Modificació

Alteració no autoritzada de la integritat.

</div>

<div class="md-card" markdown="1">

### Fabricació

Inserció d'objectes o missatges falsos.

</div>

</div>

## Man-in-the-Middle (MitM / AitM)

<p class="md-kicker">INTERCEPCIÓ ACTIVA</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Tècniques d'Atac

**Escolta de Tràfic:** Wi-Fi públiques o ARP Spoofing.

**Replay Attacks:** Repetició i alteració de missatges.

**Robatori de Sessió:** Captura de cookies i tokens 2FA.

</div>

<div class="md-card" markdown="1">

### Defenses Actuals

**Protocol TLS 1.3:** Xifratge robust (SSL obsolet).

**Passkeys (FIDO2):** Vinculació criptogràfica al domini.

**Alta Entropia:** Frases de pas i biometria.

</div>

</div>

## Atacs DoS i DDoS Distribuïts

<p class="md-kicker">DISPONIBILITAT I SATURACIÓ</p>

<div class="md-card" markdown="1">

### DDoS

**Saturació massiva d'ample de banda i CPU des de milers de dispositius IoT compromesos**

</div>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Xarxes Botnets

Tràfic simultani des de múltiples punts.

</div>

<div class="md-card" markdown="1">

### Extorsió Digital

Paralització d'infraestructures crítiques.

</div>

</div>

## Sniffing vs Spoofing

<p class="md-kicker">ATACS A LES CAPES DE XARXA</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Sniffing (Captura)

**Mode Promisc / Monitor:** Captura totes les trames de xarxa.

**Tràfic Xifrat:** TLS i VPN protegeixen el contingut clar.

**Anàlisi de Metadades:** Útil per detectar trànsit intern anòmal.

</div>

<div class="md-card" markdown="1">

### Spoofing (Suplantació)

**IP i ARP Spoofing:** Falsificació d'origen per amplificar DDoS.

**Email Spoofing:** Base de campanyes de suplantació de correu.

**Defenses Correu:** Implementació de SPF, DKIM i DMARC.

</div>

</div>

## Pharming i Protecció DNS

<p class="md-kicker">REDIRECCIONAMENT I ENGANY</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Desviament Automàtic

Redirigeix a webs falses sense clic de l'usuari.

</div>

<div class="md-card" markdown="1">

### DNS Cache Poisoning

Alteració de servidors DNS o fitxer hosts.

</div>

<div class="md-card" markdown="1">

### DNSSEC, DoH i DoT

Signatura i xifratge de consultes DNS.

</div>

</div>

## Amenaces Dominants i Prevenció

<p class="md-kicker">PANORAMA ACTUAL</p>

| Amenaça Actual | Descripció i Funcionament | Mesures de Prevenció |
|---|---|---|
| Phishing i Spear Phishing | Engany per correu, SMS o trucada per robar credencials | Formació, antispam i Passkeys |
| Ransomware | Xifratge de fitxers amb exigència de rescat econòmic | Backups 3-2-1, pegats i segmentació |
| Vulnerabilitats i Núvol | Explotació de Zero-Day i errors de configuració API | Pegats continus, mínim privilegi i auditories |

## Defensa en Profunditat

La combinació de protocols xifrats (TLS 1.3, DNSSEC), autenticació FIDO2 i còpies immutables neutralitza els vectors d'atac moderns.
