###Usage
EasyLite is very easy to use. All operations are done from a Dao instance, which is a Generic class parametrize with  primary key type and the entity class that operations are associated.
```
Dao<Integer, Note> = EasyLite.getInstance(context)
                             .getDao(Note.class);
```
All the following operations can be done using the Dao instance:

```
long create (E entity)
boolean batchCreate (List<E> entities)
void batchCreateOverridable (List<E> entities)
int delete (E entity)
int deleteAll ()
int deleteAll(String whereClause, Object... whereArgs)
int update (E entity,String whereClause,Object... whereArgs)
E findById (K key)
boolean isExist (E entity)
boolean isExist ()
List<E> findAll () 
List<E> findAll (String orderBy,OrderByType orderByType,String whereClause,Object... whereArgs)
```