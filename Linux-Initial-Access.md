- [[Home]]
# Setting up EasyTier
### Download from the EasyTier Github releases page
Download this zip file onto your linux VM:<br>
https://github.com/EasyTier/EasyTier/releases/download/v2.7.0/easytier-linux-x86_64-v2.7.0.zip

Unzip:
```
cd ~/Downloads
unzip easytier-linux-x86_64-v2.7.0.zip
```

Move needed files to correct directory:
```
sudo mkdir -p /opt/easytier
sudo mv easytier-core easytier-cli /opt/easytier
```

Get your service file from: https://tinyurl.com/vk3daf49<br>

Copy it to systemd:
```
cp ~/Downloads/first.last-easytier.service /etc/systemd/system/easytier.service
```

Reload systemd and start Easytier:
```
sudo systemctl daemon-reload
sudo systemctl enable easytier.service
sudo systemctl start easytier.service
sudo systemctl status easytier.service
```

Verify easytier works:
```
sudo /opt/easytier/easytier-cli peer
```
Expected output:<br>
<img width="815" height="144" alt="{8FDF219C-2481-4B6D-9F46-A01D30F919CC}" src="https://github.com/user-attachments/assets/2ed38a3f-7496-4bd6-8f81-f5a8183148c4" />

You should now be able to ssh to your machine

# Backdoor an Application

# Backdoor a .deb package

# Stolen Credentials: ssh_login

# Verify, Document, Clean Up