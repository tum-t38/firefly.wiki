## Common Issues

PROBLEM

```
$ spack load <package>
==> Error: a single spec was requested, but parsed more than one:
gcc@13.3.0 languages:='c,c++,fortran'
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

SOLUTION

Remove the `.spack` directory in `$HOME`


## Admin Notes

```
1031  . /apps/firefly/spack/share/spack/setup-env.sh
 1047  . /apps/firefly/spack/share/spack/setup-env.sh
 1049  spack env activate -p firefly-env
 1050  spack find
 1051  spack load openmpi
 1092  spack find
 1093  spack load pmix
 1099  spack info
 1100  spack find
 1102  spack load slurm
 1110  spack info amber
 1111  spack info ambertools
 1112  spack info amber
 1145  spack load python
 1146  spack load python3
 1147  spack find
 1156  spack find
 1157  spack find --loaded
 1159  spack info gromacs
 1160  spack info plumed
 1161  spack find
 1162  spack load cmake
 1175  vi /apps/firefly/spack/var/spack/environments/firefly-env/spack.yaml
 1176  sudo vi /apps/firefly/spack/var/spack/environments/firefly-env/spack.yaml
 1177  sudo spack concretize
 1179  spack info gromacs
 1180  . /apps/firefly/spack/share/spack/setup-env.sh
 1181  spack info gromacs
 1209  . /apps/firefly/spack/share/spack/setup-env.sh
 1210  rm -rf .spack/
 1211  vi /apps/firefly/spack/share/spack/setup-env.sh
 1212  . /apps/firefly/spack/share/spack/setup-env.sh
 1214  . $(spack location -i lmod)/lmod/lmod/init/bash
 1215  spack env activate -p firefly-env
 1218  module use $(spack location -e firefly-env)/modules/linux-ubuntu24.04-x86_64/Core
 1362  . /apps/firefly/spack/share/spack/setup-env.sh
 1363  vi /apps/firefly/spack/share/spack/setup-env.sh
 1364  rm -rf .spack/
 1365  . /apps/firefly/spack/share/spack/setup-env.sh
 1366  spack env activate -p firefly-env
 1367  . $(spack location -i lmod)/lmod/lmod/init/bash
 1368  module use $(spack location -e firefly-env)/modules/linux-ubuntu24.04-x86_64/Core
 1390  . /apps/firefly/spack/share/spack/setup-env.sh
 1392  source /path/to/spack/share/spack/setup-env.sh
 1393  source /apps/firefly/spack/share/spack/setup-env.sh
 1394  vi /apps/firefly/spack/share/spack/setup-env.sh
 1397  . /apps/firefly/spack/share/spack/setup-env.sh
 1399  #. /apps/firefly/spack/share/spack/lmod/lmod/init/bash
 1400  find /apps/firefly/spack/share -name 'lmod'
 1401  find /apps/firefly/spack/share -name '*lmod*'
 1402  find /apps/firefly/spack/ -name '*lmod*'
 1403  find /apps/firefly/spack/ -name '*init*'
 1404  find /apps/firefly/spack/ -name '*init*' | grep lmod
 1405  source /apps/firefly/spack/opt/spack/linux-broadwell/lmod-8.7.55-lyspf7xcqkc5vxckbdqkf4zv4sft6zyq/lmod/8.7.55/init/bash
 1407  ml use /apps/firefly/spack/var/spack/environments/firefly-env/modules/linux-ubuntu24.04-x86_64/Core
 1760  sudo spack concretize
 1974  cd spack
 1976  history | grep spack
```