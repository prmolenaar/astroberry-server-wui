# astroberry-server-wui
Astroberry Server WUI is a web interface for Astroberry Server

# Installation

```bash
# 1. System deps
sudo apt update
sudo apt install -y nginx websockify python3-pip python3-flask python3-flask-socketio python3-gevent python3-numpy python3-pil gpsd

# 2. Create virtual environment
python3 -m venv .venv
source .venv/bin/activate
pip install -r ./files/astropanel/requirements.txt
pip install -r ./files/gpspanel/requirements.txt
deactivate

# 3. Create Log directory assuming user astroberry already exists and is the main user
sudo mkdir -p /var/log/astroberry

# 4. Install via cmake < v3.13
cmake -B build
cd build
sudo make install

# 5. Enable nginx site
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/astroberry /etc/nginx/sites-enabled/

#6. Install virtualgps
cd ..
git clone https://github.com/prmolenaar/virtualgps.git

# 7. Create virtual environment
cd virtualgps
python3 -m venv .venv
source .venv/bin/activate
pip install -r ./files/astropanel/requirements.txt
deactivate

# 8. Install via cmake < v3.13
cmake -B build
cd build
sudo make install
cd ..

# 9. Enable + start
sudo systemctl daemon-reload
sudo systemctl enable virtualgps gpspanel astropanel indiwebmanager novnc nginx
sudo systemctl restart virtualgps gpspanel astropanel indiwebmanager novnc nginx
sudo systemctl status virtualgps gpspanel astropanel indiwebmanager novnc nginx
```
