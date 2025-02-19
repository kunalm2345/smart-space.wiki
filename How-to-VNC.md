VNC lets you view the desktop GUI for the Pis.

- You'll need to turn on VNC by ssh-ing into the Pis, then `sudo raspi-config` > `Interfaces` > `VNC` > `Enable`. This needs to be done just once. And we do this for every Pi when we set it up.

- VNC can't be done through hostnames, you'll need IP addresses. To get it, ssh into the Pi and do `ip a` and note down the IP addresses associated with `eth0`.

- On `vdms1` (left server node in D153), the TigerVNC application is installed. Put IP address, it'll ask for username and password and you're in.

- To test the camera position, VNC into the Pis and use the terminal on the Desktop to run `libcamera-hello -t 0` it'll turn on the camera and show a preview until it's quit.

vdms