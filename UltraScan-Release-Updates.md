## TBD Next Release

## 2025-Q2 Release

### Critical Updates

### Security Updates
 * Operating system update for latest patches
    * Operating system upgrade to RedHat 8.10 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.10_release_notes/index)
    * Oracle Linux 8.10 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.10/)

### New Features
 **GMP**: Report weight average values for s, f/f0, MW, and D for each integration range reported in the GMP report. Implemented in (https://github.com/ehb54/ultrascan3/pull/212)

**GMP**: Pseudo-3D plot defaults in report settings are changed to only report s vs. f/f0 by default. Implemented in (https://github.com/ehb54/ultrascan3/pull/213)

### Bugs fixed
 **Finite Element Simulations**: Fixed memory allocation issue when simulating experimental data in the ASTFEM Simulator GUI [US3#216](https://github.com/ehb54/ultrascan3/pull/216). Described in (https://github.com/ehb54/ultrascan-tickets/issues/480)

## 2025-Q1 Release

### Critical Updates
 * In buffer management, clicking on a buffer or looking at buffer details does not list the components. This was an error introduced when the buffer tables were upgraded. A facility to restore this read-only information was created [[DBINST#12](https://github.com/ehb54/us3lims_dbutils/pull/12)] and will be run during the upgrade.

### Security Updates
 * Operating system update for latest patches
    * Operating system upgrade to RedHat 8.10 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.10_release_notes/index)
    * Oracle Linux 8.10 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.10/)
 * **LIMS**: Updates to further prevent SQL injection [[DBINST#26](https://github.com/ehb54/us3lims_dbinst/pull/26),[DBINST#27](https://github.com/ehb54/us3lims_dbinst/pull/27)]

### New Features
* **GUI**: us_astfem_sim has now a command line interface to allow headless usage of the program [US3#175](https://github.com/ehb54/ultrascan3/pull/175)
* **GUI/LIMS**: The database connection information can now be copied by a simple button click from the lims portal [DBINST#39](https://github.com/ehb54/us3lims_dbinst/pull/39) and pasted into the database connection dialog by click the `paste` button [US3#181](https://github.com/ehb54/ultrascan3/pull/181)
* **GUI**: Unit tests for code in us_simparams related to the writing to disk and reading from disk were added [US3#189](https://github.com/ehb54/ultrascan3/pull/189)
* **GUI** and **GMP**: remove the option for dot plots in us_fematch, and in GMP reports, also get rid of histogram plots in addition to dot plots, because there are combined distribution plots already that have the same information in them. Fixed in [US3#193](https://github.com/ehb54/ultrascan3/pull/193)
* **GMP**: Display solutions' comments for each channel next to the solution names, to facilitate comments editing. implemented in [US3#190](https://github.com/ehb54/ultrascan3/pull/190)
* **GMP**: Added possibility of refreshing and inferring the actual status of the Optima run in the LIVE_UPDATE stage (i.e. "Running", "Completed", "N/A"). Implemented in [US3#183](https://github.com/ehb54/ultrascan3/pull/183)
* **GMP**: Capture the error when one of the instrument optics fails for combined RI+IP protocols. Implemented in [US3#174](https://github.com/ehb54/ultrascan3/pull/174) and [SQL#15](https://github.com/ehb54/us3_sql/pull/15)
* **GUI**: Major improvement in the Custom Grid Editor program that provides a user-friendly GUI to set up grid used in data modeling. This include an easy way to edit/delete partial grids, set up different methods to define the partial grids, inspect all hydrodynamic parameters of the grid points, and compare s and D of real space with 20 degrees water standard by either loading a buffer from database or setting it up manually.[US3#178](https://github.com/ehb54/ultrascan3/pull/178)


### Bugs Fixed
* **GMP**: Bug fixed related to improper passage of the s-ranges for individual combined C(s) distributions generated for PSCA models; caused crash during GMP report generation whenever PCSA model processed; Fixed in [US3#184](https://github.com/ehb54/ultrascan3/pull/184)   
* **GMP**: Misspelling in audit report, fixed in [US3#192](https://github.com/ehb54/ultrascan3/pull/192)
* **GMP**: Issue fixed as to the various GMP report plots having titles and/or axis labels cut off , and the images may be improperly scaled with wrong aspect ratio; in addition, new options for presentation of s-value ranges for combined plot distributions have been introduced, be it auto-scaled range based on the largest s-range as inferred from the models, or user-specified s-range in the global settings for combined plots in the analysis profile. Implemented in [US3#194](https://github.com/ehb54/ultrascan3/pull/194) 
* **GMP**: GMP Run Manager: button 'Delete Record' renamed into 'Remove from the List' as this may have caused confusion on the deletion of the actual raw data, edit profiles, etc. Fixed in [US3#206](https://github.com/ehb54/ultrascan3/pull/206)
* **GMP**: GMP signature comments containing a single quote would create an email flood for signers. Fixed in [[GRID#17](https://github.com/ehb54/us3lims_gridctl/pull/17)] 
* **GUI**: us_astfem_sim produced faulty timestates, because of calculations errors [US3#175](https://github.com/ehb54/ultrascan3/pull/175)
* **GUI/MPI/GMP**: the calculation of the acceleration speed based on speedsteps/timestates was reworked to improve the accuracy as part of [US3#175](https://github.com/ehb54/ultrascan3/pull/175). The new calculation is documented in [doc/calc_timestate_documentation.pdf](https://github.com/ehb54/ultrascan3/blob/c233d74dcd0744e41d861f7071eab64d08919d86/doc/calc_timestate_documentation.pdf).
* **GUI**: Loading a simulation parameter file without at least one speed step would corrupt the `US_SimulationParameters` object, causing freezes or crashes. The speed steps prior the loading from file will be restored now as it is was already implemented for other information [US3#189](https://github.com/ehb54/ultrascan3/pull/189)
* **DB**: A bug in the database was fixed, which could lead to a buffer containing the same buffer component multiple times, a solution containing the same analyte multiple times, an experiment could be linked to multiple protocols. [SQL#16](https://github.com/ehb54/us3_sql/pull/16)
* **LIMS**: A bug caused problems when navigating back to the reports or runID info page. [DBINST#41](https://github.com/ehb54/us3lims_dbinst/pull/41)
* **GUI**: Bug related to incomplete categorizing different experiment types based on speed profile and scan replicates in a Beckman tar.gz file is addressed in [US3#166](https://github.com/ehb54/ultrascan3/pull/166) and [US3#204](https://github.com/ehb54/ultrascan3/pull/204).
* **GUI/MPI**: Bug causing RMSD differences between Finite Element Model Viewer and fitting programs (desktop/mpi) when the experiment is at a temperatures other than 20 degrees is fixed.[US3/MPI#177](https://github.com/ehb54/ultrascan3/pull/177)
* **GUI/MPI**: Reported RMSD of Monte Carlo simulations on Finite Element Model Viewer disagrees with MPI backend and GUI fitting program. Bug is fixed by reporting the RMSD of the combined model.[MPI#197](https://github.com/ehb54/ultrascan3/pull/197), [US3#200](https://github.com/ehb54/ultrascan3/pull/200)
* **GUI**: Number of scans could differ when the experiment is not completely finished which causes issues with importing and editing the data. This bug is fixed by truncating scans in mismatched triples and hint the user about it.[US3#176](https://github.com/ehb54/ultrascan3/pull/176) 

### Performance Updates
* **LIMS**: Retrieving RSS feeds from TACC User News can slow down LIMS job submission when the RSS endpoint is not available (typically in an isolated network). This has been addressed in [[DBINST#40](https://github.com/ehb54/us3lims_dbinst/pull/40)] 

### Enhancements
* **GUI**: The setup of a database connection was improved by striping whitespace, line break characters etc. from the user input, avoiding connection test failures caused by those [US3#181](https://github.com/ehb54/ultrascan3/pull/181)

### Deletions
* **GUI**: The code of `programs/us_mwl_db_query`, which was a duplicate of `programs/us_mwlr_viewer` was deleted [US3#180](https://github.com/ehb54/ultrascan3/pull/180)
* **GUI/GMP**: The code of `programs/us_esigner_gmp_aux`, which was obsolete, was removed. [US3#182](https://github.com/ehb54/ultrascan3/pull/182)


## 2024-Q4 Release

### Security Updates
 * LIMS web submission forms - numeric fields now validated as numeric
 * Operating system update for latest patches
    * Operating system upgrade to RedHat 8.10 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.10_release_notes/index)
    * Oracle Linux 8.10 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.10/)

### Performance Updates
 * Academic cluster submission - reuse connection when submitting multiple jobs significantly speeds up submission

### New features
 * Support for PAM authentication
   * Enables properly configured LDAP/AD or other PAM-compatible authentication mechanisms to be used.
   * Provides management control of user logins via LIMS and the GUI. 
   * When PAM authentication is enabled, low-level user database transaction audit reports can be configured.
   * Isolated user management roles from data roles in LIMS. A new user level ("0") has been added to handle all user management from the LIMS. More information on user levels [can be found here](https://www.ultrascan3.aucsolutions.com/faq-lims.php#userlevel).
 * Addition of new buffer components to the UltraScan buffer tables which are commonly used in pharmaceutical formulations. The availability of these components allows more accurate density and viscosity corrections for s20,W and D20,W values:
    1. DTT 
    2. HEPES 
    3. L-alanine 
    4. L-arginine
    5. L-glycine 
    6. L-histidine 
    7. Sodium nitrate
    8. Sodium perchlorate
    9. Sorbitol
    10. Tween-80
    11. Water
 * The Velocity and Utility menus have been re-organized to arrange module links in a more logical fashion and help the user to find related features 
more easily
 * UltraScan now includes a new utility that can convert a Beckman-generated tar.gz Optima AUC data archive into openAUC formatted binary files for direct import into the UltraScan LIMS system.
 * A new spreadsheet utility has been added to facilitate the import of ASCII spreadsheets (.dat, .csv, .txt) into any program consuming ASCII formatted numerical data. The new spreadsheet program in UltraScan can be used to read and write ASCII files and sort columns, delete rows and columns, add headers, and reformat ASCII spreadsheets.
 * Added CSV export option to all 2D plots, allowing users to redo the plots in their preferred style.
 * Ultrascan now includes built-in US_Archive class to manage multiple compression formats powered by libarchive. This feature enables seamless handling of formats like ZIP, TAR, GZIP, and BZIP2, offering fast and reliable performance.
 * The UltraScan Solution Modeler (US-SOMO) includes multiple enhancements summarized [here](https://somo.aucsolutions.com/).
 * The Pseudo-Absorbance program now delivers new features, including: loading multiple runs altogether, loading multiple reference files in CSV format, and allowing users to select any channels and reference scans to compute the absorbance profile.

  
### Bug Fixes
 * Bug fixed which caused program to crash when attempting to manually edit data at 4. EDIT stage of autoflow
 * Reviewer roles in GMP framework for e-Signatures: all roles {Operator(s), Reviewer(s), and Approver(s)} are made mutually exclusive for proper framework operation and e-Sigs reflection in GMP report and Audit Trail
 * Bug fixed for GMP stage 4. EDIT failing to find meniscus position when low loading volume
 * Bug fixed for the following situation in 1. EXPERIMENT stage (setting protocol): When cells & solutions are initially set, and user proceeded to 6. Optics, and later decides to add channels && solutions, upon exiting 5. Solutions tab the program crashes.
 * 21 CFR p. 11 compliance, in GMP Report: make all links to model read-only
 * Bug fix for: when "Run"/"Run Analysis" for the channel is unchecked in Analysis Profile of the parent protocol, data for this channel must not be analysed & reported in GMP report
 * Bugs addressed in GMP report for Interference data in IP or combibed IP+RI GMP runs: (1) Individual distributions ( like C(s) ) for Interference type of triples were not plotted; (2) Averages over replicates groups for Interference type of triples were not calculated and reported; 
 * Bug fixed to: Restore operator selection in Lab/Rotor settings for R&D acquisition program
 * Bug fixed for generation proper Audit trail information for re-initialized 'FAILED' GMP runs.
 * Formatting of C(s) sedimentation coefficient distribution plots in GMP reports: bug fixed related to displaying incorrect s_min/s_max ranges; now are correctly passed from the Analysis Profile setting for each channel
 * The following bug fix: Incorrectly generated Filepath/Filename for GMP reports for combined (RI+IP) runs precluded e-Signing, report download, and audit trail preview
 * Bug fix for: user could delete data generated by GMP framework (models, edit profiles, noises) by non-GMP programs
 * Convert reported timestamps to UTC & add timezone everywhere in the GMP framework: GMP reports, e-Signatures, Audit Trails
 * Bug fixed for: shortening filename of the GMP runs/reports (to <=50 chars used in non-GMP programs), causing erasing of unique -runID identifier
 * Bug fixed causing programs like us_2dsa, us_autoflow_analysis, us_convert, us_fematch, us_mwl_species_sim, us_report_gmp because of timestates with a 1 second acceleration time by a calculation error in us_simparams
 * Bug fixed in the correction of low acceleration experiments when importing in us_convert resulting in 1 second acceleration windows no matter the speed.
 * Bug fixed in us_edit, where selecting an invalid lambda range would cause the program to crash
 * Bug fixed causing us_edit to display the lambda dropdowns in text sorting instead of numerically sorted
 * Bug fixed in us_edit: in some cases the GUI wasn't reflecting the state of the program, showing wrong axis labels or hiding needed GUI elements when working with multiwavelength interference data
 * Bug fixed in us_edit: the reset button wouldn't properly reset the gui
 * Bug fixed in us_fematch: the advanced dialog value for the band forming volume was ignored
 * Bug fixed in us_query_rmsd would crash if the sorting is changed and then a filter is changed
 * Bug fixed for memory allocation error while generating GMP reports for very large datasets
 * Addressed a bug related to a multi-layered printing of the .pdf for GMP report to accommodate page pagination, which led to large file sizes
 * Bug fixed with loading multi-speed Beckman tar.gz file

### Major Enhancements
 * Integration of the Raw / Simulated data processing uploaded from disk into GMP workflow. 
   * At 2. Lab/Rotor tab of the 1. EXPERIMENT stage, an option added to choose data origin (Disk, in addition to Optima machine);
   * Analyze uploaded data & infer information available for propagating the protocol:
      1. [2. Lab/Rotor tab]  Check for consistency between uploaded form disk data & selected rotor; 
      2. [3. Speeds tab] Rotor Speed, total exp. duration, scan interval, #scans per wavelength;
      3. [4. Cells tab]  Used Cells
      4. [5. Solutions tab]  Make sure some solution is selected for each used cell (editable)
      5. [6. Optics tab] Optics type per-channel, depending on the uploaded data-type: RI/RA/S, IP
      6. [7. Ranges tab] Populate wavelength ranges inferred from uploaded RI/RA data (660nm - for IP)
      7. [8. AProfile tab] Generate default analysis profiles for all data triples (editable); 
      8. [9. Sumbit tab] Perform extensive sanity/consistency checks for possible changes to the protocol made and the uploaded data; preclude submission if a number of critical protocol parameters are mismatched with those from the uploaded data
   * After protocol generation & GMP run submission, switch directly to 3. IMPORT stage; depending on data type, do (RI), or do NOT (RA, S, IP) perform reference scan determination and conversion to pseudo-absorbance; For report generation, there are few changes related to displaying data source ("Disk"), and "N/A" for Optima run (there is none)
 * Added CSV export option to common 2D plots, allowing users to redo the plots in their preferred style
 * Added the ability to save a plot customization as a json file for later reuse with a different dataset
 * Added apparent s and D columns to us_predict1 and updated the 20,w information, honoring the buffer information
 * Added the option to access the advanced options dialog in us_query_rmsd before starting a simulation of a model
 * Use 200 simpoints as default for simulations, some programs used different default values
 * Audit Trail: enable printing consise report on user interactions & e-Sigs into .pdf file
 * us_spectrum: Import all columns of base profiles and list them by their headers. Show the filename the profile comes from by hovering over the item. Store the target, all bases, residuals, and fitted curve in a CSV file. Store the details of the fitting in a DAT file.
 * us_mpi_analysis replaced system tar program with its built-in US_Archive class to handle compressed files.
 * A new feature has been added to the profile normalization program in the ABDE analysis, allowing users to normalize pseudo-absorbance either by the position of the maximum peak or by the radial position selected by the user.
 * The Convert Optima Data (Beckman TAR.GZ) program now supports parsing multi-speed files and stores all speeds and run types in separate directories.
    
### Minor Enhancements
 * Added a warning in us_mpi_analysis for experiments with low acceleration
 * The information required to obtain an ultrascan license was revisited and personal information (phone number, address) was removed
 * Added a check for a valid timestate file at the end of the LIVE_UPDATE stage in the GMP program; if not valid, inform user on failing GMP requirements due to RPM didn't started from 0, and abort the run
 * A new item named 'Others' has been added to the category section of the supporting files in the LIMS, allowing you to upload documents without labeling them as Solution, Buffer, or Analyte.

## 2023-Q4 release

### Security Updates
 * Operating system update for latest patches
     * Operating system upgrade to RedHat 8.9 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.9_release_notes/index)
     * Oracle Linux 8.9 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.9/)

 * Email sending RFC5322 compliance patch

### Bug Fixes
 * The problem of resetting the frame color to its original/default state upon reopening the plot configuration has been resolved.
 * Manual buffer correction flag was not being honored. This caused s20,W and D20,W corrections to be performed with regular water corrections, instead of the fixed density and viscosity values in the manual buffer setting.
 * GMP automatic editing of data now has an improved algorithm for initially determining the meniscus position that captures more exception cases when the loading volume doesn't match the protocol-provided value 
 * GMP e-Signatures: bug fixed as to proper time to send first informative e-mail to assigned operator
 * R&D data acquisition: bug fixed related to incorrect requirement for GMP submission form at 3. IMPORT stage
 * Several bugs fixed reported by CodeQL
 * GMP | 4. EDIT: long-standing bug fixed related to "Missing Edit Profiles" error in the 5. ANALYSIS stage
 * Import experimental GUI program: The bugs related to editing runID and needing to restart the program to upload a new experiment are fixed.
 * Buffer GUI program: The bug related to updating the viscosity and density of the new buffer is fixed.

### New features
 * Update of density and viscosity calculation for standard conditions (20 °C) for Water according to the latest published values (Density - old: 0.998234 g/ml, new: 0.998213 g/mL, see: Patek J, Hruby J, Klomfar J, Souckova M, Harvey AH (2009) Reference correlations for thermophysical properties of liquid water at 0.1 MPa. J Phys Chemical Ref Data 38:21–29. https://doi.org/10.1063/1.3043575, and Viscosity - old: 1.00194 cp, new: 1.0016 cp, see: Rukes B, Dooley RB (2020) Guideline on the use of fundamental physical constants and basic constants of water, IAPWS G5–01 (2020). Int Assoc Properties Water Steam 1–7. http://iapws.org/relguide/fundam.pdf). All density and viscosity calculations are now identical to the values reported in 2023 in the latest version of Sednterp (Philo JS. SEDNTERP: a calculation and database utility to aid interpretation of analytical ultracentrifugation and light scattering data. Eur Biophys J. 2023 Jul;52(4-5):233-266. doi: 10.1007/s00249-023-01629-0. Epub 2023 Feb 15. PMID: 36792822.). **Important:** Please understand that as a result of this update there may be slight differences in s20,w and D20,w values when plotting previously simulated models, and that methods for the temperature/buffer corrections for systems measured at different temperatures than 20C have also been updated. Manual buffers are not affected, and continue to be honored unadjusted.
 * Save plot configuration: This allows you to save your plot configurations into a JSON files and use the configuration later on to plot another figure in the same style.
 * Query Model RMSDs: A new program used to display the RMSD values for UltraScan models. It includes a flexible tool to sort RMSD values based on various options such as editing profile, analysis number, modeling method, and triple information in order to quickly compare the accuracy of your analyses.
 * LIMS server update - the LIMS now includes an option called _Supporting Files_: It allows any type of document, zip files, and images to be uploaded into the LIMS database account. Supporting files are categorized by user based on project, buffer, analyte, and solution names. They are easily downloaded, edited, or deleted from the user LIMS account. Selected file types can be viewed directly in the browser (e.g., PDF, image files, text files).
 * The Spectral Analysis utility _Spectrum Fitter_ can now import data from the ThermoFisher Genesys 50 and Genesys S10 spectrophotometers directly.
 * The ABDE experimental data analysis program now has a baseline correction feature to account for CsCl refractive errors.
 * The ABDE normalization program has now capability to be retrieved data from the LIMS database. 
 * UltraScan GMP now includes electronic signatures and enhanced reporting features. 
 * New program developed to create global lists of reviewers and approvers
 * US Protocol Development: Audit trail generation steps (each stage submission forms, e-Signatures) are implemented for Development GMP runs
 * US Protocol Development: Run name & label are both enforced to be pre-existing, original runName && label in the protocol development runs.
 * GMP Reporting: Run Details now has temperature plot and temperature standard deviation, as requested by users
 * GMP Reporting: UltraScan version info is added to the report header
 * GMP Reporting: Integration limits for selected individual "Type-Method" (combined) distributions are shown as vertical lines for convenience
 * New program "Audit Trail" developed showing logs and user interactions at all GMP processing stages

## 2023-Q1 updates

### Critical updates
 * Autoflow analysis will get stuck on submission when only one channel parameter is defined. [Fixed](https://github.com/ehb54/us3lims_gridctl/commit/9a4393549a008b27917c69ee311829a617ef8059) 

### Security Updates
 * Operating system update for latest patches
 * Operating system upgrade to Oracle Linux 8.7 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.7/) or RedHat 8.7 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.7_release_notes/index)
   * for RedHat system updates performed after 19 May 2023:
     * Operating system upgrade to RedHat 8.8 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.8_release_notes/index)
   * for Oracle Linux system updates performed after 3 June 2023:
     * Oracle Linux 8.8 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.8/)

 * User passwords longer than 15 characters would fail to connect to the database from the GUI. [Fixed](https://github.com/ehb54/ultrascan3/commit/1caf8d201c67e18b6a3f25d509b80371d10f7467)

### New features
 * [US-SOMO](https://somo.aucsolutions.com/) update to revision 6730
 * GMP protocol editing feature introduced 
 * ABDE fitter for automatically fitting ABDE experiments for AAV CsCl gradient sedimentation
 * Support for Discrete Model GA Monte Carlo Parallel Threads 
 * GMP Reporter - report readability improvements
 * Pseudo-absorbance noise processing module added for removal of time invariant noise from time invariant data
 * MWL-fitter now has a residuals viewer for spectral deconvolutions

### Bug fixes
 * Mixed optical system runs would under certain circumstances fail to assign correct triple descriptions
 * UltraScan Gradient Descent fitting algorithm - new initialization defaults for spectrum fitter for better convergence
 * improved GUI interactions for UltraScan graph editing controls

## 2022-Q3 updates

### Critical updates
 * If an administrator submitted analysis jobs as another user using a certain unusual sequence of steps, the models generated would have the wrong ownership (they would belong to the administrator instead of user) making them unusable. 

### Security Updates
 * Operating system update for latest patches
 * Oracle Linux systems - Conversion to RedHat kernel vs Oracle's UEK Kernel
   * due to ongoing boot issue with grub2 and with Oracle's UEK kernel  

### Bug Fixes
 * Repeated emails on timeouts
 * Queue viewer delete job logic redone
 * Bug fixes and feature enhancements in the GMP analysis software: 
    ** 4. EDIT stage -- proper plot generations reflecting excluded scans set in the protocol
    ** 6. REPORT | GMP Report program -- added more flexibility in user controls on variety of generalized report items selections; also, a more logical separation of the report's sections..   

### New features
 * Configurable run and submit timeouts for analysis jobs

### Major Enhancements
 *  An option added in the GMP Autoflow framework to mark run as 'failed' and restart from acquisition phase and proceed through all stages; helpful when run stuck/failed for any (stage-specific) reason; does not require creation of a new protocol and restarting from scratch.  


## 2022-Q2 Updates

### Critical updates
 * Fixed an issue with record counters in GMP Autoflow that could cause a loss of historical data.

### Security Updates
 * Operating system upgrade to Oracle Linux 8.6 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.6/) or RedHat 8.6 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.6_release_notes/index)

### Bug Fixes
 * Bug fixes and feature enhancements in the GMP analysis software

### Enhancements
 * New noise processing software. 
 * New analysis job manager. The previous version could get congested under heavy load. This has been rewritten and provides more job specific management tools.
 
