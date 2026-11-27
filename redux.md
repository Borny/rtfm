# Redux

- [Actions](#actions)
- [Reducers](#reducers)
- [Stores](#stores)
- [Combine Reducer](#combine-reducer)
- [Get the properties](#get-the-properties)
  - [useSelector()](#useselector)

```javascript
```

---

## Actions

---

- an action is **dispatched** : useDispatch

---

## Reducers

---

Holds the initial state of an object

---

## Stores

---

Central store to all the app.
When a value changes, it is available for all the app

---

## Combine Reducer

---

Merges all the reducers

---

## Get the properties

---

Will give access to all the states:

### useSelector()

Will allow us to get data out of the store

```javascript
useSelector(state  => state.[nameOfTheReducerInRouteReducerInAppJS])
```

useSeelctor


**Workflow**
component (useSelector) => app.js => reducer
