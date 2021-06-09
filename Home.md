# Importing the project
### Gradle
```
repositories {
    maven("https://jitpack.io")
}
```
```
dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.github.DrZoddiak:KSON5e:0.15")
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
        //From here we can perform lookups on specific details of that monster
        //This would print the name of the monster previously requested (goblin)
        println(response.body()?.name) 
        //This will print whether that monster has darkvision, and how good it is. In this case it would print "60 ft."
        println(response.body()?.senses?.darkvision) 
    }
    override fun onFailure(call: Call<Monsters>, t: Throwable) {
        //Error handling 
    }
})

