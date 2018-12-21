invoke method by reflex
``` java
Object invokeMethod(String classPath , String methodName , Object ... args)
Object invokeMethod(Object classInstance, String methodName, Object... args)
```
get one instance from class
``` java
<T> T newInstance(Class<T> beanClass)
```
get all constructor list from class
``` java
<T> Constructor<T>[] getConstructors(Class<T> beanClass)
```
judge a method whether static
``` java
boolean isStatic(Method method)
```
get all method info from classPath or a class or a instance
``` java
Map<String, Map<String, Object>> getClassMethods(String classPath)
Map<String, Map<String, Object>> getClassMethods(String classPath)
Map<String, Map<String, Object>> getClassMethodsFromObject(Object obj)

@return Map<methodName , Map<"paramType": List<Object> ，"returnType": String>>
```
get a instance info
``` java
Map<String, Object> getPojoInfoFromObject(Object obj)

@return Map<"class": classFullPath, "hashcode": instanceHashcode>
```
get attributes info and default attribute value
``` java
Map<String, Object> getClassFields(Class<?> thisClass)
Map<String, Object> getClassFields(String classPath)
Map<String, Object> getClassFieldsFromObject(Object obj)

@return Map<attrName, attrDefaultVal>
```