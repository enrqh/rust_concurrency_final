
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
