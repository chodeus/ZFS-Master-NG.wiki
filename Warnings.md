Some dialogs show an amber warning: what is true of the dataset, then what that does. Its **Guide** link opens the section below that explains it.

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
- *Your **Snapshots Prefix** starts with `autosnap_` or `syncoid_`:* see its help in Settings.
