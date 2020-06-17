
## Sharing App's OkHttpClient.

<br/>

```java
// The OkHttpClient instance that App wants to share with Azure SDK,
// thus share the connection pool, HTTP executor threads, the dispatcher etc..
//
okhttp3.OkHtttpClient httpClient = ...
```
<br/>

### Obtain OkHtttpClient.Builder.

```java
okhttp3.OkHtttpClient.Builder httpClientBuilder = httpClient.newBuilder();
```

<br/>

### Create azure-core ServiceClient.Builder with OkHttpClient.Builder.

```java
// Also override the connection and read timeout for Azure.
//
ServiceClient.Builder serviceClientBuilder 
    = new ServiceClient.Builder(httpClientBuilder)
        .setConnectionTimeout(30, TimeUnit.SECONDS)
        .setReadTimeout(60, TimeUnit.SECONDS);

```

<br/>

### Create StorageBlobClient with ServiceClient.Builder.

```java
final String restorationId = "contoso.chatapp";
final String blobUrl = "https://anustorageandroid2.blob.core.windows.net";

StorageBlobClient.Builder storageClientBuilder 
    = new StorageBlobClient.Builder(serviceClientBuilder, restorationId)
          .setBlobServiceUrl(blobUrl)
          .setCredentialInterceptor(credInterceptor)
          .setRequiredNetworkType(NetworkType.METERED)

StorageBlobClient storageClient = storageClientBuilder.build();

```

