# ERIC: The Eternal Dad

## Raise the version with every pushed update

Taylor uses the version number to tell which copy of the game is the latest. Go up by 0.1 each time (11.6, 11.7, 11.8 ...) and change all of these together:

1. `GAME_VERSION` near the end of `eric_game_campaign_v11_5a.html`. It sets the label on the title screen.
2. The `<title>` on the first line of the same file. Old copies read it to find out that a newer version is online, so keep the form `Campaign v11.9`.
3. **Current version** in `README.md`.
4. The `?v=` at the end of the play online link in `README.md`. A new number makes browsers fetch the new game instead of a saved copy.

Do not rename the HTML file. Its name is part of the public link.
