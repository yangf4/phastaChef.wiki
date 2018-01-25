# usage
`transferAndAdapter` is a tool can be used to adapt the mesh and transfer the PHASTA field. After compilation, the executable should be here: `/path/to/build/.`

The usage of the transferAndAdapter is: 
```
mpirun -np #N_procs ./transferAndAdapter case_id
```

For the discrete geometry, just set `case_id` to be 0. 

# Example

An example of using this tool can be found here:
`/fasttmp/yangf4/testcase_2017/stefan/fileAdapt/`

The input files include:
* the old model and mesh in `setup`
* the old restart files in `input_restart`
* the input config file `adapt.inp`.

Please note the file `adapt.inp`. One needs to specify the current time step and the directory to the restart files. For example, in this case:
```
timeStepNumber 800
restartFileName ./input_restart/restart
```

The output files include:
* the new model `updated_model.smd`
* the new mesh `adapted_mesh.sms`
* the new restart files in `./4-procs_case/`



