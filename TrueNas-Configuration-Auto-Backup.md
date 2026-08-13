# Automated & Rolling TrueNAS SCALE Configuration Backups

This guide explains how to set up an automated, daily rolling backup of your TrueNAS SCALE configuration. Unlike the built-in system backups, this script explicitly includes the **Secret Seed**, which is strictly required for a full emergency restore (including API keys, passwords, and certificates). 

Additionally, you can monitor and trigger this backup directly from **Home Assistant** using the [TrueNAS Community Edition Integration](https://github.com/kayl-codes/homeassistant-truenas#cron-jobs).

---

## 💡 Why this is Necessary
TrueNAS automatically backs up its database daily to `/var/db/system/configs-*/`. However, those automatic backups **do not contain the Secret Seed** for security reasons. 
* If your boot drive fails, restoring from the automatic `.db` files will result in missing passwords, broken API keys, and invalid SSL certificates.
* This script uses the official TrueNAS CLI to bundle the configuration database and the *exact matching* Secret Seed into a secure, portable `.tar` archive.

---

## 🛠️ Step 1: Create a Secure ZFS Dataset & Folder Structure

To keep your scripts and sensitive backup files safe, independent, and easily replicable, you should always create a dedicated ZFS dataset via the TrueNAS Web-UI rather than using a simple Linux directory.

### 1. Create the Dataset in the GUI
1. Log into your TrueNAS Web-UI and navigate to **Datasets**.
2. Select your main pool (e.g., `tank`) and click **Add Dataset**.
3. Configure the following settings:
   * **Name:** `management`
   * **Dataset Preset:** `Generic`
   * **Dataset Space Allocation:** Leave as default.
4. Click **Save**.

### 2. Restrict Access Permissions (ACLs)
Since the configuration backups will contain your **Secret Seed** (and thus all your system passwords), it is critical that regular network users (e.g., via SMB shares) cannot read this dataset.
1. Click on your newly created `management` dataset.
2. On the right-hand side, look for the **Permissions** card and click **Edit**.
3. Ensure that only **root** or your administrative user/group has **Read/Write** access. 
4. Remove any generic network user groups or guest permissions. Click **Save**.
Like that:
<img width="1256" height="1032" alt="image" src="https://github.com/user-attachments/assets/7b36056a-d89c-4f52-9426-7a09a6bfb6b7" />


### 3. Create the Subdirectories via Shell
Now, open the TrueNAS Shell (or connect via SSH) and execute the following command to build a clean directory structure inside your secure dataset:
```bash
mkdir -p /mnt/tank/management/scripts
mkdir -p /mnt/tank/management/backups/truenas_config
```

---

## 📜 Step 2: Create the Backup Script

1. In your TrueNAS Shell, create and open the script file using the `nano` editor:
   ```bash
   nano /mnt/tank/management/scripts/backup_config.sh
   ```
2. Paste the following script into the editor:

```bash
#!/bin/bash

# ==============================================================================
# TRUE NAS SCALE - ROLLING CONFIG BACKUP (WITH SECRET SEED)
# ==============================================================================
# This script creates a rolling 7-day backup (Mon-Sun).
# Existing files from the previous week will be overwritten automatically.
# ==============================================================================

# TARGET DIRECTORY
BACKUP_DIR="/mnt/tank/management/backups/truenas_config"

# Check if the backup directory exists. If not, try to create it.
if [ ! -d "$BACKUP_DIR" ]; then
    echo "Backup directory does not exist. Creating: $BACKUP_DIR"
    mkdir -p "$BACKUP_DIR"
    
    if [ $? -ne 0 ]; then
        echo "ERROR: Failed to create backup directory!" >&2
        exit 1
    fi
fi

# Get current day of the week as a number (1 = Monday, 7 = Sunday)
DAY_OF_WEEK=$(date +%u)

# Define the backup filename
BACKUP_FILE="TNConfBkp-${DAY_OF_WEEK}.tar"

# Create a temporary directory for bundling
TMP_DIR=$(mktemp -d)

# 1. Copy the active configuration database
cp /data/freenas-v1.db "${TMP_DIR}/freenas-v1.db"

# 2. Copy the encryption secret seed file
cp /data/pwenc_secret "${TMP_DIR}/pwenc_secret"

# 3. Bundle them together into the final .tar archive (just like the Web-UI does)
tar -cf "${BACKUP_DIR}/${BACKUP_FILE}" -C "${TMP_DIR}" freenas-v1.db pwenc_secret

# Clean up temporary directory
rm -rf "${TMP_DIR}"

echo "TrueNAS configuration successfully backed up to ${BACKUP_DIR}/${BACKUP_FILE}"
```

3. Save and exit the editor (Press `Ctrl+O`, then `Enter`, then `Ctrl+X`).
4. Make the script executable by running:
   ```bash
   chmod +x /mnt/tank/management/scripts/backup_config.sh
   ```

---

## 📅 Step 3: Configure the Cron Job in TrueNAS Web-UI

To ensure your settings survive TrueNAS system updates, always configure the Cron Job via the Web-UI interface:

1. Navigate to **System Settings** ➡️ **Advanced**.
2. Find the **Cron Jobs** widget and click **Add**.
3. Fill out the form with these details:
   * **Description:** `Daily Rolling TrueNAS Config Backup`
   * **Command:** `/mnt/tank/management/scripts/backup_config.sh`
   * **Run As User:** `root`
   * **Schedule:** Select **Daily** (or set a custom time like `0 2 * * *` to run at 2:00 AM).
   * **Hide Standard Output:** Checked *(Recommended, so you only get alerts on failures)*
4. Click **Save**.

> 💡 **Test it immediately:** Click on the newly created Cron Job in the UI list and select **Run Now**. Check your target directory; a file named like `TNConfBkp-4.tar` should appear inside `/mnt/tank/management/backups/truenas_config/`.

---

## 🏡 Step 4: Integrate with Home Assistant

If you are using the **[TrueNAS Community Edition Integration](https://github.com)**, this custom Cron Job is automatically discovered and added to your Home Assistant dashboard as a dedicated device!

### Available Entities in HA:
* **Enabled Switch:** Toggle the backup schedule on or off directly from your smart home dashboard.
* **Run Button:** Trigger an immediate configuration backup on-demand with a single tap.

### Example Automation (Lovlace / UI):
You can use the native Home Assistant `button.press` action inside your automations to force a config backup right before installing a TrueNAS system update or after modifying critical user permissions.

---

## 🚀 Step 5: Offsite Backup via rsync (Optional but Recommended)

To protect against physical disaster (e.g., server fire or water damage), you should replicate the backup folder to a remote machine, an external NAS, or a Raspberry Pi using `rsync`.

You can append the following line directly to the bottom of your `backup.config.sh` script to automate the sync every time a backup is created:

```bash
# Sync the backup directory to a remote server over SSH
rsync -avz --delete /mnt/tank/management/backups/truenas_config/ user@remote-server-ip:/path/to/remote/backup/folder/
```

### Key Parameters Explained:
* `-a` (archive): Preserves file permissions, timestamps, and symlinks.
* `-v` (verbose): Increases verbosity for easier troubleshooting in logs.
* `-z` (compress): Compresses file data during data transfer to save network bandwidth.
* `--delete`: Deletes files on the remote destination if they were deleted on TrueNAS (ensures that your remote target also stays strictly at a rolling 7-day backup and does not clutter).

> 🔐 **Security Note:** For this automation to run seamlessly inside the Cron Job without password prompts, you must set up SSH Key-Based Authentication between your TrueNAS `root` user and the remote backup server.

---

## 🔒 Security Notice
⚠️ **CRITICAL SECURITY WARNING:** Because these backup archives contain the **Secret Seed**, they hold the unencrypted keys to your TrueNAS secrets and system credentials. 
* **Never** store these files in a public repository or unencrypted cloud storage.
* Keep the dataset permissions strictly limited to the root account as configured in Step 1.
