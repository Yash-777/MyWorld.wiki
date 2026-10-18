💻 Installation for Windows

 * Download the Installer:
    * Navigate to the official [Sourcetree Website](https://www.sourcetreeapp.com/).
    * Click Download for Windows, accept the Atlassian Software License Agreement, and save the .exe file.
 * Run the Setup:
    * Locate the downloaded file (e.g., SourcetreeSetup.exe) in your Downloads folder, double-click it, and run it.
 * Registration & Atlassian Account:
    * The installer will ask you to connect an Atlassian (Bitbucket) account.
    * Log in if you have one, create a free account, or click Skip if the installer allows it.
 * Pick Tools (Git & Mercurial):
    * Sourcetree will check for Git. If you already have Git installed on your system, select "Use system Git". If not, allow it to download Git.
    * Uncheck Mercurial unless your workflow specifically requires it, as it is a legacy component. Click Next.
 * Preferences & SSH Keys:
    * Enter your global Git preferences: your Name and Email Address (these will be attached to your code commits).
    * When prompted to load or generate an SSH key, click No. You can safely configure SSH keys later within the app if needed.
 * Finish: Click Next to complete the setup. Sourcetree will open automatically.

🍏 Installation for macOS

 * Download the Application:
    * Go to the official Sourcetree Website and click Download for Mac OS X.
 * Install the App:
    * Locate the downloaded .zip or .dmg file and open it.
    * Drag and drop the Sourcetree icon directly into your Applications folder.
 * Initial Launch & Security (If Prompted):
    * Open Sourcetree from your Applications folder.
    * Note: If macOS blocks it with a security warning, go to System Settings > Privacy & Security and click Open Anyway.
 * Setup and Account Link:
    * Agree to the customer terms.
    * Connect your hosting account (such as GitHub or Bitbucket) by signing in via HTTPS/OAuth, or skip this step to do it later.
 * Configure Default Profile:
    * Enter the Name and Email you want associated with your Git commits, then click Done.
----

When opened first terminal
```
'C:\WINDOWS\system32\drivers\etc\hosts' -> '/etc/hosts'
'C:\WINDOWS\system32\drivers\etc\protocol' -> '/etc/protocols'
'C:\WINDOWS\system32\drivers\etc\services' -> '/etc/services'
'C:\WINDOWS\system32\drivers\etc\networks' -> '/etc/networks'
```

When i push for the first time:
<img width="905" height="465" alt="image" src="https://github.com/user-attachments/assets/7cf764d2-eafa-4290-9e91-0f06605d121e" /> select checkbox always use this for now.
<img width="515" height="477" alt="image" src="https://github.com/user-attachments/assets/789641a0-ec12-4b5c-9f72-f826f5746e90" />


----

#### Git Clone

When you clone a repository, the files from the remote repository are downloaded to your computer, and a connection is created.
This connection requires you to add credentials. You can either use SSH or HTTPS. SSH is recommended.

Clone with SSH/HTTPS:

```cmd
SSH:   git clone git@gitlab.com:gitlab-tests/sample-project.git
HTTPS: git clone https://gitlab.com/gitlab-tests/sample-project.git

# Clone to Specific Branch # With user as `Yash-777`
git clone -b <feature-branch-Name> git@gitlab.com:gitlab-tests/sample-project.git
git clone -b <feature-branch-Name> https://Yash-777@gitlab.com/gitlab-tests/sample-project.git
```

<details>
  <summary>Sourcetree <code>Add Account</code>, <code>File Status - filter</code>, <code>Max Diff - Size Limit</code></summary>
  
----

  | <img src="https://wac-cdn.atlassian.com/dam/jcr:f32681c1-355d-4806-b29c-319b0c6ecb06/Sourcetree-blue.svg?cdnVersion=346" loading="lazy" height="30px" alt="Sourcetree logo"> |
  | :-- |
  | Sourcetree - Remote repositories + Add an Account |
  | ![image](https://github.com/Yash-777/MyWorld/assets/17373064/09e6eb2b-ce51-4c0c-bad9-92b41668ac10) |
  | The File Status tab shows all changes as observed by Git. Additionally, you can filter this tab & check your current filter. |
  | ![](https://i.sstatic.net/KmOQK.png) |
  | Change The Maximum Lines And Size In Options:<br/>`Tools > Options > Diff` - `Change Max Diff Line Count And Change Size Limit (Text)` |
  | ![image](https://github.com/user-attachments/assets/482200c0-5d24-48d5-b82f-35b287ed0f17) |

</details>


> [Configure SSH and two-step verification](https://support.atlassian.com/bitbucket-cloud/docs/configure-ssh-and-two-step-verification/#SetupanSSHkey-Step2.Addthekeytothessh-agent.1) SSH Client Keys

The URL you use to access a repository depends on the connection protocol (HTTPS or SSH) and the distributed version control system. You can find your repository-specific URLs from the repository Source page. The following table shows these URL formats:


<!--StartFragment-->
HTTPS | `https://<repo_owner>@bitbucket.org/<accountname>/<reponame>.git`
-- | --
SSH | `git@bitbucket.org:<repo_owner>/<reponame>.gitor`<br/>(or)<br/>`ssh://git@bitbucket.org/<repo_owner>/<reponame>.git`

<!--EndFragment-->


<details>
  <summary>HTTPS - Clone using the web URL. <code>https://github.com/Yash-777/commons-lang</code></summary>
  
----

| Git Repo- Clone - with HTTPS | SourceTree - Tools -> Options -> Authentication |
| -- | -- |
| ![image](https://github.com/user-attachments/assets/55b3f801-9b0a-4689-afb3-be61021983c8) | ![image](https://github.com/Yash-777/MyWorld/assets/17373064/005e2f34-6aba-47ff-81b7-ae418d2b21f0) |


----

When you access Git Repository with this URL(_**` .git`**_): `https://github.com/Yash-777/commons-lang.git` leads to following error:
```
Command: git -c diff.mnemonicprefix=false -c core.quotepath=false --no-optional-locks ls-remote https://github.com/Yash-777/commons-lang.git
Output: 
Error: fatal: unable to access 'https://github.com/Yash-777/commons-lang.git/': Failed to connect to github.com port 443 after 21110 ms: Timed out
```
----

</details>


<details>
  <summary>🔑 <b>SSH - Use a password-protected SSH key. <code>git@github.com:apache/dubbo.git</code>, <code>ssh-keygen -t rsa -f yash777 -C "your_email@example.com"</code></b></summary>

----

| Git Repo- Clone - with SSH | SourceTree - Tools -> Options -> General -> SSH Client Configuration |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/ad1a76dd-c96a-4321-9d4e-529d63221583) <br/> You don't have any public SSH keys in your GitHub account. You can [add a new public key](https://github.com/settings/ssh/new), or try cloning this repository via HTTPS. | <ol><li>SSH Key: Give path to your SSH key</li><li>SSH Client: Change to <b>OpenSSH(/id_rsa)</b> or <b>PuTTY/Plink(/*.ppk)</b></li></ol> ![image](https://github.com/user-attachments/assets/2a0a57fc-8672-4915-98e6-f5675e0ae427) |

----

> 📌 Ensure you have a SSH key first.  Or create one on the command line:

`If you don't have any public SSH keys in your GitHub account`. You can [add a new public key](https://github.com/settings/ssh/new), or try cloning this repository via HTTPS.

🔐 What Is an SSH Host Key Fingerprint?

When a server runs SSH, it has one or more host keys (e.g., `RSA, ECDSA, ED25519`). A fingerprint is a hash (like `MD5, SHA-256`) of one of those public keys, used to represent it in a shorter, readable form.

**`SSH host key fingerprints` : SSH keys allow you to establish a secure connection between your computer and GitLab. SSH fingerprints verify that the client is connecting to the correct host.**

If you're looking to generate an SSH key pair with a specific filename (`yash777`) and a passphrase (for added security), you can use the ssh-keygen command with the following steps:

 1. Open your terminal or command prompt.
 2. Use the ssh-keygen command with the `-t rsa` option to specify RSA as the key type, `-f yash777` to specify the filename, and `-C to add a comment for your key`.
```bash
ssh-keygen -t rsa -f yash777 -C "your_email@example.com"
```
Replace "your_email@example.com" with your actual email address or any comment you want to add.

 3. It will prompt you to enter a passphrase. Type in a passphrase that you can remember but is strong enough to protect your private key.
```mathematica
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```
 4. After entering the passphrase, the key pair will be generated, and you'll see output similar to the following:
```vbnet
Your identification has been saved in yash777.
Your public key has been saved in yash777.pub.
The key fingerprint is:
SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX user@hostname
The key's randomart image is:
+---[RSA 3072]----+
|    . .          |
+----[SHA256]-----+
```
 5. The private key (yash777) and public key (yash777.pub) will be saved in the current directory. The private key (yash777) should be kept secure and not shared, while the public key (yash777.pub) can be distributed to systems where you need to authenticate via SSH.

```cmd
C:\Yashwanth\.ssh>ssh-keygen -t rsa -f yash777 -C "your_email@example.com"
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in yash777
Your public key has been saved in yash777.pub
The key fingerprint is:
SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX your_email@example.com
The key's randomart image is:
+---[RSA 3072]----+
|   . .     .oo   |
|  o . .    .+..  |
| o ++        o o.|
|  .oo       .   o|
+----[SHA256]-----+
```

📂 Resulting Files: After running this command, you’ll have:
 * **`yash777`** → your private key (keep this safe! 🔐)
 * **`yash777.pub`** → your public key (share this with servers/services for SSH access)

🛡️ Security Tips:
 * Never share the private key (`yash777`)
 * Protect it with a passphrase if prompted (extra security)
 * Upload only the .pub file to servers or GitHub, GitLab, etc.

> ✅ **GitLab UI**: When adding an **_SSH key in GitLab_** (**`Edit Profile > SSH Keys > Add new key`**), you should only paste your `public key` — specifically the contents of the **`.pub`** file.

 * File to add: `yash777.pub` ✅ (public key - for secure access to GitLab)
 * File to never add: `yash777` ❌ (this is the private key leads to following error in GitLab UI)

    ⚠️ GitLab UI - Error:
	```
	The form contains the following errors:
	Key type is forbidden. Must be RSA, ECDSA, ED25519, ECDSA_SK, or ED25519_SK
	Key is invalid
	Fingerprint sha256 cannot be generated
	```

----

</details>

SSH tends to be a bit faster, so I'd advise using SSH for your primary account and HTTPS for any other accounts if you're having issues with multiple SSH keys.

----

<details>
  <summary>🔐 SSH Key Setup & Usage for GitLab/GitHub</summary>

----


#### 🔐 SSH Key Setup & Usage for GitLab/GitHub

🌐 What is an SSH Host Key Fingerprint?

An SSH fingerprint is a short representation (`hash`) of a **`server’s SSH public key`**, like:

```
SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

This helps verify you're connecting to the correct server, `preventing man-in-the-middle attacks`.
> SSH keys establish a secure connection. SSH fingerprints confirm you're connecting to the correct host.

----

📌 **Step 1**: Check if You Have an SSH Key
Before setting up SSH access, check if you already have an SSH key:

```bash
ls ~/.ssh
```
Look for files like `id_rsa.pub`, `id_ed25519.pub`, or any custom-named `.pub` file.

You can add public SSH keys in your GitHub<sup>Profile: [SSH and GPG keys](https://github.com/settings/ssh/new)</sup> or GitLab<sup>profile: [Edit Profile → SSH Keys](https://gitlab.com/-/profile/keys)</sup> account.

----

🛠️ **Step 2**: Generate a New SSH Key Pair (Custom Name)

If you're creating a new SSH key pair with a custom filename (`yash777`), follow these steps:

🔧 Terminal Command:
```bash
ssh-keygen -t rsa -f yash777 -C "your_email@example.com"
```
Replace `"your_email@example.com"` with your actual email or any comment to help identify your key.

🧾 Prompt and Example Output:

```plaintext
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in yash777.
Your public key has been saved in yash777.pub.
The key fingerprint is:
SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX your_email@example.com
The key's randomart image is:
+---[RSA 3072]----+
|    . .          |
+----[SHA256]-----+
```

📂 Resulting Files

File | Description
-- | --
yash777 | 🔐 Your private key – keep this safe and secure
yash777.pub | 📤 Your public key – use this to connect to servers and services like GitLab or GitHub


🔒 Security Tips

 * ❌ Never share your private key (`yash777`)
 * ✅ Share only the public key (`yash777.pub`)
 * 🧠 Use a passphrase when generating the key for added security
 * Keep your **`.ssh`** folder and key files permission-restricted (`chmod 600`)


----

🧭 Step 3: Add Your SSH Key to GitLab/GitHub

✅ GitLab Instructions: **`GitLab UI`** → `Edit Profile → SSH Keys → Add new key`

Then:
 * Paste the entire contents of your `yash777.pub` file into the text field.
 * Give it a descriptive title (e.g., "Work Laptop Key")
 * Click Add key

<h3>✅ What to Add vs. ❌ What NOT to Add</h3>

File | Action
-- | --
**`yash777.pub`** / **`id_rsa.pub`** | ✅ Add this – it's your public key
`yash777` / `id_rsa` | ❌ Never add this – it's your 🔐 private key

⚠️ GitLab Error When Adding Private Key: If you mistakenly paste your private key, GitLab will show this error:

```
The form contains the following errors:
Key type is forbidden. Must be RSA, ECDSA, ED25519, ECDSA_SK, or ED25519_SK
Key is invalid
Fingerprint sha256 cannot be generated
```
👉 This happens because GitLab only accepts valid public keys of supported types.


----

</details>

#### [Create New Public and Private Keys](https://www.ionos.com/digitalguide/server/configuration/use-ssh-keys-with-putty/)

Launch `PuTTYgen` from the Windows Programs list and proceed with the following steps.

 * Under "Parameters", increase the "Number of bits in a generated key:" to a minimum value of `2048`.
 * Under "Actions" / "Generate a public/private key pair", click "Generate".
 * You will be instructed to move the mouse cursor around within the PuTTY Key Generator window as a randomizer to generate the private key.
 * Once the key information appears, click "Save private key" under "Actions" / "Save the generated key".
 * Save the private key to the desktop as "id_rsa.ppk".
 * The box under "Key" / "Public key for pasting into OpenSSH authorized_keys file:" contains the public key.

 ![](https://www.ionos.com/digitalguide/fileadmin/DigitalGuide/Screenshots_2022/create-new-public-and-private-keys.png)

-----

> **SourceTree** - Tools - Options - SSH Client configuration - **`yashGit.ppk`**

When you get the following error make sure to add `SSH key` in GITLab UI. or Might be `Okta login issue`

  ```
  git -c diff.mnemonicprefix=false -c core.quotepath=false --no-optional-locks fetch --prune --no-tags origin
  git@gitlab.example.net: Permission denied (publickey).
  fatal: Could not read from remote repository.
  
  Please make sure you have the correct access rights and the repository exists.
  ```

> **SourceTree** - Tools - Add SSH key - Select an SSH key file to load (OpenSSH key format) **`yashGit.pub`**

