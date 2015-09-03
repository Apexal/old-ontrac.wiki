### Where is it? ###
**connect.py** is located at _/src/scripts/_

### What does it do? ###
***connect.py*** connects to Moodle and scrapes info for all courses, students, teachers, and advisements and deposits their JSON info in MongoDB.

### How does it do it? ###
First it parses the ***secrets.json*** file located at _/src/secrets.json_ to get your Regis credentials. It then attempts to login to Moodle with those credentials and will quit if the login fails.

If the login succeeds,it will then iterate through a for loop from 1 to whatever number and uses that number as an Moodle ID to check for a item with that ID. For each ID, it requests the Moodle page with that ID and then using lxml it parses the returned HTML so it can be dissected. In the event that the returned page is for a student, it gets the student's Moodle ID, name, advisement, picture, classes, etc. For student, after getting the list of teachers, it attempts to add the student's Mongo ID (not Moodle ID) to the existing course's database entry. Courses are looped through first so they are there when it searches for them when looping through students.