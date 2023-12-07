## 2023-Q3 updates (release pending)

### Critical updates

### Security Updates
 * Operating system update for latest patches
     * Operating system upgrade to RedHat 8.8 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.8_release_notes/index)
   * for Oracle Linux system updates performed after 3 June 2023:
     * Oracle Linux 8.8 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.8/)

 * Email sending RFC5322 compliance patch

### Bug Fixes
 * The problem of resetting the frame color to its original/default state upon reopening the plot configuration has been resolved.
 * Manual buffer correction flag was not being honored. This caused s20,W and D20,W corrections to be performed with regular water corrections, instead of the fixed density and viscosity values in the manual buffer setting.
 * GMP automatic editing of data now has an improved algorithm for initially determining the meniscus position that captures more exception cases when the loading volume doesn't match the protocol-provided value 
 * GMP e-Signatures: bug fixed as to proper time to send first informative e-mail to assigned operator
 * R&D data acquisition: bug fixed related to incorrect requirement for GMP submission form at 3. IMPORT stage
 * Several bugs fixed reported by CodeQL
 * GMP | 4. EDIT: long-standing bug fixed related to "Missing Edit Profiles" error in the 5. ANALYSIS stage

### New features
 * A new functionality has been added which allows the saving and loading of plot configurations to and from JSON files, in order to produce plots with the exact same configuration.
 * "Query Model RMSDs" is a new program to display the RMSD values for data modeling where it provides a flexible tool to sort them based on various options such as editing profile, analysis number, modeling method, and triple information in order to quickly compare the accuracy of different data modeling methods.
 * A new feature has been added to the LIMS service that allows any type of document to be uploaded into a LIMS database account by the user. Documents can be images, PDF file, word processor documents, etc., and can also be associated with projects, buffers, analytes, and solutions. Documents can be described, edited, deleted and added by the account holder.
 * the ABDE experimental data analysis program now has a baseline correction feature to account for CsCl refractive errors.
 * UltraScan GMP now includes electronic signatures and enhanced reporting features. 
 * New program developed to create global lists of reviewers and approvers
 * US Protocol Development: Audit trail generation steps (each stage submission forms, e-Signatures) are implemented for Development GMP runs
 * US Protocol Development: Run name & label are both enforced to be pre-existing, original runName && label in the protocol development runs.
 * GMP Reporting: Run Details now has temperature plot and temperature standard deviation, as requested by users
 * GMP Reporting: Ultrascan version info is added to the report header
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
 
