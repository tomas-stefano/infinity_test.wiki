<b>The Infinity Test support only gems (in the next release I'll support Rails and Sinatra apps)</b>

The Infinity test will looks for Patterns.

Test::Unit Patterns
---------------------------

Pattern =>  "test/\*/\*_test.rb"

Then if you have a gem with  <b>some.rb</b> when you change the file, the Infinity Test will look for <b>some_test.rb</b> in the <b>test folder</b>.

Rspec Patterns
----------------------

Pattern => "spec/\*/\*_spec.rb"

Then if you have a gem with  <b>some.rb</b> when you change the file, the Infinity Test will look for <b>some_spec.rb</b> in the <b>spec folder</b>.