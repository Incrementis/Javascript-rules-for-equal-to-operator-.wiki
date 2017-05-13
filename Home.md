# Welcome to the Javascript-rules-for-equal-to-operator- wiki!

In Javascript the equal to operator, known as "_**==**_", can be used with mixed types.  

The intern process for comparing mixed types of values is as follows:

|Type           |Process                                            |
|---------------|---------------------------------------------------|
|null           |None                                               |
|undefined      |None                                               |
|string         |Convert to number                                  |
|boolean        |Convert to number                                  |
|number         |Use number value                                   |
|Non-Date object|Try _**toString**_ and then _**valueOf**_          |
|Date-object    |Try _**toString**_ and then _**valueOf**_          |

For a better understanding two code examples will be shown:

_**1.**_ 
```javascript
     var dateObject = new Date("2017/12/31");

     dateObject == "2017/12/31";//false 
```
The reason why the result outputs false is that the value of the _**dateObject**_ is actually "_Sat May 13 2017 00:00:00 GMT+0200 (PST)_". 
The argument in the _**Date**_ object triggers a time stamp from that date. 

_**2.**_ 
```javascript
    undefined == null;//true
```
The second example is always true and in this specific case a conversion is not needed.

## Content
The user interaction part should looks like the content as seen below by starting "**index.html**" in a web browser. 

![ERROR: No image was found!](https://github.com/Incrementis/Javascript-rules-for-equal-to-operator-/blob/master/wiki_images/Figure1.jpg)

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.