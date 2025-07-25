
## Setting up and using systemd for restarts
### 1. Create a .service file at this location: /etc/systemd/system/
```[Unit]
Description=Start Bot with Docker Compose
After=network.target docker.service
Requires=docker.service

[Service]
WorkingDirectory=PATH_TO_REPO
ExecStart=/usr/bin/make MAKE_COMMAND_TO_RUN_BOT

[Install]
WantedBy=multi-user.target
```

### 2. Run commands to refresh systemd for our new file
`sudo systemctl daemon-reexec`
`sudo systemctl daemon-reload`

### 3. Enable and start the new .service file
`sudo systemctl enable derek-bot.service`
`sudo systemctl start derek-bot.service`