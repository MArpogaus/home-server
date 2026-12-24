# Backup and restore

Each night `btrfs-snapshot@<service>.timer` takes a read-only snapshot. The
snapshot of a service with a Postgres database (Nextcloud, Dawarich) holds a
dump of it from just before.

- Each target in `base_setup_backup_targets` receives the snapshots with an
  incremental `btrfs send`. A target is fast to restore from, but the host can
  delete it. The host keeps the newest snapshot of each service that a target
  holds, whatever its age, so the next send stays incremental. The marker
  `/var/services/snapshots/<service>/.backed-up-<target>` names that snapshot.
  When you remove a target, run
  `run0 rm /var/services/snapshots/*/.backed-up-<name>`. The next nightly
  snapshot run then deletes the snapshots that are past the retention.
- With `base_setup_restic_repository` set, `restic-backup.timer` copies the
  newest snapshot of every service to a restic repository. restic encrypts,
  deduplicates and sends only the changes. The first run sends everything and
  can take days.

A new target needs `base_setup_luks_passphrase` and a deploy first, so the key
file exists. A LUN also needs `base_setup_iscsi_portal` and
`base_setup_iscsi_target` in that deploy. Then, on the host, format the USB
disk or the LUN by hand:

```bash
D=/dev/disk/by-id/<disk>        # or /dev/disk/by-path/<LUN>
run0 cryptsetup luksFormat --type luks2 "$D" /etc/luks/backup.key
run0 cryptsetup open --key-file /etc/luks/backup.key "$D" tmp
run0 sh -c 'mkfs.btrfs -L backup /dev/mapper/tmp && cryptsetup close tmp'
run0 blkid -s UUID -o value "$D"    # the uuid of the target
```

Add the `uuid` and a `name` to `base_setup_backup_targets` and deploy again.
Read a file back from `/var/backup/<name>/<service>/<date>` after the first
backup, before you trust the target.

At `base_setup_scrub_time`, `btrfs-scrub@<path>.timer` scrubs the host
(through `/var`, as `/sysroot` is read-only) and each target. A scrub reads every block and
checks it against its checksum. An error it cannot repair fails the unit, and
`ScheduledJobFailed` fires.

The restic repository survives a compromised host only if its server is
append-only: the backend credentials in `base_setup_restic_env` add data but
delete none. `rest-server --append-only` does this, and so do hosted services
with an append-only mode. The restic password alone does not protect the
repository.

Prune from another machine, with backend credentials that may delete: `restic
forget --keep-daily 30 --keep-monthly 12 --prune`. A compromised host can add
snapshots with a false time, which push the good ones out of these rules. A
snapshot names its own time, so trust the time its file arrived on the server
(`ls -l --time-style=full-iso <repository>/snapshots/` there). Run `restic
check` and read `restic snapshots` before each prune, and after a compromise
keep the good snapshots by ID.

`/usr/local/bin/restic` runs restic on the host with the host's repository,
for example `run0 restic snapshots`. It mounts no host path by itself;
`RESTIC_PODMAN_ARGS` adds the mounts.

## Restore a service

For a snapshot on a target, `btrfs-restore.sh` first receives it into
`snapshots/<service>/`. It then stops the service's pod and moves its live
subvolume to `snapshots/<service>/before-restore-<time>`. It makes a writable
copy of the snapshot and uses it as the live subvolume. Nested subvolumes,
such as Nextcloud's `data/custom_apps`, come over from the old state. The
deploy starts the service again.

```bash
run0 btrfs-restore.sh /var/services/nextcloud /var/services/snapshots/nextcloud/2026-09-29
run0 btrfs-restore.sh /var/services/nextcloud /var/backup/nas/nextcloud/2026-09-29
ansible-playbook -i <deployment dir>/inventory.yml site.yml -l <host>
```

The first line restores from a local snapshot, the second from a backup
target. From restic, restore into a new subvolume first. Pick the snapshot by
its ID from `restic snapshots`, not `latest`. After a compromise, the newest
snapshot can be a forgery. On a new host, it can be the new host's empty one.

```bash
run0 restic snapshots
S=/var/services/snapshots/nextcloud/restic-2026-09-29
run0 mkdir -p $(dirname $S)
run0 btrfs subvolume create $S
run0 --setenv=RESTIC_PODMAN_ARGS="-v $S:$S" restic restore <ID>:/data/nextcloud --target $S
run0 find $S -xdev -perm /6000 \( -uid 0 -o -gid 0 -o -not -path '*/.local/share/containers/*' \) -ls
run0 getcap -n -r $S | grep -v rootid
run0 btrfs-restore.sh /var/services/nextcloud $S
ansible-playbook -i <deployment dir>/inventory.yml site.yml -l <host>
```

The `find` and the `getcap` list what a rootless service does not bring. The
`find` shows setuid and setgid files outside Podman's image layers, and those
that root owns: no rootless image layer holds such a file. The `getcap` shows
file capabilities that are not namespaced to a container. Each hit is
suspect. Run both on a snapshot from a target before you restore it.

Delete the `before-restore-*` copy, and a received or restic copy, when the
service works again.

On a new host, deploy first, so the users, their uids and the subvolumes
exist. Then restore each service and deploy again. A nested subvolume is in
no backup: install the Nextcloud apps of `custom_apps` again with `occ
app:install`, and download the Recognize models with `occ
recognize:download-models`.

## Change the iSCSI login

Change the login on the target first. Then, on the host:

```bash
run0 systemctl stop var-backup-<name>.automount var-backup-<name>.mount \
  'systemd-cryptsetup@backup\x2d<name>.service'
run0 iscsiadm -m node -T <target> -p <old portal> -u
run0 iscsiadm -m node -T <target> -o delete   # to change the portal or to turn CHAP off
```

Then deploy. The deploy discovers the target again only after the delete.
