By default Flamingo looks for courses in "courses" page in the directory with executable file, but you can change it in settings. 

## ## ## ## ## ## Course

Each course is represented with its directory, name of directory corresponds to name of course. Course directory can contain any directories like "media", "images", any files like contacts of course author, but there are special directories, which Flamingo expect to see: 
* - modules - contain modules of the course

## ## ## ## ## ## Module

Modules allows you to split course to parts and create big learning programs. For example course "Preparation to IELTS 2016" can contain such modules:
* Listening
* Writing
* Reading
Some other course can contain modules like this: 
* Times in English 
* Often usable words
And so on. Each module is placed in its directory. 
Course shown above would have such directory tree:

Preparation to IELTS 2016
|
-- modules
  |
  |-- Listening
  |-- Writing
  |-- Reading

Module can contain lessons and sub-modules, which is placed in directory_of_module/items/

## ## ## ## ## ## Lesson and sub-module

Lessons is represented by files, one file = one lesson, name of file corresponds to name of lesson, but you can override it in file itself.

Sub-modules is represented by directories, as before, name of directory specifies name of sub-module. Sub-module can contain lessons but not other sub-modules. 

Consider lesson file.

