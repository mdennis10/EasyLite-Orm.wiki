###Entity Modeling
EasyliteOrm utilizes POJO classes for entity models, which ensures your models are not coupled to the orm. This allows for greater flexibility. Entity modeling is annotation driven,therefore every entity class must contain an Entity and Id annotation. 
#####example
<pre>
@Entity
public class Note {
    @Id(strategy = GenerationType.AUTO)
    public int id;
    public String body;
    public String author;
}
</pre>
<em>@Entity</em> - Indicates to EasyliteOrm that a class is a entity class so that a table can be created for CRUD operations. The table name will be identical to the class name by default but you can specify a custom name by add the name property.
#####example
<pre>
@Entity(name = "myNote")
public class Note {
    @Id
    public int id;
    public String body;
    public String author;
}
</pre>

<em>@Id</em> - Marks field as primary key field. Only int,long (also their BOX classes) and String should be used as primary keys. The default primary key generation is GenerationType.MANUAL, which means a value must be supplied when creating a new record. However, you can use GenerationType.AUTO to auto generate value if the primary key of type int or long (including their box classes).

