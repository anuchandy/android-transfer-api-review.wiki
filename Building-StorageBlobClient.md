```java
final String clientRestorationId = "contoso.chatapp";
final String blobUrl = "https://anustorageandroid2.blob.core.windows.net";

StorageBlobClient client = new StorageBlobClient.Builder(clientRestorationId)
    .setBlobServiceUrl(blobUrl)                  // required
    .setCredentialInterceptor(credInterceptor)   // default: null
    .setRequiredNetworkType(NetworkType.METERED) // default: NetworkType.CONNECTED
    .setRequiresBatteryNotLow(true)              // default: false
    .setRequiresDeviceIdle(true)                 // default: false (API Level >= 23)
    .setRequiresCharging(true)                   // default: false
    .setRequiresStorageNotLow(true)              // default: false
    .build();
```