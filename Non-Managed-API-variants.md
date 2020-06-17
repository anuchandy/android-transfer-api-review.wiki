

![non_managed_apis](https://user-images.githubusercontent.com/1471612/84943030-9cc69900-b098-11ea-8689-b03c9bec3947.png)

Each Non-Managed API has 4 variants: (e.g. getBlobProperties)

#### Variants with minimal parameters:

##### 1. Sync:

```java
BlobGetPropertiesHeaders getBlobProperties(String containerName, 
    String blobName)
```

##### 2. Async:

```java
ServiceCall getBlobProperties(String containerName,
    String blobName,
    Callback<BlobGetPropertiesHeaders> callback)
```
#### Variants with all parameters:

##### 3. Sync:

```java
BlobGetPropertiesResponse getBlobPropertiesWithRestResponse(String containerName,
    String blobName,
    String snapshot,
    Integer timeout,
    String version,
    BlobRequestConditions blobRequestConditions,
    String requestId,
    CpkInfo cpkInfo)
```

##### 4. Async:

```java
ServiceCall getBlobPropertiesWithRestResponse(String containerName,
    String blobName,
    String snapshot,
    Integer timeout,
    String version,
    BlobRequestConditions blobRequestConditions,
    String requestId,
    CpkInfo cpkInfo,
    Callback<BlobGetPropertiesResponse> callback);
```