```ts
onPubsubPublish()
```

The `onPubsubPublish` decorator specifies that a function should run in response to a Cloud Pub/Sub message that is published. It must be used with the [@topic](https://github.com/Chieze-Franklin/firefuncs/wiki/onPubsubPublish,-onPubsubRun#topic) decorator.

#### auxiliary decorators

##### topic

```ts
topic(topicName: string)
```

This decorator specifies the Cloud Pub/Sub topic that the function listens to.

#### example
```ts
import { func, topic, onPubsubPublish } from 'firefuncs';

export class PubSub {
    @func()
    @topic('testing')
    @onPubsubPublish()
    public async testingConsumer(context) {
        console.log('This will be run every time a message is published to the "testing" topic');
        return null;
    }
}
```

-------------------------

```ts
onPubsubRun()
```

The `onPubsubRun` decorator specifies that a function should [run at specified times](https://firebase.google.com/docs/functions/schedule-functions). It must be used together with the [@schedule](https://github.com/Chieze-Franklin/firefuncs/wiki/onPubsubPublish,-onPubsubRun#schedule) decorator.

#### auxiliary decorators

##### schedule

```ts
schedule(scheduleString: string)
```

This decorator specifies when you want the function to run.

###### parameters
- **scheduleString**  
This is a `string` parameter that represents when you want the function to run. Both Unix Crontab and AppEngine syntax are supported.

##### retryConfig

```ts
retryConfig(config: ScheduleRetryConfig)
```

This decorator specifies the retry behaviour of the associated function. It must be used together with the [@schedule](https://github.com/Chieze-Franklin/firefuncs/wiki/onPubsubPublish,-onPubsubRun#schedule) decorator.

###### parameters
- **config**  
This is a `ScheduleRetryConfig` parameter that represents retry behaviour of the associated function.

```ts
interface ScheduleRetryConfig {
    retryCount?: number;
    maxRetryDuration?: string;
    minBackoffDuration?: string;
    maxBackoffDuration?: string;
    maxDoublings?: number;
}
```

##### timeZone

```ts
timeZone(timeZoneName: string)
```

This decorator specifies the time zone to be used. It must be used together with the [@schedule](https://github.com/Chieze-Franklin/firefuncs/wiki/onPubsubPublish,-onPubsubRun#schedule) decorator.

###### parameters
- **timeZoneName**  
This is a `string` parameter that represents the time zone to be used.

#### example
```ts
import { func, schedule, retryConfig, timeZone, onPubsubRun } from 'firefuncs';

export class PubSub {
    @func()
    @onSchedule('every 5 minutes')
    @retryConfig({ retryCount: 5 })
    @onPubsubRun()
    public async scheduledFunction(context) {
        console.log('This will be run every 5 minutes!');
        return null;
    }

    @func()
    @onSchedule('5 11 * * *')
    @timeZone('America/New_York')
    @onPubsubRun()
    public async scheduledFunctionCrontab(context) {
        console.log('This will be run every day at 11:05 AM Eastern!');
        return null;
    }
}
```