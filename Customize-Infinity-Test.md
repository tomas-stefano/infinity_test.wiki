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

The name conventions for the image files are:
* sucess   (.png or .gif or .jpg ... etc)  when all the tests pass :)
* pending  (.png or .gif or .jpg ... etc)  when have pending tests
* failure   (.png or .gif or .jpg ... etc) when have failure/erros tests

<b>All the images you can see here => <a href="http://github.com/tomas-stefano/infinity_test/tree/master/images/">IMAGES</a></b>

The default images that Infinity Test will show to you:

#### Sucess

[[http://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/sucess.jpg]]

#### Failure
[[http://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/failure.gif]]

#### Changing the images

If you want to display a images in another folder just add the directory name in symbol.

Example:

I want to show images in the Mario Bros folder [[http://github.com/tomas-stefano/infinity_test/tree/master/images/mario_bros/]]
just add following in the .infinity_test file:

    # ˜/.infinity_test or  ./.infinity_test
 
    infinity_test do
       notifications :growl do
          show_images :mode => :mario_bros 
       end
    end

<b>Note: </b> If you want another directory(Your custom images) just add:
   
    notifications :growl do    
      show_images :mode => :my_dir_images
    end

Then the infinity_test will show the sucess.png, failure.png and pending.png images below:

##### Sucess

[[http://github.com/tomas-stefano/infinity_test/raw/master/images/mario_bros/sucess.jpg]]

##### Pending

[[http://github.com/tomas-stefano/infinity_test/raw/master/images/mario_bros/pending.jpg]]

##### Failure

[[http://github.com/tomas-stefano/infinity_test/raw/master/images/mario_bros/failure.jpg]]
