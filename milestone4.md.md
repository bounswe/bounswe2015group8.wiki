# MILESTONE REPORT 4 #
#### Milestone Name
Project Deadline
#### Date of Milestone
12/22/2015 

#### Objectives of milestone
* To allow our users to maintain a profile page to describe themselves via a
biography and a profile picture
* To let our users express their interested areas, which can be used to
recommend them new cultural heritage objects.
* To provide an extensive searching mechanism for our users such that
they can find posts with specific title, content etc.
* To get a final feedback from our customers before the end of the product.
-
#### Major work associated with the milestone
Web application with the following things done:
* Advanced Search Mechanism is implemented. Users can search posts by their
post date, last edit date, title, content, owner, or any combination of these.
* Double-typed feed is enabled. Users can switch between heritage based feed
and post based feed.
* Profile page with upload picture and add biography features.
* The ability to add interested areas into the system by defining tags in which
the users are interested.
* We enhanced recommendation system where the user’s preferences are
considered.

Android application with the following things done:
* Profile pagewithfollowers/followings, profile pictureuploadanddisplaying.
* MemberFollow/Unfollow
* Basic HeritageFeed is implementedforregisteredusers
Updatedmockupsfor:
* Recommendation system (web)
* Profile page (both web and android)
* Advanced Search (web)
Most of the require ments of the whole project are accomplished except gamification ones.

#### Assessment of milestone
* Objective 1: To allow our users to maintain a profile page to describe themselves
via a biography and a profile picture:
We are happy to say that we accomplished this task with 100% for the web part,
since the user can upload a profile picture, add a biography and even interested
areas. For the android part, this objective is completed with 80% satisfaction
degree as the user cannot add a biography right now, but add profile picture.
* Objective 2:To let our users express their interested areas, which can be used to
recommend them new cultural heritage objects?
Similar to objective 1, this one is also completed with 100% success as the users
can add their interested areas with the help of tags. The tag they want to add
should not be entered into the system before that. For the android part, we
weren’t able to finish this objective as we focused on completing what we were
behind in the mobile part.
* Objective 3:To provide an extensive searching mechanism for our users such that
they can find posts with specific title, content etc:
We implemented an advanced search mechanism for searching among the posts.
The user can search by creation date, edit date, content, title and owner. But the
advanced search option is not available for heritages right now. Therefore, we
can say that we accomplished this task with 90% since applying the same logic
for heritages wouldn’t take much time. For the mobile part, we weren’t able to
finish advanced search. We will have completed it before the final presentation.
* Objective 4:To get a final feedback from our customers before the end of the
product:
We were able to get a good amount of feedback before the final presentation. We
listened to our customers’ opinions and suggestions and will consider them
before presenting the final product. For both the web and android components,
we got some useful feedback.
The requirements that have been accomplished during milestone #4 are the
following:
* 1.4.1 - The system shall provide a search mechanism for searching among the
posts and cultural heritage objects.
* 1.4.2 - The search mechanism shall include search by the tags of the post,
username of the post owner, and fields of cultural heritage objects.
* 1.4.3 - The search mechanism shall make use of semantic searchby allowing
user to enter semantic tags.
* 1.4.4 - The search results shall return cultural heritage objects or posts based
on the user's preference.
* 1.4.5 - When the user searches a query which does not return any results, the
system shall give some related results by using semantic search and
recommendations.
*1.6.1 - The system shall provide a recommendation system.
* 1.6.2 - Users shall be recommended upon liking or rating posts, and upon
searching something that does not return any results.
* 1.6.3 - Recommendations will be based on tags.
* 1.6.4 - Recommendations upon liking or rating posts shall return posts of the
same cultural heritage object that have similar tags. If there are no similar posts,
posts of other cultural heritage objects that have similar tags will be returned.
* 1.6.6 - Recommendations shall include the heritages which a member's
following members follow.
* 1.9.1 - Members shall be able to view a feed after signing into the system.
* 1.9.2 - If the member does not follow any other member and has not
liked/rated/commented on a post, the feed shall consist of the recently most
popular posts/heritages.
* 1.9.3 - If the member does not follow any other member but has
liked/rated/commented on a post, the feed shall include some other posts from
the same cultural heritage object.
* 1.9.4 - If the member follows some other members, the feed shall include their
recent posts/heritages.
#### What are we behind on?
* Web Application:
Advanced Search System should be applied for heritages too
Some gamification elements can be added before the final.
* Androidapplication:
SearchandRecommendationsystemsaredelayedright now.

#### Tools and technologies
* We have been using the InteliJ as IDE, Java with Spring MVC framework,
Hibernate ORM Framework, Tomcat server and Mysql for database, Android
Studio for the android application and Amazon EC2 instance for deployment.
Moreover, Cloudinary is used as the service provider for image/video/audio
upload.

#### Execution of plan
* The first thing we did to form a meeting and distribute the tasks between the
group members. (You can see the details of the task distribution in the next
section).
* Then, every team began to work in parallel and focused on what was missing
from the previous milestone.
* Firstly, front end-team began to work on the profile page implementation,
considering what should be on a profile page.
* Meanwhile, the android team was working with the user feed. But they realized
the API was not ready for such functionality so they requested them from the
back-end team.
* After some of the back-end team completed the API functionality, the android
team began to connect the the android part to the API calls.
* Meanwhile, other back-end members were working on the profile page
implementation back-end logic. By the end of the first week, the profile page was
ready.
* The second week, android team worked on profile page implementation after
completing the feed. They designed the user interface as the back-end team was
preparing the API calls.
* Meanwhile, other members of the back-end team began to work on advanced
search. After a few days, they completed it while the front-end team completed
the design.
* Then, the front-end team improved the design of the recommendation system.
Meanwhile, back-end team worked on to improve the recommendation system
logic.
* By the end of the second week, recommendation system had been improved
and profile page had been implemented in Android.

#### Team process management for this milestone
Once again we have realized the importance of deadlines for individual tasks. We
shouldn’t postpone our tasks until the very last minute. Instead, it is better to finish
early and do more testing.
* Web Frontend: BerkSalmanoğlu, BaşakTuğçe Eskili
* Web Backend: GökcanÇantalı, Göktug ErceGürel, SirayOcak ,MertYasin
* Android: BuğrahanMemiş, DorukKilitçioğlu, Muhammed Ali Arslanbenzer

#### Task Distribution
* BerkSalmanoğlu: revision of pages, advanced search user interface design,
recommendation system design improvement.
* BaşakTuğçe Eskili: revision of pages, front-end design of the profile page.
* GöktuğErceGürel: API calls for the search, recommendation and feed functions.
* GökcanÇantalı: API call for the profile page functionality, back-end logic of
advanced search and upgraded recommendation system.
* MertYaşin: Back-end implementation of following tags. (Interested area)
* SirayOcak: Back-end implementation of profile page.
* DorukKilitçioğlu: Bugfix on media upload and preparing the API input/output
formats.
* Muhammed Ali Arslanbenzer: Design of the feed and profile pages, along with
providing the connections to the API.
* BuğrahanMemiş: Testing the android system.

#### Alignment with customer
We met the customers face-to-face weekly and asked for their opinions. At each
meeting, what we have done and what will be done were mentioned. Moreover,
in the latest milestone, we were able to get a feedback of our most recent system
and we now have an idea of what we will do for the final presentation.

Generally we were good at working as a team, stayed in communication. We
always have team spirit.

#### Next Milestone
There will not be a milestone. More accurately, the next milestone will be the
final demo itself.
* Date of the Final Demo: 01/07/2016
* For the final presentation, our system will be completed. We already have a
working system with most of the requirements done. Only a few things we
should consider will be done before the final demo.

#### What we should do for the final presentation
* We should extend the advanced search mechanism to heritages, too.
* Some gamification elements can be added.
* Unit tests and documentation should be added.
* We should implement the searching system and recommendation system
for Android, too.
* We should prepare a good presentation along with a cool user scenario to
attract our customers in the big end!