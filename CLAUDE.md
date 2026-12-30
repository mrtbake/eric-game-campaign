# ERIC: The Eternal Dad

The game is `eric_game_campaign.html`. Do not rename it: its name is part of the public link. `eric_game_campaign_v11_5a.html` is only a small page that forwards old links to it.

## Raise the version with every pushed update

Taylor uses the version number to tell which copy of the game is the latest. Go up by 0.1 each time (12.0, 12.1 ... 12.9, 13.0) and change all of these together:

1. `GAME_VERSION` near the end of `eric_game_campaign.html`. It sets the label on the title screen and the biking screen.
2. The `<title>` on the first line of the same file. Saved copies read it to find out that a newer version is online, so keep the form `Campaign v12.0`.
3. **Current version** in `README.md`.

Keep version numbers out of the play link. The game finds newer versions by itself.
