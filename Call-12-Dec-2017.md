# Agenda

1. [ISC paper](https://github.com/radical-collaboration/isc-htbac-paper) status update. Deadline **before** the 29 December.
2. Experiment updates. See list of finished ones [here](https://docs.google.com/spreadsheets/d/1Mx5YQ3QKwJ4bie6biCYtACYdoEKWQKryES3QBF4-OLQ/).
    - Profiling data of experiments can be found on *both* remote and local? Some of the pilots fail to
    get the job closed, nonetheless they are finished. Can we recover profiling info from remote?
    - Do we need to know that the different `*.prof` files mean?
    - Most of the jobs failures are due to BW shell timeout. Solution: resubmit.
    - Runs *have* to be executed in separated folder for logging data to be separate?
    - Upcoming experiments
3. Multiple users on 1 RabbitMQ port? Can that cause problems? If yes, can we have enough so that each of us can queue up 4+ jobs at least.
4. Certificate/gsissh [problems](https://github.com/jdakka/radical.htbac/issues/1). Certificate needs to be renewed if job doesn't get enqueued in reasonable time (1 min) by first deleting everything from `/tmp/` then `myproxy-logon`. 