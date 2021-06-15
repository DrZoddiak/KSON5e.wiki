# Importing the project
### Gradle
```md
repositories {
    maven("https://dev.freeloli.com/releases")
}


dependencies {
    implementation("dev.divinegenesis:Kson5e:VERSION")
}
```
# Using the project

### Start by creating the service
```kotlin
val service = Service().service
```
### Then we will perform a lookup on a specific Monster
```kotlin
/* 
* Lookups are done with #String inputs. 
* Monsters with spaces, will use dashes instead
* ex: giant-spider
*/
val call: Call<Monsters> = Service().service.monsters("goblin")
``` 
### Using #Call
```kotlin
//Using the value above
call.enqueue(object : Callback<Monsters> {
    override fun onResponse(call: Call<Monsters>, response: Response<Monsters>) {
        if (response.isSuccessful) {
            //From here we can perform lookups on specific details of that monster
            //This would print the name of the monster previously requested (goblin)
            println(response.body()?.name) 
            //This will print whether that monster has darkvision, and how good it is. In this case it would print "60 ft."
            println(response.body()?.senses?.darkvision) 
        } else {
            println("Invalid endpoint")
        }
    }
    override fun onFailure(call: Call<Monsters>, t: Throwable) {
        //This usually only fires if only of my values is incorrect
        //Ex. If I accidentally specified something as an array when it's actually an object.
        println(t)
    }
})

