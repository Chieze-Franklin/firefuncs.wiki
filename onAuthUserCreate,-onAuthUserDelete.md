```ts
onAuthUserCreate()
onAuthUserDelete()
```

These decorators specify that a function should [handle events relating to the creation and deletion of Firebase user accounts](https://firebase.google.com/docs/auth/extend-with-functions).

#### example
```ts
import { func, onAuthUserCreate, onAuthUserDelete } from 'firefuncs';

export class AuthUserFunctions {
    @func()
    @onAuthUserCreate()
    public async listenForWhenUserAccountIsCreated(user) {
        console.log('Newly authenticated user is:');
        console.log(user.displayName);
        // you can send a welcome email to `user.email`
    }

    @func()
    @onAuthUserDelete()
    public async listenForWhenUserAccountIsDeleted(user) {
        // you can send a farewell email to `user.email`
    }
}
```