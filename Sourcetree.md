
#### Generate SSH key locally. `ssh-keygen -t rsa` or `ssh-keygen`

```
$ ssh-keygen
Generating public/private ed25519 key pair.
Enter file in which to save the key (/c/Users/yash/.ssh/id_edXXXX): yashSSH
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in yashSSH
Your public key has been saved in yashSSH.pub
The key fingerprint is:
SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX yash777@MyID
The key's randomart image is:
+--[ED25519 256]--+
|  .    ....      |
|oB+=X .          |
+----[SHA256]-----+
```

SSH host key fingerprints : SSH keys allow you to establish a secure connection between your computer and GitLab. SSH fingerprints verify that the client is connecting to the correct host.

```
git -c diff.mnemonicprefix=false -c core.quotepath=false --no-optional-locks fetch --no-tags origin
remote: 
remote: ========================================================================
remote: 
remote: Your SSH key has expired.
remote: 
remote: ========================================================================
remote: 
fatal: Could not read from remote repository.

Please make sure you have the correct access rights and the repository exists.
```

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

> **SourceTree** - Tools - Options - SSH Client configuration - **`yashGit.ppk`**

When you get the following error make sure to add `SSH key` in GITLab UI.

  ```
  git -c diff.mnemonicprefix=false -c core.quotepath=false --no-optional-locks fetch --prune --no-tags origin
  git@gitlab.tmecosys.net: Permission denied (publickey).
  fatal: Could not read from remote repository.
  
  Please make sure you have the correct access rights and the repository exists.
  ```

> **SourceTree** - Tools - Add SSH key - Select an SSH key file to load (OpenSSH key format) **`yashGit.pub`**

