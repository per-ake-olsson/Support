# Key2Pass Windows – User Manual

**Eureka Consulting AB**  
**English translation – version 2.0 (6 December 2026)**

> **Important before you begin:** Key2Pass generates strong passwords whenever you need them, without requiring you to store or remember the passwords themselves. The data needed to reproduce the passwords is protected in a local encrypted vault.
>
> Always keep your vault passphrase and backups in a safe place. If you lose access to the vault and do not have a usable backup, you may also lose the ability to reproduce your passwords.
>
> **Always create an up-to-date backup before performing a major application update or changing the vault's security settings.**

## Purpose

Key2Pass helps you create and use strong passwords without having to remember the passwords themselves. Instead, you use an **alias**, a name you choose and associate with, for example, a website, a service or a user account.

Key2Pass generates the password locally whenever you need it. As long as the data that determines the password remains unchanged, the same password can be reproduced.

The Windows version is the primary platform. Here you create and edit aliases, manage login IDs, generate passwords and back up your vault. With **Premium**, you can also create encrypted sync files for transfer to other Windows installations and to Key2Pass for iPhone and iPad.

This manual covers the **Windows version**, not the iOS version.

## Contents

1. [Before you begin](#before-you-begin)
2. [Installation](#installation)
3. [First launch and the vault](#first-launch-and-the-vault)
4. [Updating from an earlier version](#updating-from-an-earlier-version)
5. [The main window and system tray](#the-main-window-and-system-tray)
6. [Creating new aliases](#creating-new-aliases)
7. [Editing and deleting aliases](#editing-and-deleting-aliases)
8. [Generating passwords – everyday use](#generating-passwords--everyday-use)
9. [Managing login IDs](#managing-login-ids)
10. [Basic and Premium](#basic-and-premium)
11. [Synchronisation between installations](#synchronisation-between-installations)
12. [Backup and restore](#backup-and-restore)
13. [Settings and About Key2Pass](#settings-and-about-key2pass)
14. [Troubleshooting](#troubleshooting)
15. [Security and privacy](#security-and-privacy)
16. [Updates and support](#updates-and-support)

## Before you begin

You need a Windows computer on which Key2Pass can be installed from Microsoft Store.

Key2Pass generates passwords locally and does not require an internet connection for everyday password generation. However, an internet connection may be required for installation, application updates, licence purchases and verification of Microsoft Store entitlements.

### Basic concepts

| Term | Meaning |
|---|---|
| Alias | A name you choose to identify a password. |
| PIN | A four-digit code used as part of the input for password generation. |
| Domain | An optional value that can also affect the generated password. |
| Password policy | Rules governing password length and the types of characters that may be used. |
| Login ID | A saved username or equivalent login detail. |
| Vault | The local encrypted storage of your aliases and other protected data. |
| Vault passphrase | The passphrase that protects access to the vault. |
| Sync file | An encrypted file for transferring aliases and login IDs between Key2Pass installations. |
| Backup | A file intended for restoring a Windows vault. |

**The vault passphrase, the backup password and the sync file passphrase serve different purposes.** Do not confuse them with the passwords Key2Pass generates for your logins.

### Testing Key2Pass before you start using the application

The **Basic** version is free. You can therefore install and try Key2Pass before purchasing Premium.

Downloadable test material is also available on the Key2Pass support page to help you become familiar with the application.

Consider using test data to practise password generation, backup and restore before you start using Key2Pass for important logins.

## Installation

1. Open **Microsoft Store** on your Windows computer.
2. Search for **Key2Pass** and check that you have selected the correct app from **Eureka Consulting AB**.
3. Select **Get** or **Install**. The Basic version is free.
4. Launch Key2Pass from the Windows Start menu when installation is complete.
5. Follow the application's instructions to create or open your vault.

The appearance of installation and licence dialogs may vary depending on the Windows and Store versions.

Key2Pass is designed to run in the background and be accessible through the system tray and global keyboard shortcuts.

You can manage whether the application starts automatically with Windows in the Windows startup settings.

## First launch and the vault

Key2Pass uses a local encrypted vault to protect the data needed to reproduce your passwords.

1. Follow the application's instructions to create a new vault on first launch.
2. Choose a strong passphrase and confirm it.
3. Keep the passphrase in a safe place, separate from your computer.
4. Check that the vault can be opened.
5. Check that the licence tier is **Basic** if you do not already have a valid Premium entitlement.

Key2Pass can use Windows protected storage to remember the vault passphrase, making it easier to open the vault on subsequent launches.

**The fact that the application remembers the passphrase does not mean you can afford to forget it.** You may need to enter it when manually opening the vault, changing security settings or restoring a backup, for example.

### Open/create vault and Close vault

The following functions are available in the main window:

- **Open/create vault:** Opens an existing vault or creates a new one if no vault exists. You may need to enter the vault passphrase.
- **Close vault:** Closes the open vault. Functions requiring access to the vault contents become unavailable until the vault is opened again.

Closing the vault does not delete your saved data.

### If you forget the vault passphrase

There is no central service that can recover your passphrase.

If the vault can still be opened using Windows protected storage, make sure you have a working means of backing up and restoring your data before changing or deleting anything.

Contact support if you are unsure how to proceed.

## Updating from an earlier version

Key2Pass uses a shared security platform, Key2Vault, to manage the encrypted vault.

If you update from an older version of Key2Pass, your existing data may need to be transferred to the new vault.

### Before updating

1. Launch your existing version of Key2Pass.
2. Create an up-to-date backup using the existing version's export function.
3. Make sure you have access to the backup password and the vault passphrase.
4. Keep the backup in a safe place.
5. Install the new version without uninstalling the existing version first.

### Transferring data to the new vault

Follow the application's instructions if it needs to transfer your existing data to the new vault.

The application checks that the transferred data can be read and that existing passwords can be reproduced before activating the new vault.

The transfer may take some time. Allow the application to complete its work and do not shut down the computer while the transfer is in progress.

**The transition to the new vault should not change your existing generated passwords.** You therefore do not need to change passwords for services where you already use Key2Pass solely because of the application update.

Consider checking some of your existing aliases after the update. Then create a new backup using **Backup vault**.

Also retain the backup from the previous application version.

## The main window and system tray

Key2Pass is designed to be used without having to keep the main window open all the time.

When the application is running, a key icon appears in the Windows system tray, normally near the clock. If the icon is not visible, it may be among the hidden system tray icons.

Right-click the Key2Pass icon to open the application's context menu.

### The main window

Select **Open Key2Pass** to display the main window.

It displays information including:

- Current vault status.
- Number of aliases.
- Number of login IDs.
- Current KDF parameters for the vault.
- Current licence tier.
- Messages about completed operations and any errors.

From the main window, you can, among other things:

- Open and close the vault.
- Create, edit and use aliases.
- Manage login IDs.
- Create and import sync files.
- Back up and restore the vault.

Some functions are available only when the vault is open. Sync export also requires Premium.

### Exiting Key2Pass

Right-click the Key2Pass icon in the system tray and select **Exit** if you want to close the application completely.

You can then launch Key2Pass again from the Windows Start menu.

Simply hiding the main window does not exit the application.

## Creating new aliases

An alias identifies a password that Key2Pass can generate for you.

For example, you can use an alias for your email, an online shop or another service where you need a password.

Alias names are **case-sensitive**. This means that, for example, `MinButik` and `minbutik` are not the same alias.

### Creating an alias from the main window

1. Open the Key2Pass main window.
2. Check that the vault is open.
3. Click **New alias**.
4. Enter the desired alias name.
5. Enter a four-digit PIN.
6. Enter a domain if needed.
7. Select a password policy that meets the service's password requirements.
8. Click **Save**.

### Creating an alias using a keyboard shortcut

1. Press **Ctrl+Shift+P** to open the alias window.
2. Enter the desired alias name.
3. Right-click in the alias window and select **New alias**.
4. Enter the details and select a password policy.
5. Click **Save**.

### Password policy

You can adapt the password to the requirements of the service where it will be used.

| Setting | Meaning |
|---|---|
| Length | Number of characters in the generated password. |
| Lowercase | Allows lowercase letters. |
| Uppercase | Allows uppercase letters. |
| Digits | Allows numeric characters. |
| Symbols | Allows special characters. |
| Require each selected group | Requires the password to contain characters from every selected character group. |

Choose a password that is as long and complex as the service allows.

You can also mark an alias as a **Sensitive alias**.

### PIN and domain

The PIN and any domain are part of the input for password generation.

You do not need to enter the PIN each time you generate the password. Key2Pass manages the saved data needed to reproduce it.

The PIN is not the same as the vault passphrase and should not be regarded as independent protection for the vault.

## Editing and deleting aliases

You can change the data that determines the password for an existing alias, such as the PIN, domain and password policy.

### Editing from the main window

1. Open the main window.
2. Select the desired alias in the list.
3. Click **Edit alias**.
4. Make the desired changes.
5. Click **Save**, or select **Cancel** if you do not want to apply the changes.

### Editing using a keyboard shortcut

1. Press **Ctrl+Shift+P**.
2. Enter the name of the existing alias.
3. Right-click in the alias window and select **Edit alias**.
4. Make the desired changes and save them.

If you leave the PIN field blank when editing, the alias's previous PIN is retained.

### Important when editing

**When you save an existing alias, the generated password may change.**

This also applies to older aliases that are updated to the current password generation method when saved.

Therefore, do not edit a working alias and select **Save** merely to view its settings. Use **Cancel** if you do not intend to make any changes.

If you change an alias used for an existing login, you may also need to change the password with the relevant service.

Key2Pass does not automatically change passwords with external services.

### Changing a password with a service

If you need to change a password with a service, you can, for example, change the alias's PIN, domain or password policy.

1. Check that you can still log in to the service with your current password.
2. Create an up-to-date backup.
3. Open the service's password change function.
4. Edit the alias in Key2Pass and save the change.
5. Generate the new password and use it with the service.
6. Check that you can log in with the new password.

If you also use Key2Pass on other devices, you should update them using a new sync file.

### Deleting aliases

Open the alias for editing and select **Remove**. Confirm the deletion when prompted.

**Do not delete an alias that you still need for a login.** Creating a new alias with the same name later does not guarantee that the previous password can be reproduced.

## Generating passwords – everyday use

Key2Pass is normally used through a global keyboard shortcut. You do not need to open the main window for every login.

### Generating passwords using a keyboard shortcut

1. Place the cursor in the field where the password is to be entered.
2. Press **Ctrl+Shift+P**.
3. Enter the name of the alias associated with the login.
4. Press **Enter** to generate the password.
5. Return to the login field if necessary.
6. Press **Ctrl+V** to paste the password.

You can also right-click in the alias window and select **Generate password**.

If the alias is not found, check the spelling and make sure you are using the correct combination of uppercase and lowercase letters.

### Generating passwords from the main window

1. Open the Key2Pass main window.
2. Select the desired alias.
3. Click **Generate password**.
4. Paste the password into the relevant service's password field using **Ctrl+V**.

### Clipboard

The generated password is copied to the Windows clipboard.

Under **Settings**, you can choose how long the password remains available on the clipboard before Key2Pass attempts to clear it.

Bear in mind that other applications, Windows clipboard history and any clipboard synchronisation features may handle copied data separately.

Therefore, avoid using clipboard history or clipboard synchronisation for sensitive passwords.

## Managing login IDs

Key2Pass can store up to five login IDs, such as usernames or email addresses that you frequently use when logging in.

You manage these from the main window.

Login IDs help you enter information more quickly. You need to keep track of which login ID to use for each service.

### Keyboard shortcuts

| Keyboard shortcut | Function |
|---|---|
| Ctrl+Shift+1 | Copy login ID 1 |
| Ctrl+Shift+2 | Copy login ID 2 |
| Ctrl+Shift+3 | Copy login ID 3 |
| Ctrl+Shift+4 | Copy login ID 4 |
| Ctrl+Shift+5 | Copy login ID 5 |

You can also use **Ctrl+Alt+NumPad1** to **Ctrl+Alt+NumPad5** on a numeric keypad.

Once you have copied a login ID, use **Ctrl+V** to paste it into the login field.

## Basic and Premium

Key2Pass is available in two licence tiers.

| Function | Basic | Premium |
|---|---|---|
| Generate passwords | Yes | Yes |
| Create and edit aliases | Yes | Yes |
| Number of aliases permitted by the licence | 10 | No licence-based limit |
| Manage login IDs | Up to 5 | Up to 5 |
| Back up vault | Yes | Yes |
| Restore vault | Yes | Yes |
| Verify backup | Yes | Yes |
| Sync import | Yes, within licence limits | Yes |
| Sync export | No | Yes |

Basic is free and can be used without purchasing Premium.

Premium is intended for users who need more aliases or want to transfer their data to other Key2Pass installations, including iPhone and iPad.

### Purchasing Premium

You can initiate a Premium purchase through the application's licence function under **Settings** or **About Key2Pass**.

Microsoft Store displays the current price and payment information before the purchase is completed.

After purchasing, check that Key2Pass displays the **Premium** licence tier.

### Licences and backups

A vault backup is not proof that you have purchased Premium.

If you restore a vault previously used with Premium, the licence entitlement is verified separately.

A Basic installation can restore a vault from a Premium installation, but the Basic licence restrictions still apply. Consequently, not all restored aliases may be available for password generation until a valid Premium entitlement is present.

### Licence terms

Key2Pass for Windows is distributed through Microsoft Store and is subject to Microsoft's Standard Application License Terms (SALT), together with the supplementary licence terms from Eureka Consulting AB specified in Microsoft Store.

## Synchronisation between installations

Key2Pass uses encrypted sync files to transfer aliases and login IDs between installations.

Synchronisation is performed manually. Key2Pass does not use a central cloud service to keep your installations automatically up to date.

A sync file has the `.k2s` file extension.

### Sync export – requires Premium

1. Open the main window on the Windows installation containing the data you want to transfer.
2. Check that the vault is open and that the licence tier is Premium.
3. Click **Sync export**.
4. Choose where to save the sync file and enter the desired filename.
5. Enter and confirm a strong passphrase for the sync file.
6. Wait until the export is complete.
7. Note the sender's fingerprint if needed.

Then transfer the file to the installation where it is to be imported.

You can choose how to transfer the file, for example using a USB drive or a file transfer service you trust.

**Keep the sync file passphrase safe.** There is no function for recovering a forgotten sync file passphrase.

### Sync import into Windows

Sync import into Windows is used to merge data from different Key2Pass installations.

1. Open the main window on the receiving Windows installation.
2. Check that the vault is open.
3. Click **Sync import**.
4. Select the sync file to import.
5. Enter the sync file passphrase.
6. Respond to any prompts about the sender's identity or previous imports.
7. Wait until the import is complete.
8. Read the application's message about the result.

### How aliases are handled during sync import into Windows

Sync import does not replace the entire receiving Windows vault.

| Situation | Result |
|---|---|
| An alias exists only in the receiving vault | The alias is retained. |
| An alias exists only in the sync file | The alias is imported, provided the import can be completed within the licence limits. |
| The same alias name exists in both locations and generates the same password | The existing local alias is retained. |
| The same alias name exists in both locations but generates different passwords | The existing local alias is retained and the conflict is reported. |

The actual generated password determines whether two aliases with the same name are in conflict.

A sync import should not automatically change the password of an existing local alias.

### Handling an alias conflict

If the application reports that an alias in the sync file generates a different password from the corresponding local alias, you need to decide which password to use.

Check which version of the alias corresponds to the current password for the service.

If you want to replace the local alias with the imported version, you first need to back up the vault and then deal with the local alias before performing another import.

Do not delete the local alias until you have made sure you can restore it if necessary.

### How login IDs are handled

Login IDs are transferred to the corresponding slots in the receiving installation.

A login ID containing a value in the sync file replaces the value in the corresponding slot on the receiving installation.

An empty slot in the sync file, however, does not delete an existing local login ID.

### Synchronising with iPhone and iPad

Key2Pass for iOS is used to generate passwords and use the data created in the Windows version.

1. Create a sync file in Key2Pass Windows.
2. Transfer the file to your iPhone or iPad.
3. Open Key2Pass on the iOS device.
4. Follow the instructions for sync import in the iOS version.
5. Enter the sync file passphrase and respond to any security confirmation prompts.
6. Check that your aliases can be used on the iOS device.

**Sync import into iOS works differently from sync import into Windows.**

After a successful import into iOS, the previously imported set of aliases and login IDs is replaced by the contents of the new sync file.

The Windows version is the primary platform where you create and edit your aliases. When you change the data in Windows, you need to create and import a new sync file to update the iOS device.

### Trusted sync senders

Key2Pass uses the sender's fingerprint to help you verify which installation a sync file comes from.

When importing a file from a previously unknown sender, the application may ask you to approve the sender.

Compare the fingerprint with the one displayed on the sending installation before approving the sender.

Do not approve an unknown sender merely to complete the import.

### Importing a previously used sync file

Key2Pass may alert you that a sync file has been imported before.

There may be legitimate reasons to import a previous sync file again. In that case, read the application's security message and confirm the reimport only if you know that the file is the one you intend to use.

Reimporting a file does not mean that Windows automatically replaces local aliases that conflict with the sync file.

## Backup and restore

Back up your Key2Pass vault regularly.

A backup protects you against events such as computer failure, accidental deletion of data or problems associated with an application update.

**Both Basic and Premium can back up and restore the vault.**

### Backup vault

1. Open the Key2Pass main window.
2. Check that the vault is open.
3. Click **Backup vault**.
4. Choose where to save the backup.
5. Enter a filename.
6. Choose and confirm a strong password for the backup.
7. Wait until the application has completed and verified the backup.
8. Check the application's message about the result.

The backup is saved in a file with the `.k2pb` extension.

The backup password must differ from the vault passphrase.

### The backup's two layers of protection

Key2Pass backs up the vault using two layers of encryption.

The inner layer consists of the encrypted vault. The outer layer is protected by the password you choose when creating the backup.

To restore the backup, you therefore need access to:

- The password you chose for the backup.
- The passphrase the vault had when the backup was created.

**Keep both credentials in a safe place.**

If you subsequently change the vault passphrase, previous backups remain protected by the passphrase that applied when each backup was created.

### Verify backup

The **Verify backup** function is available under **Settings**.

Use it to check that a backup can be read and that its contents are supported for restoration.

1. Open **Settings**.
2. Select **Verify backup**.
3. Select the backup to check.
4. Enter the passwords or passphrases requested by the application.
5. Read the verification result.

Verification does not change your current vault.

**Successful verification does not confirm that the backup contains your latest changes.** Therefore, also check when the backup was created and that it corresponds to the contents you want to be able to restore.

### Restore vault

Use this function if you want to restore a previously backed-up vault, for example after changing computers or losing access to your current data.

1. Launch Key2Pass and open the vault.
2. Back up the current vault if it contains data you want to retain.
3. Click **Restore vault** in the main window.
4. Select the backup to restore.
5. Enter the backup password.
6. If necessary, enter the passphrase the backed-up vault had when the backup was created.
7. Wait while the application prepares and verifies the contents.
8. Read the summary and confirmation carefully.
9. Confirm the restoration if you want to replace the current vault.
10. After restoration, check that the vault can be opened and that your aliases and login IDs are available.

**Important:** Restoration replaces the current vault. It does not merge the contents with the existing vault.

After a successful restoration, the previous vault is normally deleted automatically. You should therefore not expect to be able to undo the restoration without a separate backup.

Do not shut down the computer while restoration is in progress.

### Restoring from older backups

Key2Pass also supports restoration from compatible older portable backups in JSON format.

Use **Restore vault** and select the older backup.

Depending on the backup format, you may need to enter its password and choose a new passphrase for the restored vault.

Older backup formats do not always provide the same means of verifying origin and completeness as the current backup format.

Therefore, read the application's information about the older backup before approving the restoration.

### If restoration fails

Read the application's error message and follow any recovery instructions.

If the application indicates that manual recovery is required, you should:

- Retain all vault files.
- Retain both previous and new passphrases.
- Retain all backups.
- Contact support before attempting to delete or replace any files.

### The difference between a backup and a sync file

| | Backup | Sync file |
|---|---|---|
| File extension | `.k2pb` | `.k2s` |
| Primary purpose | Restoring a Windows vault | Transferring data between installations |
| Can be created with Basic | Yes | No |
| Can be created with Premium | Yes | Yes |
| Can be used for sync import into iOS | No | Yes |
| Replaces the existing Windows vault on import | Yes | No |

**Use backups to protect your vault and sync files to transfer data between installations.**

### Keeping backups safe

Consider keeping several backups from different points in time.

Keep at least one up-to-date backup on a different physical device or in a secure storage location other than the computer where Key2Pass is used.

Regularly check that the backups can be read and that you still have access to the necessary passwords and passphrases.

## Settings and About Key2Pass

Right-click the Key2Pass icon in the system tray and select **Settings**.

Here you can manage, among other things:

- How long generated passwords remain available on the clipboard.
- The default password generation setting.
- The application language.
- Visual theme and high contrast.
- Licence information and upgrading to Premium.
- Vault security settings.
- Backup verification.

### Vault encryption

Under **Settings → Vault encryption**, you will find functions for managing vault security.

#### Change passphrase

With **Change passphrase**, you can change the passphrase for your existing vault.

The application requests the current passphrase and the new passphrase with confirmation.

Changing the vault passphrase should not change the passwords generated from your aliases.

Previous backups, however, remain protected by the passphrase that applied when they were created.

#### Rotate KDF

KDF stands for *Key Derivation Function*, the function used to derive cryptographic keys from a passphrase.

With **Rotate KDF**, you can renew the vault's key derivation parameters.

The application requests the vault passphrase and confirmation before performing the operation.

The current KDF parameters are displayed in the main window. More resource-intensive parameters can increase resistance to attempts to guess the vault passphrase, but may also make opening the vault slower.

KDF rotation should not change the passwords generated from your aliases.

> **Important:** Create an up-to-date backup and check that it can be restored before changing the vault passphrase or performing KDF rotation. If such an operation fails or is interrupted, the vault may become inaccessible in exceptional cases. Do not shut down the computer while the operation is in progress.

### Synchronisation security settings

You can display the installation's sync fingerprint to help the recipient of a sync file verify the sender's identity.

You can also reset the list of trusted sync senders.

After such a reset, previously approved senders need to be approved again.

Resetting trusted senders is a security measure, not a way to bypass an import error or an alias conflict.

### About Key2Pass

Right-click the Key2Pass icon and select **About Key2Pass**.

Here you will find information about the application, its current version and licence tier, as well as access to support and, where applicable, Premium purchasing.

Always check the licence status in the application itself after a purchase or reinstallation.

## Troubleshooting

| Problem | Check first |
|---|---|
| The Key2Pass icon is not displayed | Check that the application is running and that the icon is not among the hidden Windows system tray icons. |
| Ctrl+Shift+P does not work | Check that Key2Pass is running and that the shortcut is not being used by another application. |
| An alias is not found | Check spelling, uppercase and lowercase letters, and that the correct vault is open. |
| An alias cannot be used | Check vault status, licence tier and whether the alias is available for password generation. |
| A generated password does not work | Check that the correct alias is being used and whether it has recently been edited or replaced. |
| The password cannot be pasted | Check that the clipboard timeout has not expired and that the correct input field is selected. |
| The vault cannot be opened | Check that the correct passphrase is being used. Do not delete the vault files. |
| No more aliases can be created | Check whether the Basic licence limit has been reached. |
| Sync export is disabled | Check that the vault is open and that the licence tier really is Premium. |
| Sync import fails | Check the sync file, correct passphrase, licence restrictions and the application's error message. |
| Sync import reports alias conflicts | Check whether aliases with the same name generate different passwords. |
| The sender of a sync file cannot be verified | Compare the fingerprint with the sending installation. |
| iOS cannot import a sync file | Check that the file is intended for sync import, that the correct passphrase is used and that the sender is handled correctly. |
| Premium is not displayed after purchase | Check the Microsoft Store account and the application's verification of the licence entitlement. |
| The backup cannot be verified | Check the file, backup password and, where applicable, the original vault passphrase. |
| Restoration fails | Read the error message. Retain vault files, backups and passphrases. |
| The application indicates that manual recovery is required | Stop attempting repairs yourself and contact support. |

### If a password no longer works

If a previously working password is no longer accepted by a service, first check that you are using the correct alias.

Also check whether the alias has recently been edited, whether a different vault has been restored or whether you are using a different Key2Pass installation than before.

Do not change the alias's PIN, domain or password policy in an attempt to reproduce a previous password without first backing up your current data.

### If the application requires recovery

If Key2Pass reports that the vault or a previous sync operation requires recovery, follow the application's instructions.

Do not delete vault files or uninstall the application as a first attempt to resolve the problem.

If the problem persists, note the application version, Windows version, what you were doing and the exact error message.

**Never send your vault passphrase, backup passwords, sync file passphrases, PINs or generated passwords to support.**

## Security and privacy

Key2Pass is designed for local password generation.

The passwords used for your logins are generated whenever you need them. They are not stored as a traditional list of ready-made passwords in the Key2Pass vault.

Instead, the vault contains the data needed to reproduce the passwords.

### Recommendations for secure use

- Use a strong and unique passphrase for the vault.
- Keep the passphrase in a safe place, separate from your computer.
- Use long generated passwords where the service permits them.
- Choose unique aliases for different logins.
- Do not share PINs or other password-determining data with unauthorised persons.
- Do not change working aliases without a specific need.
- Close the vault when you do not want its functions to be available.
- Lock Windows when you leave your computer.
- Be careful with clipboard history and clipboard synchronisation.
- Back up the vault regularly.
- Verify the sender's fingerprint when importing sync files.
- Use multi-factor authentication with services that offer it.
- Keep Windows and Key2Pass up to date.

Key2Pass cannot protect you against every risk on a computer infected with malware or where unauthorised persons have access to your Windows session.

### Local storage and communication

Key2Pass does not need to send your aliases or generated passwords to a central service in order to generate passwords.

You decide whether and how to transfer backups and sync files to other storage locations or devices.

Microsoft Store and Windows may process information in accordance with their respective terms and privacy policies, for example in connection with installation, updates and licence management.

Further information is available in the separate Key2Pass privacy policy on the support page.

## Updates and support

Microsoft Store may offer updates to Key2Pass.

Create an up-to-date backup before major application updates and make sure you have access to the necessary passwords and passphrases.

Normally, install the new version without uninstalling the existing version first.

### Uninstallation

If you no longer want to use Key2Pass, you can uninstall the application through the Windows settings for installed apps.

**Uninstalling the application or resetting its local data may cause you to lose access to your vault.**

Therefore, always back up the vault before uninstalling the application if you want to be able to use your aliases again later.

Backups and sync files that you have saved in other storage locations must be managed separately.

### Support

For questions, bug reports and feedback: **[contact@eureka.nu](mailto:contact@eureka.nu)**.

Please include the application version, Windows version and a brief description of the problem, but never include confidential information.

### Documents and links

- [Key2Pass – Swedish support page for Windows](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Swe/)
- [Key2Pass – Swedish support page for iPhone and iPad](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Swe/)
- [Key2 platform support page](https://per-ake-olsson.github.io/Support/)

The Key2Pass support pages provide current user manuals, privacy policies and downloadable test material.
