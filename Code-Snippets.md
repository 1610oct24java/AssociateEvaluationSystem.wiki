## Solutions

Use the following schema to define command line arguments.
The comment block should be in the solution file for the particular snippet.


    /*
      @ArgSet(1)
      argument1 % Comment about argument1
      argument2 % Comment about argument2
      argument3 % Comment about argument3
      argument4 % Comment about argument4

      @ArgSet(2)
      argument1 % Comment about argument1
      argument2 % Comment about argument2

      @ArgSet(3)
      argument1 % Comment about argument1
      argument2 % Comment about argument2
      argument3 % Comment about argument3
    */


Each @ArgSet(X) defines a test case. For example, if we want to test a Palindrome class, we would use


    java Palindrome argument1 argument2 argument3 argument4


for ArgSet(1), 


    java Palindrome argument1 argument2


for ArgSet(2), and


    java Palindrome argument1 argument2 argument3


for ArgSet(3).