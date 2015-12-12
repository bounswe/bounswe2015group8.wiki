First of all, thank you for your contributions with this commit. You managed to implement plenty of functionality, good job!

Now, I would like to talk about some issues/suggestion regarding this piece of code:

##### *Clarity:* 
Your code is mostly clear and its readability is high for people who have experience with back-end programming. Yet, there are some minor issues which might cause some confusion among those who are unfamiliar with our project.
  *  Some of the variable names are too short. For example, you used 'm' for a Member object and 'p' for a Post object in a couple API functions. Even though we understand it easily, it might be hard for other people outside our group to keep track of these variables. Little longer variable names can be used there.
  *  The function names and their mapping URL names are different for some functions. Of course, this is your design choice and I can't argue with that. But for example, 'getById' function requires the mapping '/api/getHeritageById' so when people first look at the function, they might have a hard time understanding what the function returns.

Other than these, your code is really clear. 

##### *Bugs and Some Missing Features*
There doesn't seem to be a major bug with your code, but I think a few so-called bugs exist in some places:
  *  The field 'owner' is not seen in the retrieved data from 'getPostById' API. This is mostly because you declared the owner field transient in the model. I believe you did that because it was raising exceptions. Yet, it would be better if you find a way to overcome this issue and retrieve this field too. (I don't know if you have already done that. If that's the case, just ignore this part)
  *  The above applies for the comments and the votes of a post too. (Again, ignore this if you have already fixed it)
  *  Sign Up API should check whether a user with the same username exists, and returns an error code if such user already exists. This sounds more likely a missing feature, but if a guest user tries to create an account with an already existing username, the project might raise an exception. So, consider this a minor bug.

These are some minor issues which you can solve easily. In addition there are some features that, I think, should be in the system:
  *  An API for getting the heritages of a post. This might be useful once we connect a post with more heritages.
  *  An API for editing a post. (If you have done that, you can ignore this one)

But it would be better to talk to the Android team for more suggestions and details regarding the API.   
##### *Conventions*
