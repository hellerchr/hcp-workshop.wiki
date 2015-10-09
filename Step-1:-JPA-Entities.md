JPA (Java Persistence API) is an Object Relational Mapper (ORM).
It maps database tables and rows to java classes and objects. It also provides a more convenient and intuitive way to access your data from your application logic.

### Task
Implement two entity classes **Task** and **Tasklist** in the package **"com.sap.todo.entity"**.

Hint: JPA requires an empty constructor in your entity class in order to work.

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