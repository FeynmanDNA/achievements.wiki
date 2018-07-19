**Q: What is Travis CI?**

[Firecast video](https://www.youtube.com/watch?v=QLVzozWDYAs&index=13&list=PLl-K7zZEsYLmnJ_FpMOZgyg6XcIGBu2OX):

Travis CI is a continuous integration (CI) service that help you set up your github repos to deploy to a Firebase hosting after a successful git push/pull request. 

Usually, with local command line tool, you can deploy to Firebase hosting with just one command: `firebase deploy` (given you are logged in locally and have access to `deploy`). But when you do continuous integration, you might not have access to the local login, so you will need a `--token` flag after the `firebase deploy` command, and the `--token` takes a `$FIREBASE_TOKEN`. The firebase token can be gotten by `firebase login:ci` in the command line, and this will take you to the browser to login and print you the Firebase Token. 

With Travis CI, it can do a build, and make sure the test pass, push to Firebase hosting etc. 



**Q: What is the use of .travis.yml in the app? In the current prod-branch, the deploy’s project is assigned to “achievements-prod”, but the master branch’s deploy’s project is assigned to “achievements-dev”. How does changing the project here affect the firebase database?**

It selects different databases at Travis build. As far as I know, achievements-prod doesn’t use travis at all but achievements-dev and testing versions are.


