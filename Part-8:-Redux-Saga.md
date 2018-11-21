### Saga vs Thunk
**Saga**:
* Thread
* Built in Commands
* Learning Curve
* Generators

Saga is independent. It does not connect with the Redux down to the component levels. It is more like a **daemon**, a background running process. It has its own built-in commands for organizing side-effects with.

**Thunk**:
* Modify actions
* Promises
* Easy implementation
* Function/Callback

Thunk modifies the action in the Redux connect methods, props, component level. It is injecting itself into the action creators.

### Generators
Generators can mimic the chaining promise behavior. Pausing and resuming function execution. 

Fetch endpoint 1 -> Fetch endpoint 2 -> Fetch endpoint 3 -> Fetch endpoint 4
**Step through iterations of function**

Generator Function will return a generator object. Iterations determined by **yield** keyword inside the generator function. `.next()` on generator object instance returns the object `(value, done)`. 

```javascript
function* myGenerator(i) {
    yield i + 1
    yield i + 2
}

const gen = myGenerator(1) // {value: <T>, done: bool}

gen.next()
gen.next()
```

### Sagas vs Middleware

How does our Sagas middleware know when we want to wait for one of our side-effects to return to use later in our function?

When does it know when we need the return response, and not iterate the responses really quickly, and leave us with a bunch of undefined, because we are waiting for a promise to resolve?

**We solve this issues by using the commands that come built in with Sagas**

**BLOCKING**
- Call
- Take
- Race
- Cancelled
- **Pauses generator execution until resolution**

**NON-BLOCKING**
- PUT
- FORK
- SPAWN
- CANCEL
- ACTIONCHANNEL
- **initiates and continues, same thread or separate, can be cancelled, special testing utils**

We can do whatever side-effects we need, be it ajax, blah blah, just wrap the side effects inside the built-in commands.

### Call & Put

**CALL** (blocking effect)
```
call(fn, ...args)
```

**PUT** (non-blocking effect)
```
takes object, dispatches action (Success Action)
```


### References
[Redux Youtube](https://www.youtube.com/watch?v=UnNLJvHKfSY&t=18s)




