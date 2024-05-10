Mavity Lib
=
Mavity Lib is a collection of code for modding without large amounts of setup.

### Depending on Mavity Lib
> To depend on Mavity Lib, use cursemaven, as shown: <br>
> <br>
> **In your ``repositories`` block:**
> ```java
> exclusiveContent {
>	  forRepository {
>	      maven {
>	          url "https://cursemaven.com"
>	      }
>	  }
>	  filter {
>	      includeGroup "curse.maven"
>	  }
> }
> ``` 
> <br>
> <br>
> **In your ``dependencies`` block:**

