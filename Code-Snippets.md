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



***


**Full Example**

    public class Palindrome
    {
        public static boolean isPalindrome(String s)
        {
            	if(s.length()==0)
		    return false;
		else if(s.length()==1)
		    return true;
		else if(s.length()==2)
		{
		    if(s.charAt(0)==s.charAt(1))
		        return true;
		    else
                        return false;
		}
		else if(s.charAt(0)==s.charAt(s.length()-1))
		    return palindrome(s.substring(1,s.length()-1));
		else
                    return false;
        }

        public static void main(String[] args)
        {
            System.out.println(isPalindrome(args[0]));
        }
    }

    /*
      @ArgSet(1)
      racecar % Comment about argument1

      @ArgSet(2)
      thisisnotapalindrome % Comment about argument1

      @ArgSet(3)
      madam % Comment about argument1

      @ArgSet(4)
      raceCar % Comment about argument1
    */


***