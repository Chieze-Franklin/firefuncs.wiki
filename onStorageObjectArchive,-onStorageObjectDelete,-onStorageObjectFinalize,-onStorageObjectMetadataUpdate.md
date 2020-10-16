```ts
onStorageObjectArchive()
onStorageObjectDelete()
onStorageObjectFinalize()
onStorageObjectMetadataUpdate()
```

These decorators specify that a function should [handle events for uploading, updating, or deleting of files and folders in Cloud Storage.](https://firebase.google.com/docs/functions/gcp-storage-events).

#### auxiliary decorators

##### bucket

```ts
bucket(bucketName: string)
```

This decorator specifies the name of the storage bucket.

#### example
```ts
import { func, bucket, onStorageObjectFinalize } from 'firefuncs';

export class StorageFunctions {
    @func()
    @bucket('bucket1')
    @onStorageObjectFinalize()
    public async logUploadedObjects(object) {
        console.log(`Object uploaded at filepath ${object.name}`);
    }
}
```