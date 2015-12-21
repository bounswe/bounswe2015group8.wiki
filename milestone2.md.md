 # MILESTONE REPORT 2 #

### Project Name : WeStory

#### Milestone number and Name
* #2- Post Upload with Comment & Rating System

#### Date of Milestone
* 11/17/2015


#### Objectives of milestone
* To demonstrate our project’s defining functionality: creating cultural heritage objects and sharing our stories about them.
* To provide this core functionality in an aesthetically pleasing way.
* To allow the users to express their opinions about the shared stories by commenting on them and rating them.

#### Major work associated with the milestone
* Web application with the following things done:
  * Base theme done (may change in the future)
  * Signup and login system revamped, we can now log out of the system
  * Heritage and its related posts (stories) can be viewed and created
  * Posts can be commented on and voted
* Android application with the following things done:
  * Navigation drawers and activity/fragment architecture done.
  * Login and register system working with backend connection
  * Can view cultural heritage objects and its related posts
  * Can view posts
* Updated mockups for:
  * Login/Registration system (both android and web).
  * Post/Cultural heritage viewing system. (both android and web)
  * Post/Cultural heritage adding system. (web)
  * Comment addition and voting system (web)
  * Most of the requirements regarding the post and cultural heritage creation are met. (The detailed requirement analysis will be done in the assessment part so we are not going into further details here.)

#### Assessment of milestone
* Objective 1: To demonstrate our project’s defining functionality: creating cultural heritage objects and sharing our stories about them:
For the web part, we believe that we accomplished this objective with at least 95% degree of satisfaction. Users can create heritages and add posts (stories) related to that cultural heritage. The only thing missing in the web part was the ability to edit one’s own post. For the android part, even though we managed to design the front end for the functionality, we weren’t able to connect the backend to the rest api yet. Hence, we can say the satisfaction is around 85% for android.
* Objective 2: To provide this core functionality in an aesthetically pleasing way:
This objective is mostly about the design of the mockups/front-end rather than the functionality. Therefore, even though we weren’t able to finish all the api connection for android, when we only consider the looks we can say that this objective is met with 90% of satisfaction for both android and web. The android design can be improved with more user-friendly heritage/post view, while the front end of the web application might get better by showing the username next to the logout button. Also, it would be better to put login and signup buttons in the header.
* Objective 3: To allow the users to express their opinions about the shared stories by commenting on them and rating them
Unfortunately, we could not achieve this objective for the android application, since we focused on the web part for the milestone. The rest api for commenting and rating would probably be ready by the end of the week. After that, the android team needs to connect it as soon as possible. For the web part, we achieved this objective with an approximately 90% degree of satisfaction. The parts which are missing right now consist of upvoting/downvoting a comment and editing a comment. However, it wouldn’t take more than a few days to fix these up.

The requirements that have been accomplished during milestone #2 are the following:
* 1.3.1 - Posts shall consist of texts/videos/images or combinations of those.
* 1.3.2 - Each post shall only have one owner.
* 1.3.3 - Each post shall be editable and removable by the owner.
* 1.3.5 - Each post shall be able to be linked to at least one cultural heritage object.
* 1.3.9 - Users shall be able to upvote/downvote posts
* 1.7.1 - Cultural heritage objects shall be unique.
* 1.7.3 - Cultural heritage objects shall contain fields creator, date and place.
* 1.7.4 - Cultural heritage object fields shall be optional and provide support for more than one input.
* 1.7.5 - Cultural heritage objects shall be linked to at least zero posts.


#### What are we behind on?
* Comments cannot be voted for now, but backend functionality is done.
* Android design and heritage/post creation functionalities are behind schedule. We directed our resources towards web rather than mobile.
* At the moment, posts are only linked to a single heritage. We will provide the backend and frontend functionality in time.

#### Tools and technologies
* We have been using the InteliJ as IDE, Java with Spring MVC framework, Hibernate ORM Framework, Tomcat server and Mysql for database, Android Studio for the android application and Amazon EC2 instance for deployment.

#### Execution of plan
* The first thing we did to form a meeting and distribute the tasks between the group members. (You can see the details of the task distribution in the next section).
* After that, all teams begin to work in parallel. Android team was handling the design of the pages, while the web front-end team was working on the web mockups and the web back-end team was implementing the functionality.
* First, the front-end team improved the signup and login page design while the back-end team was working on the password reset feature which we couldn’t do before the first milestone.
* Then, the front-end team began working on the post add/view page, while the back-end team continued to work on password reset while also beginning to implement the basics of post creating/listing logic.
* After a week later, the initial version of post creation (without the file part) was done. Meanwhile, the android team improved the login and signup functionality in the mobile application.
* In the second week, front-end team improved the post creation/viewing mockups while beginning to work on cultural heritage object creation/listing. Meanwhile, the android team detected a bug on the rest api which prevented the mobile application to connect to the database. After having completed the password-reset feature and post upload (with files this time) logic, the back-end team moved to work on api.
* The bug fix and improvement of the rest api took around two days, and after that the android team managed to connect the back-end logic for listing the posts and cultural heritage objects. Thus, the mobile application can show the available data in the server.
* After the bug fix, there were only 4-5 days until the milestone and the back-end team worked on the commenting system followed by the voting system. During this time, both front-end team and android team were working to improve the page layouts/designs of the web application and mobile application, respectively.
* After spending around 3 days to get the system working for the milestone, the last day was spent for the data entrance and deployment.
- You can see our detailed project plan for the future here:
https://drive.google.com/file/d/0B_8qE5vubTpuakZ1Zy1idkItTjg/view

#### Team process management
* Distributing task between each member is important.
* While we are doing it, first we try to choose with respect to our own skills and experience, and we also choose according to our interest in order to learn new things.

Web Frontend: Berk Salmanoğlu, Başak Tuğçe Eskili, Mert Yaşin
Web Backend: Gökcan Çantalı, Göktuğ Erce Gürel, Siray Ocak
Android: Buğrahan Memiş, Doruk Kilitçioğlu, Muhammed Ali Arslanbenzer

Task Distribution
* Berk Salmanoğlu: Login/Signup CSS improvements, Post/Cultural Heritage creation page design.
* Mert Yaşin: Post/Cultural Heritage listing page design and Comment/Vote Addition page layout.
* Başak Tuğçe Eskili: Front-end for reset-password feature.
* Göktuğ Erce Gürel: REST API design for post/cultural heritage addition/listing and the back-end logic of comment addition. Plus, bug fix on REST API when it is necessary.
* Gökcan Çantalı: Back-end implementation of password-reset feature and the back-end logic of post/cultural heritage objects creation/listing. Plus, bug fix on REST API when it is necessary.
* Siray Ocak: Back-end implementation of upvote/downvote. Plus, bug fix on REST API when it is necessary.
* Buğrahan Memiş: Improvement of the android login/signup pages.
* Doruk Kilitçioğlu: The connection between the android back-end and the REST API of the project. Plus, the page design of the cultural heritage listing.
* Muhammed Ali Arslanbenzer: Page design of the post listing.

  * Everyone worked hard for the milestone and successfully accomplished the tasks that they are given.
  * For good communication, we formed a few face-to-face meetings during this three week period. But other than that, we always communicated via whatsapp and facebook for our questions and discussions.

#### Alignment with customer
We kept regularly meeting customer to evaluate requirements. At each meeting, what we have done and what will be done were mentioned. For each parts of distributed tasks, small set of group members have met to complete their own issues. During the second milestone, we preferred to meet face to face and help each other.
Generally we were good at working as a team, stayed in communication. We always have team spirit.

#### Next Milestone
* Milestone #3 –Semantic Search & Recommendation System with Feedback
* Date of Milestone #3: 12/08/2015

* After the second milestone, the system will be able to recommend cultural heritages, posts or users to other users with respect to their interest by checking the user’s preferences/interests and the posts he/she upvoted and the cultural heritages he/she followed. In addition, there will be a searching system where the users can look for the cultural heritages and posts using keywords which will match tags/content of the stories/cultural heritages. Moreover, the search is supposed to work semantically, so if there are no results for the search, the system can recommend semantically related contents.

What we should do for the next milestone
* Researching for a semantic search/tag library which we can use in our project, with the purpose of retrieving the semantically related content of searching keywords.
* Then, we should test the semantic search/tag libraries which we have learned about and decide which one is the best.
* After that, we should begin to integrate it into our project.
* Front-end and back-end teams of the web application can work in parallel for searching system, while the android team can complete what is missing from the second milestone and begin to design the searching system.
* After implementing and testing the searching system, the back-end team should write the rest api for the android team.
* After the android team makes the searching system work and tests it, we can move to the recommendation system.
* Here again, we need some kind of research to determine what kind of a recommendation algorithm we should use. Maybe we can search some simple machine learning algorithms.
* Then, we should decide what to use as a recommendation system, and begin to implement it.
* Again, front-end team and back-end team can work in parallel for the web application while the android team can design the pages of the mobile application.
* After implementing it successfully, we should all test it. If the tests are successful, the back-end team should write the rest api for the recommendation system and android team should connect the back-end to the api.
* After everything is tested, we should populate the production database and get ready for the deployment.