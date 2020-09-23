the swing GUI console or the C class is what we use for user interface, its located inside the helper folder/package.

in this page, you will learn how to use it on its own and how to use it with the game framework.

### how to use the GUI console on its own

create a new java project.

first, make sure you included C.java in your project and imported it to the page you're going to use it in (the file with the main method).

in main put this code:


` 

  C.io.setTitle("im the page title");

  C.io.println("Hello World!");

`

the first line will set the console window title, the second line will print hello world to the console.

now we will demonstrate how to get user input:
add these lines to your code


`

       C.io.print("what is your name?");

       String name = C.io.nextLine();

       C.io.print("your name is "+name);

`


this code will ask you to input your name and then output "your name is (your input)"

and that's it, with this alone you can create a text-based game, all you need is the ability to output text and get user input.

### how to use the GUI console with a menu class in game


