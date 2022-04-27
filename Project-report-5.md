04/28/2022

This week I worked on the initial versions of both the removeSpaces and changeVar pieces of code. The main thing changeVar does is that they detect objects within the code that need changing (for example int fred = 10; the fred would be detected) and then adapts them. I also grab every single word and sort them by length so that adaption always goes to the longer words first making it impossible for words that are contained within other words (fred to fredrick for example) don't also get converted. The adaptation code hasn't been written yet as I need to brush up on my regex. 

For removeSpaces it checks for spaces that are required and removes all others. Newlines are removed and then it searches for all spaces that aren't between strings (so for example int fred = 10; becomes int fred=10;) and removes them.

