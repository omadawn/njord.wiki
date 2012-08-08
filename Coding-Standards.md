Standards? We don't need no stinkin' standards!

No really, I'd like to have some coding standards. This page is where they will be developed. I have never worked as a professional developer so I am open to suggestions.

Njord is my first venture into Swing as well as a number of other things. Unfortunately it has quite a number of artifacts from me learning. There are places where I do the exact same thing three different ways or do the same thing in multiple places. The current state of the tool all of what I consider to be the minimum feature set is now working and version 0.8 is slated to be entirely a bug hunt to clean up these artifacts and get rid of a number of bugs related to hasty or inexperienced coding.





Njord has only recently gotten to the point where I'm versioning it at all.
# Versions
(currently in development)
Version numbers.
Major, minor, sub
0.3.1
Main app will have major and minor versions such as 
0.3, 1.2, etc.
Each class could have it's own sub version but will have the same major and minor version as the main app.
0.3.1, 1.2.6, etc.


# Other Standards
Use long descriptive names for variables
I don't care what they are but use something that is human readable. The days where the memory footprint difference between a four character variable and a twelve character variable was significant are behind us. 
## Document
Document the code in the code. I try and comment everything so we can tell what it is doing even if it's something new to us.
## Write the JavaDocs
I prefer to have code that is well commented. Document what portions of the code do in the code itself. Not only for other developers but so that you don't forget what you did a while back. While standard in-line comments are usefull Javadoc provides a common system for nicely formatting those comments and turning them into something that can either be navigated or consumed by your IDE. 