# Bones Pràctiques per a la Seguretat Informàtica

## Bones Pràctiques per a la Seguretat Informàtica

<p class="md-kicker">GUIA DE CIBERSEGURETAT</p>

Els 10 pilars essencials per protegir la informació i garantir la continuïtat operativa

## Actualització de Sistemes i Programari

<p class="md-kicker">PILAR 01 · MANTENIMENT PREVENTIU</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Correcció de Fallades

Tanca vulnerabilitats descobertes recentment.

</div>

<div class="md-card" markdown="1">

### Pegats Crítics

Bloqueja l'execució remota de codi.

</div>

<div class="md-card" markdown="1">

### Reforç Intern

Millora xifratge i gestió de memòria.

</div>

<div class="md-card" markdown="1">

### Defensa Adaptativa

Prepara l'arquitectura contra nous atacs.

</div>

</div>

## Fases d'un Procés d'Actualització Segur

<p class="md-kicker">PILAR 01 · PROTOCOL OPERATIU</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### 1. Detecció

Consulta als repositoris oficials.

</div>

<div class="md-card" markdown="1">

### 2. Verificació

Comprovació de signatures digitals.

</div>

<div class="md-card" markdown="1">

### 3. Dependències

Anàlisi de llibreries i compatibilitat.

</div>

<div class="md-card" markdown="1">

### 4. Salvaguarda

Còpies prèvies i punts de restauració.

</div>

</div>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### 5. Instal·lació

Substitució dels components vulnerables.

</div>

<div class="md-card" markdown="1">

### 6. Migracions

Ajustament de configuracions i bases de dades.

</div>

<div class="md-card" markdown="1">

### 7. Reinici Controlat

Càrrega de nuclis i verificació de serveis.

</div>

</div>

## Zero Trust, SASE i Passarel·les SWG

<p class="md-kicker">PILARS 02 I 03 · SEGURETAT DE XARXA</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Zero Trust i SASE

**Confiança Zero:** Cap dispositiu fiable per defecte.

**Verificació Contínua:** Validació constant de cada petició.

**Arquitectura SASE:** Seguretat convergent al núvol.

</div>

<div class="md-card" markdown="1">

### Proxy i Passarel·les SWG

**Control de Trànsit:** Filtratge entre usuaris i internet.

**Inspecció Xifrada:** Bloqueig de descàrregues perilloses.

**Anti-exfiltració:** Protecció de dades al núvol.

</div>

</div>

## EDR / XDR i Bastiment (Hardening)

<p class="md-kicker">PILARS 04 I 05 · DEFENSA DELS SISTEMES</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Solucions EDR i XDR

**Anàlisi Conductual:** Monitoratge amb IA en temps real.

**Atacs Fileless:** Detecció d'amenaces sense fitxers.

**Aïllament Automàtic:** Contenció immediata d'equips compromesos.

</div>

<div class="md-card" markdown="1">

### Bastiment (Hardening)

**Superfície Reduïda:** Desactivació de serveis i ports innecessaris.

**Comptes Nets:** Eliminació d'usuaris predeterminats.

**Guies Segures:** Configuració endurida abans de producció.

</div>

</div>

## Control d'Accés, IAM i MFA

<p class="md-kicker">PILAR 06 · GESTIÓ D'IDENTITATS</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Autenticació MFA

Dos factors independents contra robatoris.

</div>

<div class="md-card" markdown="1">

### Mínim Privilegi

Permisos estrictament necessaris per tasca.

</div>

<div class="md-card" markdown="1">

### Accés Remot Segur

Connexions VPN o Zero Trust validades.

</div>

</div>

## Xifratge Multicapa i Regla 3-2-1

<p class="md-kicker">PILARS 07 I 08 · PROTECCIÓ I RESILIÈNCIA DE DADES</p>

<div class="md-card" markdown="1">

### 3

**2**

**1**

**Còpies totals**

**Suports diferents**

**Còpia externa immutable**

</div>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Dades en Repòs i Trànsit

Xifratge de discs i protocols TLS o VPN.

</div>

<div class="md-card" markdown="1">

### Immutabilitat Anti-Ransomware

Backups inalterables durant un període fix.

</div>

</div>

## Monitoratge SIEM i Conscienciació

<p class="md-kicker">PILARS 09 I 10 · DETECCIÓ I PREVENCIÓ HUMANA</p>

<div class="md-cards" markdown="1">

<div class="md-card" markdown="1">

### Monitoratge i Resposta

**Logs Centralitzats:** Anàlisi contínua en sistemes SIEM.

**Detecció Precoç:** Identificació ràpida d'anomalies.

**Pla d'Incidents:** Contenció i recuperació operativa àgil.

</div>

<div class="md-card" markdown="1">

### Factor Humà i IA

**Phishing Avançat:** Enganys creïbles potenciats amb IA.

**Formació Periòdica:** Simulacres per reconèixer fraus.

**Notificació Ràpida:** Alerta immediata davant sospites.

</div>

</div>

## Resum Comparatiu de l'Enfocament

<p class="md-kicker">EVOLUCIÓ TECNOLÒGICA</p>

| Àmbit | Enfocament Tradicional | Estàndard Actual Recomanat |
|---|---|---|
| Perímetre i xarxa | Firewall perimetral i proxy local | Zero Trust, SASE i passarel·les SWG |
| Protecció d'equips | Antivirus per signatures | EDR / XDR en temps real |
| Accés i identitat | Usuari i contrasenya | IAM, MFA i mínim privilegi |
| Còpies de seguretat | Duplicació externa simple | Regla 3-2-1 amb còpies immutables |
| Operació i persones | Control tècnic reactiu | SIEM continu i formació antiphishing |

## Seguretat Integral i Continuïtat

La combinació de tecnologia actualitzada, arquitectures Zero Trust, còpies immutables i formació contínua minimitza el risc davant les ciberamenaces actuals.
