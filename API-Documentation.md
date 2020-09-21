# API for Captures
**CapturesController.cs** contains the methods that can be implemented through the API.

**Example Links:**
* **GET**
    * api/Captures - Returns all Captures in the database context
    * api/Captures/2 - Returns a single Capture with a CaptureID of 2
    * api/Captures/user/2 - Returns all Captures connected to the User with UserID of 2 [WIP]
* **POST**
    * api/Captures/ - Creates a new Capture in the database context [WIP]
* **PUT**
    * api/Captures/2 - Updates a Capture's information, or creates a new Capture if CaptureID of 2 is not in the database context 
        * Requires photo binary data in JSON request body
* **PATCH**
    * api/Captures/2 - Updates a portion of an existing Capture in the database context [WIP]
* **DELETE**
    * api/Captures/2 - Deletes a Capture with CaptureID of 2 from the database context