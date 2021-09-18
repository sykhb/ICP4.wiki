Welcome to the ICP4 wiki!
In this ICP, there are two tasks to be performed:

# 1. Hover Image
When the user mouse hovers on the image, it should change the empty frame's background with relevant images and text. For example, when the mouse hovered on Image I's first image, it should change the empty frame's contents (both background-image and text), as shown in image II.Code Reference: https://codepen.io/saisrinarne/pen/RwbZdyyNote: We have provided the necessary(HTML and CSS) code. You need to write javascript code.

* For this task, I used the link provided in the ICP paper to obtain the code. When the mouse is moved over the empty frame in the HTML document, an image appears. Insert the images in the empty frames so that we can see how the hover images change as the mouse moves across the frames.
* The images in the empty frames on the webpage are aligned using the style sheet.
* When the mouse moves over the image, the function update changes the empty text frame to the image.
* When the mouse is moved out of the image frame, the function undo is used to return to the text frame.
## Code Snippets:
Below are some of the code snippets of the above task.
![](https://github.com/sykhb/ICP4/blob/main/Documentation/5.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/6.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/7.jpeg)
## Output:
The output of the hover image task is as follows:
![](https://github.com/sykhb/ICP4/blob/main/Documentation/8.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/9.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/12.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/13.jpeg)

# 2. GitHub User Finder
Create an app that makes the call to the GitHub API (https://api.github.com/) and displays the following user's account details when any user searched by user name
•Name of the user
•The ID of the user
•Profilepicture
•Link to the user's account
Note: There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page.

* The GitHub user data are displayed in this task based on the username entered in the search bar. I designed the structure and alignment of the search bar, as well as user details and their profile image, in the HTML file.
* I created a GET request that returns a response based on the username that was provided. The showUser() function is used to display the details of a GitHub user that matches the user name specified in the search field. When the user name specified does not match the GitHub usernames, the function noSuchUser() is run, and a user not found error is displayed.
## Code Snippets:
Below are the screenshots of the code used in the Github user finder task:
![](https://github.com/sykhb/ICP4/blob/main/Documentation/2.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/3.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/4.jpeg)
## Output:
The output of the GitHub user finder task is as follows:
![](https://github.com/sykhb/ICP4/blob/main/Documentation/10.jpeg)
 ![](https://github.com/sykhb/ICP4/blob/main/Documentation/1.jpeg)
![](https://github.com/sykhb/ICP4/blob/main/Documentation/11.jpeg)
 