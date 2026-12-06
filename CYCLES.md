
# Step 0: Perplexity 
We are given a repo containing a concurrent job manager. The workload model, dispatch interface, recording, and task manager are all already provided. Our objective is to address and fix the issues with the exisiting implementation of the job manager, which lives in `src/solution.rs`. Additionally, we are to add any tests we make into `src/tests.rs`.

In `README.md`, we have some documentation regarding of the current implementation of the job manager, which is helpful as we can already observe some issues regarding the implementation, which will help us later in Step 2.

In `CLIENT.md`, we have client provided spec of the repo, which outlines the purpose structure of the repo, and the purpose of the files within.

# Step 1: Comprehension
Before we begin solving the problems, we need to have an idea of what is wrong with the current implementation. Thankfully, we have some ideas of issues from `README.md`.

1. "Feels like only 1 worker is running"
2. "Budget goes over 100 when lots of jobs show up"
3. "Jobs stop running if theres a quiet pause"

Even without considering any of the tests, or reading through the code of the current implementation, these 3 issues give us some things to think about before starting step 2.

Additionally, the dev of the current job manager implementation states in `README.md' that they chose first come first serve, or FIFO structure for the manager due to 'fairness', and not based on efficiency. Perhaps as we engage with the implementation, we will be able to find a more efficient way to structure the job manager.


# Step 2: Engagement 

## **12/3/26: Initial Engagement**

To begin engaging with the repo, I first installed Rust in the terminal in order to be able to run the tests with the command `cargo test --all-targets`, in order to observe what they will tell us about the 3 complaints from `README.md`. With the information from the tests, we'll be able to have a solid starting point for fixing each of the 3 main issues.

Out of the 18 tests, we could see that 7 of them failed. With this, we can examine the results of each failing test, and them categorize them based on which of the 3 issues they relate to.

1. `bad_policy`

    **Error:**
    
        called Result::unwrap_err() on an Ok value: ()

    The test provides the task manager with invalid scheduling policies in order to verify that it is detecting incorrect behavior.

    **Output:**

        Manager: DISPATCH task  1 Io (20 ms, cost 60) | slots 1/8, budget 0/100
    
        Manager: DISPATCH task  2 Io (20 ms, cost 60) | slots 2/8, budget 0/100

    From the output, we can see that the task manager dispatches 2 jobs of cost 60, for a combined cost of 120, despite this, the manager reports that 0 budget is alloted for either job.

    This shows us that the task manager is failing to detect an invalid scheduling decision, as the resources are being accounted for incorrectly. This demonstrates a budget reservation bug, which was described in issue 2.


2. `budget_wait`

    **Error:** 

        assertion `left == right` failed
         left: None
        right: Some(Timeout)
    
    The manager submits 3 jobs with the costs shown below.

    **Output:**

        Manager: DISPATCH task  1 Io (20 ms, cost 60) | slots 1/8, budget 0/100
        Manager: DISPATCH task  2 Io (20 ms, cost 60) | slots 2/8, budget 0/100
        Manager: DISPATCH task  3 Io (20 ms, cost 10) | slots 3/8, budget 0/100
    
    From the output we can see that the manager submits 3 jobs with costs 60, 60, and 10 units respectively.

    After dispatching task 1, the manager should only have 40 budget units remaining.

    However, instead of waiting for task 1 to finish, the manager immediately dispatches all three tasks for a combined budget of 130; 30 units over the allotted budget.

    This demonstrates the current task manager implementation not properly enforcing resource contraints, and not waiting for resources to become available. These behaviors further enforce what was described in issue 2.

3. `gap`

    **Error:**

            left: Some(Disconnected)
        right: Some(Timeout)
    
    Looking at the two results, `Disconnect` signifies that the sending side of the channel has closed, while `Timeout` signifies that the channel is still open, but there are no jobs available.

    The test expects the task manager to remain active during a temporary period with no jobs. However, instead of remaining active, the task manager terminates, and disconnects the channel, which clearly demonstrates the behavior described in issue 3.

4. `cpu_budget_limits_expensive_tasks`

    **Error:**

        assertion failed: result.counters.peak_workers <= 2
    
    The test submits 7 jobs, with each job costing 35 units. Dividing the budget of 100 units by the cost of each of the jobs, we get roughly 2, which is the maximum number of jobs that can be reserved at the same time.

    Despite this, the task manager dispatches all 7 of the 35 cost jobs at once, representing 245 units of committed resource demand, which is not reflected by the recorded budget. We are able to observe these behaviors by looking at the test output.

    **Output:**

        [0 ms] Producer: ARRIVE task  1 Io
        [0 ms] Producer: ARRIVE task  2 Io
        [0 ms] Producer: ARRIVE task  3 Io
        [0 ms] Producer: ARRIVE task  4 Io
        [0 ms] Manager: DISPATCH task  1 Io (20 ms, cost 35) | slots 1/8, budget 0/100
        [0 ms] Producer: ARRIVE task  5 Io
        [0 ms] Producer: ARRIVE task  6 Io
        [0 ms] Producer: ARRIVE task  7 Io
        [0 ms] Producer: DONE
        [0 ms] Manager: DISPATCH task  2 Io (20 ms, cost 35) | slots 2/8, budget 0/100
        [0 ms] Manager: DISPATCH task  3 Io (20 ms, cost 35) | slots 3/8, budget 0/100
        [0 ms] Manager: DISPATCH task  4 Io (20 ms, cost 35) | slots 4/8, budget 0/100
        [0 ms] Manager: DISPATCH task  5 Io (20 ms, cost 35) | slots 5/8, budget 0/100
        [0 ms] Manager: DISPATCH task  6 Io (20 ms, cost 35) | slots 6/8, budget 0/100
        [0 ms] Manager: DISPATCH task  7 Io (20 ms, cost 35) | slots 7/8, budget 0/100
        [0 ms] Worker 2: START task  1 Io
        [20 ms] Worker 2: END task  1 | slots 6/8, budget 0/100
        [20 ms] Worker 2: START task  2 Io
        [40 ms] Worker 2: END task  2 | slots 5/8, budget 0/100
        [40 ms] Worker 1: START task  3 Io
        [60 ms] Worker 1: END task  3 | slots 4/8, budget 0/100
        [60 ms] Worker 1: START task  4 Io
        [80 ms] Worker 1: END task  4 | slots 3/8, budget 0/100
        [80 ms] Worker 6: START task  5 Io
        [100 ms] Monitor: pending 0, assigned 2, running 1, budget 35, completed 4
        [100 ms] Worker 6: END task  5 | slots 2/8, budget 0/100
        [100 ms] Worker 6: START task  6 Io
        [120 ms] Worker 6: END task  6 | slots 1/8, budget 0/100
        [120 ms] Worker 6: START task  7 Io
        [140 ms] Worker 6: END task  7 | slots 0/8, budget 0/100
        [140 ms] Monitor: pending 0, assigned 0, running 0, budget 0, completed 7
    
    From the output, we can see that despite the 8 workers, only one worker is executing a job at any given time. Although workers 1, 2, and 6 are involved in executing the jobs, their execution intervals dont overlap, and all 7 jobs are executed sequentially, taking a total of 140 ms. With this, we are able to observe the worker thread and budget reservation issues described in issues 1 and 2 respectively.

5. `producer_follows_a_scheduled_arrival_time`

    **Error:**

        index out of bounds: the len is 1 but the index is 1
    
    The test attempts to access a second task record, however, only one exists

    **Output:**

        [0 ms] Producer: ARRIVE task  1 Io
        [0 ms] Manager: DISPATCH task  1 Io (20 ms, cost 10) | slots 1/8, budget 0/100
        [0 ms] Worker 3: START task  1 Io
        [20 ms] Worker 3: END task  1 | slots 0/8, budget 0/100
        [20 ms] Monitor: pending 0, assigned 0, running 0, budget 0, completed 1
    
    From the output, we can see that the first task takes 20 ms to complete, after which the system stops. Though the error invokes an indexing issue, we know this is not really the cause, as we are not to edit the indexing of the test, or the producers arrival schedule. Instead, we must correct issues with the task managers termination conditions.

6. `workers_accept_tasks_when_arrivals_are_slower_than_processing`

    **Error:**

        assertion `left == right` failed
            left: 1
        right: 3
    
    This test expects 3 completed job, however, only 1 is completed.

    **Output:**

        [0 ms] Producer: ARRIVE task  1 Io
        [0 ms] Manager: DISPATCH task  1 Io (20 ms, cost 10) | slots 1/8, budget 0/100
        [0 ms] Worker 2: START task  1 Io
        [20 ms] Worker 2: END task  1 | slots 0/8, budget 0/100
        [20 ms] Monitor: pending 0, assigned 0, running 0, budget 0, completed 1
    
    This error occurs when the time between job arrivals is longer than the time required for a job to be executed. This demonstrates how the current system cannot reliably handle intermittent workloads, which is part of what is described in issue 3.

7. `wake`

    **Error:**

        called `Result::unwrap()` on an `Err` value: Timeout
    
    The purpose of this test is to verify that a newly arriving job can wake the manager when an already existing job can't fit within the remaining budget.

    **Output:**

        [0 ms] Producer: ARRIVE task  1 Io
        [0 ms] Producer: ARRIVE task  2 Io
        [0 ms] Manager: DISPATCH task  1 Io (20 ms, cost 60) | slots 1/8, budget 0/100
        [0 ms] Manager: DISPATCH task  2 Io (20 ms, cost 60) | slots 2/8, budget 0/100
    
    From our output, we can see that two 60 unit jobs are immediately disaptched, instead of the 2nd job waiting until there is enough budget for it to be dispatched. 

    The test times out waiting for a signal indicating that the manager encounters a blocked job, demonstrating that the managers wake up mechanism may not be the issue, and that the incorrect budget accounting is what prevents the job manager from entering the waiting state being tested here.

**What have we gathered?**

From examining all of the failing tests, we are able to see how several of the failures are a result of the same 3 underlying described in `README.md`. The current system is doing things like dispatching jobs without preoperly reserving budget, failing to reject certain invalid scheduling, and terminating prematurely when dealing with intemittent workloads. Additionally, from the `cpu_budget_limits_expensive_tasks` test, we observed how only one worker is executing a job at any given time, despite 7 more worker threads being available for work to be done concurrently.

Another important observation to make is that even though we've observed worker threads not executing jobs concurrently, the other 10 tests are passing, indicating the need for additional regression testing to verify concurrent execution of our jobs, which would in turn verify that our passing tests are indicating our job manager behaving correctly.

Based on these observations, my current approach will be to prioritize correcting the following:

- **resource reservation,** 
- **manager termination**
- **worker thread synchronization,**

before attempting to optimize the current scheduling algorithm.

## **12/4/26: Budget Reservation**

### **Attempt**

Looking in at the manager implementation in `solution.rs`, the 3 functions that deal with budegt reservation are:

- `on_dispatch`, 
- `on_start`
- `free_cap`


Looking at `on_dispatch` and its associated comments, we can see that when a job is dispatched, the number of reserved worker threads is incremented by 1. However, the budget required for the job isn't reserved until the job is actually running, seen in the `on_start` function.

This means that during the time period between a job being dispatched and the job being executed, the manager isn't aware of the budget comitted to the disaptched job, explaining the behavior observed in tests such as `budget_wait` and `cpu_budget_limits_expensive_tasks`, where multiple jobs with their combined costs exceeding the budget were dispatched.

With this, my first thought is to move the budget reservation logic from `on_start` to `on_dispatch`, so the worker and budget can be reserved at the same time. Here, I got stuck on how the various functions defined throughout the different files of the repo were being specifically utilized. Seeing that the two functions utilize `struct Counters` and `impl Task` which are inherited from `recording.rs` and `workload.rs` respectively, I read through both files to better understand how their components are utilized in `on_start` and `on_dispatch`.

### **Consultation**

After consultation with tools such as ChatGPT, I was able to soldify my current assessment of the issues we're facing in regards to budget reservation. Reserving budget only when a worker begins executing a job creates a 'race condition' between the managers job dispatching, and the workers beginning to execute the jobs.

Additionally, looking at `free_cap`, we can see how though `min(100)` prevents the budget from going negative, it is redundant in addressing the actual causes of the invalid budget reservation, so we can remove it.

### **Implementation**

After implementing the budget reservation changes, we can observe that now we only have 3 failures, as the 4 tests `bad_policy`, `wake`, `budget_wait`, and `cpu_budget_limits_expensive_tasks` are now passing, 

With this, there are only 3 remaining failing tests, which are:

- `gap`
- `producer_follows_a_scheduled_arrival_time`
- `workers_accept_tasks_when_arrivals_are_slower_than_processing`

From our earlier test analysis, we know that these tests were failing as a result of our job manager terminating prematurely when there happened to be pauses between the jobs being received.

## **12/4/26: Manager Termination**

### **Attempt**

Now that the issues regarding budget reservation have been addressed, we can focus on the remaining 3 failing tests, all of which are related to the job manager terminating prematurely.

Looking at `should_stop` in `solution.rs`, we can see that the function determines whether the job manager should terminate based on 3 conditions:

- **e:** Whether the waiting queue is empty
- **z:** Whether the producer is done submitting jobs
- **d:** Whether all jobs that have arrived have been completed

From the boolean expression being returned, we can see that the manager is able to terminate when nothing is waiting **AND** all currently arrived jobs are completed, even if the producer isn't done submitting jobs.

This explains the behavior observed in the `gap`, `producer_follows_a_scheduled_arrival_time`, and `workers_accept_tasks_when_arrivals_are_slower_than_processing` tests.

My initial approach is to simply remove the condition regarding the number of completed and arrived jobs, and only allow the manager to terminate when the waiting queue **AND** the producer is done submitting jobs.

### **Consultation**

After consultation, I was able to confirm that the current implementation does not distinguish between a temporary pause in job arrivals and the producer actually being done submitting jobs.

For example, if the first job finishes executing before the second job arrives, both `c.completed` and `c.arrived` will be equal to **1**, causing **d** to evaluate to true, allowing the manager to terminate prematurely.

### **Implementation**

For my implementation, I simplified the function by changing the termination condition to only consider whether the waiting queue is empty **AND** the producer is done submitting jobs.

With this, temporary pauses between job arrivals no longer cause the manager to terminate prematurely, causing the remaining 3 tests to pass.

## **12/4/26: Worker Thread Synchronization**

Now, having fixed the budget reservation and manager termination issues, all 17 of the acceptance tests are passing. However, as observed in the `cpu_budget_limits_expensive_tasks` test and metioned in the first issue in `README.md`, our jobs are executing sequentially instead of concurrently.

### **Attempt**

Looking at the `run_worker` function, we can see that it is responsible for receiving jobs, executing them, and recording their results.

Looking specifically at the condition of the `while let loop`, we can see that the worker acquires a lock on the receiver in order to receive a job.

My initial thought is that the issue may be related to how long the mutex remains locked, especially considering how the comment mentions that the lock is "only held for like a nanosecond". If the lock is being held throughout the execution of the job, the remaining workers will be unable to receive jobs until the current worker finishes executing its job, which would explain why we observe sequential execution of our jobs in the output of the `cpu_budget_limits_expensive_tasks` test.

### **Consultation**

After consultation regarding the behavior of mutexes within a `while let loop` in Rust, I learned that the mutex guard created within the condition does in fact remain active throughout the body of the loop.

This means that the receiver remains locked not only while a worker is receiving a job, but also while the worker is executing the job. With this, the other workers are unable to receive jobs concurrently.

The proposed solution is to separate the reception of a job from its execution by explicitly limiting the scope of the mutex guard.

### **Implementation**

For my implementation, I will replace the while let loop with a regular loop, receiving the job within a separate scope. Once the job has been received, the mutex guard will go out of scope, releasing the lock before the worker begins executing its job. With this, other workers should be able to receive and execute jobs while previously dispatched jobs are still being executed.

Observing the output of `cpu_budget_limits_expensive_tasks` with this implementation:

        [0 ms] Producer: ARRIVE task  1 Io
        [0 ms] Producer: ARRIVE task  2 Io
        [0 ms] Producer: ARRIVE task  3 Io
        [0 ms] Producer: ARRIVE task  4 Io
        [0 ms] Producer: ARRIVE task  5 Io
        [0 ms] Producer: ARRIVE task  6 Io
        [0 ms] Producer: ARRIVE task  7 Io
        [0 ms] Producer: DONE
        [0 ms] Manager: DISPATCH task  1 Io (20 ms, cost 35) | slots 1/8, budget 35/100
        [0 ms] Manager: DISPATCH task  2 Io (20 ms, cost 35) | slots 2/8, budget 70/100
        [0 ms] Manager: WAIT | 5 waiting, 6 free slots, 30 free budget
        [1 ms] Worker 1: START task  1 Io
        [1 ms] Worker 3: START task  2 Io
        [21 ms] Worker 1: END task  1 | slots 1/8, budget 35/100
        [21 ms] Manager: DISPATCH task  3 Io (20 ms, cost 35) | slots 2/8, budget 70/100
        [21 ms] Worker 4: START task  3 Io
        [22 ms] Worker 3: END task  2 | slots 1/8, budget 35/100
        [22 ms] Manager: DISPATCH task  4 Io (20 ms, cost 35) | slots 2/8, budget 70/100
        [22 ms] Manager: WAIT | 3 waiting, 6 free slots, 30 free budget
        [22 ms] Worker 2: START task  4 Io
        [41 ms] Worker 4: END task  3 | slots 1/8, budget 35/100
        [41 ms] Manager: DISPATCH task  5 Io (20 ms, cost 35) | slots 2/8, budget 70/100
        [41 ms] Worker 5: START task  5 Io
        [42 ms] Worker 2: END task  4 | slots 1/8, budget 35/100
        [43 ms] Manager: DISPATCH task  6 Io (20 ms, cost 35) | slots 2/8, budget 70/100
        [43 ms] Manager: WAIT | 1 waiting, 6 free slots, 30 free budget
        [43 ms] Worker 2: START task  6 Io
        [62 ms] Worker 5: END task  5 | slots 1/8, budget 35/100
        [62 ms] Manager: DISPATCH task  7 Io (20 ms, cost 35) | slots 2/8, budget 70/100
        [62 ms] Worker 7: START task  7 Io
        [63 ms] Worker 2: END task  6 | slots 1/8, budget 35/100
        [82 ms] Worker 7: END task  7 | slots 0/8, budget 0/100
        [82 ms] Monitor: pending 0, assigned 0, running 0, budget 0, completed 7

Compared to the original output, which took 140 ms to complete all 7 jobs, properly releasing the mutex lock allows our jobs to execute concurrently, reducing the total completion time to 82 ms. This represents a reduction of 58 ms, or approximately 41.43% of the original completion time. Additionally, we can observe that multiple workers are now executing jobs simultaneously while still respecting the available budget of 100 units. With this, we have addressed the third remaining issue described in `README.md`.


## **12/5/26: Concurrency Regression Testing**

### **Attempt**

At this point, we have addressed and fixed all 3 of our main issues:

- **resource reservation,** 
- **manager termination**
- **worker thread synchronization**

However, one thing we are missing is explicit regression testing for concurrency, as despite the worker synchronization issue being present, none of the acceptance tests explicitly failed as a result of jobs being executed sequentially.

My intial approach is to add a test, `concurrent_execution`, to `src/tests.rs`, which will test for overlap with between two executing jobs. If the execution intervals of the jobs overlap, then we'll be able to confirm that they aren't executing sequentially. Though I was stuck a bit while creating the test from scratch, looking at the stucture of the other tests gave me some help.

### **Consultation**

After consultation, we can utilize the recorded starting and finishing times of each job to determine whether they overlap, which makes more sense than relying on the total completetion time of the workload, as execution times can vary by hardware.

### **Implementation**

For my implementation, I first renamed the test to `workers_concurrently_execute_tasks` to better match the naming convention of the other tests. The test submits 4 simultaneous jobs, each with a cost of 10 units and duration of 100 ms. Then, the test compares the execution intervals of the completed jobs in order to determine whether at least 2 different workers were concurrently executing jobs.

**Test output:**

    [0 ms] Producer: ARRIVE task  1 Io
    [0 ms] Producer: ARRIVE task  2 Io
    [0 ms] Manager: DISPATCH task  1 Io (100 ms, cost 10) | slots 1/8, budget 10/100
    [0 ms] Manager: DISPATCH task  2 Io (100 ms, cost 10) | slots 2/8, budget 20/100
    [0 ms] Producer: ARRIVE task  3 Io
    [0 ms] Producer: ARRIVE task  4 Io
    [0 ms] Producer: DONE
    [0 ms] Manager: DISPATCH task  3 Io (100 ms, cost 10) | slots 3/8, budget 30/100
    [1 ms] Manager: DISPATCH task  4 Io (100 ms, cost 10) | slots 4/8, budget 40/100
    [1 ms] Worker 3: START task  4 Io
    [1 ms] Worker 2: START task  2 Io
    [2 ms] Worker 4: START task  3 Io
    [5 ms] Worker 1: START task  1 Io
    [101 ms] Worker 2: END task  2 | slots 3/8, budget 30/100
    [101 ms] Monitor: pending 0, assigned 0, running 3, budget 30, completed 1
    [102 ms] Worker 3: END task  4 | slots 2/8, budget 20/100
    [102 ms] Worker 4: END task  3 | slots 1/8, budget 10/100
    [105 ms] Worker 1: END task  1 | slots 0/8, budget 0/100
    [105 ms] Monitor: pending 0, assigned 0, running 0, budget 0, completed 4

From the test output, we can observe that all 4 workers begin executing their respective jobs within the first 5 ms, with all 4 jobs being completed within 105 ms. Additionally, as mentioned, the overlapping execution intervals demonstrate that our workers are in fact executing jobs concurrently. With this regression test, we'll be able to see whether or not additional changes to the manager adversely affect worker thread synchronization.

## **12/5/26: Performance Evaluation Checkpoint**

Having implemented fixes for our 3 main issues, now is a good time to run the benchmark `cargo test --release compare_solution_with_baseline -- --ignored --nocapture`, which compares our policy implementation with `Baseline` on the same generated jobs and arrival times. 

We will compare the results with the policy from the previous implementation of `solution.rs`, before we made any changes, to compare how much faster our new completion time is.

After this, we will see whether or not adjusting `Policy` can further speed up our completion time.

**Old Benchmark**

    Same 1000 jobs | baseline 225.131 s | solution 299.499 s | time saved -33.03%

**New Benchmark**

    Same 1000 jobs | baseline 38.393 s | solution 38.369 s | time saved +0.06%

Comparing the results of our old and new benchmarks, we can observe that the completion time of our `Solution` decreased from 299.499 seconds to 38.369 seconds, representing an observed reduction of approximately 87.19%.

However, one interesting observation is that the completion time of `Baseline` also decreased significantly, despite us not making any direct changes to its scheduling policy.

Looking further into `engine.rs`, we can see that both `Baseline` and `Solution` utilize the same underlying job execution mechanism, which calls functions defined in `solution.rs`, such as `on_dispatch`, `on_start`, `should_stop`, `free_cap`, and `run_worker`, explaining why our fixed improve the performance of `Baseline`.

Additionally, we can observe that our current Solution performs almost identically to Baseline, with only a 0.06% reduction in completion time. With this, our next objective is to determine whether we can further reduce the completion time of our Solution by improving the scheduling algorithm.

## **12/5/26: Scheduling Optimization**

### **Attempt**

Looking at the implementation of Policy in solution.rs, we can see that the 3 functions associated with our scheduling algorithm are:

- `push`
- `pop`
- `len`

Looking at `pop`, we can see that the current implementation only considers the first job in the waiting queue. If the first job cannot fit within the available resources, the function returns None, regardless of whether other jobs in the queue could fit.

For example, if we have 30 available budget units and the first job in our queue requires 35 units, our manager will wait, even if there are several jobs behind it that only require 10 units each.

With this, my initial approach is to modify pop so that instead of exclusively considering the first job, it can search through the waiting queue for a job that fits within the available resources.

### **Consultation**

After consultation, I learned that the behavior observed in our current FIFO implementation is referred to as 'head-of-line blocking'.

One potential solution is to implement something called a First Fit scheduling algorithm, which searches through the waiting queue and selects the first job that satisfies the available resource constraints.

However, this would in turn increase the worst-case time complexity of `pop` from `O(1)` to `O(n)`, though it could improve our overall completion time by allowing the manager to the budget and workers that are available.

Another potential disadvantage of this implementation is that more expensive jobs could repeatedly be bypassed by cheaper jobs, introducing a fairness issue that was not present in our original FIFO implementation. For the sake of time, I will implement First Fit, which should speed up our completion time.

### **Implementation**

Looking at the new implementation, I utilize iter() and position() to search through our waiting queue for the first job that fits within the available resources. If an eligible job is found, I will utilize remove() to remove and return the job at its respective index.

Running `cargo test --all-targets`, we can see the chnages did not adversly affect any previous changes:

    test result: ok. 18 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 0.61s

Running `cargo test --release compare_solution_with_baseline -- --ignored --nocapture`, looking at the results:

    Same 1000 jobs | baseline 39.515 s | solution 39.735 s | time saved -0.56%

Seeing how the results were very similar, I ran the test two more times and recorded the result:

    Same 1000 jobs | baseline 40.016 s | solution 38.471 s | time saved +3.86%

    Same 1000 jobs | baseline 39.183 s | solution 41.349 s | time saved -5.53%


Looking at the 3 test results, we can see how First Fit doesn't improve our average completion time, in fact, it is slightly slower. Across the 3 benchmarks, `Baseline` had an average completion time of 39.571 seconds, while our `Solution` had an average completion time of 39.852 seconds, making First Fit approximately 0.71% slower on average.

With this, I decided to revert `Policy` to its original implementation, which would largely conclude our engagement with `solution.rs`.

# Step 3: Discourse

## **Peer 1: Danny McClain**

Comparing my approach to Danny's, I could see that we had a very similar approach to solving the 3 main issues, and also solved them in the same order, starting with budget reservation, then early manager termination, and finishing with worker thread synchronization.

### **What we did different?**

One of the main differences between our implementations was how we approached our regression testing. While my test submits 4 simultaneous jobs and checks whether the execution intervals of at least 2 different workers overlap, Danny's test submits 8 simultaneous jobs and compares the latest starting time with the earliest finishing time to determine whether all 8 jobs were executing concurrently.

Additionally, though we both experimented with First Fit as an alternative to our original FIFO scheduling algorithm, I ran 3 benchmarks to further evaluate its performance, however, we both still ended up reverting back to FIFO.


### **What could I gather?**

Looking at Danny's regression test, I realized that we could extend our concurrency testing beyond simply verifying that multiple workers are executing jobs concurrently, and instead verify whether we are utilizing all of our available worker threads when the sufficient resources are available.

## **Peer 2: Jose Arce Camet**

Similar to with Danny, comparing my approach to Jose's, we both addressed the 3 main issues in the same order, starting with budget reservation, then early manager termination, and finishing with worker thread synchronization.

### **What we did different?**

One of the main differences between our implementations was how we approached scheduling optimization. While my implementation of First Fit simply selected the first job that fit within the available resources, Jose implemented a scheduling algorithm that utilized separate queues for CPU and I/O jobs.

Unlike mine and Danny's First Fit implementation, which did not consistently improve completion time, Jose's implementation achieved a reduction in completion time of approximately 8-9% compared to Baseline across his 2 benchmarks.

Additionally, while I implemented a single regression test explicitly for concurrency, Jose implemented 8 additional tests covering budget reservation, manager termination, concurrency, and the behavior of his scheduling algorithm.

### **What could I gather?**

Looking at Jose's scheduling algorithm, I realized that instead of simply considering whether a job fits within the available resources, we could also consider the characteristics of the remaining workload when determining which jobs to prioritize, which would likely explain why the First Fit implementation did not consistently improve completion time. 

Though my implementation allowed cheaper jobs to bypass more expensive jobs, it did not consider how this could affect the distribution of CPU and I/O jobs throughout the workload.

# Step 4: Reflection

## **What did I learn?**

Throughout working with the repo, I was able to get a better understanding of concurrency, particularly how mutexes are utilized to synchronize worker threads in Rust. One of the most interesting things I learned was how something as simple as the scope of a mutex guard could completely halt concurrent execution, despite the multiple worker threads being available.

Additioanlly, I was able to see how using tests to drive my development allowed for an efficient workflow, as you can easily see what components of a project need to be fixed or adjusted. By examining the 7 initially failing tests, I was able to categorize them based on their underlying issues, allowing me to establish a more organized approach to addressing each of the 3 main complaints described in `README.md`.

## **What was the most challenging?**

The most challenging part of this project was attempting to further improve the completion time of the workload after addressing the 3 main issues. Though my First Fit implementation theoretically allowed for better utilization of our available resources, the results of my benchmarks did not reflect the improvement I initially expected.

Having been working with tests that clearly allowed me to see whether functions were fixed solely based off of whether the test passed or failed, I was able to see how improving one aspect of an implementation does not necessarily translate into improving the overall performance of a system, especially when multiple factors can influence behavior.

## **What suprised me?**

One thing that initially suprised me was how all 17 acceptance tests were passing despite our worker threads still executing jobs sequentially. Had I relied exclusively on whether the tests were passing, I would have completely overlooked fixing concurrency, which is what the entire project is built around.

Additionally, I was surprised at the extent to which our original fixes improved the completion time of the workload, decreasing from 299.499 seconds to 38.369 seconds in our recorded benchmarks, representing an observed reduction of approximately 87.19%.

## **What would I do differently?**

Given additional time, I would like to further experiment with scheduling algorithms, particularly after observing Jose's approach to prioritizing jobs based on the characteristics of the remaining workload. Rather than exclusively considering whether a job fits within the available resources, I would also consider its cost, duration, and how its execution could affect the remaining jobs. I believe this would be the final step in optimizing the time for job mananger to execute its tasks.

Overall, following the 0-4 step process allowed me to approach the project in a more organized manner, breaking down a larger problem into smaller problems that could be individually investigated, addressed, and tested before moving on to the next.

Without a doubt, I will continue to incorporate this process into other software development projects when applicable, particularly when working with unfamlilar codebases or complex problems.


























































    









