updated 
https://www.notion.so/IMCC-26ac7e4499c680ef9a3bd564b3b0d960?source=copy_link

if you have downloaded docker then run and check 

docker --version

docker pull nginx 

docker run --name mynginx -p 8080:80 -d nginx

you can see on  http://localhost:8080


Absolutely — below I’ll give very detailed, exam-ready step-by-step instructions for all 10 questions, using FileZilla for the migration step. Every command includes a clear comment saying what it does, where to run it, and what to expect. I’ll also repeat the exact folder names your question bank requires. (Reference: your question bank). 
Structure for each question
1. Tools to install (Windows & Linux)
2. Create / sample minimal app (so it’s quick to run)
3. Windows setup — exact commands + comments
4. FileZilla transfer steps — exact UI fields + what to click
5. Linux VM setup & run — exact commands + comments
6. Permission/fix steps (if needed)
7. Exact screenshots to take (numbered — put into Google Doc)
Notes before you start:
* Do the Common prerequisites once on both machines (SSH server on VM, FileZilla on Windows, VirtualBox configured). See the common prerequisites box before Question 1.
* On the VM use the path /home/student/<folder_name> exactly. If student user doesn't exist, I show how to create it.
* Use Bridged networking for the VM (or host-only + NAT + port forward). Bridged is simplest: VM and host are on same LAN so you can SFTP directly with FileZilla.
* When I show PowerShell/Command Prompt commands for Windows, you can run them in PowerShell (recommended) or Command Prompt; on Linux run in bash.

Common prerequisites (do once)
On Windows host
1. Install Git for Windows — used to clone sample repos.
2. Install FileZilla Client — https://filezilla-project.org — used for SFTP transfers.
3. Install runtimes you may need (Node, Python, Java, PHP, Ruby) — I list per-question below.
On Linux VM (Ubuntu or Kali) — run these first inside VM
sudo apt update                                # update package lists
sudo apt install -y openssh-server git          # install SSH server + git for transfers and git cloning
sudo systemctl enable --now ssh                 # enable and start SSH so FileZilla can connect
* openssh-server allows SFTP connections from FileZilla.
* Check VM IP (needed for FileZilla):
hostname -I                                    # prints IP addresses for the VM
# or
ip a                                           # shows network interfaces and IP addresses
* If student user is required:
sudo useradd -m student                        # create user 'student' with home directory
sudo passwd student                            # set a password for student (choose one you'll remember)

How to use FileZilla (Windows ? Linux VM) — quick summary
1. Open FileZilla on Windows ? File ? Site Manager ? New Site.
2. Set values:
o Protocol: SFTP - SSH File Transfer Protocol
o Host: <VM_IP> (from hostname -I)
o Port: 22
o Logon Type: Normal
o User: student
o Password: <student_password>
3. Click Connect ? Accept host key prompt.
4. Left pane = Local (Windows). Navigate to the folder (e.g., C:\docker_app_lab1).
5. Right pane = Remote (VM). Navigate to /home/student.
6. Drag folder from left ? right to transfer.
7. After transfer, in VM terminal:
cd /home/student
ls -la                                     # verify files transferred
sudo chown -R student:student docker_app_lab1  # make student owner (adjust name per folder)
chmod -R 755 docker_app_lab1               # set executable/read permissions


Question 1 — Node.js Application
Folder names: Windows C:\docker_app_lab1 ? Linux /home/student/docker_app_lab1
Tools to install
* Windows: Node.js (LTS) (includes node & npm), Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y nodejs npm git
# node binary on some distros is /usr/bin/nodejs; if 'node' missing, install node via NodeSource or use 'nodejs' command
Minimal sample app.js (one-file app)
Create C:\docker_app_lab1\app.js (or clone a tiny repo)
// app.js — simple Node HTTP server
const http = require('http');
const server = http.createServer((req,res)=>{
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Node App Running Successfully!\n');
});
server.listen(3000, ()=>console.log('Server running on http://localhost:3000'));
Run npm init -y if you want package.json (not required for this minimal app).
Windows steps (PowerShell)
# 1) Navigate to project folder
cd C:\docker_app_lab1            # go to the app folder

# 2) (Optional) initialize npm manifest if you use dependencies
npm init -y                      # creates package.json quickly (no questions)

# 3) Run the app
node app.js                      # starts the server on port 3000
# WHAT THIS DOES: starts Node server, output printed in terminal

# 4) Open browser in Windows: http://localhost:3000
# Take screenshot: terminal + browser page
FileZilla transfer (Windows ? VM)
* In FileZilla: connect using VM IP and student credentials.
* Local pane: navigate to C:\docker_app_lab1.
* Remote pane: open /home/student.
* Drag docker_app_lab1 folder (left) ? /home/student (right).
* Watch transfer queue progress — screenshot FileZilla window showing left & right panes.
Linux VM steps (bash)
# 1) Verify files are present
cd /home/student
ls -la docker_app_lab1          # list transferred files

# 2) Fix ownership & permissions (run as sudo once)
sudo chown -R student:student docker_app_lab1   # make 'student' owner
chmod -R 755 docker_app_lab1                    # make files readable/executable

# 3) Run the app inside VM
cd /home/student/docker_app_lab1
node app.js                      # start server in VM; prints "Server running..." in terminal
# WHAT THIS DOES: same Node server as Windows, only now running inside Linux VM

# 4) Open browser in VM: http://localhost:3000  (or from host: http://<VM_IP>:3000 if VM network permits)
# Take screenshots: terminal + VM browser page
Screenshots to include (Question 1)
1. Windows: C:\docker_app_lab1 files listing (File Explorer).
2. Windows: PowerShell showing node app.js running.
3. Windows: Browser http://localhost:3000.
4. FileZilla: transfer window showing folder copied (left & right panes).
5. VM: ls -la /home/student/docker_app_lab1.
6. VM: Terminal showing node app.js running.
7. VM: Browser showing http://localhost:3000 inside VM (or host accessing VM IP).

Question 2 — PHP Application
Folder names: C:\php_app_lab2 ? /home/student/php_app_lab2
Tools to install
* Windows: XAMPP (includes Apache + PHP + phpMyAdmin), Git, FileZilla.
o XAMPP default webroot: C:\xampp\htdocs. But the exam wants your folder at C:\php_app_lab2. Option: keep project in C:\php_app_lab2 and use PHP built-in server.
* Linux (VM):
sudo apt update
sudo apt install -y php apache2 git
Minimal sample index.php
Create C:\php_app_lab2\index.php:
<?php
// index.php — simple PHP page
echo "PHP App Running Successfully!";
?>
Windows steps (run with built-in PHP server)
(If using XAMPP you can instead copy into C:\xampp\htdocs\php_app_lab2 and use Apache)
cd C:\php_app_lab2
# Start PHP built-in server on port 8000 (no XAMPP required)
php -S localhost:8000
# WHAT THIS DOES: PHP's simple built-in web server hosts your PHP files at port 8000
# Open browser: http://localhost:8000
FileZilla transfer
* Local: C:\php_app_lab2
* Remote: /home/student
* Drag folder across.
* After transfer, in VM:
cd /home/student
ls -la php_app_lab2
sudo chown -R student:student php_app_lab2
chmod -R 755 php_app_lab2
Linux steps (run either with PHP built-in or Apache)
Option A — PHP built-in server
cd /home/student/php_app_lab2
php -S 0.0.0.0:8000
# WHAT THIS DOES: starts a PHP dev server bound to all interfaces so host can access via VM IP:8000
Option B — Apache (move files into webroot)
sudo mv /home/student/php_app_lab2 /var/www/html/php_app_lab2
sudo chown -R www-data:www-data /var/www/html/php_app_lab2
# Restart apache
sudo systemctl restart apache2
# Access via browser: http://<VM_IP>/php_app_lab2
Screenshots to include (Question 2)
1. Windows: C:\php_app_lab2 folder with index.php.
2. Windows: Terminal running php -S localhost:8000.
3. Windows: Browser http://localhost:8000.
4. FileZilla transfer pane.
5. VM: ls -la /home/student/php_app_lab2.
6. VM: Terminal running php -S 0.0.0.0:8000.
7. Browser with VM IP: http://<VM_IP>:8000 showing output.

Question 3 — Django Application
Folder names: C:\python_lab3 ? /home/student/python_lab3
Tools to install
* Windows: Python 3, pip, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y python3 python3-pip git
pip3 install django
Minimal sample (quick Django project)
On Windows (PowerShell):
cd C:\
mkdir python_lab3
cd python_lab3
python -m venv venv             # create virtual environment
.\venv\Scripts\activate         # activate venv (Windows)
pip install django
django-admin startproject mysite .
# WHAT THIS DOES: creates a minimal Django project in current folder
python manage.py runserver     # runs Django dev server on default port 8000
FileZilla transfer
* Transfer entire C:\python_lab3 to /home/student.
* After transfer, on VM:
cd /home/student/python_lab3
sudo chown -R student:student .
chmod -R 755 .
Linux VM steps
cd /home/student/python_lab3
python3 -m venv venv            # create venv on Linux (better than using Windows venv)
source venv/bin/activate        # activate venv
pip install -r requirements.txt # if you made requirements file; otherwise pip install django
python manage.py runserver 0.0.0.0:8000
# WHAT THIS DOES: runs Django dev server bound to all interfaces, accessible via VM IP:8000
Screenshots to include (Question 3)
* Windows: folder with manage.py
* Windows: PowerShell showing python manage.py runserver
* Windows: Browser http://localhost:8000
* FileZilla transfer pane
* VM: ls -la /home/student/python_lab3
* VM: Terminal running Django server
* VM/host browser: http://<VM_IP>:8000

Question 4 — Ruby (Rails or Sinatra)
Folder names: C:\ruby_lab5 ? /home/student/ruby_lab5
Tools to install
* Windows: RubyInstaller (includes gem), Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y ruby-full git
sudo gem install sinatra        # if you choose Sinatra (lighter)
Minimal Sinatra app (app.rb)
Create C:\ruby_lab5\app.rb:
# app.rb — simple Sinatra app
require 'sinatra'
get '/' do
  "Sinatra App Running Successfully!"
end
Run with:
cd C:\ruby_lab5
ruby app.rb -o 0.0.0.0 -p 4567   # bind to 0.0.0.0 so VM/host can access via IP
# WHAT THIS DOES: starts Sinatra server on port 4567
FileZilla transfer + VM steps
* Transfer folder to /home/student.
* On VM:
cd /home/student/ruby_lab5
sudo chown -R student:student .
chmod -R 755 .
ruby app.rb -o 0.0.0.0 -p 4567
# WHAT THIS DOES: starts Sinatra app on port 4567 bound to all interfaces
Screenshots to include (Question 4)
* Windows folder C:\ruby_lab5
* Windows terminal running ruby app.rb
* Windows browser http://localhost:4567
* FileZilla transfer
* VM: ls -la /home/student/ruby_lab5
* VM terminal running the app
* Browser http://<VM_IP>:4567

Question 5 — Simple Python Application
Folder names: C:\docker_lab6 ? /home/student/docker_lab6
(This question uses "docker" in folder name per bank but you can run a plain Python app unless they explicitly ask for Docker.)
Tools to install
* Windows: Python 3, pip, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y python3 python3-pip git
Minimal app.py
Create C:\docker_lab6\app.py:
# app.py — simple HTTP using Flask (or plain)
from http.server import SimpleHTTPRequestHandler, HTTPServer
PORT = 8000
class Handler(SimpleHTTPRequestHandler):
    pass
httpd = HTTPServer(('', PORT), Handler)
print("Serving on port", PORT)
httpd.serve_forever()
(This requires no pip packages.)
Windows steps
cd C:\docker_lab6
python app.py                      # starts server on port 8000
# WHAT THIS DOES: Python built-in HTTP server serves files in folder
FileZilla transfer + Linux steps
* Transfer folder.
* On VM:
cd /home/student/docker_lab6
sudo chown -R student:student .
chmod -R 755 .
python3 app.py                     # run server in Linux VM
# WHAT THIS DOES: same server accessible at VM IP:8000
Screenshots (Question 5)
* Windows: folder
* Windows: terminal running app
* Windows: browser http://localhost:8000
* FileZilla transfer
* VM: file listing
* VM: terminal running app
* Browser http://<VM_IP>:8000

Question 6 — Python Flask To-do App
Folder names: C:\python_lab13 ? /home/student/python_lab13
Tools to install
* Windows: Python3, pip, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y python3 python3-pip git
pip3 install flask
Minimal Flask app app.py
# app.py — tiny Flask app
from flask import Flask
app = Flask(__name__)
@app.route('/')
def index():
    return "Flask To-do App (sample) running!"
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)  # bind 0.0.0.0 so accessible via VM IP
Windows steps
cd C:\python_lab13
python -m venv venv
.\venv\Scripts\activate
pip install flask
python app.py                       # runs on port 5000
# WHAT THIS DOES: starts Flask dev server accessible at http://localhost:5000
FileZilla transfer / VM steps
* Transfer files.
* On VM:
cd /home/student/python_lab13
python3 -m venv venv
source venv/bin/activate
pip install flask
python app.py                       # run Flask app in VM
# WHAT THIS DOES: server visible at VM_IP:5000
Screenshots (Question 6)
* Windows venv/Flask install terminal
* Browser http://localhost:5000
* FileZilla transfer
* VM: venv activation + Flask run
* VM browser: http://<VM_IP>:5000

Question 7 — Java Maven Web Project
Folder names: C:\java_lab14 ? /home/student/java_lab14
Tools to install
* Windows: Java JDK (17 recommended), Maven, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y openjdk-17-jdk maven git
Minimal sample (Spring Boot or simple War)
Easiest: create a simple Maven project or download a tiny sample. Example commands on Windows to run a Maven project:
cd C:\java_lab14
mvn clean package                     # builds the project (creates a jar/war)
mvn spring-boot:run                   # if Spring Boot project
# OR run jar:
java -jar target\<your-app>.jar
* mvn clean package compiles and packages the app.
FileZilla transfer / VM steps
* Transfer entire C:\java_lab14 to /home/student.
* On VM:
cd /home/student/java_lab14
sudo chown -R student:student .
mvn clean package                     # build on Linux
java -jar target/<your-app>.jar       # run the produced jar
# WHAT THIS DOES: launches Java app, usually on port 8080
Screenshots (Question 7)
* Windows: mvn clean package output
* Windows: running java -jar or mvn spring-boot:run
* FileZilla transfer
* VM: mvn clean package output
* VM: run jar and browser http://<VM_IP>:8080

Question 8 — Ruby Sinatra microservice
Folder names: C:\ruby_lab15 ? /home/student/ruby_lab15
(See Question 4 — Sinatra steps.)
Tools to install
* Windows: RubyInstaller, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y ruby-full git
sudo gem install sinatra
Minimal app.rb (same as Q4)
require 'sinatra'
get '/' do
  "Sinatra Microservice running!"
end
Windows steps
cd C:\ruby_lab15
ruby app.rb -o 0.0.0.0 -p 4567
# WHAT THIS DOES: starts Sinatra on port 4567
FileZilla transfer / VM steps
* Transfer folder.
* On VM:
cd /home/student/ruby_lab15
ruby app.rb -o 0.0.0.0 -p 4567
Screenshots (Question 8)
* Windows: app folder & run output
* FileZilla transfer
* VM: run output & browser http://<VM_IP>:4567

Question 9 — PHP form submission app
Folder names: C:\php_lab17 ? /home/student/php_lab17
Tools to install
* Windows: XAMPP or PHP CLI, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y php apache2 git
Minimal sample index.php + form submit.php
index.php:
<form method="post" action="submit.php">
  <input name="name" placeholder="Enter name">
  <button type="submit">Submit</button>
</form>
submit.php:
<?php
$name = $_POST['name'] ?? 'anonymous';
echo "Form submitted. Hello, " . htmlspecialchars($name);
?>
Windows steps (use built-in PHP server)
cd C:\php_lab17
php -S localhost:8000
# WHAT THIS DOES: starts dev PHP server serving index.php and submit.php
# Browser: http://localhost:8000
FileZilla transfer / VM steps
* Transfer folder.
* On VM:
cd /home/student/php_lab17
php -S 0.0.0.0:8000
# Browser: http://<VM_IP>:8000 (submit form and show results)
Screenshots (Question 9)
* Windows: index.php and submit.php
* Windows: run server and browser showing form
* FileZilla transfer
* VM: run server and browser showing form submit result

Question 10 — Django Blog or Notes App
Folder names: C:\python_lab18 ? /home/student/python_lab18
(Very similar to Question 3 but slightly more content.)
Tools to install
* Windows: Python 3, pip, Git, FileZilla.
* Linux (VM):
sudo apt update
sudo apt install -y python3 python3-pip git
pip3 install django
Minimal Django blog (create project + a simple app)
On Windows:
cd C:\
mkdir python_lab18
cd python_lab18
python -m venv venv
.\venv\Scripts\activate
pip install django
django-admin startproject blogproject .
python manage.py startapp notes
# create a simple view in notes/views.py and hook it to urls.py
python manage.py runserver
# What this does: starts the Django dev server
FileZilla transfer / VM steps
* Transfer folder.
* On VM:
cd /home/student/python_lab18
python3 -m venv venv
source venv/bin/activate
pip install django
python manage.py runserver 0.0.0.0:8000
# Browser: http://<VM_IP>:8000 shows your Django app
Screenshots (Question 10)
* Windows: project file listing
* Windows: runserver terminal + browser
* FileZilla transfer
* VM: runserver terminal + browser http://<VM_IP>:8000

Extra helpful commands & tips (copy/paste during exam)
* Verify VM IP:
hostname -I
* Quickly show folder contents:
ls -la /home/student/docker_app_lab1
* Ensure SSH is running (so FileZilla can connect):
sudo systemctl status ssh
* If FileZilla connection fails, try adding port-forwarding in VirtualBox NAT: forward host port 2222 ? guest 22, then in FileZilla use host 127.0.0.1 port 2222.
* After transfer, always chown files to student and chmod appropriately:
sudo chown -R student:student /home/student/<folder>
chmod -R 755 /home/student/<folder>

Final checklist you MUST follow during the exam (per question)
1. Setup the app in Windows folder exactly as the question requires (e.g., C:\docker_app_lab1).
2. Run it in Windows — screenshot terminal and screenshot browser.
3. Open FileZilla and connect to VM (SFTP) — screenshot FileZilla showing transfer.
4. After transfer, in VM run ls -la — screenshot listing.
5. Run the app in VM — screenshot terminal and screenshot browser (use VM IP).
6. Put all screenshots in a Google Doc in order and label them.

If you want, I can now:
* Generate a single printable checklist PDF with the exact commands you will run for the question you will pick (I can create it here right away), or
* Provide one ready-to-transfer zip (e.g., minimal Node.js app) you can use for Question 1 so you don’t have to create files — say which question number and I’ll produce the ready-to-use files and exact commands tailored for that question.
Which would you like next?




Repos :

Q1 – Node.js App
https://github.com/vercel/node-hello-world
Q2 – PHP App
https://github.com/azu/php-simple-app
Q3 – Django App
https://github.com/veryacademy/simple-django-example
Q4 – Ruby / Sinatra App
https://github.com/sinatra/sinatra-hello-world
Q5 – Simple Python App
https://github.com/TheAlgorithms/Python/blob/master/hello_world.py
Q6 – Flask To-Do App
https://github.com/gahogg/Flask-Todo-App
Q7 – Java Maven Web App
https://github.com/spring-guides/gs-spring-boot
Q8 – Ruby Sinatra Microservice
https://github.com/sinatra/sinatra/tree/master/examples/hello-world
Q9 – PHP Form Submission App
https://github.com/pradeep-ps/basic-php-form
Q10 – Django Blog / Notes App
https://github.com/sibtc/simple-blog

