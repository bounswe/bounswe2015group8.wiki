First of all, thank you for your contributions with this commit. You managed to implement plenty of functionality, good job!

Now, I would like to talk about some issues/suggestion regarding this piece of code:

##### *Clarity:* 
Your code is mostly clear and its readability is high for people who have experience with back-end programming. Yet, there are some minor issues which might cause some confusion among those who are unfamiliar with our project.
  *  Some of the variable names are too short. For example, you used 'm' for a Member object and 'p' for a Post object in a couple API functions. Even though we understand it easily, it might be hard for other people outside our group to keep track of these variables. Little longer variable names can be used there.
  *  The function names and their mapping URL names are different for some functions. Of course, this is your design choice and I can't argue with that. But for example, 'getById' function requires the mapping '/api/getHeritageById' so when people first look at the function, they might have a hard time understanding what the function returns.

Other than these, your code is really clear.   

  