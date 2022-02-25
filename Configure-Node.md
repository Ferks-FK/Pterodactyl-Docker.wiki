<h1 align=center>Configuring your node</h1>

Assuming you have already used the script to install and configure your node, you will need to understand a few things to properly configure your node.

- You need to have your local IP of the machine your node is running on (If you don't have an FQDN).
- If you have installed the panel on a domain, do not use the same domain for the node, this can cause some problems, it is recommended to create an `ALIAS`, use something like cloudflare for this.

### Example configuration:
![1](https://user-images.githubusercontent.com/69549678/155651318-0437adfe-8400-4672-9cd4-1f9e857df6a4.png)

Note that the FQDN is using a local IP (Image 1), if you don't know your ip, run the following command to find out: `ifconfig`

Now in the "Settings" tab of the created node, you will see the following:
![1](https://user-images.githubusercontent.com/69549678/155652128-55168545-b5de-4b97-87f4-a66a663ebc33.png)

Copy all the code that is generated for you, and on your SSH, go to the `/var/pterodactyl/configs/daemon` directory and create a file called `config.yml` and paste all this into this file.<br>
Before you save and exit, there is one extra configuration to do, copy the code below and paste it into your configuration file, without removing the previous code:<br><br>
**Note:** If you are just setting up a new node on another machine, your directory should be something like: `/var/daemon/configs/daemon`.
```
docker:
  network:
    interface: 172.30.0.4
    dns:
    - 1.1.1.1
    - 1.0.0.1
    name: pterodactyl_daemon
    ispn: false
    driver: bridge
    network_mode: pterodactyl_daemon
    is_internal: false
    enable_icc: true
    interfaces:
      v4:
        subnet: 172.30.0.4/16
        gateway: 172.30.0.1
      v6:
        subnet: fdba:17c8:6c94::/64
        gateway: fdba:17c8:6c94::1011
```

Save the file and wait a few moments, your node should appear as online.
![1](https://user-images.githubusercontent.com/69549678/155654644-7ca91e34-2f8d-499a-9e75-564074f68c36.png)


