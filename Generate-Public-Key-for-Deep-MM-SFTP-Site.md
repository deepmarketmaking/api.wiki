# Generating SSH Keys with PuTTYgen and Sending Your Public Key

Follow these steps to generate an SSH key pair using PuTTYgen and send your public key to the administrator.

## Prerequisites

- Download and install [PuTTYgen](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

## Steps

1. **Open PuTTYgen**

   - Launch PuTTYgen from your Start menu or desktop shortcut.

2. **Generate a New Key Pair**

   - In the "Parameters" section at the bottom, select the following:
     - **Type of key to generate:** RSA
     - **Number of bits in a generated key:** 2048
   - Click on the **Generate** button.
   - Move your mouse randomly in the blank area to generate randomness.

3. **Save the Public and Private Keys**

   - **Save Private Key:**
     - Click on **Save private key**.
     - Choose a secure location to save your private key (e.g., `C:\Users\YourName\.ssh\id_rsa.ppk`).
     - **Important:** Keep your private key secure and do not share it.
   - **Save Public Key:**
     - Click on **Save public key**.
     - Save it as `id_rsa.pub`.

4. **Copy the Public Key Text**

   - In PuTTYgen, select all the text in the **"Public key for pasting into OpenSSH authorized_keys file"** box.
   - Copy this text.

5. **Email Your Public Key**

   - Open your email client.
   - Compose a new email to **[nathan@deepmm.com](mailto:nathan@deepmm.com)**.
   - Subject: `SSH Public Key for sftp.deepmm.com Access`
   - Paste your public key into the body of the email or attach the `id_rsa.pub` file.
   - Send the email.

## Next Steps

Once the administrator receives your public key, they will create your SFTP user account for **sftp.deepmm.com**. Once the administrator has sent you your user name, [you can use your private key to connect to the server](https://github.com/deepmarketmaking/api/wiki/Connecting-to-sftp.deepmm.com). 

## Important Notes

- Do **not** share your private key with anyone.
- If you lose your private key, you will need to generate a new key pair.