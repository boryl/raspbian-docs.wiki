Create service file: 
 
    sudo nano /etc/systemd/system/webserver.service

Edit file:  

    [Unit]
    Description=Webserver service
    After=network.target
    
    [Service]
    Type=simple
    User=pi
    WorkingDirectory=/home/pi/frontend
    ExecStart=/usr/bin/python3 -m http.server 8000 --bind 0.0.0.0
    Restart=always
    RestartSec=2
    
    [Install]
    WantedBy=multi-user.target

Activate service:  

    sudo systemctl daemon-reload
    sudo systemctl restart myservice.service
    sudo systemctl enable myservice.service