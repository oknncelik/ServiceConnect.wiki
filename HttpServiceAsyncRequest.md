Asenkron istekte bulunur. Uygun Authenticationa göre aşağıdaki gibi örneklenir.

**Örnekleme**

* Not Authentication.

`HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(); `

* Basic Authentication.

`HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("userName","password");` 
`
* Token Based Authentication.

`HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("accessToken");`

***

## Metotlar

### 1. GET

**Kullanım :**


`await asyncRequest.GET(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine GET metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();
            object response;
            response = await asyncRequest.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();
            object response;
            response = await asyncRequest.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);
            object response;
            response = await asyncRequest.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");

### 2. GET`<T>`

**Kullanım :**


`await asyncRequest.GET<CLASS>(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine GET metoduyla istekte bulunur.
* Geriye istenilen Classta Obje Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();
            List<Product> response;
            response = await asyncRequest.GET<List<Product>>("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");
            List<Product> response;
            response = await asyncRequest.GET<List<Product>>("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);
            List<Product> response;
            response = await asyncRequest.GET<List<Product>>("http://192.168.1.79/ExampleApi/api/Products/Gets");

<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>



### 3. POST

**Kullanım :**


`await asyncRequest.POST(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = await asyncRequest.POST("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = await asyncRequest.POST("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = await asyncRequest.POST("http://192.168.1.79/ExampleApi/api/Products/Create",product);



### 4. POST

**Kullanım :**


`await asyncRequest.POST(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = await asyncRequest.POST("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = await asyncRequest.POST("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest request = new HttpServiceAsyncRequest(accessToken);

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = await asyncRequest.POST("http://192.168.1.79/ExampleApi/api/Products/Create",json);

### 5. POST`<T>`

**Kullanım :**


`await asyncRequest.POST<CLASS>(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = await asyncRequest.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = await asyncRequest.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = await asyncRequest.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",product);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>

### 6. POST`<T>`

**Kullanım :**


`await asyncRequest.POST<CLASS>(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = await asyncRequest.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = await asyncRequest.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = await asyncRequest.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",json);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>


### 7. PUT

**Kullanım :**


`await asyncRequest.PUT(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  PUT metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = await asyncRequest.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = await asyncRequest.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = await asyncRequest.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",product);



### 8. PUT

**Kullanım :**


`await asyncRequest.PUT(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  PUT metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            string json = { 'ID':1', 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = await asyncRequest.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            string json = { 'ID':1', 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = await asyncRequest.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            string json = { 'ID':1', 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = await asyncRequest.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",json);

### 9. PUT`<T>`

**Kullanım :**


`await asyncRequest.PUT<CLASS>(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  PUT  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = await asyncRequest.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = await asyncRequest.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = await asyncRequest.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",product);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>

### 10. PUT`<T>`

**Kullanım :**


`await asyncRequest.PUT<CLASS>(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();

            string json = { 'ID':1,'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = await asyncRequest.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");

            string json = { 'ID':1,'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = await asyncRequest.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            string json = { 'ID':1,'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = await asyncRequest.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",json);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>

### 11. DELETE

**Kullanım :**


`await asyncRequest.DELETE(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine DELETE metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest= new HttpServiceAsyncRequest();
            object response;
            response = await asyncRequest.DELETE("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest("user1","1234");
            object response;
            response = await asyncRequest.DELETE("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest(accessToken);

            HttpServiceRequest request = new HttpServiceRequest(accessToken);
            object response;
            response = await asyncRequest.DELETE("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

### 12. DELETE`<T>`

**Kullanım :**


`await asyncRequest.DELETE<CLASS>(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine DELETE metoduyla istekte bulunur.
* Geriye istenilen Classta Obje Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceAsyncRequest asyncRequest = new HttpServiceAsyncRequest();
            Result response = new Result();
            response = await asyncRequest.DELETE<Result>("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceAsyncRequest request = new HttpServiceAsyncRequest("user1","1234");
            Result response = new Result();
            response = await asyncRequest.DELETE<Result>("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceAsyncRequest request = new HttpServiceAsyncRequest(accessToken);

            HttpServiceRequest request = new HttpServiceRequest(accessToken);
            Result response = new Result();
            response = await asyncRequest.DELETE<Result>("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>


