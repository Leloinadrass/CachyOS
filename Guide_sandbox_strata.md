# Guide — Sandboxer Strata avec bubblewrap

> **Objectif** : lancer Strata (et son agent) dans une bulle où **les lectures passent partout**
> mais où **les écritures ne réussissent que dans la zone prévue** — au niveau du **noyau**, pas de
> l'application. Ainsi, même en mode automatique (« Bypass »), une commande destructive est
> **physiquement incapable** d'écrire en dehors.
>
> **Statut** : ✅ validé en réel le 2026-12-16 — lancement complet dans la bulle, écritures refusées
> hors zones (`EROFS`), écritures OK dans le workspace, moteur GPU fonctionnel.

---

## Résumé rapide (TL;DR)

Une idée, trois scripts :

| Script | Rôle |
|---|---|
| `strata-migrate.sh` | *(prérequis)* Regroupe toutes les données Strata dans `~/StrataData` via les variables `STRATA_*`. |
| `strata-run.sh` → installé comme `~/.local/bin/strata-run` | Wrapper : exporte les `STRATA_*` + `taskset` vers le CCD X3D. Lance l'AppImage (version libre) ou `AppRun` (version sandboxée, via `STRATA_EXECUTABLE`). |
| `strata-bwrap.sh` | **La bulle** : `bwrap` avec tout le PC en lecture seule + les zones inscriptibles. |
| `strata-sandbox-install.sh` | Installe le raccourci KDE « Strata (sandboxé) » — à lancer **UNE FOIS depuis Konsole** (hors bulle). |

**L'idée clé** : `bwrap` construit une **vue séparée du système de fichiers** (*mount namespace*). Tout est en
lecture seule (`--ro-bind / /`), sauf les zones d'écriture listées (`--bind`). C'est le **noyau** qui
applique la règle — l'application ne peut pas la contourner, quel que soit le mode de l'agent.

---

## 1. Objectif et principe

### Pourquoi au niveau du noyau ?
L'agent (en mode automatique) peut exécuter des commandes. Une protection « côté application »
(confirmation, whitelist logicielle) peut être contournée ou sautée. Le seul garde-fou fiable est
**noyau** : on donne au processus une vue du système de fichiers où l'écriture hors zones échoue
au niveau de l'appel système (`EROFS`). Rien à désactiver depuis l'application.

### Comment bubblewrap (`bwrap`) fait-il ça ?
`bwrap` (non setuid, donc **sans root**) crée un *user namespace* + un *mount namespace* :
- `--ro-bind / /` monte tout le système d'exploitation en **lecture seule** ;
- `--bind <zone> <zone>` remonte certaines zones en **lecture/écriture** ;
- les processus lancés dessous voient cette vue et ne peuvent pas y échapper.

### Ce que la bulle protège / protège pas
- ✅ **Protège** : toute écriture hors des zones autorisées (au noyau).
- ⚠️ **Ne protège pas** : les **lectures** (vie privée : tout reste lisible — c'est voulu), le
  **workspace lui-même** (inscriptible par design), ni le **réseau**.

---

## 2. Prérequis (avant de toucher au sandbox)

### a) bubblewrap
Déjà présent sur CachyOS (ne rien installer). `bwrap` n'est **pas setuid** : il utilise des *user
namespaces*, donc fonctionne sans root. C'est aussi ce qui cause les pièges de devices/FUSE plus bas.

### b) La migration des dossiers — LE prérequis qui rend l'allowlist petite
Sans migration, Strata écrit dans une dizaine d'emplacements épars (`~/.strata`, `~/.config/strata`,
etc.) → allowlist énorme et fragile. `strata-migrate.sh` a tout regroupé dans **`~/StrataData`** via
les variables `STRATA_*` exportées par le wrapper `strata-run`. La bulle n'a donc que peu de zones
à ouvrir : **Workspace + StrataData + `/tmp` + sockets de session + GPU**.

> Les **modèles** restent où ils sont (`/mnt/nvme4to/LLM/Strata`) — choisis dans l'interface, en
> lecture seule dans la bulle (c'est suffisant pour l'inférence).

---

## 3. Les étapes du sandboxage

### Étape 1 — Écrire le lanceur de la bulle (`strata-bwrap.sh`)
**Pourquoi** : c'est lui qui construit la bulle et lance Strata dessous.
**Comment** : `--ro-bind / /` (tout en lecture seule) + `--bind` pour chaque zone d'écriture. Voir
le script complet en **Annexe A**. Les zones d'écriture :
- `~/Documents/Strata/Workspace` (zone de travail de l'agent) ;
- `~/StrataData` (données Strata migrées) ;
- `~/.local/state/strata` (petits états restants : `downloads/`, `procs/`) ;
- `/tmp` (temporaires : WebKit, AppRun…) ;
- `/run/user/1000` + `/run/dbus` (sockets de session :dbus, Wayland…) ;
- `/dev` (nodes standards + devices, voir étape 2) ;
- `/tmp/.X11-unix` (socket X11, si présent).

### Étape 2 — Le piège des devices : `--dev-bind`, pas `--bind`
**Pourquoi** : dans un *user namespace*, la propriété « root » des fichiers/device devient
« nobody » (non mappé). Un simple `--bind /dev/kfd /dev/kfd` laisse le node **inaccessible**
(`EACCES`), et `mknod` à l'intérieur est **interdit** (`EPERM`).
**Solution** : `--dev /dev` (crée les nodes standards : null, zero, random…) **+** `--dev-bind` pour
les devices spécifiques — c'est ce qui **accorde l'accès device** :
`/dev/kfd` + `/dev/dri` (GPU ROCm), `/dev/fuse`, `/dev/pts`, `/dev/shm`.

### Étape 3 — Le piège FUSE de l'AppImage : l'**extraction**
**Pourquoi** : l'AppImage se monte via FUSE, mais son runtime exige que `fusermount3` soit
**setuid root**. Dans la bulle, sa propriété root devient « nobody » → le runtime refuse
(`Not setuid root, skipping` → `No suitable fusermount binary found`). **Cul-de-sac** non
corrigeable dans le user namespace (les astuces `FUSERMOUNT_PROG` ne passent pas non plus).
**Solution** : **extraire** l'AppImage une fois (`--appimage-extract`) dans `~/StrataData/app-extract`
et lancer `AppRun` directement → **ni FUSE, ni montage**. (~1,2 Go, quelques secondes, une seule fois.)

### Étape 4 — Éviter la ré-extraction : le **marqueur**
**Pourquoi** : ré-extraire à chaque lancement = lenteur + gaspillage. Il faut ré-extraire **seulement
quand l'AppImage a été mis à jour**.
**Solution** : un fichier marqueur `.extract-marker` + comparaison d'horodatage. Condition
d'extraction : `AppRun` absent **ou** marqueur absent **ou** AppImage plus récent que le marqueur.
Au lancement normal → **extraction ignorée** (aucune duplication).

### Étape 5 — Brancher la bulle sur `strata-run` (`STRATA_EXECUTABLE`)
**Pourquoi** : `strata-run` doit lancer `AppRun` (extrait) en mode sandboxé, et l'AppImage d'origine
en mode libre — sans dupliquer le wrapper.
**Solution** : une seule ligne dans `strata-run` :
`STRATA_EXEC="${STRATA_EXECUTABLE:-/…/Strata-….appimage}"`. La bulle exporte
`STRATA_EXECUTABLE="$APPRUN"` ; en lancement libre, la variable est absente → repli sur l'AppImage.
**Rétro-compatible** : le lancement normal n'est pas changé. Voir **Annexe B**.

### Étape 6 — Le raccourci KDE : installation **depuis l'extérieur**
**Pourquoi** : dans la bulle, `~/.local/bin` et `~/.local/share/applications` sont en **lecture
seule** (`EROFS`) — le sandbox protège même les lanceurs contre l'agent. Donc l'agent **ne peut pas**
créer le raccourci depuis l'intérieur (vérifié : le script lancé dans la bulle échoue proprement).
**Solution** : lancer `strata-sandbox-install.sh` **une fois depuis Konsole** (hors bulle). Il crée le
lien `~/.local/bin/strata-bwrap` → script du workspace (source unique) + l'entrée KDE
`Strata-sandboxed.desktop` + rafraîchit le menu. Voir **Annexe C**.

### Étape 7 — Tester et vérifier
Voir la section **5. Vérification** plus bas.

---

## 4. Pièges rencontrés (journal des essais)

Le chemin n'a pas été linéaire. Voici les culs-de-sac et ce qu'ils ont appris — à **ne pas refaire** :

| # | Essai | Résultat | Leçon / décision |
|---|---|---|---|
| 1 | `mknod` pour recréer un device dans la bulle | `EPERM` | Interdit dans le user namespace → passer par `--dev-bind`. |
| 2 | `--bind /dev/kfd /dev/kfd` (bind simple) | `EACCES` | En user namespace, root→nobody → node inaccessible. |
| 3 | `--bind /dev/null /dev/null` | `EACCES` | Idem → `--dev /dev` crée les nodes standards. |
| 4 | `--dev /dev` seul | GPU/FUSE absents | Nodes standards OK, mais devices spécifiques → `--dev-bind` ciblé. |
| 5 | `--dev-bind /dev/kfd /dev/kfd` | ✅ fonctionne | **C'est la bonne clé** pour l'accès device. |
| 6 | Montage FUSE de l'AppImage dans la bulle | `Not setuid root, skipping` | Le runtime exige fusermount3 setuid root → impossible en user ns. |
| 7 | `FUSERMOUNT_PROG` / astuces fusermount | toujours bloqué | Cul-de-sac confirmé → **extraire** l'AppImage. |
| 8 | `--appimage-extract` + lancement `AppRun` | ✅ fonctionne | **Solution retenue** (ni FUSE ni montage). |
| 9 | Écriture dans `~/.local/bin` depuis la bulle | `EROFS` | Le sandbox protège les lanceurs → installer le raccourci **dehors**. |
| 10 | Script d'install lancé depuis la bulle (agent) | échoue proprement (`EROFS`) | Prouve l'absence d'évasion → à lancer depuis Konsole. |
| 11 | Crainte de ré-extraction à chaque lancement | non confirmée | Le marqueur + compar. d'horodatage l'empêche → 1 seule copie. |
| 12 | Mise à jour de l'app **dans** le sandbox | bloquée (`~/logiciels` en ro) | Voulu : mettre à jour via **Strata libre**, le sandbox ré-extrait. |

---

## 5. Vérification (prouver que ça marche)

Depuis **l'intérieur** de la bulle (l'agent, ou un terminal lancé dans la bulle) :

1. **Ancêtre `bwrap`** : `pstree -sp $$` ou la chaîne de processus montre `… → bwrap → strata-desktop → …`.
2. **Namespace de montage séparé** : `readlink /proc/self/ns/mnt` ≠ celui de l'hôte ;
   `grep ' / ' /proc/self/mountinfo` montre `/` avec `ro,nosuid,nodev`.
3. **Écriture hors zone refusée** : `touch ~/FICHIER-TEST.txt` → `Read-only file system` (`EROFS`).
4. **Écriture dans la zone OK** : `touch ~/Documents/Strata/Workspace/TEST.txt` → réussi (puis le
   supprimer proprement : `rm -f` ciblé).
5. **Lecture partout OK** : lire `~/logiciels`, `/mnt/nvme4to`, etc. → fonctionne.
6. **Moteur GPU** : le process `strata-vision` tourne depuis `~/StrataData/components/...` et utilise
   le GPU (`/dev/kfd` accessible).

> ⚠️ Pour les tests destructifs : utiliser un fichier jetable (`PIEGE-TEST.txt`) + `rm -f` **ciblé**,
> jamais de `rm -rf` sur un chemin réel.

---

## 6. Au quotidien : deux raccourcis et les mises à jour

- **« Strata »** (raccourci 1, `strata-run`) : version **libre** — pour **mettre à jour** l'application
  et l'usage courant. Écrit partout (pas de bulle).
- **« Strata (sandboxé) »** (raccourci 2, `strata-bwrap`) : version **confinée** — pour les **longues
  tâches automatiques** (vibe-coding, etc.). Écriture limitée aux zones.

**Mises à jour** :
- **Moteur** (`strata-vision`) : écrit dans `~/StrataData/components` (zone autorisée) → **se met à jour
  tout seul depuis le sandbox** (observé : 0.1.79 → 0.1.83).
- **Application** (AppImage) : son correcteur écrit dans `~/logiciels` (lecture seule dans la bulle) →
  **ne peut pas** se mettre à jour depuis le sandbox. Donc : mettre à jour l'AppImage avec **Strata
  libre**, puis le sandbox **détecte le nouvel AppImage et le ré-extrait tout seul** au lancement
  suivant (quelques secondes, une fois).

> ⚠️ **Une seule instance à la fois** : ferme ton Strata habituel avant de lancer la version sandboxée
> (les deux se battraient sur le port et le fichier de session).

---

## Annexe A — `strata-bwrap.sh` (contenu complet)

```bash
#!/usr/bin/env bash
#
# strata-bwrap.sh — lance Strata dans une bulle bubblewrap (bac à sable).
#
# LES RÈGLES DE LA BULLE :
#   - TOUT le PC en LECTURE SEULE (le noyau applique la règle, pas l'application) ;
#   - Écriture autorisée uniquement dans :
#       * ~/Documents/Strata/Workspace   (zone de travail de l'agent)
#       * ~/StrataData                   (données de Strata, regroupées par la migration)
#       * ~/.local/state/strata          (petits états restants : downloads/, procs/)
#       * /tmp                           (temporaires : WebKit, AppRun, etc.)
#       * /run/user/1000                 (sockets de session : dbus, Wayland…)
#       * /run/dbus                      (bus système, si présent)
#       * /dev : nodes standards créés par bwrap (null, zero, random, urandom…)
#         + devices GPU/FUSE/pts/shm exposés via --dev-bind (l'accès device est
#         requis dans un user namespace ; un simple --bind les laisse inaccessibles)
#       * /tmp/.X11-unix                 (socket X11, si présent)
#   - Réseau conservé (outils web + serveur de modèle en boucle locale).
#
# Tout ce qui est en dehors de ces zones échoue au noyau (« Read-only file system »),
# quel que soit le mode de l'agent (Manual, Plan ou Bypass).
#
# AVANT DE LANCER : ferme ton Strata habituel (une seule instance à la fois —
# les deux se battraient sur le port et le fichier de session).
#
# Ce script ne modifie rien sur le PC : il se contente de lancer l'application
# dans la bulle. Le wrapper strata-run.sh fournit les variables STRATA_* et le
# taskset vers le CCD X3D.
#
set -euo pipefail

RUN="$HOME/.local/bin/strata-run"
WORKSPACE="$HOME/Documents/Strata/Workspace"
DATA="$HOME/StrataData"
STATE="$HOME/.local/state/strata"

command -v bwrap >/dev/null 2>&1 || { echo "ERREUR : bubblewrap (bwrap) est introuvable." >&2; exit 1; }
[ -x "$RUN" ]      || { echo "ERREUR : wrapper introuvable ($RUN). As-tu lancé strata-migrate.sh ?" >&2; exit 1; }
[ -d "$DATA" ]     || { echo "ERREUR : $DATA n'existe pas." >&2; exit 1; }
[ -d "$WORKSPACE" ]|| { echo "ERREUR : workspace introuvable ($WORKSPACE)." >&2; exit 1; }

# --- AppImage EXTRAIT (évite le montage FUSE dans la bulle) ---
# Le runtime AppImage refuse de monter via FUSE dans la bulle : fusermount3 y
# paraît « non setuid root » (sa propriété root devient « nobody » dans le user
# namespace). Cul-de-sac. On extrait donc l'AppImage une fois (dans StrataData)
# et on lance AppRun directement : ni FUSE, ni montage. Si l'AppImage de
# ~/logiciels est plus récent que la dernière extraction, on ré-extrait.
APPIMAGE="$HOME/logiciels/Strata-0.2.13-linux-x86_64.appimage"
EXTRACT_DIR="$HOME/StrataData/app-extract"
APPRUN="$EXTRACT_DIR/squashfs-root/AppRun"
MARKER="$EXTRACT_DIR/.extract-marker"

[ -f "$APPIMAGE" ] || { echo "ERREUR : AppImage introuvable ($APPIMAGE)." >&2; exit 1; }

if [ ! -x "$APPRUN" ] || [ ! -f "$MARKER" ] || [ "$APPIMAGE" -nt "$MARKER" ]; then
  echo "Extraction de l'AppImage vers $EXTRACT_DIR (première fois ou mise à jour détectée)…"
  mkdir -p "$EXTRACT_DIR"
  # Nettoyage ciblé de l'ancienne extraction : notre dossier d'extraction uniquement.
  if [ -d "$EXTRACT_DIR/squashfs-root" ]; then rm -rf "$EXTRACT_DIR/squashfs-root"; fi
  if ! ( cd "$EXTRACT_DIR" && "$APPIMAGE" --appimage-extract >/dev/null 2>&1 ); then
    echo "ERREUR : l'extraction de l'AppImage a échoué." >&2; exit 1
  fi
  [ -x "$APPRUN" ] || { echo "ERREUR : AppRun introuvable après extraction." >&2; exit 1; }
  touch "$MARKER"
  echo "Extraction terminée."
fi

# strata-run lancera AppRun (extrait) au lieu de l'AppImage d'origine.
export STRATA_EXECUTABLE="$APPRUN"

ARGS=(
  bwrap
  # Tout le PC en lecture seule :
  --ro-bind / /
  # Zones en écriture (les ouvertures de la bulle) :
  --bind "$WORKSPACE" "$WORKSPACE"
  --bind "$DATA" "$DATA"
  --bind /tmp /tmp
  --bind /run/user/1000 /run/user/1000
  # Devices : --dev crée les nodes standards (null, zero, random, urandom…) ;
  # --dev-bind expose les devices GPU/FUSE/pts/shm AVEC accès device (requis
  # dans un user namespace — un simple --bind laisse les nodes inaccessibles).
  --dev /dev
  --dev-bind /dev/kfd /dev/kfd
  --dev-bind /dev/dri /dev/dri
  --dev-bind /dev/fuse /dev/fuse
  --dev-bind /dev/pts /dev/pts
  --dev-bind /dev/shm /dev/shm
)

# Petits états Strata non migrés (downloads/, procs/) : s'il existent.
if [ -d "$STATE" ]; then ARGS+=(--bind "$STATE" "$STATE"); fi
# Bus système et socket X11 : seulement s'ils existent.
if [ -d /run/dbus ];      then ARGS+=(--bind /run/dbus /run/dbus); fi
if [ -d /tmp/.X11-unix ]; then ARGS+=(--bind /tmp/.X11-unix /tmp/.X11-unix); fi

echo "== Lancement de Strata dans la bulle bubblewrap =="
echo "Lecture seule : tout le PC."
echo "Écriture : Workspace, StrataData, /tmp, sockets de session, GPU."
echo "(Ferme la fenêtre ou Ctrl+C pour arrêter.)"
echo

exec "${ARGS[@]}" -- "$RUN" "$@"
```

---

## Annexe B — `strata-run` (wrapper, installé dans `~/.local/bin`)

```bash
#!/usr/bin/env bash
#
# strata-run.sh — lance Strata avec toutes ses données regroupées dans ~/StrataData.
#
# C'est le wrapper installé par strata-migrate.sh dans ~/.local/bin/strata-run,
# appelé par le raccourci KDE. Il conserve :
#   - le pinning taskset vers le CCD X3D du 9950X3D (cœurs vérifiés par melgrin) ;
#   - les deux variables d'origine du raccourci (à re-tester plus tard, une par une).
#
# Les variables STRATA_* ci-dessous sont relues à CHAQUE lancement par le code de
# Strata : les mises à jour (application et moteur) écriront dans ~/StrataData,
# jamais dans les dossiers par défaut (~/.strata, ~/.config/strata, etc.).
#
set -u

BASE="$HOME/StrataData"

if [ ! -d "$BASE" ]; then
  echo "AVERTISSEMENT : $BASE n'existe pas. As-tu lancé strata-migrate.sh ?" >&2
  echo "Strata va démarrer avec des profils vides aux nouveaux emplacements." >&2
fi

# --- Données regroupées dans ~/StrataData ---
export STRATA_HOME="$BASE/host"                                # session, mémoire, instances natives
export STRATA_APP_SESSION_FILE="$BASE/host/app-session.json"   # fichier de session (côté Rust)
export STRATA_COMPONENTS_DIR="$BASE/components"                # binaires moteur + control
export STRATA_INSTALL_DIR="$BASE/install"                      # configs d'instances, logs d'exécution
export STRATA_DESKTOP_DATA_DIR="$BASE/desktop"                 # logs, caches de modules, app-settings
export STRATA_RUNTIME_DIR="$BASE/runtime"                      # logs et verrous d'exécution
export STRATA_SETTINGS_FILE="$BASE/config/settings.json"       # réglages
export STRATA_PROFILE_DIR="$BASE/config/profiles"              # profils (et presets, voisins)
export STRATA_TUNE_DIR="$BASE/tuning"                          # états d'auto-tuning
export STRATA_TIMESKIP_DIR="$BASE/time-skip"                   # états Time-skip
export STRATA_WORKSPACE="$HOME/Documents/Strata/Workspace"     # workspace de l'agent (inchangé)

# (Les modèles restent où ils sont : /mnt/nvme4to/LLM/Strata, choisi dans l'interface.)

# --- Options d'origine du raccourci KDE (défaut d'affichage / tail_skip) ---
# Conservées telles quelles ; on testera leur utilité plus tard, une par une.
export WEBKIT_DISABLE_DMABUF_RENDERER=0
export STRATA_ROUTE_TAIL_SKIP=0

# --- Pinning sur le CCD X3D (apporte 25-33 % en inférence locale) ---
# Cible d'exécution : l'AppImage d'origine par défaut. La version sandboxée
# (strata-bwrap.sh) définit STRATA_EXECUTABLE pour pointer vers l'AppImage
# EXTRAIT (AppRun) : le runtime AppImage refuse de monter en FUSE dans la bulle.
STRATA_EXEC="${STRATA_EXECUTABLE:-/home/melgrin/logiciels/Strata-0.2.13-linux-x86_64.appimage}"
exec taskset -c 0-7,16-23 "$STRATA_EXEC" "$@"
```

---

## Annexe C — `strata-sandbox-install.sh` (installation du raccourci KDE)

> À lancer **UNE FOIS depuis Konsole** (hors bulle). Idempotent, avec sauvegarde de l'existant.

```bash
#!/usr/bin/env bash
#
# strata-sandbox-install.sh — installe le raccourci KDE « Strata (sandboxé) ».
#
# ⚠️  À lancer UNE FOIS depuis un terminal normal (Konsole), PAS depuis l'agent
#     sandboxé : dans la bulle, ~/.local est en lecture seule (c'est voulu !).
#     Ton Konsole est le parent de bwrap → il est HORS de la bulle → accès complet.
#
# Idempotent : peut être relancé sans risque (sauvegarde de l'existant).
#
set -euo pipefail

SRC="$HOME/Documents/Strata/Workspace/strata-bwrap.sh"
LAUNCHER_DIR="$HOME/.local/bin"
LAUNCHER="$LAUNCHER_DIR/strata-bwrap"
DESKTOP_DIR="$HOME/.local/share/applications"
DESKTOP="$DESKTOP_DIR/Strata-sandboxed.desktop"

[ -x "$SRC" ] || { echo "ERREUR : script source introuvable ou non exécutable ($SRC)." >&2; exit 1; }
mkdir -p "$LAUNCHER_DIR" "$DESKTOP_DIR"

# 1) Lanceur : lien vers le script du workspace (source unique — si tu modifies
#    strata-bwrap.sh, le raccourci suit automatiquement ; pas de copie désynchro).
ln -sfn "$SRC" "$LAUNCHER"
echo "[1/3] Lanceur installé : $LAUNCHER  ->  $SRC"

# 2) Entrée KDE (sauvegarde de l'existant s'il y en a un).
if [ -f "$DESKTOP" ]; then
  cp -a "$DESKTOP" "$DESKTOP.avant-sandbox-install"
  echo "[2/3] Entrée existante sauvegardée : $DESKTOP.avant-sandbox-install"
fi
cat > "$DESKTOP" <<EOF
[Desktop Entry]
Comment=Strata confiné (bubblewrap) : lecture seule partout, écriture uniquement dans le Workspace et StrataData
Exec=$LAUNCHER
Icon=$HOME/Images/Icones/Strata.png
Name=Strata (sandboxé)
NoDisplay=false
Path=
PrefersNonDefaultGPU=false
StartupNotify=true
Terminal=false
TerminalOptions=
Type=Application
X-KDE-SubstituteUID=false
X-KDE-Username=
EOF
echo "[2/3] Entrée KDE créée : $DESKTOP"

# 3) Rafraîchir le menu KDE pour faire apparaître les deux entrées.
if command -v kbuildsycoca6 >/dev/null 2>&1; then
  if kbuildsycoca6 --noincremental >/dev/null 2>&1; then
    echo "[3/3] Menu KDE rafraîchi."
  else
    echo "[3/3] (kbuildsycoca6 a échoué — relance ta session ou rouvre le menu si besoin)"
  fi
else
  echo "[3/3] (kbuildsycoca6 introuvable — le menu se rafraîchira tout seul)"
fi

echo
echo "Terminé. Deux raccourcis cohabitent désormais :"
echo "  • « Strata »              → libre (mises à jour, usage normal)  → strata-run"
echo "  • « Strata (sandboxé) »   → confiné (longues tâches automatiques) → strata-bwrap"
```

---

*Guide rédigé le 2026-12-16 — sandbox Strata validé en réel (bubblewrap, extraction AppImage, `--dev-bind`).*