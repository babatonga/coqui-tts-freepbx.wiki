Follow these steps to install custom sound files in FreePBX:

## Step 1: Create a Custom Language
1. Log in to your FreePBX web interface.
2. Navigate to **Admin > Sound Languages**.
3. In the right-hand navigation bar, select **Custom Languages**.
4. Click the button **+ Add New Custom Language**.
5. Enter the following details:
   - **Language Code**: For example, `de_custom`.
   - **Description**: For example, `DE Custom`.
6. Click **Submit** to save the new custom language.

## Step 2: Configure the Custom Language
1. In the right-hand navigation bar, select **Settings**.
2. Set the newly added language (e.g., `DE_Custom`) as the **Global Language**.
3. Under **Download Formats**, select the following:
   - `alaw`
   - `g722`
   - `gsm`
   - `sln16`
   - `sln48`
   - `ulaw`
   - `wav`
4. Click **Submit** to apply the settings.
5. Click **Apply Changes**.

## Step 3: Download Sound Files
1. Download the following ZIP files from the latest release on [GitHub](https://github.com/babatonga/coqui-tts-freepbx/releases/latest):
   - `core-sounds-XX-vY.Y.Y.zip`
   - `extra-sounds-XX-vY.Y.Y.zip`
   - `freepbx-sounds-XX-vY.Y.Y.zip`
2. Extract the contents of each ZIP file.

## Step 4: Upload Sound Files to FreePBX
1. Connect to your FreePBX server using an SFTP client, such as [WinSCP](https://winscp.net).
2. Navigate to the directory `/var/lib/asterisk/sounds/de_custom`.
3. Open the extracted folders (locate and open the subfolders containing the actual sound files, see image), and copy its contents into this directory. 
![grafik](https://github.com/user-attachments/assets/6609b6e8-8716-4062-beee-c9c9a47dda2c)
   - If prompted with a warning about existing files, choose **Skip** to avoid overwriting files.

## Step 5: Preserve Existing Custom Recordings
If you had custom recordings before the language change:
1. Locate the `custom` folder in your previous language directory.
2. Copy this folder into the new directory `/var/lib/asterisk/sounds/de_custom`.

## Step 6: Update File Ownership
1. Change the ownership of the copied files to the `asterisk` user. You can do this in one of two ways:
   - **Using WinSCP**: Modify the file properties to set the owner as `asterisk`.
   - **Using SSH**: Run the following command:
     ```bash
     chown -R asterisk:asterisk /var/lib/asterisk/sounds/de_custom
     ```

Your custom sound files are now installed and ready to use in FreePBX.