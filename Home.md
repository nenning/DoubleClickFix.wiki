Welcome to the Double-Click Fix wiki!

# Planned features
- publish the app (for free) in windows store (msix)
- store settings in the correct place (not app.config). This also makes upgrades easier. Not sure how `Windows.Storage.ApplicationData` can be used from WinForms :-(
- show UI at first launch (if app is not registered or settings don't exist)? Or register app for startup automatically (on install?)

# Other ideas
- add github link to UI
- try in-app purchase (just out of interest: "buy me a coffee")

# Creating a release
`git tag -a v1.0.1.0`

`git push origin v1.0.1.0`
