# d3ep0ps Networking Foundations Lab

Welcome to the hands-on lab for the **"Networking Foundations: IPv4, IPv6, and Basic Configuration"** article from the d3ep0ps blog.

This lab is designed to give you a safe, isolated environment to practice the commands from the article. You will learn to view, test, and permanently configure network interfaces on both Linux and FreeBSD.

## 🚀 Your Mission

Your goal is to build two virtual machines (one Linux, one FreeBSD) and configure them with static IPs, first temporarily and then permanently. This will build your confidence in managing server networking from the command line.

### ⚠️ IMPORTANT: Your Lab Setup

Unlike our `vi` lab, this one requires **Virtual Machines (VMs)**. To do this safely *without* conflicting with your home network, we must create an isolated lab network.

1.  **Get Virtualization Software:**
    * Use a tool like [VirtualBox](https://www.virtualbox.org/), [UTM (for Apple Silicon)](https://mac.getutm.app/), or VMware.

2.  **Create an Isolated Network:**
    * In your VM software, create a new **"Host-Only"** or **"Internal Network"**.
    * Name it something like `d3ep0ps-lab`.
    * This network is *not* connected to the internet. It only connects your VMs to each other and to your host machine.
    * We will use the `10.0.2.0/24` network for our lab, as mentioned in the article. We'll pretend `10.0.2.1` is our (non-existent) gateway.

3.  **Create Your VMs:**
    * **VM 1 (Linux):** Install **Ubuntu Server**. Attach it to your `d3ep0ps-lab` network.
    * **VM 2 (FreeBSD):** Install **FreeBSD**. Attach it to your `d3ep0ps-lab` network.

4.  **Boot and Log In:**
    * When your VMs boot, they will *fail* to get a DHCP address. This is **expected!** Your isolated network has no DHCP server.
    * Log into the console of each VM. You are now in a "rescue" scenario, exactly where your skills matter most.

---

### 🎯 Mission 1: Exploration (What's My IP?)

Before changing anything, let's see what the systems are reporting.

1.  **On your Linux VM:**
    * Run `ip a`. You'll see your interface (e.g., `eth0` or `enp0s3`) but it probably has no IPv4 address, or maybe just a link-local one (169.254.x.x).
    * Run `ip r`. It will likely be empty.

2.  **On your FreeBSD VM:**
    * Run `ifconfig`. You'll see your interface (e.g., `em0` or `vtnet0`).
    * Run `netstat -rn`. This is the FreeBSD way to see the routing table (similar to `ip r`). It will also be mostly empty.

---

### 🎯 Mission 2: Temporary Configuration (Linux)

Let's bring the Linux VM online temporarily. We'll use the `ip` command, which is perfect for testing, but all changes will be lost on reboot.

1.  **Assign an IP Address:**
    ```bash
    # Usage: sudo ip addr add <ip/cidr> dev <interface>
    sudo ip addr add 10.0.2.10/24 dev eth0 
    ```
    *(Note: Your interface name might be different. Use the name you found in Mission 1.)*

2.  **Add a Default Route (Gateway):**
    ```bash
    # Usage: sudo ip route add default via <gateway_ip>
    sudo ip route add default via 10.0.2.1
    ```

3.  **Verify Your Work:**
    * Run `ip a` again. You should see `10.0.2.10/24` on your interface.
    * Run `ip r` again. You should see your new default route.
    * Try to ping the gateway: `ping -c 3 10.0.2.1`. It will fail (the gateway doesn't exist), but this confirms your system *knows where to send the packets*.

4.  **The "Temporary" Test:**
    * Reboot your Linux VM: `sudo reboot`.
    * Log back in. Run `ip a` and `ip r`.
    * **Observe:** All your settings are gone. This proves the commands were temporary.

---

### 🎯 Mission 3: Temporary Configuration (FreeBSD)

Now, let's do the same thing on FreeBSD. The philosophy is the same, but the commands are different.

1.  **Assign an IP Address:**
    ```bash
    # Usage: sudo ifconfig <interface> inet <ip> netmask <mask> up
    sudo ifconfig em0 inet 10.0.2.11 netmask 255.255.255.0 up
    ```
    *(Note: Your interface name might be different, e.g., `vtnet0`. Use the name from Mission 1.)*

2.  **Add a Default Route (Gateway):**
    ```bash
    # Usage: sudo route add default <gateway_ip>
    sudo route add default 10.0.2.1
    ```

3.  **Verify Your Work:**
    * Run `ifconfig`. You should see `inet 10.0.2.11` on your interface.
    * Run `netstat -rn`. You should see your new default route.
    * Try to ping the gateway: `ping -c 3 10.0.2.1`.

4.  **The "Temporary" Test:**
    * Reboot your FreeBSD VM: `sudo reboot`.
    * Log back in. Run `ifconfig` and `netstat -rn`.
    * **Observe:** All your settings are gone, just like on Linux.

---

### 🎯 Mission 4: Persistent Static IP (The "Real" Way)

Now let's do it permanently. This is how you configure a real server.

1.  **On your Linux (Ubuntu) VM:**
    * We will use `netplan`.
    * Find your config file: `ls /etc/netplan/` (it's usually `00-installer-config.yaml`).
    * Edit the file (use `vi`!): `sudo vi /etc/netplan/00-installer-config.yaml`
    * Make it look like this, **paying close attention to the YAML spacing**:

    ```yaml
    # This is the network config file for Netplan
    network:
      version: 2
      ethernets:
        eth0: # <-- !! Change this to YOUR interface name !!
          dhcp4: no
          addresses: [10.0.2.10/24]
          gateway4: 10.0.2.1
          nameservers:
            addresses: [8.8.8.8, 1.1.1.1] # We add DNS servers here
    ```
    * Save and quit (`:wq`).
    * Apply the new configuration: `sudo netplan apply`.
    * **Verify:** Run `ip a` and `ip r`. Your settings should appear.
    * **Test Permanence:** `sudo reboot`. Log in. Run `ip a`. The settings are still there!

2.  **On your FreeBSD VM:**
    * We will use the classic `/etc/rc.conf` file.
    * Edit the file: `sudo vi /etc/rc.conf`
    * Add these lines to the *end* of the file:

    ```sh
    # d3ep0ps static IP configuration
    ifconfig_em0="inet 10.0.2.11 netmask 255.255.255.0" # <-- !! Change em0 to YOUR interface !!
    defaultrouter="10.0.2.1"
    ```
    * Save and quit (`:wq`).
    * Apply the new configuration by restarting services:
        ```bash
        sudo service netif restart && sudo service routing restart
        ```
    * **Verify:** Run `ifconfig` and `netstat -rn`. Your settings should appear.
    * **Test Permanence:** `sudo reboot`. Log in. Run `ifconfig`. The settings are still there!

---

### 🎓 Bonus Mission: Add IPv6

Now, go back and add the IPv6 Unique Local Addresses (ULA) from the article to your persistent configurations.

* **Linux (Netplan):**
    * Add an `addresses:` line for IPv6 under `eth0`:
    * `addresses: [10.0.2.10/24, "fd00:2::10/64"]`
    * Add a gateway: `gateway6: "fd00:2::1"`
    * Run `sudo netplan apply`.

* **FreeBSD (rc.conf):**
    * Add these two lines:
    * `ifconfig_em0_ipv6="inet6 fd00:2::11 prefixlen 64"`
    * `ipv6_defaultrouter="fd00:2::1"`
    * Run `sudo service netif restart && sudo service routing restart`.

**Congratulations!** You have now configured static IPv4 and IPv6 on both Linux and FreeBSD, mastering the core skill of server networking.