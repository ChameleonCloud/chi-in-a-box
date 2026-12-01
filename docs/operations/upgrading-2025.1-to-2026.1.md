# Upgrading from 2025.1 to 2026.1

This guide upgrades a site from OpenStack 2025.1 to OpenStack 2026.1. Both releases run on Ubuntu 24.04, so there is no OS upgrade. 2025.1 to 2026.1 is a supported skip-level (SLURP) upgrade, done in one step.

Do the pre-work on 2025.1 first. Moving Ironic nodes to the built-in inspection can only be done there, because 2026.1 removes the old interface. The pre-work also switches database access to ProxySQL, which the latest 2025.1 does on its next deploy, and replaces old keystone password hashes.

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

### Migrate to ProxySQL for DB connections

2025.1 introdced ProxySQL to replace HAProxy in front of the DB. Any services which access the DB directly, or via HAProxy, will now need to authenticate to ProxySQL first. We have disabled this by default in 2025.1, but it is required in 2026.1.
The following steps ensure this works for chi-in-a-box packaged items.

#### Ensure that passwords.yml doesn't store pre-hashed db passwords, since ProxySQL can't use them.
1. Run `./cc-ansible view_passwords`, and note any that start with `*`. There may not be any!
2. Regenerate these by running `./cc-ansible edit_passwords`, and deleting the value (after the `:`) for one from step 1.
3. Add any missing passwords by running `./cc-ansible update_passwords`

#### Enable and deploy ProxySQL

1. In your site config's defaults.yml, set `enable_proxysql: true`
2. Template the new config: `./cc-ansible genconfig`. You will see the DB connection strings change for all services, as well as the new proxysql config be generated.
3. Deploy to restart containers with the new config: `./cc-ansible deploy`
4. Run post-deploy to switch hammers, usage reporting, and so on to proxysql too: `./cc-ansible post-deploy`


### Move to Ironic's built-in inspection

Ironic has deprecated the separate "ironic-inspector" service, and migrated that functionality into ironic-conductor. In 2026.1, the deprecated methods are fully removed, and if nodes still reference them, Ironic will fail to start. Therefore, the migration must be completed prior to upgrading from 2025.1 to 2026.1

This requires ensuring that Ironic's `enabled_inspect_interfaces` includes `agent`, that every node is set to use `agent` instead of `inspector`, and that new enough IPA ramdisk is specified, in order to use the new API.

Procedure:

1. Ensure that an up-to-date IPA kernel and ramdisk is configured.
   
   Running `./cc-ansible post-deploy` will have created glance images for our current supported IPA iamges. Run the following commands to get the image UUIDs.
   
   ```shell
   openstack image show v1.0_ipa-debian12-2025.1-chi-amd64.kernel -c uuid -f value
   openstack image show v1.0_ipa-debian12-2025.1-chi-amd64.initramfs -c uuid -f value
   ```

   In defaults.yml, ensure that `ironic_deploy_kernel` is set to the kernel uuid, and `ironic_deploy_ramdisk` is set to the ramdisk uuid, then run `./cc-ansible deploy --tags ironic`.
   
   Also check if any nodes have this value overridden, via `openstack baremetal node list --fields uuid name driver_info`.
   If any nodes set `deploy_kernel` or `deploy_ramdisk`, either unset them, or update the values to the new images. ARM64 images are also available if necessary.


2. Check that the `agent` inspect interface is enabled:

    ```shell
    openstack baremetal driver show ipmi -f value -c enabled_inspect_interfaces
    ```

    The output should include `agent`.

3. Switch each node from `inspector` to `agent`. By default, ironic will not allow changing this setting on active nodes. To work around this, we will need to toggle each node into maintenance, make the change, and then unset maintenance.

    First, mark note every node that's already in maintenance, to avoid unsetting them later.
    `openstack baremetal node list --maintenance`
    These can be updated directly by running `openstack baremetal node set --inspect-interface agent <node_uuid>` on each one.

    Then, list all nodes not in maintenance: `openstack baremetal node list --no-maintenance`. For each one, run:

    ```shell
    openstack baremetal node maintenance set <node_uuid>
    openstack baremetal node set --inspect-interface agent <node_uuid>
    openstack baremetal node maintenance unset <node_uuid>
    ```

    Verify: Run `openstack baremetal node list --fields uuid name inspect_interface`. Every node should set `agent` and not `inspector`.


### Replace sha512 keystone password hashes

Old clouds may still have keystone passwords hashed with sha512_crypt. Upstream keystone can no longer verify these. Chameleon's keystone still can, through a local patch that will be dropped once no site has them. The deploy above re-set the kolla service users' passwords, which re-hashed them. To find and fix the rest, run:

```shell
./cc-ansible --playbook playbooks/db_fixes/keystone_sha512_passwords.yml
```

The playbook re-sets the passwords of `admin`, `heat_domain_admin` and `instance_metrics_writer`, then reports every other user that still has a sha512_crypt hash. If it finishes without errors, no users are left.

Otherwise the task `list users to fix by hand` fails once for each remaining user, and the run ends with an error. This error is expected: it is the report. Each failure message starts with a user's name. For each user:

* If it's a kolla service user, named after an OpenStack service, the deploy above would have re-set it if the site still ran that service. Disable it.
* If nobody uses it any more, disable it:

    ```shell
    openstack user set --disable <user>
    ```

* If someone still uses it, set a new password and give it to its owner:

    ```shell
    openstack user set --password-prompt <user>
    ```

If the user name exists in more than one domain, add `--domain <domain>` to these commands. Then run the playbook again. It should finish without errors.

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
