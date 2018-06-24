**Q: Where are I find the gateway URLs to different firebase database?**

Firebase db configured at `/src/achievementsApp/config.js`.

**Q: In the `/public/lti.html`, the firebase database config is initialized to be the dev-version. But this has no effect for the built after ‘npm run build’ for prod branch. In fact, if we change the config in /src/achievementsApp/config.js to be prod-version, neither the /public/lti.html nor the /.firebaserc’s projects object has any effect on the firebase db location. Any comments on this?**

It’s task organization task. If you firebase project then you have to change all related files. I’ll add that note to README


