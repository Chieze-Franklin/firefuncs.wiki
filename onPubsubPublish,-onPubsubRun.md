```ts
onSchedule(schedule: string, options?: ScheduleOptions, ...regions: Region[])
```

The `onSchedule` decorator specifies that a function should [run at specified times](https://firebase.google.com/docs/functions/schedule-functions).

#### parameters
- **schedule**  
This is a `string` parameter that represents when you want the function to run. Both Unix Crontab and AppEngine syntax are supported.

- **options**  
This is an optional `ScheduleOptions` parameter for passing in extra data to the decorator.

```ts
class ScheduleOptions {
    timeZone?: string;
}
```

- **regions**  
This is an optional list of [regions](https://firebase.google.com/docs/functions/locations) where the function should be deployed to.

#### example
```ts
import { onSchedule } from 'firefuncs';

export class Schedules {
    @onSchedule('every 5 minutes')
    public async scheduledFunction(context) {
        console.log('This will be run every 5 minutes!');
        return null;
    }
    @onSchedule('5 11 * * *', {
        timeZone: 'America/New_York'
    }, 'europe-west1')
    public async scheduledFunctionCrontab(context) {
        console.log('This will be run every day at 11:05 AM Eastern!');
        return null;
    }
}
```