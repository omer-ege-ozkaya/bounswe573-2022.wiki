| Delivery | URL |
|-|-|
| Final Report | https://github.com/omer-ege-ozkaya/bounswe573-2022/blob/main/deliverables/Swe573%202022%20SpringFinalProjectReport-Omer%20Ege%20Ozkaya.pdf |
| Overview | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#overview
| Software Requirements Specification | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#software-requirements-specification
| Design (Software & Mockups) | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#status-of-the-project
| Status of the Project | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#status-of-the-project
| Status of Deployment | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#status-of-deployment
| System Manual | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#system-manual
| User Manual | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#user-manual
| Test Results | https://github.com/omer-ege-ozkaya/bounswe573-2022/wiki/Final-Deliverables#test-resulst

## Overview
This report is to document the up-to-date status of the project Co-Learn. Co-Learn is a co-learning space which aims to bring people together that are enthusiastic about some topic, which will enhance their learning experience.

The current state of the project includes a hierarchical structure of:
1.	Co-learning Space
2.	Article
3.	Post

Other modules included in the project are:
1.	Search
2.	Authorization
3.	Profile

In its final state, there is no code or design in the working system that is taken from somewhere else, so that I do not have a reference. But I should definitely mention that, I couldn’t have made this far without w3school, mozilla and djangoproject websites, and, of course, stackoverflow. 


## Software Requirements Specification

•	Visitors should be able to browse.

•	Visitors should be able to sign up.

•	Users should be able to browse.

•	Users should be able to sign in.

•	Users should be able to list categories.

•	Users should be able to follow categories.

•	Users should be able to list topic.

•	Users should be able to follow topics.

•	Users should be able to preview courses.

•	Users should be able to enroll courses.

•	Users should be able to post questions.

•	Users should be able to create discussion spaces.

•	Users should be able to edit their posts.

•	Users should be able to edit their profiles.

•	Users should be able to upload videos.

•	Users should be able to upload pictures.

•	Users should be able to rate the contents. 

•	Users should be able to favorite any content.

•	Users should be able to create multiple favorites lists.

•	Users should be able to change the speed of the video content.

•	Users should be able to change the speed of the audio content.

•	Admins should be able to see all the content.

•	Admins should be able to remove any content.

•	Admins should be able to edit any content.

•	Admins should be able to ban any users.

•	Admins should be able to remove any ban.


## Design (Software & Mockups)
### UML
![image](https://user-images.githubusercontent.com/75334593/171162442-cf30ff52-4985-4380-878e-3b435fb13fda.png)

![image](https://user-images.githubusercontent.com/75334593/171162454-45ec02f2-9f2e-43b5-b0aa-74e5e8716c37.png)

I have several pages of hand-written pseudo codes and UML diagrams, which emerged during the development process. However, most of them are unreadable because of my bad handwriting and I do not see any value of them being here. On the other hand, I will include an important one among them, the elementary models of the Co-Learn application. This UML have later been changed slightly: the User model became the Profile model, which has two fields: profile picture and user, which the latter points to the Django’s original “auth.user” model.

![image](https://user-images.githubusercontent.com/75334593/171162486-893386b1-d320-428d-a6d5-956b06053c07.png)

### Mockups
![image](https://user-images.githubusercontent.com/75334593/171162521-1c93a9ef-4377-4b37-82e1-f897e5103730.png)
![image](https://user-images.githubusercontent.com/75334593/171162540-f9aacef8-ec17-482f-a2e4-aa5b53b503e7.png)
![image](https://user-images.githubusercontent.com/75334593/171162553-2cc1b632-7a0e-44ca-b35f-7086141766a8.png)
![image](https://user-images.githubusercontent.com/75334593/171162564-f36565ec-60fc-4d26-9796-1df29e63ffd8.png)

## Status of the Project

•	Visitors should be able to browse. Completed

•	Visitors should be able to sign up. Completed

•	Users should be able to browse. Completed

•	Users should be able to sign in. Completed

•	Users should be able to list categories. Completed

•	Users should be able to follow categories. Completed

•	Users should be able to list topic. Completed

•	Users should be able to follow topics. Cancelled as the structure changed.

•	Users should be able to preview courses. Completed

•	Users should be able to enroll courses.  Cancelled as the structure changed.

•	Users should be able to post questions. Completed

•	Users should be able to create discussion spaces. Completed

•	Users should be able to edit their posts. Completed

•	Users should be able to edit their profiles. Partially

•	Users should be able to upload videos. Incomplete

•	Users should be able to upload pictures. Partially

•	Users should be able to rate the contents. Partially

•	Users should be able to favorite any content. Incomplete

•	Users should be able to create multiple favorites lists. Incomplete

•	Users should be able to change the speed of the video content. Incomplete

•	Users should be able to change the speed of the audio content. Incomplete

•	Admins should be able to see all the content. Completed

•	Admins should be able to remove any content. Completed

•	Admins should be able to edit any content. Completed

•	Admins should be able to ban any users. Incomplete

•	Admins should be able to remove any ban. Incomplete

•	EXTRA (Not in the original requirements): Search Completed

## Status of Deployment
•	Dockerization: Completed

•	URL: Completed

## System Manual
Installation Requirements:
These should be installed on the system:
•	Git
•	Docker
•	Web Browser

Installation instructions with docker:
1.	Open Shell
a.	git clone https://github.com/omer-ege-ozkaya/bounswe573-2022.git
b.	cd co-learn
c.	docker-compose up OR docker compose up
2.	Wait for this line from Shell:
web_1  | Starting development server at http://0.0.0.0:8000/
3.	With your web browser navigate to the server’s URL that has been printed in the Shell in Step 2.

## User Manual

The site is open to everyone to browse.

From the top bar a user can search the topic they are curios about from the top bar, login or sign up if they are not signed in yet.

![image](https://user-images.githubusercontent.com/75334593/171162960-97910f08-296f-4b4a-a726-be5a4db17cf9.png)

After logging in the top bar will indicate the user is signed in. The user then can navigate to their profile page by clicking on their name, or log out by clicking the button.

![image](https://user-images.githubusercontent.com/75334593/171162988-ac3cab42-c713-491a-a548-9e90165a73f1.png)

The user can browse the main page:

![image](https://user-images.githubusercontent.com/75334593/171163020-e303923e-0fbd-47b6-b5eb-99985fb62268.png)

Or create a learning space according to their interest:

![image](https://user-images.githubusercontent.com/75334593/171163068-09fa7522-592f-4bd5-878e-acb55e4ee693.png)

In a learning space a user will see other colearners and articles of the learning space with a preview. There is also always a navigation right under the heading which depicts where the user is.

![image](https://user-images.githubusercontent.com/75334593/171163101-0d2836db-29eb-4a71-bd8e-3f6a4d7020ce.png)

The articles contain posts. 

![image](https://user-images.githubusercontent.com/75334593/171163126-a0032100-2ffc-4553-ad51-7afc163d71c4.png)

If a user would like to add, all that they should do is to click “Write Post!” button.

![image](https://user-images.githubusercontent.com/75334593/171163158-2cf142c9-9b47-4f8a-af29-b339cc0ca6b3.png)

## Test Results

Unit tests have been developed and used in the first days of the development. However, they have been abandoned to speed up the development process in the final days of this delivery. Already present bugs would also disrupt the testing system at the moment of this writing, and would prevent the delivery of the project.