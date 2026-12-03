Final Assignment

Step 0:
Before starting this assignment, I still trying to study more about Rust since I am still unfamiliar with a lot of Rust syntax. I also did not fully understand how mutiple threads work together. Figuring out how the program keeps track of the workers and budget points did also kind of confuse me. I have experience creating tests and finding out problems in the code because of the other classes I have taken this semster, but I was just needing to learn how to apply it to Rust.

Step 1:
The problem is asking us to take over a program created by another developer and try and find ways to improve it. We are given 8 workers, 100 budget points, and 1,000 jobs that need to be completed. There are two types of jobs, IO jobs that cost 10 budget points and CPY jobs that cost 35. The main problems reported are that only one worker is running, the budget sometimes goes over 100 points, and jobs stop running when there is a pause between jobs arriving. Our goal is to fix these issues and improve the time it takes to complete all the jobs. 