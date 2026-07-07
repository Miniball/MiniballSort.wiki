The Miniball detector angles and segment positions are constrained using the 22Ne(d,n)23Na reaction. Data is usually taken as a calibration before or after a campaign of experiments in which the orientation of the Miniball clusters remains the same. You should download this data and make sure you have a correct energy calibration and mapping of any segment swaps. In particular, since it relies on determining the segment with the greatest energy deposition, it is important to ensure that dead channels have an explicit calibration and threshold that prevents them being counted. The default gain and threshold is not enough for this.


## Analysis process

### Sort the data
To sort the 22Ne data so that it can be analysed to determine the angles in the first instance, run the following command:
```
mb_sort -s <settings file> -c <calibration file> -r <reaction file> -i <list of 22Ne on CD2 runs> -anglefit -ebis
```

If you need to update the channel mapping, energy calibration or segment swaps, you should run the command again with the `-e` flag added. This will re-run the event-builder stage and produce a new set of energy spectra.

### Fit the Doppler-shifted peaks for all segments
By adding the `-anglefit` flag in the previous step, `mb_sort` will have automatically tried to fit all of the Doppler-shifted 440 keV peaks coming from the 23Na in each of the segments. The result of these fits is written to a PDF file (peak_fits.pdf) for visual inspection of the quality, and a text file (22Ne_fitted_energies.dat) that can be used to refine the fitting procedure.
It is sensible at this point to make a copy of the text file and edit or remove any data where the fit has failed, after inspection the results in the PDF file. 

![An example of the Doppler-shifted 440 keV peak, fitted by mb_sort](../blob/main/docs/wiki_figures/peak_fit_22Ne.png?raw=true)

### Improve the angle determination
Now that you have refined your results from the peak fitting, you can re-run the angle determination using the peak energies in the text file. To do this, you can remove the raw data input to `mb_sort` and instead pass the peak energies using the `-angledata` flag, as shown below:
```
mb_sort -s <settings file> -r <reaction file> -anglefit -angledata <22Ne_fitted_energies_refined.dat>
```
One no longer needs to pass the calibration file or the `-ebis` flag, since the raw data is not resorted.

You can change the starting values of the fit by updating the values in the reaction file that is passed to `mb_sort`. You can change the `MiniballCluster` parameters there to refine the angles, but also change the beam energy and/or target thickness, for example.

The results of the angle fit will be displayed in a PDF file (position_cal.pdf) for visual inspection. Here you can see a number of representations of the data; primarily, the calculated and experimental energies for all segments where data is provided and the corresponding residuals.

![Comparison between experimental and calculated Doppler-shifted energies for each segment](../blob/main/docs/wiki_figures/angle_fit_energy.png?raw=true)
![Residuals plot of experimental and calculated Doppler-shifted energies for each segment](../blob/main/docs/wiki_figures/angle_fit_residuals.png?raw=true)

One can also see representations of the segment positions in the theta-phi plane, as well as the x-y and x-z planes.

![A representation of all segment positions in the theta-phi plane as determined by the fit routine](../blob/main/docs/wiki_figures/angle_fit_positions.png?raw=true)

### Constrain the phi angles of the segments

A further constraint on the angle fit can come from the phi angle of the segments. This cannot be independently determined using the 22Ne(d,n) data, so you must use some Coulex data to do this, e.g. 22Ne on 196Pt, or your favourite RIB experiment. You can sort determine the phi angle from the data by setting the `Histograms.SegmentPhi` option in the reaction file to `true` and finding the optimal energy resolution for each and every segment with the script `get_segment_phi.cc`.

These contraints can be added to the `-angledata` input file for each segment, so that it has the following format:
```
cluster crystal segment energy_keV energy_error phi_angle_deg phi_error
```

Segments without a phi constrain have the following format:
```
cluster crystal segment energy_keV energy_error
```

Then you can pass the file back into `mb_sort` as before to perform a new fit of the angles.


## Input file description

### Settings file
The settings file should usually be the same as used for all other data. It should include any mapping of the detectors which is unique to that beam time, and any segment swaps of the Miniball detectors. An example from July 2023 is shown below:

```
#--------------#
# FEBEX things #
#--------------#
NumberOfFebexSfps: 2			# total number of SFPs delivering data
#NumberOfFebexBoards: 16		# maximum number of boards per SFP
#NumberOfFebexChannels: 16		# number of channels per FEBEX board = 16


#-------------------#
# Sync pulsers, etc #
#-------------------#
#NumberOfPulsers: 2
Pulser_0.Sfp: 0
Pulser_0.Board: 12
Pulser_0.Channel: 8
Pulser_1.Sfp: 1
Pulser_1.Board: 9
Pulser_1.Channel: 15

#------------------------#
# ISOLDE Timestamps, etc #
#------------------------#
EBIS.Sfp: 0
EBIS.Board: 12
EBIS.Channel: 0
T1.Sfp: 0
T1.Board: 12
T1.Channel: 2
SC.Sfp: 0
SC.Board: 12
SC.Channel: 6
Rilis.Sfp: 0
Rilis.Board: 12
Rilis.Channel: 4


#---------------#
# Event builder #
#---------------#
#EventWindow: 3e3 # in ns. Default is 3 µs


#-------------------#
# Pile-up Rejection #
#-------------------#
#PileUpRejection: false



#-----------------------#
# Buffer full Rejection #
#-----------------------#
BufferFullRejection: true
BufferPartRejection: true

#-----------------#
# Miniball things #
#-----------------#
#NumberOfMiniballClusters: 8	# we usually have 8 clusters
#NumberOfMiniballCrystals: 3	# triple clusters have 3 crystals
#NumberOfMiniballSegments: 7	# this includes core as segment 0

# Channels that have been swapped due to ordering in capsule 

# Swapping MB10081: C1 <-> C2
Miniball_3_2_1.Channel: 11
Miniball_3_2_2.Channel: 10

# Swapping MB10081: C5 <-> C6
Miniball_3_2_5.Channel: 15
Miniball_3_2_6.Channel: 14

# Swapping MB10083: A2 <-> A3
Miniball_4_0_2.Channel: 3
Miniball_4_0_3.Channel: 2

# Swapping MB10083: A4 <-> A5
Miniball_4_0_4.Channel: 5
Miniball_4_0_5.Channel: 4

# Swapping MB10083: C4 <-> C5
Miniball_4_2_4.Channel: 5
Miniball_4_2_5.Channel: 4

# Swapping MB10084
Miniball_0_0_3.Channel: 6
Miniball_0_0_4.Channel: 5
Miniball_0_0_5.Channel: 3
Miniball_0_0_6.Channel: 4

# Swapping MB10090: permutations on A
Miniball_7_0_1.Channel: 14
Miniball_7_0_2.Channel: 15
Miniball_7_0_3.Channel: 13
Miniball_7_0_4.Channel: 12
Miniball_7_0_5.Channel: 10
Miniball_7_0_6.Channel: 11

# Swapping MB10090: permutations on B
Miniball_7_1_1.Channel: 5
Miniball_7_1_2.Channel: 6
Miniball_7_1_3.Channel: 4
Miniball_7_1_4.Channel: 3
Miniball_7_1_5.Channel: 1
Miniball_7_1_6.Channel: 2

# Swapping MB10090: permutations on C
Miniball_7_2_1.Channel: 14
Miniball_7_2_2.Channel: 15
Miniball_7_2_3.Channel: 13
Miniball_7_2_4.Channel: 12
Miniball_7_2_5.Channel: 10
Miniball_7_2_6.Channel: 11

```



### Reaction file
You should a use a complete reaction file with an initial guess of the Miniball positions, which are read from the frame. These are used as the starting parameters for the fitting. Example below

```
## Reaction definition
BeamA: 22			# mass number
BeamZ: 10			# atomic number
BeamE: 3500.		# the laboratory beam energy in keV per nucleon (note, not the usual MeV/u)
TargetA: 2		#
TargetZ: 1			#
EjectileA: 23		
EjectileZ: 11		
RecoilA: 1
RecoilZ: 0		
EjectileEx: 440.2	# excitation energy in keV after the reaction
RecoilEx: 0.		# excitation energy in keV after the reaction
DopplerMode: 1

# Target thickness and offsets
TargetThickness: 3.2 	# Target thickness in units of mg/cm^2
TargetOffset.X: 0.0	# Beam spot offset with respect to the vertical in mm (positive is up wrt beam direction)
TargetOffset.Y: 0.0	# Beam spot offset with respect to the horizontal in mm (positive is right wrt beam direction)
TargetOffset.Z: 0.0	# Beam spot offset with respect to the lateral in mm (positive is in beam direction) (doesn't affect CD or SPEDE distance)


# Miniball Detector geometry - from Nigel's elog:22478
MiniballCluster_0.R: 104.13
MiniballCluster_0.Theta: 137.20
MiniballCluster_0.Phi: 310.19
MiniballCluster_0.Alpha: 169.84
MiniballCluster_1.R: 104.94
MiniballCluster_1.Theta: 133.76
MiniballCluster_1.Phi: 233.98
MiniballCluster_1.Alpha: 348.65
MiniballCluster_2.R: 100.64
MiniballCluster_2.Theta: 35.73
MiniballCluster_2.Phi: 232.86
MiniballCluster_2.Alpha: 176.98
MiniballCluster_3.R: 102.37
MiniballCluster_3.Theta: 24.44
MiniballCluster_3.Phi: 314.47
MiniballCluster_3.Alpha: 310.64
MiniballCluster_4.R: 115.94
MiniballCluster_4.Theta: 34.22
MiniballCluster_4.Phi: 57.38
MiniballCluster_4.Alpha: 29.15
MiniballCluster_5.R: 118.20
MiniballCluster_5.Theta: 25.27
MiniballCluster_5.Phi: 135.20
MiniballCluster_5.Alpha: 323.47
MiniballCluster_6.R: 121.83
MiniballCluster_6.Theta: 134.13
MiniballCluster_6.Phi: 134.43
MiniballCluster_6.Alpha: 177.27
MiniballCluster_7.R: 118.14
MiniballCluster_7.Theta: 133.36
MiniballCluster_7.Phi: 60.30
MiniballCluster_7.Alpha: 49.24
```


### 22Ne energies file (`-angledata`)

This file contains a list of Doppler-shifted peak energies and errors for each segment, sorted by cluster number (0-7), crystal number (0-2) and segment number (1-6, because 0 is the core and not useful for this analysis). Below is an example result from July 2024, which shows that missing segments are simply not included in the file.

```
0	0	1	423.527	0.129472
0	0	2	424.806	0.118401
0	0	3	421.872	0.131735
0	0	4	420.87	0.138982
0	0	5	423.446	0.142171
0	0	6	421.564	0.133258
0	1	1	433.724	0.0939605
0	1	2	430.911	0.11199
0	1	3	434.775	0.0893559
0	1	4	433.113	0.100896
0	1	5	429.326	0.093186
0	1	6	430.456	0.111483
0	2	1	421.877	0.155981
0	2	2	404.785	0.423392
0	2	3	423.163	0.204345
0	2	4	425.832	0.185745
0	2	6	426.935	0.23472
1	0	1	422.113	0.157387
1	0	2	422.36	0.16077
1	0	3	424.154	0.188682
1	0	4	426.329	0.16062
1	0	5	424.466	0.185058
1	0	6	426.45	0.185104
1	1	1	423.282	0.135641
1	1	2	424.003	0.117442
1	1	3	421.376	0.169025
1	1	4	420.15	0.185962
1	1	6	421.455	0.150827
1	2	1	433.783	0.0793039
1	2	2	430.993	0.0919051
1	2	3	434.49	0.0765118
1	2	4	432.683	0.0902632
1	2	5	428.993	0.0792101
1	2	6	430.024	0.0940883
2	0	1	451.764	0.161756
2	0	2	454.816	0.203053
2	0	3	448.704	0.149757
2	0	4	447.895	0.151224
2	0	5	453.218	0.177975
2	0	6	450.501	0.137437
2	1	1	464.481	0.131116
2	1	2	462.452	0.248199
2	1	3	464.406	0.143519
2	1	4	463.069	0.214307
2	2	1	451.891	0.0975341
2	2	2	453.006	0.120247
2	2	3	453.183	0.11349
2	2	4	456.499	0.123455
2	2	5	456.487	0.128015
2	2	6	457.905	0.107547
3	0	1	451.362	0.0894245
3	0	2	452.423	0.102503
3	0	3	453.056	0.109693
3	0	4	456.07	0.124375
3	0	5	455.259	0.122584
3	0	6	457.166	0.109285
3	1	1	451.217	0.138814
3	1	2	453.693	0.121859
3	1	3	448.704	0.103281
3	1	4	448.595	0.102263
3	1	5	453.372	0.118708
3	1	6	450.927	0.130432
3	2	1	463.951	0.151728
3	2	2	462.322	0.130865
3	2	3	464.276	0.164491
3	2	4	462.774	0.148587
3	2	5	460.85	0.12324
3	2	6	461.101	0.123723
4	0	1	457.221	0.114893
4	0	2	458.222	0.112256
4	0	3	454.286	0.11789
4	0	5	456.288	0.130959
4	0	6	453.125	0.110125
4	1	1	462.079	0.105809
4	1	2	460.286	0.0946968
4	1	3	463.819	0.136592
4	1	4	463.8	0.129687
4	1	5	460.549	0.0880835
4	1	6	462.159	0.109998
4	2	1	448.924	0.0845963
4	2	2	450.89	0.0976321
4	2	3	448.956	0.0966182
4	2	4	450.891	0.11851
4	2	5	452.938	0.1045
4	2	6	453.239	0.117003
5	0	2	460.031	0.105953
5	0	3	458.849	0.121457
5	0	4	456.381	0.114633
5	0	5	457.82	0.117
5	0	6	456.223	0.108258
5	1	1	459.184	0.0918937
5	1	2	458.482	0.0899753
5	1	3	461.244	0.107067
5	1	4	462.748	0.112067
5	1	5	459.764	0.107002
5	2	1	448.96	0.113645
5	2	3	447.514	0.0876212
5	2	4	449.296	0.113845
5	2	5	452.741	0.105692
6	0	1	429.258	0.0909658
6	0	2	427.595	0.0872278
6	0	3	431.724	0.0833931
6	0	4	432.457	0.0719557
6	0	6	430.566	0.0989893
6	2	1	431.025	0.103123
6	2	2	429.062	0.111706
6	2	4	426.88	0.122828
6	2	5	426.607	0.119285
7	0	1	433.109	0.0970284
7	0	2	430.855	0.120211
7	0	3	433.998	0.105546
7	0	4	432.069	0.128366
7	0	5	428.681	0.105294
7	0	6	429.222	0.114114
7	1	1	422.706	0.166938
7	1	2	422.416	0.208731
7	1	3	424.419	0.191618
7	1	4	427.087	0.223047
7	1	5	424.681	0.230423
7	1	6	426.838	0.165259
```

### 22Ne energies file with phi contraints (`-angledata`)

As above but now with phi angle constraints from the Coulex data. Note that it is possible that some segments can have phi contraints, while others do not.

```
0	0	1	410.189	0.0575593	133	7
0	0	2	412.769	0.0584531	131	3.5
0	0	3	408.277	0.0578513	137	7.5
0	0	4	409.264	0.0582752	158	6
0	0	5	413.799	0.0564556	147	7
0	0	6	411.704	0.0561291	155	5.5
0	1	1	427.915	0.0659226	134	4
0	1	2	424.863	0.0634091	137	4.5
0	1	3	426.792	0.0666116	125	4.5
0	1	4	422.828	0.0593039	123	2.5
0	1	5	420.699	0.0575962	141	5.5
0	1	6	419.882	0.058634	129	5.5
0	2	2	418.03	0.0582843	167	3.5
0	2	3	423.742	0.0665253	172	4
0	2	4	425.797	0.0679753	162	4.5
0	2	5	419.864	0.0606802	155	6
0	2	6	423.911	0.0575504	154	3
1	0	1	468.178	0.0848023		38	5.5
1	0	2	467.221	0.0779439	52	3.5
1	0	3	464.931	0.0692413	31	5
1	0	4	461.616	0.0704466	33	3
1	0	5	463.451	0.0705942	51	5
1	1	1	462.658	0.0650098	88	3.5
1	1	2	461.395	0.0677663	77	3.5
1	1	3	466.057	0.0746731	92	3.5
1	1	4	469.12	0.0797206	81	5.5
1	1	5	464.005	0.065789	70	4
1	1	6	467.988	0.079989	71	3.5
1	2	1	446.71	0.0765781	53	4
1	2	2	451.772	0.0733356	51	4
1	2	3	444.435	0.0789566	60	3.5
1	2	4	447.014	0.0806233	68	3.5
1	2	5	454.536	0.0758577
1	2	6	451.459	0.0838394
2	0	1	469.056	0.0792775	153	4
2	0	2	464.936	0.0714476	151	3
2	0	3	470.658	0.0778939	138	4.5
2	0	4	468.506	0.0743653	127	4
2	0	5	463.006	0.0675756	140	4.5
2	0	6	464.757	0.0687998	130	3.5
2	1	1	447.043	0.0739957	158	4
2	1	2	449.607	0.0676064	148	4.5
2	1	3	449.173	0.0749366	166	4
2	1	4	453.524	0.0742049	164	3.5
2	1	5	454.306	0.0742076	151	5
2	1	6	456.314	0.078056	161	3.5
2	2	1	452.445	0.0738836	121	4
2	2	2	455.639	0.0719477	126	4
2	2	3	447.541	0.0794565	121	2.5
2	2	4	445.438	0.0795688	129	3
2	2	5	453.634	0.0716381	137	4
2	2	6	448.645	0.0780809	136	3.5
3	0	1	426.767	0.0757188	52	4.5
3	0	2	422.158	0.065634	54	4
3	0	3	428.641	0.0747975	44	3.5
3	0	4	426.384	0.072692	35	3.5
3	0	5	419.96	0.0551878	44	5
3	0	6	422.317	0.0634756	36	3.5
3	1	1	410.927	0.0540535	66	7.5
3	1	2	411.459	0.0550502	60	6
3	1	3	413.164	0.055807	85	5.5
3	1	4	415.918	0.0550182	73	4.5
3	1	5	414.275	0.0531686	58	7
3	1	6	416.431	0.0557492	65	4
3	2	1	414.926	0.0571374	11	4.5
3	2	2	415.841	0.0505509	19	9
3	2	3	412.017	0.0593075	11	7.5
3	2	4	410.16	0.0568632	18	6.5
3	2	6	410.643	0.0555851	31	5.5
4	0	2	414.729	0.0554527	207	6
4	0	3	409.957	0.0547336	210	7.5
4	0	6	412.711	0.0563964	225	6
4	1	1	430.578	0.0788181	210	4
4	1	3	429.539	0.076449	201	4
4	1	4	425.794	0.0643937	199	4.5
4	1	5	423.111	0.0625381	208	4.5
4	2	1	420.065	0.0588332	247	4
4	2	2	418.102	0.0595455	233	5.5
4	2	3	424.074	0.0633156	249	4.5
4	2	4	426.973	0.0631153	236	4
4	2	6	425.8	0.0659459	231	4
5	0	1	449.003	0.0962485	220	3.5
5	0	3	446.129	0.0806339	227	4.5
5	0	4	448.905	0.0773782	235	5
5	0	5	456.761	0.0980868	225	3
5	0	6	453.483	0.0832619	233	4
5	1	1	467.024	0.0805816	197	4.5
5	1	2	467.02	0.0778638	207	4.5
5	1	3	463.491	0.0670014	190	5
5	1	4	460.063	0.0750324	195	3.5
5	1	6	459.828	0.0745692	207	4
5	2	1	465.314	0.0688448	253	4.5
5	2	2	463.732	0.0696435	242	3.5
5	2	3	469.042	0.0766902	256	4.5
5	2	4	471.105	0.0709781	243	5.5
5	2	5	465.691	0.0715745	232	5
5	2	6	469.568	0.0752198	231	5
6	0	1	431.526	0.0705863	296	4
6	0	2	427.165	0.0631315	303	4
6	0	4	428.183	0.0645262	286	4
6	0	5	423.43	0.061202	296	3.5
6	0	6	424.095	0.0633694	291	4.5
6	1	2	415.617	0.0601307	317	4
6	1	3	419.875	0.0621379	330	4
6	1	4	423.05	0.0643052	325	3.5
6	1	5	418.801	0.0633318	313	6
6	1	6	422.605	0.0652044	313	4.5
6	2	1	414.017	0.0544233	277	3.5
6	2	2	415.758	0.0517675
6	2	3	411.176	0.0563664	278	6
6	2	6	412.128	0.0645016
7	0	1	466.372	0.066883	347	3.5
7	0	2	463.839	0.0623869	336	5
7	0	4	471.505	0.0699581	333	5.5
7	0	5	464.758	0.0745913	325	4
7	0	6	468.811	0.0799452	321	4.5
7	1	1	445.664	0.0874498	320	3.5
7	1	2	450.691	0.09215		316	4.5
7	1	3	445.012	0.0868257	331	3.5
7	1	4	449.178	0.0905652	336	3.5
7	1	5	455.038	0.0928205	323	3.5
7	1	6	453.996	0.0885517	333	3.5
7	2	1	463.929	0.0720146
7	2	2	464.418	0.0671452	303	5
7	2	3	460.017	0.0796049	290	4.5
7	2	4	456.296	0.0774094	295	4.5
7	2	5	461.008	0.0715922	310	3
7	2	6	456.587	0.0781382	304	2.5
```
