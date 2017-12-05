## Discussion items:

1. **[ISC Paper](https://github.com/radical-collaboration/isc-htbac-paper)**
    * BRD4 test system uploaded; see [here](https://github.com/radical-collaboration/RADICAL-UCL/issues/13).

    * There appears to be a discrepancy in the files between this location and [bioradical](https://github.com/kristofarkas/bioradical/tree/master/example/testsystem/radical-isc). 
    ```diff 
    + Use files from bioradical, now also available on htbac repo under experiments/systems. 
    ```
    * @jdakka has renamed constraint files to the NAMD input requirement (cons.pdb to f4.pdb) Hope that's ok :)

1. For the ISC paper we will use [radical.htbac framework](https://github.com/jdakka/htbac). Development efforts included merging of  [bioradical](https://github.com/kristofarkas/bioradical) and radical.htbac. 
    ```diff
    + Most of the codebase has been merged into htbac.
    ```

1. **Rabbitmq instances for experiments**
    
    * Should we generate all rabbitmq instances needed for experiments on RADICAL-VM or have local setups? 
    * Can we have the RabbitMQ server running on a different machine to local? If we want others to use
      this in the lab, setting up this server and running it is troublesome. The MongoDB is already shared.
    ```diff
    + Now using RabbitMQ on VMs. See experiment docs for port allocations.
    ```


1. [Experiments](https://docs.google.com/spreadsheets/d/1Mx5YQ3QKwJ4bie6biCYtACYdoEKWQKryES3QBF4-OLQ/edit?usp=sharing)  will be completed by @jdakka and @kristofarkas

    ESMACS weak/strong scaling: Designated repo/branch : git@github.com:jdakka/radical.htbac.git branch: isc_esmacs. 

    TIES designated branch: [isc_ties](https://github.com/jdakka/radical.htbac/tree/isc_ties).

    Data for running 2 ESMACS [instances](https://github.com/jdakka/radical.htbac/blob/master/experiments_temp/2_esmacs_instances_2j698_data_55000_steps.pdf)


1. **Analysis scripts**
    * Further requirements needed for analysis of both ESMACS/TIES [ticket](https://github.com/radical-collaboration/RADICAL-UCL/issues/12).
    ```diff
    + TIES analysis implemented. ESMACS pending...
    ```


1. **Next level of ensembles**
    * **TIES ligand-complex**. Set lower core count for ligand only (required 2 max) Do we have to think about core count being a multiple of something?
    * **Different lambda-spacing schemes**
    * Number of pipelines can go up quickly, is there a *limit*? --> previous successful runs using NCSA-BW-APRUN with > 256 pipelines. Let's see how far we can push this *limit