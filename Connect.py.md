### Where is it? ###
**connect.py** is located at _/src/scripts/_

### What does it do? ###
***connect.py*** connects to Moodle and scrapes info for all courses, students, teachers, and advisements and deposits their JSON info in MongoDB.

### How does it do it? ###
First it parses the ***secrets.json*** file located at _/src/secrets.json_ to get your Regis credentials. It then attempts to login to Moodle with those credentials and will quit if the login fails.