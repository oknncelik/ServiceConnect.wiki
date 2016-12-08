# ServiceConnect.dll


## HttpServiceRequest

Senkron istekte bulunur. Servisin güvenlik prosedürüne göre aşağıdaki gibi örneklenir.


Örn.

// Not Authentication.

`HttpServiceRequest httpServiceRequest = new HttpServiceRequest(); `

// Basic Authentication.

`HttpServiceRequest httpServiceRequest = new HttpServiceRequest("userName","password"); `

// Token Based Authentication.

`HttpServiceRequest httpServiceRequest = new HttpServiceRequest("token");`

// Token Based Authentication.

`HttpServiceRequest httpServiceRequest = new HttpServiceRequest("userName","password","tokenUrl");`

***




