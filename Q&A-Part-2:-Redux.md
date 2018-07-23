**Q: What is Redux and why do we need it?**

[From Dan's Egghead tutorials](https://egghead.io/lessons/react-redux-the-single-immutable-state-tree) on Redux:

First principle of Redux: **the single immutable state tree**. For the React app with Redux, you are going to represent the whole state of your application as a **single JavaScript object**. All mutations, and changes the state in Redux are explicit. It is possible to keep track of all of them.

The second principle of Redux is: **the state tree is read-only/immutable**. Instead, anytime you want to change the state, you need to **dispatch an action**. 

An action is a plain JavaScript object describing the change. Just like **the state is the minimal representation of the data in your app**, the **action is the minimal representation of the change to that data**.

The structure of the `action` object is up to you, but it must have a `type` property, which cannot be `undefined`. Different apps will have different `types` of `actions`. 

Components do not need to know how the states are being changed, it just need to **dispatch an action**. 

Now you know the second principle of Redux -- the state is read only. The only way to change the state tree is by dispatching an action. An action is a plain JavaScript object, describing in the minimal way what changed in the application. Whether it is initiated by a network request or by user interaction, any data that gets into the Redux application gets there by actions.