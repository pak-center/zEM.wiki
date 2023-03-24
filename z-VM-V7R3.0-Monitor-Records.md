<html>
<body>
<!--StartFragment--><center style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 class="ibm-h2 ibm-light">z/VM V7R3.0 Monitor Records</h2></center><hr style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></p><center style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Programming Interface Information: 
The Monitor Records are intended Programming Interfaces thatallow the customer to write programs to obtain services of z/VM.
--


</center><p style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><font size="2">Scroll to the domain and choose the record you would like displayed.</font></p><pre style="color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><font size="5">
<a href="http://www.vm.ibm.com/pubs/mon730/mon730ch.html">Monitor Record Changes for z/VM Version 7 Release 3.0</a>
<br>
Domain 0   System Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSYP.HTML">MRSYTSYP</a> - System Data (Per Processor)
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTPRP.HTML">MRSYTPRP</a> - Processor Data (Per Processor)
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTRSG.HTML">MRSYTRSG</a> - Real Storage Data (Global)
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTRSP.HTML">MRSYTRSP</a> - Real Storage Data (Per processor)
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTXSP.HTML">MRSYTXSP</a> - Expanded Storage (per processor) (not generated)
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTASG.HTML">MRSYTASG</a> - Auxiliary Storage (Global)
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSHS.HTML">MRSYTSHS</a> - Shared Storage Data
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTUSR.HTML">MRSYTUSR</a> - User Data
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTCPC.HTML">MRSYTCPC</a> - Physical Channel Path Contention Data
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSCG.HTML">MRSYTSCG</a> - Scheduler Activity (Global)
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTCOM.HTML">MRSYTCOM</a> - Processor Communication Activities
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTUWT.HTML">MRSYTUWT</a> - User Wait States
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSCP.HTML">MRSYTSCP</a> - Scheduler Activity (Per Processor)
Record 14: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTXSG.HTML">MRSYTXSG</a> - Minidisk Cache Data (Global)
Record 15: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTCUG.HTML">MRSYTCUG</a> - Logical Partition Configuration
Record 16: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTCUP.HTML">MRSYTCUP</a> - CPU Utilization Data in a Logical Partition
Record 17: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTCUM.HTML">MRSYTCUM</a> - Physical CPU Utilization Data
Record 18: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTCPM.HTML">MRSYTCPM</a> - Channel Path Measurement Data
Record 19: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSYG.HTML">MRSYTSYG</a> - System Data (Global)
Record 20: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTEPM.HTML">MRSYTEPM</a> - Extended Channel Measurement Data (Per Channel)
Record 21: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSXG.HTML">MRSYTSXG</a> - System Execution Space (Global)
Record 22: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSXP.HTML">MRSYTSXP</a> - System Execution Space (Per Processor)
Record 23: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTLCK.HTML">MRSYTLCK</a> - Formal Spin Lock Data
Record 24: <a href="http://www.vm.ibm.com/pubs/mon730/MRSYTSPT.HTML">MRSYTSPT</a> - Scheduler Activity (Per Processor Type)
</font>
<font size="5">
Domain 1   Monitor Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTREPR.HTML">MRMTREPR</a> - Event Profile
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRECM.HTML">MRMTRECM</a> - Event Alteration Command
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSUS.HTML">MRMTRSUS</a> - Suspension Record
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSYS.HTML">MRMTRSYS</a> - System Configuration Data
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRPRP.HTML">MRMTRPRP</a> - Processor Configuration
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRDEV.HTML">MRMTRDEV</a> - Device Configuration Data
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRMEM.HTML">MRMTRMEM</a> - Memory Configuration Data
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRPAG.HTML">MRMTRPAG</a> - Paging Configuration Data
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSPR.HTML">MRMTRSPR</a> - Sample Profile
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSCM.HTML">MRMTRSCM</a> - Sample Alteration Command
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTREND.HTML">MRMTREND</a> - Interval End
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSOS.HTML">MRMTRSOS</a> - Event Record Start of Suspend
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTREOF.HTML">MRMTREOF</a> - End of Frame Indicator
Record 14: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRDDR.HTML">MRMTRDDR</a> - Domain Detail
Record 15: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRUSR.HTML">MRMTRUSR</a> - Logged on User
Record 16: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSCH.HTML">MRMTRSCH</a> - Scheduler Settings
Record 17: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRXSG.HTML">MRMTRXSG</a> - Expanded Storage Data (not generated)
Record 18: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRCCC.HTML">MRMTRCCC</a> - Record of CPU capability change
Record 19: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRQDC.HTML">MRMTRQDC</a> - Indicates configuration of a QDIO device
Record 20: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRHPP.HTML">MRMTRHPP</a> - HyperPAV Pool Definition
Record 21: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRMCC.HTML">MRMTRMCC</a> - Memory Configuration change via Support Element
Record 22: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSTP.HTML">MRMTRSTP</a> - Server Time Protocol Event Record
Record 23: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRISC.HTML">MRMTRISC</a> - ISFC End Point Configuration
Record 24: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRILC.HTML">MRMTRILC</a> - ISFC Logical Link Configuration
Record 25: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSSI.HTML">MRMTRSSI</a> - SSI Configuration Information
Record 26: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRTOP.HTML">MRMTRTOP</a> - System Topology
Record 27: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRPCI.HTML">MRMTRPCI</a> - PCI function Configuration Data
Record 28: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRCPC.HTML">MRMTRCPC</a> - CPU Pool Configuration
Record 29: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRCPD.HTML">MRMTRCPD</a> - CPU Pool Definition
Record 31: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRSRV.HTML">MRMTRSRV</a> - CP Service Configuration
Record 32: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRCHC.HTML">MRMTRCHC</a> - CHPID In Use By EDEV(s)
Record 33: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRFCC.HTML">MRMTRFCC</a> - FCP Device In Use By EDEV(s)
Record 34: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRENC.HTML">MRMTRENC</a> - Encrypted Service Event
Record 35: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRPCC.HTML">MRMTRPCC</a> - Protection Change Command
Record 36: <a href="http://www.vm.ibm.com/pubs/mon730/MRMTRAZN.HTML">MRMTRAZN</a> - Available Zone Information
</font>
<font size="5">
Domain 2   Scheduler Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLRDB.HTML">MRSCLRDB</a> - Begin Read
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLRDC.HTML">MRSCLRDC</a> - Read Complete
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLWRR.HTML">MRSCLWRR</a> - Write Response
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLADL.HTML">MRSCLADL</a> - Add user to dispatch list
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLDDL.HTML">MRSCLDDL</a> - Drop user from dispatch list
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLAEL.HTML">MRSCLAEL</a> - Add User to Eligibility List
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLSRM.HTML">MRSCLSRM</a> - Set SRM Changes
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLSTP.HTML">MRSCLSTP</a> - System Timer Pop
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLSHR.HTML">MRSCLSHR</a> - Set SHARE Changes
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLSQD.HTML">MRSCLSQD</a> - Set QUICKDSP Changes
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLIOP.HTML">MRSCLIOP</a> - I/O Priority Changes
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLSCA.HTML">MRSCLSCA</a> - Set CPUAFFINITY Changes
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLALL.HTML">MRSCLALL</a> - Add VMDBK to the limit list
Record 14: <a href="http://www.vm.ibm.com/pubs/mon730/MRSCLDLL.HTML">MRSCLDLL</a> - Drop VMDBK from the limit list
</font>
<font size="5">
Domain 3   Storage Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTORSG.HTML">MRSTORSG</a> - Real Storage Management (Global)
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTORSP.HTML">MRSTORSP</a> - Real Storage Activity (Per Processor)
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSHR.HTML">MRSTOSHR</a> - Shared Storage Management
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOASP.HTML">MRSTOASP</a> - Auxiliary Storage Management
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSHS.HTML">MRSTOSHS</a> - NSS/DCSS Successfully Saved
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSHP.HTML">MRSTOSHP</a> - NSS/DCSS Successfully Purged
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOATC.HTML">MRSTOATC</a> - Page/Spool Area of CP Volume
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOBPG.HTML">MRSTOBPG</a> - Block Paging Data
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOXSG.HTML">MRSTOXSG</a> - Expanded Storage Data (not generated)
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOXSU.HTML">MRSTOXSU</a> - Expanded Storage Data (per user) (not generated)
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOASS.HTML">MRSTOASS</a> - Auxiliary Shared Storage Management
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOASC.HTML">MRSTOASC</a> - Address Space Created
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOASD.HTML">MRSTOASD</a> - Address Space Deleted
Record 14: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOASI.HTML">MRSTOASI</a> - Address Space Information Record
Record 15: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSHL.HTML">MRSTOSHL</a> - NSS/DCSS/SSP Loaded into Storage
Record 16: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSHD.HTML">MRSTOSHD</a> - NSS/DCSS/SSP Removed From Storage
Record 17: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOVDK.HTML">MRSTOVDK</a> - VDisk Information Record
Record 18: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSCS.HTML">MRSTOSCS</a> - SCSI Storage Pool Sample
Record 19: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSXG.HTML">MRSTOSXG</a> - System Execution Space (Global)
Record 20: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOSXP.HTML">MRSTOSXP</a> - System Execution Space (Per Processor)
Record 21: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOADD.HTML">MRSTOADD</a> - Central Storage Added to Real Memory
Record 22: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTORST.HTML">MRSTORST</a> - Central Storage Add/Remove Started
Record 23: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOREM.HTML">MRSTOREM</a> - Central Storage Remove
Record 24: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTORCP.HTML">MRSTORCP</a> - Reconfig Storage Converted to PERM
Record 25: <a href="http://www.vm.ibm.com/pubs/mon730/MRSTOAZN.HTML">MRSTOAZN</a> - Available Zone Information
</font>
<font size="5">
Domain 4   User Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSELON.HTML">MRUSELON</a> - User Logon
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSELOF.HTML">MRUSELOF</a> - User Logoff Data
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSEACT.HTML">MRUSEACT</a> - User Activity Data
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSEINT.HTML">MRUSEINT</a> - User Interaction Data
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSEDFC.HTML">MRUSEDFC</a> - DEFINE CPU
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSEDTC.HTML">MRUSEDTC</a> - DETACH CPU
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSERDC.HTML">MRUSERDC</a> - DEFINE CPU n AS
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSETRE.HTML">MRUSETRE</a> - User Transaction End
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRUSEATE.HTML">MRUSEATE</a> - User Activity Data at Transaction End
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRUSEITE.HTML">MRUSEITE</a> - User Interaction at Transaction End
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRUSERLS.HTML">MRUSERLS</a> - Guest Relocation Started
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRUSERLE.HTML">MRUSERLE</a> - Guest Relocation Ended
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRUSECPC.HTML">MRUSECPC</a> - CPU Pool Change
</font>
<font size="5">
Domain 5   Processor Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCVON.HTML">MRPRCVON</a> - Vary On Processor
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCVOF.HTML">MRPRCVOF</a> - Vary Off Processor
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCPRP.HTML">MRPRCPRP</a> - Processor Data (Per Processor)
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCVFN.HTML">MRPRCVFN</a> - Vary on Vector Facility (not generated)
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCVFF.HTML">MRPRCVFF</a> - Vary Off Vector Facility (not generated)
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCCFN.HTML">MRPRCCFN</a> - Add Access to CRYPTO Facility (not generated)
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCCFF.HTML">MRPRCCFF</a> - Remove Access to CRYPTO Facility (not generated)
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCIOP.HTML">MRPRCIOP</a> - I/O Processor (IOP) Utilization
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCAPC.HTML">MRPRCAPC</a> - Crypto Performance Counters
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCAPM.HTML">MRPRCAPM</a> - Crypto Performance Measurement Data
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCINS.HTML">MRPRCINS</a> - Instruction Counts (Per Processor)
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCDIA.HTML">MRPRCDIA</a> - Diagnose Counts (Per Processor)
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCMFC.HTML">MRPRCMFC</a> - CPU-Measurement Facility
Record 14: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCTOP.HTML">MRPRCTOP</a> - System Topology
Record 15: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCDSV.HTML">MRPRCDSV</a> - Dispatch Vector Assignments
Record 16: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCPUP.HTML">MRPRCPUP</a> - Park/Unpark Decision
Record 17: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCRCD.HTML">MRPRCRCD</a> - Real CPU Data (per CPU)
Record 18: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCDHF.HTML">MRPRCDHF</a> - Dispatch Vector High Frequency Data
Record 19: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCCPU.HTML">MRPRCCPU</a> - CPU Pool Utilization
Record 20: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCMFM.HTML">MRPRCMFM</a> - MT CPUMF Counters
Record 21: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCSMT.HTML">MRPRCSMT</a> - SMT Configuration Change Event
Record 22: <a href="http://www.vm.ibm.com/pubs/mon730/MRPRCSXL.HTML">MRPRCSXL</a> - Shared-Exclusive Spinlock Utilization
</font>
<font size="5">
Domain 6   I/O Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODVON.HTML">MRIODVON</a> - Vary on Device
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODVOF.HTML">MRIODVOF</a> - Vary off Device
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODDEV.HTML">MRIODDEV</a> - Device Activity
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODCAD.HTML">MRIODCAD</a> - Cache Activity Data
Record 5:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODATD.HTML">MRIODATD</a> - Attach Device
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODDTD.HTML">MRIODDTD</a> - Detach Device
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODENB.HTML">MRIODENB</a> - Enable Terminal
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODDSB.HTML">MRIODDSB</a> - Disable Terminal
Record 9:  <a href="http://www.vm.ibm.com/pubs/mon730/MRIODATS.HTML">MRIODATS</a> - Attach Shared Device
Record 10: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODALS.HTML">MRIODALS</a> - Automated Tape Library Statistics
Record 11: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODSON.HTML">MRIODSON</a> - Vary On Subchannel
Record 12: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODSOF.HTML">MRIODSOF</a> - Vary Off Subchannel
Record 13: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODMON.HTML">MRIODMON</a> - Set Subchannel Measurement on
Record 14: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODMOF.HTML">MRIODMOF</a> - Set Subchannel Measurement off
Record 15: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODDDV.HTML">MRIODDDV</a> - Delete Device
Record 16: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODMDV.HTML">MRIODMDV</a> - Modify Device
Record 17: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODDCH.HTML">MRIODDCH</a> - Delete CHPID
Record 18: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODTON.HTML">MRIODTON</a> - Set Throttle Rate
Record 19: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODTOF.HTML">MRIODTOF</a> - Set Throttle Off
Record 20: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODSTC.HTML">MRIODSTC</a> - State Change
Record 21: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODVSW.HTML">MRIODVSW</a> - Virtual Switch Activity
Record 22: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODVSF.HTML">MRIODVSF</a> - Virtual Switch Failover
Record 23: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODVSR.HTML">MRIODVSR</a> - Virtual Switch Recovery
Record 24: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODSZI.HTML">MRIODSZI</a> - SCSI Device Activity
Record 25: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODQDA.HTML">MRIODQDA</a> - Indicates that a QDIO device has been activated
Record 26: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODQDS.HTML">MRIODQDS</a> - Indicates activity on a QDIO device
Record 27: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODQDD.HTML">MRIODQDD</a> - Indicates deactivation of a QDIO device
Record 28: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODHPP.HTML">MRIODHPP</a> - HyperPAV Pool Activity
Record 29: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODHPC.HTML">MRIODHPC</a> - HyperPAV Pool Creation
Record 30: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODLPT.HTML">MRIODLPT</a> - LSS PAV Transition
Record 31: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODMDE.HTML">MRIODMDE</a> - Minidisk Activity
Record 32: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODHPF.HTML">MRIODHPF</a> - HPF Feature Change
Record 33: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODBPA.HTML">MRIODBPA</a> - Virtual Switch Bridge Port Activation
Record 34: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODBPD.HTML">MRIODBPD</a> - Virtual Switch Bridge Port Deactivation
Record 35: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODBPS.HTML">MRIODBPS</a> - Virtual Switch Bridge Port Activity
Record 36: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPAT.HTML">MRIODPAT</a> - Attach PCI Function
Record 37: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPDT.HTML">MRIODPDT</a> - Detach PCI Function
Record 38: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPEN.HTML">MRIODPEN</a> - Guest Enables a PCI Function
Record 39: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPAC.HTML">MRIODPAC</a> - PCI Activity
Record 40: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPDS.HTML">MRIODPDS</a> - Guest Disables a PCI Function
Record 41: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPER.HTML">MRIODPER</a> - PCI function error
Record 42: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPAD.HTML">MRIODPAD</a> - PCI function added to the system
Record 43: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPDL.HTML">MRIODPDL</a> - PCI function deleted from the system
Record 44: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPMD.HTML">MRIODPMD</a> - PCI function program controls modified
Record 45: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPON.HTML">MRIODPON</a> - Real PCI function varied on
Record 46: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODPOF.HTML">MRIODPOF</a> - Real PCI function varied off
Record 47: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODCHA.HTML">MRIODCHA</a> - CHPID Now In Use For EDEVICE Activity
Record 48: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODCHD.HTML">MRIODCHD</a> - CHPID No Longer In Use For EDEVICE Activity
Record 49: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODCHS.HTML">MRIODCHS</a> - EDEVICE FCP CHPID Activity
Record 50: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODFCS.HTML">MRIODFCS</a> - EDEVICE FCP Device Activity
Record 51: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODFCA.HTML">MRIODFCA</a> - FCP Device Now In Use For EDEVICE Activity
Record 52: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODFCD.HTML">MRIODFCD</a> - FCP Device No Longer In Use for EDEVICE Activity
Record 53: <a href="http://www.vm.ibm.com/pubs/mon730/MRIODSEC.HTML">MRIODSEC</a> - Store Event Channel Report
</font>
<font size="5">
Domain 7   Seek Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSEKSEK.HTML">MRSEKSEK</a> - Seek Data
</font>
<font size="5">
Domain 8   Virtual Network Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRVNDSES.HTML">MRVNDSES</a> - Virtual NIC Session Activity
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRVNDLSU.HTML">MRVNDLSU</a> - Virtual Network Guest Link State - Link Up
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRVNDLSD.HTML">MRVNDLSD</a> - Virtual Network Guest Link State - Link Down
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRVNDGLB.HTML">MRVNDGLB</a> - Global Networking Activity
</font>
<font size="5">
Domain 9   ISFC Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRISFISC.HTML">MRISFISC</a> - ISFC End Point Status Change
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRISFISA.HTML">MRISFISA</a> - ISFC End Point Activity
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRISFILC.HTML">MRISFILC</a> - ISFC Logical Link Definition Change
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRISFNOD.HTML">MRISFNOD</a> - ISFC Logical Link Activity
</font>
<font size="5">
Domain 10  Appldata Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRAPLEDT.HTML">MRAPLEDT</a> - Application Data Event Record
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRAPLSDT.HTML">MRAPLSDT</a> - Application Data Sample Record
</font>
<font size="5">
Domain 11  Single-System Image Domain
</font>
<font size="4">
Record 1:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSISCS.HTML">MRSSISCS</a> - State Change Synchronization Activity
Record 2:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSISMI.HTML">MRSSISMI</a> - State/Mode Information
Record 3:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSISCH.HTML">MRSSISCH</a> - State Change/Event
Record 4:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSISLT.HTML">MRSSISLT</a> - Slot Definition
Record 6:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSIXLK.HTML">MRSSIXLK</a> - XDISK Serialization Sample
Record 7:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSIXDI.HTML">MRSSIXDI</a> - XDISK Activity
Record 8:  <a href="http://www.vm.ibm.com/pubs/mon730/MRSSIPDR.HTML">MRSSIPDR</a> - SSI PDR Volume Change
</font>

 
<font size="4">
The <a href="http://www.vm.ibm.com/library">z/VM Publications</a> listed below contain the layouts
for APPLDATA Monitor Records used in z/VM:
 
z/VM Performance (SC24-6301)
----------------
Shared File System (SFS) and Coordinated Resource Recovery (CRR) records
TCP/IP records
Virtual Machine Resource Manager (VMRM) records
 
z/VM Reusable Server Kernel Programmer's Guide and Reference (SC24-6313)
------------------------------------------------------------
Reusable Server Kernel (RSK) records
 
</font>
</pre><hr style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><center style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre>This information is
based on z/VM V7R3.0.
<br>Last updated on 13 September 2022 at 14:58:00.
<br>Copyright IBM Corporation, 1990, 2022
</pre></center><p style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">(C) Copyright 2023 IBM Corporation, All Rights Reserved.<br>See our<span> </span><a href="http://www.ibm.com/Legal/">Legal</a><span> </span>information.</p><!--EndFragment-->
</body>
</html>