```ts
onHttpsCall()
```

The `onHttpsCall` decorator specifies that a function should [be callable directly from a Firebase app](https://firebase.google.com/docs/functions/callable).

------------------------

```ts
onHttpsRequest(path: string = '/', options?: RequestOptions)
```

The `onRequest` decorator specifies that a function should [handle an HTTP request](https://firebase.google.com/docs/functions/http-events).

#### parameters
- **path**  
This is a `string` parameter that represents an [Express-style route path](https://expressjs.com/en/guide/routing.html), like `/users/:id`.

- **options**  
This is an optional `RequestOptions` parameter for passing in extra data to the decorator.

```ts
class RequestOptions {
    method?: RequestMethodType;
    middleware?: typeof RequestMiddleware[];
}

class RequestMiddleware {
    middleware(req, res, next) {}
}

type RequestMethodType = "delete" | "get" | "options" | "post" | "put"
```

- **regions**  
This is an optional list of [regions](https://firebase.google.com/docs/functions/locations) where the function should be deployed to.

#### example
```ts
import { onRequest } from 'firefuncs';

export class Records {
    @onRequest()
    public async hello(req, res) {
        res.send('Hello World!');
    }

    @onRequest('/', {
        method: 'post',
        middleware: [InitMiddleware, AuthMiddleware]
    }, 'europe-west1')
    public async save(req, res) {
        try {
            const db = req.firestore.db;
            await db.collection('records').add({ ...req.body });
            res.send('Added records successfully');
        } catch (error) {
            res.send({ error })
        }
    }
}

class AuthClientMiddleware {
    async middleware(req, res, next) {
        console.log('Authenticate the request here');
    }
}

class InitMiddleware {
    async middleware(req, res, next) {
        console.log('Initialize the Firebase app here');
    }
}
```

>> **Note:** A middleware is any class that has a method named `middleware` with the same signature as an [Express middleware](https://expressjs.com/en/guide/using-middleware.html).