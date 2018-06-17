**OS: Kubuntu 18.04 hardware:**

install cheese to get webcam working with zoom

**power configurations:**

open systems settings -> powermanagement *Under energy savings make the following change for each tab (On AC, On Battery, On Low Battery) *Scroll Down to Button Events Handling: Set When Laptop Lid Closed to Suspend *Under activity settings scroll down to Button Events Handling: Set When Laptop Lid Closed to Suspend
With sudo modify /etc/systemd/logind.conf
un-comment :HandleSuspendKey=suspend,HandleLidSwitch=suspend,HandleLidSwitchDocked=suspend

**Global hotkeys Customizations:**

Change Desktop Left : ctrl+shift+left
Change Desktop Right: ctrl+shift+right
Change Desktop of selected window left : command+shift+left --- command will show up as meta
Change Desktop of selected window right : command+shift+right
Open Terminal window : ctrl+alt+t

**Software:**

install chrome
install vim
install curl
install openvpn
setup vpnunlimited to work with openvpn config file not uploaded to github, regenerate as needed
write bash script for turning on/off vpn scripts are written and uploaded to github *configure symbolic link to turn on: command is vpnconnect *configure symbolic link to turn off: command is vpndisconnect
install git
install autokey


**VPN Setup**
Create shortcut with icon to launch vpn_connect.sh script
create a file in sudoers.d to run vpn_connect.sh script without password
chmod 555 vpn_connect.sh
chattr +i vpn_connect.sh  -- ensure file cannot be modified by setting the immutable attribute

**Konsole/Terminal Config**
Change color scheme to green on black - this allows for file a doc color differentiation

**Vim:**

install pathogen for vim
install nerdTREE for vim
install weechat -- need to learn how to use
modify vim so nerdTREE closes if no other files are open. This is in my .vimrc file *.vimrc uploaded to github