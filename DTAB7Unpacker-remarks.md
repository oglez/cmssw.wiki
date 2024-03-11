Welcome to the oglez/cmssw wiki!

Development in this repository (clone of CMSSW) happens in the following packages:
- EventFilter/DTRawToDigi

### The current way to add the latest recommended branch is the following

>        export SCRAM_ARCH=el8_amd64_gcc12
>        cmsrel CMSSW_14_0_1
>        cd CMSSW_14_0_1/src
>
>        cmsenv
>        git cms-init
>
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.7

Currently this downloads version v11.7

### To use the current code with other releases follow this recipe instead (first three lines may not be needed, use your criteria!)

>        cmsenv
>        git cms-init
>        git cms-addpkg EventFilter/DTRawToDigi
>
>        git remote add -f oglez https://github.com/oglez/cmssw
>        git cherry-pick -n `git rev-list oglez/Phase2_DTAB7Unpacker_v11.7...CMSSW_14_0_1`

You can check below to know the branch to be used for older versions.

## Versions (newest before)

## Version v11.7

This is a version prepared for CMSSW_14_0_1 to use it in the slice test for the cosmics and data taking in 2024. No changes in the unpacker code but some minor changes in the monitoring messages.

The recipe to get this version is

>        cmsrel CMSSW_14_0_1
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.7

## Version v11.6

This is a version prepared for the CMSSW_13_0_0 to use it in the for the cosmics and data taking in 2023. No changes in the unpacker code with respect to v11.5 and v11.4 described below.

The recipe to get this version is

>        cmsrel CMSSW_13_0_0
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.6

## Version v11.5

This is a version prepared for the CMSSW_12_6_3 to use it in the for the commissioning in 2023. No changes in the unpacker code with respect to v11.4 described below.

The recipe to get this version is

>        cmsrel CMSSW_12_6_3
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.5

## Version v11.4

This is a version prepared for the CMSSW_12_4_2 that is a request from the emulator code to get ready for the datataking in 2023. FRom the point of view of the unpacker the code works the same. A minor modification to use only a check when the correct raw fed data is introduced in order to allow some flexibility with the fed number (for special tests). Some files not included in the previous versions are also included

The recipe to get this version is

>        cmsrel CMSSW_12_4_2
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.4

## Version v11.3

This is a version prepared for the CMSSW_12_3_1 that is currently the one used for data taking. From the point of view of the unpacker it is exactly the same as before, just rebased on top of CMSSW_12_3_X.

the recipe to get this version is

>        cmsrel CMSSW_12_3_1
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.3

## Version v11.2

This is a version prepared for the CMSSW_12_2_X that is currently in use for data taking at CMS for the several parts of the program to get ready for Run3. It is able to process the [v11](https://gitlab.cern.ch/cms-dt-phase2/ab7_fw/raw/master/aux_data/ab7_payload_v11.xlsx) of the payload and *only* that one... We have removed the backward compatibility because of the many changes involved in the change to CMSSW_12_2_X. Specifically the new ES consumers and the use of stream types for the EDAnalyzers and EDProducers.

The recipe to get this version is

>        cmsrel CMSSW_12_2_1
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.2

It should be noted that this version has activated by default the compatibility with the production of the second collection of  "trigger primitives" using the extended format intended for debugging. Since the data format is already included in CMSSW, its use is fully supported.

However, by default the configuration file _dtab7unpacker_cfi.py_ has the flag (_produceExtendedPrimitives_) to produce the second collection set to false. You should set it to true to get the second collection in the EventRecord.

**Note**: On 2022_04_07 we had to change since there was a bug in the code producing the jobs to crash. It has no impact in the results, just fixing the crashing problems. We kept the version due to that.

### Version v11.1

This is a version that is able to process the [v11](https://gitlab.cern.ch/cms-dt-phase2/ab7_fw/raw/master/aux_data/ab7_payload_v11.xlsx) of the payload developed on 2021_05_28 with the purpose of reading the _phiAngle_ and _phiBending_ variables as provided by the firmware, instead of making a transformation inside the unpacker.

>        cmsrel CMSSW_11_2_1_patch2
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v11.1

It also includes the support to produce a second collection of "trigger primitives" using the extended format intended for debugging. Currently this support is disabled in the compilation (since that format is not yet integrated in CMSSW) but it can be enabled by uncommenting the following line in [OglezDTAB7RawToDigi.h](https://github.com/oglez/cmssw/blob/Phase2_CMSSW_11_2_1_patch2/EventFilter/DTRawToDigi/interface/OglezDTAB7RawToDigi.h#L31)
```
//#define __COMPILATION_EXTENDED_PRIMITIVES__
```
but for the code to actually compiles, the extended primitive class (_L1Phase2MuDTExtPhDigi_) should be accessible in the corresponding package.

this version of the unpacker code is still fully backward compatible with the previous line still commented. For the record, the version v11 of the payload corresponds to the version 169, although the code runs on the later versions of the data.

**NOTE**: Since the change on how the _phiAngle_ and _phiBending_ is not that relevant and due to the complication with the support of the new format, we have decided to not promote this version as "recommended" in production. Also since the associated release is the same as before, it may simplify the bookkeeping keeping the previous version in production. It is made officially available for tests and possible studies related to the modifications.

### Version v9.7.1

this is exactly the same as v9.7 but to be used with (and built on top of) CMSSW_11_2_1_patch2, although it should work with any later release.

>        cmsrel CMSSW_11_2_1_patch2
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.7.1

### Version v9.7

this is the version to be used with (and built on top of) CMSSW_11_1_X with just a simple change with respect to v9.6: also the way the BX counting is done for the trigger primitives has changed, from -1781 to 1782.

It can be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_11_1_0
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.7

### Version v9.6

this is the version to be used with (and built on top of) CMSSW_11_1_X with just a simple change with respect to v9.4: since there are negative times for the digis, now we use a different way of counting BX with respect to the triggered one. Now the "0" is not the starting point for the BX counting relative to the trigger one, but we start on -1781 so the 0 is not a cut and just a smooth transition from "before" to "after"

It can be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_11_1_0
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.6

### Version v9.4

this is the version to be used with (and built on top of) CMSSW_11_1_X with just a simple change with respect to v9.3: this version does not correct the negative digi times/ADCCounts that are left as valid, after the firmware is correctly accounting for the time. 

It can be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_11_1_0
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.4

### Version v9.3

This is the version to be used with (and built on top of) CMSSW_11_1_X with no modifications to the actual unpacker code but some minor changes to the python configuration, mostly to taken into account the integration of the AM code in the CMSSW. It is unclear it is backward compatible, so avoid using it with previous releases.

It can be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_11_1_0
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.3

### Version v9.2

This is the version defined to be used with CMSSW_11_0_X with minor modifications of the code to have a proper access to the files in the CMSSW directory tree and also using the change in the DTDigi to directly use the 30 counts per BX when computing the time.

It is not backward compatible since it uses a contructor of the DTDigi that was only available from CMSSW_11_0_X.

It can be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_11_0_1
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.2

### Version v9.1 (adapted for new payload v9)

This is based on version [v9](https://gitlab.cern.ch/cms-dt-phase2/ab7_fw/raw/master/aux_data/ab7_payload_v9.xlsx) of the payload developed on 2019_11_14 with the purpose of increase the resolution on the "position/phiAngle" (now in mm/16) by giving away the chi2 information on the first word of the trigger primitive, since the chi2 is given in the (optional) third word.

It is fully backward compatible since we are processing the words in the trigger primitive in the correct way associated to the firmware version (148 is the first one with the v9 of the payload) which is read from the header information of the AMCs. That said, though this version of unpacker runs over any data with the v7, v8 or v9 of the payload, the information provided may of course differ since it is originally different.

It can also be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_10_6_0_pre4
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v9.1

### Version v8.1 (adapted for new payload v8)

This is based on version [v8](https://gitlab.cern.ch/cms-dt-phase2/ab7_fw/raw/master/aux_data/ab7_payload_v8.xlsx) of the payload developed on 2019_10_16 intended to add more information on the chi2 of the TP.

It is intended to be fully backward compatible: it should read v7 data without any change (and giving the same output).

It can also be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_10_6_0_pre4
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v8.1

### Version v7.1.1 (bug fix on 2019_09_12)

Change a sign in a transformation parameter for MB4 in the coordinate transformation for the raw trigger primitives.

### Version v7.1

This is based on version [v7](https://twiki.cern.ch/twiki/pub/CMS/DTsx5setup/ab7_payload_v7.xlsx) of the payload developed on 2019_07_19 for the last runs of the MidWeek Global Runs.

It can also be obtained with the following CMSSW release (it may work with others of course) and branch 

>        cmsrel CMSSW_10_6_0_pre4
>        (...)
>        git cms-merge-topic oglez:Phase2_DTAB7Unpacker_v7.1

It should be noted that for most useful runs before 330160 the payload used was version [v6](https://twiki.cern.ch/twiki/pub/CMS/DTsx5setup/ab7_payload_v6.xlsx) which from the point of view of the DQM and some basic variable checking it was the same content _EXCEPT_ that the station was 0 in the payload and forced to be 2 in the unpacker.

Therefore if one used the v7.1 on runs before 330160 the phase-2 digis and trigger primitives would appear associated to a MB1 chamber instead of MB2 (of Wheel +2 and Sector 12). That can be avoided just by uncommenting **two** lines that look like

> if (stationId==1) stationId=2;

Uncomenting those lines makes the code compatible during the transition period (when there was not MB1 involved with the Phase-2 electronics), but may be incompatible whenever a MB1 chamber is connected to the Phase-2 system, as planned in the near future (as of 2019_07_22).

### Obsolete first (no versioned, called v7.0) version(s)

There are some versions in the GitHub repository in the previous commits of the branch _Phase2_CMSSW_10_6_X_Summer2019_v7.1_ which were not properly versioned. They are usually related to previously used versions of the payload and may be needed for analysing some older runs.

Use these at your own risk.