Senkron istekte bulunur. Uygun Authenticationa göre aşağıdaki gibi örneklenir.

**Örnekleme**

* Not Authentication.

`HttpServiceRequest request = new HttpServiceRequest(); `

* Basic Authentication.

`HttpServiceRequest request = new HttpServiceRequest("userName","password");` 
`
* Token Based Authentication.

`HttpServiceRequest request = new HttpServiceRequest("accessToken");`

***

## Metotlar

### 1. GET

**Kullanım :**


`request.GET(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine GET metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();
            object response;
            response = request.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");
            object response;
            response = request.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceRequest request = new HttpServiceRequest(accessToken);
            object response;
            response = request.GET("http://192.168.1.79/ExampleApi/api/Products/Gets");

### 2. GET`<T>`

**Kullanım :**


`request.GET<CLASS>(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine GET metoduyla istekte bulunur.
* Geriye istenilen Classta Obje Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();
            List<Product> response;
            response = request.GET<List<Product>>("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");
            List<Product> response;
            response = request.GET<List<Product>>("http://192.168.1.79/ExampleApi/api/Products/Gets");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceRequest request = new HttpServiceRequest(accessToken);
            List<Product> response;
            response = request.GET<List<Product>>("http://192.168.1.79/ExampleApi/api/Products/Gets");

<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>



### 3. POST

**Kullanım :**


`request.POST(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = request.POST("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = request.POST("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = request.POST("http://192.168.1.79/ExampleApi/api/Products/Create",product);



### 4. POST

**Kullanım :**


`request.POST(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = request.POST("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = request.POST("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = request.POST("http://192.168.1.79/ExampleApi/api/Products/Create",json);

### 5. POST`<T>`

**Kullanım :**


`request.POST<CLASS>(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = request.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = request.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            Product product = new Product()
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = request.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",product);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>

### 6. POST`<T>`

**Kullanım :**


`request.POST<CLASS>(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = request.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = request.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            string json = { 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = request.POST<Result>("http://192.168.1.79/ExampleApi/api/Products/Create",json);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>


### 7. PUT

**Kullanım :**


`request.PUT(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  PUT metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = request.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = request.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            object response;
            response = request.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",product);



### 8. PUT

**Kullanım :**


`request.PUT(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  PUT metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            string json = { 'ID':1', 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = request.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            string json = { 'ID':1', 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = request.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            string json = { 'ID':1', 'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            object response;
            response = request.PUT("http://192.168.1.79/ExampleApi/api/Products/Update",json);

### 9. PUT`<T>`

**Kullanım :**


`request.PUT<CLASS>(string requestUrl, object responseObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen obje ile  PUT  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = request.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = request.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",product);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            Product product = new Product();

            product.ID= 1;
            product.ProductName = "Product 1";
            product.ProductDescription = "Product Description 1";
            product.ProductCategory = 1;

            Result response = new Result();
            response = request.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",product);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>

### 10. PUT`<T>`

**Kullanım :**


`request.PUT<CLASS>(string requestUrl, string responseJsonObject, string contentType = "application/json")`

* Gönderilen Url adresine gönderilen JSON ile  POST  metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();

            string json = { 'ID':1,'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = request.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");

            string json = { 'ID':1,'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = request.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",json);

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            string json = { 'ID':1,'ProductName':'Product 1','ProductDescription':'Product Description','ProductCategory:1'};

            Result response = new Result();
            response = request.PUT<Result>("http://192.168.1.79/ExampleApi/api/Products/Update",json);


<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>

### 11. DELETE

**Kullanım :**


`request.DELETE(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine DELETE metoduyla istekte bulunur.
* Geriye json formatında String Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();
            object response;
            response = request.DELETE("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");
            object response;
            response = request.DELETE("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceRequest request = new HttpServiceRequest(accessToken);
            object response;
            response = request.DELETE("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

### 12. DELETE`<T>`

**Kullanım :**


`request.DELETE<CLASS>(string requestUrl, string contentType = "application/json")`

* Gönderilen Url adresine DELETE metoduyla istekte bulunur.
* Geriye istenilen Classta Obje Döner.
* Content Type Default olarak "application/json" dur. 

**Örn :**

            // Not Authentication. 

            HttpServiceRequest request = new HttpServiceRequest();
            Result response = new Result();
            response = request.DELETE<Result>("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Basic Authentication. 

            HttpServiceRequest request = new HttpServiceRequest("user1","1234");
            Result response = new Result();
            response = request.DELETE<Result>("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

            //*****************************************************************************************

            // Token Based Authentication. 

            string accessToken = "Bearer naxwfgabfubvWIOEFYB2C6ZCNLUITlFGKVNNFHFGFFgfdgjsgsfsgGdgdfGDFhdfjddgh...";

            HttpServiceRequest request = new HttpServiceRequest(accessToken);
            Result response = new Result();
            response = request.DELETE<Result>("http://192.168.1.79/ExampleApi/api/Products/Delete/1");

<b> NOT : Newtonsoft.Json.dll dosyası referans edilmezse çalışmaz. </b>


