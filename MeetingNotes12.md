# Meeting #12 - 12 October 2015, Monday #

**Location:** Eta Lounge

**Time:** 19.45

**Attendies:**

 * Başak Tuğçe Eskili
 * Berk Salmanoğlu
 * Buğrahan Memiş
 * Doruk Kilitçioğlu
 * Gökcan Çantalı
 * Göktuğ Erce Gürel
 * Mert Yaşin
 * Muhammed Ali Arslanbenzer
 * Siray Ocak


# What was done at meeting #
 * Discuss which web framework to use. ASP.NET is incompatible with Tomcat, so it's out. Our two options was either Django for Python or Spring for Java. Due to our experience with Java, we opted to go with Spring Framework.
 * We chose Hibernate ORM as a means to communicate with the MySQL database. It will reduce the SQL dependencies in the code.
 * We chose IntelliJ as our development IDE for the web development, and Android Studio for Android development. Both parts of the project will have separate folders and will use their own Maven/Gradle build files, while being committed to the same repo (both IDE have built-in Git integration).
 * Android development is going to be done natively as was discussed with the assistants. 
 * JUnit will be used as the unit testing framework as we will be using Java as our programming language.
 * Web frontend will use Bootstrap for CSS styling.
 * Codes will be commented according to Doxygen standards and will be compiled periodically (at each milestone) by Doxygen.

# Division of Labor #

Our project will be divided into three parts: Web Frontend, Web Backend, and Android. We also have main members for each part, and back-up members that will take part in other parts of development if necessary.

## Main Members ##
 * **Web Frontend:** _Berk Salmanoğlu_, _Başak Tuğçe Eskili_, _Mert Yaşin_
 * **Web Backend:** _Gökcan Çantalı_, _Göktuğ Erce Gürel_, _Siray Ocak_
 * **Android:** _Buğrahan Memiş_, _Doruk Kilitçioğlu_, _Muhammed Ali Arslanbenzer_

## Backup Members ##
 * **Web Frontend:** _Buğrahan Memiş_, _Gökcan Çantalı_, _Muhammed Ali Arslanbenzer_, _Siray Ocak_
 * **Web Backend:** _Berk Salmanoğlu_, _Doruk Kilitçioğlu_, _Mert Yaşin_
 * **Android:** _Başak Tuğçe Eskili_, _Göktuğ Erce Gürel_