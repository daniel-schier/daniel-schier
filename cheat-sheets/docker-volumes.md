# Docker Volumes: Getting Started

> Covers volumes with **Docker Engine** on a **Linux host**. Package names use Debian/Ubuntu; adjust them for other distributions. Commands assume your user is in the `docker` group, otherwise prefix them with `sudo`.

## Description

Volumes are Docker's way to keep data outside a container's lifecycle. A container can be deleted and recreated, and its volume with the data stays. Docker manages where the data lives, so volumes are preferred over bind mounts of arbitrary host paths.

By default, volumes live on the local disk (`/var/lib/docker/volumes`). With mount options or volume plugins, a volume can also point to network storage such as NFS, SMB/CIFS or SFTP. The container just sees a normal directory.

## Install

Install Docker Engine following the [official guide for your distribution](https://docs.docker.com/engine/install/). The host then needs client tools for the storage types you want to use:

| Storage type | Host package | Command |
| --- | --- | --- |
| NFS | `nfs-common` | `sudo apt install nfs-common` |
| SMB/CIFS | `cifs-utils` | `sudo apt install cifs-utils` |
| SFTP (via rclone plugin) | `fuse3` | `sudo apt install fuse3` |

| Task | Command |
| --- | --- |
| Verify Docker | `docker version` |
| Show the storage setup and installed plugins | `docker info` |

## Getting Help

| What | Command / Link |
| --- | --- |
| Help for all volume commands | `docker volume --help` |
| Help for creating volumes | `docker volume create --help` |
| Volumes documentation | <https://docs.docker.com/engine/storage/volumes/> |
| `docker volume` CLI reference | <https://docs.docker.com/reference/cli/docker/volume/> |
| Community forum | <https://forums.docker.com> |

## Common Commands

### Basics

| Task | Command |
| --- | --- |
| Create a volume | `docker volume create mydata` |
| List volumes | `docker volume ls` |
| Show details (driver, options, mount point) | `docker volume inspect mydata` |
| Remove a volume | `docker volume rm mydata` |
| Remove unused anonymous volumes | `docker volume prune` |
| Remove **all** unused volumes | `docker volume prune -a` |

`docker volume prune -a` deletes data permanently. Check with `docker volume ls` first.

### Using volumes in containers

| Task | Command |
| --- | --- |
| Mount a volume (short syntax) | `docker run -d -v mydata:/data nginx` |
| Mount a volume (explicit syntax) | `docker run -d --mount source=mydata,target=/data nginx` |
| Mount read-only | `docker run -d -v mydata:/data:ro nginx` |
| Show which volumes a container uses | `docker inspect -f '{{ json .Mounts }}' <container>` |
| List containers using a volume | `docker ps -a --filter volume=mydata` |

If the volume does not exist, `-v` creates it on the fly. `--mount` is more explicit and is required for volume-specific options.

### Backup and restore

| Task | Command |
| --- | --- |
| Back up a volume to a tar file | `docker run --rm -v mydata:/data:ro -v "$PWD":/backup alpine tar czf /backup/mydata.tar.gz -C /data .` |
| Restore a tar file into a volume | `docker run --rm -v mydata:/data -v "$PWD":/backup alpine tar xzf /backup/mydata.tar.gz -C /data` |

Stop containers that write to the volume before backing it up.

## Network Volumes

Network volumes use either the built-in `local` driver with mount options (NFS, SMB/CIFS), or a volume plugin (SFTP and others).

| Storage | Driver | Built in |
| --- | --- | --- |
| NFS | `local` with `type=nfs` | Yes |
| SMB/CIFS | `local` with `type=cifs` | Yes |
| SFTP | `rclone` plugin | No, plugin required |
| DFS | `local` with `type=cifs`, see notes | Partly |

The mount happens when a container first uses the volume, not when it is created. A wrong option or password only shows up at `docker run`.

### NFS

| Task | Command |
| --- | --- |
| Create an NFSv4 volume | `docker volume create --driver local --opt type=nfs --opt o=addr=192.168.1.20,rw,nfsvers=4 --opt device=:/exports/data nfsdata` |
| Use it | `docker run --rm -v nfsdata:/data alpine ls /data` |

`device` is the export path on the server, prefixed with a colon. File permissions are controlled by the NFS server, so the container's user ID must match what the export allows.

### SMB/CIFS

| Task | Command |
| --- | --- |
| Create an SMB volume | `docker volume create --driver local --opt type=cifs --opt device=//192.168.1.20/share --opt o=addr=192.168.1.20,username=docker,password=secret,vers=3.0,uid=1000,gid=1000 smbdata` |
| Use it | `docker run --rm -v smbdata:/data alpine ls /data` |

`addr` is required next to `device`. `uid` and `gid` set the file owner inside the container, because `chown` does not work on SMB mounts. Add `domain=EXAMPLE` for Active Directory accounts.

> **Security:** Volume options, including the password, are stored in plain text and shown by `docker volume inspect` to anyone with access to Docker. Use a dedicated low-privilege share account. If that is not acceptable, mount the share on the host with a credentials file (`/etc/fstab`) and bind-mount the host path into the container instead.

### SFTP (rclone plugin)

Docker has no built-in SFTP support. The [rclone volume plugin](https://rclone.org/docker/) adds it, along with many other backends such as S3, WebDAV or SMB.

| Task | Command |
| --- | --- |
| Create plugin directories | `sudo mkdir -p /var/lib/docker-plugins/rclone/config /var/lib/docker-plugins/rclone/cache` |
| Install the plugin | `docker plugin install rclone/docker-volume-rclone:amd64 --alias rclone --grant-all-permissions` |
| Check the plugin | `docker plugin ls` |
| Create an SFTP volume | `docker volume create -d rclone -o type=sftp -o sftp-host=192.168.1.20 -o sftp-user=docker -o sftp-pass=<obscured> -o path=/home/docker/data sftpdata` |
| Use it | `docker run --rm -v sftpdata:/data alpine ls /data` |

rclone expects the password in obscured form, created with `rclone obscure 'yourpassword'` on any machine with rclone installed. Obscured is not encrypted, so the same security note as for SMB applies. Use the image tag matching your CPU (`amd64`, `arm64`). The older `vieux/sshfs` plugin is unmaintained.

### DFS

There is no dedicated DFS driver. The kernel's CIFS client can follow DFS referrals, so a `type=cifs` volume pointing to a DFS namespace path may work, but this is not documented by Docker. Requirements and options:

| Approach | Notes |
| --- | --- |
| DFS path with `type=cifs` | Requires `cifs-utils` on the host, so the kernel can resolve the referral targets. Kerberos authentication adds further setup. Test before relying on it |
| Point to the target share directly | Use the server and share the DFS link resolves to. Most reliable, but bypasses DFS failover |
| Mount on the host, bind-mount into the container | Mount the DFS path with `mount.cifs` or `/etc/fstab` and use `-v /mnt/dfs/share:/data`. Full `mount.cifs` feature set, including credentials files |

## Next Steps

Define volumes in Docker Compose so the configuration lives in the repo:

```yaml
services:
  app:
    image: nginx
    volumes:
      - smbdata:/data

volumes:
  smbdata:
    driver: local
    driver_opts:
      type: cifs
      device: //192.168.1.20/share
      o: addr=192.168.1.20,username=docker,password=${SMB_PASSWORD},vers=3.0,uid=1000,gid=1000
```

The password comes from an environment variable or a `.env` file, so it is not committed to git. It still ends up in the volume options on the host.

Volume options are fixed at creation. To change them, remove the volume (`docker volume rm`) and create it again. For network volumes, this only removes Docker's reference, not the data on the server.

## Links / References

| Resource | Link |
| --- | --- |
| Volumes documentation | <https://docs.docker.com/engine/storage/volumes/> |
| `docker volume` CLI reference | <https://docs.docker.com/reference/cli/docker/volume/> |
| Volumes in Docker Compose | <https://docs.docker.com/reference/compose-file/volumes/> |
| Docker Engine plugins | <https://docs.docker.com/engine/extend/> |
| rclone volume plugin | <https://rclone.org/docker/> |
| `mount.cifs` options | <https://www.man7.org/linux/man-pages/man8/mount.cifs.8.html> |
| `nfs` mount options | <https://www.man7.org/linux/man-pages/man5/nfs.5.html> |
