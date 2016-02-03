How to upload file - Retrofit > 2.0
==

It's a collection of code snippets that can be useful for you to understand how to upload a file using retrofit (v > 2.0). HTTP Multipart Entity.

- [How to upload file - Retrofit > 2.0](#how-to-upload-file---retrofit--20)
  - [Example 1](#example-1)
    - [:warning: Notes :warning:](#warning-notes-warning)
    - [Example 2](#example-2)
  - [More Samples?](#more-samples)
  - [Referenced Issues:](#referenced-issues)

## Example 1

`ApiService.java`
```java
@Multipart
@Headers({ACCEPT_APPLICATION_JSON})
@POST("/API_PATH/{upload_id}/upload_file")
Call<UploadResponse> uploadFile(@Path("upload_id") int uploadId, @Part("file\"; filename=\"picture.jpg\" ") RequestBody file);
```

`Api.java`
```java
MediaType mediaType = MediaType.parse("image/jpg");
RequestBody requestBody = RequestBody.create(mediaType, file);
Call<UploadResponse> uploadFile = service.uploadFile(login, token, uploadId, requestBody);
```

### :warning: Notes :warning:
* **Note 1: don't put `Content-Type: multipart/form` in your `@Headers` annotation**  
* **Note 2: take care with wrong media type.**
* **Note 3: file must be in public disk area**
* **Note 4: file must have same extension listed in `@Part` annotation**

Thanks to [fernandodev](https://github.com/fernandodev)

### Example 2

**Interface**

```java
@Multipart
@POST("Api/Mobile")
Call<OutputReturn> uploadAsset(@PartMap() Map<String, RequestBody> mapPhoto);
```

** Retrofit 2**

```java
HashMap<String, RequestBody> map = new HashMap<>();

File file = new File(photoFilename);
String filename = file.getName();
RequestBody photo = RequestBody.create(MediaType.parse("multipart/form-data"), file);
map.put("file\"; filename=\"" + filename, photo);

Gson gson = new Gson();
String strJson = gson.toJson(objectClass);
RequestBody json = RequestBody.create(MediaType.parse("text/plain"), strJson);
map.put("json", json);

Retrofit retrofit = new Retrofit.Builder()
                                .baseUrl("http://myserver.com")
                                .addConverterFactory(GsonConverterFactory.create())
                                .build();
WebServiceApi webServiceApi = retrofit.create(WebServiceApi.class);
Call<OutputReturn> call = webServiceApi.uploadAsset(map);
Response<OutputReturn> response = call.execute();
```

**Web API (ASP .Net Web API)**

```csharp
public class MobileController : ApiController
{
    [System.Web.Http.HttpPost]
    public object postData()
    {
        var httpRequest = HttpContext.Current.Request;
        var json = httpRequest.Form.Get("json").ToString();
        var files = httpRequest.Files;
    }
}
```

Thanks to [PaijoRX](https://github.com/PaijoRX)

## More Samples?

Please add here! We claim for much more ;)

## Referenced Issues:

* [#1063](https://github.com/square/retrofit/issues/1063)