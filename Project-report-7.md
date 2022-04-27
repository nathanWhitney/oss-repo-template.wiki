05/11/2022

This week I focused on finishing up both removeSpaces and changeVar. For changeVar this meant creating the actual piece of code which encrypts/replaces the variable name while for removeSpaces it meant adding an update to how it detects spaces.

The main issue in the past for removeSpaces is that it didn't reset it's check between characters therefore if the order was "string = string" the spaces after the = didn't get removed. Therefore I included a hard check for "=" which then removed the space (if it was there) after the =.

As for changeVar I created the function replacement which creates an entirely random string using any potential character (aside from "\\" and "?" as those break the code). It does this by randomizing bytes for the length that is chosen (randomly). 

Self testing went well and I spent some time prepping for "in code" testing. 

Image of testing in action
![image](https://user-images.githubusercontent.com/68211239/165631708-ee474c89-65ba-4067-b8d4-4e7adbe12a35.png)
