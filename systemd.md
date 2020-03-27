Create service file: 
 
    sudo nano /etc/systemd/system/myname.service

Edit file:  

    [Unit]
    Description=My Miscellaneous Service
    After=network.target
    
    [Service]
    Type=simple
    User=user
    WorkingDirectory=/home/user
    ExecStart=/usr/bin/python3 -m http.server 8000 --bind 0.0.0.0
    Restart=always
    RestartSec=2
    
    [Install]
    WantedBy=multi-user.target

Activate service:  

    sudo su
    systemctl daemon-reload
    systemctl restart myservice.service
    systemctl enable myservice.service