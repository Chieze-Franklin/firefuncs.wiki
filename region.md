```ts
region(...regions: Region[])
```

The `region` decorator is an auxiliary decorator that specifies the region (or list of regions) a function should be deployed to.

#### parameters
- **regions**  
This is an optional list of [regions](https://firebase.google.com/docs/functions/locations) where the function should be deployed to.

#### example
```ts
import { func, region, onHttpsRequest } from 'firefuncs';

export class Records {
    @func()
    @region('europe-west1')
    @onHttpsRequest()
    public async hello(req, res) {
        res.send('Hello World!');
    }
}
```
