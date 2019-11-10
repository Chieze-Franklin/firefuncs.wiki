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
import * as admin from 'firebase-admin';
import * as functions from 'firebase-functions';
import { onStorageObjectArchive, onStorageObjectDelete, onStorageObjectFinalize, onStorageObjectMetadataUpdate } from 'firefuncs';

admin.initializeApp(functions.config().firebase);

export class FirestoreFunctions {
    @onDatabaseCreate('/messages/{pushId}/original')
    public async makeUppercase(snapshot, context) {
        const original = snapshot.val();
        console.log('Uppercasing', context.params.pushId, original);
        const uppercase = original.toUpperCase();
        return snapshot.ref.parent.child('uppercase').set(uppercase);
    }
    @onDatabaseWrite('/messages/{pushId}/original')
    public async makeUppercase2(change, context) {
        if (change.before.exists()) {
            return null;
        }
        // Exit when the data is deleted.
        if (!change.after.exists()) {
            return null;
        }
        const original = change.after.val();
        const uppercase = original.toUpperCase();
        return change.after.ref.parent.child('uppercase').set(uppercase);
    }
}
```