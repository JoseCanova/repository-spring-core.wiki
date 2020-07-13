# The Core common model ##
## Base Object Definition ###
[Base Object Definition](https://github.com/JoseCanova/repository-spring-core/blob/master/core-base/core-base/src/main/java/org/nanotek/Base.java)

![Base Object Model Sample](https://scontent.fgru5-1.fna.fbcdn.net/v/t1.0-9/107930772_719317831972902_2973671691031671852_n.jpg?_nc_cat=105&_nc_sid=730e14&_nc_ohc=6O8ktyrPOo0AX_eUEPP&_nc_ht=scontent.fgru5-1.fna&oh=e1db4de54656f62d83a556633bd9b36c&oe=5F2FFE15)
***
#### Bellow is a sample code of the central object (Base Object) which all processing executes over a single interface ####

*`Base<K extends Base<?>> extends Serializable`

##### Advantages to use a specific top object #####
> All business objects starts for a generic object.
> Using a common generic object means that business object methods parameters are mainly for a generic single object. 
***
##### Common methods are defined in the Base Object  #####