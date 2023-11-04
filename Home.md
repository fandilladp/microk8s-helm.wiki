# MicroK8s Installation and Configuration Guide

This guide provides step-by-step instructions on how to install and configure MicroK8s.

## Installation

1. **Installing snapd**

    ```bash
    apt install snapd
    systemctl enable --now snapd.socket
    ```

2. **Creating Symbolic Link**

    ```bash
    ln -s /var/lib/snapd/snap /snap
    ```

3. **Verify Installation**

    ```bash
    ls /
    ls -alh /
    ```

4. **Installing MicroK8s**

    ```bash
    snap install microk8s --classic
    ```

    > If you encounter an error, consider reinstalling `snapd`.

## Firewall Configuration

- **For CentOS**

    ```bash
    firewal-cmd --list-all
    firewal-cmd --zone=public --permanent --add-port 25000/tcp
    ```

- **For Ubuntu**

    ```bash
    sudo ufw status verbose
    sudo ufw allow 25000/tcp
    ```

    > **Note**: Turning off the firewall is not recommended. Ensure that you've only opened the necessary ports.

## Post-Installation

1. **Check MicroK8s Status**

    ```bash
    microk8s status
    ```

2. **Fixing Permission Issues**

    ```bash
    sudo usermod -a -G microk8s ubuntu
    newgrp microk8s
    mkdir ~/.kube
    sudo chown -R ubuntu ~/.kube
    ```

    > After these steps, check the status again to ensure everything is in order.

3. **Handling PATH Issues**

    If `microk8s` commands aren't found, add the necessary path:

    ```bash
    ls /snap/bin
    PATH=$PATH:/snap/bin
    ```

    > And check the status again.

## Node Configuration

- **On Master Node**

    ```bash
    microk8s add-node
    ```

    > Note: Add the worker node's IP and hostname to the `/etc/hosts` on the master: `echo "192.168.x.x worker1" | sudo tee -a /etc/hosts`

- **On Worker Node**

    From the master's output, copy the `microk8s join` command and run it on the worker node.

## Additional MicroK8s Features

To enable additional features on the master (or controller) node:

```bash
microk8s enable dashboard dns helm3 metallb prometheus rbac
```

---

That should be a more organized and reader-friendly README for your MicroK8s setup. Modify as necessary to fit your requirements!