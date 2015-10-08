A DAO (Database Access Object) is a design pattern in object oriented software development.
The DAO class provides functionality to retrieve and store database objects on a persistence layer (e.g. a database).

All the specific logic on how to interact with the persistence layer is centrally modularized, this simplifies the maintainance a lot and also allows the replacement of the persistence layer.

JPQL is a SQL like dialect for querying objects.

### Task
Implement two DAO classes **TaskDAO** and **TaskListDAO** in the package **"com.sap.todo.dao"**.

Both classes should inherit from BaseDAO. Implement the following classes.

**TaskDAO extends BaseDAO \<Task, Long\>**
* no additional methods

**TaskListDAO extends BaseDAO \<Tasklist, Long\>**
* public Task findTaskByListIdAndTaskId(long tasklistId, long taskId)

Bind both classes in _Application.registerDependecyInjection()_ to the RequestScope in order to make them Injectable.

### Help
Implemented "findTaskByListIdAndTaskId" by using JPQL.

Tutorial: [Java Persistence Query Language](http://docs.oracle.com/javaee/6/tutorial/doc/bnbrg.html#bnbrh)