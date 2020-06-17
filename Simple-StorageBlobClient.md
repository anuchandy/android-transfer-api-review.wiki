```java
final String baseUrl = "https://anustorageandroid2.blob.core.windows.net";

StorageBlobClient client = new StorageBlobClient.Builder("contoso.chatapp")
    .setBlobServiceUrl(baseUrl)
    .setRequiredNetworkType(NetworkType.METERED)
    .build();
```