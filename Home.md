Welcome to the Double-Click Fix wiki!

# Planned features
## Windows Store
- publish the app (for free) in windows store (msix)
- store settings in the correct place (not app.config). This also makes upgrades easier. `Windows.Storage.ApplicationData`.
- show UI at first launch. 
- Register app for startup automatically (on install)

## Tests on github
Run tests in github action. See 
- [https://github.com/robrich/net-testing-xunit-moq](https://github.com/robrich/net-testing-xunit-moq)
- [https://www.youtube.com/watch?v=j91wIZPpHs8&t=1s&ab_channel=NDCConferences](https://www.youtube.com/watch?v=j91wIZPpHs8&t=1s&ab_channel=NDCConferences)

# Other ideas 
- Upgrade github actions. See https://github.com/nenning/DoubleClickFix/commit/01d3bf5fcbeedc1424035ae1d830869a16cb0714

## for store
- add github link to UI
- try in-app purchase (just out of interest: "buy me a coffee")

# Creating a release
`git tag -a v1.0.1.0`

`git push origin v1.0.1.0`
