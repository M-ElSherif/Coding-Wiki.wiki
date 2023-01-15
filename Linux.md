# **Linux**

## SSH into Linux Host

https://dev.to/developertharun/easy-way-to-ssh-into-virtualbox-machine-any-os-just-x-steps-5d9i

1)  Install OpenSSH into Linux host https://ubuntu.com/server/docs/service-openssh
    ```bash
    # Client application
    sudo apt install openssh-client

    # Server application
    sudo apt install openssh-server
    ```

2) Setup your VirtualBox newtwork adapter to have an access port that can be linked into

   <img width="648" alt="image" src="https://user-images.githubusercontent.com/48065693/212545266-0f9a494a-4410-4a53-8d27-cb19f336c416.png">

2) On windows, using powershell or cmd, ssh into linux terminal
    ```powershell
    ssh -p 3022 username@127.0.0.1
    ```