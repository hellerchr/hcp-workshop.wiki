A REST API is typically a stateless HTTP API. Stateless means, that all information relevant to process the request is send with the client. 
This allows easier scalability of my application. In a REST based architecture everything is a resource.

JAX-RS (Java API for RESTful Web Services) is a java standard which supports an annotation based creation of such services.

JAX-B (Java API for XML Binding) is a java standard for automatically marshalling and unmarshalling between XML/JSON and Java Objects.

JDI (Java Dependecy Injection) is a java standard for injecting object into classes using annotations.

### Task
Enhance your Entity classes for JAX-B by implementing the necessary annotations.
Annotate your "Task.getTaskList()" Method with @XMLTransient.
	
Implement a class **TasklistAPI** in the package **com.sap.todo.api**
Annotate the class with @Path("/tasklist") to set it's path. All methods you implement will be relative to that path.

Also annotate the class for consuming and producing JSON.

Use @Inject to inject both TaskListDAO and TaskDAO to your class.

Create a method for every listed endpoint below and annotate them with the correct JAX-RS annotations.
Implement the required behaviour by leveraging your DAO classes. 

HTTP Method | Path                 | Description                                      |
----------- | -------------------- | -------------------------------------------------|
GET         | /                    | Retrieve all Taskslists                          | 
POST        | /                    | Create a new Tasklist                            |
DELETE      | /{id}                | Delete a specific Tasklist                       |
POST        | /{id}/task/          | Create a new Task for a specific Tasklist        |
PUT         | /{id}/task/{task_id} | Update a specific Task of a specific Tasklist    |
PUT         | /{id}/done_tasks     | Delete all Tasks marked as 'Done'                |

You can test the REST API via browser [http://localhost:8080/todo/api/tasklist](http://localhost:8080/todo/api/tasklist) or a REST Client.

### Help
Try to implement the functionality by using DAO .findAll() .persist() .merge() .remove()

You will need the following JAX_B Annotations
* @XmlRootElement
* @XmlTransient

You will need the following JAX_RS Annotations
* @Path
* @PathParam
* @GET
* @POST
* @DELETE
* @PUT
* @Consumes(MediaType.APPLICATION_JSON)
* @Produces(MediaType.APPLICATION_JSON)

Tutorial: [JAX-RS @PathParam example](http://www.mkyong.com/webservices/jax-rs/jax-rs-pathparam-example/)