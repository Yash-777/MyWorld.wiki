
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

| Sourcetree - Remote repositories + Add an Account |
| -- |
| ![image](https://github.com/Yash-777/MyWorld/assets/17373064/09e6eb2b-ce51-4c0c-bad9-92b41668ac10) |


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
  <summary>SSH - Use a password-protected SSH key. <code>git@github.com:apache/dubbo.git</code>, <code>ssh-keygen -t rsa -f yash777 -C "your_email@example.com"</code></summary>

----

| Git Repo- Clone - with SSH | SourceTree - Tools -> Options -> General -> SSH Client Configuration |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/ad1a76dd-c96a-4321-9d4e-529d63221583) <br/> You don't have any public SSH keys in your GitHub account. You can [add a new public key](https://github.com/settings/ssh/new), or try cloning this repository via HTTPS. | <ol><li>SSH Key: Give path to your SSH key</li><li>SSH Client: Change to <b>OpenSSH(/id_rsa)</b> or <b>PuTTY/Plink(/*.ppk)</b></li></ol> ![image](https://github.com/user-attachments/assets/2a0a57fc-8672-4915-98e6-f5675e0ae427) |

----

> Ensure you have a SSH key first.  Or create one on the command line:

`If you don't have any public SSH keys in your GitHub account`. You can [add a new public key](https://github.com/settings/ssh/new), or try cloning this repository via HTTPS.

**`SSH host key fingerprints`** : SSH keys allow you to establish a secure connection between your computer and GitLab. SSH fingerprints verify that the client is connecting to the correct host.

If you're looking to generate an SSH key pair with a specific filename (yash777) and a passphrase (for added security), you can use the ssh-keygen command with the following steps:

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

----

</details>

SSH tends to be a bit faster, so I'd advise using SSH for your primary account and HTTPS for any other accounts if you're having issues with multiple SSH keys.

----

> **GITLAB** `Edit Profile - SSH Keys - Add new key`

 * Add an SSH key(**`public key (yashGit.pub)`**) for secure access to GitLab. Learn more.
 * When you add private key leads to following error in GitLab UI

	```
	The form contains the following errors:
	Key type is forbidden. Must be RSA, ECDSA, ED25519, ECDSA_SK, or ED25519_SK
	Key is invalid
	Fingerprint sha256 cannot be generated
	```

----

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

