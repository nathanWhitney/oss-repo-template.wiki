05/04/2022

This week I spent some time working on my redex while also making further updates to the website. Outside of that I spent some time changing the comments within the code and creating the temaplate for JUnit tests.

It's been a little while since I've used them but the format I'm planning on using is to have each of the JUnit tests check if the specific elements have been removed or added (// or comments for example) rather than specifically checking for the changes. This is because the actual changes will be encrypted and fairly random so until we have a set encryption key for testing this is the best way to check for it.