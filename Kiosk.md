**1. Console autologin**

`sudo raspi-config` -> Boot options

**2. Install Chromium, xinit and xdotool**

`sudo apt-get install chromium-browser`

`sudo apt-get install xinit`

`apt-get install xdotool`

**3. Setup kiosk**

`nano ~/.xinitrc`

Add:

```
#!/bin/sh
xset s off
xset s noblank
xset -dpms

exec chromium-browser --incognito --kiosk http://your-site
```

**4. Autostart**

`nano ~/.profile`

Add:

```
if [ -z "$SSH_TTY" ]; then
    startx -- -nocursor
fi
```

Source: http://badlywired.com/2017/09/recipe-for-a-raspberry-pi-kiosk/

Alternative: https://desertbot.io/blog/raspberry-pi-touchscreen-kiosk-setup
```
# source the user's bashrc if it exists
if [ -f "${HOME}/.bashrc" ] ; then
  source "${HOME}/.bashrc"
fi
```

Color bash_rc
```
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