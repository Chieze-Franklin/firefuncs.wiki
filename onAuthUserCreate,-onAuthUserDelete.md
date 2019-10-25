```ts
onAuthUserCreate(...regions: Region[])
onAuthUserDelete(...regions: Region[])
```

These decorators specify that a function should [handle events relating to the creation and deletion of Firebase user accounts](https://firebase.google.com/docs/auth/extend-with-functions).

#### parameters
- **regions**  
This is an optional list of [regions](https://firebase.google.com/docs/functions/locations) where the function should be deployed to.

#### example
```ts
import { onAuthUserCreate, onAuthUserDelete } from 'firefuncs';

export class AuthUserFunctions {
    @onAuthUserCreate()
    public async listenForWhenUserAccountIsCreated(user) {
        console.log('Newly authenticated user is:');
        console.log(user.displayName);
        // you can send a welcome email to `user.email`
    }
    @onAuthUserDelete()
    public async listenForWhenUserAccountIsDeleted(user) {
        // you can send a farewell email to `user.email`
    }
}
```