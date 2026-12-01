# Upgrading from 2025.1 to 2026.1

This guide upgrades a site from OpenStack 2025.1 to OpenStack 2026.1. Both releases run on Ubuntu 24.04, so there is no OS upgrade. 2025.1 to 2026.1 is a supported skip-level (SLURP) upgrade, done in one step.

Three changes must be finished on 2025.1 first, because 2026.1 can't do them: the move to Ironic's built-in inspection, the switch to ProxySQL, and replacing old keystone password hashes. Do the pre-work first.

## Pre-Work

### Ensure the site is running the latest 2025.1 codebase

* Site-config: remove anything that pins the deployed version of OpenStack code, for example `openstack_release`, `openstack_tag`, any `<service>_tag` or `<service>_image` override, and any `<service>_dev_mode` with its `<service>_git_repository` and `<service>_source_version`. Keep `rabbitmq_image` for now; it is removed [below](#remove-the-rabbitmq-image-override).
* Ensure chi-in-a-box is clean and up to date:

```shell
cd chi-in-a-box
git fetch
git checkout chameleoncloud/2025.1
git reset --hard origin/chameleoncloud/2025.1
git submodule update --init --recursive
rm -rf venv/
./cc-ansible install_deps
```

* Prepare for ProxySQL. The latest 2025.1 switches database access from HAProxy to ProxySQL on the next deploy, and ProxySQL rejects passwords that start with `*`. Check `passwords.yml` for database passwords starting with `*`, empty them with `./cc-ansible edit_passwords`, then generate those and any new passwords:

```shell
./cc-ansible update_passwords
```

* Ensure containers are clean and up to date. This deploy also switches the site to ProxySQL:

```shell
./cc-ansible pull
./cc-ansible genconfig
./cc-ansible deploy
```

* Run `docker ps` and check that all containers are running tag `2025.1-ubuntu-noble`.

### Move to Ironic's built-in inspection

Ironic 2026.1 removes the `inspector` inspect interface. If `inspector` is still listed in `enabled_inspect_interfaces`, Ironic won't start. Every node has to move to the `agent` inspect interface while both are still available.

!!! todo
    The step-by-step guide for this migration isn't written yet (tracker `ost-rsh`).

When it's done, no node should use the old interface:

```shell
openstack baremetal node list --fields name inspect_interface -f value | grep -v ' agent$'
```

This should print nothing.

### Finish the switch to ProxySQL

1. On each MariaDB host, remove `mariadb_clustercheck`, which ProxySQL replaces:

    ```shell
    sudo systemctl disable --now kolla-mariadb_clustercheck-container.service
    sudo docker rm mariadb_clustercheck
    sudo rm /etc/systemd/system/kolla-mariadb_clustercheck-container.service
    sudo systemctl daemon-reload
    ```

2. Re-run post-deploy, so hammers and usage reporting log in through ProxySQL:

    ```shell
    ./cc-ansible post-deploy
    ```

3. Check that hammers can reach the database. On the hammers host, take `host` and `password` from `sudo cat /etc/hammers/my.cnf`, then:

    ```shell
    sudo docker exec -it mariadb mariadb --skip-ssl-verify-server-cert -u cc_hammers -h <host> -p -e 'SELECT CURRENT_USER();'
    ```

    This should print `cc_hammers@%`.

### Replace sha512 keystone password hashes

Keystone 2026.1 can't verify passwords hashed with sha512_crypt, which old clouds may still have. The deploy above re-sets the kolla service users' passwords, so keystone re-hashes them. For the rest, run:

```shell
./cc-ansible --playbook playbooks/db_fixes/keystone_sha512_passwords.yml
```

It re-sets `admin`, `heat_domain_admin` and `instance_metrics_writer`, and lists any other users that still have a sha512_crypt password. Disable those that are no longer used (`openstack user set --disable <user>`), and re-set the password of any that are.

### Remove the RabbitMQ image override

2025.1 sites set `rabbitmq_image: ghcr.io/chameleoncloud/kolla/rabbitmq-4-1` and kept it through the 2025.1 upgrade. 2026.1 ships RabbitMQ 4.2, and upgrading from 4.1 to 4.2 is supported. Delete the `rabbitmq_image` line from `defaults.yml`.

### Backup!

Back up the database, `/etc/kolla`, chi-in-a-box and site-config by following [Taking backups](backups.md) with `REL=2025.1`, and copy the files off the host.

## OpenStack 2025.1 -> 2026.1

### Update chi-in-a-box

```shell
git fetch
git checkout chameleoncloud/2026.1
git pull --ff-only
rm -rf venv
git submodule update --init --recursive
./cc-ansible install_deps
```

### Update site-config

#### Update inventory

kolla-ansible 2026.1 renames some groups (for example `kolla-logs` is now `kolla_logs`, and `kolla-toolbox` is now `kolla_toolbox`) and removes others (`influxdb`, `telegraf`, `venus`).

1. After making a backup, copy the new kolla inventory:

    ```shell
    cp chi-in-a-box/site-config.example/inventory/50-kolla-hosts \
      $SITE_CONFIG/inventory/
    ```

2. Diff your `10-base-hosts` and `80-chi-hosts` against `chi-in-a-box/site-config.example/inventory/`, and carry over any host customizations.

#### Remove settings 2026.1 no longer uses

Remove these from `defaults.yml` if present:

* `enable_ironic_inspector`, `ironic_inspector_standalone`: ironic-inspector is gone.
* `identity_provider_key`: keystone now reads the identity provider's settings from its discovery URL. Also remove any `node_custom_config/keystone/federation/` directory from site-config.
* `horizon_redirect_root`
* `enable_proxysql`: ProxySQL is required on 2026.1.

#### Update passwords

```shell
./cc-ansible update_passwords
```

This adds the passwords 2026.1 needs, such as `ironic_pxe_root_password_salt` and `tempest_account_password`.

### Perform the upgrade

1. Verify the above steps: `./cc-ansible prechecks`
2. Re-bootstrap with newer dependencies: `./cc-ansible bootstrap-servers`
3. Ensure all containers can be pulled: `./cc-ansible pull`
4. Ensure all config can be generated: `./cc-ansible genconfig`
5. Upgrade: `./cc-ansible upgrade`
6. Run post-deploy: `./cc-ansible post-deploy`

### Verification

* All containers are tagged `2026.1-ubuntu-noble`, except containers that 2026.1 no longer manages. If a container is still on a 2025.1 image, check site-config for a leftover `<service>_tag` override.
* RabbitMQ runs 4.2: `docker exec rabbitmq rabbitmqctl version`
* Remove the containers 2026.1 no longer manages: `ironic_inspector` and `ironic_dnsmasq`. Their kolla systemd units restart them, so stop the units rather than the containers:

    ```shell
    for c in ironic_inspector ironic_dnsmasq; do
      systemctl disable --now kolla-$c-container.service
      rm -f /etc/systemd/system/kolla-$c-container.service
      docker rm -f $c
    done
    systemctl daemon-reload
    ```
