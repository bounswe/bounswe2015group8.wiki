 # MILESTONE REPORT 3 #

#### Milestone number and Name
* #3 – Semantic Search/Follow-Unfollow System

* Project Name : WeStory

#### Date of Milestone
* 12/08/2015

#### Objectives of milestone
* Let the users identify the cultural heritage objects and posts via semantic
tags, so everyone can benefit from semantic search when they are looking
for a specific context.
* To provide users the means to search a cultural heritage, or search
through user stories, which allows user to find heritages or stories related
to their specific interests.
* To provide users to follow / unfollow cultural heritages they are
interested in.
* To provide users with a landing page, a news feed.

#### Major work associated with the milestone
Web application with the following things done:
* A feed is available upon login or clicking our logo.
* Semantic tagging can be added to posts and heritages
* Semantic search for tags is available (but can be improved)
* It is possible to follow/unfollow other members now.
* A simple recommendation system is completed. (will be enhanced)
* Google Map interface is added for place selection in post/heritage
creation.
 Android application with the following things done:
* Post/Heritage creation is added with media upload support.
* Login and register system revised, design is improved.
* A profile page is created but it will be improved.
 Updated mockups for:
* Whole web project has a different theme. (background colors changed)
* Create/view the post/heritage pages. (updated both android and web)
* Semantic search (web)
* Recommendation system (web)
* Follow/Unfollow system (web)
* Profile page (android)
* Tagging system (both android and web)
Most of the requirements regarding the search/tagging and subscription
system are met. Some, but not all, requirements of recommendation system are
achieved. (The detailed requirement analysis will be done in the assessment part
so we are not going into further details here.)

#### Assessment of milestone
* Objective 1: Let the users identify the cultural heritage objects and posts via
semantic tags, so everyone can benefit from semantic search when they are looking
for a specific context:
For the web part, this is completely done. Users can add multiple tags on a post
or heritage, and they can include the context in parenthesis. another method
could be used instead of parenthesis for the sake of usability, but we believe this
version is alright, so it is 100% accomplished. Yet, in android application, even
though we can see tags, we cannot add more tags right now. But the api is mostly
ready so here the satisfaction degree is around 80%.
* Objective 2: To provide users the means to search a cultural heritage, or search
through user stories, which allows user to find heritages or stories related to their
specific interests:
This is mostly done in the web part since the users can search by tags for both
heritages and posts. However, search by title or owner is not present yet. An
advanced search which contains those will be done soon. Right now, the
satisfaction degree for this objective is 85% (for web). Unfortunately, the search
feature is not present in Android application. It should be done by the next
milestone, right after the api gets ready.
* Objective 3:To provide users to follow / unfollow cultural heritages they are
interested in:
For the web, the users can follow cultural heritages right now, but unfollowing is
not available yet. Still, it is easier to implement unfollowing than it was to
implement following system. So we can say that we achieved this objective by
75% satisfaction degree. Following system in android application has been
started but not finished. Therefore, we can’t say we achieved this objective for
android part.
* Objective 4:To provide users with a landing page, a news feed:
There is a feed available for the web part, and it consists of the heritages which
the user follows and most recently popular ones. Hence, for the web part we can
say that the satisfaction degree here is 95%. The only thing it is missing right
now is that the system does not consider the user’s interested areas since profile
page is not completed yet. For the android part, even though a feed is available, it
is far from being finished. So, the satisfaction degree there is around 30%.

* The requirements that have been accomplished during milestone #3 (not
overall) are the following:
  * 1.2.2.7 - Members shall be able to add semantic tags to cultural heritage
objects.
  * 1.2.2.2 - Members shall be able to edit their posts.
  * 1.3.1 - Posts shall consist of texts/videos/images or combinations of
those.
  * 1.3.3 - Each post shall be editable by the owner.
  * 1.3.7 - Users shall be able to post location info by using Google Maps
interface.
  * 1.3.8 - Users shall be able to add non-location tags by text.
  * 1.4.1 - The system shall provide a search mechanism for searching among
the posts and cultural heritage objects.
  * 1.4.2 - The search mechanism shall include search by the tags of the post,
username of the post owner, and fields of cultural heritage objects. (partly
done, only tags right now)
  * 1.4.3 - The search mechanism shall make use of _semantic search_ by
allowing user to enter semantic tags.
  * 1.4.4 - The search results shall return cultural heritage objects or posts
based on the user's preference
  * 1.5.1 - The system shall provide a subscription system.
  * 1.5.2 - Members shall be able to follow/unfollow other members.
  * 1.6.1 - The system shall provide a recommendation system.
  * 1.6.6 - Recommendations shall include the heritages which a member's
following members follow.
  * 1.7.2 - Cultural heritage objects shall be semantically tagged by the user.
  * 1.7.3 - Cultural heritage objects shall contain fields name, description,
date and place.
  * 1.8.1 - Members shall be able to add semantic tags to the system.
  * 1.8.2 - Members shall be guided to create well defined and mutually
exclusive semantic tags.
During presentation;
* Our scenario for the demo was qualified to show the new additions of our
project. Thus, we were able to get immediate response from the class with
respect to follow/unfollow and search systems. Fortunately we didn’t have any
server problem or crash. We could have invited one or two people to use our
system though, which would be more interactive.
* We were also ready for android demo, even though we didn’t have time enough
to demonstrate all the property that we had improved on android application
until the milestone, we showed that we always tried to proceed concurrently. As
a result, we were glad with the general response. Also, we got some feedbacks
about the recommendation system, people suggested a few things about it, now
we are considering them.

#### What we are behind on?
* Web Application:
 * Profile page implementation has been started but not finished yet.
 * Heritage edit system has not completed yet.
 * Recommendation system for this milestone has been replaced with
follow/unfollow, hence it is not ready yet.
* Android application:
 * There is a tentative profile page but it will need to be fleshed out.
 * Search, follow and newsfeed systems are not finished yet.
 * Tags cannot be added & edited right now.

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
* Firstly, front end-team began to revise all the pages, and changed the theme
colors of the project, while the back-end team was working with the feature of
editing posts, adding tags and looking for an API in order to store the media files.
* Meanwhile, the android team was working with post/heritage upload
functionality. When they realized something was wrong with the API, they
requested from the back-end team to check it.
* After fixing the API, the android team managed to complete the post/heritage
upload functionalities. Meanwhile, the front end team has mostly completed the
revise of the pages and back end team has completed editing post and adding tag
(but without context) functionalities. Moreover, Cloudinary API is found and we
decided to try it. (end of first week)
* The second week, android team worked with commenting system, starting
after the back end team completed the api. Meanwhile, some people in the backend
team was working with api, while others were trying to integrate
Cloudinary into the project and searching system.
* After a few days, the searching system is implemented. Then, the front-end
team worked with the design of the searching system. Meanwhile, the android
team was connecting the commenting view/create functionalities to the rest api
and dealing with page designs.
* By the end of the second week, Cloudinary integration was completed, a simple
searching system in both back-end and front-end was ready for the web project.
Also, tags gained the ability to store a context as well as a text, so semantic
tagging has been implemented. Moreover, android application has the
commenting system working by the end the second week.
* In the last week, the focus was on semantic search and following system. First,
a few days are spent for semantic search for both front-end and back-end. Then,
a few days are spent for following member/heritage system and a simple
recommendation functionality. Since there were more people working in the
back-end for this milestone, we managed to finish most of the required tasks.
* Meanwhile, the front-end team and back-end team together integrated Google
Map API into the project. Then, the front-end team worked on the designs of
searching/subscription system. The front-end team also revised the header of
the project pages.
* The android team worked on displaying tags and feed until the end of the third
week. The tag view implementation is done and the implementation of feed,
search, following is initialized but not finished.
* The last two days were mostly spent for a quick recommendation system and
deployment/testing/bug fixes.

#### Team process management
**Web Frontend:** Berk Salmanoğlu, Başak Tuğçe Eskili
**Web Backend:** Gökcan Çantalı, Göktuğ Erce Gürel, Siray Ocak , Mert Yasin
**Android:** Buğrahan Memiş, Doruk Kilitçioğlu, Muhammed Ali Arslanbenzer

* Task Distribution
*Berk Salmanoğlu:* General revisions of pages, CSS design of searching system,
helping Google Map API integration, design for tag addition/display
*Başak Tuğçe Eskili:* General revisions of pages, design of follow/unfollow system
and the simple recommendation system.
*Göktuğ Erce Gürel:* Cloudinary integration into the project, API for tag
addition/viewing, back-end implementation of following system.
*Gökcan Çantalı:* Back-end implementation of semantic tagging, semantic
searching and feed, bug fix on comment API, helping Google Map API integration.
*Mert Yaşin:* Back-end implementation of following heritages, unfollowing
members and the simple recommendation system.
*Siray Ocak:* Back-end implementation of editing posts, testing the system and
initializing the profile page implementation
Buğrahan Memiş: Improvement of the android login/signup pages and
initializing feed and search design.
*Doruk Kilitçioğlu:* Connecting post/heritage upload to REST API, design
improvements of post pages and displaying tags, model updates when necessary.
*Muhammed Ali Arslanbenzer:* Design of profile page, connecting voting
functionalities to REST API, overall design of commenting page

#### Alignment with customer
We met the customers face-to-face weekly and asked for their opinions. At each
meeting, what we have done and what will be done were mentioned. Also, we
mailed them when we wanted to contact them. Based on the feedback they gave,
we changed some of our action plans. For each parts of distributed tasks, small
set of group members have met to complete their own issues.
Generally we were good at working as a team, stayed in communication. We
always have team spirit.

#### Next Milestone
Milestone #4 –Recommendation along with Testing and Documentation
**Date of Milestone #4 :** 12/22/2015
* After the 4th milestone, our system will be able to recommend cultural heritage,
posts depending on their previous searches or subscriptions. Right now, the
recommendation simple is really simple and it will be enhanced for the next
milestone. Moreover, we plan to improve the semantic searching by applying a
more extensive algorithm. Also, if time allows, we would like to add some
gamification elements into the project before the end.

**What we should do for the next milestone**
* We should complete the profile page implementation and allow the users
to enter their interested area/cultures.
* We should enhance the recommendation algorithm by considering the
preferences and interests of the members.
* The REST API for search/feed/recommendation should be implemented.
* We can extend our searching mechanism by enabling search by title and
search by owner. (An advanced search option can be added)
* We should write documentation for our project, probably using doxygen.
* We should test our system by both using the graphical user interface and
writing unit tests.
* Android pages for searching/recommendation should be implemented.
* We should complete the feature of tag addition in Android application
* If time allows, we can add some gamification elements, which would
make the user enjoy our application more.