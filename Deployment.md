> **This page is based on [@osaris](https://github.com/osaris)' [presentation](http://slides.com/osaris/deploiement-applis-web?token=h9B4QkBN).**

# Requirements
* [Ruby should be installed on your machine](https://www.ruby-lang.org/en/documentation/installation/)
* Enabled SSH server authentication
* A source code Git repository

# Capistrano configuration
First, create a Gemfile in your project root:
```
source 'https://rubygems.org'
gem 'capistrano'
```
Then execute the following lines:
```
bundle install
cap install
cap -T
```
A `config` folder has been created. Open `config/deploy.rb` and add your application name and repository URL:
```ruby
set :application, "Soshiki"
set :repo_url, "https://github.com/HE-Arc/Soshiki.git"
```
Then open `config/deploy/production.rb` and add server, user and roles configuration (server base syntax):
```ruby
server "soshiki.srvz-webapp.he-arc.ch", user: "poweruser", roles: %w{app db web}, port: 2248
set :deploy_to, "/var/www/#{fetch(:application)}"
```
# Server configuration
Connect to the server via SSH.
## Python virtual environment
Create a virtual environment:
```
python3.6 -m venv /home/poweruser/www/Soshiki/shared/env/
```
## uWSGI configuration
Open `~/config/uwsgi.ini` and modify it as follow:
```
; Application should exist within a virtualenv.
chdir=/var/www/Soshiki/current/
virtualenv=/var/www/Soshiki/shared/env/
module=Soshiki.wsgi:application
```
## Static and media files localization
Tell nginx where it can find static and media files by adding to `~/config/nginx.conf` the following lines:
```
location /static {
    alias /home/poweruser/www/Soshiki/current/SoshikiProject/static;
}

location /media {
    alias /home/poweruser/www/Soshiki/current/SoshikiProject/media;
}
```
## Restart nginx and uWSGI
Apply changes as follow:
```
sudo sv restart nginx
sudo sv reload uwsgi
```
# Deployment
Execute following line in project root:
```ruby
$ cap production deploy
```