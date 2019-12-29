## Adding and removing banners to the front page

The `img/banners` directory houses all the banners that cycle through on the front page. Simply add new ones to the git repo and they will show up on deployment.

Since the deployment strategy uses `git checkout` and not `git pull`, old banners will still remain on the server even if they are removed from git. They must be removed from the `img/banners` subdirectory manually.
