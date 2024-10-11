# Connecting to sftp.deepmm.com Using Your Private Key

After receiving your [public key that you generated in the previous step](https://github.com/deepmarketmaking/api/wiki/Generate-Public-Key-for-Deep-MM-SFTP-Site), the administrator has created your SFTP account for **sftp.deepmm.com**. Follow these instructions to connect to the server and transfer files using your private key.

## Prerequisites

- **PuTTY** and **PuTTYgen** installed on your computer.
- Your private key file (`id_rsa.ppk`) generated earlier.

## Connecting with PuTTY (for Command-Line Access)

1. **Open PuTTY**

   - Launch PuTTY from your Start menu or desktop shortcut.

2. **Configure the Session**

   - In the **Host Name (or IP address)** field, enter: `sftp.deepmm.com`
   - Ensure the **Port** is set to `22`.
   - Under **Connection type**, select **SSH**.

3. **Load Your Private Key**

   - In the left-hand **Category** pane, navigate to **Connection** > **SSH** > **Auth**.
   - Click on **Auth**.
   - Under **Authentication parameters**, click **Browse** next to **"Private key file for authentication"**.
   - Select your private key file (`id_rsa.ppk`).

4. **Save the Session (Optional)**

   - Go back to the **Session** category at the top.
   - In **Saved Sessions**, enter a name like `sftp.deepmm.com`.
   - Click **Save** to save these settings for future use.

5. **Connect to the Server**

   - Click **Open** to start the session.
   - If prompted with a security alert about the server's host key, click **Yes** to proceed.
   - When prompted for a **username**, enter the username provided by the administrator.

## Transferring Files with WinSCP (Recommended for File Transfers)

1. **Download and Install WinSCP**

   - Download WinSCP from [here](https://winscp.net/eng/download.php) and install it.

2. **Open WinSCP**

   - Launch WinSCP from your Start menu or desktop shortcut.

3. **Configure a New Site**

   - In the **Login** window, enter the following:
     - **File protocol:** SFTP
     - **Host name:** `sftp.deepmm.com`
     - **Port number:** `22`
     - **User name:** Your provided username
     - **Password:** Leave this field empty

4. **Load Your Private Key**

   - Click on **Advanced...** to open advanced site settings.
   - Navigate to **SSH** > **Authentication**.
   - Click **Browse** next to **"Private key file"**.
   - Select your private key file (`id_rsa.ppk`).
   - Click **OK** to return to the Login window.

5. **Save the Session (Optional)**

   - Click **Save**.
   - You can save the session with a name like `sftp.deepmm.com`.
   - Check **"Save password (not recommended)"** if you want to save the configuration (not the password).

6. **Connect to the Server**

   - Click **Login**.
   - If prompted with a security alert about the host key, click **Yes** to continue.
   - You should now be connected and can transfer files by dragging and dropping between your local machine and the server.

## Transferring Files with PSFTP (Command-Line Alternative)

1. **Open Command Prompt**

   - Press `Win + R`, type `cmd`, and press **Enter**.

2. **Navigate to PuTTY Directory**

   - If PuTTY is not in your system PATH, navigate to its installation directory:
     ```
     cd "C:\Program Files\PuTTY"
     ```

3. **Connect Using PSFTP**

   - Run the following command:
     ```
     psftp your_username@sftp.deepmm.com -i path\to\id_rsa.ppk
     ```
     - Replace `your_username` with your actual username.
     - Replace `path\to\id_rsa.ppk` with the full path to your private key file.

4. **Transfer Files**

   - Use PSFTP commands:
     - `ls` to list files on the server.
     - `lcd` to change the local directory.
     - `cd` to change the remote directory.
     - `put localfile` to upload a file.
     - `get remotefile` to download a file.
     - `bye` to exit.

## Important Notes

- **Security:** Keep your private key (`id_rsa.ppk`) secure at all times.
- **Support:** If you encounter any issues, please contact the administrator at **[nathan@deepmm.com](mailto:nathan@deepmm.com)**.
- **Permissions:** Ensure you have the necessary permissions on your local machine to read your private key file.

## Additional Resources

- **PuTTY Documentation:** [PuTTY User Manual](https://www.chiark.greenend.org.uk/~sgtatham/putty/docs.html)
- **WinSCP Guides:** [WinSCP Documentation](https://winscp.net/eng/docs/start)
