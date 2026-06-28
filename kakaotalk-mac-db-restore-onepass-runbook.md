# KakaoTalk Mac DB Restore One-Pass Runbook

이 문서는 원본 Mac의 KakaoTalk Mac 로컬 DB를 새 Mac의 KakaoTalk Mac 로컬 DB에 이식하는 실험 절차를 한 번에 재현하기 위한 지침이다. 최종 성공 흐름은 작은 chatId로 먼저 검증한 뒤 전체 대화내역 work DB를 만들고 live DB에 반영하는 방식이었다.

공식 복원 절차가 아니며, 성공과 유지가 보장되지 않는다. 반드시 본인 계정과 본인 데이터에만 사용한다.

## 절대 원칙

- KakaoTalk 실행 중에는 DB를 복사하거나 수정하지 않는다.
- 라이브 DB에 바로 쓰지 않는다.
- 먼저 복사본 DB에서 key test, schema export, migration test를 한다.
- live DB 반영 직전에는 전체 컨테이너 백업을 새로 만든다.
- WAL/SHM 파일은 삭제하지 않는다.
- 계정/동기화 상태 테이블인 `NTSetting`, `NTChatContext`는 old Mac에서 가져오지 않는다.
- 최초 검증은 아주 작은 공유 chatId 하나만 대상으로 해도 되지만, 최종 반영은 전체 병합 work DB를 별도로 만들어 검증한 뒤 진행한다.
- attachments/media 파일은 DB 병합 범위에 포함하지 않는다.

## 0. 공개용 플레이스홀더 채우기

이 문서는 GitHub 공개를 위해 개인값을 플레이스홀더로 바꾼 상태다. 실제 재현 시에는 아래 값을 본인 환경에 맞게 채운다.

- `<KAKAO_INTERNAL_USER_ID>`: cache/plist에서 찾은 실제 Kakao 내부 userId
- `<OLD_78_HEX_DB_FILENAME>`: 원본 Mac export에서 선택한 78자리 DB 파일명
- `<NEW_SUCCESS_DB_FILENAME>` 또는 `<NEW_DB_FILENAME>`: 새 Mac에서 key test에 성공한 78자리 DB 파일명
- `<TARGET_CHAT_ID>`: 작은 테스트에 사용할 chatId. 전체 복원만 할 경우에도 검증용으로 하나 지정한다.
- `<NEW_KEY>`, `<OLD_KEY>`: `key-test-results.txt`, `oldmac-key-test-results.txt`에서 확인한 SQLCipher key. 공개 저장소에 절대 올리지 않는다.
- `<WORKSPACE_DIR>`: 이 문서와 `work/kakao_full_restore.py`가 있는 로컬 checkout 경로
- `<TRANSFER_DRIVE>`: old Mac export를 옮긴 외장 디스크 또는 마운트 이름

플레이스홀더를 채우지 않은 공개 문서는 절차 설명용이며, 그대로 붙여넣어 실행하는 문서가 아니다.

## 기본 경로

```bash
export LAB="$HOME/Desktop/kakao-db-lab"
export REPORTS="$LAB/reports"
export DB_CANDIDATES="$LAB/db-candidates"
export OLD_DB_CANDIDATES="$LAB/old-db-candidates"
export KAKAO_CONTAINER="$HOME/Library/Containers/com.kakao.KakaoTalkMac"
export KAKAO_APPDATA="$KAKAO_CONTAINER/Data/Library/Application Support/com.kakao.KakaoTalkMac"
export KAKAO_PREFS="$KAKAO_CONTAINER/Data/Library/Preferences"

mkdir -p "$LAB" "$REPORTS" "$DB_CANDIDATES" "$OLD_DB_CANDIDATES"
```

## 1. 도구 확인

```bash
command -v sqlcipher
sqlcipher -version
```

주의: `kakaocli`를 직접 빌드했더라도 macOS 기본 SQLite에 링크될 수 있다. 반드시 확인한다.

```bash
otool -L /path/to/kakaocli | grep -E 'sqlite|sqlcipher' || true
```

`/usr/lib/libsqlite3.dylib`만 보이면 SQLCipher DB를 못 연다. 이 경우 이 runbook처럼 `/usr/local/bin/sqlcipher` CLI를 사용한다.

## 2. 원본 Mac에서 export 만들기

원본 Mac에서 실행한다.

```bash
osascript -e 'quit app "KakaoTalk"'
sleep 3
pkill -x KakaoTalk 2>/dev/null || true
pgrep -ax KakaoTalk || true

export OLD_KAKAO_CONTAINER="$HOME/Library/Containers/com.kakao.KakaoTalkMac"
export OLD_KAKAO_APPDATA="$OLD_KAKAO_CONTAINER/Data/Library/Application Support/com.kakao.KakaoTalkMac"
export OLD_EXPORT="$HOME/Desktop/kakao-oldmac-export"

mkdir -p "$OLD_EXPORT/db-candidates"

ioreg -rd1 -c IOPlatformExpertDevice \
  | awk -F\" '/IOPlatformUUID/ {print $4}' \
  > "$OLD_EXPORT/oldmac.uuid.txt"

find "$OLD_KAKAO_APPDATA" -maxdepth 1 -type f \
  | perl -ne 'print if m{/([0-9a-f]{78})(\.db)?$}' \
  | tee "$OLD_EXPORT/oldmac-db-candidates.txt"

while IFS= read -r db; do
  cp -p "$db" "$OLD_EXPORT/db-candidates/$(basename "$db")"
done < "$OLD_EXPORT/oldmac-db-candidates.txt"

cp -p "$OLD_KAKAO_CONTAINER/Data/Library/Preferences/"com.kakao.KakaoTalkMac*.plist \
  "$OLD_EXPORT/" 2>/dev/null || true

ditto "$OLD_KAKAO_CONTAINER" \
  "$OLD_EXPORT/com.kakao.KakaoTalkMac.oldmac.$(date +%Y%m%d-%H%M%S)"

cd "$OLD_EXPORT"
{
  echo "Generated: $(date '+%Y-%m-%d %H:%M:%S %Z')"
  echo "UUID: $(cat oldmac.uuid.txt)"
  echo
  echo "DB candidates:"
  ls -lh db-candidates
  echo
  echo "SHA256:"
  shasum -a 256 oldmac.uuid.txt oldmac-db-candidates.txt com.kakao.KakaoTalkMac*.plist db-candidates/*
} > extract-manifest.txt
```

그 다음 `kakao-oldmac-export` 폴더 전체를 새 Mac으로 옮긴다.

## 3. 새 Mac에서 export 무결성 검증

새 Mac에서 `OLD_EXPORT`를 실제 위치로 맞춘다.

```bash
export OLD_EXPORT="/Volumes/<TRANSFER_DRIVE>/kakao-oldmac-export"
export LAB="$HOME/Desktop/kakao-db-lab"
export REPORTS="$LAB/reports"
mkdir -p "$LAB" "$REPORTS"

ls -lh "$OLD_EXPORT"
ls -lh "$OLD_EXPORT/db-candidates"
cat "$OLD_EXPORT/oldmac.uuid.txt"
cat "$OLD_EXPORT/oldmac-db-candidates.txt"

cd "$OLD_EXPORT"
shasum -a 256 oldmac.uuid.txt oldmac-db-candidates.txt com.kakao.KakaoTalkMac*.plist db-candidates/* \
  > "$REPORTS/oldmac-sha256-on-newmac.txt"

cat extract-manifest.txt
cat "$REPORTS/oldmac-sha256-on-newmac.txt"
```

해시가 다르면 중단하고 다시 전송한다.

## 4. 원본 DB 후보를 lab에 배치

```bash
mkdir -p "$LAB/old-db-candidates"

cp -p "$OLD_EXPORT/db-candidates/"* "$LAB/old-db-candidates/"
cp -p "$OLD_EXPORT/oldmac.uuid.txt" "$LAB/oldmac.uuid.txt"

# 기본 oldmac.db는 가장 크고 최신인 후보를 우선 사용한다.
cp -p "$OLD_EXPORT/db-candidates/<OLD_78_HEX_DB_FILENAME>" "$LAB/oldmac.db"

ls -lh "$LAB/old-db-candidates" "$LAB/oldmac.db" "$LAB/oldmac.uuid.txt"
```

## 5. 새 Mac DB 후보 복사

새 Mac에서 실행한다.

```bash
osascript -e 'quit app "KakaoTalk"'
sleep 3
pkill -x KakaoTalk 2>/dev/null || true
pgrep -ax KakaoTalk || true

find "$KAKAO_APPDATA" -maxdepth 1 -type f \
  | perl -ne 'print if m{/([0-9a-f]{78})(\.db)?$}' \
  | tee "$REPORTS/live-db-candidates.txt"

mkdir -p "$DB_CANDIDATES"

while IFS= read -r db; do
  cp -p "$db" "$DB_CANDIDATES/$(basename "$db")"
done < "$REPORTS/live-db-candidates.txt"

ls -lh "$DB_CANDIDATES" | tee "$REPORTS/copied-db-candidates.txt"
```

## 6. 실제 Kakao 내부 userId 찾기

plist 숫자 후보만으로 부족할 수 있다. 이번 성공 사례에서는 container cache에서 `UserID=<KAKAO_INTERNAL_USER_ID>`을 찾았고, 그 값이 active account hash와 일치했다.

후보 탐색:

```bash
rg -a -n -i 'UserID|userID|userId|callerID|calleeID|AlertKakaoIDsList|DESIGNATEDFRIENDSREVISION' \
  "$KAKAO_CONTAINER" "$OLD_EXPORT" \
  --glob '!**/db-candidates/**' \
  --glob '!**/[0-9a-f][0-9a-f]*' \
  2>/dev/null \
  | tee "$REPORTS/userid-evidence-search.txt"
```

active hash와 userId 일치 여부 확인:

```bash
python3 - <<'PY'
import hashlib, plistlib, re
from pathlib import Path

prefs_dir = Path.home() / "Library/Containers/com.kakao.KakaoTalkMac/Data/Library/Preferences"
prefs = sorted(prefs_dir.glob("com.kakao.KakaoTalkMac*.plist"))[0]
plist = plistlib.load(prefs.open("rb"))
hashes = []
for key, value in plist.items():
    if isinstance(key, str) and "DESIGNATEDFRIENDSREVISION:" in key:
        h = key.split(":", 1)[1]
        if h != "<INACTIVE_OR_KNOWN_ACCOUNT_HASH_TO_SKIP>":
            hashes.append(h)

print("active_hashes:")
for h in hashes:
    print(h)

for uid in [<KAKAO_INTERNAL_USER_ID>]:
    digest = hashlib.sha512(str(uid).encode()).hexdigest()
    print(uid, digest, digest in hashes)
PY
```

`True`가 나오면 그 userId가 매우 강한 후보다.

## 7. key derivation/test 스크립트

아래 스크립트는 DB 이름과 SQLCipher key를 계산하고, 복사본 DB만 read-only로 연다.

```bash
cat > "$LAB/test-kakao-key-targeted.py" <<'PY'
import base64
import hashlib
import re
import subprocess
from pathlib import Path

LAB = Path.home() / "Desktop/kakao-db-lab"
REPORTS = LAB / "reports"

USER_ID = <KAKAO_INTERNAL_USER_ID>
NEW_UUID = subprocess.check_output(
    "ioreg -rd1 -c IOPlatformExpertDevice | awk -F\\\" '/IOPlatformUUID/ {print $4}'",
    shell=True,
    text=True,
).strip()
OLD_UUID = (LAB / "oldmac.uuid.txt").read_text().strip()

def hashed_device_uuid(uuid: str) -> str:
    data = uuid.encode()
    return base64.b64encode(hashlib.sha1(data).digest() + hashlib.sha256(data).digest()).decode()

def secure_key(user_id: int, uuid: str) -> str:
    hashed = hashed_device_uuid(uuid)
    parts = ["A", hashed, "|", "F", uuid[:5], "H", str(user_id), "|", uuid[7:]]
    hawawa = "F".join(parts)
    salt = uuid[int(len(uuid) * 0.3):]
    return hashlib.pbkdf2_hmac("sha256", hawawa[::-1].encode(), salt.encode(), 100_000, 128).hex()

def database_name(user_id: int, uuid: str) -> str:
    hawawa = ".".join([".", "F", str(user_id), "A", "F", uuid[::-1], ".", "|"])
    salt = hashed_device_uuid(uuid)[::-1]
    return hashlib.pbkdf2_hmac("sha256", hawawa.encode(), salt.encode(), 100_000, 128).hex()[28:106]

def test_db(db: Path, key: str, compat: int):
    sql = f"""
PRAGMA cipher_default_compatibility = {compat};
PRAGMA key = '{key}';
SELECT count(*) FROM sqlite_master;
"""
    p = subprocess.run(["sqlcipher", "-readonly", str(db)], input=sql, text=True, capture_output=True)
    nums = [int(x) for x in re.findall(r"\d+", p.stdout or "")]
    return p.returncode == 0 and nums and nums[-1] > 0, p.stdout.strip(), p.stderr.strip()

def run(label, uuid, db_dir, out_path):
    db_name = database_name(USER_ID, uuid)
    key = secure_key(USER_ID, uuid)
    dbs = sorted(p for p in Path(db_dir).iterdir() if p.is_file() and re.match(r"^[0-9a-f]{78}(?:\.db)?$", p.name))
    with Path(out_path).open("w") as f:
        f.write(f"UUID={uuid}\n")
        f.write(f"user_id={USER_ID}\n")
        f.write(f"derived_db_name={db_name}\n")
        f.write(f"db_candidates={len(dbs)}\n\n")
        for db in dbs:
            name_match = "MATCH" if db.name.startswith(db_name) else "no-match"
            for compat in (3, 4):
                ok, stdout, stderr = test_db(db, key, compat)
                if ok:
                    f.write("SUCCESS\n")
                    f.write(f"user_id={USER_ID}\n")
                    f.write(f"db={db}\n")
                    f.write(f"db_name_match={name_match}\n")
                    f.write(f"compat={compat}\n")
                    f.write(f"key={key}\n")
                    f.write(f"stdout={stdout}\n")
                    print(f"SUCCESS {label} db={db.name} compat={compat}")
                    return
        f.write("NO_SUCCESS\n")
        print(f"NO_SUCCESS {label}")

run("newmac", NEW_UUID, LAB / "db-candidates", REPORTS / "key-test-results.txt")
run("oldmac", OLD_UUID, LAB / "old-db-candidates", REPORTS / "oldmac-key-test-results.txt")
PY

python3 "$LAB/test-kakao-key-targeted.py"
cat "$REPORTS/key-test-results.txt"
cat "$REPORTS/oldmac-key-test-results.txt"
```

주의: `key-test-results.txt`, `oldmac-key-test-results.txt`에는 실제 SQLCipher key가 들어간다. 이 파일들은 절대 GitHub에 올리지 말고 로컬에서만 보관한다.

성공 조건:

- `SUCCESS`
- `db_name_match=MATCH`
- `compat=3` 또는 `compat=4`
- `stdout`의 `sqlite_master` count가 0보다 큼

## 8. schema/chat/row count export

`kakaocli`가 SQLCipher에 링크되지 않았다면 `sqlcipher` CLI를 사용한다.

```bash
cat > "$LAB/export-kakao-db-reports.py" <<'PY'
from pathlib import Path
import subprocess, json

LAB = Path.home() / "Desktop/kakao-db-lab"
REPORTS = LAB / "reports"

def parse_kv(path):
    d = {}
    for line in path.read_text().splitlines():
        if "=" in line:
            k, v = line.split("=", 1)
            d[k] = v
    return d

new = parse_kv(REPORTS / "key-test-results.txt")
old = parse_kv(REPORTS / "oldmac-key-test-results.txt")

def run_sql(db, key, sql, json_mode=False):
    full = f"""PRAGMA cipher_default_compatibility = 3;
PRAGMA key = '{key}';
{sql}
"""
    cmd = ["sqlcipher", "-readonly"]
    if json_mode:
        cmd.append("-json")
    cmd.append(db)
    p = subprocess.run(cmd, input=full, text=True, capture_output=True)
    if p.returncode != 0:
        raise SystemExit(f"sql failed {db}\n{sql}\nstdout={p.stdout}\nstderr={p.stderr}")
    return p.stdout

def parse_json_values(raw):
    dec = json.JSONDecoder()
    vals = []
    idx = 0
    while idx < len(raw):
        while idx < len(raw) and raw[idx].isspace():
            idx += 1
        if idx >= len(raw):
            break
        val, end = dec.raw_decode(raw, idx)
        vals.append(val)
        idx = end
    arrays = [v for v in vals if isinstance(v, list) and v != [{"ok": "ok"}]]
    return arrays[-1] if arrays else []

for label, db, key, out in [
    ("newmac", new["db"], new["key"], LAB / "newmac.schema.sql"),
    ("oldmac", str(LAB / "oldmac.db"), old["key"], LAB / "oldmac.schema.sql"),
]:
    raw = run_sql(db, key, ".schema", False)
    lines = raw.splitlines()
    if lines and lines[0].strip() == "ok":
        lines = lines[1:]
    out.write_text("\n".join(lines) + "\n", encoding="utf-8")

queries = {
    "chats": """SELECT r.chatId, r.type, r.chatName, r.activeMembersCount,
       r.lastLogId, r.lastUpdatedAt, r.countOfNewMessage,
       u.displayName, u.friendNickName, u.nickName
FROM NTChatRoom r
LEFT JOIN NTUser u ON r.directChatMemberUserId = u.userId AND u.linkId = 0
ORDER BY r.lastUpdatedAt DESC;""",
    "sqlite-master": "SELECT name, type FROM sqlite_master WHERE type IN ('table','index','view','trigger') ORDER BY type, name;",
}

for label, db, key in [
    ("newmac", new["db"], new["key"]),
    ("oldmac", str(LAB / "oldmac.db"), old["key"]),
]:
    for name, query in queries.items():
        data = parse_json_values(run_sql(db, key, query, True))
        (REPORTS / f"{label}.{name}.json").write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")

    master = json.loads((REPORTS / f"{label}.sqlite-master.json").read_text())
    tables = [r["name"] for r in master if r.get("type") == "table"]
    rows = []
    for table in tables:
        data = parse_json_values(run_sql(db, key, f'SELECT COUNT(*) AS c FROM "{table}";', True))
        rows.append({"table": table, "row_count": data[0]["c"] if data else None})
    (REPORTS / f"{label}.row-counts.json").write_text(json.dumps(rows, ensure_ascii=False, indent=2), encoding="utf-8")
PY

python3 "$LAB/export-kakao-db-reports.py"
diff -u "$LAB/oldmac.schema.sql" "$LAB/newmac.schema.sql" > "$LAB/schema.diff" || true
```

## 9. 선택: 첫 테스트 대상 고르기

공통 chatId의 old/new 메시지 수를 비교한다. 전체 복원 전에 작은 chat 하나로 검증하고 싶을 때 진행한다.

```bash
cat > "$LAB/find-small-target.py" <<'PY'
from pathlib import Path
import json, subprocess

LAB = Path.home() / "Desktop/kakao-db-lab"
REPORTS = LAB / "reports"

def parse_kv(path):
    d = {}
    for line in path.read_text().splitlines():
        if "=" in line:
            k, v = line.split("=", 1)
            d[k] = v
    return d

new = parse_kv(REPORTS / "key-test-results.txt")
old = parse_kv(REPORTS / "oldmac-key-test-results.txt")

def run(db, key, sql):
    full = f"""PRAGMA cipher_default_compatibility = 3;
PRAGMA key = '{key}';
{sql}
"""
    p = subprocess.run(["sqlcipher", "-readonly", "-json", db], input=full, text=True, capture_output=True)
    if p.returncode != 0:
        raise SystemExit(p.stderr)
    dec = json.JSONDecoder()
    vals = []
    idx = 0
    while idx < len(p.stdout):
        while idx < len(p.stdout) and p.stdout[idx].isspace():
            idx += 1
        if idx >= len(p.stdout):
            break
        val, end = dec.raw_decode(p.stdout, idx)
        vals.append(val)
        idx = end
    arrays = [v for v in vals if isinstance(v, list) and v != [{"ok": "ok"}]]
    return arrays[-1] if arrays else []

new_chats = json.loads((REPORTS / "newmac.chats.json").read_text())
old_chats = json.loads((REPORTS / "oldmac.chats.json").read_text())
common = sorted({c["chatId"] for c in new_chats} & {c["chatId"] for c in old_chats})
ids = ",".join(map(str, common))

q = lambda ids: f"SELECT chatId, COUNT(*) AS msgCount FROM NTChatMessage WHERE chatId IN ({ids}) GROUP BY chatId;"
new_counts = {r["chatId"]: r["msgCount"] for r in run(new["db"], new["key"], q(ids))}
old_counts = {r["chatId"]: r["msgCount"] for r in run(str(LAB / "oldmac.db"), old["key"], q(ids))}

rows = []
for cid in common:
    rows.append({
        "chatId": cid,
        "newMsgCount": new_counts.get(cid, 0),
        "oldMsgCount": old_counts.get(cid, 0),
        "delta": old_counts.get(cid, 0) - new_counts.get(cid, 0),
    })
rows = sorted(rows, key=lambda r: (r["delta"] <= 0, abs(r["delta"]), r["oldMsgCount"]))
(REPORTS / "common-chat-message-counts.json").write_text(json.dumps(rows, ensure_ascii=False, indent=2), encoding="utf-8")
print(json.dumps([r for r in rows if r["delta"] > 0][:15], ensure_ascii=False, indent=2))
PY

python3 "$LAB/find-small-target.py"
```

이번 성공 사례의 첫 대상:

```text
chatId=<TARGET_CHAT_ID>
newMsgCount=2
oldMsgCount=6
```

정밀 비교에서는 old-only 메시지가 5개였다. 새 Mac에만 있는 메시지 1개가 있었기 때문이다.

## 10. 대상 row 정밀 추출

```bash
export TARGET_CHAT_ID="<TARGET_CHAT_ID>"
```

대상 row는 `NTChatMessage`, `NTUser`, `NTChatRoom`, `NTChatLogMeta`, `NTChatThread`, `NTChatMeta`, `NTBookmark`를 확인한다. BLOB 때문에 `SELECT *`가 JSON에서 깨질 수 있으므로 필요한 컬럼만 뽑거나 BLOB은 `hex()`로 변환한다.

## 11. 선택: copied work DB에 작은 대상만 migration 실행

새 Mac DB 복사본에서 work DB를 만든다.

```bash
NEW_DB="$(awk -F= '/^db=/{print $2; exit}' "$REPORTS/key-test-results.txt")"
cp -p "$NEW_DB" "$LAB/newmac.work.db"
```

위 명령 실행 전에 `echo "$NEW_DB"`로 복사 대상이 새 Mac DB 후보 경로인지 확인한다.

이번 성공 사례의 전략:

- `NTUser` row는 이미 새 Mac에 있어서 삽입하지 않았다.
- `NTChatRoom` metadata는 갱신하지 않았다. 새 Mac의 최신 메시지가 더 최신이었기 때문이다.
- `NTChatMessage` missing rows 5개만 삽입했다.
- `NTChatLogMeta`, `NTChatThread`, `NTChatMeta`, `NTBookmark`는 대상 chat에서 0개라 삽입하지 않았다.

`migration.sql` 형태:

```sql
PRAGMA cipher_default_compatibility = 3;
PRAGMA key = '<NEW_KEY>';
ATTACH DATABASE '$HOME/Desktop/kakao-db-lab/oldmac.db' AS old KEY '<OLD_KEY>';

BEGIN IMMEDIATE;
INSERT INTO main.NTChatMessage (
  chatId, logId, prevId, msgId, authorId, type, status, subType, scope, threadId,
  contentFlag, attachment, supplement, extra, message, readAt, sentAt, referer,
  revision, localFilePath
)
SELECT
  chatId, logId, prevId, msgId, authorId, type, status, subType, scope, threadId,
  contentFlag, attachment, supplement, extra, message, readAt, sentAt, referer,
  revision, localFilePath
FROM old.NTChatMessage
WHERE chatId = <TARGET_CHAT_ID>
  AND NOT EXISTS (
    SELECT 1 FROM main.NTChatMessage n
    WHERE n.chatId = old.NTChatMessage.chatId
      AND n.logId = old.NTChatMessage.logId
      AND n.msgId = old.NTChatMessage.msgId
  );
COMMIT;

PRAGMA integrity_check;
PRAGMA quick_check;
DETACH DATABASE old;
```

실행:

```bash
sqlcipher "$LAB/newmac.work.db" < "$LAB/migration.sql"
```

검증:

```sql
PRAGMA cipher_default_compatibility = 3;
PRAGMA key = '<NEW_KEY>';
SELECT COUNT(*) FROM NTChatMessage WHERE chatId=<TARGET_CHAT_ID>;
PRAGMA integrity_check;
PRAGMA quick_check;
```

이번 성공 기준:

```text
after_new_target_messages|7
after_remaining_missing_in_new|0
integrity_check=ok
quick_check=ok
```

## 12. 전체 복원 work DB 만들기

최종 성공 흐름은 작은 chat 하나가 아니라, live DB를 기준으로 보존하면서 old Mac에만 있는 대화 데이터를 전체 병합하는 방식이었다.

병합 대상:

- `NTUser`
- `NTChatRoom`
- `NTChatMessage`
- `NTChatThread`
- `NTChatMeta`
- `NTOpenLink`
- `NTTrailerTaskInfo`
- `NTEvent`
- `NTCalendar`
- `NTMultiProfile`
- `NTChatLogMeta`
- `NTBookmark`
- `NTChatBotCommandContext`
- `NTChatBotCommand`
- `NTChatLogTag`
- `NTChatLogTagRevision`
- `NTChatFolder`

병합 제외:

- `NTSetting`
- `NTChatContext`

이유: 새 Mac의 계정/동기화 상태를 old Mac 값으로 덮으면 로그인 상태나 서버 동기화 판단이 꼬일 수 있다.

실제 성공 때는 `ATTACH`로 암호화 DB 두 개를 직접 붙이는 방식에서 `database is locked`, `out of memory`가 발생했다. 그래서 old DB를 임시 평문 SQLite로 export한 뒤, 암호화된 work DB에 `INSERT OR IGNORE`로 주입했다. 임시 평문 파일은 work DB 생성 후 삭제했다.

현재 세션에서 사용한 자동화 스크립트:

```bash
export KAKAO_NEW_DB_FILENAME="<NEW_DB_FILENAME>"
export KAKAO_TARGET_CHAT_ID="<TARGET_CHAT_ID>"
python3 <WORKSPACE_DIR>/work/kakao_full_restore.py
```

이 스크립트는 GitHub에 함께 올려야 한다. 문서만 올리면 전체 복원 work DB 생성 단계는 재현할 수 없다.

성공 산출물:

```text
$HOME/Desktop/kakao-db-lab/newmac.fullrestore.work.db
$HOME/Desktop/kakao-db-lab/reports/full-restore-work-result.md
$HOME/Desktop/kakao-db-lab/reports/full-restore-work-verification.json
```

성공 검증값:

```text
target_count|<TARGET_CHAT_MESSAGE_COUNT_AFTER_TEST>
total_messages|<TOTAL_MESSAGES_AFTER_RESTORE>
total_chats|<TOTAL_CHATS_AFTER_RESTORE>
integrity_check|ok
quick_check|ok
```

테이블별 실제 병합 결과는 로컬 전용 리포트인 `$HOME/Desktop/kakao-db-lab/reports/full-restore-work-result.md`에서만 확인한다. 공개 문서에는 개인 데이터 규모를 남기지 않는다.

## 13. live DB 반영

복사본 검증이 통과했을 때만 진행한다.

```bash
osascript -e 'quit app "KakaoTalk"'
sleep 3
pkill -x KakaoTalk 2>/dev/null || true
pgrep -ax KakaoTalk || true
```

live DB와 WAL/SHM 상태 확인:

```bash
export LIVE_DB="$KAKAO_APPDATA/<NEW_SUCCESS_DB_FILENAME>"

ls -lh "$LIVE_DB"
if [ -e "$LIVE_DB-wal" ] || [ -e "$LIVE_DB-shm" ]; then
  echo "NOTICE: live DB WAL/SHM exists. Do not delete them."
  ls -lh "$LIVE_DB-wal" "$LIVE_DB-shm" 2>/dev/null || true
fi
```

이번 성공 사례에서는 `-wal`이 0B, `-shm`이 32KB로 남아 있었다. 금지 원칙에 따라 삭제하지 않고, 전체 컨테이너 백업에 포함해서 보존한 뒤 main DB만 교체했다.

전체 컨테이너 백업:

```bash
export BACKUP_DIR="$HOME/Desktop/kakao-newmac-backup/com.kakao.KakaoTalkMac.pre-full-restore.$(date +%Y%m%d-%H%M%S)"
ditto "$KAKAO_CONTAINER" "$BACKUP_DIR"
du -sh "$BACKUP_DIR"
```

live DB 단일 파일 백업 후 교체:

```bash
STAMP="$(date +%Y%m%d-%H%M%S)"
cp -p "$LIVE_DB" "$LIVE_DB.before-full-restore.$STAMP"
cp -p "$LAB/newmac.fullrestore.work.db" "$LIVE_DB"
```

live DB read-only 검증:

```bash
sqlcipher -readonly -json "$LIVE_DB" <<SQL
PRAGMA cipher_default_compatibility = 3;
PRAGMA key = '<NEW_KEY>';
SELECT 'total_messages', count(*) FROM NTChatMessage;
SELECT 'total_chats', count(*) FROM NTChatRoom;
SELECT 'target_count', count(*) FROM NTChatMessage WHERE chatId=<TARGET_CHAT_ID>;
PRAGMA integrity_check;
PRAGMA quick_check;
SQL
```

이번 최종 성공 사례:

```text
timestamp=<YYYYMMDD-HHMMSS>
full_backup=$HOME/Desktop/kakao-newmac-backup/com.kakao.KakaoTalkMac.pre-full-restore.<YYYYMMDD-HHMMSS>
db_backup=$HOME/Library/Containers/com.kakao.KakaoTalkMac/Data/Library/Application Support/com.kakao.KakaoTalkMac/<NEW_DB_FILENAME>.before-full-restore.<YYYYMMDD-HHMMSS>
work_sha256=<FULL_RESTORE_DB_SHA256>
live_sha256=<FULL_RESTORE_DB_SHA256>
total_messages|<TOTAL_MESSAGES_AFTER_RESTORE>
total_chats|<TOTAL_CHATS_AFTER_RESTORE>
target_count|<TARGET_CHAT_MESSAGE_COUNT_AFTER_TEST>
integrity_check|ok
quick_check|ok
```

## 14. UI 확인

DB 검증 후 KakaoTalk을 직접 열어 확인한다.

```bash
open -a KakaoTalk
```

확인할 것:

- 앱이 정상 실행되는지
- 대상 채팅방이 열리는지
- 이식한 과거 메시지가 보이는지
- 종료 후 재실행해도 남아 있는지
- 네트워크 동기화 후에도 유지되는지

이번 최종 확인 결과: KakaoTalk UI에서도 과거 대화내역이 정상 표시됐다.

## 15. 복구

문제가 있으면 KakaoTalk을 종료한다.

```bash
osascript -e 'quit app "KakaoTalk"'
sleep 3
pkill -x KakaoTalk 2>/dev/null || true
```

전체 컨테이너 복구:

```bash
export BACKUP_DIR="$HOME/Desktop/kakao-newmac-backup/com.kakao.KakaoTalkMac.pre-full-restore.YYYYMMDD-HHMMSS"
export KAKAO_CONTAINER="$HOME/Library/Containers/com.kakao.KakaoTalkMac"

mv "$KAKAO_CONTAINER" "$KAKAO_CONTAINER.failed.$(date +%Y%m%d-%H%M%S)"
ditto "$BACKUP_DIR" "$KAKAO_CONTAINER"
```

또는 단일 DB만 되돌릴 때:

```bash
cp -p "$LIVE_DB.before-full-restore.YYYYMMDD-HHMMSS" "$LIVE_DB"
```

## 16. 이번 성공 사례의 핵심 값

이번 실험에서 확인된 값:

- Internal Kakao userId: `<KAKAO_INTERNAL_USER_ID>`
- New Mac UUID: `<NEW_MAC_UUID>`
- Old Mac UUID: `<OLD_MAC_UUID>`
- New DB filename: `<NEW_DB_FILENAME>`
- Old DB filename: `<OLD_DB_FILENAME>`
- SQLCipher compatibility: `3`
- First target chatId: `<TARGET_CHAT_ID>`
- Small test inserted missing messages: `5`
- Small test final target messages: `7`
- Full restore work DB: `$HOME/Desktop/kakao-db-lab/newmac.fullrestore.work.db`
- Full restore final messages: `<TOTAL_MESSAGES_AFTER_RESTORE>`
- Full restore final chats: `<TOTAL_CHATS_AFTER_RESTORE>`
- Full restore SHA256: `<FULL_RESTORE_DB_SHA256>`
- Full container backup: `$HOME/Desktop/kakao-newmac-backup/com.kakao.KakaoTalkMac.pre-full-restore.<YYYYMMDD-HHMMSS>`

Do not reuse generated SQLCipher keys across machines without recalculating and verifying them.
