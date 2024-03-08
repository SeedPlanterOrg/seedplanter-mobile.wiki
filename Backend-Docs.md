# Backend
## Routes
Our routes are the core of the backend they handle all the information coming from the client. Therefore its important to understand what each route does, and update the information pertaining to them as they change. Our server currently has the following routers 
1. catalog-router
2. user-routes
3. garden-router
4. chat-router
### Express
To manage these routes we use the `express` API which gives the capability to configure this server file. 
<br />
_note: add routes to docs as needed_
## Server.js 
The `server.js` file is the central route in which all backend requests flow through. It's job is to configure the server so that it listens on the proper ports for network traffic, provides network security, and finally directs server traffic. This file uses express to accomplish this.

## catalog-router
The catalog-router is responsible for get information from our MongoDB database hosted on `atlas`. More information on the database will be added to the wiki, under a different page. This router is required to connect to the database therefore in addition to express the it uses `mongoose` for a databased connection. The primary use is to get a page worth of plants(usually 30 plants) or a specific plant. It routes are,
* `router.get("/")`: <br />This route returns a page worth of plants from the `plantmodel` collection in the database and a 200 code. If there is no page it sends a 500 status see error codes for more information. Requires page number to be sent in request. 
* `router.get("/plant")`: <br />This route will send a specific plant back if it's ID exists(200) and an error message with code 200 if it does not. Requires id number to be sent.   
* `router.patch("/")`: This route is used to patch the database if we run out of pages. Instead of querying the MongoDB database it uses an external API called **Perianal** to get plants for the database and the frontend. It querying various collections in the API pulling information and formatting it to work in our schema. It then sends this new found information back to client with code 200 if success and code 500 if it failed to pull from Perianal. Since this patch operation is costly it also updates our database so the same call will not have to be made twice. It also allows us to never have to manually update the database. 

* **More to come for routing info**
* Note: All routes send back JSON and a code 
### Routing Resources
* [Error codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) 
* [Express](https://expressjs.com/)
* [Atlas](https://www.mongodb.com/cloud/atlas/register)
* [Mongoose](https://mongoosejs.com/docs/api/mongoose.html)
* [Perianal](https://perenual.com/)

***

## RESTFUL API 
The RESTFUL API has to parts one on the frontend and one on the backend. It is what connects the server with the application. It is in charge of managing the traffic between client and server. On the backend the RESTFUL API hands off the works to designated server routes. On the front end it consists of fetch requests to the server. Our RESTFUL API lives in the `utils/http` folder. Currently there are two functions

* `getPlantCatalogPage(page)`: This function requests a page of plant information using the catalog route on the server. If it gets an `error code 500` back the function will attempt the patch route in the plant-catalog. This will increase the await time on the request but will update the database with new info and ensure the frontend gets it's page of plants. 
* `findPlantById(id)`: Get a plant based on the ID.

### How to use the functions
All these functions are asynchronous which means they return promises that can't be used in synchronous code. To handle this use the functions `useEffect` and `useState`, an example of using them is below: 
> [Example](https://medium.com/@loons.create/react-hooks-how-to-use-usestate-and-useeffect-example-914c161df34d)
### **Pitfalls**
Testing the RESTFUL API can be tricky due to the fact most developers have there dev environments configured to run on local host. However we are making a mobile app so in order to test our code in an app environment we use expo. Expo either uses your phone or an emulator to host the app. **BUT** the backend lives separately of the frontend, in other words it exists outside of expos environment. So in order to the REST API that is deployed with expo you need to have the backend node server deployed. In addition, since you will not be using local hosts all the `http` functions must be configured to fetch from where the server lives. These URLs should be in '.env' files as well since the test server is exposed. The `server.js` must be configured to accept request from an outside client as well. 
### Hosts 
Hosting a the node server for the project is not easy. Using your dev machine is difficult due to the in place fire walls and commercial setup of it. Using and AWS Ec2 instance is easier and free but still requires you to configure the server. Docker is worth exploring, but for development and testing **Render** is a good option. It doesn't give your server a lot of power but it handles the setup and deployment for you. Most of all its free. 
* [Render](https://render.com/) 
* [Setup](https://www.youtube.com/watch?v=yln_CffenYw)
* [Render Docs](https://docs.render.com/)


