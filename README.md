iptableco
=========

A firewall for Slackware built on iptables and ip6tables. The rules live in
user-defined chains (`IPTABLECO-INPUT`, `IPTABLECO-OUTPUT`, and
`IPTABLECO-FORWARD` and `IPTABLECO-POSTROUTING` when used), so other tools
that add their own chains (Docker, LXC) are left alone.

Version 3.1 (2026-06-04).


Files
-----

| Path                                            | Role                                                     |
| ----------------------------------------------- | -------------------------------------------------------- |
| `/etc/rc.d/rc.iptableco`                        | the control script                                       |
| `/etc/iptableco/iptables.rules`                 | the rules, in `iptables-restore` format: source of truth |
| `/etc/iptableco/iptables.env`                   | per-host variables used in the rules (`${PUBIF}`, ...)   |
| `/etc/iptableco/<timestamp>-iptables-bkp.rules` | snapshots made by `backup`                               |

At `start`, the script reads `iptables.env` (every assignment is exported)
and runs the rules through `envsubst`, so `${NAME}` in `iptables.rules`
becomes the value of `NAME` from `iptables.env`. The same file feeds both
`iptables-restore` and `ip6tables-restore`; lines starting with `-4` or
`-6` apply to one family only.


Install
-------

```
# cp rc.iptableco /etc/rc.d/
# chmod +x /etc/rc.d/rc.iptableco
# /etc/rc.d/rc.iptableco install
```

`install` creates `/etc/iptableco/` with a minimal `iptables.rules` (chain
scaffolding, ACCEPT policies) and a skeleton `iptables.env`. It never
overwrites existing files unless given `--force`.

Edit `iptables.env` for the host, write the rules in `iptables.rules`, then
start the firewall at boot from `/etc/rc.d/rc.local`:

```
if [ -x /etc/rc.d/rc.iptableco ]; then
    echo "Enabling rc.iptableco firewall"
    /etc/rc.d/rc.iptableco start
fi
```


Adding or changing a rule
-------------------------

1. Snapshot the running rules:

   ```
   # /etc/rc.d/rc.iptableco backup
   ```

2. If the rule needs a new address or interface, add a variable to
   `/etc/iptableco/iptables.env`.
3. Add the rule to `/etc/iptableco/iptables.rules`, with a comment that
   names it:

   ```
   -4 -A IPTABLECO-OUTPUT -o ${PUBIF} -d ${SOMEHOST} -p tcp --dport 3000 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT -m comment --comment "my service"
   ```

   A rule with an IPv4 address must start with `-4` (and one with an IPv6
   address with `-6`): a line without either goes to both
   `iptables-restore` and `ip6tables-restore`, and the other family
   rejects the address. Every variable used must exist in
   `iptables.env`; an undefined one expands to nothing and breaks the
   line.

4. Apply:

   ```
   # /etc/rc.d/rc.iptableco restart
   ```

5. Check that it is loaded:

   ```
   # /etc/rc.d/rc.iptableco status | grep "my service"
   ```


Commands
--------

| Command             | What it does                                                                        |
| ------------------- | ----------------------------------------------------------------------------------- |
| `start`             | applies `iptables.rules` with the values of `iptables.env`                          |
| `stop`              | resets built-in policies to ACCEPT and removes only the IPTABLECO chains            |
| `restart`           | `stop`, one second, `start`                                                         |
| `status`            | lists the IPTABLECO chains with counters; `status --force` shows everything         |
| `backup`            | saves the kernel's current rules to `/etc/iptableco/<timestamp>-iptables-bkp.rules` |
| `restore <file>`    | copies `<file>` over `iptables.rules` (asks first) and restarts                     |
| `panic`             | drops all traffic except loopback and SSH from `${MAINIP}`                          |
| `flush`             | opens everything: ACCEPT policies, all user chains deleted, other tools' too        |
| `install [--force]` | creates `/etc/iptableco/` and the two skeleton files                                |
| `help`              | shows the command list                                                              |


Notes
-----

- `restart` leaves the policies at ACCEPT for about one second, between
  `stop` and `start`. If `start` fails, they stay at ACCEPT: fix the
  file and run `restart` again, so that `stop` first clears any rules
  the failed `start` had already applied.
- `restore` replaces `iptables.rules` with the backup. Make a `backup`
  first if the current `iptables.rules` should be kept.
- `flush` also deletes chains created by other tools (Docker, LXC); they
  must be recreated afterwards.


Author
------

* License: GNU/GPL v2.0
* rc.iptableco (C) 2016-present
* Author: Prof. Dr. Ruben Carlo Benante
* Contact email: rcb at beco.cc
* Creation: 2016-05-26
* v3: 2026-06-03, chain-based architecture
* v3.1: 2026-06-04, status shows FORWARD and IPv6 nat
