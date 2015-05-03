## Sass: Syntactically Awesome Style Sheets

Watch this video to know why it is cool: https://www.youtube.com/watch?v=wz3kElLbEHE

_Note: this guide is for Ubuntu. For other Unix-like systems, you may need to change some commands accordingly._

### How to install sass?

First, you need to have 'gem' installed:

`$ sudo apt-get install gem`

Second, you need to install `rvm` and `ruby` on `rails`. If you get stuck, watch this video: https://www.youtube.com/watch?v=hiPQynmnsiI

    $ sudo apt-get install curl
    $ \curl -L https://get.rvm.io | bash -s stable
    Reopen the terminal.
    $ source ~/.rvm/scripts/rvm
    $ rvm requirements                   ---> install dependencies

Install ruby:
`$ rvm install ruby`
After this is done, you may want to make sure the shell you are using is a 'login shell'. Right click on terminal -> Profiles -> Profile Preferences -> Titles & C.... -> check the box for login shell.

    $ rvm use ruby --default
    $ rvm rubygems current\
    $ gem install rails

Takes a while. Checks the versions.

    $ ruby -v
    $ rails -v

Install Sass and Compass & Check the version

    $ sudo apt-get install sass
    $ sass -v
    $ gem install compass
    $ compass -v