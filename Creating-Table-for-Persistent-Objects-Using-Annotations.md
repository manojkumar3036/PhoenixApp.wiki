## Creating Tables for Persistent Objects in H2 Database Using Annotation
---
| ID        | NAME           | EMAIL ID 
| ------------- |:-------------:| -----:|
| 1      | Manoj | abc@gmail.com |
| 2      | Saswat      | saswat@gmail.com |
| 3 | Shrawan      | shrawan@gmail.com |

> To create the above table for the below class, some annotations needs to be used
   
```Java 
public class User {    
int id;    
String name;    
String emailId;    
}  
``` 

> Required changes
```Java    
@Entity    
public class User {    
@Id    
int id;
String name;

// To add name of the table other than the class name use @Table(name="User_Info") before the name of the class 


```    


