### Amber and AmberTools

[Amber](https://ambermd.org/) may refer to a set of [force fields](https://ambermd.org/AmberModels.php) or the simulation program. [AmberTools](https://ambermd.org/GetAmber.php) is a package of utilities for preparing and analyzing MD simulations with Amber. Read the [Amber manual](https://ambermd.org/Manuals.php) for full details.

Multiple versions of Amber and AmberTools are available as modules:

```plaintext
(amber/[amber-version]/[amber-tools-version])

amber/14.13/14.27
amber/16.7/16.21
amber/16.12/17.6
amber/18.3/18.8
amber/18.8/18.10
amber/18.14/18.14
amber/18.14/19.4
amber/18.17/19.9
amber/20.0/20.4
```

#### Amber16

Amber16 only runs on graphics cards older than RTX2080TI. In other words Amber16 must be restricted to cluster nodes with TITANX, GTX 1080, and GTX 1080TI cards.

Nodes that support Amber16 have the amber16 slurm feature, which can be seen by running sinfo. For example:

```plaintext
$ sinfo
NODELIST                       CPUS   GRES         ACTIVE_FEATURES                                          STATE REASON
t38cn019                       20     gpu:3        gtx1080,amber16,broadwell,geforce,3G,4.7G,8G             mixed none
t38cn[022-025]                 20     gpu:4        gtx1080ti,amber16,broadwell,geforce,3G,4.7G,8G,11G       mixed none
...
```

To only select from machines that support Amber16 the following slurm option needs to be added to the submission script:

```plaintext
#SBATCH --constraint=amber16
```

When the Amber16 module is loaded a warning is displayed to remind the user:

```plaintext
 WARNING: Amber 16 will only run correctly on compute nodes with the amber16 feature.
```