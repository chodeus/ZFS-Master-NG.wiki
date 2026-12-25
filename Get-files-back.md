ZFS Master NG keeps your files in two places: snapshots of the dataset itself, and copies made by **Replication** or **Replicate**. This page shows how to get files back from each.

Words used on this page:

- **Snapshots Admin**: on the **Main** tab, the dataset's **Actions** menu, **Snapshots Admin**. It lists the dataset's snapshots. Each row has buttons: **Browse files in this snapshot**, **Preview**, **Switch**, **Roll back to this snapshot** and **Clone to a new dataset**.
- **Copy**: a dataset that **Replication** or **Replicate** made, such as `backup/cache/appdata`. A copy is Read Only and not mounted, so nothing changes it between runs.
- **Destructive Mode**: in **Settings**, **ZFS Master NG**. **Rename**, **Destroy**, **Edit Dataset** and **Make Permanent** need it on.

## A file from a snapshot of the dataset

1. Open the dataset's **Snapshots Admin**.
2. Press **Browse files in this snapshot** on the snapshot from before the change.
3. Copy the file back to its folder, with a file manager or at a terminal (`cp -a`).

Each dataset has its own snapshots. If the files are in a dataset below this one, such as one for each container under `appdata`, open that dataset's **Snapshots Admin**.

## Preview a snapshot

**Preview** opens a snapshot as a writable copy. Look through it, copy files back, or point a container at it, and the dataset itself doesn't change.

1. Open the dataset's **Snapshots Admin**. Press **Preview** on the snapshot you want.
2. To preview the datasets below it at the same snapshot too, tick **Include child datasets**. Each needs a snapshot with the same name; the result lists the ones left out, and why.
3. The result shows where the preview is, such as `/mnt/zfsm-preview/cache/appdata-preview-daily`. **Copy** copies that path, for a container's path mapping. **Browse** opens it in Unraid's file browser.

- The preview is outside your shares. Schedules and **Replicate** repeats leave it alone ([why](Warnings#snapshot-preview)).
- While the preview is there, its snapshot stays: **Snapshots to keep** can't remove it.
- When you are done, open the preview's **Actions** menu on the **Main** tab and press **Discard Preview**. It removes the preview, the previews of its child datasets made with it, and their snapshots. Anything changed in the preview is lost. It doesn't need **Destructive Mode**.
- If a container still uses the preview, **Discard Preview** says which. Stop it, then press **Discard Preview** again.
- To keep the preview instead, press **Keep as Dataset** in the same menu. The preview and everything below it become regular datasets, mounted where they are, so a container pointed at it keeps working. Schedules and **Replicate** then take them, and a first copy of them sends only the changes since that snapshot where the original's copy, on this server or a ZFS host, still has it. Else, and to another server with ZFS Master NG, it sends all of their data. The snapshot it was made from stays while it is there. To mount it somewhere else, turn on Destructive Mode and use **Edit Dataset**, **Mountpoint**.

## Switch to a snapshot

**Switch** takes the dataset back to a snapshot and keeps what it holds now, so you can switch back. Use it when a change went wrong, such as a container update, and you want the dataset as it was without losing what came after.

1. Stop the containers and VMs that use the dataset. If something still does, Switch says what.
2. Open the dataset's **Snapshots Admin**. Press **Switch** on the snapshot you want.
3. The review says where what the dataset holds now is kept, such as `cache/appdata-switched-2026-12-24`. It lists the datasets below it that go back to the snapshot too, and those that move across unchanged, with why. If the dataset is an encryption root with a passphrase, enter it. Press **Switch**.

- The dataset keeps its name and its settings, so containers find it where they did. It keeps its snapshots up to the one you switched to; the newer ones stay with what it held.
- What it held is kept outside your shares, under `/mnt/zfsm-preview`. Schedules and **Replicate** repeats leave it alone ([why](Warnings#switched-away)).
- Scheduled ZFS copies of each dataset switched wait until you switch back or make the switch permanent.
- To switch back, open the set-aside dataset's **Actions** menu on the **Main** tab and press **Switch Back**. The dataset gets back what it held before the switch. What it holds now is kept as a snapshot preview: press **Keep as Dataset** or **Discard Preview** on it, as above.
- To keep the switch instead, turn on **Destructive Mode** and press **Make Permanent** in the same menu. It destroys the set-aside dataset, with the snapshots taken after the one you switched to, and can't be undone: the review lists all it destroys. Scheduled ZFS copies then carry on. A copy on this server or a ZFS host that got one of those snapshots may be rolled back at its next run, as the review says; one on a server with ZFS Master NG is rolled back there by hand ([how](Warnings#roll-a-copy-back-on-its-server)).
- **Switch** and **Switch Back** don't need **Destructive Mode**: they destroy no dataset or snapshot.
- A pool's own dataset, a volume, a locked or Read Only dataset, a preview, a dataset with its mountpoint set to `legacy` or `none`, or one already part of a switch can't be switched: the review says why.

## A whole dataset from its own snapshot

In the dataset's **Snapshots Admin**, press **Roll back to this snapshot**.

- The dataset goes back to that snapshot. Everything written after it is lost.
- The snapshots newer than that one are destroyed: this needs **Destructive Mode**.
- Only that dataset goes back. The datasets below it keep their files: roll back each one you need.
- Stop the Docker containers and VMs that use the dataset first.

## A file from a copy on this server

A copy isn't mounted, so **Browse files in this snapshot** doesn't show for it.

1. Open the copy's **Snapshots Admin**. Press **Clone to a new dataset** on the snapshot you want.
2. Give the clone a name in the copy's pool, but outside the copies, such as `backup/restore`. A clone below the copies would be Read Only, as they are.
3. The clone is a normal dataset, mounted at `/mnt/backup/restore`. Copy the files you need from it.
4. When you are done, destroy the clone: its **Actions** menu, **Destroy**. Do not use **Promote** on it.

While the clone is there, the copy's runs go on, but that snapshot stays: **Snapshots to keep** can't remove it.

An encrypted copy: on the **Main** tab, its **Actions** menu, **Unlock**, with the passphrase of the dataset it copies. Unlock mounts it, still Read Only, so **Browse files in this snapshot** shows in its **Snapshots Admin**. Press **Lock** when you are done. Runs can add to it while it is unlocked.

## A whole dataset from a copy on this server

Use this when the dataset is gone, or none of its own snapshots is good.

1. Stop the Docker containers and VMs that use the dataset.
2. On the **Main** tab, open the copy's **Actions** menu and choose **Replicate**.
3. Under **Snapshot**, choose the snapshot to bring back (not **Take one now**). Under **Server**, choose **This server**. Under **Copy goes to**, type the dataset's name if it is gone, such as `cache/appdata`. If it is still there, type a new name, such as `cache/appdata-restored`. Press **Replicate**.
4. The new dataset is Read Only and not mounted, as every copy is. Turn **Destructive Mode** on, then on the new dataset choose **Actions**, **Edit Dataset**, **Read Only**, **Off**. Then **Actions**, **Edit Dataset**, **Can Mount**, **On**: that mounts it now, and at every start.
5. Each dataset below it comes back on its own: do steps 2 to 4 for each one, into the new dataset, such as `cache/appdata-restored/plex`.
6. Check the files, at `/mnt/cache/appdata-restored`.
7. If the old dataset is still there, destroy it (**Actions**, **Destroy**). Then rename the new one to the old name (**Actions**, **Rename**: `cache/appdata`). The datasets below it move with it.
8. Destroying a dataset removes its own schedules. Set them again in its **Schedules**.
9. Start the containers and VMs again.

The copy stays as it was. If you brought back its newest snapshot, its next run sends only the changes. If you brought back an older one, the copy has snapshots that the dataset no longer has, so its runs stop: see [The copy no longer matches](Warnings#the-copy-no-longer-matches).

## From a copy on another server

The other server keeps each copy inside its **Accept Replicas Into** dataset. It isn't mounted there.

**A file:** on the other server, open the copy's **Snapshots Admin** and press **Clone to a new dataset**. Give the clone a name outside **Accept Replicas Into**, such as `backup/restore`: inside it, a clone can't mount. Then copy the files over the network, and destroy the clone when you are done. For an encrypted copy, **Unlock** it there first.

**A whole dataset:** the key this server uses there can only receive copies, not send them back. So set up the other way too:

1. Follow [Copies between servers](Settings#copies-between-servers) with the servers swapped: this server sets **Accept Replicas Into**, and the other server adds this one under **Add A Server**.
2. On the other server, open the copy's **Actions**, **Replicate**. Choose the snapshot, **Server**: this server, and a name in **Copy goes to**. Press **Replicate**.
3. The copy lands here, inside this server's **Accept Replicas Into** dataset. Bring it to its place as in [A whole dataset from a copy on this server](#a-whole-dataset-from-a-copy-on-this-server), from step 2.

## From a copy on a ZFS host

The copy is not mounted on the host. There, as root, with the copy's own name in place of `backup/data`:

1. Run `zfs mount backup/data`. It mounts read-only, at the folder `zfs get mountpoint backup/data` shows. For an encrypted copy sent raw, run `zfs load-key backup/data` first.
2. Copy the files you need over the network.
3. Run `zfs unmount backup/data`.

## A whole pool

When a pool is lost, make a new pool with the same name. Then bring back each dataset at the top of the pool from its copy, with its own name, as in [A whole dataset from a copy on this server](#a-whole-dataset-from-a-copy-on-this-server), and the datasets below each one.
