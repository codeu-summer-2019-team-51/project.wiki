Debugging those pesky Stickler CI errors can be difficult. This wiki gives you some suggestions to try for the different errors stickler throws at you.


## Indentation
<img width="528" alt="Screen Shot 2019-06-02 at 8 59 03 AM" src="https://user-images.githubusercontent.com/22144490/58757941-fe12dd00-8514-11e9-9ad5-0db0edf5f07a.png">

This is simply an indentation issue. And while IDEs like intelliJ does have auto-formatting options it is better to use atom + atom-beautify (a package) and use that to format the whole code.

## Unused method
<img width="525" alt="Screen Shot 2019-06-02 at 9 03 41 AM" src="https://user-images.githubusercontent.com/22144490/58757984-5649df00-8515-11e9-9055-d344d8f8ddef.png">

The highlighted issue pertains to a method being defined but never being called. You could do two things: 
* Check where this method is called and add a semi-colon behind it 
* Type out `// eslint-disable-line no-unused-vars` next to the method declaration

## Braces issue
<img width="611" alt="Screen Shot 2019-06-02 at 9 07 42 AM" src="https://user-images.githubusercontent.com/22144490/58758045-e8ea7e00-8515-11e9-8ee8-83bb84fef5cb.png">

This mostly happens when you have if-else statements in your code and your code looks something like this:
``` 
if (statement) {
do something
}
else {
do something
}
```

Just change this so that the closing braces and the else statement are on the same line to look like this: 
```
if (statement) {
do something
} else {
do something
}
```
## Wrong lexicographical order of imports 

<img width="778" alt="Screen Shot 2019-06-02 at 9 19 38 AM" src="https://user-images.githubusercontent.com/22144490/58758173-9a3de380-8517-11e9-904c-58bfe2f7ca49.png">

This is an issue with the order in which the libraries are imported into your code. There are different ways of solving this based on your IDE. If you are using eclipse just do  `ctrl + shift + O` on windows or `cmnd + shift + O` on mac. 
If you are using intelliJ, there is no easy way to do this: 
* You can manually arrange it if your list of import statements is small
* Open **settings (preferences on mac)** -> **Editor** -> **Code Style** -> **Java**
 Click on ‘Imports‘ tab. In ‘Import Layout‘ area, you can arrange the import order by selecting the import type and clicking on the arrow at the bottom of the preferences page. Once the changes are done apply the new settings.
* Import **eclipse code formatter** plugin 

## The "unexpected block statement"

<img width="831" alt="Screen Shot 2019-06-02 at 9 13 17 AM" src="https://user-images.githubusercontent.com/22144490/58758098-affed900-8516-11e9-80a2-b859d92c0b9e.png">


