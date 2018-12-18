# **Installation**
### system requirements:
-   PHP >= 7.1
-   OpenSSL PHP Extension
-   PDO PHP Extension
-   JSON PHP Extension
### Installing Luna
in order to install luna all you have to do is copy the files into your root directory, and that's it.
### configuring luna
Luna makes all the configurations in one folder `/config/`
#### configurations
in Luna you can edit:
- `core configurations` in folder `/config/core/`, here you can find Luna and PHP configuration, 
**Warning!** edit the core configurations will effect the whole app, so be aware of your edit consequences before that you actually do it. 
- `libraries configurations` in folder `/config/lib/`
- `Services configurations` in folder `/config/services/`
### Launching Luna
This is the exiting part! to launch Luna you can simply brows to your home url `http://www.example.com/` and the `.htaccess` file will take care of the rest, notice that there is no need for an `index.php` file in the root directory.
the second method is even simpler, open your terminal/cmd and change directory to the Luna root directory, and type `php cli -s`, you can also change the default port value from 8000 by typing `php cli -s:8520` 
**Remember:** the second method will work smoothly if you have installed php, and the port is free.s