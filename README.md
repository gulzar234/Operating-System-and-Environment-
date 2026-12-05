# My First Web Server
 
Individual practical assignment: SSH & NGINX
Author: Gulzar
Platform: Ubuntu in VirtualBox
 
## Project description
 
I connected to my Ubuntu virtual machine using SSH, checked that the NGINX web server was running, created a personal website, and tested it in a browser.
 
## What is SSH?
 
SSH (Secure Shell) is a protocol for securely connecting to and managing a remote computer through the terminal. All data sent over SSH, including passwords and commands, is encrypted, so it cannot be easily intercepted.
 
## What is NGINX?
 
NGINX is a web server. It receives requests from web browsers and sends back web pages (HTML files). The website files are stored in `/var/www/html`.
 
## What I did
 
1. Connected to the virtual machine with `ssh localhost` and ran `whoami`, `hostname` and `pwd`.
2. Checked NGINX with `nginx -v` and `sudo systemctl status nginx` (status: active (running)).
3. Created the website in `/var/www/html/index.html`.
4. Tested the website.
 
## How I tested the website
 
- In the terminal: `curl http://localhost` (it returned my HTML code).
- In the browser: opened `http://localhost` in Firefox inside Ubuntu.
 
## Files
 
- `index.html` - my personal website
- Screenshots: SSH connection and commands, NGINX running, website in the browser
 
