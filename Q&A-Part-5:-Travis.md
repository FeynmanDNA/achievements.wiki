**Q: What is the use of .travis.yml in the app? In the current prod-branch, the deploy’s project is assigned to “achievements-prod”, but the master branch’s deploy’s project is assigned to “achievements-dev”. How does changing the project here affect the firebase database?**

It selects different databases at Travis build. As far as I know, achievements-prod doesn’t use travis at all but achievements-dev and testing versions are.


