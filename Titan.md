# Instructions for RCT GPU/Master stack 

### Titan mandates that all jobs be run from the MOM node  
### The compute nodes on Titan only have access to the `/lustre/` file system

* ssh titan 
* cd `/lustre/atlas/scratch/<userID>/chm126`
* `virtualenv venv`
* `source venv/bin/activate`

### Running ESMACS protocol using the RP-GPU stack

* `git clone https://github.com/radical-cybertools/radical.utils; git checkout devel` or `master`
* `git clone https://github.com/radical-cybertools/saga-python; git checkout feature/gpu` or `master`
* `git clone https://github.com/radical-cybertools/radical.pilot; git checkout feature/gpu` or `master`
* `git clone https://github.com/radical-cybertools/radical.entk.git; git checkout feature/gpu`  or `devel`
* `git clone https://github.com/radical-cybertools/htbac`
* `cd experiments_inspire`
* `set the number of processes and number of threads accordingly if using GPU stack for core pinning` 
(see comment below on how to set accordingly) 
* `see environment variables before running on Titan: python <script>` 

## How to set the processes/threads accordingly which map to `aprun` flags

`task.cpu_reqs are arguments for aprun`                                 
```
task.cpu_reps = {-n processing elements (PEs) defined as 'processes', 
                process type (MPI) defines as 'process_type', 
                -d (depth) specifies the number of threads i.e. the
                number of processors per node for each PE defined as 'threads_per_process'}
```
** each application is given -n * -d cores  

## Before running set the following env variables:
```
export RADICAL_PILOT_DBURL= URL
export SAGA_PTY_SSH_TIMEOUT=2000
export RADICAL_PILOT_PROFILE=True
export RADICAL_ENMD_PROFILE=True
export RADICAL_ENMD_PROFILING=1
export RP_ENABLE_OLD_DEFINES=True
export PATH=/usr/sbin:$PATH
export RADICAL_ENTK_VERBOSE='DEBUG'

```