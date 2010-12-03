Infinity Test provides some cool features and it's possible to setup notifications, rubies, test_framework and much more.

Fun Driven Development :)
--------------------------------------

[[https://github.com/tomas-stefano/infinity_test/raw/master/buzz_images/buzz_lightyear_continencia.gif]]

Photo taken in this <a href='http://www.clipartsegifs.com.br/cliparts_toy_story.php'>site</a>


* Let's go!

.infinity_test File
------------------------

You customize infinity test creating and setting a .infinity_test file your project root or home directory ( ./.infinity_test or ~/.infinity_test )
When project configuration files exists, the project file will override user home configuration file.

### Rubies (w00t!)

The Infinity uses the <b>Awesome</b> <a href="http://rvm.beginrescueend.com/" title='RVM'>RVM</a> to run.

<b>Before anything install the RVM. See <a href="http://rvm.beginrescueend.com/rvm/install/">RVM Installation Instructions</a>.</b>

To run with many rubies just add the following to your .infinity_test file:

     infinity_test do
        use :rubies => %w(1.8.7 ree 1.9.2 jruby)
     end

Then the infinity_test will run all the tests in 1.8.7, ree, 1.9.2 and jruby in <b>Test::Unit</b>.

If you want to run in gemset you can do too :) :

      infinity_test do
         use :rubies => %w(1.8.7@past ree@for_the_win 1.9.2@my_precious jruby@yeah)
      end

Then the infinity_test will run all the tests in 1.8.7@past, ree@for_the_win, 1.9.2@my_precious, jruby@yeah gemsets in <b>Test::Unit</b>.

If you want to set a gemset to all the rubies you can do too :) :

      infinity_test do
         use :rubies => %w(1.8.7 ree 1.9.2), :gemset => 'my_gem_set', :test_framework => :rspec
      end

Then the infinity_test will run all the tests in 1.8.7@my_gem_set, ree@my_gem_set, 1.9.2@my_gem_set with <b>Rspec</b>

#### Note

<b>Please make sure that you have all installed gems that you need in all the rubies that you want.</b>

### Test::Unit

Test Unit is the default test framework for Infinity Test.
If you setup nothing, the Infinity Test will use it.

### Rspec

If you want to use Rspec in just the <b>current</b> ruby, just add the following to your .infinity_test file:

      infinity_test do
         use :test_framework => :rspec
      end

Or if you want to use Rspec with many rubies, just add the following to your .infinity_test file:

      infinity_test do
         use :test_framework => :rspec, :rubies => ['1.8.7', '1.9.2']
      end

Then the infinity_test will run all the specs in 1.8.7 and 1.9.2 in <b>Rspec</b>

#### Note

<b>Make sure that you have Rspec installed in all rubies that you want to use!</b> And the Infinity Test is compatible with Rspec 2.0.0 and Rspec 1.3.0.

### Bacon

InfinityTest support Bacon too - for more information see - http://github.com/chneukirchen/bacon

     infinity_test --bacon --rubies=1.9.2,ree

If you want run with Bacon just add :test_framework => :bacon to .infinity_test file:

     infinity_test do
       use :test_framework => :bacon
     end

### Rails

InfinityTest support Rails now:

     infinity_test --rails

Or in the .infinity_test file:

      infinity_test do
        use :app_framework => :rails
      end

### Rubygems

The default Application is Rubygems. If you setup nothing InfinityTest will use it.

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

* failure   (.png or .gif or .jpg ... etc) when have failure/errors tests

<b>All the images you can see here => <a href="http://github.com/tomas-stefano/infinity_test/tree/master/images/">IMAGES</a></b>

<b>To set the default images, you just only set the notifications framework and Infinity test show you this images AUTOMATIC.<b>

The default images that Infinity Test will show to you:

### Pending

[[https://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/pending.jpg]]

#### Failure
[[https://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/failure.gif]]


#### Success

[[https://github.com/tomas-stefano/infinity_test/raw/master/images/simpson/sucess.jpg]]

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

To see all images that you can use see here: => [[http://github.com/tomas-stefano/infinity_test/tree/master/images]]

Then the infinity_test will show the sucess.png, failure.png and pending.png images in the <a href="http://github.com/tomas-stefano/infinity_test/tree/master/images/mario_bros">mario_bros folder</a>. The images in mario_bros folder are:

##### Sucess

[[https://github.com/tomas-stefano/infinity_test/raw/master/images/mario_bros/sucess.jpg]]

##### Pending

[[https://github.com/tomas-stefano/infinity_test/raw/master/images/mario_bros/pending.jpg]]

##### Failure

[[https://github.com/tomas-stefano/infinity_test/raw/master/images/mario_bros/failure.jpg]]

##### Note

If you want another directory (Your custom images) just add:

    infinity_test do   
      notifications :growl do    
        show_images :mode => :my_dir_images
      end
    end

Or:

    infinity_test do   
      notifications :growl do    
        show_images :mode => 'path/to/my/images/dir/'
      end
    end


If you want setup by hand the images you can too. Just add the following:

     infinity_test do   
       notifications :growl do    
         show_images :sucess => 'path/to/image/sucess.png', :failure => 'path/image/failure.png', :pending => 'another/pending.jpg'
       end
     end

### Callbacks

You can set callbacks in infinity_test.
Supposed you want before the tests run, you want to clear the terminal.

Simple :), add the following to your .infinity_test:

     infinity_test do
        before_run do
          clear :terminal
        end
     end

You can also set after callbacks too:

     infinity_test do
        after_run do
          # some code ...
        end
      end

After version <b>0.2.0</b>, you can do callbacks for each ruby:


     infinity_test do
        before(:each_ruby) do |environment|
            environment.system('rake compile') # will run rake compile in each ruby that you specified
             ... some other code
        end
        after(:each_ruby) do |environment|
           ... some other code
        end
      end

<b>Note</b>: The <b>environment</b> object is a instance of RVM::Environment. The Infinity uses RVM Ruby API.
For more information see the source code your <b>~/.rvm/lib</b> directory.

## Add your own patterns to InfinityTest watch and run!! =]

This example tell to InfinityTest <b>run all the tests when ruby_file.rb is changed</b>
This basic DSL you will put in the <b>infinity_test file</b>:

      heuristics do
        add('^my_dir/ruby_file.rb') do |file|
          run :all => :tests
        end
      end

If you want run only the similar test file you can do too:

      heuristics do
        add('some_file.rb') do |file|
          run :test_for => file
        end
      end

If you want run only the similar test in some dir, you can do too:

      heuristics do
        add('some_file.rb') do |file|
          run :test_for => file, :in_dir => :models
        end
      end

If you want run all tests in a particular dir, you can do too:

      heuristics do
        add('some_file.rb') do |file|
          run :all => :tests, :in_dir => :controllers
        end
      end

You can pass an array of dirs too (w00t!!):

      heuristics do
        add('some_file.rb') do |file|
          run :all => :tests, :in_dir => [:controllers, :models]
        end
      end

Need to support other type that InfinityTest won't do it? Talk to me and let me know that I'll hear you.

## C Ruby Extensions

If you want use with ruby extension you can do with the #heuristics method:

     heuristics do
       add('^ext/*/(*.)\.c') do |file|
          run :all => :tests
       end
     end

An real example you can see here: <a href="https://github.com/tomas-stefano/relation/blob/master/wrappers/ruby/.infinity_test">https://github.com/tomas-stefano/relation/blob/master/wrappers/ruby/.infinity_test</a>

## Bundler

The InfinityTest try to discover If the user have a Gemfile in the project root and
if Gemfile exists InfinityTest will run with "bundle exec #{command}" else will run "command" normally.

Obs.: <b>In any case, you don't want this "magic" just run infinity_test with --skip-bundler flag.
Or write this in .infinity_test file:</b>

      # ~/.infinity_test or ./.infinity_test
         infinity_test do
            skip_bundler!
         end

### Verbose

The Infinity Test don't print the commands(Verbose Mode). To print the command you want to set verbose mode!

      infinity_test do
         use :verbose => true
      end

### Replace the InfinityTest patterns =\

- Possible to setup the lib pattern, test pattern.

      # ~/.infinity_test or ./.infinity_test
         infinity_test do
          replace_patterns  do |application|
             application.test_framework.test_directory_pattern = "^my_unusual_spec_directory/unit/(.*)_spec.rb"
             application.test_framework.test_pattern           = "my_unusual_spec_directory/unit/*_spec.rb"
             application.library_directory_pattern             = '^my_unusual_lib_directory/*/(.*).rb'
           end
         end

OBS.: <b>The #before_env methods is an alias to #replace_patterns method</b>

# That's it!  Feedback or Feature Request?

### Talk to me in github, twitter -> @tomas_stefano , email, linkedin ...

 I hope that you like! :)

