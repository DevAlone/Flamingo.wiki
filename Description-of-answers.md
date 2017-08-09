Answer can contain values in such format:

`key: value`

There is `type` key which points to type of answers, all other keys is dependent on type. 

There are following types of answer:

1. ### Text

Just simple text without any formatting.

There are following keys: 

* content - text of answer

2. ### Html

Html markup. 

> Note: it doesn't support all of html tags, so you can't use for example <script>

There are following keys:
 
* content - html content of answer

3. ### Image

Image of one of [supported formats](http://doc.qt.io/qt-5/qimagereader.html#supportedImageFormats)

There are following keys:

* source - path to image file. Path is started from the courses directory. 

4. ### Audio

Audio of format supported by your OS. 

There are following keys: 

* source - path to audio file. Path is started from the courses directory


4. ### Video

Video of format supported by your OS. 

There are following keys: 

* source - path to video file. Path is started from the courses directory

5. ### Mixed 

Answer of several formats. It can contain multiple objects. 

There are following keys:

* text content - simple text 
* html content - html markup 
* image source - path to image file. Path is started from the courses directory 
* audio source - path to audio file. Path is started from the courses directory 
* video source - path to video file. Path is started from the courses directory