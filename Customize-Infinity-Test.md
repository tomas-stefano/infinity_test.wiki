Infinity Test provides some cool features and it's possible to setup notifications, rubies, test_framework, cucumber and much more.

.infinity_test File
------------------------

You customize infinity test creating and setting a .infinity_test file your project root or home directory ( ./.infinity_test or ~/.infinity_test )
When project configuration files exists, the project file will override user home configuration file.

### Notifications

#### Growl

If you are developing on a <b>Mac</b>, Growl is a popular desktop notification for OS X.
First Download the Growl <a href="http://growl.info/index.php" title='Growl'>http://growl.info/index.php</a> and install it. Then you must install the growlnotify.

To enable growl just add the following line to your .infinity_test file:

      # ˜/.infinity_test or  ./.infinity_test
      
      infinity_test do
         notifications :growl
      end

#### Lib-Notify

If you are running on Linux and use the Gnome desktop, you need to have libnotify binaries installed and a program named notify-send in your PATH. For most Linux distributions this simply means that you should install the libnotify-bin package:

     sudo apt-get install libnotify-bin

After this just add the following to your .infinity_test file:

       # ˜/.infinity_test or  ./.infinity_test
        
       infinity_test do
          notifications :lib_notify
       end

### Images

The Infinity Test provide some images to show after the test run. 
<b>All the images you can see here => <a href="http://github.com/tomas-stefano/infinity_test/tree/master/images/">IMAGES</a></b>

The default images that Infinity Test will show to you:

#### Sucess

[[http://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/sucess.jpg]]

### Failure
[[http://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/failure.gif]]



