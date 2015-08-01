* [Download the project as a zip file](https://github.com/mohamad-amin/PersianMaterialDateTimePicker/archive/master.zip) and extract it on your computer.
* In Android Studio, Open **File** -> **New** -> **New Module**.
* In the newly opened window under the **More Modules** click **Import Existing Project** and set the **Source Directory** as the directory that you extracted the downloaded zip and click finish.
* Open your **build.gradle** file in the *app* module and add this line to your **dependencies**:
```gradle
dependencies {
    ... other dependencies
    compile project(':materialDateTimePicker')
}
```
* Sync Gradle with your project and its done! you can now use the library within your project.