

![Image of bitFlowers Logo](https://www.crypto-city.com/PF.Base/file/pic/photo/9705ff7b4c16236959148700333565c3.png)
-----------------
# *bitFlowers* (PETAL) 
# The eGift Cryptocurrency
-----------------

For your safety, please only download from this repo or from the Crypto-city.com website.

Crypto-city Page / Website
https://www.crypto-city.com/bitflowers/wallet/


Discord: https://discord.gg/d4mNNRdm9J



Github: 
https://github.com/Crypto-city/bitFlowers

Explorer:
https://www.crypto-city.com/bitflowers/explorer/


Twitter
https://twitter.com/Cryptocitycom


## Building

GitHub Actions builds every push: open the latest run under **Actions** and
download the files at the bottom of its page (Linux, Ubuntu 18.04, Windows
64-bit and 32-bit, macOS).

To build on Ubuntu 22.04 or 24.04:

```
sudo apt-get install build-essential git libssl-dev libdb++-dev libboost-all-dev \
    libminiupnpc-dev libqrencode-dev qtbase5-dev qttools5-dev-tools
git clone -b modern-linux-build https://github.com/nerdlabs-dev/bitFlowers-dev
cd bitFlowers-dev
```

Daemon (`src/bitFlowersd`):

```
cd src
make -f makefile.unix -j$(nproc) USE_UPNP=1
```

Wallet (`bitFlowers-qt`):

```
qmake -qt=qt5 USE_UPNP=1 USE_QRCODE=1 bitFlowers-qt.pro
make -j$(nproc)
```

## Upgrading

Back up `wallet.dat` first. Existing `blk*.dat` files are moved into a `chain`
folder on the first start; nothing has to be downloaded again. An older wallet
looks for them in the data folder itself, so to go back to one, move them
out of `chain` again and use the `wallet.dat` backup.

## Running a node, explorer or pool

- Network port 56740, RPC port 22246 (testnet 46740 and 22245)
- Settings: [doc/bitFlowers.conf.sample](doc/bitFlowers.conf.sample). A
  `bitFlowers.conf` with a random RPC login is written on the first start.
- Block explorer (eIquidus): [doc/explorer-setup.md](doc/explorer-setup.md)
- What changed: [UPDATE-LOG](UPDATE-LOG)
