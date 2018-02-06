## Instructions for RCT Stack using release candidate EnTK-0.6 (On Blue Waters: use only for MPI MD engines)

* `virtualenv $HOME/myenv`
* `source $HOME/myenv/bin/activate`
* `cd $HOME`

* `git clone https://github.com/radical-cybertools/radical.utils; git checkout master`
* `git clone https://github.com/radical-cybertools/saga-python; git checkout master`
* `git clone https://github.com/radical-cybertools/radical.pilot; git checkout master`
* `git clone https://github.com/radical-cybertools/radical.entk.git; git checkout devel` 
* `git clone https://github.com/radical-collaboration/GB-SC18.git`
* `cd GB-SC18/scripts`
* `set the task.cores = multiple of 32` # Blue Waters specification (single MPI application per node using `aprun`) 
* `see below before running python <script>` 

## Instructions for RCT Stack using EnTK-0.6 GPU stack (On Blue Waters: use only for non-MPI/GPU MD engine)
### For sample script using gpu stack refer to [ESMACS GPU protocol](https://github.com/radical-collaboration/GB-SC18/blob/master/scripts/esmacs/current/scripts/bac_runner_entk_gpuBranch.py)
* `virtualenv $HOME/myenv`
* `source $HOME/myenv/bin/activate`
* `cd $HOME`

* `git clone https://github.com/radical-cybertools/radical.utils; git checkout devel`
* `git clone https://github.com/radical-cybertools/saga-python; git checkout feature/gpu`
* `git clone https://github.com/radical-cybertools/radical.pilot; git checkout feature/gpu`
* `git clone https://github.com/radical-cybertools/radical.entk.git; git checkout feature/gpu` 
* `git clone https://github.com/radical-collaboration/GB-SC18.git`
* `cd GB-SC18/scripts`
* `set the number of processes and number of threads accordingly`
* `see below before running on Blue Waters/Titan: python <script>` 

## Before running set the following env variables:
```
export RADICAL_PILOT_DBURL= URL
export SAGA_PTY_SSH_TIMEOUT=2000
export RADICAL_PILOT_PROFILE=True
export RADICAL_ENMD_PROFILE=True
export RADICAL_ENMD_PROFILING=1
export RP_ENABLE_OLD_DEFINES=True
export PATH=/usr/sbin:$PATH
myproxy-logon -l <user> -s tfca.ncsa.illinois.edu # Blue Waters proxy only
```