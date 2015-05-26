## Importing Your Project
Go to `File -> Import -> Gradle -> Gradle Project`, click Browse and navigate to the root folder of your project, then click `Build Model`. After a while, you'll see the project. 
Select the project and click `Finish`. 

Note that this process can take a minute or two the first time you do it, as Gradle and some dependencies will be downloaded in the background.

### Common Problems
Your Eclipse workspace folder must not be the same as your project's root folder.

If you run into problems due to a missing validation-api:1.0.0.GA artifact, delete your Maven cache at `C:\Users\username\.m2` or `/Users/username/.m2` or `/home/username/.m2`.

Make sure you are running Oracle's JDK version 8 or above.
