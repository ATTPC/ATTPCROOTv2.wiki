In the ATTPCROOTv2/geometry folder, the different detector geometries available are the following .C files:

* AT3PC_3H_5torr.C  
* ATTPC_CD4_760torr.C   
* ATTPC_C4D10_760torr.C              
* ATTPC_d2He.C
* ATTPC_e15250_v1.C          
* ATTPC_Proto_C4H10_50torr.C 
* ATTPC_Proto_v1_0.C              
* ATTPC_v1_0.C               
* ATTPC_v1_1.C               
* ATTPC_v1_2.C               

If the geometries are labelled Proto, they are using the half-size detector with 256 channels. Otherwise, they are are using the full-scale detector.

To upload a geometry, one can simply compile the file of interest, e.g.:
`root ATTPC_v1_1.C`

If the compilation is successful, the RunEve window will appear with the detector cylinder without producing errors in the code. Two files should have been created: `ATTPC_v1.1.root, ATTPC_v1.1_geomanager.root`
