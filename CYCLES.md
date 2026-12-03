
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

**12/3/26**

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






