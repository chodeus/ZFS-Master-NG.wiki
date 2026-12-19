This page is for you if a User Script runs Sanoid and Syncoid to snapshot and copy your datasets. It shows where the script's settings are in ZFS Master NG, and how to move without sending your copies again.

Words used on this page:

- **The script**: the User Script that runs Sanoid and Syncoid. Its settings are the lines at its top, such as `source_pool="cache"`.
- **Copy**: a dataset made from another one by Syncoid or ZFS Master NG. The script names its copies `<destination_pool>/<parent_destination_dataset>/<pool>_<dataset>`, such as `backup/zfs_backups/cache_appdata`.
- **Schedules**: on the **Main** tab, a dataset's **Actions** menu, **Schedules**.
- **Destructive Mode**: in **Settings**, **ZFS Master NG**.

## The script's settings here

| The script | ZFS Master NG |
|---|---|
| `source_pool`, `source_dataset` | That dataset's **Schedules**. The datasets below it follow it. |
| `source_dataset_auto_select="yes"` | **Snapshot Every Dataset** and **Replicate Every Dataset**, or **Copy Every Dataset to a Folder** with `replication="rsync"`, in Settings (every pool), or the **Schedules** of each dataset at the top of the pool |
| `source_dataset_auto_select_exclude_prefix`, `source_dataset_auto_select_excludes` | **Leave Out** in Settings, such as `backup_*, media` |
| `autosnapshots="no"` | **Snapshots**: **None** |
| `snapshot_days="7"`, `snapshot_weeks="4"`, `snapshot_months="3"` | **Snapshots to keep**: `7d 4w 3m` (see [Snapshots to keep](Schedules#snapshots-to-keep)) |
| `replication="zfs"` | **Replication**, with **Copy Under**: `<destination_pool>/<parent_destination_dataset>` |
| `replication="none"` | **Replication**: **None** |
| `replication="rsync"`, `rsync_type="mirror"` | **Folder Copies** in the dataset's **Schedules**, or **Copy Every Dataset to a Folder** in Settings, with **Folder**: `parent_destination_folder` (see [Folder copies](#folder-copies)) |
| `rsync_type="incremental"` | The same, with **Copy**: **Dated versions** (see [Folder copies](#folder-copies)) |
| `destination_remote="yes"` with `replication="rsync"` | Not yet |
| `syncoid_mode="strict-mirror"` / `"basic"` | **Copy Keeps**: empty / `all` |
| `syncoid_send_encrypted_raw` | None: new copies are raw, and a copy already there stays as it was made (see [Encrypted datasets](Schedules#encrypted-datasets)) |
| `destination_remote="yes"`, `remote_user`, `remote_server`, `remote_port` | **Server** under **Replication**: a ZFS host, as that user (see [On a ZFS host](#on-a-zfs-host)), or a ZFS Master NG server (see [On a ZFS Master NG server](#on-a-zfs-master-ng-server)) |
| `notification_type` `all` / `error` / `none` | **Schedule Notifications** in Settings: **Every run** / **Problems** / **Off** |
| `notify_tune` | None |
| The script's schedule in User Scripts | **Every hour**, **On days of the week**, **Custom (cron)** or **When the array starts** |

## Copies on this server

1. Open **Settings**, then **User Scripts** under User Utilities. Set the script to **Schedule Disabled** and press **Apply**.
2. In the dataset's **Schedules**, set **Snapshots** and **Replication**. For **Copy Under**, use a dataset in the pool that holds the script's copies, such as `backup/zfs_backups`. Press **Save**.
3. Turn on **Destructive Mode**: Take Over moves the copies by renaming them.
4. Open the dataset's **Schedules** again and press **Take Over**, under the warning.
5. Check the review and press **Take Over**. The review lists the copies that move, any it rolls back first (their changes since the newest snapshot are lost), and any that stay, with the reason.
6. Turn off **Destructive Mode** if you don't need it.

With `source_dataset_auto_select="yes"`, do steps 4 and 5 for each dataset at the top of the pool.

The next scheduled copy sends only the changes. The copies that moved are Read Only and not mounted: to get files from one, see [Get files back](Get-files-back).

A copy that stays is not used: the first scheduled copy sends everything to the new place. Destroy the old copy when that is done. A copy in another pool than **Copy Under** always stays, as zfs can't move a dataset to another pool.

## Copies on another server

### On a ZFS host

Take Over moves the script's copies on a ZFS host too, such as TrueNAS or Proxmox, as it moves those on this server.

1. In **Settings**, **ZFS Master NG**, add the host under **ZFS Hosts** as the script's `remote_user`, and press **Test** (see [ZFS Hosts](Settings#zfs-hosts)).
2. Do [Copies on this server](#copies-on-this-server), with the host under **Server** and, for **Copy Under**, a dataset on the host in the pool that holds the script's copies there, by its full name, such as `backup/zfs_backups`.

The review lists each copy on the host as `on server <name>`.

When **Test** says the user runs zfs without sudo, that user can't unmount the copies Syncoid left mounted, nor change them without `zfs allow`. Before Take Over, on the host as root, unmount each copy, such as `zfs unmount backup/zfs_backups/cache_appdata`, and run `zfs allow <user> mount,canmount,volmode,readonly,userprop,rollback,rename backup/zfs_backups` on the dataset that holds them. The review says both too.

If nothing else uses the SSH key the script used, remove its line from the user's `~/.ssh/authorized_keys` on the host.

### On a ZFS Master NG server

Take Over doesn't move copies on another ZFS Master NG server. Move each one yourself first, so that the first scheduled copy sends only the changes.

1. Set up [Copies between servers](Settings#copies-between-servers). On that server, put **Accept Replicas Into** in the pool that holds the script's copies. **Test** then shows this server's dataset there, such as `backup/replicas/tower`.
2. Stop the script and set **Schedules** as above, with that server under **Server** and a **Copy Under** such as `backup`. The copy of `cache/appdata` then goes to `backup/replicas/tower/backup/cache/appdata` on that server.
3. On that server, open the terminal (the **>_** button in Unraid's top bar) and move the script's copy there. Use your own names: first the script's copy, then the place step 2 names for it:

   `zfs rename -p backup/zfs_backups/cache_appdata backup/replicas/tower/backup/cache/appdata`
4. Run `zfs list -r -o name,written backup/replicas/tower/backup/cache/appdata`, with the name you moved it to. For each one whose **WRITTEN** is not 0, open its **Snapshots Admin** and press **Roll back to this snapshot** on its newest snapshot.
5. Back on this server, do steps 4 and 5 of [Copies on this server](#copies-on-this-server).

If the rename says `cannot move encrypted child outside of its encryption root`, that copy can't move. The first scheduled copy sends everything.

If nothing else uses the SSH key the script used, remove its line on that server: **Users**, **root**, **SSH authorized keys**.

## Folder copies

The script's folders are the layout ZFS Master NG uses, such as `/mnt/disk1/backup/cache_appdata`, and so are the dated folders that `rsync_type="incremental"` makes inside them, such as `cache_appdata/2026-12-18_0300`.

**Versions to keep** counts the script's versions too: set it before the first run, or leave it empty to keep them all.

1. In **User Scripts**, set the script to **Schedule Disabled** and press **Apply**.
2. Set **Folder Copies** in the dataset's **Schedules**, or **Copy Every Dataset to a Folder** in Settings, with the script's `parent_destination_folder` as **Folder**. For **Copy**, pick **Mirror** for `rsync_type="mirror"`, or **Dated versions** for `rsync_type="incremental"`. Press **Save**.

The first run updates the script's mirror folders in place, or adds a version that shares the unchanged files with the script's newest: rsync copies only the files that changed. If a dataset still has a snapshot named `rsync_snapshot`, the script stopped during a run: destroy it in **Snapshots Admin**.

## Two scripts copied one dataset

Two scripts that copied the same dataset, such as one here and one to another server, delete each other's `syncoid_` snapshots. Then one of the copies no longer matches the dataset. Take Over then says it is "not clear" which one is the copy, or the first scheduled copy to the other server stops.

Before Take Over, fix that copy and each copy below it (on a ZFS Master NG server, after step 3 of [On a ZFS Master NG server](#on-a-zfs-master-ng-server)):

1. In the copy's **Snapshots Admin**, find its newest snapshot that the dataset also has, usually an `autosnap_` one.
2. Press **Roll back to this snapshot** on it. This needs **Destructive Mode** on that server.

On a ZFS host, which has no Snapshots Admin, run `zfs rollback <copy>@<snapshot>` there as root instead, and `zfs set readonly=on <copy>` where Take Over says to set the copy Read Only.

When Take Over can't tell which one is the copy, its message says what to do first: roll the copy back, set it Read Only, or both. When it can tell, the review lists the copy as one that stays, with the snapshot to roll it back to. A copy with no snapshot that the dataset also has can't be rolled back: it stays, and the first scheduled copy sends everything again.
