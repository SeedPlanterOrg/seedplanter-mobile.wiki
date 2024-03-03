## /Backend/models
file-naming: plant-schema.js, garden-schema.js, journal-schema.js, user-schema.js

# /Backend/routes
##file-naming
plant-router.js, user-router.js
##Description:
Routes define the relationship between the URLs (or endpoints) of your web application and the corresponding controllers that handle the requests. In other words, routes map URLs to specific controller functions. By organizing your application's endpoints in separate route files, you can keep your codebase clean and maintain a clear structure for handling incoming requests.

## /Backend/controllers
file-naming: user-controller.js, plant-controller.js, journal-controller.js, chat-controller.js

Description: 
The controller is responsible for handling the logic behind user inputs and actions. It acts as an intermediary between the data (model) and the presentation (view). In a web application, the controller receives the HTTP request, processes it, interacts with the data layer (e.g., querying the database), and sends an appropriate HTTP response back to the client. By abstracting the application logic into controllers, the code becomes more modular, maintainable, and easier to test.

## /Backend/api/...
folder-naming:naming: /plants, /chatbot etc