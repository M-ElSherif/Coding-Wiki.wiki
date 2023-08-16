# **Resources**
[https://github.com/M-ElSherif/linux-basics-course]

# **Basic Linux Commands**

## **pushd / popd**

Use `pushd` to remember current directory before switching current directory. It will push directory to top of current directory stack. Use `popd` to pop most recent directory from the stack

```shell
pushd /etc

popd
```

## **mv**

To move file or directory

```shell
# mv {source} {destination}. Example using relative paths
mv Europe/Morocco Africa
```

Rename directory

```shell
mv Asia/Indiaa Asia/India
```

## **SSH into Linux Host**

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

3) On windows, using powershell or cmd, ssh into linux terminal
    ```powershell
    ssh -p 3022 username@127.0.0.1
    ```
## **Get IP Address**

Use the following command to determine IP address of linux host
```bash
ip a
```

## **Change IP Address on Linux**

[Change IP Address on Linux](https://devconnected.com/how-to-change-ip-address-on-linux/#:~:text=To%20change%20your%20IP%20address%20on%20Linux%2C%20use%20the%20%E2%80%9Cifconfig,use%20the%20CIDR%20notation%20directly.)

## **Access IP Address from External to Host Machine on VM**

1) Bridged adapter in VirtualBox settings

    <img width="623" alt="image" src="https://user-images.githubusercontent.com/48065693/212571993-5343f6bb-a460-42b3-a461-e7c2d86b8b2c.png">
    

2) Use the following command to determine which adapter is the bridged adapter, and use the IP address to connect to desired mapped ports

    ```bash
    iconfig
    ```
    <img width="732" alt="image" src="https://user-images.githubusercontent.com/48065693/212572049-1e815f9c-1fa6-4916-b4c0-1130cc5abebe.png">

3) If you ran jenkins image in a docker container for example mapped to web port 8080, the address would be:
    ```
    http://10.0.0.81:8080/
    ```

