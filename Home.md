# Use SSL and certificate authentication with .NET HttpClient
This document describe how to implements .NET code to do the following task:

* Use SLL communication
* Use protocols like TLS1.2
* Use client Certificate
* Validate client and server certificates

# Preparing Environment
For explain task to follow it is needed enumerate initial conditions:

* Visual Studio 2015 was used. You can use version 2017 too
* Target .NET Framework: 4.5 or later
* Type of application: Console, MVC or MVC Api ASP.NET

**NOTE:** _Test was built in MVC ASP.NET application_

# CustomHttpClient class

CustomHttpClient is the class created for supports SSL communication using Client Certification.

The source code is the following one:

`using System.Net.Http;`

`using System.Security.Cryptography.X509Certificates;`

`using System.Threading.Tasks;`

`namespace CentralServerConceptTest.Bussiness`

`{`

`public class CustomHttpClient`

`{`

`public bool UseSSL { get; set; }`

`private static string _clientCertificatePath { get; set; }`

`private static X509Certificate _SSLCertificate;`

`public CustomHttpClient()`

`{`

`UseSSL = false;`

`}`

`public CustomHttpClient(bool useSSL)`

`{`

`this.UseSSL = useSSL;`

`}`

`/// <summary>`

`/// Custom validation of certificates`

`/// ALWAYS Use it in Startup.cs`

`/// </summary>`

`/// <param name="SSLCertificateSubjectName"></param>`

`public static void SetServerCertificateValidation (string SSLCertificateSubjectName,string clientCertificatePath)`

`{`

`// Configuring SecurityProtocol to Tls12`

`System.Net.ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls12;`

`// Reading content of SSL Server Certificate`

`X509Store store = new X509Store(StoreLocation.LocalMachine);`

`store.Open(OpenFlags.ReadOnly);`

`X509Certificate2Collection certificates = store.Certificates.Find(X509FindType.FindBySubjectDistinguishedName, SSLCertificateSubjectName, false);`

`_SSLCertificate = certificates[0];`

`store.Close();`

`// Configuring validation of certificate rules`

`ServicePointManager.ServerCertificateValidationCallback +=`

`(sender, cert, chain, error) =>`

`{`

`return cert.Issuer == _SSLCertificate.Issuer;`

`};`

`// Loading client certificate path`

`_clientCertificatePath = clientCertificatePath;`

`}`

`protected X509Certificate GetCertificate ()`

`{`

`X509Certificate certificate = new X509Certificate();`

`certificate.Import(_clientCertificatePath);`

`return certificate;`

`}`

`public HttpClient CreateHttpClient(string baseAddress)`

`{`

`Uri uriAddress = new Uri((UseSSL == false ? "http://" : "https://") + baseAddress);`

`HttpClient client = null;`

`if (UseSSL== false)`

`{`

`client = new HttpClient`

`{`

`BaseAddress = uriAddress`

`};`

`}`

`else`

`{`

`WebRequestHandler handler = new WebRequestHandler();`

`handler.ClientCertificates.Add(GetCertificate());`

`client = new HttpClient(handler)`

`{`

`BaseAddress = uriAddress`

`};`

`}`


`return client;`

`}`

`public async Task<string> InvokeGet ( string baseAddress,string relativeUri)`

`{`

`HttpClient client = CreateHttpClient(baseAddress);`

`HttpResponseMessage response = await client.GetAsync(relativeUri);`

`return await response.Content.ReadAsStringAsync();`


`}`

`public async Task<string> InvokePost ( string baseAddress, string relativeUri , string content)`

`{`

`HttpClient client = CreateHttpClient(baseAddress);`

`HttpResponseMessage response = await client.PostAsync(relativeUri,new StringContent(content));`

`return await response.Content.ReadAsStringAsync();`

`}`

`public async Task<string> InvokePost(string baseAddress, string relativeUri, object content)`

`{`


`return await InvokePost(baseAddress, relativeUri, JsonConvert.SerializeObject(content));`

`}`

`public async Task<T> InvokePost<T>(string baseAddress, string relativeUri, object content)`

`{`

`return await InvokePost<T>(baseAddress, relativeUri, JsonConvert.SerializeObject(content));`

`}`

`public async Task<T> InvokePost<T>(string baseAddress, string relativeUri, string content)`

`{`

`HttpClient client = CreateHttpClient(baseAddress);`

`HttpResponseMessage response = await client.PostAsync(relativeUri, new StringContent(content));`

`return JsonConvert.DeserializeObject<T>(await response.Content.ReadAsStringAsync());`

`}`

`}`

`}`


# Using CustomHttpClient
## 1. Prepare Startup.cs
If you are developing an MVC or MVC Api application, you must open Startup.cs file and write the following code in Configuration method:

`public partial class Startup`

`{`

`public void Configuration(IAppBuilder app)`

`{`

`CustomHttpClient.SetServerCertificateValidation("CN=SSL-CERTIFICATE-SUBJECTNAME",@"client.cer");`

`ConfigureAuth(app);`

`}`

You must call static method CustomHttpClient.SerServerCertificateValidation one time in your application. If you are developing a console application you can call such method at the begining of the Main function in Program.cs

The parameters for SetServerCertificateValidation are the followings:

1. _SSLCertificateSubjectName_: Certificate SubjectName of the SSL Certificate used for implements https in your server. This certificate is imported from _Machine Certificate Store_
2. _clientCertificatePath_: Path to _.CER certificate _used by the client app to authenticate against the server

## 2. Use HttpClient instance
To use HttpClient in your code you must:

Instanciate the class HttpClient using true if you want https communication
Use one of the functions designed:
* InvokeGet
* InvokePost using string Content
* InvokePost using object Content and internally serialized to Json
* InvokePost<T> (Generic Class) using String Content
* InvokePost<T> (Generic Class) using object Content and internally serialized to Json
The following code invoke a post rest service:

`public async Task<string> TestStatus()`

`{`

`CustomHttpClient client = new CustomHttpClient(true);`

`return await client.InvokeGet("localhost:8081", "api/Test/DoTest");`

`}`

**NOTE:** _If you want to deserialize response to your custom class you must use GenericClass Methods. One example is the following_

`await client.InvokeGet<List<Customer>("localhost:8081","api/Customer");`
