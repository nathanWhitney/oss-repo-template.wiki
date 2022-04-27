04/25/2022

This week was my busiest yet.

I added both issue templates and pull request templates and created a full new feature in addComments (a function which creates dummy comments for the code in a mix of premade and utterly random), created JUnit tests for ever piece of code in codeStructure (while also updating codeStructure for easier use) and finished up the website. 

This is also when we decided that both removeSpaces and changeVars were depreciated and that they no longer were something we'd use. This was likely due to a slight communication error at the start where I kept them from being added into the actual workflow until we decided our path and they never were added back.

On the plus side addComments was added. And what it does is it creates a bunch of fake comments and scatters them throughout the code. I couldn't decide if I wanted them to be plaintext or not so I did both making it even more confusing when trying to figure out which ones are real (it's none of them).

I also streamlined how the codeStructure file worked while I was creating Junit Tests for each piece of code within it. I mainly did this by creating feeder functions which made it far simpler to access the code without revealing everything.

Finally I put the finishing touches on the website making it as interesting and fun as possible.

