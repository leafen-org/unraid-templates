# Leafen for Unraid

The official Unraid Community Applications template for
[Leafen](https://github.com/leafen-org/leafen): pages, databases and a wiki
in one container with one data folder.

## Install

1. In Unraid, open **Apps**, search for **Leafen** and press **Install**.
2. Keep the defaults, or change the port or the appdata folder:
   - **WebUI**: port `8090`.
   - **Data**: `/mnt/user/appdata/leafen`, mounted at `/data`. Everything
     Leafen keeps is here.
   - **Backups** (optional): `/mnt/user/appdata/leafen-backups`, mounted at
     `/backups`.
   - **Extra Parameters**: `--user 99:100`. Keep it: Leafen's image runs as
     a non-root user (uid 65532), and with this it runs as `nobody:users`
     instead, the owner Unraid gives appdata folders. Without it the
     container stops at once with `permission denied`.
3. Press **Apply**.

## First run

Open the WebUI (`http://<your server>:8090/`) from a computer on your
network and enter a name: you become the first administrator. Keep port 8090
off the internet until you have done this.

If the page asks for the setup link instead, open the **Docker** tab, click
Leafen's icon and choose **Logs**: the line after "Open the Leafen first-run
setup URL in a browser" is the link. Replace `127.0.0.1` in it with your
server's address. From Unraid's terminal,
`docker exec Leafen leafen setup link` prints it again.

## Updates

Leafen's releases come as the `latest` tag, so Unraid shows **update ready**
on the Docker tab when one is out; apply it as for any container. Your data
carries over.

## Backups

Unraid's appdata backup covers `/mnt/user/appdata/leafen` while the container
is stopped. Leafen can also back itself up while it runs: in **Settings →
Server → Backups**, choose a folder and give `/backups`, or a WebDAV server or
S3-compatible storage. See [Backups](https://github.com/leafen-org/leafen/blob/main/docs/guide/backups.md).

## Reaching it from outside

Nothing opens to the internet by itself. To use Leafen from phones or other
places, choose a way in **Settings → Server → Access from outside**:
Tailscale, your own domain, or a temporary link. If you already run a reverse
proxy (SWAG, Nginx Proxy Manager and the like), point it at port 8090 and put
its `https://` address in the template's **Public URL**
(`LEAFEN_PUBLIC_URL`). See
[Outside address](https://github.com/leafen-org/leafen/blob/main/docs/guide/outside-address.md).

## Commands

The image has no shell, so Unraid's **Console** doesn't open for it. Leafen's
own commands run from Unraid's terminal:

```sh
docker exec Leafen leafen <command>
```

## Help

Open an issue at
[github.com/leafen-org/leafen/issues](https://github.com/leafen-org/leafen/issues).
The rest of Leafen's documentation is in its
[repository](https://github.com/leafen-org/leafen).
