**Coding Standards:**
1. Limiting use of global variables.
2. Header preceding codes for different modules must include:
   * name of the module
   * date on which the module was created
   * author’s name
   * modification history.

   Example:
   /* 
    * module’s name: function
    * module’s definition: what it actually does 
    * created on December 31, 1959 
    * author’s name: Araf Rahman
    * modified by: Masum Bhuiyan on January 19, 2019( and what was modified )
    */ 
3. Naming Conventions for variables:
   * All variable names should be intuitive
   * Collection of variables such that array, list must use plural forms i.e. int[] ages;
   * Local variables must be of small letters
   * Global variables must be started with a capital letter
   * Constants must be all capital letters
4. Must not use coding shortcuts so that may arise difficulties in understanding the code
5. Code must be well documented. Comment about (input, output, error message etc.) every
   function that is complex to  understand.
6. Do not use goto statements
7. Source formatter: java(default)
8. Block size must be spaced by 2 lines and size of one block must not be greater than 10
    Lines and one statement per line
9. The name of the method will be a verb statement i.e. int getUppercase(int arg) { … }
10. Naming format will be camel case i.e int getMinimum(int number1,int number2) { … }
11. Tab size will be 4
12. Font will be courier new

**An example of a standard code is given below(without commenting): **

public class ExampleMinNumber {
    public static void main(String[] args) {
	
        int number1 = 5;
        int number2 = 10;
        int minimumNumber =  giveMinimum(number1, number2);
        System.out.println(minimumNumber);

   }
   
   /*
    * method name: giveMinimum
    * method definition: returns the minimum between two integers 
    * author’s name: Masum Bhuiyan
    * created on: January 15, 2019  
    */
    public static int giveMinimum(int number1, int number2) {
 	return min(number1, number2);
    }
 }



