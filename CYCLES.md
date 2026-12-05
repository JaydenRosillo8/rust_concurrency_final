Final Assignment

Step 0:
Before starting this assignment, I still trying to study more about Rust since I am still unfamiliar with a lot of Rust syntax. I also did not fully understand how mutiple threads work together. Figuring out how the program keeps track of the workers and budget points did also kind of confuse me. I have experience creating tests and finding out problems in the code because of the other classes I have taken this semster, but I was just needing to learn how to apply it to Rust.

Step 1:
The problem is asking us to take over a program created by another developer and try and find ways to improve it. We are given 8 workers, 100 budget points, and 1,000 jobs that need to be completed. There are two types of jobs, IO jobs that cost 10 budget points and CPY jobs that cost 35. The main problems reported are that only one worker is running, the budget sometimes goes over 100 points, and jobs stop running when there is a pause between jobs arriving. Our goal is to fix these issues and improve the time it takes to complete all the jobs. 

Step 2: 
Cycle 1
Attempt:
I started by forking the repository and opening it in GitHub. I then ran the original tests to see what were the problems exactly. There were 10 tests that passed, 7 failed, and 1 was ignored.

Consultation: 
I looked at the results of the failed tests to try understanding the problems. Some of the failed tests had to do with the budget and jobs not being completed. I alos noticed that one worker was completing mutiple jobs one at a time.

Implementation:
I was able to figure out some of the issues by running the tests. I am still going through the code to go over it before I make changes.

Cycle 2
Attempt:
I looked through solution.rs to understand why only one worker was running. I noticed the while let loop but did not understand how the lock worked.

Consultation: 
I learned that the lock was preventing other workers from receiving jobs. I needed to release the lock before running the job. 

Implementation: 
I replace the while let loop with a reuglar one and ran the tests again. The workers started to run at the same there were still 7 failed tests though. 

Cycle 3
Attempt:
I looked thorugh the code to understand why the budget was going past 100 and why it was ending early. At first I was kind of confused about how the budget was being counted and what was causing the program to stop early.

Consultation:
I learned that the budget needed to be counted when a job was assigned instead of just when it started. I also learned that an empty queue did not mean all jobs had arrived.

Implementation:
I then moved the budget calculation to on_dispatch. I got 14 passed and 3 failed, and then I changed the condition in should_stop to prevent it from ending early. I ran the tests after and ended up with 17 passed, 0 failed, and 1 ignored.

Cycle 4
Attempt:
I ran the performance test and noticed that our solution was slightly slower than the baseline. I was a bit cconfused about how to improve it and how to create the appropiate tests.

Consultation: 
After doing some research, I understood that the original code only checked the first job in the queue, which led to smaller jobs to wait. I also reviewed the existing tests to better understand how to create my own. I also checked CLINET.md to make sure I could change the order.

Implementation:
I changed the pop function to find the first job that fits the available budget and worker capacity. After running the test again, I got a 1.68% improvement. I then added two tests to check if smaller jobs could be selected first and if jobs would remain waiting when there was not enough budget. I got 19 to pass, 0 failed, and 1 ignored. 

Step 3:
Jaime Carrizales:
I reviewed Jaime's work, and I noticed we had similar approaches to fixing the problems. However, he went a different way when improving the performance. He used something called backfilling, which considers the estimated completion times of jobs. I was a little confused on how this method worked, but I understood that it allows smaller jobs to run without delaying the others. His solution had a 7.82% improvement compared to my 1.68%. This showed me that there are differents ways to go about solving the same issue and that some ways are more efficient. 

Casandra Escobedo:
After going over the work of Casandra, I noticed we also had similar approaches to fixing the original problem, but she improved the performance by separating the jobs into two queues based on cost. I was a bit confused by the method at first, but I got that she was trying to make better use of the avaliable budget. She also tried running longer jobs first but went back to the other method. Her best result was 7.28% which was also higher than mine. This gave me another idea of how to improve performance.

Step 4:
Before the assignment and at the beginning, I was a confused about how the program worked, and I was going to start, but breaking the assignment into different cycles allowed for me to focus on one problem at a time and research different approaches and try to apply them myself. I learned more about how workers run at the same time, the way locks work, and how budget is managed. I also learned how to create my own tests which I struggled with at first. After going over my teammates' work, I realized that there were different ways to improve the performance of the program. Although my percantage wasn't as high, I was still able to fix the problems and improve the performance. I still struggle with Rust, but I feel that I have a way better understanding of how to approach problems and work with existing code.