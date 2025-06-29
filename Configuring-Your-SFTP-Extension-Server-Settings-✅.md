# Table of Contents
1. [What is a SFTP Server](#What-is-a-SFTP-Server)
2. [Configuring Your SFTP Server](#Configuring-Your-SFTP-Server)
3. [Conclusion](#Conclusion)



## What is an SFTP Server

An SFTP Server is a file transfer protocol that allows users to securely access, transfer and manage files over a network. The SFTP extension in VS Code offers multiple benefits as it can enhance your overall development workflow by creating a secure way to synchronize code, edit files on remote servers and encrypt file transfers, ensuring protection from interception.

After reading this document, you will be able to configure the SFTP Extension server in VS Code, allowing yourself to efficiently enhance your functionality in development.


### Prerequisites

In order to accomplish this procedure you must have the following:

* A stable internet connection
* Visual Studio Code Installed

## Configuring Your SFTP Server
⚠️**NOTE**: Make sure you are in the **main folder** and not a sub folder before starting this process.

1. Open the ** Extensions Tab** in VS Code and Type "**SFTP**" in the Search Bar.
2. Download the following extension shown in the picture. (created by **Natizyskunk**)

###### _Figure 1: Natizyskunk SFTP Extension_
![VSCode Image SFTP](https://github.com/user-attachments/assets/d8c8c2e0-ede4-4680-9c7c-61cad8702bf1)

3. Exit out the Extension Tab & Press **Command+Shift+P (Mac)** or **Ctrl+Shift+P (Windows/Linux)** to open the option menu at the top.
4. Type in **SFTP** and you should see the following option: ** SFTP: Config**. Select that Option.

###### _Figure 2: SFTP: Config Option_
![VSCode Image SFTP 2](https://github.com/user-attachments/assets/4223b7d9-87df-473b-abf7-603a37554e31)

6. Once you select the SFTP: Config option, you will see a new folder in your folder system: **.vscode** containing a **sftp.json file**. You will modify this file in the following ways: 

###### _Figure 3: Default SFTP.json File_
![VSCode Image SFTP 4](https://github.com/user-attachments/assets/e57d2c68-9026-40f3-aa0d-ffe5f107141e)

- **Name**: Input whatever name you want for your server connection
- **Host**: The hostname or IP address of your SFTP server (e.g. : localhost)
- **Protocol**: Keep as "SFTP" unless prompted otherwise
- **Port**: 22 for SFTP Port Number
- **Username**: Input your username for the SFTP server
- **Password**: Enter your password here(optional unless prompted otherwise) 
⚠️ **Note**: Passwords are not recommended. Consider using SSH key authentication for better security. If password is needed do the following:
- After the comma at the end of the username line, hit return and add the following field. 

- **RemotePath**: Input the path on the remote server where your project files will be synced.
- The rest of the options will stay the same.

7. Save your file.

## Example: SFTP Configuration for Indiana University Accounts: 

<pre>{ 
"name": "Web Class Server", 
"host": "in-info-web4.informatics.iui.edu",
"protocol": "sftp", 
"port": 22, 
"username": "IU_Username", "password": "IU_Password", 
"remotePath": "/home/IU_Username/public_html", 
"uploadOnSave": false, 
"useTempFile": false, 
"openSsh": false, 
"ignore": [".vscode", "node_modules", ".git", "package.json", "package-lock.json"] 
} 
</pre>

###### _Figure 4: IU Indianapolis SFTP Configuration Example_
![VSCode Image SFTP 3](https://github.com/user-attachments/assets/eb45eaf8-8d30-4532-beb2-0c4336239b09)

## Conclusion

By following the steps provided in this document, you have successfully installed the SFTP Extension in VS Code and configured a secure server connection. With this extension applied, it will allow you to securely transfer files and work directly on remote servers, allowing you to enhance your web development workflow. 

If you need additional configuration options, refer to the [official SFTP extension documentation](https://marketplace.visualstudio.com/items?itemName=natizyskunk.sftp).

