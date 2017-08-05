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
description: this course will help you get 
highest result on IELTS exam
level: 1
[pages]
{1}
    content: something
```

Lesson file consists of sections which determines by string starts with `[` and ends with `]`.
 
There are following sections:

* Info - general information about course(name, description, etc)
* Pages

By default files starts with info section, you don't have to point it explicit. 

**Info section** contain values in such format:

`key: value`

For example:

```
Description: this course will help you get 
highest result on IELTS exam
Level: 1
```

_Note: all keys are case insensitive, you can write level or Level or even LeVeL(don't do it please)._

Full description of info section is [here](https://github.com/DevAlone/Flamingo/wiki/Lesson-file-info-section)

**Pages section** contains pages of course. To start pages section you should write `[pages]` on new line.

Page - is universal thing, it can be page with grammar rules, images, videos, etc and can contain answers in the same formats. 

To start new page you simply write `{1}` on new line where 1 - is page number.

### Page

Page, like lesson, consists of sections which determines by line starts with `/` and ends with `/`

There are following sections: 
* Info - contain information about page like its type, content and so on
* Answers - contain answers of page(may be skipped)

By default pages starts with info section, you don't have to point it explicit. 

**Info section** contain values in such format:

`key: value`

For example 

```
{1}
  type: text
  content: We use present simple when say about facts. 
```

`type` point to type of page(text, html, image, etc), full list of page types is [here](https://github.com/DevAlone/Flamingo/wiki/Types-of-page)

`content` point to what the page will contain, if type is text it would be simple text without any formatting.

The full list of compatible keys is [here](https://github.com/DevAlone/Flamingo/wiki/Page-info-section)

**Answers section** contain answers of page.

To add answers you shoud add key `right answers` to page.

Each answer starts with `{a}` where a is letter of answer, it could be letter from a to z. Answer also contain values in such format:
`key: value`

Consider simple page:

```
{1}
  type: html
  content: What is synonym of <i>beautiful</i>
  right answers: b
  /answers/
    {a}
       type: text
       content: ugly
    {b} lovely
```

It's page of type html with content `What is synonym of <i>beautiful</i>`, two answers a and b, b is correct.

Answer can contain type, but it isn't necessary with type of text, so you can skip it like in answer b. 

Full description of answers is [here](https://github.com/DevAlone/Flamingo/wiki/Description-of-answers)

## Examples

// TODO: add examples with explanation

Enjoy using my program :)