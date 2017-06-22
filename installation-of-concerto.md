# Welcome to the concertoinstall wiki!
## # concerto is a digital signage system
there are different method through which you can install concerto some of them are:
* debian package
* virtual machine
* source installation
## setup requirement
in this test i have used a linux ubuntu 16.04 lts
concerto2 requires a webserver capable of running ruby on rails application 
* a webserver (i have used a apache2 webserver since its simple as possible to configure it)
* A Rack-compatible adapter( Phusion passanger- Apache)
* A Database(i have used mysql)
# 1. installation through debain package
this is one of the quickest setup i have gone through
the full concerto package(concerto-full) will include imagemagick, ruby, Mysql client librie, Apache2 and other required libraries . package are droped in /usr/share/concerto and perform a few post-installation tasks:
