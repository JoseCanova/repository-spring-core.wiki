# The Core common model ##
## Base Object Definition ###
[Base Object Definition](https://github.com/JoseCanova/repository-spring-core/blob/master/core-base/core-base/src/main/java/org/nanotek/Base.java)
***
#### Bellow is a sample code of the central object (Base Object) which all processing executes over a single interface ####

*`Base<K extends Base<?>> extends Serializable`

##### Advantages to use a specific top object #####
> All business objects starts for a generic object.
> Using a common generic object means that business object methods parameters are mainly for a generic single object. 
***
##### Common methods are defined in the Base Object  #####