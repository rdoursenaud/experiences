---
date: '2026-12-21'
keywords:
  - 'SSD externe'
  - 'btrfs'
  - 'PCMCIA'
  - 'USB'
short_title: 'Montage auto disque amovible'
subject: 'Informatique • IT'
subtitle: 'Règle udev non bloquante, unité utilisateur et udisks2 pour un montage automatique au branchement, au démarrage, avec éjection propre depuis le bureau.'
tags:
  - 'Arch Linux'
  - 'GNU/Linux'
  - 'COSMIC'
  - 'storage'
  - 'ExpressCard'
  - 'NVMe'
---
# Monter automatiquement un disque amovible sous Arch Linux (hotplug, boot et éjection GUI)

## Le besoin

Brancher un disque — ici un SSD NVMe dans un adaptateur ExpressCard que le système considère à tort
comme du stockage interne — et qu'il soit monté automatiquement :

- au branchement à chaud,
- au boot s'il est déjà présent,
- avec un point de montage standard (`/run/media/$USER/$LABEL`),
- et une éjection propre depuis le gestionnaire de fichiers.

Sous GNOME/KDE, le bureau fait parfois le travail. Mais si votre environnement
ne s'abonne pas à udisks2 pour l'auto-montage, il faut le construire soi-même.
Voici une solution indépendante du bureau, testée sous Arch avec COSMIC.

## Pourquoi ce n'est pas trivial

Trois pièges se cumulent :

1. Un montage créé par `systemd-mount` (ou `fstab`) est invisible pour `udisks2` :
   le disque n'apparaît pas comme éjectable dans l'interface. Il faut donc que
   ce soit `udisks2` lui-même qui monte.
2. udisksctl appelé en root monte sous `/run/media/root/`, le point de montage
   est dérivé de l'UID de l'appelant. Il faut que l'appel parte de l'utilisateur.
3. Une règle `udev` qui bloque (`systemctl start`, `udisksctl` direct) crée un
   deadlock : `udisksd` attend la fin du traitement `udev` avant d'enregistrer le
   périphérique et la règle attend `udisksd`. La règle doit rendre la main immédiatement.

## La solution en trois étapes

### 1. Déclarer le disque comme amovible

Trouvez le serial avec :

```sh
udevadm info --query=property --name=/dev/nvmeXnY | grep ID_SERIAL_SHORT
```

`/etc/udev/rules.d/99-removable-disk.rules` :

```sh
# Traiter ce disque comme amovible (bouton éjecter dans le bureau)
ENV{ID_SERIAL_SHORT}=="VOTRE_SERIAL", ENV{UDISKS_SYSTEM_INTERNAL}="0"
```

### 2. Une unité utilisateur qui attend udisksd puis monte

`~/.config/systemd/user/mount-disk.service` :

```ini
[Unit]
Description=Montage auto du disque

[Service]
Type=oneshot
ExecStart=/bin/sh -c \
  'UUID=VOTRE_UUID; \
  i=0; \
  until /usr/bin/udisksctl info -b /dev/disk/by-uuid/$UUID; do \
    i=$((i+1)); [ $i -ge 300 ] && exit 1; sleep .1; \
  done; \
  findmnt -rn -S UUID=$UUID && exit 0; \
  /usr/bin/udisksctl mount -b /dev/disk/by-uuid/$UUID --no-user-interaction'
   
[Install]
WantedBy=default.target
```

La boucle attend que `udisksd` enregistre le périphérique (la course `udev`/`udisksd` est
réelle), puis monte via `udisks2`, ce qui garantit le suivi et l'éjection
GUI. Le `findmnt` en tête court-circuite le cas déjà-monté, ce qui rend l'unité idempotente :
elle réussit si le disque est monté, que le montage soit le sien
ou celui du déclenchement jumeau (coldplug + login en course au démarrage).

Vérifier l’unité :

```sh
systemd-analyze verify ~/.config/systemd/user/mount-disk.service 
```

Recharger :

```sh
systemctl --user daemon-reload
```

L'unité doit être activée pour tourner à l'ouverture de session (c'est le
user manager qui la lance via `default.target`) :

```sh
systemctl --user enable mount-disk.service
```

La règle udev, elle, ne sert qu'au branchement à chaud : sans l'activation,
le disque déjà branché au démarrage ne serait jamais monté automatiquement.

### 3. Une règle udev non bloquante qui déclenche l'unité

Suite du fichier 99-removable-disk.rules :

```sh
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_USAGE}=="filesystem", \
  ENV{ID_FS_UUID}=="VOTRE_UUID", \
  RUN+="/usr/bin/systemctl -M VOTRE_USER@.host --user --no-block start mount-disk.service"
```

Le point capital : `--no-block` rend la main à `udev` immédiatement.
Sans lui, deadlock garanti.

```sh
sudo udevadm control --reload
```

Au boot, le coldplug de `udev` redéclenchera aussi la règle : sans gravité,
le systemctl échoue silencieusement si le user manager de l'utilisateur
n'existe pas encore, et le `findmnt` en tête absorbe
le double déclenchement dans tous les cas.

## Recette

1. À chaud : débrancher/rebrancher → monté en quelques secondes
   (`findmnt /run/media/$USER/$LABEL`).
2. Au démarrage disque branché : monté à l'ouverture de session.
3. Éjection GUI : bouton présent, démontage propre.

## Les leçons

- Dans un `RUN` `udev`, on ne bloque jamais : `--no-block` partout.
- Qui monte détermine tout : chemin, propriétaire, éjection. Laissez `udisks2`
  faire le montage, appelez-le au nom de l'utilisateur.
- Le « déjà branché au démarrage » et le branchement à chaud se traitent par deux chemins
  complémentaires : unité utilisateur (démarrage) et règle `udev` (à chaud).
- `sudo` n'est pas nécessaire pour joindre un user manager :
 `systemctl -M user@.host --user` suffit, même depuis `udev`.
