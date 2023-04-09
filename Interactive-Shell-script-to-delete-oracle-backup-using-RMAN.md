##### This is interactive script to delete archivelogs from database using RMAN
##### scripts can run on various UNIX environments                              
##### Added FORCE keyword to DELETE command  


`````````` sql
[oracle@localhost ~]$ sh Archives_delete.sh

=============================================================
This script Deletes the ARCHIVELOGS of a database using RMAN.
=============================================================


Delete the ARCHIVES OLDER than the following NUMBER of days: [5]
===========================================================
2

DELETING Archivelogs OLDER than [2] days ... [Ctrl+c to Cancel]

Recovery Manager: Release 21.0.0.0.0 - Production on Mon Apr 10 08:47:56 2023
Version 21.3.0.0.0

Copyright (c) 1982, 2021, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL21C (DBID=2337379779)

RMAN>
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=25 device type=DISK
List of Archived Log Copies for database with db_unique_name ORCL21C
=====================================================================

Key     Thrd Seq     S Low Time
------- ---- ------- - ---------
32      1    17      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_17_ktczfy4h_.arc

31      1    17      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_17_1124229891.arch

36      1    18      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_18_ktczfywh_.arc

35      1    18      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_18_1124229891.arch

38      1    19      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_19_ktczg1wt_.arc

37      1    19      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_19_1124229891.arch

42      1    20      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_20_ktczvgcx_.arc

41      1    20      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_20_1124229891.arch

45      1    21      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_21_ktczvhk5_.arc

44      1    21      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_21_1124229891.arch

48      1    22      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_22_ktczvkrt_.arc

47      1    22      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_22_1124229891.arch

51      1    23      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_23_ktczvnv0_.arc

50      1    23      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_23_1124229891.arch

54      1    24      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_24_ktczvr0b_.arc

53      1    24      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_24_1124229891.arch

57      1    25      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_25_ktczvv09_.arc

56      1    25      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_25_1124229891.arch

60      1    26      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_26_ktczvy0h_.arc

59      1    26      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_26_1124229891.arch

63      1    27      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_27_ktczw0ym_.arc

62      1    27      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_27_1124229891.arch

66      1    28      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_28_ktczw40m_.arc

65      1    28      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_28_1124229891.arch

69      1    29      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_29_ktczw6y3_.arc

68      1    29      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_29_1124229891.arch

72      1    30      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_30_ktczw9z1_.arc

71      1    30      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_30_1124229891.arch

75      1    31      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_31_ktczwf0h_.arc

74      1    31      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_31_1124229891.arch

78      1    32      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_32_ktczwhyh_.arc

77      1    32      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_32_1124229891.arch

80      1    33      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_33_ktczwm3v_.arc

79      1    33      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_33_1124229891.arch

84      1    34      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_34_ktczwp4t_.arc

83      1    34      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_34_1124229891.arch

87      1    35      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_35_ktczws67_.arc

86      1    35      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_35_1124229891.arch

90      1    36      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_36_ktczwwbs_.arc

89      1    36      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_36_1124229891.arch

93      1    37      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_37_ktczwzcl_.arc

92      1    37      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_37_1124229891.arch

96      1    38      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_38_ktczx2dd_.arc

95      1    38      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_38_1124229891.arch

99      1    39      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_39_ktczx5c4_.arc

98      1    39      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_39_1124229891.arch

102     1    40      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_40_ktczx8d1_.arc

101     1    40      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_40_1124229891.arch

105     1    41      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_41_ktczxcfn_.arc

104     1    41      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_41_1124229891.arch

108     1    42      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_42_ktczxgdy_.arc

107     1    42      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_42_1124229891.arch

111     1    43      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_43_ktczxkkd_.arc

110     1    43      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_43_1124229891.arch

113     1    44      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_02_28/o1_mf_1_44_kzt28w60_.arc

112     1    44      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_44_1124229891.arch

115     1    45      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_02_28/o1_mf_1_45_kzt2cnyy_.arc

114     1    45      A 24-DEC-22
        Name: /u01/Oracle_datafiles/Archivelogs/1_45_1124229891.arch

117     1    46      A 28-FEB-23
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_03_25/o1_mf_1_46_l1x2c58h_.arc

116     1    46      A 28-FEB-23
        Name: /u01/Oracle_datafiles/Archivelogs/1_46_1124229891.arch

119     1    47      A 25-MAR-23
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_03_25/o1_mf_1_47_l1y32g8n_.arc

118     1    47      A 25-MAR-23
        Name: /u01/Oracle_datafiles/Archivelogs/1_47_1124229891.arch

121     1    48      A 25-MAR-23
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_01/o1_mf_1_48_l2jsw98x_.arc

120     1    48      A 25-MAR-23
        Name: /u01/Oracle_datafiles/Archivelogs/1_48_1124229891.arch

123     1    49      A 01-APR-23
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_02/o1_mf_1_49_l2l71xz3_.arc

122     1    49      A 01-APR-23
        Name: /u01/Oracle_datafiles/Archivelogs/1_49_1124229891.arch

125     1    50      A 02-APR-23
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_02/o1_mf_1_50_l2ldb6kq_.arc

124     1    50      A 02-APR-23
        Name: /u01/Oracle_datafiles/Archivelogs/1_50_1124229891.arch

127     1    51      A 02-APR-23
        Name: /u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_51_l36yfg7z_.arc

126     1    51      A 02-APR-23
        Name: /u01/Oracle_datafiles/Archivelogs/1_51_1124229891.arch

deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_17_ktczfy4h_.arc RECID=32 STAMP=1124239382
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_17_1124229891.arch RECID=31 STAMP=1124239382
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_18_ktczfywh_.arc RECID=36 STAMP=1124239383
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_18_1124229891.arch RECID=35 STAMP=1124239383
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_19_ktczg1wt_.arc RECID=38 STAMP=1124239385
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_19_1124229891.arch RECID=37 STAMP=1124239385
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_20_ktczvgcx_.arc RECID=42 STAMP=1124239814
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_20_1124229891.arch RECID=41 STAMP=1124239814
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_21_ktczvhk5_.arc RECID=45 STAMP=1124239815
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_21_1124229891.arch RECID=44 STAMP=1124239815
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_22_ktczvkrt_.arc RECID=48 STAMP=1124239817
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_22_1124229891.arch RECID=47 STAMP=1124239817
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_23_ktczvnv0_.arc RECID=51 STAMP=1124239820
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_23_1124229891.arch RECID=50 STAMP=1124239820
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_24_ktczvr0b_.arc RECID=54 STAMP=1124239824
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_24_1124229891.arch RECID=53 STAMP=1124239824
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_25_ktczvv09_.arc RECID=57 STAMP=1124239827
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_25_1124229891.arch RECID=56 STAMP=1124239827
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_26_ktczvy0h_.arc RECID=60 STAMP=1124239830
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_26_1124229891.arch RECID=59 STAMP=1124239830
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_27_ktczw0ym_.arc RECID=63 STAMP=1124239832
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_27_1124229891.arch RECID=62 STAMP=1124239832
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_28_ktczw40m_.arc RECID=66 STAMP=1124239836
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_28_1124229891.arch RECID=65 STAMP=1124239836
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_29_ktczw6y3_.arc RECID=69 STAMP=1124239838
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_29_1124229891.arch RECID=68 STAMP=1124239838
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_30_ktczw9z1_.arc RECID=72 STAMP=1124239842
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_30_1124229891.arch RECID=71 STAMP=1124239842
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_31_ktczwf0h_.arc RECID=75 STAMP=1124239845
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_31_1124229891.arch RECID=74 STAMP=1124239845
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_32_ktczwhyh_.arc RECID=78 STAMP=1124239847
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_32_1124229891.arch RECID=77 STAMP=1124239847
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_33_ktczwm3v_.arc RECID=80 STAMP=1124239851
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_33_1124229891.arch RECID=79 STAMP=1124239851
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_34_ktczwp4t_.arc RECID=84 STAMP=1124239854
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_34_1124229891.arch RECID=83 STAMP=1124239854
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_35_ktczws67_.arc RECID=87 STAMP=1124239857
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_35_1124229891.arch RECID=86 STAMP=1124239857
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_36_ktczwwbs_.arc RECID=90 STAMP=1124239860
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_36_1124229891.arch RECID=89 STAMP=1124239860
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_37_ktczwzcl_.arc RECID=93 STAMP=1124239863
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_37_1124229891.arch RECID=92 STAMP=1124239863
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_38_ktczx2dd_.arc RECID=96 STAMP=1124239866
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_38_1124229891.arch RECID=95 STAMP=1124239866
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_39_ktczx5c4_.arc RECID=99 STAMP=1124239869
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_39_1124229891.arch RECID=98 STAMP=1124239869
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_40_ktczx8d1_.arc RECID=102 STAMP=1124239872
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_40_1124229891.arch RECID=101 STAMP=1124239872
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_41_ktczxcfn_.arc RECID=105 STAMP=1124239875
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_41_1124229891.arch RECID=104 STAMP=1124239875
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_42_ktczxgdy_.arc RECID=108 STAMP=1124239878
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_42_1124229891.arch RECID=107 STAMP=1124239878
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2022_12_24/o1_mf_1_43_ktczxkkd_.arc RECID=111 STAMP=1124239881
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_43_1124229891.arch RECID=110 STAMP=1124239881
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_02_28/o1_mf_1_44_kzt28w60_.arc RECID=113 STAMP=1129943986
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_44_1124229891.arch RECID=112 STAMP=1129943980
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_02_28/o1_mf_1_45_kzt2cnyy_.arc RECID=115 STAMP=1129944020
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_45_1124229891.arch RECID=114 STAMP=1129944019
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_03_25/o1_mf_1_46_l1x2c58h_.arc RECID=117 STAMP=1132398654
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_46_1124229891.arch RECID=116 STAMP=1132398654
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_03_25/o1_mf_1_47_l1y32g8n_.arc RECID=119 STAMP=1132432173
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_47_1124229891.arch RECID=118 STAMP=1132432172
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_01/o1_mf_1_48_l2jsw98x_.arc RECID=121 STAMP=1133045350
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_48_1124229891.arch RECID=120 STAMP=1133045350
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_02/o1_mf_1_49_l2l71xz3_.arc RECID=123 STAMP=1133091614
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_49_1124229891.arch RECID=122 STAMP=1133091614
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_02/o1_mf_1_50_l2ldb6kq_.arc RECID=125 STAMP=1133097004
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_50_1124229891.arch RECID=124 STAMP=1133097004
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_51_l36yfg7z_.arc RECID=127 STAMP=1133770895
deleted archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_51_1124229891.arch RECID=126 STAMP=1133770895
Deleted 70 objects


RMAN>
released channel: ORA_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=25 device type=DISK
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_52_l36yzz05_.arc RECID=129 STAMP=1133771479
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_52_1124229891.arch RECID=128 STAMP=1133771479
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_53_l36zs9oy_.arc RECID=131 STAMP=1133772290
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_53_1124229891.arch RECID=130 STAMP=1133772290
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/fast_recovery_area/ORCL21C/archivelog/2023_04_10/o1_mf_1_54_l36zvvw5_.arc RECID=133 STAMP=1133772372
validation succeeded for archived log
archived log file name=/u01/Oracle_datafiles/Archivelogs/1_54_1124229891.arch RECID=132 STAMP=1133772372
Crosschecked 6 objects


RMAN>

Recovery Manager complete.
``````