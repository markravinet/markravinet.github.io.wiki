# Requesting resources on HPC

## Introduction

One of the most important components of working on the cluster is making sure that you request a reasonable amount of memory, CPUs and time on the nodes you are submitting to. There are some quite extensive guides on Sigma2 about this both [here](https://github.com/markravinet/markravinet.github.io.wiki.git) and [here](https://documentation.sigma2.no/jobs/choosing-number-of-cores.html). However the purpose of this guide is to simplify matters somewhat for the group.

Saga runs on a shared user model - every allocation period (approximately 6 months of a year), we request a CPU hours budget as a group. For example, if we request 100,000 CPU hours, we must share this among us. All jobs we run deduct from this total and so it is very important that any jobs submitted are requesting a **fair** and **efficient** amount.

## What exactly do CPU hours mean?

You don't really need to worry too much about this, other than to know that we have a quote. You can see this like so on any of the login nodes: 

``` {shell}
cost -p nn10082K --details
```

The output will tell you how much we have in the quota, how much we have used, what is available and how many are pending (i.e. will be spent on jobs in the queue). 

CPU hours are the billing units - i.e. jobs cost CPU hours and then are deducted from our total. There is detailed information [here](https://documentation.sigma2.no/jobs/projects_accounting.html) about how this calculation is made but you do not really need to know the ins and outs. 

However, what you should keep in mind is that the cost of a job scales by how much memory you request, the number of CPUs and the time it runs for. We are billed for **the amount requested** (except for time) and so if you request a huge amount of memory and CPUs but you only use a little bit of that request, your job will cost many times more than it should. **This is why we need to ensure jobs are efficient.** 

## A quick start guide

Looking to quickly get an overview of how to make sure you aren't burning up all our resources? Take the following steps:

1. Calculate the potential job costs using `memory_check.py`
2. Run a test job
3. Examine the job efficiency
4. Alter your resource requests if needed

## Calculating potential job costs

To do the hard work, I have written a utility script in python that will calculate how much a job could potentially cost. If you followed all the steps [here](working_on_the_hpc) then you will be able to run this without issue. It takes a single slurm script (i.e. like the one you would submit) as an input. Run it like so:

``` {shell}
memory_check.py my_example.slurm
```

This should process your script and then give you estimates on the cost. An example looks like this:

``` {shell}
**** COST CHECK ON JOB SCRIPT example_job***

REQUESTED RESOURCES
Memory:  96 Gb
CPUs:  8 Gb
Hours:  168 Hrs  (168 CPU hours)
Queue:  normal

BILLED CPU HOURS (on each queue)
normal:  4156.24 CPU hours
bigmem:  1782.1 CPU hours - use if you need more than 8 Gb per CPU
hugemem:  170.89 CPU hours - avoid occupying hugemem with jobs needing less than 32 Gb per CPU

MONETARY COST (on each queue, at market price)
normal:  540.31 NOK
bigmem:  231.67 NOK
hugemem:  22.22 NOK

WHICH QUEUE?
Current:  normal
Recommended:  bigmem

Note that these are estimates based on your job running the entire time you have requested.
The final cost will depend on whether CPU or RAM limits other user's resource access.
If your billed cost is greater than CPUs * Hrs, this is because you ask for more RAM than each CPU has on average.

We have -18078.77 CPU hours remaining. Keep this in mind. Do you need as much RAM or as many CPUs as requested?
Run a test job and check it's efficiency using seff.
```

You can see that it outputs your estimated costs on each of the three queues and tells you how many CPU hours remain. This is a very costly job that requests a lot of memory. It would cost substantially less if it is run on the larger memory queues. In this example there 8 CPUs requested and 96 Gb of memory - this is 12 Gb per CPU - so it should be submitted to the `bigmem` queue.

## Run a test job - an illustrative example as to why

It is **absolutely essential** that you run a test job before submitting many similar jobs doing the same thing. This is especially true if running arrays. One simple reason for this is that we are still charged for jobs, even if they fail - so the very first thing you should do is ensure it actually works!

The other reason for this is that the slurm output can be very useful for getting an idea of what sort of resources a job used. Here is an example

```{shell}
Job 15812769 consumed 374.0 billing hours from project nn10082k.

Submitted 2025-09-05T14:16:05; waited 12.4 hours in the queue after becoming eligible to run.

Requested wallclock time: 2.0 days
Elapsed wallclock time:   15.0 hours

Job exited normally.

Task and CPU statistics:
ID              CPUs  Tasks  CPU util                Start  Elapsed  Exit status
15812769          10            0.0 %  2025-09-06T02:39:53   15.0 h  0
15812769.batch    10      1    10.0 %  2025-09-06T02:39:53   15.0 h  0

Used CPU time:   14.9 CPU hours
Unused CPU time: 5.6 CPU days

Memory statistics, in GiB:
ID               Alloc   Usage
15812769         100.0        
15812769.batch   100.0     0.0

Job 15812769 completed at Sat Sep 6 17:37:34 CEST 2025
```

What does this tell us? Firstly, the job cost us 374 CPU hours. We can see that here:

```{shell}
Job 15812769 consumed 374.0 billing hours from project nn10082k.
```

Next we can look at the time it ran for:

```{shell}
Requested wallclock time: 2.0 days
Elapsed wallclock time:   15.0 hours
```

In this example, 2 days were requested but the job only used 15 hours. Generally we are not charged for the unused time but it is worth ensuring you request only the time you need - that way your jobs will not be queued for so long (for example, this job was queued for 12 hours before running). Here we could easily request 20 hours for a bit of leeway and it would run without issue. 

We can also see the number of CPU hours the job used. 

```{shell}
Used CPU time:   14.9 CPU hours
Unused CPU time: 5.6 CPU days
```

Again - it used a lot less than requested - i.e. the job is inefficient - more on this later.

What about the number of CPUs?

```{shell}
Task and CPU statistics:
ID              CPUs  Tasks  CPU util                Start  Elapsed  Exit status
15812769          10            0.0 %  2025-09-06T02:39:53   15.0 h  0
15812769.batch    10      1    10.0 %  2025-09-06T02:39:53   15.0 h  0
```

The job requested 10 CPUs but it only used 1 of them - i.e. 10% of CPUs were utilised. So this is highly inefficient. We can also see the memory requested and how much was actually used.

```{shell}
Memory statistics, in GiB:
ID               Alloc   Usage
15812769         100.0        
15812769.batch   100.0     0.0
```

In this example, the job requested 100 Gb of memory - but it used hardly anything. It actually used approximately 40MB of memory but that is so small it is not shown here. **So this job cost a large amount of CPU hours because of its memory request, but it hardly used any of it at all.**

### How did this job cost so much?

A short break down to give an illustrative example here. This job cost 374 billing hours. It did the following:

- requested 10 CPUs 
- requested 100 GB memory
- ran for 15 hours

Each CPU has a cost of 1. Memory on the normal node has a cost of 0.2577 per GB. So this job had a CPU cost of 10 and a memory cost of 25.7. Saga will charge whichever of these is higher but it then multiplies them by the hours the job ran. So here, the cost is 15 * 25.7 = 385 - which is approximately the total cost highlighted at the end of the job.

**However, we actually only used 1 CPU and less than 1 Gb memory. So if the job had requested that instead it would have cost just 15 CPU hours**. This is a huge difference and an illustration of why it is important to ensure your jobs are efficient. 

## Improving job efficienty

So how can you improve efficiency? Besides running a test job you can also use `seff` which actually does some of this for you. For example:

```{shell}
seff 15812769
```

Gives us the following output for the job we looked at above:

```
Job ID: 15812769
Array Job ID: 15811659_59
Cluster: saga
User/Group: some/user
State: COMPLETED (exit code 0)
Nodes: 1
Cores per node: 10
CPU Utilized: 14:53:36
CPU Efficiency: 9.96% of 6-05:36:20 core-walltime
Job Wall-clock time: 14:57:38
Memory Utilized: 42.19 MB
Memory Efficiency: 0.04% of 100.00 GB
```

This gives a clearer breakdown of the CPU and memory efficiency. As a rough guideline, you want to play with your memory and CPU requests to ensure as much efficiency as possible - ideally around 90%. That ensure we do not waste resources. So, run your test job and then use `seff` to get an idea. Look at the job output too and if you have any questions, don't be afraid to ask!!

There is more info on estimating efficiency [here](https://documentation.sigma2.no/jobs/choosing-memory-settings.html) if you'd like to dive deeper. 