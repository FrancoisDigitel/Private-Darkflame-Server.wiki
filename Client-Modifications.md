### Survival

The client script for the survival minigame has a bug in it which can cause the minigame to not load. To fix this, follow these instructions:
* Open `res/scripts/ai/minigame/survival/l_zone_survival_client.lua`
* Navigate to line `617`
* Change `PlayerReady(self)` to `onPlayerReady(self)`
* Save the file, overriding read-only mode if required

If you still experience the bug, try deleting/renaming `res/pack/scripts.pak`.

### Brick-By-Brick building

Brick-By-Brick building requires `PATCHSERVERIP=0:` in the `boot.cfg` to point to an HTTP server that always returns `HTTP 404 - Not Found` for all requests. This can be achieved by pointing it to `localhost` while having `sudo python -m http.server 80` running in the background.
