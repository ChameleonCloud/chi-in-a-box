# Taking backups

Take these backups before any risky change, such as an OpenStack or OS upgrade. Each step says which host to run it on.

## 1. Database

On the deploy host, from your `chi-in-a-box` checkout, take a full backup:

```shell
./cc-ansible mariadb-backup
```

The backup lands in the `mariadb_backup` docker volume on the first host in the `mariadb` group. On that host, list the backups, newest first:

```shell
sudo ls -lt /var/lib/docker/volumes/mariadb_backup/_data
```

The top `full-<date>` directory should be from today. Copy it out of the volume, replacing `<full-date>` with its name:

```shell
sudo cp -r /var/lib/docker/volumes/mariadb_backup/_data/<full-date> /root/kolla-db
sudo chmod 700 /root/kolla-db
sudo ls -al /root/kolla-db
```

You should see something like:

```
sudo ls -al /root/kolla-db
total 239216
drwx------  2 root root        54 Dec  1 15:54 .
drwx------ 21 root root      4096 Dec  1 15:54 ..
-rw-r--r--  1 root root 244946826 Dec  1 15:54 backup-full-01-12-2026-1796159849.mbs.gz
```

## 2. Kolla config

On each control node:

```shell
sudo tar -czf /root/kolla-etc.tgz /etc/kolla
sudo chmod 600 /root/kolla-etc.tgz
```

## 3. chi-in-a-box and site-config

On the deploy host, commit any pending site-config changes first, so the backup matches a known commit. Then, from the directory that contains both checkouts:

```shell
sudo tar -czf /root/ciab.tgz chi-in-a-box site-config
sudo chmod 600 /root/ciab.tgz
```

!!! warning
    `ciab.tgz` contains `site-config/vault_password` and the `passwords.yml` it decrypts, so treat it as a secret.

## 4. Copy off-host

Copy `kolla-db`, `kolla-etc.tgz` and `ciab.tgz` from `/root` on each host to another machine. Glance image data is not included. See [Glance Image Storage](../reference/glance-image-storage.md).

## Restore

* **Database:** copy `kolla-db` back into the `mariadb_backup` volume, then follow "Restoring backups > Full" in the [kolla-ansible MariaDB backup and restore guide](https://docs.openstack.org/kolla-ansible/2025.1/admin/mariadb-backup-and-restore.html#restoring-backups).
* **Kolla config:** move `/etc/kolla` aside, then run `sudo tar -xzf /root/kolla-etc.tgz -C /`.
* **chi-in-a-box and site-config:** move both directories aside, then run `sudo tar -xzf /root/ciab.tgz` from their parent directory.
