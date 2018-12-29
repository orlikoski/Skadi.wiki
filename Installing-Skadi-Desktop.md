# Summary
These instructions are for the installation of the Ubuntu desktop environment on top of a Skadi Server installation

Execute the following commands
```
# Make Skadi background the default background
sudo cp /tmp/SkadiBackground.jpg /usr/share/backgrounds/SkadiBackground.jpg; \
sudo chmod 644 /usr/share/backgrounds/SkadiBackground.jpg; \
sudo ln -fs /usr/share/backgrounds/SkadiBackground.jpg /usr/share/backgrounds/DefaultBackground.jpg

# Add Skadi default bookmarks to Desktop
sudo mkdir -p /home/skadi/.mozilla/firefox/eozwibc3.default/
sudo chown -R skadi:skadi /home/skadi/.mozilla
sudo cp /tmp/places.sqlite /home/skadi/.mozilla/firefox/eozwibc3.default/places.sqlite
sudo chmod 644 /home/skadi/.mozilla/firefox/eozwibc3.default/places.sqlite
```