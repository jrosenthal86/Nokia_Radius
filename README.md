# Nokia SR OS AAA Lab — RADIUS Authentication, Authorization & Accounting

A containerlab lab that stands up **FreeRADIUS** in front of two **Nokia SR‑SIM**
routers (SR OS Release 26, model‑driven mode) and uses it for full **AAA**:

- **Authentication** — who you are (username/password checked by RADIUS).
- **Authorization** — what you're allowed to do (a Nokia *Timetra‑Profile* VSA
  returned by RADIUS maps you to a local command‑authorization profile).
- **Accounting** — a record of what happened (login/logout and per‑command
  records shipped to RADIUS and written to detail logs).

> **Note:** this lab implements **RADIUS**, not TACACS+. (SR OS supports TACACS+
> under `.../remote-servers tacplus` with the same overall flow if you ever want
> to convert it.) The AAA config on the routers is applied automatically at deploy
> time from a partial startup-config — see **§5.5**.

---

## 1. Topology

```
                         net3  (mgmt 172.20.100.0/24)
   ┌────────────────────────┬───────────────────────────┬───────────────┐
   │                        │                           │               │
┌──┴───────────┐   ┌────────┴────────┐         ┌────────┴────────┐   (docker
│  freeradius  │   │      sr1        │         │      e2n        │    bridge)
│ .100         │   │  7750 SR‑1      │         │  7250 IXR‑e2n   │
│ FreeRADIUS   │   │  .3             │         │  .2             │
│ 1812/1813 udp│   │  NAS (RADIUS    │         │  NAS (RADIUS    │
│              │   │  client)        │         │  client)        │
└──────────────┘   └─────────────────┘         └─────────────────┘
```

| Node         | Kind          | Role                 | Mgmt IP         |
|--------------|---------------|----------------------|-----------------|
| `freeradius` | linux         | RADIUS server        | 172.20.100.100  |
| `sr1`        | nokia_srsim   | Router / RADIUS NAS  | 172.20.100.3    |
| `e2n`        | nokia_srsim   | Router / RADIUS NAS  | 172.20.100.2    |

- Both routers reach the RADIUS server over the **management** network; the
  Access‑Request/Accounting packets egress the mgmt port. No `router-instance`
  is needed on R26 — the AAA client uses the management route automatically.
- Local admin (`admin` / `NokiaSros1!`) always works as a fallback (see §5.4).

---

## 2. Files in this lab

```
Nokia_Radius/
├── topo.clab.yml               # containerlab topology (2 routers + freeradius)
├── radius-aaa.partial.txt     # SR OS AAA partial startup-config, auto-loaded on both routers (§5.5)
├── license.txt                # Nokia SR‑SIM license (must match the image version!)
├── README.md                  # this file
└── freeradius/
    ├── clients.conf           # which NAS devices may talk to the server + shared secret
    └── users                  # the user database + returned Nokia VSAs
```

The Nokia **dictionary** is *not* shipped here — the stock `freeradius-server`
image already includes the Timetra VSAs (enterprise **6527**, vendor
`Alcatel-Lucent-Service-Router`) in `/usr/share/freeradius/dictionary.alcatel.sr`,
which the default dictionary auto‑includes. Nothing to hand‑write.

### 2.1 `topo.clab.yml`

```yaml
name: "Nokia_Radius"
prefix: ""

mgmt:
  network: net3
  ipv4-subnet: 172.20.100.0/24

topology:
  kinds:
   nokia_srsim:
    license: license.txt
    image: localhost/nokia/srsim:26.3.R1     # image release must match license.txt
   linux:
    image: ghcr.io/mfzhsn/network-multitool-sshd:0.0.2

  nodes:
    e2n:
      kind: nokia_srsim
      type: ixr-e2n
      mgmt-ipv4: 172.20.100.2
      startup-config: radius-aaa.partial.txt   # AAA config auto-loaded at deploy (§5.5)
    sr1:
      kind: nokia_srsim
      type: sr-1
      mgmt-ipv4: 172.20.100.3
      startup-config: radius-aaa.partial.txt   # same partial config on both routers

    freeradius:
      kind: linux
      image: freeradius/freeradius-server:latest
      mgmt-ipv4: 172.20.100.100
      binds:
        - freeradius/clients.conf:/etc/raddb/clients.conf
        - freeradius/users:/etc/raddb/mods-config/files/authorize
      cmd: -X                                # -X = foreground debug (watch with docker logs)
```

### 2.2 `freeradius/clients.conf`

Declares which devices are trusted RADIUS clients (NAS) and the shared secret.
The whole mgmt subnet is allowed so both routers match.

```
client clab-lab {
    ipaddr  = 172.20.100.0/24
    secret  = clab-secret
    require_message_authenticator = no
    nas_type = other
}
```

### 2.3 `freeradius/users`

The user database. Each user returns two Nokia VSAs on success:

- `Timetra-Access = console` → grants CLI access class (see the ssh‑cli note in §5.2).
- `Timetra-Profile = "<name>"` → the **local** command‑authorization profile to apply.

```
readonly    Cleartext-Password := "readonly123"
            Timetra-Access = console,
            Timetra-Profile = "read-only"

readwrite   Cleartext-Password := "readwrite123"
            Timetra-Access = console,
            Timetra-Profile = "read-write"

svcadmin    Cleartext-Password := "svcadmin123"
            Timetra-Access = console,
            Timetra-Profile = "service-config"
```

> After editing `users`, reload the server so it re‑reads the file:
> `docker restart freeradius` (or `docker kill -s HUP freeradius`).

---

## 3. The Nokia (Timetra) VSAs

RADIUS carries vendor‑specific attributes (VSAs). Nokia's are enterprise **6527**:

| VSA                     | # | Meaning                                                        |
|-------------------------|---|----------------------------------------------------------------|
| `Timetra-Access`        | 1 | Access class bitmask: `ftp`=1, `console`=2, `both`=3           |
| `Timetra-Profile`       | 4 | Name of a **local** profile to apply for command authorization |
| `Timetra-Default-Action`| 5 | `permit-all`=1, `deny-all`=2, `none`=3 (alternative to Profile)|
| `Timetra-Cmd`           | 6 | Command string (used in command **accounting** records)        |
| `Timetra-Action`        | 7 | `permit`=1 / `deny`=2                                           |

This lab uses the **profile‑reference model**: RADIUS just names a profile
(`read-only` / `read-write` / `service-config`) that is defined locally on each
router. This is robust and keeps the authorization policy on the device.

---

## 4. Users and what they can do

| User        | Password      | Profile          | Capability                                               |
|-------------|---------------|------------------|----------------------------------------------------------|
| `admin`     | `NokiaSros1!` | (local) administrative | Full access — **local fallback**, not in RADIUS    |
| `readonly`  | `readonly123` | `read-only`      | `show` / `state` / `info` / `ping` / `traceroute` only   |
| `readwrite` | `readwrite123`| `read-write`     | Everything except `admin system security` / `admin reboot` |
| `svcadmin`  | `svcadmin123` | `service-config` | `show` + only `configure service …` (no other config)    |

---

## 5. SR OS configuration (applied to **both** `sr1` and `e2n`)

All of the following lives under `/configure system security`. You don't apply it
by hand — it is loaded automatically from `radius-aaa.partial.txt` at deploy time
(**§5.5**). This section explains each piece.

### 5.1 Command‑authorization profiles

Only `administrative` and `default` are **built‑in** — `read-only`,
`read-write`, and `service-config` are created by this lab.

**`read-only`** — deny everything, then permit the read/monitoring commands and
the session basics needed to have a usable CLI:

```
/configure system security aaa local-profiles profile "read-only" default-action deny-all
    entry 10  match "show"        action permit
    entry 20  match "state"       action permit
    entry 30  match "info"        action permit
    entry 40  match "ping"        action permit
    entry 50  match "traceroute"  action permit
    entry 60  match "exec"        action permit
    entry 70  match "exit"        action permit
    entry 80  match "help"        action permit
    entry 90  match "logout"      action permit
    entry 100 match "password"    action permit
    entry 110 match "enable"      action permit
    entry 120 match "environment" action permit
```

**`read-write`** — permit everything, deny a couple of dangerous commands:

```
/configure system security aaa local-profiles profile "read-write" default-action permit-all
    entry 10  match "admin system security" action deny
    entry 20  match "admin reboot"          action deny
```

**`service-config`** — the interesting one: **only** the service tree is
editable. See §7 for *why* the mode‑entry permits are required.

```
/configure system security aaa local-profiles profile "service-config" default-action deny-all
    entry 10  match "show"              action permit
    entry 20  match "state"             action permit
    entry 30  match "info"              action permit
    entry 40  match "exec"              action permit
    entry 50  match "exit"              action permit
    entry 60  match "help"              action permit
    entry 70  match "logout"            action permit
    entry 80  match "password"          action permit
    entry 90  match "enable"            action permit
    entry 100 match "environment"       action permit
    entry 110 match "ping"              action permit
    entry 120 match "traceroute"        action permit
    entry 130 match "commit"            action permit
    entry 140 match "discard"           action permit
    entry 150 match "quit-config"       action permit
    entry 154 match "configure global"     action permit   # <- lets the user ENTER config mode
    entry 156 match "configure private"    action permit
    entry 158 match "configure exclusive"  action permit
    entry 159 match "configure read-only"  action permit
    entry 160 match "configure service"    action permit   # <- the only editable subtree
    entry 900 match "configure"            action deny     # <- blocks system/router/port/qos/...
```

**How matching works:** entries are scanned in ascending number order; the
**first prefix match wins**. Commands are authorized by their **absolute** path
(`configure service …` vs `configure system …`) even when typed relative to the
`[gl:/configure]` context. `default-action` decides anything that matches nothing.

### 5.2 RADIUS default user‑template (**required for SSH login**)

RADIUS users are *not* defined locally, so their access class comes from a
default user‑template. On R26 the model separates **`console`** (physical
console port) from **`ssh-cli`** (SSH CLI) — `Timetra-Access = console` alone is
**not** enough to open an SSH shell. Without this template you get
`shell request failed on channel 0` even though authentication succeeds.

```
/configure system security aaa user-template "radius-default"
    access console  true
    access ssh-cli  true
    profile "default"          # baseline; the returned Timetra-Profile overrides it per user
```

### 5.3 RADIUS server, authorization, and accounting

```
/configure system security aaa remote-servers radius
    admin-state enable
    authorization true                 # honor the returned Timetra-Profile VSA
    use-default-template true           # apply the radius-default template above
    port 1812                           # auth/authz port
    accounting true                     # send accounting records
    accounting-port 1813                # accounting port
    server 1 address 172.20.100.100
    server 1 secret "clab-secret"       # stored hashed (hash2) after commit
```

### 5.4 Authentication order (local fallback — do not skip)

```
/configure system security user-params authentication-order order [ radius local ]
```

- RADIUS is tried first; if it **rejects** an unknown user (e.g. `admin`) or is
  **unreachable**, SR OS falls through to **local** auth. That's why
  `admin` / `NokiaSros1!` always works and you can't get locked out.

Persist with `admin save` after committing.

### 5.5 Persistence — the partial startup-config

So you never have to re-apply the AAA config, all of §5.1–§5.4 is stored in
**`radius-aaa.partial.txt`** and attached to both routers via `startup-config:`
in the topology. containerlab detects it as a *partial* config (the filename
contains `.partial`) and merges it on top of the default SR OS config every time
the lab is deployed — so the config is present on a fresh boot with **zero manual
steps**.

Key points:

- **Format:** MD-CLI, hierarchical `configure { … }` syntax. No `commit` or config
  mode-entry is needed inside the file — containerlab wraps the lines in an
  `edit-config` / `commit` for you.
- **Portable secret:** the RADIUS `secret` is written in **plaintext**
  (`"clab-secret"`) in the file, not the `hash2` value from a live node. The
  hash2 form is tied to a node's system key and would not load on a fresh node;
  plaintext is re-hashed on commit, so it works everywhere.
- **Built-ins excluded:** only the lab's own objects are in the file
  (`read-only`, `read-write`, `service-config`, the `radius-default`
  user-template, the RADIUS server, and the authentication-order). The built-in
  `administrative` / `default` profiles and the default `admin` user are left to
  SR OS / containerlab defaults.
- **On deploy** containerlab also runs "save running configuration", so the merged
  config additionally survives an in-place node reboot (`docker restart <node>`),
  not just a full redeploy.

To change the baked-in AAA policy, edit `radius-aaa.partial.txt` and redeploy
(`containerlab destroy` + `deploy`). Editing live on a node with `configure` +
`commit` only lasts until the next `destroy`.

---

## 6. How the flow works end to end

### 6.1 Authentication + authorization (login)

```
1. ssh readonly@172.20.100.3
2. sr1 -> freeradius:1812   Access-Request  (User-Name=readonly, User-Password=…)
3. freeradius               matches users file -> Access-Accept
                            + Timetra-Access = console
                            + Timetra-Profile = "read-only"
4. sr1  uses radius-default template (console+ssh-cli) to open the CLI,
        then applies the "read-only" local profile to every command typed.
```

Observed on the server (`docker logs freeradius`):

```
(5) Received Access-Request Id 6 from 172.20.100.3 to 172.20.100.100:1812
(5)   User-Name = "readonly"
(5) files: users: Matched entry readonly
(5) Sent Access-Accept Id 6 from 172.20.100.100:1812 to 172.20.100.3
(5)   Timetra-Access = console
(5)   Timetra-Profile = "read-only"
```

### 6.2 Accounting

With `accounting true`, SR OS sends **Accounting-Request** packets to port
**1813**: a `Start` at login, a `Stop` at logout, and **per‑command** records
(each carries `Timetra-Cmd`). FreeRADIUS replies `Accounting-Response` and
persists them to a per‑NAS detail file.

Server log:

```
Received Accounting-Request from 172.20.100.3:… to …:1813
  Acct-Status-Type = Start
Sent Accounting-Response …
```

Persisted detail file `/var/log/freeradius/radacct/172.20.100.3/detail-YYYYMMDD`:

```
Wed Jul  1 13:43:06 2026
    Acct-Status-Type = Stop
    NAS-IP-Address = 172.20.100.3
    User-Name = "admin"
    Acct-Session-Id = "00007fd2af8a70c0134258"
    Calling-Station-Id = "172.20.100.1"
    Timetra-Cmd = "commit"
    Event-Timestamp = "Jul  1 2026 13:43:06 UTC"
```

> RADIUS accounting on SR OS has no `record-type` knob (that's a TACACS+
> option). It records login/logout plus command activity as shown above.

---

## 7. Why `service-config` needs the "mode‑entry" permits

This is the non‑obvious part. Entering configuration mode is *itself* a
command that gets authorized. A naive profile of "permit `configure service`,
deny `configure`" **locks the user out of config mode entirely**, because typing
`configure global` matches the catch‑all `deny "configure"`:

```
A:svcadmin@sr1# configure global
MINOR: MGMT_CORE #2020: Permission denied - unauthorized use of 'configure'
```

The fix is to explicitly **permit the mode‑entry commands**
(`configure global`, `configure private`, `configure exclusive`,
`configure read-only`) *before* the catch‑all deny. Those tokens only open a
candidate datastore; the actual config edits are still authorized by their full
path, so `configure system …` still hits the deny.

---

## 8. Expected functionality (validated)

### `readonly` — read allowed, config denied
```
A:readonly@sr1# show version
TiMOS-B-26.3.R1 both/x86_64 Nokia 7750 SR-1 …            <- allowed
A:readonly@sr1# configure global
MINOR: MGMT_CORE #2020: Permission denied - unauthorized use of 'configure'   <- denied
```

### `readwrite` — full config
```
A:readwrite@sr1# configure global
[gl:/configure]                                          <- allowed
A:readwrite@sr1# /configure system name "sr1"           <- allowed
```

### `svcadmin` — services only
```
A:svcadmin@sr1# configure global
[gl:/configure]                                          <- allowed (mode entry)
A:svcadmin@sr1# /configure service customer "100" description "x"
*[gl:/configure]                                         <- allowed
A:svcadmin@sr1# commit                                   <- allowed
A:svcadmin@sr1# /configure system name "hacked"
MINOR: … Permission denied - unauthorized use of 'system'    <- denied
A:svcadmin@sr1# /configure port 1/1/1 admin-state enable
MINOR: … Permission denied - unauthorized use of 'port'      <- denied
```

### `admin` — local fallback still works even with RADIUS reachable
```
ssh admin@172.20.100.3      # RADIUS rejects unknown 'admin' -> falls to local -> OK
```

---

## 9. Operating the lab

### Deploy
```bash
cd labs/Nokia_Radius
containerlab deploy -t topo.clab.yml     # no sudo needed (user in clab_admins/clab_api/docker)
```
SR‑SIM takes a few minutes to boot; the postdeploy `port 830` health‑check
timeout during deploy is normal (NETCONF just isn't up yet).

### Watch the AAA exchange live
```bash
docker logs -f freeradius
```

### Quick verification
```bash
# should see Access-Accept with the right Timetra-Profile, and a usable CLI
ssh readonly@172.20.100.3      # show works, configure denied
ssh readwrite@172.20.100.3     # configure works
ssh svcadmin@172.20.100.3      # only configure service works
```

### Inspect accounting records
```bash
docker exec freeradius sh -c 'cat /var/log/freeradius/radacct/172.20.100.3/detail-*'
```

### Teardown
```bash
containerlab destroy -t topo.clab.yml
```

---# Nokia_Radius
