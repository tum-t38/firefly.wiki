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
sudo su
. /apps/firefly/spack/share/spack/setup-env.sh
spack env activate -p firefly-env
vi /apps/firefly/spack/var/spack/environments/firefly-env/spack.yaml
spack concretize
spack install

# ----

. $(spack location -i lmod)/lmod/lmod/init/bash
module use $(spack location -e firefly-env)/modules/linux-ubuntu24.04-x86_64/Core
ml use /apps/firefly/spack/var/spack/environments/firefly-env/modules/linux-ubuntu24.04-x86_64/Core
```