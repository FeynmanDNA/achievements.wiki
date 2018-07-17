**Q: Where are I find the gateway URLs to different firebase database?**

Firebase db configured at `/src/achievementsApp/config.js`.

**Q: In the `/public/lti.html`, the firebase database config is initialized to be the dev-version. But this has no effect for the built after ‘npm run build’ for prod branch. In fact, if we change the config in /src/achievementsApp/config.js to be prod-version, neither the /public/lti.html nor the /.firebaserc’s projects object has any effect on the firebase db location. Any comments on this?**

It’s task organization task. If you firebase project then you have to change all related files. I’ll add that note to README

**Q: what role does the `.firebaserc` file play in determining the firebase database?**

firebase deploy without project option takes this value from `.firebaserc` (https://firebase.google.com/docs/cli/#source_control_and_project_aliases). “Project aliases for firebase projects are defined in the .firebaserc file. While using an alias, all project-specific commands (like firebase deploy or firebase data:get) will run against the currently used project. If only one alias is defined in your project directory it will be used automatically.”

**Q: Is ‘firebase deploy’ command necessary to run the project locally, or is `yarn install` + `yarn start` sufficient to develop this project locally?**

If you use existing firebase project then you need only `npm|yarn start`

**Q: What is Firebase hosting?**

According to Google Firebase [firebase hosting docs](https://firebase.google.com/docs/hosting/):
> "You can now build an entire application purely with static files like HTML, CSS, and JS. Firebase hosting is tailored for frontend applications. Firebase hosting is a **developer-focused, static web hosting provider** that is fast, secure, and reliable. No matter where the user, the content is delivered fast. Files deployed to **Firebase hosting are cached on SSDs at CDN servers around the world**... Your users get a reliable low-latency experience. And every site is served over secure connection. Firebase hosting **automatically provisions and configures an SSL certificate** for each site deployed. Deploying your app from a local directory to the web **only takes one command**.




