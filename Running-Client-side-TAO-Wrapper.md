# Setup

```
$ git checkout -b tao origin/tao
$ make -j 12 all obj.tao/apps/tao
```

# Running

On Stanford cluster, reserve a few machines, then run the client with cluster.py.

```
$ rcres lease 2h rc40-43
$ ./scripts/cluster.py  --client=obj.master/apps/tao 
--- Tests complete ---
**** coordinator.rc49.log:
1496855796.045263342 CoordinatorClusterClock.cc:159 in recoverClusterTime WARNING[1]: couldn't find "coordinatorClusterClock" object in external storage; starting new clock from zero; benign if starting new cluster from scratch, may cause linearizability failures otherwise
1496855796.047525518 CoordinatorUpdateManager.cc:68 in init WARNING[9]: couldn't find "coordinatorUpdateManager" object in external storage; starting new cluster from scratch
```

# Hacking

In `apps/tao.cc`, look for `runAll` to add more tests. Some of the API is still `ifdef`ed out, but the range operations should be pretty easy to implement given the current structure of the assoc objects.

# Possible Benchmarks/Tests

[Linkbench](https://github.com/facebookarchive/linkbench)