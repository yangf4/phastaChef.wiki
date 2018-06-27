An example is in this folder:
`/fasttmp/yangf4/testcase_2017/stefan/fileBased_meshMover/serial_move_projection/`

To do file-based mesh mover in serial, we need 4 executions: `transferAndAdapter`, `test_sim_loadAndMove`, `sim_part` and `solutionProjection`. One can find and link the directories of all these 4 executions in the above example folder. 

Furthermore, we also need to set up the following lines in `adapt.inp`:
```
timeStepNumber
attributeFileName
modelFileName
meshFileName
restartFileName
```

They are the current time step, the directory of `.smd` file, the directory of `.smd` file, the directory of `.sms` file, and the restart files, respectively. Please see the file `adapt.inp` in the example folder. 

After setting up all the above, just run the `script.sh` file in the example folder. Note that one needs to change the number of processors correspondingly. Or run the following lines directly:
```
mpirun -np 4 ./transferAndAdapter 1
./test_sim_loadAndMove discreteModel_serial.smd mesh_serial.sms
mpirun -np 4 ./sim_part updated_model.smd after_mover.sms 4
mpirun -np 4 ./solutionProjection updated_model.smd outmesh_4_parts.sms
```

As an output, one should get a folder named `N-procs_case`. This includes the new restart and geombc files for PHASTA. 

Meanwhile, one should also get the new model `updated_model.smd` and the new partitioned mesh `dst_mesh.sms`. Please save them for the next mesh mover. 
