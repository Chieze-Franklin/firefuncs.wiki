```ts
onCall(...regions: Region[])
```

The `onCall` decorator specifies that a function should [be callable directly from a Firebase app](https://firebase.google.com/docs/functions/callable).

#### parameters
- **regions**  
This is an optional list of [regions](https://firebase.google.com/docs/functions/locations) where the function should be deployed to.