---
date: 2026-09-15
#exports:
#  - format: pdf
#    template: arxiv_nips
#    logo: false
#    link: https://raphael.doursenaud.fr/pages/cv/
short_title: CV
site:
    hide_authors: true
subtitle: Touche à tout
keywords:
    - Raphaël Doursenaud
    - raphael
    - doursenaud
    - rdoursenaud
    - curriculum vitæ
    - cv
    - resume
tags:
    - curriculum vitæ
    - cv
    - resume
---

# Curriculum Vitæ

:::{card} Touche-à-tout !
:header: Raphaël Doursenaud
:footer: _Mis à jour le 15/09/2026_

```{image} /images/avatar.webp
:alt: Portrait de Raphaël Doursenaud
:align: center
```

16 avenue Léon Blum  
64000 PAU  
FRANCE

{button}`raphael+cv@doursenaud.fr <mailto:raphael+cv@doursenaud.fr>`
{button}`+33 (0)6 68 48 20 10 <tel:+33668482010>`
:::

+++

## Spectre de Compétences

_Une construction progressive et sinueuse, de la matière au code, guidée par ma passion pour la musique et le son, ancrée dans une exigence de compréhension totale des systèmes, aussi complexes soient-ils._

### 1. Le Physique Tangible : Mécanique & Conception

_Fondations acquises en Seconde TSA renforcées par la responsabilité d’une tôlerie._

Conception, études et FAO en tôlerie fine. Intégration physique des systèmes électroniques et audiovisuels.

- **Conception & FAO** : Solidworks, Sheetworks, Punch5, BendCAM.
- **Exploitation** : Poinçonneuse Amada Europe 255, Plieuse Amada HFP 100-3.
    ```{figure} /images/amada.webp
    :label: fig-atelier-asg
    :alt: Poinçonneuse CNC Amada Europe 255 en production
    :align: center
    :width: 80%

    *Environnement de production : tôlerie fine, FAO et intégration de systèmes.*
    ```
- **Application** : Châssis pour machines dédiées (STAN, LEA), intégration de baies et pupitres.

### 2. Le Signal Intangible : Électronique & Systèmes Embarqués

_Spécialisation STI Génie Électronique et pratique autonome._
Conception hardware, logique numérique, débogage bas niveau et maîtrise des {term}`protocoles <Protocole>` de communication.

- **Conception** : Schémas et PCB (KiCad, Eagle).
- **Embarqué** : Microcontrôleurs (ARM, PIC, AVR), MicroPython, CircuitPython, Arduino.
- **Instrumentation** : Oscilloscopes, analyseurs logiques, sondes JTAG (Segger, ST-Link).
- **Protocoles Bas Niveau** : UART, I2C, SPI, {term}`1-Wire`.

```{figure} /images/lab.webp
:label: fig-labo-electronique
:alt: Banc de test électronique avec oscilloscope et ampli à lampes ouvert
:align: center
:width: 80%

Banc de test et débogage hardware : analyse de signaux sur équipements audio professionnels.
```

- **Audio Numérique** : I2S, S/PDIF, AES/EBU.
- **Réseaux Embarqués** : {term}`Ethernet`, {term}`Wi-Fi`, {term}`Bluetooth`, **MIDI** (Maîtrise complète v1.0, MTC, MMC, SysEx, transports USB/{term}`Bluetooth`/RTP).
- **FPGA** : Notions de développement VHDL sur Intel/Altera Cyclone V (Quartus Prime) et sur Xilinx/AMD Zynq (Vivado).

### 3. L’Intuition : Sécurité & Systèmes

_Exploration autonome adolescente convertie en approche « {term}`Security by Design` »._
Analyse de vulnérabilités, durcissement de systèmes et administration d’infrastructures critiques.

- **Systèmes** : GNU/{term}`Linux` ({term}`Debian`, {term}`Arch Linux`, expert), *BSD, {term}`Microsoft Windows`, {term}`Apple macOS`.
- **Réseaux** : IPv6 (Certified Sage HE.net), IPv4, DNS (BIND), DHCP, NTP, Routage ({term}`iptables`, {term}`Vyatta`).
- **Sécurité** : TLS/SSL, SSH, Firewalls, IOMMU, DMA, Analyse de paquets ({term}`Wireshark`).

```{figure} /images/hiqnet.png
:label: fig-wireshark-hiqnet
:alt: Capture d’écran Wireshark montrant le protocole HiQnet disséqué
:align: center
:width: 100%

Analyse protocolaire HiQnet avec le dissecteur personnalisé. Visualisation des messages DiscoInfo, Hello et GetAttributes.
```

- **Virtualisation** : KVM, {term}`QEMU`, {term}`Proxmox`, {term}`Oracle VirtualBox`, {term}`Docker`.
- **Supervision** : Shinken, Google Cloud Monitoring, Fusion-inventory, GLPI.

### 4. La Logique : Développement Logiciel

_R&D Indépendante, Logiciel Libre & Rétro-ingénierie._
Création d’outils sur-mesure, pilotes systèmes, interopérabilité et interfaces homme-machine.

- **Langages** : **{term}`Python`** (Expert, écosystème audio), **{term}`Rust`** (En cours, {term}`COSMIC`/{term}`Iced`), **{term}`C`** ({term}`Kernel`, {term}`Embarqué`), {term}`Assembleur`, BASH, {term}`PowerShell`, PHP, {term}`JavaScript`…

```{figure} /images/midiexplorer.png
:label: fig-midiexplorer
:alt: Interface graphique de midiexplorer montrant le routage MIDI et l’analyse de messages SysEx
:align: center
:width: 100%

midiexplorer : outil d’analyse et de routage MIDI. Visualisation en temps réel des flux, décodage de messages System Exclusive et génération de signaux.
```

- **Écosystèmes Mobiles** : Développement natif et débogage {term}`Android` (Android Studio, ADB) et {term}`iOS` ({term}`Xcode`).
- **Rétro-ingénierie** : Analyse de {term}`protocoles <Protocole>` fermés (Soundcraft, Harman {term}`HiQnet`, Denon, PreSonus Quantum…), développement de pilotes libres (Linux {term}`Kernel`, ALSA, HID).
- **Développement Web** : HTML5, CSS, JS, {term}`Python` ({term}`Django`, {term}`Flask`), REST, SOAP, {term}`WebSocket`.
- **IHM** : {term}`Web`, {term}`Qt`/{term}`PySide`, {term}`Kivy`, {term}`GTK+`, {term}`Dear ImGui` ({term}`Dear PyGui`), {term}`COSMIC` ({term}`iced`).
- **Frameworks & Outils** : {term}`Mido` (Mainteneur), {term}`PyInstaller`, {term}`Nuitka`, {term}`Sphinx`, {term}`Doxygen`, {term}`Markdown`, reST.
- **Bases de Données** : {term}`PostgreSQL`, {term}`MariaDB`/{term}`MySQL`, {term}`SQLite`, {term}`Google Cloud Datastore`.
- **Tests** : Unitaires, fonctionnels, d’intégration, de bout-en-bout.

### 5. L’Industrialisation : Infrastructure & Cloud

_Architecte Google Cloud Certified & Expert Déploiement Workspace._
Architecture distribuée, déploiement à grande échelle et gestion de services critiques.

- **Google Cloud Platform** : {term}`Google App Engine` ({term}`Python`/PHP), GKE, {term}`Google Compute Engine`, {term}`Google Cloud SQL`, {term}`Google Cloud Datastore`, APIs Google.
    - _Innovation & Anticipation_ : Adoption précoce (dès 2008) de technologies alors émergentes (**{term}`Google Gmail Gadgets`**, **{term}`InboxSDK`**, **{term}`webapp2`**, **OAuth2**).
- **Google Workspace** : Déploiement, migration ({term}`Microsoft Exchange`/IMAP), intégration (AD/LDAP), Administration avancée.
- **DevOps** : Intégration Continue ({term}`GitHub`/{term}`GitLab` CI/CD), {term}`Git`, {term}`Mercurial`, SVN, CVS.
- **Orientation Actuelle** : Expertise réorientée vers des architectures **souveraines, locales, autonomes et à taille humaine**.

### 6. La Passion : Musique & Audiovisuel

_BTS Audiovisuel & Pratique scénique continue (TTS, Error 64, etc.)._
Production sonore, instrumentation, écriture musicale et maîtrise de la chaîne de production artistique.

- **Musique** : Guitare (Électrique, Acoustique, Classique), Batterie. Lecture/Écriture musicale (**{term}`LilyPond`**, {term}`Frescobaldi`).
- **Prise de Son** : Musique live, studio, ambiances. Microphonie et implantation.
- **Sonorisation** : Événementielle, musicale, intégration technique de systèmes.

```{figure} /images/festival.webp
:label: fig-festival-scene
:alt: Grande scène de festival avec structure treillis et système de sonorisation complet
:align: center
:width: 80%

Sonorisation de spectacles vivants en extérieur. Intégration technique et gestion des flux audio sur des configurations de type festival.
```

- **Protocoles Spectacle** : MIDI, OSC, DMX, {term}`Art-Net`.
- **Post-Production** : Montage, mixage, P.A.D. ({term}`Ardour`, PreSonus {term}`Studio One`, Steinberg {term}`Nuendo`, {term}`Cubase`…).
- **Authoring & Mastering** : Création CD & DVD (menus, sous-titrage, génériques), SDRM, ISRC.
- **Conception Graphique & Édition** : Maîtrise de la chaîne de production visuelle (Vectoriel, 3D, PAO CMJN).
    - **Outils** : {term}`Scribus`, {term}`Inkscape`, {term}`Blender`, GIMP, {term}`Krita`.
    - **Réalisations** : Supports {term}`print`, {term}`assets <Asset>` pour interfaces, {term}`motion design` (générique de fin pour DVD) et {term}`compositing` vidéo.

### 7. La Synthèse : La Coopérative

Ce parcours diversifié converge aujourd’hui vers la création de [refuge.coop](https://refuge.coop), une coopérative visant à fusionner R&D, technique et création artistique dans un lieu autonome et collaboratif.

+++

## R&D indépendante

### Libération matérielle et {term}`Logiciel Libre`

_({term}`Rétro-ingénierie` / Électronique / Programmation)_

Contributeur, traducteur, auteur et mainteneur de Logiciels Libres:

- Co-mainteneur de [mido](https://mido.readthedocs.org), la bibliothèque de référence pour le MIDI en {term}`Python`
- Maintenance de paquets pour [Arch Linux](https://archlinux.org) sur l’[AUR](https://aur.archlinux.org/packages/?SeB=m&K=rdoursenaud)
- Profils publics sur GitHub :
    - [rdoursenaud](https://github.com/rdoursenaud)
    - [EMA Tech.](https://github.com/EMATech)
    - [GPC.solutions](https://github.com/GPCsolutions)

#### Projets matériels (_Hardware_)

- **Network Studio Clock**  
  [Horloge réseau NTP et afficheur MIDI Time Code (MTC)](https://github.com/EMATech/Network-Studio-Clock)[^nsc]

[^nsc]: Statut :

    - PoC
    - Publié
    - Usage quotidien

    Technologies :

    - {term}`Adafruit Matrix Portal M4`
    - {term}`CircuitPython`
    - Wi-Fi
    - NTP
    - USB MIDI
    - MTC

#### Projets logiciels (_Software_)

- **midi_const**  
  [Bibliothèque Python](https://github.com/EMATech/midi_const) fournissant les constantes officielles (MMA/AMEI) pour le protocole MIDI 1.0, sous licence libre permissive (MIT/{term}CC0). Conçue comme socle pour un futur générateur multi-langages d’en-têtes de spécifications.[^mc]

[^mc]: Statut : PoC (MIDI v1.0 originale sans ses extensions)

    Technologies : {term}`Python`

- **midiexplorer**  
  [Analyseur protocolaire MIDI](https://github.com/EMATech/midiexplorer) de référence (v1.0, v2.0 à venir), implémentant rigoureusement les standards officiels (MMA/AMEI) pour faciliter la R&D, le {term}`reverse-engineering` et l’{term}`interopérabilité` des équipements.[^me]

[^me]: Statut : {term}`Alpha`

    Technologies :

    - {term}`Python`
        - {term}`Dear ImGui` (via {term}`Dear PyGui`)
        - MIDI (via {term}`Mido`)
    - {term}`PyInstaller`
    - {term}`Nuitka`

- **Cosmic Ext Thunderbolt**  
  [Applet Thunderbolt™ pour l’environnement de bureau COSMIC™](https://github.com/rdoursenaud/cosmic-ext-thunderbolt)[^cet]

[^cet]: Statut :

    - PoC
    - Implémentation en cours

    Technologies :

    - {term}`Rust`
        - D-Bus ({term}`zbus`)
            - {term}`bolt`
        - Asynchronicité ({term}`tokio`)
    - {term}`COSMIC`
        - {term}`iced`

#### {term}`Rétro-ingénierie`

_Analyse de protocoles fermés et développement de pilotes/alternatives libres._

- **Interface son professionnelle PreSonus Quantum**  
  [Module (_pilote_) noyau Linux](https://github.com/EMATech/quantum)[^q]

[^q]: Statut :

    - PoC terminé
    - implémentation pour RFC en cours

    Technologies :

    - {term}`C`
    - {term}`Linux` {term}`kernel`
        - ALSA
        - {term}`Thunderbolt`
        - PCIe
        - DMA
        - IOMMU

- **Contour ShuttleXPress**  
  [Étude faisabilité d’un pilote USB HID alternatif _userland_](https://github.com/EMATech/ContourShuttleXpress)[^cse]

[^cse]: Statut :

    - faisabilité validée
    - implémentation en cours

    Technologies :

    - {term}`Python`
    - libusb {term}`hidapi`
        - via Trezor {term}`cython-hidapi`
    - {term}`PySide` 6/{term}`Qt` 6

- **Pad batterie aux doigts et contrôleur DAW Presonus ATOM**
  [Découverte et analyse du protocole propriétaire sur MIDI USB](https://github.com/EMATech/AtomCtrl)[^ac]

[^ac]: Statut : En cours

    Technologies :

    - {term}`Python`
        - {term}`Mido`
    - {term}`LoopMIDI`

- **Pré-amplificateur home-cinéma Denon DN-500AV**  
  Télécommande tactile [DenonRemote](https://github.com/EMATech/DenonRemote)[^dr]

[^dr]: Technologies :

    - {term}`Python`
        - {term}`Twisted`
            - {term}`Telnet`
        - {term}`Kivy`
        - {term}`PyInstaller`
    - {term}`Nuitka`

- **Console numérique Soundcraft Si Compact**
    - [Dissecteur Wireshark](https://gitlab.com/wireshark/wireshark/-/wikis/HiQnet) pour le protocole Harman {term}`HiQnet`[^hqn]

    [^hqn]: Statut : Terminé

        Technologies :

        - {term}`C`
        - {term}`Ethernet`
        - {term}`Wireshark`
            - {term}`dissector`
    - [Télécommande alternative à l’application iOS officielle](https://github.com/EMATech/HiQontrol)[^hqt]

    [^hqt]: Statut :

        - {term}`Bibliothèque` de communication basique fonctionnelle
        - Projet en sommeil (besoin couvert par une autre solution)

        Technologies :

        - {term}`Python`
            - {term}`Twisted`
                - TCP
                - UDP
            - {term}`Kivy`
    - [Format des fichiers de mémoire de scène](https://github.com/EMATech/soundcraft-show-format) pour interprétation, génération ou modification indépendamment du système[^ssf]

    [^ssf]: Statut : Déterminé à 80%

        Technologies :

        - {term}`Python`
        - XML
        - {term}`base64`
        - gzip
    - [Exploration faisabilité Pilote FFADO pour carte optionnelle Multidigital](https://github.com/EMATech/Soundcraft_Digital)[^sd]

    [^sd]: Statut : Abandonné (revente du matériel support)

        Technologies :

        - IEEE1394 ({term}`Firewire`)
        - FFADO

- **Métronome Peterson BBS1**  
  [Découverte et interfaçage pour programmation](https://github.com/EMATech/BBS1)[^bbs1]

[^bbs1]: Statut : {term}`Alpha` (Abandonné)

    Technologies :

    - {term}`Python`
        - {term}`PyGObject` ({term}`GTK+` 3)
        - {term}`Pygame` (MIDI)
    - {term}`gettext`

### Musique

_Une expérience de terrain qui guide mes choix techniques pour le spectacle vivant._

Co-fondateur et trésorier de l’_association_ TTS :

- Pratique de la musique en groupe
- Animations culturelles dans le 64

_Guitariste_ (Électrique, acoustique et classique) :

- **Error 64** (Pau, 64) : Reprises Pop/Rock/Metal
- (Ex-)**TTS** (Pau, 64) : Compositions et reprises Metal

_(Ex-)Batteur_ des groupes :

- **Wait For It** (Pau, 64) : Compositions Hard Rock
- **From Age** (Pau, 64) : Reprises Hard Rock et Metal
- **TTS** (Pau, 64) : Compositions et reprises Metal

+++

## Historique professionnel

### 2010-Aujourd’hui **Co-fondateur, Président & Responsable Technique**

[GPC.solutions](https://gpcsolutions.fr) (Pau, 64) : associé fondateur et directeur technique.
Prestations de service informatiques permettant aux entreprises de travailler en mobilité.

Revendeur intégrateur {term}`Google Workspace` (Autrefois G Suite ou encore Google Apps à ses débuts).
Expertise GCP et APIs Google.

Commercialisation en mode _{term}`Cloud`_ de l’ERP/PGI Libre _{term}`Dolibarr`_.

### 2019-2023 **Architecte Cloud**

[DevX](https://wearedevx.com) (Pau, 64)

### 2007-2012 **Fondateur & Technicien Indépendant**

[EMA Tech.](https://web.archive.org/web/*/ematech.fr) (Pau, 64) : fondateur.
Événement, Multimédia, Audiovisuel et Technologies.

Production musicale, enregistrement et sonorisation :

- 2008 : co-production album CD [Frank Blackfield « No Class Blues »](https://www.discogs.com/fr/release/11970282-Frank-Blackfield-No-Class-Blues)

```{figure} /images/fb0001.jpg
:label: fig-cd-frank-blackfield
:alt: Pochette de l’album "No Class Blues" de Frank Blackfield
:align: center
:width: 80%

Production musicale et réalisation complète d’un CD Audio : co-production, enregistrement, mastering, pré-presse, distribution (2008).
```

- 2010 : CD & DVD [NADAU « Olympia 2010 »](https://www.discogs.com/fr/master/3649692-Nadau-Olympia-2010)
- 2011-2012 : sonorisation festival, enregistrement CD {term}`live`, Les Landas / La Main Gauche « Manu Scolari »

R&D, conception et prototypage de machines informatiques dédiées aux métiers du son et du spectacle :

- **STAN** : Station de travail audionumérique

```{figure} /images/STANII.webp
:label: fig-stan
:alt: Station de travail audionumérique STAN avec console de mixage et écran CRT
:align: center
:width: 80%

STAN (Station de Travail Audionumérique) dans son environnement d’exploitation. Conception et intégration système EMA Tech.
```

- **LEA** : Lecteur d’échantillons autonome
- **DD** : Duplicateur de disques

Création de sites web et maintenance informatique.

### 2005-2007 **Technicien Bureau d’Études**

[A.S.G](https://a-s-g.fr) (Pau/Puyoô, 64).

_Conception, fabrication_ en tôlerie fine, câblage et réalisations audiovisuelles sur mesure.

_Conception et administration_ du parc informatique et du réseau industriel.

### 2004-2005 **Technicien Indépendant**

**Post-production audiovisuelle**

_Montage, mixage, post-synchronisation_ Olympia 2005 du groupe [NADAU](https://www.nadau.com)
pour diffusions Radio (France Bleu), Télévision (France 3),
[CD](https://www.discogs.com/fr/release/2806251-Nadau-Nadau-%C3%80-LOlympia) et
[DVD](https://www.discogs.com/fr/release/33049746-Nadau-Nadau-%C3%80-LOlympia).

_{term}`Authoring`_ du DVD incluant création des menus et intégration des sous-titres en Béarnais et Français suite à ma suggestion.

**Sonorisation**

Différentes formations locales (NADAU, concerts Emmaüs, Yele Kabe, Treat, Sylphid, Smily & D com danse...) et _Festival_ de Barinque avec l’association [BASIC](https://web.archive.org/web/20130517222445/http://basic.asso.fr/).
% Original URL: https://basic.asso.fr

**Technicien Audiovisuel**

Creyf’s (PAU, 64) : intérim pour le compte des sociétés TEXIS, Audiomaster et Even’on.

### 2001-2003 **Technico-commercial _En {term}`Alternance`_**

TEXIS (PAU, 64).

Vente, conseil, installation et maintenance de matériels de sonorisation, d’enregistrement et d’éclairage scénique.

+++

## Formation

### En continu **Autodidacte curieux**

_Veille technologique_.  
Mises à jour de compétences.

### 2018 **Google Cloud Platform**

- [Google Cloud Certified Professional Cloud Architect](https://www.credential.net/0189rifr)
- Architecting with Google Cloud Platform Specialization (via [Coursera](https://www.coursera.org/account/accomplishments/specialization/9PXJQ6J5GX4G))

### 2017 **Administration GCP & {term}`G Suite`**

- Google Cloud Platform for Systems Operations Professionals Specialization (via [Coursera](https://www.coursera.org/account/accomplishments/specialization//59X26L8AVGK4))
- G Suite Administrator Fundamentals

### 2015 **{term}`Google Apps`**

- Google Apps Certified Deployment Specialist (Renouvellement ID #2561)
- Google Apps for Work Credentials (Marketing, sales)
- Hurricane Electric [IPv6 Certification](https://ipv6.he.net/certification/scoresheet.php?pass_name=gpcsolutions) (Niveau Sage)

### 2014 **Google Apps**

- Google Apps Certified Deployment Specialist (ID #1756)
- Google Web Academy Online Basics
- Google Web Academy Online Professionals

### 2007 **Stages conventionnés Amada**

_Solutions de CAO et FAO poinçonnage/pliage_ : Solidworks/Sheetworks et Punch5/BendCAM (Paris/Puyôo, 64).

### 2003-2004 **Licence Professionnelle**

_Niveau, diplôme non sollicité_

Systèmes Informatiques et Logiciels option Communication Multimédia (Bayonne, 64).

### 2001-2003 **Brevet de Technicien Supérieur**

Audiovisuel option Son _en {term}`alternance`_ (Toulouse, 31).

### 1999-2001 **Baccalauréat**

Sciences et Technologies Industrielles génie Électronique [{term}`Mention` _Bien_] (Chéraute, 64).

+++

## Langues

### Anglais

**Lu, écrit, parlé**  
Maîtrise du _jargon technique_

### Espagnol

Bonnes bases  
Compréhension orale et écrite

### Japonais

Notions & intérêt
