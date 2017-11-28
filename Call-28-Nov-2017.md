## Discussion items:

1. **ISC Paper**
    * BRD4 test system uploaded; see [here](https://github.com/radical-collaboration/RADICAL-UCL/issues/13).

1. **Our solution to frictionless usage of Radical: [_Bioradical_](https://github.com/kristofarkas/bioradical)**  
A Python package on top of `radical.entk` implementing the generic workflow that we use in
all our runs. Solves [Issue 24](https://github.com/radical-collaboration/GB-SC18/issues/24), [Issue 23](https://github.com/radical-collaboration/GB-SC18/issues/23).

jdakka has done some earlier development of a similar framework concept called [htbac framework](https://github.com/jdakka/htbac). We can merge the development efforts and create one framework and incorporate the new development of TIES. 

1. **Radical everywhere**
    * We want to use Radical not just on BW, but on all our local clusters (for quick testing purposes). 
      How to set up this given we have keyless SSH?
    * Can we have the RabbitMQ server running on a different machine to local? If we want others to use
      this in the lab, setting up this server and running it is troublesome. The MongoDB is already shared.
    * Best case scenario is that a user needs `pip install bioradical` only.

1. **`feature/gpu` branch**
    * Can we move to here? In the [docs](https://github.com/radical-collaboration/RADICAL-UCL/wiki/RCT) it says that this is for non-MPI/GPU only, but Jumana seems to be using it for CPU runs too.

    * Has anybody tested OpenMM GPU with Radical? There are run scripts for ESMACS+OpenMM that we could test. GPU masking?  

1. **Analysis scripts**
    * Where would the analysis scripts go? As a new pipeline? Would we have to use the `fix/resubmission` branch or is this merged into something already?
    * Current ESMACS analysis script is [here](https://github.com/radical-collaboration/RADICAL-UCL/issues/12).

1. **Folder naming and metadata**   
Can we give `pilot.UID` or `unit.UID ` folders more human friendly names? For example `system1.UID` and `replica_1_step_eq1.UID`? Or similar.

1. **Next level of ensembles**
    * **TIES ligand-complex**. Set lower core count for ligand only (required 2 max) Do we have to think about core count being a multiple of something?
    * **Different lambda-spacing schemes**
    * **Different engines:** let's say ESMACS with OpenMM and NAMD for the same system?
    * Number of pipelines can go up quickly, is there a *limit*?

## Tickets based on feedback for use-case requirements:
* [Issue 25](https://github.com/radical-collaboration/GB-SC18/issues/25)
* [Issue 16](https://github.com/radical-collaboration/GB-SC18/issues/16)

## Admin actions:
* Add Shunzhou (@shunzhou) to RADICAL-UCL

## Data
* Performance of null workload TIES (weak scaling) 
* Performance of ESMACS workload (strong scaling) 