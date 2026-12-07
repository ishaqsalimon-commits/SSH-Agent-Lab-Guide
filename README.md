# SSH Agent Lab Guide

## Objective

Learn how to generate and manage SSH keys using SSH Agent. SSH Agent securely stores your unlocked private keys, allowing you to authenticate with remote systems such as GitHub without repeatedly entering your passphrase.

---

## Step 1: Generate an SSH Key Pair

If you don't already have an SSH key pair, generate one using the following command.

### Command

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

### Explanation

- `ssh-keygen`: Generates an SSH key pair.
- `-t rsa`: Specifies the RSA algorithm.
- `-b 4096`: Specifies a 4096-bit key size.
- `-C`: Adds a comment, usually your email address.

### Expected Output

```text
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa):
```

Press **Enter** to accept the default location.

You will then be prompted to enter a passphrase.

```text
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

Enter a secure passphrase and confirm it.

### Example Output

```text
Your identification has been saved in /home/user/.ssh/id_rsa
Your public key has been saved in /home/user/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:... your_email@example.com
```

Two files are generated:

| File | Description |
|---|---|
| `id_rsa` | Private key. Never share it. |
| `id_rsa.pub` | Public key. Can be shared with GitHub. |

---

## Step 2: Start the SSH Agent

SSH Agent is a background program that manages your unlocked SSH private keys.

Start SSH Agent using:

### Command

```bash
eval "$(ssh-agent -s)"
```

### Expected Output

```text
Agent pid 1234
```

The process ID will be different on your system.

---

## Step 3: Add Your Private Key to SSH Agent

After starting SSH Agent, add your private key.

### Command

```bash
ssh-add ~/.ssh/id_rsa
```

Enter your passphrase when prompted.

### Expected Output

```text
Identity added: /home/user/.ssh/id_rsa
```

Your private key is now loaded into SSH Agent.

### Verify the Loaded Key

Run:

```bash
ssh-add -l
```

This command displays the fingerprints of the SSH identities currently loaded into the agent.

### Display Loaded Public Keys

```bash
ssh-add -L
```

---

## Step 4: Copy Your Public Key

To display your public key, execute:

### Command

```bash
cat ~/.ssh/id_rsa.pub
```

Copy the complete output.

**Important:** Never share your private key (`id_rsa`). Only share your public key (`id_rsa.pub`).

---

## Step 5: Add Your Public Key to GitHub

Follow these steps to register your public SSH key with GitHub.

1. Log in to [GitHub](https://github.com/).
2. Click your profile picture in the top-right corner.
3. Select **Settings**.
4. Scroll down and select **SSH and GPG keys**.
5. Click **New SSH key**.
6. Enter a suitable title, such as `Ubuntu Laptop`.
7. Select **Authentication Key** as the key type.
8. Paste your copied public key into the Key field.
9. Click **Add SSH key**.

Your public key is now registered with GitHub.

---

## Step 6: Test Your SSH Connection

To verify that SSH authentication is working, execute:

### Command

```bash
ssh -T git@github.com
```

The first time you connect, GitHub may ask you to verify its host fingerprint. Verify it against GitHub's published SSH key fingerprints before accepting.

### Expected Successful Output

```text
Hi username! You've successfully authenticated,
but GitHub does not provide shell access.
```

This confirms that your SSH authentication is successful.

---

## Step 7: Useful SSH Agent Commands

| Command | Description |
|---|---|
| `eval "$(ssh-agent -s)"` | Starts SSH Agent |
| `ssh-add ~/.ssh/id_rsa` | Adds a private key to SSH Agent |
| `ssh-add -l` | Lists loaded SSH key fingerprints |
| `ssh-add -L` | Displays loaded public keys |
| `ssh-add -D` | Removes all identities from SSH Agent |
| `ssh-add -d ~/.ssh/id_rsa` | Removes a specific identity |
| `ssh-add -t 1h ~/.ssh/id_rsa` | Adds a key with a one-hour lifetime |
| `ssh -T git@github.com` | Tests GitHub SSH authentication |

---

## Step 8: How SSH Agent Works

The SSH authentication process works as follows:

1. Generate an SSH public/private key pair on your local machine.
2. Start SSH Agent.
3. Add your private key to SSH Agent using `ssh-add`.
4. Upload your public key to GitHub.
5. Connect to GitHub using SSH.
6. GitHub verifies your identity using the registered public key.

### Authentication Workflow

```text
          Local Computer
                |
                v
       Generate SSH Key Pair
                |
                v
          Start SSH Agent
                |
                v
      Add Private Key to Agent
                |
                v
       Copy Public Key (.pub)
                |
                v
        Upload Key to GitHub
                |
                v
       Connect Using SSH
                |
                v
       GitHub Verifies Key
                |
                v
      Authentication Successful
```

---

## Step 9: Troubleshooting

### Problem 1: Permission Denied (publickey)

**Error:**

```text
Permission denied (publickey).
```

**Possible Solutions:**

Check whether SSH Agent is running:

```bash
eval "$(ssh-agent -s)"
```

Check whether your key is loaded:

```bash
ssh-add -l
```

If no identities are loaded, add your private key:

```bash
ssh-add ~/.ssh/id_rsa
```

Also verify that your public key has been added to GitHub.

### Problem 2: Could Not Open a Connection to Your Authentication Agent

**Error:**

```text
Could not open a connection to your authentication agent.
```

**Solution:**

Start SSH Agent:

```bash
eval "$(ssh-agent -s)"
```

Then add your private key again:

```bash
ssh-add ~/.ssh/id_rsa
```

### Problem 3: SSH Key File Not Found

**Error:**

```text
No such file or directory
```

**Solution:**

Check your SSH directory:

```bash
ls -la ~/.ssh/
```

Verify the location and filename of your private key.
---
## Conclusion

You have successfully learned how to generate SSH keys, start SSH Agent, add private keys to the agent, and configure GitHub SSH authentication.

SSH Agent helps improve security and productivity by managing unlocked SSH keys in memory, reducing the need to repeatedly enter your private key's passphrase.

**Remember:**
- Never share your private SSH key.
- Always protect your private key with a strong passphrase.
- Only upload your public key to GitHub.
- Verify SSH authentication before using Git operations.

### Additional Resources

- [GitHub: Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [GitHub: Adding a new SSH key to your account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
- [OpenSSH Manual: ssh-agent](https://man.openbsd.org/ssh-agent)
- [OpenSSH Manual: ssh-add](https://man.openbsd.org/ssh-add)
