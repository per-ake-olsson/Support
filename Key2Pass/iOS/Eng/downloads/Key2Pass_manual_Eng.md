# Key2Pass iOS – User Manual for iPhone and iPad

**Eureka Consulting AB**  
**English translation – version 2.0 (7 December 2026)**

> **Important before you begin:** Key2Pass for iPhone and iPad is free but requires data transferred from Key2Pass for Windows using an encrypted sync file. **Sync export in Windows requires Premium.**
>
> Key2Pass generates strong passwords when you need them, without requiring you to store or remember the passwords themselves. The data required to recreate the passwords is protected in a local encrypted vault.
>
> The Windows version is the primary platform where you create and maintain your aliases. **A new sync import to iPhone or iPad replaces previously imported aliases and login IDs.**
>
> Always keep an up-to-date backup of your Windows vault in a secure location.

## Purpose

Key2Pass helps you use strong passwords without having to remember the passwords themselves. Instead, you use an **alias**, a name that you choose and associate with, for example, a website, service or user account.

Key2Pass generates the password locally when you need it. As long as the password generation parameters remain unchanged, the same password can be recreated on Windows, iPhone and iPad.

The Windows version is the primary platform. This is where you create and edit aliases, manage login IDs and back up your vault.

Key2Pass for iPhone and iPad complements the Windows version. The app is used to generate passwords and copy login IDs based on data that you have transferred from Windows.

This manual applies to **Key2Pass for iPhone and iPad**. For Windows installation, alias management, Premium purchases, sync export and backup, see the [**Windows user manual**](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Eng/downloads/Key2Pass_manual_Eng).

## Contents

1. [Before you begin](#before-you-begin)
2. [Installation](#installation)
3. [First launch and sync import](#first-launch-and-sync-import)
4. [Updating from an earlier version](#updating-from-an-earlier-version)
5. [Generating passwords – daily use](#generating-passwords--daily-use)
6. [Using login IDs](#using-login-ids)
7. [Synchronization with Windows](#synchronization-with-windows)
8. [Settings and About Key2Pass](#settings-and-about-key2pass)
9. [Backup and restoration](#backup-and-restoration)
10. [Troubleshooting](#troubleshooting)
11. [Security and privacy](#security-and-privacy)
12. [Updates and support](#updates-and-support)

## Before you begin

You need a compatible iPhone or iPad with Key2Pass installed.

To use your own aliases, you also need Key2Pass for Windows with **Premium**, together with an encrypted sync file that you transfer to your iPhone or iPad yourself.

**Key2Pass for iPhone and iPad does not require a separate Premium purchase.**

After a successful sync import, you do not need to keep your Windows computer running or be connected to the internet to generate passwords.

### Basic concepts

| Term | Meaning |
|---|---|
| Alias | A name that identifies a password. Aliases are created and edited in Windows. |
| Login ID | A stored username, email address or equivalent login credential. |
| Vault | The local encrypted storage of your aliases and other protected data. |
| Sync file | An encrypted file for transferring aliases and login IDs from Windows. |
| Transfer passphrase | The passphrase you choose when creating the sync file in Windows and which is required during import. |
| Sync fingerprint | An identifier used to verify the sender of a sync file. |
| Clipboard | A temporary storage location in iOS or iPadOS for data that you copy and paste. |

The transfer passphrase for the sync file is not the same as the passwords that Key2Pass generates for your logins. It does not have to be the same as the passphrase protecting the Windows vault either.

### Prepare your Windows computer

1. Install and start Key2Pass for Windows.
2. Create the aliases you want to use.
3. If necessary, register the login IDs that you want to be able to copy on your iPhone or iPad.
4. Verify that password generation works in Windows.
5. Check that the license level is **Premium**.
6. Select **Sync export** in the main window and create an encrypted sync file (`.k2s`).
7. Enter and confirm a strong transfer passphrase for the sync file.
8. If necessary, make a note of the Windows installation's sync fingerprint.
9. Transfer the sync file to your iPhone or iPad, for example to the **Files** app.

Keep the transfer passphrase separate from the sync file.

More information about creating aliases, purchasing Premium and performing sync exports is available in the Windows user manual.

### Test Key2Pass before you start using the app

Downloadable test material is available on the Key2Pass support page, allowing you to try password generation and the use of login IDs without first creating your own sync file in Windows.

1. Download the test material from the support page.
2. Open the ZIP file and save the sync file and test documentation in a suitable location in the **Files** app.
3. Import the sync file according to the instructions in the next section.
4. Use the transfer passphrase specified in the test documentation.
5. Verify that the generated passwords match those in the test documentation.

**Please note:** If you already use Key2Pass on your iPhone or iPad, a successful import of the test material will replace your previously imported aliases and login IDs.

Therefore, make sure that you have access to an up-to-date sync file containing your own data before importing the test material.

The test data is intended for testing purposes only and must not be used for actual logins.

## Installation

1. Open the **App Store** on your iPhone or iPad.
2. Search for **Key2Pass** and check that you have selected the correct app from **Eureka Consulting AB**.
3. Select **Get** and install the app.
4. Start Key2Pass when the installation is complete.
5. Make your encrypted sync file available on the device, for example in the **Files** app.
6. Continue with sync import as described in the next section.

The appearance of the app and system dialogs may vary between different devices and versions of iOS and iPadOS.

## First launch and sync import

Key2Pass uses a local encrypted vault based on the Key2Vault security platform.

With a new installation, you need to import the data that will be used for password generation.

Unlike the Windows version, you do not need to choose and remember a separate passphrase for the local iOS vault. The app manages vault protection using the device's secure storage.

However, you need to enter the transfer passphrase that was used when the sync file was created in Windows.

### Import sync export from Windows

1. Open **Settings** using the gear icon in Key2Pass.
2. Select **Import sync export from Windows**.
3. Locate and select the sync file that you have transferred to the device.
4. Enter the sync file's transfer passphrase.
5. If you want to check the passphrase you have entered, you can use the eye icon in the input field.
6. Confirm the passphrase.
7. If the app displays a sync fingerprint for a new or changed sender, verify the sender's identity before approving the import.
8. Read and confirm any additional prompts regarding the import.
9. Wait until the app has verified and imported the sync file.
10. Return to the main view and try generating a password for one of your aliases.

Do not close the app while the import is in progress.

It is a good idea to verify that some of the imported aliases generate the same passwords as the corresponding aliases in Windows.

### Verify the sync fingerprint

The sync fingerprint is used to verify the sender's identity for sync files that support this feature.

It is not a biometric fingerprint and is unrelated to Touch ID or Face ID.

If Key2Pass asks you to approve a sender:

1. Check the sync fingerprint displayed in the import dialog.
2. Compare it with the sender's sync fingerprint in Key2Pass for Windows.
3. Approve the sender only if the fingerprints match and you recognize the sender.

Preferably, compare the fingerprints through a separate trusted channel.

### If the import fails

Check that you have selected the correct sync file and entered the correct transfer passphrase.

Also check that the sync file is complete and that any prompts regarding the sender's identity have been handled correctly.

If the problem persists, you can create a new sync export from Windows and try again.

Do not delete the app's local data or reset trust in sync senders simply to bypass an import error.

## Updating from an earlier version

Key2Pass now uses the Key2Vault security platform to manage its local encrypted vault.

If you update from an earlier version of Key2Pass, your previously imported data may still be stored in the older local database.

### Before you update

1. Check that you have access to your Key2Pass installation in Windows.
2. Make sure that the Windows vault contains your current aliases and login IDs.
3. Create an up-to-date backup of the Windows vault.
4. Update Key2Pass for Windows if necessary.
5. Create a new sync export from Windows.
6. Transfer the sync file to your iPhone or iPad.
7. Install the new iOS version without first uninstalling the existing app.

### Switch to the new vault

When Key2Pass detects that you are using an older local database, the app may offer you the option of switching to the new vault.

You can choose to make the transition immediately or select **Later** and continue using the previous database for the time being.

If you choose to make the transition:

1. Select **Switch to the new vault**.
2. Select the current sync export from Windows.
3. Enter the sync file's transfer passphrase.
4. Follow the app's instructions and confirm the transition.
5. Wait until the new vault has been imported, opened and verified.

The previous local database is automatically deleted after the new vault has been opened and verified. If deletion cannot be completed, the app may display additional instructions.

If you select **Later**, you can make the transition at a later time under **Settings**.

### Verify the result

**The transition to the new vault should not in itself change your existing generated passwords.**

The new vault is based on the data contained in the imported sync export from Windows.

If the data in Windows has changed since your previous iOS import, the new import will reflect those changes.

It is a good idea to check some of your existing aliases after the transition.

Windows remains the primary platform for future synchronization, backup and restoration.

## Generating passwords – daily use

Key2Pass generates passwords locally on your iPhone or iPad based on the aliases and associated data imported from Windows.

You do not need to enter the alias's PIN code, domain or password policy when generating a password. The app uses the imported data required to recreate the password.

### Generate a password by entering an alias

1. Open Key2Pass.
2. Enter the name of the alias associated with the relevant login.
3. Tap **Generate password**.
4. Key2Pass generates the password and copies it to the device's clipboard.
5. Switch to the app or website where you want to log in.
6. Paste the password into the relevant password field.

Alias names are **case-sensitive**. This means that, for example, `MinButik` and `minbutik` are not the same alias.

If the alias cannot be found, check the spelling and make sure that you are using the correct combination of uppercase and lowercase letters.

### Display and select aliases

You can use the eye icon next to the alias field to switch between hidden and visible alias display.

When alias display is enabled, you can also select an alias from the list of imported aliases.

1. Tap the eye icon to enable alias display.
2. Open the **Select an alias** list.
3. Select the desired alias.
4. Tap **Generate password**.
5. Switch to the relevant login and paste the password.

Use hidden alias display if you do not want the alias name to be visible to people around you.

### Clipboard

The generated password is copied to the device's clipboard and remains available for a limited time.

Under **Settings**, you can choose how long the password remains available before Key2Pass attempts to clear the clipboard.

If the password is no longer available on the clipboard, you need to generate it again.

iOS, iPadOS and other applications may handle copied data separately, for example through Apple's features for sharing clipboard content between devices.

Please note that automatic clipboard clearing cannot guarantee that data already copied to other apps or devices will also be deleted.

### Change a password

Key2Pass for iPhone and iPad does not provide functionality for creating, editing or deleting aliases.

If you need to change a password:

1. Modify the alias in Key2Pass for Windows.
2. If necessary, change the password with the relevant service.
3. Verify that the new password works.
4. Create a new sync export from Windows.
5. Import the sync file on your iPhone or iPad.

Key2Pass does not automatically change passwords with external services.

## Using login IDs

Key2Pass can manage up to five login IDs, such as usernames or email addresses that you frequently use when logging in.

These are registered in Windows and transferred to your iPhone or iPad together with your aliases.

The available imported login IDs are displayed in the app's main view.

### Copy a login ID

1. Open Key2Pass.
2. Select the login ID you want to use.
3. The login ID is copied to the device's clipboard.
4. Switch to the relevant app or website.
5. Paste the data into the username field or equivalent.

You can then return to Key2Pass and generate the password for the relevant login.

Login IDs are provided to make data entry quicker. You need to keep track of which login ID should be used for each service.

### Change login IDs

If you want to add, change or remove a login ID, you do this in the Windows version.

Then create a new sync export and import it on your iPhone or iPad.

## Synchronization with Windows

Key2Pass uses encrypted sync files to transfer aliases and login IDs from Windows to iPhone and iPad.

Synchronization is performed manually. Key2Pass does not use a central cloud service to automatically keep your installations up to date.

### When do you need to create a new sync file?

Create and import a new sync file when, for example, you have:

- Created new aliases in Windows.
- Modified existing aliases.
- Deleted aliases.
- Added, changed or removed login IDs.
- Restored the Windows vault from a backup and want to update your iOS devices.

If you use both an iPhone and an iPad, you need to import the new sync file on each device.

### Update your imported data

1. Create an up-to-date sync export in Key2Pass for Windows.
2. Transfer the sync file to your iPhone or iPad.
3. Open **Settings** in Key2Pass.
4. Select **Import sync export from Windows**.
5. Select the sync file and enter the transfer passphrase.
6. Handle any prompts regarding the sender's identity or previous imports.
7. Confirm that the local data is to be replaced.
8. Wait until the import has been completed and verified.

### How data is handled during sync import

Unlike sync import between two Windows installations, sync import to iOS is used to replace the previously imported set of aliases and login IDs.

| Situation | Result after a successful sync import to iOS |
|---|---|
| A new alias is included in the sync file | The alias becomes available on the device. |
| An existing alias has been modified in Windows | The alias's imported data is replaced with the new data. |
| A previously imported alias is missing from the new sync file | The alias is removed from the local set. |
| A login ID has been changed in Windows | The new value becomes available on the device. |
| A login ID has been removed in Windows | The previously imported value is removed. |

The local set of aliases and login IDs therefore reflects the contents of the most recently successfully imported sync file.

Inactive aliases are not intended to be used for password generation on iOS.

### Import a previously used sync file

If you select a sync file that has previously been imported, Key2Pass may notify you of this and request explicit approval before continuing with the import.

This may be relevant, for example, if you have first imported test material and then want to return to your own data using a previously used sync file.

Make sure that you really want to return to the data contained in the selected sync file before approving the import.

### Older export files

The new vault uses sync exports from Windows for import and restoration.

Portable databases from earlier versions of Key2Pass and Windows vault backups cannot be imported directly into the new iOS vault.

If you have an older backup, you first need to restore the data in a suitable Windows installation and then create a new sync export.

Preferably, use an up-to-date sync export from the current Windows version.

### Differences between Windows and iOS

| Feature | Windows | iPhone and iPad |
|---|---|---|
| Generate passwords | Yes | Yes |
| Use login IDs | Yes | Yes |
| Create and edit aliases | Yes | No |
| Delete individual aliases | Yes | No |
| Register and edit login IDs | Yes | No |
| Sync import | Yes | Yes |
| Sync export | Yes, with Premium | No |
| Back up the vault using Key2Pass | Yes | No |
| Restore local data from a sync file | See the Windows user manual | Yes |
| Separate Premium purchase | Yes | No |

Windows is the primary platform for maintaining your data. iPhone and iPad are used for password generation and the use of imported login IDs.

## Settings and About Key2Pass

Open **Settings** using the gear icon in the main view.

Here you will find settings and features for, among other things:

- App language.
- Importing sync exports from Windows.
- Clipboard timeout.
- Information about the local vault.
- Management of trusted sync senders.
- Information about Key2Pass.

The features displayed may depend on the app's current storage status.

### App language

Key2Pass can use either Swedish or English for the app's menus, buttons and messages.

The language setting does not affect the passwords generated.

### Clipboard timeout

The **Clipboard timeout (seconds)** setting allows you to choose how long a generated password remains available on the clipboard.

Choose a duration that gives you enough time to switch to the relevant login and paste the password.

A shorter duration normally reduces the time during which the password is available on the clipboard.

### Reset trust in sync senders

Key2Pass can remember previously approved sync senders.

Under Settings, there is a feature for resetting trust in sync senders when necessary.

This may be relevant, for example, if you have changed your Windows installation and want to establish new trust in the sender.

After resetting trust, you may need to approve the sender's identity again during the next sync import.

**Do not reset trust simply to bypass a security warning.** Always check why a previously approved sender's identity has changed.

### About Key2Pass

Under **About Key2Pass**, you will find information about the app.

Use the version information when contacting support.

## Backup and restoration

Key2Pass for iPhone and iPad is not the primary platform for backing up your aliases and login IDs.

Since this data is created and maintained in Windows, you do not normally need to create a separate Key2Pass backup on your iPhone or iPad.

### Back up in Windows

Use the **Back up vault** feature in Key2Pass for Windows to create backups of your Windows vault.

Keep your backups and associated passwords and passphrases in a secure location.

A sync file is intended for transferring data between installations and does not replace a complete backup of the Windows vault.

### Restore on a new iPhone or iPad

If you change devices or need to reinstall Key2Pass, you can recreate your local data using a sync export from Windows.

1. Install Key2Pass on the new device.
2. If necessary, create an up-to-date sync export from Windows.
3. Transfer the sync file to the device.
4. Open **Settings** in Key2Pass.
5. Import the sync file and enter the transfer passphrase.
6. Verify that your aliases and login IDs are available.
7. Try generating some of your existing passwords.

You do not need to transfer the old iOS vault to recreate the data on the new device.

### If the local vault cannot be opened

If Key2Pass cannot open or verify the local vault, password generation may temporarily become unavailable.

The app may then display recovery instructions under **Settings**.

Start by:

1. Making sure that your iPhone or iPad is unlocked.
2. Opening **Settings** in Key2Pass.
3. Selecting **Try opening the existing vault again**, if the feature is displayed.
4. Waiting until the app has checked the vault.

If the vault still cannot be opened, you may need to recreate it from a sync export from Windows.

Follow the app's instructions for recreating the vault and select an up-to-date sync file.

Verify that password generation works when recovery is complete.

### Important during recovery

Do not uninstall the app or delete its local data as the first step when encountering a storage or import problem.

First make sure that you have access to your current data in Windows and a working sync export.

If you are unsure how to proceed, contact support.

## Troubleshooting

| Problem | Check first |
|---|---|
| No aliases are available | Make sure that a sync file from Windows has been imported and verified. |
| The alias cannot be found | Check the spelling, uppercase and lowercase letters, and that the alias is included in the imported sync file. |
| A password differs from the password generated in Windows | Make sure that you are using the correct alias and have imported an up-to-date sync file from the correct Windows installation. |
| A new alias from Windows is missing | Create and import an up-to-date sync export. |
| A deleted alias is still present | Check that a new sync file has been imported after the alias was deleted in Windows. |
| Login IDs are missing or out of date | Check the data in Windows and import a new sync file. |
| The password cannot be pasted | Generate the password again and check the clipboard timeout setting. |
| The sync file cannot be found | Check where the file has been saved in the Files app. |
| Sync import fails | Check the sync file, transfer passphrase and any security messages. |
| The sender's fingerprint has changed | Verify the sender's identity in Windows before approving the import. |
| A previously imported sync file is detected | Make sure that you really want to return to the data contained in the selected file. |
| An older portable database cannot be imported | If necessary, restore the data in Windows and create an up-to-date sync export. |
| Password generation is paused | Follow the instructions for opening or recreating the vault under Settings. |
| Sync import or recovery takes time | Allow the app to complete the operation before trying again. |

If a password does not work with the relevant service, you should first check the corresponding alias in Windows.

Do not modify a working alias in Windows simply to try to resolve a sync import problem on iOS.

If the problem persists, make a note of the app version, device model, iOS/iPadOS version, what you were doing and any error message displayed.

**Never** send PIN codes, vault passphrases, transfer passphrases, generated passwords or other sensitive information to support.

## Security and privacy

- Key2Pass generates passwords locally on your iPhone or iPad and does not require an external cloud service for password generation.
- Generated passwords are not stored as ready-to-use passwords in the Key2Pass vault.
- Imported data is protected in a local encrypted vault.
- Use a secure device passcode and keep your iPhone or iPad up to date.
- Protect your sync files and associated transfer passphrases.
- Verify the sender's sync fingerprint when requested by the app.
- Do not approve unknown or unexpected sync senders.
- Exercise caution when using features that share clipboard content between devices.
- Avoid pasting sensitive passwords into notes, messages or other documents.
- Use multi-factor authentication wherever possible.
- Keep up-to-date backups of the Windows vault in a secure location.

Key2Pass does not collect your aliases, login IDs or generated passwords through the password generation function.

Apple, App Store and other services that you choose to use may process data in accordance with their respective terms and privacy information.

More information is available in the [**privacy policy for Key2Pass iOS**](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Eng/downloads/Key2Pass_integritetspolicy_Eng).

## Updates and support

App updates are provided through the App Store.

Before major app updates, you should make sure that you have an up-to-date backup of the Windows vault and access to a working sync export.

Normally, install the new version without first uninstalling the existing app.

### Uninstallation

If you no longer want to use Key2Pass, you can delete the app from your iPhone or iPad.

**Uninstalling the app or deleting its local data may result in loss of access to the local vault.**

Therefore, make sure that you have access to your data in Windows before uninstalling the app if you want to be able to use Key2Pass again at a later time.

Sync files and other material that you have saved in the Files app or in other storage locations must be managed and deleted separately.

### Support

For questions, error reports and feedback: **[contact@eureka.nu](mailto:contact@eureka.nu)**.

Please include the app version, device model, iOS/iPadOS version and a brief description of the problem, but never include confidential information.

### Documents and links

- [Key2Pass – English support page for iPhone and iPad](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Eng/)
- [Key2Pass – Windows user manual](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Eng/downloads/Key2Pass_manual_Eng)
- [Key2Pass – English support page for Windows](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Eng/)
- [Privacy policy for Key2Pass iOS](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Eng/downloads/Key2Pass_integritetspolicy_Eng)
- [Key2 platform support page](https://per-ake-olsson.github.io/Support/)

The Key2Pass support pages provide up-to-date user manuals, privacy policies and downloadable test material.
