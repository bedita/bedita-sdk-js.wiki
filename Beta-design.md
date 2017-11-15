## Interfaces

* **Api**: handle requests and responses (+ auth headers, auth renew) from BEdita4.
* **UserAuth**: handle logged user (wrap Api auth methods).
* **ModelDesign**: create custom Model constructors from a json-schema.
* **Store**: instantiate Models and Collections from different sources (Api, DB). Trashcan?

* **Model**: base json-schema Class for object and resource types. Handle relationships.
* * Resource: base Class for resources (Streams, Roles, Applications, ...).
* * Object: base Class for objects (Users, ...).
* **Collection**: a ?paginated list of Models.

## File System
```
src
   /index.js
   /model.js
   /collection.js
   /factories
            /api.js
            /user-auth.js
            /model-design.js
            /store.js
   /models
         /object.js
         /resource.js
         /objects
                /user.js
         /resources
                /application.js
                /stream.js
                /role.js
```