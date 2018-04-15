# Welcome to the Javascript-rules-for-equal-to-operator- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-comparison-equal-operators-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-semicolon-first-rule-/wiki)
***

In Javascript the [equal to](https://www.w3schools.com/js/js_comparisons.asp) operator, known as "_**==**_", can be used with mixed types.  

The intern process for comparing mixed types of values is as follows:

|Type           |Process                                            |
|---------------|---------------------------------------------------|
|null           |None                                               |
|undefined      |None                                               |
|string         |Convert to number                                  |
|boolean        |Convert to number                                  |
|number         |Use number value                                   |
|Non-Date object|Try [_**toString**_](https://www.w3schools.com/jsref/jsref_tostring_number.asp) and then [_**valueOf**_](https://www.w3schools.com/jsref/jsref_valueof_boolean.asp)          |
|Date-object    |Try _**toString**_ and then _**valueOf**_          |

_**string**_ and _**boolean**_ are converted to number before they are compared to each other. It is different with objects. 

To understand the first two types and the last two in the table, two code examples will be shown:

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
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser. 

![ERROR: No image was found!](https://github.com/Incrementis/Javascript-rules-for-equal-to-operator-/blob/master/wiki_images/Figure1.jpg)

With the drop down list in "**Equal To**" the User can choose which type of combination should be checked.

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.