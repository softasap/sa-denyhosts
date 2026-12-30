sa-denyhosts
============

> ## ⛔ DISCONTINUED / OBSOLETE — do not use (2026-12-30)
>
> This role is considered **discontinued by the owner** and is kept for
> reference only. **Denyhosts is no longer packaged on any platform this
> queue supports** — re-verified with live probes on 2026-12-30:
>
> | Platform | Probe | Result |
> |---|---|---|
> | EPEL 9 | primary index `006c17b4…-primary.xml.xz` (56 MB XML, built 2026-12-30) | **0** denyhosts packages (index sanity: fail2ban/htop present) |
> | Debian trixie | packages.debian.org/trixie/denyhosts | **"No such package."** (soft-404 stub) |
> | Debian bookworm | packages.debian.org/bookworm/denyhosts | **"No such package."** |
> | Ubuntu noble | packages.ubuntu.com/noble/denyhosts | **"No such package."** |
> | Ubuntu jammy | packages.ubuntu.com/jammy/denyhosts | **"No such package."** |
> | PyPI | pypi.org/pypi/denyhosts/json | legacy **2.6 only** — **no 3.x on PyPI** |
>
> Two honest paths forward — **an owner decision, deliberately not made
> here**:
>
> **(a) Revival via the denyhosts 3.x python3 rewrite** — exists only as
> [denyhosts/denyhosts](https://github.com/denyhosts/denyhosts) prerelease
> tags **v3.0 (2015-06) / v3.1 (2015-12)**; never published to PyPI (2.6
> is the only release there) and its last stable release remains v2.10
> (2015-02). A pip/GitHub install plus a role-shipped systemd unit is a
> from-source redesign reserved for the owner. *(Correction to the
> 2026-12-27 analysis: 3.x is **not** on PyPI.)*
>
> **(b) Supersede with fail2ban** — this README's own recommendation (see
> below). The corresponding softasap role
> [sa-fail2ban](https://github.com/softasap/sa-fail2ban) exists upstream
> (not present in this workspace checkout; last upstream push 2017).
>
>
> Everything below is the legacy README, kept unchanged for reference.

[![Build Status](https://travis-ci.org/softasap/sa-denyhosts.svg?branch=master)](https://travis-ci.org/softasap/sa-denyhosts)

Important: is is recommended to consider fail2ban utility alternative. Use denyhosts only if you really need it. Take a look on sa-box-bootstrap for example of usage.

One of the reasons: for example, in 14.04 LTS package is no longer maintained

```
apt-get install denyhosts
Reading package lists... Done
Building dependency tree       
Reading state information... Done
E: Unable to locate package denyhosts

Apparently it has been deleted, according to launchpad.
```

DenyHosts is a python program that automatically blocks SSH attacks by adding entries to /etc/hosts.deny. DenyHosts might also inform Linux administrators about offending hosts, attacked users and suspicious logins.


Example of use: check box-example

Simple:

```YAML


     - {
         role: "sa-denyhosts"
       }

```


Advanced:

```YAML

my_whitelisted_boxes:
  - "sshd:	192.168.0.10"
  - "sshd:	192.168.0."
  - "sshd:	192.168.0.0/255.255.255.0"

```

```YAML


     - {
         role: "sa-denyhosts",
         deploy_whitelisted_hosts: "{{my_whitelisted_boxes}}"
       }

```


Copyright and license
---------------------


Code licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) or the [MIT License] (http://opensource.org/licenses/MIT).

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)
