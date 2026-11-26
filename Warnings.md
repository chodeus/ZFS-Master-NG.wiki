Some dialogs show an amber warning: what is true, then what that does. Its **Guide** link opens the section below that explains it.

## Schedules and Replicate

Scheduled snapshots, scheduled copies and **Replicate** repeats skip these datasets. **Schedules** and **Replicate** won't save a new schedule or repeat on one.

### Read Only

**What it means:** the dataset's Read Only setting is on, so nothing can change its files. Every copy that Replicate or Replication makes is Read Only. This keeps the copy the same as its source.

**Why it is skipped:** a new snapshot in a copy stops the next copy into it. ZFS can add to a copy only when the copy's newest snapshot came from its source.

**What to do:**

- *It is a copy:* nothing. Put the schedule on its source instead. To copy it on to another place, use **Replicate** and pick one of its snapshots, not **Take one now**.
- *It is not a copy:* its files can't change while Read Only is on, so a schedule would only add empty snapshots. To include it, turn Read Only off (**Actions > Edit Dataset > Read Only > Off**). Then set its schedule.

### Mounted legacy

**What it means:** the dataset's mountpoint is `legacy`, so another program mounts it, not ZFS. Docker's image layers are mounted this way.

**Why it is skipped:** Docker makes one of these for each image layer and container, and deletes it, with its snapshots, when the container or image is removed or updated. Your containers' data is in appdata.

**What to do:** usually nothing. To protect your containers, schedule the dataset that holds appdata.

### Sanoid or Syncoid snapshots

**What it means:** the dataset has snapshots whose names start with `autosnap_` (made by Sanoid) or `syncoid_` (made by Syncoid).

**Why it is skipped:** Syncoid copies every snapshot made since its last run. Snapshots from ZFS Master would build up in its copies, and Sanoid removes only its own snapshots.

**What to do:**

- *Sanoid or Syncoid looks after it:* nothing.
- *You stopped using them:* delete their old snapshots in **Snapshots Admin**, then set its schedule.
- *Your **Snapshots Prefix** starts with `autosnap_` or `syncoid_`:* change it in Settings, under **Snapshots**. Then delete the old snapshots with that prefix in **Snapshots Admin**.

## Replicate

Replicate shows one of these instead of its plan when it can't send the copy. A scheduled copy or repeat that meets one doesn't run, and its notification says why.

### The copy no longer matches

**What it means:** ZFS adds to a copy only from a snapshot that the copy and this dataset both have. The copy's newest snapshot is not on this dataset any more, and neither is the bookmark ZFS Master NG keeps for it.

**Why:** the copy was made by another tool, this dataset was made again, or that snapshot and its bookmark were deleted here.

**What to do:**

- *The copy is on this server:* tick **Replace a copy that no longer matches**. The copy is renamed (the new name is shown) and everything is sent again. Destroy the renamed copy when you no longer need it.
- *The copy is on another server:* type a new name under **Copy goes to**. Or destroy the copy on that server, then run Replicate again.

### The copy holds a newer snapshot

**What it means:** the copy already has a snapshot that this dataset took after the one you picked. ZFS adds only newer snapshots to a copy.

**What to do:**

- Under **Snapshot**, pick a snapshot newer than that one, or **Take one now**.
- *You want the copy to go back to the older snapshot, and it is on this server:* tick **Replace a copy that no longer matches**. The copy is renamed and the older snapshot is sent in full.

### The name is taken

**What it means:** a dataset with the name under **Copy goes to** already exists and has no snapshots, so it is not a copy of this dataset. Replicate never destroys a dataset to make room for a copy.

**What to do:**

- *You need that dataset:* type another name under **Copy goes to**.
- *You don't need it, and it is empty:* destroy it (**Main**, the dataset's **Actions > Destroy**; the menu shows Destroy only with **Destructive Mode** on in Settings), then run Replicate again.
- *It is on another server and holds the copies of datasets below this one:* type another name. A dataset on another server is never replaced.

### A stopped replication of another dataset

**What it means:** a run from another dataset into this copy stopped part-way. ZFS keeps what arrived so that the next run from that dataset can carry on. Until then, nothing else can be sent into it.

**What to do:**

- *You want that copy:* run Replicate on the other dataset to the same name. It carries on from where it stopped.
- *You don't:* discard it. On the server that holds the copy, open the terminal (the **>_** button in Unraid's top bar) and run `zfs receive -A <the copy's name>`. Then run Replicate again.

### A stopped replication that can't carry on

**What it means:** a run into this copy stopped part-way, and it can't carry on, for example because the snapshot it was sending was deleted, or because its name is too long for ZFS Master NG's bookmark. A scheduled copy's notification gives the reason.

**What to do:** discard it. On the server that holds the copy, open the terminal (the **>_** button in Unraid's top bar) and run `zfs receive -A <the copy's name>`. Then run Replicate again. It sends the changes since the copy's newest snapshot, or everything when the run that stopped was the copy's first.

### Names too long

**What it means:** after each run, ZFS Master NG keeps a bookmark on this dataset. With it, the next run sends only the changes, even after the snapshot is deleted. ZFS allows a bookmark's full name up to 255 characters. Its name holds this dataset's name, the copy's name twice over (also the server's name, for another server) and the snapshot's name.

**What to do:** use a shorter name under **Copy goes to**. Or pick a snapshot with a shorter name. For **Take one now** and schedules, a shorter **Snapshots Prefix** or **Snapshots Pattern** in Settings gives shorter names.

### Copies not accepted

**What it means:** the other server has this server's key, but it doesn't take copies from it. Its **Accept Replicas Into** setting is empty or not valid, or the key's line there names this server in a way it doesn't accept.

**What to do:** on the other server, follow the receiver's steps in [Copies between servers](Settings#copies-between-servers). Then, on this server, press **Test** beside that server under **Servers**.

### The copies' dataset was changed

**What it means:** on the other server, the dataset that holds this server's copies must keep `mountpoint=none`, `volmode=none`, `setuid=off`, `devices=off` and `exec=off`. These stop a copy from mounting or running anything there. One of them was changed, so that server refuses every copy until it is set back.

**What to do:** on the other server, open the terminal (the **>_** button in Unraid's top bar) and set them back, with the dataset's name from the warning: `zfs set mountpoint=none volmode=none setuid=off devices=off exec=off backup/replicas/tower`. Then, on this server, press **Test** beside that server under **Servers**.

### No key, or the key could not be used

**What it means:** this server sends copies over SSH with its own key.

**What to do:**

- *This server has no key yet:* in ZFS Master NG's Settings, press **Make This Server's Key** under **This Server's Key**. Then follow [Copies between servers](Settings#copies-between-servers).
- *The key could not be used:* each run reads the key from the flash drive and copies it into memory, and one of those failed. Look in the system log (**Tools > System Log**) for a flash drive or memory error, then run Replicate again.
