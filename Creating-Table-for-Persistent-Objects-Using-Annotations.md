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
@Table(name="User_Info")  
@Entity   
public class User {    
@Id    
int id;
@Column(name="user_name")
String name;
@Table and @Column annotations are used to provide different name other than the class name and column name in the database
```
[For Hibernate Configuration](https://github.com/manojkumar3036/PhoenixApp/wiki/Hibernate-Configuration-for-H2-Database-(Java-Configuration))
