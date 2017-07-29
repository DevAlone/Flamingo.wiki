By default Flamingo looks for courses in "courses" page in the directory with executable file, but you can change it in settings. 

## Course

Each course is represented with its directory, name of directory corresponds to name of course. But you can override name of course in `info.txt` file in the course directory. Full description of course info.txt file is [here](https://github.com/DevAlone/Flamingo/wiki/Course-info.txt-file)
Course directory can contain any directories like "media", "images", any files like contacts of course author, but there are special directories, which Flamingo expects to see: 
* modules - contain modules of the course


## Module

Modules allows you to split course to parts and create big learning programs. For example course "Preparation to IELTS 2016" can contain such modules:
* Listening
* Writing
* Reading
Some other course can contain modules like this: 
* Times in English 
* Often usable words
And so on. Each module is placed in its directory. 
Course shown above would have such directory tree:

```
Preparation to IELTS 2016
|
-- modules
  |
  |-- Listening
  |-- Writing
  |-- Reading
```

Module can contain lessons and sub-modules, which is placed in directory_of_module/items/

Module can also have info.txt file, [learn more](https://github.com/DevAlone/Flamingo/wiki/Module-info.txt-file)


## Lesson and sub-module

Lessons is represented by files, one file = one lesson, name of file corresponds to name of lesson, but you can override it in file itself.

Sub-modules is represented by directories, as before, name of directory specifies name of sub-module. Sub-module can contain lessons but not other sub-modules. 

Consider lesson file.

```
Description: this course will help you get 
highest result on IELTS exam
Level: 1
[Pages]
{1}
    Content: something
```

Lesson file consists of sections which determines by string starts with `[` and ends with `]`.
 
There are following sections:

* Info - general information about course(name, description, etc)
* Pages

By default files starts with info section, you don't have to point it explicit. 

Info section contain values in such format:

`key: value`

For example:

```
Description: this course will help you get 
highest result on IELTS exam
Level: 1
```

_Note: all keys are case insensitive, you can write level or Level or even LeVeL(don't do it please). _

Full description of info section is [here](https://github.com/DevAlone/Flamingo/wiki/Lesson-file-info-section)

Pages section contains pages of course. To start pages section you should write `[Pages]` on new line.

Page - is universal thing, it can be page with grammar rules, images, videos, etc and can contain answers in same formats. 

To start new page you simply write `{1}` on new line where 1 - is page number 

To be continued 