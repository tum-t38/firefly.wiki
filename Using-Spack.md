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