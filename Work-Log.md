---
**May 24 2017**  
&nbsp; &nbsp; &nbsp; &nbsp; 1. Revisited Concepts in C Programming  
&nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;           * Scope of variables - Use of Extern keyword, Local vs Global, Static, Register Variables  
&nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;           * Header files  
&nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;           * Complier directives and C macros  
 &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;          * Pointers    
**References**:   
&nbsp; &nbsp; &nbsp; &nbsp; 1. [Basics of C Programming ](https://www.tutorialspoint.com/cprogramming/cprogramming_tutorial.pdf)

---

**May 25 2017**  
&nbsp; &nbsp; &nbsp; &nbsp;  1. Understood AVR-GCC compilation steps - Compiling, Linking and Object to Hex  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; conversion.  
&nbsp; &nbsp; &nbsp; &nbsp; 2. Looked into how  header files are typically written for micro controllers and in   particular for  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; AVR family.  
&nbsp; &nbsp; &nbsp; &nbsp; 3. Looked up what Unity was and went over how to use Unity with native builds.  
&nbsp; &nbsp; &nbsp; &nbsp; 4. Completed the Experiments given for the FireBird V and verified them by uploading to the  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;FireBird.  
**References**:  
&nbsp; &nbsp; &nbsp; &nbsp; 1. [Compiling and Linking using AVR-GCC](http://www.atmel.com/webdoc/avrlibcreferencemanual/group__demo__project_1demo_project_compile.html)  
&nbsp; &nbsp; &nbsp; &nbsp; 2. [Unity ](http://www.throwtheswitch.org/unity)

---

**May 26 2017**  
&nbsp; &nbsp; &nbsp; &nbsp; 1. Wrote a Program to control the BAR LEDs on the FireBird V and tested the program by  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; uploading it to the robot.   
&nbsp; &nbsp; &nbsp; &nbsp; 2. Downloaded Unity and read about how Unit Tests are to be performed and their      
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; requirements.  
&nbsp; &nbsp; &nbsp; &nbsp; 3. Edited the Headerfile for the Atmega2560 so that its registers were now accessible  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Testing.  
&nbsp; &nbsp; &nbsp; &nbsp; 4. Developed a Unit test for the BAR LED Program and verified the program using Unit  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Testing.  
&nbsp; &nbsp; &nbsp; &nbsp; 5. Went over the Concept of Mocking functions using CMock.  
**References**:  
&nbsp; &nbsp; &nbsp; &nbsp; 1. [Download Unity ](https://github.com/ThrowTheSwitch/Unity)  
&nbsp; &nbsp; &nbsp; &nbsp; 2. [CMock](http://www.throwtheswitch.org/cmock)  
&nbsp; &nbsp; &nbsp; &nbsp; 3. [Concept of Mocking Functions ](http://blogs.grammatech.com/unit-testing-c-programs-with-mock-functions)

---

**May 27 2017**  
&nbsp; &nbsp; &nbsp; &nbsp; 1. Evaluated the Buzzer Beep Program initially by uploading it to the robot.   
&nbsp; &nbsp; &nbsp; &nbsp; 2. The given code possessed a main function containing a while loop. This throws an error and  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; hence the while loop must be detected  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; during the time of testing and removed completely or replaced by a for loop.   
&nbsp; &nbsp; &nbsp; &nbsp; 3. Ran into difficulties while trying to develop the Unit Test since the Embedded C  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; program must be compiled using vanilla GCC and not AVR-GCC. The vanilla GCC could  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; not compile the the delay functions properly.   
&nbsp; &nbsp; &nbsp; &nbsp; 4. Researched about possible solutions for the error and concluded that GCC could not  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; successfully compile certain functions and   
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; they would either have to be redefined or mocked.  

---  

**May 29 2017**  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; 1. Downloaded Cmock and understood the requirements and the procedure to generate  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Mock Functions and installed Ruby 2.4.1  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; 2. Ran into an error due to a missing file while trying to generate Mock delay function to  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; render the Buzzer Program testable.  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; 3. Successfully fixed the the error by replacing the missing file and creating the required  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; directories for Mock function generation.  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; 4. Generated a Unit Test to verify all functions in the Buzzer Program by using the Mock  
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  Delay functions.   
&nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; 5. Accessed the results of the Unit Test and saved the contents into a .csv file.  
**References**:  
&nbsp; &nbsp; &nbsp; &nbsp; 1. [Procedure to Generate Mock Functions](https://github.com/ThrowTheSwitch/CMock/blob/master/docs/CMock_Summary.md)  
&nbsp; &nbsp; &nbsp; &nbsp; 2. [Ruby 2.4.1 Download](https://www.ruby-lang.org/en/news/2017/03/22/ruby-2-4-1-released/)

---

