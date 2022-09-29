# SIMPLE EXPRESS

A simple , clean , minimalist backend web framework for Node.js.

![Image](https://iili.io/L2A71a.png)

---

# Quick start

## Installation

Assuming you’ve already installed [Node.js](https://nodejs.org/), create a directory to hold your application, and make that your working directory.

```bash
$ mkdir myapp
$ cd myapp
```

Use the npm init command to create a package.json file for your application. For more information on how package.json works, see [Specifics of npm’s package.json handling](https://docs.npmjs.com/files/package.json).

```bash
$ npm init
```

This command prompts you for a number of things, such as the name and version of your application. For now, you can simply hit RETURN to accept the defaults for most of them. But in entry point or the main file enter app.js, or whatever you want the name of the main file to be. If you want it to be `index.js`, hit ENTER/RETURN to accept the suggested default file name.

Now install Simple Express in the myapp directory .For example:

```bash
$ npm install @sanmeet007/simple-express
```

> You can use the newer module syntax with imports in your app , All you need to do is set `type` in package.json file to `module`.

## Hello world Application example

A minimal Simple Express `hello world` application looks something like this:

```js
import express from "@sanmeet007/simple-express";

const app = express();

app.get("/", (req, res) => {
  return res.send("Hello world");
});
```

## Basic routing

Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path) and a specific HTTP request method (GET, POST, and so on).

Each route can have one or more handler functions, which are executed when the route is matched.

Route definition takes the following structure:

```
app.METHOD(PATH, HANDLER)
```

Where:

- app is an instance of simple express server.
- METHOD is an [HTTP request method](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods), in lowercase.
- PATH is a path on the server.
- HANDLER is the function executed when the route is matched.

The following examples illustrate defining simple routes.

Respond with Hello World! on the homepage:

```js
app.get("/", (req, res) => {
  return res.send("Hello World!");
});
```

Respond to POST request on the root route (/), the application’s home page:

```js
app.post("/", (req, res) => {
  return res.send("Request method POST");
});
```

In addition to the POST/GET routing methods to accept any other method ( get/post also ) like `PUT` or `DELETE`. We use the `app.route` method.
It has the following structure :

```
app.ROUTE(PATH , METHOD, HANDLER)
```

Respond to a PUT request to the /user route:

```js
app.route("/user", "PUT", (req, res) => {
  return res.send("Got a PUT request at /user");
});
```

> In app.route we have an additional argument `METHOD` which describes method to invoke when `req.method` matches the `METHOD`.

## Serving static files in Simple Express

To serve static files such as images, CSS files, and JavaScript files, use the `app.setStatic()` built-in function.

The function signature is:

```js
app.setStatic("public");
```

Now, you can load the files that are in the public directory:

```
http://localhost:3000/assets/script.js
http://localhost:3000/assets/style.css
http://localhost:3000/index.html
```

> The `index.html` file needs to have extension. The server wont't serve `index.html` for any get request to any public folder like `/folder/`.

## Uploading Options

You can set limits , enable or disable uploads using temporary directory , change the default folder where the files will be uploaded and add valid busboy options .

Syntax :

```ts
app.uploaderOptions(uploadDirPath?: string, useTempDir?: boolean, uploadOptions?: any);
```

```js
app.uploaderOptions(UPLOAD_DIR_PATH, USE_TEMP_DIR, UPLOADER_OPTIONS);
```

where

- `UPLOAD_DIR_PATH` - (direcory_path: string) refers to the directory in which files will be uploaded. If the directory doesn't exists the simple-express will try creating it. If directory fails to be created then the files will be uploaded to `uploads` folder.

- `USE_TEMP_DIR` - (boolean) If false then the uploader will not write files into tempDir instead it will store the buffer and when upload method is called the data will be uploaded directly. If true then files will be uploaded to temporary directory of the system and then uploader will move the files from temporary directory to upload folder. By default the value is `false`.

- `UPLOADER_OPTIONS` - (object) This accepts all the valid options busboy has. Useful when you want to set limit on file or field size .

Example :

```js
app.uploaderOptions("uploads", false, {
  limits: {
    fileSize: 1 * 1024 * 1024, // (MB) File limit is now 1 MB
  },
});
```

## Custom error pages

For serving custom error pages instead of the default browser error page you need to error handlers .

Error definition takes the following structure:

```
app.error(ERROR_CODE, HANDLER)
```

Where:

- app is an instance of simple express server.
- ERROR_CODE is the [Http error code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) through which the router decides which error method to call.
- HANDLER is the function executed when the error status code is matched.
- The handler needs to return the `Response`.

> This method needs to be used carefully as it suppress the errors !

### Error Handler Function

When error handling is done via `app.error` method then the errors on that particular status code are suppresed . In order to log the error you need to accept the error as third argument in handler function .

Example , When handling the server error status code the sever will pass the error caused by the server as third arg and the error will not be logged in console unless user decide to log !

```js
app.error(500, (req, res, e) => {
  console.log("ERROR", e);
  return res.send("Error logged successfully");
});
```

### Illustrations for error handling

The following examples illustrate defining simple error handlers.

Responding to Internal server error:

```js
app.error(500, (req, res, e) => {
  console.log(e);
  return res.send("Internal server error !");
});
```

Responding to famous Not found or 404 error:

```js
app.error(404, (req, res, error) => {
  console.log(error);
  return res.send("Page not found !");
});
```

---

# Advanced Topics

- Simple Express sever object
- Response & Request Methods + Properties
- Middlewares ( Intercepts the req and provides checks by the developer)
- Rendering Templates ( EJS )
- File uploads ( Busboy )
- API Building ( Returning JSON )

## Simple Express sever object

### Properties

- `urls` : Returns all possible routes.
- `viewsDir` : Returns the viewsDir , which EJS templating engine looks files to render.
- `staticFilesURL` : Returns the static files URL to serve.
- `staticDir` : Returns the staticDir being used to serve the static files.
- `host` : Returns the current host of server .
- `port` : Returns the port on which the server is running

### Methods

#### Set Satic Method

Sets the public or static dir path from which all the static files will be served

Syntax :

```ts
app.setStatic(staticDirPath: string): void
```

where

- `staticDirPath` : It is path of the diretory from where the static files will be served.

Example for serving files from `public` folder :

```js
app.setStatic("public");
```

#### Set Views Directory Method

Sets the view dir path from which ejs renders the views.

Syntax :

```ts
setViewsDir(dirPath: string): void
```

Example :

```js
app.setViewsDir("views");
```

> By default the views directory is set to `views`.

#### Get & Post Method

The `app.get` or `app.post` methods are used to accept request with request method GET or POST respectively. Both actively listen for request on a particular route. The get method
handles Incoming GET request and the post method handles incoming POST request.

Syntax :

```ts
app.get(url: string, func: RequestHandler, next?: NextHandler)
app.post(url: string, func: RequestHandler, next?: NextHandler)
```

where

- `url` : It is prefix for the route which is matched against the `req.url`
- `func` : It is the request handler function which returns a valid Http response or can process something and then pass control to the next handler which needs to end the response now.
- `next` : By default it is null. It is a function which is called from the request handler function since the request handler now wants to act as middleware and process the request. Now it needs to end the response or else there will be error.

Example without next handler :

app.get("/", (req, res) => {
return res.send("Hello world"); // Ends the response
});

Example with next handler :

Here let us assume theres an async function which checks if the user is admin or not by looking at id passed as parameter in database.

```js
const AdminVerify = () =>
  new Promise((res, rej) => {
    // Emulating database fetching time and return true
    setTimeout(() => res(true), 5000);
  });

const middleware = async (req, res, next) => {
  if (req.body && req.body.id) {
    const isAdmin = await AdminVerify(req.body.id); // Hypothetical
    req.isAdmin = isAdmin;
    return next();
  } else {
    return res.error(401, Error("Invalid credentials"));
  }
};

app.post("/", middleware, (req, res) => {
  if (req.isAdmin) return res.send("You are admin");
  return res.error(403, Error("User is not an admin"));
});
```

> The simple express fully supports async code so please handle async code carefully or else your browser might wait for too long time if response is not ended before timeout.

#### Route Method

It is similar to the get & post but theres an addtional argument method which is actually used to match the method like put , delete or even get or post.

Syntax :

```ts
app.route(url: string, method: string, func: RequestHandler, next?: NextHandler)
```

where

- `method` : Valid Http request method.

Other arguments are same as get and post.

Example :

```js
app.route("/", "PUT", (req, res) => {
  return res.json({
    success: true,
  });
});
```

> Works exatcly as app.get or app.post methods.

    In PUT method the file uploader won't work you need to send files via post request

#### Error Method

Listens for a particular status error code and fires a callback which has access to the error. This method is used to override and handle the default behaviour of errors produced by the server or thrown by the user depending on the status code.

Syntax

```ts
error(errorCode: any, func: ErrorHandler): void
```

Example :

```js
app.error(500, (req, res, error) => {
  return res.end("An error occured");
});
```

> When 500 error code is handled then the logger will not longer log error to the console. You need to manually log the error.

#### Use Method

This is a middleware focused method which can be used for fetching data from database and adding to response object .

Syntax :

```ts
app.use(func: express.RequestHandler): void
```

Example :
Here the `app.use` acts as middleware to intercept request and end reponse based on Authentication.

```js
app.use(async (req, res, next) => {
   const isAdmin = await Authenticate(req.body.user);
   if(!isAdmin){
    return res.error(403);
    }else{
      return next();
    }
});

app.get("/admin" , ...)
```

#### Listen Method

Listen for connection and is responsible to starting or running the server.

Syntax :

```ts
app.listen(port?: number, host?: string, cb?: null): Server<typeof IncomingMessage, typeof ServerResponse>
```

where

- `port` : The port on which the server should run

- `host` : The hostaddr on which the server should listen to.

- `callBack` : The function which is fired after successfull run of server

Example :

```js
app.listen(2000, "192.0.0.0", () => {
  console.log("Server is running at port 2000");
});
```

> There is `app.uploaderOptions()` method which is explained in detail in file uploads section

## Simple Express Response & Request Object

### Request object ( ExpressRequest )

Inherits the `http.IncomingMessage` i.e has all the methods & properties as the parent class.

#### Request Body `req.body`

The req.body object allows you to access data in a string or JSON object from the client side. Contains key-value pairs of data submitted in the request body. By default, it is undefined and is populated when body is parsed by the body parser inbuilt into simple-express.

Syntax :

```js
req.body;
```

Example :

Client Side code for request :

```js
fetch("/" , {
  method : "POST",
  headers : {
    "Content-Type" : "application/json"
  }
  body : JSON.stringify({
    "key" : "..."
  });
});
```

Server Side code to accept the request and respond with json data :

```js
app.post("/", (req, res) => {
  if (req.body) {
    console.log(req.body.key); // "..."
  }
  return res.json({
    success: true,
    message: "Message recieved successfully",
  });
});
```

> The body object on `req` is populated with data when there is form submission or json request by the user also the request method used is `POST`.

    > Currently supports listed content types only

    - application/json
    - application/x-www-form-urlencoded
    - text/plain
    - multipart/form-data

#### Request Params `req.params`

The req.params property is an object containing properties mapped to the named route “parameters”. For example, if you have the route /student/:id, then the “id” property is available as req.params.id. This object defaults to `{}`.

Syntax :

```js
req.params;
```

Example :

```js
app.get("/:id", (req, res) => {
  const id = req.params.id; // getting id
  if (!isNaN(id)) return res.send(`Student id : ${id}`); // checking if id was a valid number or not
  return res.error(404);
});
```

#### Request Query `req.query`

The req.query property is an object containing the property for each query string parameter in the route.

Syntax :

```js
req.query;
```

Example :

```js
/**
 * Assuming request looks something like :
 * http://localhost:3000/?id=10
 */

app.get("/", (req, res) => {
  if (req.query) console.log(req.query.id);
  return res.send("Success");
});
```

#### Request files `req.files`

The req.files property is an object containing the file-field as the key and values as the files to be uploaded in an array .

Syntax :

```js
req.files;
```

Example :

Let us assume the client sends a request with files after a form with enctype multipart/form-data. To check those files

```js
app.post("", (req, res) => {
  if (req.files) {
    const files = req.files["file"]; // the input field in client side
    files.forEach((file) => console.log(file));
  }
  return res.redirect("/uploader/?success=true");
});
```

To know more about file uploading please check the File uploading section of the documentation

### Response Object ( ExpressResponse )

It inherits the `http.ServerResponse`.
The response object holds methods to facilitate data and file transfer as part of your response cycle from your Simple Express server to the client-side.

What it does

- It sends response back to the client browser.
- It facilitates you to put data , server rendered html files , cookies etc.
- Once you res.send() or res.redirect() or res.render() or any other response end method , you cannot do it again, otherwise, there will be uncaught error.

Below are listed methods available on response object.

### Response Set Headers method (res.setHeaders)

This method allows you to set headers by passing object as argument. The key value pairs will be used to set each property (key) with corresponding value.

Syntax :

```ts
res.setHeaders(headers: any)
```

where

- `headers` : It is object containing different header key-value pair.

Example :

```js
app.get("/", (req, res) => {
  res.setHeaders({
    "Set-Cookie": "name=Cookie; visited=true; Max-Age=3000",
    "Content-Type": "text/plain",
  });

  return res.send("<h1>Cookie was set by the browser</h1>", 200, {}); // preventing overriding of content-type by the send method.
});
```

> When using this method if content-type is set and any of the response methods are used then the content-type will be overrided by the default content-type which is text/html.

### Response Error method (res.error)

This is a tricky yet useful method which is used to catch all the route errors based on the status code.

Syntax :

```ts
app.error(errorCode: any, func: ErrorRequestHandler)
```

where

- `errorCode` : It is the errorCode like 404 or 500 etc.
- `func` : Callback which is called after the server encounters the errorCode for which `app.error` is implemented.

Function callback has req,res and error as arguments , where error is the error catched.

Example :

When we need to prevent logging of errors by the server instead serve a html template with 500 error , then :

```js
app.error(500, (req, res, error) => {
  return res.send(error.toString());
});
```

### Response Redirect method

Redirects the user to a particular page or other website depending on the url.

Syntax :

```ts
res.redirect(url: URL, redirectCode?: number)
```

Example :

```js
app.get("/home", (req, res) => {
  return res.redirect("/");
});
```

### Render and RenderFile methods

The `res.render` & `res.renderFile` methods are used for rendering the templates using EJS.

#### res.render

Syntax:

```ts

res.render(contents: string, params: any, statusCode?: number, headers?: any)
res.
```

Renders the string using ejs and finally returns the HTTPResponse

```js
app.get("/", (req, res) => {
  return res.render("<h1> ID : <%= id %> </h1>"{
   id : 7
  }); // params
});
```

#### res.renderFile

Renders the string using ejs and finally returns the HTTPResponse.

Syntax:

```ts
renderFile(filePath: string, params?: any, statusCode?: number, headers?: any)
```

```js
app.get("/", (req, res) => {
  return res.renderFile("index", {
    key: "...",
  }); // params
});
```

> The filePath is relative to the views directory

Checkout the template rendering section for more details.

### Response send & sendFile Methods

The `res.send` & `res.sendFile` methods are used for sending static files or strings.They both sets the content-type to text/html. You can override the content-type by passing the arguments in headers object.

#### res.send

Sends the string as response.

Syntax :

```ts
res.send(contents: string, statusCode?: number, headers?: any)
```

Example :

```js
app.get("/", (req, res) => {
  return res.send("public/index.html");
});
```

#### res.sendFile

Sends the whole file.

Syntax :

```ts
sendFile(filePath: string, statusCode?: number, headers?: any): express.HTTPResponse
```

Example :

```js
app.get("/", (req, res) => {
  return res.sendFile("public/index.html");
});
```

> The filePath is from the current working directory

### Reponse JSON

Responding with json is really helpful when building API's or creating some sort of functionality or a middleware. Returns JSON response

Syntax :

```ts
json(object: any, statusCode?: number)
```

```js
app.error(500, (_, res) => {
 return res.json({
   "error" : "true"
   "message" : "internal server error"
 });
});
```

## Middlewares

Simple Express middleware refers to a set of functions that execute during the processing of HTTP requests received the application. Middleware functions access the HTTP request and response objects. They can either terminate the HTTP request or forward it for further processing to another middleware function.

Middleware functions can perform the following tasks:

- Execute any code.
- Make changes to the request and the response objects.
- End the request-response cycle.
- Use some authentication methods

Using `app.use` middleware

```js
app.use((req, res, next) => {
  console.log("Time:", Date.now());
  return next(); // The next method in cycle is called now !
});
```

Using middleware with request methods

```js
app.get(
  "/user/:id",
  (req, res, next) => {
    console.log("ID:", req.params.id);

    if (id != 10) {
      return res.error(403, Error("Invalid user id"));
    } else {
      return next();
    }
  },
  (req, res, next) => {
    return res.send("User Info");
  }
);
```

> The next handler function needs to return a valid http response or else it will throw error

## Rendering Templates

Simple express comes integrated with [EJS](https://ejs.co/) (Embedded JavaScript templates) template rendering. This template engine helps to create an HTML template with minimal code. Also, it can inject data into HTML template at the client side and produce the final HTML. EJS is a simple templating language which is used to generate HTML markup with plain JavaScript. Because of it's ease of use simple-express comes integrated with ejs templating engine.

### Template rendering functions

You can use the `res.render` and `res.renderFile` functions to render your static html file with ejs to make it dyanamic

Syntax :

```ts
app.render(contents: string, params: any, statusCode?: number, headers?: any);

app.renderFile(filePath: string, params?: any, statusCode?: number, headers?: any);

```

where

- `contents` : This is the string that is rendered by ejs and is returned as response to the client.

- `params` : It is the object containing the object that is passed to the html template . Now the template can access data.

- `filepath` : File path **relative to views directory**, in case you are using the renderFile function to render.

The other params are explained in response object section.

### Basic rendering

As you might already know now that for rendering templates you can use the different response methods .

Here's the basic example :

HTML template

```html
<!-- File location : views/index.ejs -->
<!DOCTYPE html>
<html>
  <head>
    <title><%= title %></title>
  </head>
  <body>
    <h1>This is our home page.</h1>
  </body>
</html>
```

Server Side code for rendering this template and passing the title to the template

```js
app.get("/", (req, res) => {
  return res.renderFile("index");
});
```

> The path is from views directory as the simple express lets the user decide the views directory... You can the default view rendering directory from `views` to any other valid directory containing your templates.

## File uploads

It is easy to upload files to the server. However, with ease comes danger, so always be careful when allowing file uploads!
When you upload a file, the file will be accessible from `req.files`. The simple-express package uses busboy to extract files from the request headers. The uploader is written in a way that it can handle single or multiple files.

The `req.files[field]` object will contain the following methods & properties :

### Properties

- `info.filename` : The file name of your file.

- `info.mimeType` : The mimetype of your file.

- `info.encoding` : The encoding of your file.

- `tempName` : The temporary name of the file.

- `tempLocation`: The temporary location of the file. Only available if the tempDir option is enabled.

- `data`: The whole buffer of the file which is uploaded by the user. When upload method is called then this data is uploaded

- `isOverLimit` : Check if the file is over limit. Returns true only if the file limit hit which can be set using `app.uploaderOptions()` method.

### Methods

#### Upload method `upload()`

This method is called on the file object returned by the `req.files["field"]` on each element by the user to start uploading. You can optionally change the upload folder and filename .

Example :

```js
app.post("/uploader", (req, res) => {
  if (req.files) {
    if (req.files.file) {
      const files = req.files.file;
      files.forEach((file) => {
        file.upload(); // Can throw error
      });
    }
  }
});
```

> The upload method can throw error if there's any error while uploading the file. To prevent this nature you can put it in try-catch block

#### Size method `size()`

It returns the size of the file.

Example :

```js
...

  file.size();
```

## API Builiding

API is the acronym for Application Programming Interface, which is a software intermediary that allows two applications to talk to each other. So building modern single page applications which needs API or android devices or any other platform API's helps us alot to talk data with each other.

You can easily build API's with simple-express as this framework supports async in middlewares , you can fetch data and then respond with `res.json()` method to return a json response .

Example :

A simple example is fetching data from our data base and finally responding with json.

```js
app.post("/user-data", async (req, res) => {
  const dataFromDb = await fetchDataFromDb(); // an async function
  return res.json({
    error: false,
    data: dataFromDb,
  });
});
```
