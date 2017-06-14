How to reset the password of your sandbox.


 1-  First of all reset your virtual machine, you can not perform such operations on a running Linux operating system.
    Once your Linux virtual machine is booting up, immediately press “e” while it is on the initial boot screen.

 2- It will display a screen with multiple options, press down error key and bring control on second line i.e. the kernel line. Here press “e” again to edit your Linux virtual machine’s boot parameters.
    Append “single” at the end of kernel line. Hit Enter and it will take you back to the main screen, 
3- Now simply press “b” and your Linux virtual machine will boot into single user mode.
 
There you go, you are into single user mode now, reset passwords or perform whatever system maintenance tasks you want from here.

Now type passwd and enter new password for your sandbox