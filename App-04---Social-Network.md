# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database

## Design
### UML: Use Case Diagram (16 marks)
![Use Case Diagram](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/UseCaseDiagram.PNG)

### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/ClassDiagram.PNG)

## Testing (18 marks)
![screenshot 1](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot1.PNG)
![screenshot 2](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot2.PNG)
![screenshot 3](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot3.PNG)
![screenshot 4](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot4.PNG)
![screenshot 5](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot5.PNG)
![screenshot 6](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot6.PNG)
![screenshot 7](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot7.PNG)
![screenshot 8](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot8.PNG)
![screenshot 9](https://github.com/Akes08/CO453-Console-Apps-15---Akes08/blob/master/ConsoleAppProject/App04/Screenshot9.PNG)

### Black Box Testing
| Test | Expected outcome | pass/fail |
| :----: | :----: | ---- |
| Display menu | Menu is displayed | Passed |
| Post message | Uploaded the message | Passed |
| Post Image | Uploaded the image | Passed |
| Add a comment | Comment added to selected post | Passed |
| Display posts by author | All posts shown from chosen author | Passed |
| Display all posts | All posts displayed | Passed |
| Remove post | Selected post removed | Passed |
| Like post | Selected post liked | Passed |
| Unlike post | Selected post unliked | Passed |
| Quit | application quitted | Passed |

## Evaluation (10 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add a GUI to make it more user friendly
2. A system to add accounts for users can be added
3. A feature to allow the user to upload videos could be added as a lot of other social medias allow this
4. A feature to hide posts could be added where the user could hide the post and and unhide when they want
5. Reporting could be added so that users can't upload offensive images or messages