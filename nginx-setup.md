Run this:

```
sudo apt install nginx -y

sudo vi /etc/nginx/sites-available/nke-apps
```

paste these contents [nginx-config](configs/nke-apps)

```
sudo ln -s /etc/nginx/sites-available/nke-apps /etc/nginx/sites-enabled/
sudo service nginx restart

```

create startup.sh for tracker and family routine tracker
#!/usr/bin/bash
~/.venvs/hailthealmighty/bin/streamlit run ~/HailTheAlmighty/multi-params-visualizer/App.py --server.port 4444 --server.address 127.0.0.1  --server.enableXsrfProtection false  --server.enableCORS false  > /dev/null 2>&1 & 
~/.venvs/hailthealmighty/bin/gunicorn  --chdir ~/HailTheAlmighty/familyhealthtracker --workers 2 --bind 127.0.0.1:11145 App:app > /dev/null 2>&1 &
