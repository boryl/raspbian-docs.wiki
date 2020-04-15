Add to Chromium startup:

    --remote-debugging-port=9222

Forward port:

    ssh -L9222:127.0.0.1:9222 user@raspberrypi.local

Browse to:

    http://localhost:9222/

https://stackoverflow.com/questions/27175908/how-can-i-debug-a-running-kiosk-mode-chrome-application