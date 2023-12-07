## Windows
1. Go to the [release page](https://github.com/RAGECOOP/RAGECOOP-V/releases/nightly) and download RageCoop.Server-win-x64.zip.
2. Extract the zip with whatever tool you desire.
3. Simply click RageCoop.Server.exe, now your server is running and ``Settings.xml`` will be generated.
4. Remeber to add a firewall exclusion so the connection is not blocked: (change 4499 to other number if you're using a different port)
```
netsh advfirewall firewall add rule name="RageCoop.Server" dir=in action=allow protocol=UDP localport=4499
```

## Linux
1. Go to the [release page](https://github.com/RAGECOOP/RAGECOOP-V/releases/nightly) and download RageCoop.Server-linux-x64.zip
2. Run the following commands:
```
cd [the_directory_you_downloaded_ragecoop]
unzip RageCoop.Server-linux-x64.zip
chmod +x RageCoop.Server
./RageCoop.Server
```
3. Now your server is running and ``Settings.xml`` will be generated, every time you want to run it just type ``./RageCoop.Server`` again in terminal
4. Firewall configuration may differ on different distro. Well... if you're using linux, you probaly don't need to be told what to do

## Port forwarding
Normally you can't just run a server at your home, since your computer is behind a [NAT firewall](https://letmegooglethat.com/?q=nat+firewall), which will randomly assign you a port or block all incoming connections. You'll need to [forward a port](https://letmegooglethat.com/?q=port+forward) to make your server reachable to others. Contact you ISP or use VLAN software(see below) if you're unable to do that. 

### Sample port forwarding configuration

![router](https://github.com/RAGECOOP/RAGECOOP-V/assets/38410858/f6d2494b-19c0-4ebd-9b80-1c8254e5518b)

![server](https://github.com/RAGECOOP/RAGECOOP-V/assets/38410858/1c44a47a-e580-486c-a87b-3fd610cdf900)

# Configuring the server
All server seetings are stored in `Settings.xml` located at the working directory, you can see all avalible options [here](https://docs.ragecoop.online/API/RageCoop.Server.Settings.html)

## VLAN
RAGECOOP comes with built-in ZeroTier intergration, allowing you to host a public server at your home without complex setup.
To use it, first [download and install ZeroTier](https://www.zerotier.com/) for your server and client PC, log in / sing up to https://my.zerotier.com/ and create a network, set `UseZeroTier` and `AnnounceSelf` to true and change `ZeroTierNetworkID` to your network in server settings, then start your server. Now you'll be able to connect to your server from the server list.

### Sample Zero Tier configuration

![settings](https://github.com/RAGECOOP/RAGECOOP-V/assets/38410858/2d1deae1-30c0-40d9-9e9d-37304e62b7c4)

![zerotier](https://github.com/RAGECOOP/RAGECOOP-V/assets/38410858/539f7d55-6354-4117-bcad-b4162a276088)

## P2P connection
RAGECOOP supports P2P connection to an extent. You must enable VLAN functionality and set `UseP2P` to true for this to work.
