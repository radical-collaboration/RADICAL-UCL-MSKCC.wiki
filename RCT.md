## Instructions for RCT Stack using release candidate EnTK-0.6: use only for MPI MD engines  

* `virtualenv $HOME/myenv`
* `source $HOME/myenv/bin/activate`
* `cd $HOME`

* `git clone https://github.com/radical-cybertools/radical.utils; git checkout rc/v0.46.3`
* `git clone https://github.com/radical-cybertools/saga-python; git checkout rc/v0.46.3`
* `git clone https://github.com/radical-cybertools/radical.pilot; git checkout rc/v0.46.3`
* `git clone https://github.com/vivek-bala/radical.entk.git; git checkout experiment/jdakka` 
* `git clone https://github.com/radical-collaboration/GB-SC18.git`
* `cd GB-SC18/scripts`
* `set the task.cores = multiple of 32`
* `python <script>` 

## Instructions for RCT Stack using EnTK-0.6 GPU stack: use only for non-MPI/GPU MD engine
### For sample script using gpu stack refer to [ESMACS GPU protocol](https://github.com/radical-collaboration/GB-SC18/blob/master/scripts/esmacs/current/scripts/bac_runner_entk_gpuBranch.py)
* `virtualenv $HOME/myenv`
* `source $HOME/myenv/bin/activate`
* `cd $HOME`

* `git clone https://github.com/radical-cybertools/radical.utils; git checkout devel`
* `git clone https://github.com/radical-cybertools/saga-python; git checkout feature/gpu`
* `git clone https://github.com/radical-cybertools/radical.pilot; git checkout feature/gpu`
* `git clone https://github.com/vivek-bala/radical.entk.git; git checkout feature/gpu` 
* `git clone https://github.com/radical-collaboration/GB-SC18.git`
* `cd GB-SC18/scripts`
* `set the number of processes and number of threads accordingly`
* `python <script>` 