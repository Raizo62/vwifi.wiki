# Running VirtualWiFi as systemd Services

This document explains how to start **vwifi-server** and **vwifi-client** automatically at boot using **systemd**.

---

# Running `vwifi-server`

## Create the systemd service

- Create the file `/etc/systemd/system/vwifi-server.service`:

```ini
[Unit]
Description=VirtualWiFi Server
After=network-online.target

[Service]
Type=simple
Restart=on-failure
ExecStart=vwifi-server

[Install]
WantedBy=multi-user.target
```

## Enable and start the service

- Reload the systemd configuration:

```bash
sudo systemctl daemon-reload
```

- Enable the service at boot:

```bash
sudo systemctl enable vwifi-server.service
```

- Start the service immediately:

```bash
sudo systemctl start vwifi-server.service
```

- Check the service status:

```bash
sudo systemctl status vwifi-server.service
```

---

# Running `vwifi-client`

Before starting `vwifi-client`, configure the Linux system to automatically load the `mac80211_hwsim` kernel module during boot with the `radios=0` parameter.

## Create the client configuration file

- Create the file `/etc/vwifi.conf`:

```bash
WIFI_INTERFACE_COUNT=1
BASE_MAC_ADDRESS=74:F8:F6:78:1E:DF
```

- `WIFI_INTERFACE_COUNT` defines the number of virtual WiFi interfaces to create.
- `BASE_MAC_ADDRESS` defines the base MAC address used by VirtualWiFi.

## Configure automatic module loading

- Create the file `/etc/modules-load.d/mac80211_hwsim.conf`:

```text
mac80211_hwsim
```

- Create the file `/etc/modprobe.d/mac80211_hwsim.conf`:

```text
options mac80211_hwsim radios=0
```

- Reboot the system or load the module manually:

```bash
sudo modprobe mac80211_hwsim
```

These files ensure that the `mac80211_hwsim` kernel module is automatically loaded during system startup with the `radios=0` parameter.

---

# Client Connection Modes

`vwifi-client` supports two connection methods.

## VHOST Mode

```bash
vwifi-client
```

## TCP Mode

```bash
vwifi-client 172.16.0.1
```

---

# Running `vwifi-client` in VHOST Mode

## Create the systemd service

- Create the file `/etc/systemd/system/vwifi-client.service`:

```ini
[Unit]
Description=VirtualWiFi Client
After=network-online.target

[Service]
Type=simple
Restart=on-failure
EnvironmentFile=-/etc/vwifi.conf
ExecStartPre=/usr/bin/env sh -c 'vwifi-add-interfaces "${WIFI_INTERFACE_COUNT}" "${BASE_MAC_ADDRESS}"'
ExecStart=vwifi-client

[Install]
WantedBy=multi-user.target
```

---

# Running `vwifi-client` in TCP Mode

The client TCP configuration is stored in `/etc/default/vwifi-client`, following the standard Debian convention for service-specific environment variables.

## Create the environment file

- Create the file `/etc/default/vwifi-client`:

```bash
VWIFI_SERVER_IP=172.16.0.1
```

- Update `VWIFI_SERVER_IP` to match the address of your VirtualWiFi server.

## Create the systemd service

- Create the file `/etc/systemd/system/vwifi-client.service`:

```ini
[Unit]
Description=VirtualWiFi Client
After=network-online.target

[Service]
Type=simple
Restart=on-failure
EnvironmentFile=-/etc/vwifi.conf
EnvironmentFile=-/etc/default/vwifi-client
ExecStartPre=/usr/bin/env sh -c 'vwifi-add-interfaces "${WIFI_INTERFACE_COUNT}" "${BASE_MAC_ADDRESS}"'
ExecStart=vwifi-client ${VWIFI_SERVER_IP}

[Install]
WantedBy=multi-user.target
```

The leading `-` makes the environment files optional. Systemd will start the service even if the files do not exist.

## Enable and start the service

- Reload the systemd configuration:

```bash
sudo systemctl daemon-reload
```

- Enable the service at boot:

```bash
sudo systemctl enable vwifi-client.service
```

- Start the service immediately:

```bash
sudo systemctl start vwifi-client.service
```

- Check the service status:

```bash
sudo systemctl status vwifi-client.service
```

---

# Viewing Logs

- Display service logs:

```bash
sudo journalctl -u vwifi-client.service
```

- Follow logs in real time:

```bash
sudo journalctl -fu vwifi-client.service
```
