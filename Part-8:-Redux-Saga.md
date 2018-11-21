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




