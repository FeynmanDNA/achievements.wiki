**Q: What is the structure of the React app?**
```
/src/
├── achievementsApp (global configs of the app)
├── assets (static files)
├── components (presentational components)
├── containers (stateful components)
├── includes (for git submodules in future versions)
└── services (interaction with backend)
```
**Q: What is the difference between components in `/src/components` and in `/src/containers`?**

It’s splitting code by connected and presentational components. Items at `/src/components` has no clue about redux store when `/src/containers` assumes all responsibility for working with this stuff. Our components not fully idiomatic since they still aware of `actions` and `dispatch`, eventually they should be refactored to use specific props actions passed from parent containers. You could find more info at (https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0).

**Q: Why some components are `React.PureComponent` while others are `React.Component`?**

?

**Q: How do you style the text with `<Typography />`, instead of having separate CSS files?**

The UI library we use is [Material-UI](https://material-ui.com/). `<Typography />` is one of Material-UI's components that make it easier to develop with consistent styles. 

**Q: `APP_SETTING` from `/src/achievementsApp/config.js` is in charge of  `<AppBar />`’s color, either “inherit” or “primary”. In the source file, it is defined as:   `isSuggesting: window.location.href.includes("isSuggesting=true")`. What does the `isSuggesting` do? And “inherit” is defined as white right?**

`window.location.href.includes("isSuggesting=true")` is to detect the URL query parameter `isSuggesting`. `isSuggesting` is just URL flag that enables some visualization features like alternative colors and buttons. In fact, it’s just a temporary thing, eventually all changes under this flag should be merged in basic version or removed.

To specify `isSuggesting` flag manually in URL, add the URL parameter before the hash router's `#`, like `https://achievements-dev.firebaseapp.com/?isSuggesting=true#/home`

**Q: What is the difference between Cohort and Cohorts in src/containers**

`Cohorts` provides list of cohort and `Cohort` provides list of Courses belong to single Cohort

**Q: What is the hash key doing in the URL?**

From https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf. 

**Q: Some of the Components in this app are returning `<Fragment>{child elements}</Fragment>`. What is the `<Fragment />` here?**

`<Fragment>` is from React official library. We can use `<Fragment>` or `<React.Fragment>` to wrap multiple elements, since “Adjacent JSX elements must be wrapped in an enclosing tag”, instead of keep using `<div></div>`. 


