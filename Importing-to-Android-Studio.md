There are many ways to include the library in your project. I have written down two of them here.

####Method 1: Using JitPack

Add remote maven URL in the top level `build.gradle` file:
```gradle
repositories {
    maven {
        url "https://jitpack.io"
    }
}
```
Then add the library as a dependency:
```gradle
dependencies {
    compile 'com.github.mohamad-amin:PersianMaterialDateTimePicker:452c51fc79'
}
```
*Special Thanks to [Suall1969](https://github.com/Suall1969)*
####Method 2: Adding Manually

+ [Download the project as a zip file](https://github.com/mohamad-amin/PersianMaterialDateTimePicker/archive/master.zip) and extract it on your computer.
+ In Android Studio, Open **File** -> **New** -> **New Module**.
+ In the newly opened window under the **More Modules** click **Import Existing Project** and set the **Source Directory** as the directory that you extracted the downloaded zip and click finish.
+ Open your `build.gradle` file in the `app` module and add this line to your `dependencies`: 
```gradle 
compile project(':persianmaterialdatetimepicker') 
```
So you're `build.gradle` file will look like this:
```gradle
dependencies {
    // Other dependenices
    compile project(':persianmaterialdatetimepicker')
}
```
+ Sync Gradle with your project and it's done! you can now use the library within your project.

####Note
If you're getting this error after importing the library:
> Error:(1, 0) Plugin with id 'com.android.library' not found.

then you should add these lines to the `build.gradle` file of the `persianmaterialdatetimepicker` module:
```gradle
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:1.2.3' // or any other version you have
    }
}
```