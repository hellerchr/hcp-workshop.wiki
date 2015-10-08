JPA (Java Persistence API) is a Object Relational Mapper (ORM).
It maps Database Rows to Java Objects, and makes it easier to implement a database persistence.

### Task
Implement two entity classes **Task** and **Tasklist** in the package **"com.sap.todo.entity"**.

Hint: JPA always needs an empty constructor in your entity class in order to work.

_Don't forget to implement all Getter/Setter Methods._

**Task**
* id (long)
* description (String)
* done (boolean)

**Tasklist**
* id (long)
* name (String)
* icon (string)

### Help
You will need the following JPA Annotations
* @Entity
* @Id
* @GeneratedValue
* @ManyToOne
* @OneToMany(cascade = CascadeType.REMOVE)

Tutorial: [JPA 2.0 with EclipseLink - Tutorial](http://www.vogella.com/tutorials/JavaPersistenceAPI/article.html)