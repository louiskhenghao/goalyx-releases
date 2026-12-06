# Goalyx Office

> English · [中文](./office.zh.md)

**Goalyx Office** is an add-on: a 3D office in which Goalyx's sessions work at desks, with a server and data of its own. It is sold on its own, and a licence carries it or not: **Settings → Licence** lists it under **Add-ons**. Goalyx installs it, runs it beside itself on this computer, keeps it up to date and opens it from the top bar. A computer whose licence does not carry it never downloads it.

## Installing it

**Settings → Office** appears once this computer's licence carries Goalyx Office, or once Office is installed. Press **Install**. Goalyx asks the licence service for the build for this computer (macOS, or Linux on x64 or arm64) with the licence key and this computer's fingerprint, as a licence check does. It checks that the answer was signed by the licence service, that the build is for this platform and works with this Goalyx, downloads it, and checks its size and SHA-256. Only then does it unpack it into the data folder, under `office/<version>/`. When a check fails nothing is unpacked, and the card says why.

![Settings, Office: Goalyx Office not installed yet, with Run Office, its state and Install](images/settings-office.png)

## Running it

**Run Office** (on by default, the setting `office.run`) runs Office whenever Goalyx runs. Goalyx starts it on this computer only (`127.0.0.1`), on the port it had last time, else 4123, else the next free one up to 4142, and stops it when Goalyx stops; it also ends by itself if Goalyx is killed. Goalyx hands it its own address and an app token of Office's own, so Office can follow and steer goals as Goalyx lets it; the token is revoked when Office stops.

If Office stops by itself, Goalyx starts it again after 5 seconds, then after 10, and gives up after three stops in ten minutes. The card then says **Stopped**, with the reason and the last line of its log; turning **Run Office** off and on again tries once more.

The card shows Office's state, version, port and address, and the last 40 lines of its log since Goalyx last started it (`office/server.log` in the data folder; past 10 MB it moves to `server.log.1` at the next start).

## Opening it

While Office runs, an **Office** button sits beside the Inbox in the top bar. It opens Office in a new tab, at the host the page came from and Office's port: `http://127.0.0.1:4123` on this computer. **Open** on the card does the same.

While Goalyx is served on your tailnet with `tailscale serve` ([remote access](../operate/remote-access.md)), it serves Office's port there too, so the button works from your other devices on the tailnet as well; the card shows that address under **On the tailnet**. Within a minute of Goalyx no longer being served there, Office's port leaves the tailnet too; it is never there on its own. Pages opened through the cloud's web app ([Working as a team](./working-as-a-team.md)) show neither the button nor **Settings → Office**: Office is managed on its own computer.

## Updates

Goalyx asks the licence service for the newest build at each start and once a day. When there is a newer one, the card offers **Update to …**. An update is checked as an install is, then takes the place of the running version in one step: Office stops, the new version starts, and the previous one is kept beside it (older ones are deleted).

Each build names the Goalyx versions it works with. Goalyx does not start an Office that does not work with it: the card then says which Goalyx it needs.

## When the licence no longer carries it

Goalyx then installs and updates Office no more, but keeps it installed and running, with its data. The card says so. Office itself locks until the licence carries it again.

## Removing it

**Remove…** stops Office and deletes it from this computer. Its data (`office/data` in the data folder) stays for a later install, unless you tick **Remove its data too**.
