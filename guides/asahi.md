# Asahi Linux installation

Installer: https://fedora-asahi-remix.org

#### Set Dvorak keyboard layout in login screen

```
localectl set-keymap dvorak
```

#### Only charge the battery to 80% ([source](https://social.treehouse.systems/@AsahiLinux/110560192550506827)):

Install tlp: https://linrunner.de/tlp/installation/fedora.html

Edit the tlp config file:

```
sudo nvim /etc/tlp.conf
```

Uncomment these lines:

```
START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80

START_CHARGE_THRESH_BAT1=75
STOP_CHARGE_THRESH_BAT1=80
```

Ideally restart to see if tlp starts up on boot. Alternatively, activate tlp now:

```
sudo tlp start
```

NOTE: The below command no longer works as of Sep 2025 due to changes to the Apple firmware. See https://github.com/AsahiLinux/linux/issues/410.

```
echo 'SUBSYSTEM=="power_supply", KERNEL=="macsmc-battery", ATTR{charge_control_end_threshold}="80"' | sudo tee /etc/udev/rules.d/10-battery.rules
```

The changes take effect after the next reboot.

#### Software app

- install Console
- install all updates

#### Install NeoVim:

```
sudo dnf install neovim -y
```

#### Make "y" the default action in dnf: 

```
sudo nvim /etc/dnf/dnf.conf
```

Add:

```
defaultyes=True
``` 

[source](https://www.reddit.com/r/Fedora/comments/rpttto/make_y_the_default_action_in_dnf)

### dot-files

- [GitHub SSH setup](https://github.com/kevgo/dot-files/blob/main/guides/github.md)
- [install dot files](https://github.com/kevgo/dot-files/blob/main/guides/install-dotfiles.md)
- now you can finish the [Vim installation](vim_installation.md)

#### Make Fn keys be Fn keys

```
sudo grubby --update-kernel=ALL --args="hid_apple.fnmode=2"
```

[source](https://discussion.fedoraproject.org/t/customize-f-keys-to-work-without-having-to-press-fn-f-keys/87408)

#### remap the right option key to forward-delete

1. install [keyd](https://copr.fedorainfracloud.org/coprs/fmonteghetti/keyd):

2. ```
   sudo mkdir /etc/keyd
   ```
3. ```
   sudo nvim /etc/keyd/default.conf
   ```
   and enter this content:

   ```
   [ids]
   *

   [main]
   leftmeta = noop
   rightalt = delete

   # Maps capslock to escape when pressed and control when held.
   capslock = overload(control, esc)
   ```
4. enable the service

   ```
   sudo systemctl enable keyd
   sudo systemctl start keyd
   ```

#### enable the screen space around the notch

```
sudo grubby --update-kernel=ALL --args=apple_dcp.show_notch=1
```

If that doesn't work:

```
sudo nvim /etc/default/grub
```

Find the GRUB_CMDLINE_LINUX_DEFAULT line and append apple_dcp.show_notch=1 inside the quotes.
Keep whatever existing flags you already have in that line and simply add apple_dcp.show_notch=1 at the end.

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash apple_dcp.show_notch=1"
```

Regenerate the GRUB configuration and reboot:

```
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Move the clock to the right:

https://extensions.gnome.org/extension/2/move-clock

#### gnome tweaks

```
sudo dnf install gnome-tweaks -y
```

- Fonts > Antialiasing > Subpixel (if using external monitor)

#### disable the shutdown/restart confirmation dialogs

`dconf-editor` > org > gnome > gnome-session > uncheck "logout-prompt"

#### display the day of week in the top bar

`dconf-editor` > search for "weekday" > enable

#### change mouse cursor size

- run `dconf-editor`
- navigate to `org/gnome/desktop/interface/cursor-size`
- change the setting from default to `16`

### Go

```
sudo dnf install golang -y
```

### Git Town

```
git clone git@github.com:git-town/git-town.git
```

```
cd git-town
```

```
make install
```

### Fish shell

```
sudo dnf install fish -y
```

```
chsh -s $(which fish)
```

### Rust

https://rustup.rs

### Node

```
sudo dnf install nodejs -y
```

### VS Code

https://code.visualstudio.com/docs/setup/linux#_rhel-fedora-and-centos-based-distributions

### ripgrep

```
sudo dnf install ripgrep -y
```

### bat

```
sudo dnf install bat -y
```
