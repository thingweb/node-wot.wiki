# Roadmap

* HTTPS support (maybe just a fix of current client factory)
* CoAPS support based on https://www.npmjs.com/package/tradfri-coapdtls
* Check yarn packet manager
* Websocket support
* Implement missing features in ExposedThing
  - Listener Support
  - Observable Support


# How to use
## node.js in Raspbian

```
# enlarge partition to fill SD card
sudo raspi-config
# update system
sudo apt update
sudo apt full-upgrade
# get node.js v6.9.5 LTS
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt install nodejs
```
