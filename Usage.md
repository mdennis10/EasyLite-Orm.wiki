###Usage
EasyLiteORM is very easy to use. All operations are done via a Dao instance, which is a Generic parameterize class of primary key type and the entity class that operations are associated.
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

Support for asynchronous methods where added in version 1.2.0. These methods utilize a ResponseListener which is called once operations are complete.

###Example
```xml
dao.findAllAsync(new ResponseListener<List<Note>>() {
			@Override
			public void onComplete(List<Note> result) {
				// do something with result
			}
		});
```

Asynchronous methods:
```
void createAsync(ResponseListener<Long> listener, E entity)
void batchCreateOverridable(List<E> entities)
void batchCreateOverridableAsync (ResponseListener<Boolean> listener,List<E> entities)
void deleteAsync(ResponseListener<Integer> listener,E entity) 
void deleteAllAsync(ResponseListener<Integer> listener)
void deleteAllAsync(ResponseListener<Integer> listener,String whereClause, Object... whereArgs)
void updateAsync(ResponseListener<Integer> listener, E entity, String whereClause, Object... whereArgs)
void findByIdAsync(ResponseListener<E> listener,K key)
void findAllAsync(ResponseListener<List<E>> listener)
void findAllAsync(ResponseListener<List<E>> listener,String orderBy, OrderByType orderByType, String whereClause, Object... whereArgs)
```

