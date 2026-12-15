# Paperless-NGX — Patch-Upgrade innerhalb v3 (CT 121)

Minor-Upgrades (z. B. **3.5.1 → 3.6.1**): Image-Pin, **nur** `webserver` pull/recreate, Verifikation.  
**Nicht** `./scripts/upgrade-v3-ct121.sh` — das ist der historische Pfad **2.20.15 → 3.1.2** (`UPGRADE_V3.md`).

**Produktionsstand:** Image `ghcr.io/paperless-ngx/paperless-ngx:3.6.1` (Dez 2026).

---

## Verboten — typische Fehler

| Falsch | Warum |
|--------|--------|
| `docker compose pull` **ohne** Service | Zieht **Postgres** und **Redis** mit — unnötiges Risiko, kein Nutzen für Paperless-Patch |
| `docker compose up -d --force-recreate` **ohne** Service | Startet **db** und **broker** neu |
| `./scripts/upgrade-v3-ct121.sh` auf 3.5.x | Patched `.env` für v2→v3, Ziel-Image **3.1.2** |
| Logs mit `grep error` | Trifft z. B. `error_callback`, `_security_error` — **keine** echten Fehler |
| `python manage.py version` als Paperless-Version | Gibt **Django** aus (z. B. 5.2.20), nicht Paperless |

**Richtig:**

```bash
cd /opt/paperless
# 1) PBS-Snapshot CT 121 (Proxmox)
# 2) Pin in docker-compose.yml: ghcr.io/paperless-ngx/paperless-ngx:3.6.1
docker compose pull webserver
docker compose up -d --force-recreate webserver
```

Optional `.env` (3.6.0+): `PAPERLESS_COOKIE_SECURE=true` wenn nur HTTPS — siehe [Configuration](https://docs.paperless-ngx.com/configuration/). LAN-Login über `:8000` HTTP scheitert dann.

---

## Init-Log: chown-Lawine auf NFS

Symptom nach Recreate: tausende Zeilen  
`chown: … /usr/src/paperless/media/… Operation not permitted`

| Fakt | Bedeutung |
|------|-----------|
| Media-Mount | Host `/mnt/paperless-media` → Container `/usr/src/paperless/media` (NFS) |
| `USERMAP_UID=0` | Init läuft als root und versucht rekursives `chown` |
| NFS | `chown` schlägt oft fehl (root_squash / feste UIDs) — **Dateien werden nicht gelöscht** |

**Kein Datenverlust** allein wegen dieser Zeilen. Lästig und datenschutzrelevant im Terminal (volle Dateipfade). Abhilfe: `USERMAP_UID`/`GID` an NFS-UID anpassen (unten).

Migration und Start trotzdem OK, wenn am Ende z. B. steht:  
`[init-complete]` / `Paperless-ngx version: v3.6.1`.

---

## `PAPERLESS_DATA_DIR` — wozu? (nicht NAS, nicht Postgres)

| Speicher | Wo | Inhalt |
|----------|-----|--------|
| **Postgres** | Docker-Volume `/mnt/paperless-data/postgres` | Metadaten DB |
| **Media (PDFs)** | NFS → `/mnt/paperless-media` → Container `/usr/src/paperless/media` | Originale, Archive, Thumbnails |
| **`PAPERLESS_DATA_DIR`** | LVM `/mnt/paperless-data/data` | **Indizes & App-Daten auf dem CT:** Tantivy-Suchindex, Klassifikator-Modelle, `llmindex.db` (Paperless AI), Celery-Beat-Datei-Pfad unter data/, … |

PDFs liegen **nicht** unter `DATA_DIR` — nur weil fast alles auf dem NAS ist, braucht Paperless trotzdem ein **persistentes lokales data/** für Suche und ML.

Compose (zusätzlicher Alias, nicht Media):

```text
/mnt/paperless-data/data  →  /usr/src/paperless/data   (im Container, dieselbe Host-Partition)
```

### CT 121 Produktion — was in `.env` steht

**Bewährt (A/B auf Prod):**

```bash
PAPERLESS_DATA_DIR=/mnt/paperless-data/data
```

Nach Recreate muss auf dem **Host** der Tantivy-Index sichtbar sein (`ls …/data/index` mit `*.idx` usw.). Das ist der **Prüfstein**, nicht die Django-Ausgabe allein.

Auf CT 121 (Docker im LXC) ist `/mnt/paperless-data/...` **im Container derselbe absolute Pfad wie auf dem Host** — deshalb passt eure gewohnte Host-Denke in `.env`. Das ist **kein** NAS-Pfad; nur LVM auf dem CT.

**Upstream-Alternative** (Compose-Default im Image):

```bash
PAPERLESS_DATA_DIR=/usr/src/paperless/data
```

= technisch derselbe Bind-Mount wie oben. Wenn damit auf dem Host **kein** `data/index` entsteht (nur `settings.DATA_DIR` stimmt), liegt es fast immer an **Rechten** auf `/mnt/paperless-data/data` (z. B. nach `USERMAP=0` noch `root:root`, während Paperless als **2003** läuft). Dann entweder bei `/mnt/paperless-data/data` in `.env` bleiben **oder** Host-Rechte fixen:

```bash
chown -R 2003:2003 /mnt/paperless-data/data
# danach optional wieder /usr/src/paperless/data testen
```

**Prüfung (immer):**

```bash
docker compose exec -T webserver python3 manage.py shell -c \
  "from django.conf import settings; print(settings.DATA_DIR)"
ls -la /mnt/paperless-data/data/index | head
```

Beide Pfade im Container sind gleichwertig, **wenn** der Index auf dem Host unter `data/index` liegt. Fehlt er dort, ist die Suche langfristig kaputt — unabhängig von PDFs auf dem NAS.

---

## Verifikation nach Upgrade

```bash
cd /opt/paperless-ngx-classifier
PAPERLESS_TARGET_VERSION=3.6.1 ./scripts/paperless-version-check.sh

cd /opt/paperless
docker compose ps
mountpoint -q /mnt/paperless-media && echo "NFS media OK"

set -a; source /opt/paperless/.env; set +a
curl -s -H "Authorization: Token ${PAPERLESS_TOKEN}" \
  "http://127.0.0.1:8000/api/documents/?page_size=1" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('count:', d.get('count'))"
```

**API-Dokumentanzahl** mit UI abstimmen (~3200 auf CT 121 ist normaler Produktionsumfang; Legacy-Massenimport war separat).

Logs sinnvoll filtern:

```bash
docker compose logs --tail=200 webserver | grep -iE 'migrate|tantivy|init-complete|ImproperlyConfigured|Traceback| ERROR '
```

**Nicht** blind `grep error` — siehe oben.

Reindex nur bei kaputter Suche:

```bash
docker compose exec -T webserver python3 manage.py index --reindex
```

---

## USERMAP_UID / USERMAP_GID (CT 121: NFS **2003**)

pi-nas exportiert Media mit `all_squash, anonuid=2003, anongid=2003` — auf CT 121 zeigt `stat` an NFS-Dateien typisch **`uid=2003 gid=2003`** (siehe privat `ct121-nfs-fix.md`).

| Wert | Verhalten |
|------|-----------|
| **2003:2003** | Entspricht NFS-Sicht; Paperless-Prozess nicht root; weniger unsinniges `chown` auf Media; Celery-Warnung „superuser“ weg |
| **0:0** | Schreiben auf NFS klappt oft trotzdem (Server squasht auf 2003), aber Init versucht **rekursives chown** auf tausende PDFs → Log-Lawine, `Operation not permitted` — **harmlos für Dateiinhalt**, nervig |

`USERMAP=0` steht **nicht** als Soll in der NFS-Doku; war ggf. pragmatisch für lokale Ordner (`consume`, alte Rechte). Mit **2003** solltet ihr NFS + LVM testen; wenn nur `consume/` blockiert, Host-Rechte dort nachziehen — nicht wieder auf 0 zurück.

**Vorgehen:**

```bash
stat -c 'media uid=%u gid=%g' \
  "$(find /mnt/paperless-media/documents/originals -type f 2>/dev/null | head -1)"
ls -la /mnt/paperless-data/data/ | head
stat -c 'data uid=%u gid=%g' \
  "$(find /mnt/paperless-data/data -type f 2>/dev/null | head -1)" 2>/dev/null || true
```

Erwartung Media: **2003:2003**. Dann in `/opt/paperless/.env` (DATA_DIR wie oben — Produktion: `/mnt/paperless-data/data`):

```bash
USERMAP_UID=2003
USERMAP_GID=2003
PAPERLESS_DATA_DIR=/mnt/paperless-data/data
```

```bash
cd /opt/paperless
docker compose up -d --force-recreate webserver
```

Kurz testen: Vorschau in UI, kleines PDF in `consume/`, `docker compose logs --tail=30 webserver | grep -iE 'error|permission'`.

---

## Rollback

DB-Migrationen von 3.6.x sind per Image-Downgrade **nicht** sicher rückgängig → **PBS-Snapshot** CT 121.

---

## Siehe auch

- [PAPERLESS_SAVED_VIEWS.md](./PAPERLESS_SAVED_VIEWS.md) — Kurz-Checkliste Patch
- [UPGRADE_V3.md](./UPGRADE_V3.md) — Erst-Migration 2.x → 3.x
- Privat: `doku/pve2/vm/121-paperless/Doku/docs/ct121-nfs-fix.md` — NFS/Media