
<br/>

### Chat-app creates a client with common settings.


```java

final String blobUrl = "https://anustorageandroid2.blob.core.windows.net";

StorageBlobClient client1 = new StorageBlobClient.Builder("contoso.chatapp")
    .setBlobServiceUrl(blobUrl)
    .setRequiredNetworkType(NetworkType.METERED)
    .build();
```

<br/>
<br/>

### Obtain a customized client in the "VideoUploadActivity" of the chat-app.

```java

app.Config appConfig = // app gets it's configurations
SasTokenCredential credentials = new SasTokenCredential(appConfig.sasToken);
SasTokenCredentialInterceptor credentialsInterceptor = new SasTokenCredentialInterceptor(credentials);

// client2 inherits settings from client1
// Both share resources (connection pool, dispatcher, etc..)
//
StorageBlobClient client2 = client1.newBuilder("contoso.chatapp.pictures")
    .setCredentialInterceptor(credentialsInterceptor)
    .build();
```

<br/>
<br/>

###  Upload operation from chat-app's "VideoUploadActivity".

#### Upload a video content.

```java

android.net.Uri contentUri = // opaque uri to a video from media provider.

LiveData<TransferInfo> uploadLiveData 
    = client2.upload(getApplicationContext(), containerName, blobName, contentUri);

```

#### Observe the upload transfer.

```java
// "VideoUploadActivity" is the life-cycle owner controlling the "uploadLiveData".
//
androidx.lifecycle.LifecycleOwner owner = this; // 'this' is VideoUploadActivity

// Observe with the life-cycle owner.
//
uploadLiveData.observe(owner, new androidx.lifecycle.Observer<TransferInfo>() {
    @Override
    void onChanged(TransferInfo transferInfo) {
       // 
    }
});
```