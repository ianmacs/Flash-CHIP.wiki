# Putting C.H.I.Ps to use in 2020
I think I have between 15 and 20 C.H.I.Ps that are still working. I received 2 C.H.I.Ps from the kickstarter campain, and after I had received them, I have thrice ordered batches of 5 additional C.H.I.Ps, 1 PocketChip, and an HDMI console kit. I was very lucky and have actually received all my orders, although the last order took a very long time to arrive (7 months). I have not ordered since then and have not really put all these C.H.I.Ps to good use.

Now in 2020, with the manufacturer bankrupt, the original Debian Jessie distribution for the C.H.I.Ps seriously out-of-date, and myself using ESP8266 in places in my smart home where I had envisioned the C.H.I.Ps originally, I want to actually put my C.H.I.Ps to use. I am currently on vacation after almost 1 year of constant working and cancelled vacations because of workload, so that I can finally concentrate on a private project like this, putting the C.H.I.Ps to some use that cannot be covered by ESP8266. I may cover that use case (wireless multi-room audio transmission with RTP) in another repository.

This wiki page is about the basics of putting C.H.I.Ps to use: Flash them with the minimal server image, and then upgrade that minimal image from Debian Jessie to the current Debian version Buster.

## Flash the minimal server image

Through the C.H.I.P community wiki http://www.chip-community.org/ I have found this github repository https://github.com/Thore-Krug/Flash-CHIP which I have forked here to create my own wiki on the topic.

Follow the README.md instructions in straightforward. What takes the longest is downloading the flash imagaes from http://chip.jfpossibilities.com/. A nice user has downloaded all flash images while NTC's servers where still operational and offers them and other C.H.I.P related stuff on his own server, but (understandably) protects his network traffic costs by limiting the download rate of these images from his server.

I have downloaded these images myself from NTC while their servers were still operational. If you have, too, then you can interrupt the download from jfpossibilities with C-c and place your images into the directory CHIP-tools/.dl. My MD5 checksums for these files follow. If you have not downloaded them yourself from NTC you can still download them from bintray (https://dl.bintray.com/yoursunny/CHIP/), which should be quicker than jfpossibilities, but you need to find and unpack the files compressed with 7z before checking or using them. I have not done this myself. Anyway, the flashing should be successful if you have sunxi-tools installed in a version lesser than 1.4.2 (1.4.1 and 1.3 are fine, !read! https://github.com/Thore-Krug/Flash-CHIP/issues/21, but accept that people are a bit confused about version numbers there).
```
9aba2157f82a1a0edf1667c90106fadb  CHIP-tools/.dl/stable-buildroot-b34/chip-400000-4000-500.ubi.sparse
6b62dc43ed45e23303b3edd8d5712382  CHIP-tools/.dl/stable-buildroot-b34/chip-400000-4000-680.ubi.sparse
61e0ef6d237d20a3ddf50a227aa18684  CHIP-tools/.dl/stable-buildroot-b34/spl-40000-1000-100.bin
28a9a46a1d8be1827674158a58307294  CHIP-tools/.dl/stable-buildroot-b34/spl-400000-4000-500.bin
9c5eff479cc42c884c98e707de596634  CHIP-tools/.dl/stable-buildroot-b34/spl-400000-4000-680.bin
e32e57627d5fb9c8fb194b9dc8bfa648  CHIP-tools/.dl/stable-buildroot-b34/sunxi-spl.bin
a2a6479d941c1c240cac698b20f7062c  CHIP-tools/.dl/stable-buildroot-b34/u-boot-dtb.bin
c62f9dedeb1b2d3f34389ed4e88503bc  CHIP-tools/.dl/stable-buildroot-b34/uboot-40000.bin
4e3e87966ddd1d22c7b12aea569e445e  CHIP-tools/.dl/stable-buildroot-b34/uboot-400000.bin
c7aeea93ed3c67997c6e144a5153e065  CHIP-tools/.dl/stable-gui-b149/chip-400000-4000-500.ubi.sparse
22b7a88f524178d7c75b01ab647d1b5a  CHIP-tools/.dl/stable-gui-b149/chip-400000-4000-680.ubi.sparse
24e3c19f5a7b18db8ad401dff4d59bfb  CHIP-tools/.dl/stable-gui-b149/spl-40000-1000-100.bin
88c090276b140ea3f60e81cae9f7f13e  CHIP-tools/.dl/stable-gui-b149/spl-400000-4000-500.bin
a6c6c6e5df83b130470e48e8dfd2cc1a  CHIP-tools/.dl/stable-gui-b149/spl-400000-4000-680.bin
37aa960968aad8e646f1d0e8465c7037  CHIP-tools/.dl/stable-gui-b149/sunxi-spl.bin
0e1f3fd83e2fff3edf3d2ced69522789  CHIP-tools/.dl/stable-gui-b149/u-boot-dtb.bin
7387955f910b56d7b78df6ff1d795ad1  CHIP-tools/.dl/stable-gui-b149/uboot-40000.bin
a95cb56bd8c73bd145c1df5ad5d743e1  CHIP-tools/.dl/stable-gui-b149/uboot-400000.bin
aea4dcc27d5ecb5e21e34b3fb4aa353e  CHIP-tools/.dl/stable-pocketchip-b126/chip-400000-4000-500.ubi.sparse
f948e51b6289a99b628e9a2b0c56e720  CHIP-tools/.dl/stable-pocketchip-b126/chip-400000-4000-680.ubi.sparse
4140087a3a02457844fa1ffede582470  CHIP-tools/.dl/stable-pocketchip-b126/spl-40000-1000-100.bin
4e8f50ade30a6d72b2a15076f8dccc7a  CHIP-tools/.dl/stable-pocketchip-b126/spl-400000-4000-500.bin
10bdedd457146c83d28fae80186e64db  CHIP-tools/.dl/stable-pocketchip-b126/spl-400000-4000-680.bin
4ab4e1a2bd67fb2317c389c98962d5e8  CHIP-tools/.dl/stable-pocketchip-b126/sunxi-spl.bin
6a4c5150bb77971bc2661b592c65986c  CHIP-tools/.dl/stable-pocketchip-b126/u-boot-dtb.bin
195eb0466407bffc9ea2acc835e30a8b  CHIP-tools/.dl/stable-pocketchip-b126/uboot-40000.bin
3ac162169924278cb227b22952a6a386  CHIP-tools/.dl/stable-pocketchip-b126/uboot-400000.bin
b2a7777e4e68fe76817eae19950fdf25  CHIP-tools/.dl/stable-server-b149/chip-400000-4000-500.ubi.sparse
4ac856c0c2c591c0ba05e794e5cbc3fa  CHIP-tools/.dl/stable-server-b149/chip-400000-4000-680.ubi.sparse
b01c742d485a4446d91a710cb0bac14f  CHIP-tools/.dl/stable-server-b149/spl-40000-1000-100.bin
a892981a86ed7cc449ef17af292373f9  CHIP-tools/.dl/stable-server-b149/spl-400000-4000-500.bin
b3ca7ce1cb74b957e94a796a6f9ea7de  CHIP-tools/.dl/stable-server-b149/spl-400000-4000-680.bin
37aa960968aad8e646f1d0e8465c7037  CHIP-tools/.dl/stable-server-b149/sunxi-spl.bin
0e1f3fd83e2fff3edf3d2ced69522789  CHIP-tools/.dl/stable-server-b149/u-boot-dtb.bin
a8e451652499e349c09f53fe06f4c11b  CHIP-tools/.dl/stable-server-b149/ubi_type
7387955f910b56d7b78df6ff1d795ad1  CHIP-tools/.dl/stable-server-b149/uboot-40000.bin
a95cb56bd8c73bd145c1df5ad5d743e1  CHIP-tools/.dl/stable-server-b149/uboot-400000.bin
2c1417d54db28005fda6ed7da37675fe  CHIP-tools/.dl/stable-server-b149/uboot.scr
0beb6daeabf850b7b35346086e2ec6ee  CHIP-tools/.dl/testing-buildroot-b23/chip-400000-4000-500.ubi.sparse
6fc38ba71e0e9220ad92962c31ea7750  CHIP-tools/.dl/testing-buildroot-b23/chip-400000-4000-680.ubi.sparse
c8fce730dcacdfd1b0e98fcc0e12665b  CHIP-tools/.dl/testing-buildroot-b23/spl-40000-1000-100.bin
7f42849c168e745697c2fe5d39459697  CHIP-tools/.dl/testing-buildroot-b23/spl-400000-4000-500.bin
fa8e24ded9ced84fc2b16fd880593b0f  CHIP-tools/.dl/testing-buildroot-b23/spl-400000-4000-680.bin
70208f341b85b6d0dfc446c830b9862a  CHIP-tools/.dl/testing-buildroot-b23/sunxi-spl.bin
5258b2c50f29ab39e7641c711d6af5f7  CHIP-tools/.dl/testing-buildroot-b23/u-boot-dtb.bin
216144773653c6e3b36169558ebb64e5  CHIP-tools/.dl/testing-buildroot-b23/uboot-40000.bin
b71d8742eba36ae46cff07cf4e726586  CHIP-tools/.dl/testing-buildroot-b23/uboot-400000.bin
28f5a032fa9266cb787b699054100695  CHIP-tools/.dl/testing-gui-b543/chip-400000-4000-500.ubi.sparse
2c674beda1dab4c429a113c9d8d742a2  CHIP-tools/.dl/testing-gui-b543/chip-400000-4000-680.ubi.sparse
9fe23073dc05cd97ba72b9446bd6766a  CHIP-tools/.dl/testing-gui-b543/spl-40000-1000-100.bin
c5984ee351426ea68f3b678ed215ed45  CHIP-tools/.dl/testing-gui-b543/spl-400000-4000-500.bin
da45c7ae9b79b6ae16854c21116cf2c1  CHIP-tools/.dl/testing-gui-b543/spl-400000-4000-680.bin
58546d8581054d661ea2a9216a6bd0ba  CHIP-tools/.dl/testing-gui-b543/sunxi-spl.bin
6b618fb3ce3f179e9712e4fe037efc08  CHIP-tools/.dl/testing-gui-b543/u-boot-dtb.bin
9828c85c31ffbe2a8462db12c8810f39  CHIP-tools/.dl/testing-gui-b543/uboot-40000.bin
52b5b50b0a0844b5cb0b2b2fb37bf951  CHIP-tools/.dl/testing-gui-b543/uboot-400000.bin
0bb97232549189bb01b001d29c588ebc  CHIP-tools/.dl/testing-pocketchip-b667/chip-400000-4000-500.ubi.sparse
44f8f7a4d44803b3fee006e07d5e080e  CHIP-tools/.dl/testing-pocketchip-b667/chip-400000-4000-680.ubi.sparse
bc091a928abef9998afd5aea976dc0f1  CHIP-tools/.dl/testing-pocketchip-b667/spl-40000-1000-100.bin
269ea3af5ea4321f2993eff7485539d2  CHIP-tools/.dl/testing-pocketchip-b667/spl-400000-4000-500.bin
1a14e0a2f4794061ffc9b8efbafc07e0  CHIP-tools/.dl/testing-pocketchip-b667/spl-400000-4000-680.bin
86ca3fb1fbe2cb34d1a3df8b93fabeaa  CHIP-tools/.dl/testing-pocketchip-b667/sunxi-spl.bin
75124173eae3261db89fc4ba33978055  CHIP-tools/.dl/testing-pocketchip-b667/u-boot-dtb.bin
b20f24c98ced13a1d0507e0ae500b1ed  CHIP-tools/.dl/testing-pocketchip-b667/uboot-40000.bin
e9cdca8de34f16e6f2980e0aa85db237  CHIP-tools/.dl/testing-pocketchip-b667/uboot-400000.bin
64b6af3ecd0cef7333edb8c292075c3b  CHIP-tools/.dl/testing-server-b543/chip-400000-4000-500.ubi.sparse
20e80361be279ae4fae1ef9d9962e9dc  CHIP-tools/.dl/testing-server-b543/chip-400000-4000-680.ubi.sparse
283a49bb8d2a97bd109a8789532be0ff  CHIP-tools/.dl/testing-server-b543/spl-40000-1000-100.bin
d2c6ee77156c323f8e84464442a4ecdd  CHIP-tools/.dl/testing-server-b543/spl-400000-4000-500.bin
aba982c98d7c7434c3c785ef57549d04  CHIP-tools/.dl/testing-server-b543/spl-400000-4000-680.bin
58546d8581054d661ea2a9216a6bd0ba  CHIP-tools/.dl/testing-server-b543/sunxi-spl.bin
6b618fb3ce3f179e9712e4fe037efc08  CHIP-tools/.dl/testing-server-b543/u-boot-dtb.bin
9828c85c31ffbe2a8462db12c8810f39  CHIP-tools/.dl/testing-server-b543/uboot-40000.bin
52b5b50b0a0844b5cb0b2b2fb37bf951  CHIP-tools/.dl/testing-server-b543/uboot-400000.bin
```
## Uprade, Part 1: To Debian 9 (stretch)

The default images from NTC install Debian 8 (jessie), which is severly out of date and does not receive any security updates since way too long.

1. Connect to your chip using the USB serial connection: On your linux computer, run `screen /dev/ttyACM0 115200` and use user root password chip to log in.
2. Replace content of file `/etc/apt/sources.list` with this content:
```
deb http://ftp.de.debian.org/debian/ stretch main contrib non-free
deb-src http://ftp.de.debian.org/debian/ stretch main contrib non-free

deb http://security.debian.org/ stretch/updates main contrib non-free
deb-src http://security.debian.org/ stretch/updates main contrib non-free

deb http://ftp.de.debian.org/debian stretch-backports main contrib non-free
deb-src http://ftp.de.debian.org/debian stretch-backports main contrib non-free

deb http://chip.jfpossibilities.com/chip/debian/repo jessie main
```
3. Change the host name and connect C.H.I.P to your wireless network with `nmtui`.
4. Log out and back in.
5. Then install screen and locales, configure locales and timezone:
   *  `apt update`
   *  `apt install screen locales`
   *  `dpkg-reconfigure locales tzdata`
6. Execute the distribution upgrade to Stretch in a `screen` terminal executing on the C.H.I.P.:
   * `apt dist-upgrade`
7. The upgrade process will ask questions:
   * Install the maintainer's version of `sshd-config`
   * Keep the locally installed version of all other configuration files when asked.
8. The network may disconnect when Network Manager is upgraded.

## Upgrade to Debian 10 (buster)

The upgrade to Stretch may have installed a new kernel, which really is the latest kernel that NTC has published for Jessie. 
Newer Debian releases will work with this old kernel for some time. 
Reboot to activate the new kernel if you have not done so since installing yet.

Reconnect to wireless network. Debian 9 Stretch seems to be still supported in 2020. You may decide to keep Stretch and not upgrade to Debian 10 Buster. 
I want to upgrade to current Debian 10 Buster. This is what I do:

1. Replace all occurrences of "stretch" with "buster" in `/etc/apt/sources.list` (if you are using nano: search and replace is C-\)
2. Execute the following commands in a `screen` terminal.
3. `apt update`
4. `apt dist-upgrade`
   * When asked, keep the installed version of config files.
5. Replace the various ntp "pool" entries in /etc/ntp.conf with a single server entry pointing to your router.
6. Do not uninstall "no longer needed" packages with apt autoremove. C.H.I.P. will not boot after doing this.
   * Find out which packages are actually required and set them to manually installed.

## Fix ssh host keys
Connect to the just upgraded C.H.I.P. via ssh to verify that this works.  If it does, 
check if file /etc/rc.local.orig exits.  If it does, execute
```
mv /etc/rc.local.orig /etc/rc.local
```
to prevent host keys from changing with every reboot.

## Disable WiFi power saving to speed up WLAN
```
sudo apt install iw
sudo nano /etc/rc.local # Add line /sbin/iw dev wlan0 set power_save off
sudo /sbin/iw dev wlan0 set power_save off
```
