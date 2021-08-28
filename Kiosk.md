**1. Console autologin**

`sudo raspi-config` -> Boot options

**2. Install minimum GUI components and Chromium**

`sudo apt-get install --no-install-recommends xserver-xorg x11-xserver-utils xinit openbox`

`sudo apt-get install --no-install-recommends chromium-browser`

**3. Edit Openbox config**

`sudo nano /etc/xdg/openbox/autostart`

Add:

```
xset -dpms            # turn off display power management system
xset s noblank        # turn off screen blanking
xset s off            # turn off screen saver

# Remove exit errors from the config files that could trigger a warning
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/' ~/.config/chromium/'Local State'
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/; s/"exit_type":"[^"]\+"/"exit_type":"Normal"/' ~/.config/chromium/Default/Preferences

# Run Chromium in kiosk mode
chromium-browser  --noerrdialogs --disable-infobars --kiosk $KIOSK_URL
```

**4. Setup the environment**

`sudo nano /etc/xdg/openbox/environment`

Add:

```
export KIOSK_URL=http://localhost:8000
```

**5. Start the X server on boot**

`touch ~/.bash_profile`

`sudo nano ~/.bash_profile`

Add:

```
[[ -z $DISPLAY && $XDG_VTNR -eq 1 ]] && startx -- -nocursor

# uncomment for a colored prompt, if the terminal has the capability; turned
# off by default to not distract the user: the focus in a terminal window
# should be on the output of commands, not on the prompt
force_color_prompt=yes

if [ -n "$force_color_prompt" ]; then
    if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
        # We have color support; assume it's compliant with Ecma-48
        # (ISO/IEC-6429). (Lack of such support is extremely rare, and such
        # a case would tend to support setf rather than setaf.)
        color_prompt=yes
    else
        color_prompt=
    fi
fi

if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w \$\[\033[00m\] '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
unset color_prompt force_color_prompt

```

**Fixes for hardware acceleration in Chromium**

```
sudo apt-get install libgles2-mesa
sudo apt-get install mesa-utils
sudo apt-get install libsdl2-dev
```

or

```
libgles2-mesa-dev
```

(todo: verify solutions)

Enable hardware acceleration in raspi-config

Chromium flags

`chromium-browser --kiosk --noerrdialogs --use-gl=egl --enable-gpu-rasterization --enable-native-gpu-memory-buffers --ignore-gpu-blacklist --disable-infobars --check-for-update-interval=1 --simulate-critical-update`

Source: https://desertbot.io/blog/raspberry-pi-touchscreen-kiosk-setup
