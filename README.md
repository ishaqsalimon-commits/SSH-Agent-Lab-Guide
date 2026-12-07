# SSH Agent Lab Guide

## 📌 Objective

Learn how to generate and manage SSH keys using **SSH Agent**, enabling secure authentication to remote systems such as GitHub without repeatedly entering your SSH key passphrase.

---

## Step 1: Generate an SSH Key Pair

If you don't already have an SSH key pair, you need to create one.

### Command

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

### Expected Output

You will see a prompt asking where you want to save the key. Press **Enter** to accept the default location (`~/.ssh/id_rsa`).

```text
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa):
```

Next, you will be prompted to enter a passphrase. You can enter a secure passphrase or press **Enter** to continue without one.

### Example Output

```text
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/user/.ssh/id_rsa
Your public key has been saved in /home/user/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:... your_email@example.com
The key's randomart image is:
+---[RSA 4096]----+
|                 |
|                 |
|                 |
|          . .    |
|        S o. .   |
|       o O .+ o  |
|      . * = = +  |
|     E + O . o   |
|      .+O=..     |
+----[SHA256]-----+
```

---

## Step 2: Copy Your Public Key

After generating your SSH key pair, you need to copy your public key so that you can add it to your GitHub account.

### Command

```bash
cat ~/.ssh/id_rsa.pub
```

### Expected Output

The command displays your public SSH key in the terminal.

Copy the entire output, starting with `ssh-rsa` and ending with your email address.

**Example:**

> ⚠️ **Important Security Note:** Never share your private key (`id_rsa`) with anyone. Only your public key (`id_rsa.pub`) should be shared.
---
## Step 3: Add Your Public Key to GitHub

Now that you have copied your public key, follow these steps to add it to your GitHub account.

1. Log in to your [GitHub account](https://github.com/).
2. Click your profile picture in the top-right corner.
3. From the dropdown menu, select **Settings**.

4. Scroll down and select **SSH and GPG keys**.
5. Click the **New SSH key** button.

6. Enter a suitable title for your SSH key. It is recommended to use the name of the computer or system you are connecting from.
7. Paste the public key you copied in Step 2 into the **Key** field.
8. Click **Add SSH key** to save your key.

Your public SSH key is now associated with your GitHub account.

---

## Step 4: Configure and Start the SSH Agent

The SSH Agent securely manages your private keys and allows you to authenticate without repeatedly entering your passphrase.

### 1. Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
```

### Expected Output

```text
Agent pid 12345
```

### 2. Add Your Private Key to the SSH Agent

```bash
ssh-add ~/.ssh/id_rsa
```

If your private key has a passphrase, you will be prompted to enter it.

### 3. Verify the Key Has Been Added

```bash
ssh-add -l
```

This command displays the fingerprints of the keys currently managed by the SSH Agent.

---

## Step 5: Test Your SSH Connection to GitHub

Verify that your SSH configuration works by running:

```bash
ssh -T git@github.com
```

### Expected Output

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

If you receive this message, your SSH authentication is working successfully.

---

## Conclusion

Congratulations! 🎉 You have successfully learned how to:

- Generate an SSH key pair using `ssh-keygen`.
- Retrieve your public SSH key.
- Add your public key to your GitHub account.
- Start and configure the SSH Agent.
- Add your private key to the SSH Agent using `ssh-add`.
- Verify your SSH authentication with GitHub.

Using SSH Agent makes authentication more convenient and secure by allowing you to manage your SSH keys without repeatedly entering your passphrase.

**You are now ready to securely interact with GitHub repositories using SSH!**
