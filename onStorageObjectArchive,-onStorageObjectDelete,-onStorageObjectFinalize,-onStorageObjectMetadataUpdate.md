```ts
onStorageObjectArchive(options?: StorageOptions, ...regions: Region[])
onStorageObjectDelete(options?: StorageOptions, ...regions: Region[])
onStorageObjectFinalize(options?: StorageOptions, ...regions: Region[])
onStorageObjectMetadataUpdate(options?: StorageOptions, ...regions: Region[])
```

These decorators specify that a function should [handle events for uploading, updating, or deleting of files and folders in Cloud Storage.](https://firebase.google.com/docs/functions/gcp-storage-events).

#### parameters
- **options**  
This is an optional `StorageOptions` parameter for passing in extra data to the decorator.

```ts
class StorageOptions {
    bucket?: string; // the storage bucket
}
```

- **regions**  
This is an optional list of [regions](https://firebase.google.com/docs/functions/locations) where the function should be deployed to.

#### example
```ts
import { onStorageObjectArchive, onStorageObjectDelete, onStorageObjectFinalize, onStorageObjectMetadataUpdate } from 'firefuncs';

export class StorageFunctions {
    @onStorageObjectFinalize()
    public async logUploadedObjects(object) {
        console.log(`Object upload at filepath ${object.name}`);
    }
}
```