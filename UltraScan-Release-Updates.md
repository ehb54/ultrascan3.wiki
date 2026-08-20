## TBD Next Release

## Version 4.2.0 Build ???? release-2026-Q3

### New Features

* **US3**: Added the perceiver, a new dialog that builds a residue entry from a loaded structure. GMP clients should verify bead models built from perceiver-generated residue entries. \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)] / \[[[ISSUE#1016](https://github.com/ehb54/ultrascan-tickets/issues/1016)](https://github.com/ehb54/ultrascan-tickets/issues/1016)]
* **US3**: Added function HPLC/KIN to recompute SDs \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)]
* **US3**: Added the GRPY shell reduction with its error-estimating ladder, along with its module documentation. \[[[ISSUE#1016](https://github.com/ehb54/ultrascan-tickets/issues/1016)](https://github.com/ehb54/ultrascan-tickets/issues/1016)]
* **US3**: Added UV-Vis `gui\_script` commands. \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)]
* **US3**: Added light and dark color-scheme support with updated default colors and consistent styling for plots, legends, read-only fields, and other interface elements. [[US3#505](https://github.com/ehb54/ultrascan3/pull/505)] / [[ISSUE#999](https://github.com/ehb54/ultrascan-tickets/issues/999)]
* **US3 GMP**: Extended GMP:dataDisk uploads to support pure RI, pure IP, and mixed RI/IP data; matching A/B channel and wavelength checks now apply only to the RI portion. [[US3#479](https://github.com/ehb54/ultrascan3/pull/479)] / [[ISSUE#954](https://github.com/ehb54/ultrascan-tickets/issues/954)]

### Performance Updates

* **US3**: Improved GRPY calculation speed substantially by running the new C++ solver in parallel, removing the previous Docker requirement. \[[[ISSUE#1016](https://github.com/ehb54/ultrascan-tickets/issues/1016)](https://github.com/ehb54/ultrascan-tickets/issues/1016)]
* **LIMS**: Changed the default compressor in `uslims\_daily\_backup.php` from `gzip` to parallel `pigz`, overridable per site through `$compresswith` and `$compressext` in `db\_config.php`. Hosts without `pigz` installed must install it or set the override before the next daily backup runs. \[[[ISSUE#949](https://github.com/ehb54/ultrascan-tickets/issues/949)](https://github.com/ehb54/ultrascan-tickets/issues/949)]
* **US3 GMP**: Improved GMP Audit Trail, GMP e-Signatures, and Reassign Reviewers record selection with proportional scan progress, session caching, and cancellable list refreshes. GMP testing should verify the initial scan, cached reopening, refresh cancellation without losing the previous list, and correctly centered master-password prompts; no database schema changes are required. [[US3#479](https://github.com/ehb54/ultrascan3/pull/479)] / [[ISSUE#963](https://github.com/ehb54/ultrascan-tickets/issues/963)]

### Bugs fixed

* **US3**: Fixed `Crop Common` dropping points in SOMO SAXS HPLC/KIN, MALS, DAD/UV-Vis, MALS-SAXS, and SAXS-Buffer, where the same physical q value stored to six significant figures in different files failed to match; matching is now tolerance-based and retained points keep their original q, I, and sd values. GMP clients should re-check common q-ranges on multi-sample datasets, which will now retain more points than before. \[[[US3#478](https://github.com/ehb54/ultrascan3/pull/478)](https://github.com/ehb54/ultrascan3/pull/478)] / \[[[ISSUE#962](https://github.com/ehb54/ultrascan-tickets/issues/962)](https://github.com/ehb54/ultrascan-tickets/issues/962)]
* **US3**: Corrected SOMO parameter-file entries for hybridization, the Mo series, SAXS excluded volume, and vbar. These values feed hydrodynamic and SAXS calculations, so GMP clients should re-validate affected results against previously accepted values. \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)]
* **US3**: Fixed user-interface and curve-fitting defects across the SOMO HPLC, SAXS, and MALS modules, including the Make I(q) average calculation. \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)]
* **US3**: Fixed RasMol viewer lifecycle handling and deuterium atom skipping in SOMO structure display. \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)]
* **US3**: Fixed Analyte Management and Export OpenAUC Data menu items that could fail silently to launch in application packages produced through the current build system. [[US3#417](https://github.com/ehb54/ultrascan3/pull/417)] / [[ISSUE#800](https://github.com/ehb54/ultrascan-tickets/issues/800)]

### Enhancements

* **US3**: Updated the bundled RasMol viewer to a modernized SDL3 build in the Linux, macOS, and Windows packages; the macOS binary is now universal and no longer requires XQuartz, the Windows binary is 64-bit rather than 32-bit, and `rasmol.hlp` now ships next to the executable. RasMol is also now installed on Debian-family LIMS hosts, which previously did not receive it, so GMP clients should verify the viewer launches from SOMO after upgrading. \[[[WINPKG#14](https://github.com/ehb54/us3_windows_packaging/pull/14)](https://github.com/ehb54/us3_windows_packaging/pull/14)] / \[[[OSXPKG#7](https://github.com/ehb54/us3_osx_packaging/pull/7)](https://github.com/ehb54/us3_osx_packaging/pull/7)] / \[[[ROLES#11](https://github.com/ehb54/us3lims-roles/pull/11)](https://github.com/ehb54/us3lims-roles/pull/11)] / \[[[US3#494](https://github.com/ehb54/ultrascan3/pull/494)](https://github.com/ehb54/ultrascan3/pull/494)] / \[[[US3#495](https://github.com/ehb54/ultrascan3/pull/495)](https://github.com/ehb54/ultrascan3/pull/495)] / \[[[ISSUE#981](https://github.com/ehb54/ultrascan-tickets/issues/981)](https://github.com/ehb54/ultrascan-tickets/issues/981)]
* **US3**: Fixed SOMO version identification, which previously left `US\_Version\_string` empty in every build. GMP clients should record the displayed SOMO version as part of installation validation. \[[[US3#517](https://github.com/ehb54/ultrascan3/pull/517)](https://github.com/ehb54/ultrascan3/pull/517)] / \[[[ISSUE#1009](https://github.com/ehb54/ultrascan-tickets/issues/1009)](https://github.com/ehb54/ultrascan-tickets/issues/1009)]
* **US3**: Added an alpha-D-glucose (`GLC`) residue entry to `somo.residue.new`, allowing bead modelling of structures containing that residue. \[[[ISSUE#1016](https://github.com/ehb54/ultrascan-tickets/issues/1016)](https://github.com/ehb54/ultrascan-tickets/issues/1016)]
* **LIMS**: Added backup validation to `uslims\_db\_binary\_backup.php`, including a free-space preflight before the database is stopped and a per-file integrity comparison of the copied tree while the database is still down. The backup now contains `SHA256SUMS.txt`, `FILE\_MANIFEST.txt`, and `BACKUP\_MANIFEST.txt`, which GMP clients can use as restore-time verification evidence. \[[[ISSUE#951](https://github.com/ehb54/ultrascan-tickets/issues/951)](https://github.com/ehb54/ultrascan-tickets/issues/951)]

## Version 4.1.0 build 9215 release-2026-Q2

### Security Updates
 * Operating system update for latest patches
    * Operating system upgrade to RedHat 8.10 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.10_release_notes/index)
    * Oracle Linux 8.10 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.10/)
* **US3**: Upgraded the cryptographic routines to use AES-256-GCM with PBKDF2-based key derivation and fixed a buffer overflow crash that occurred when entering master passwords longer than 16 bytes. [[US3#379](https://github.com/ehb54/ultrascan3/pull/379)] / [[ISSUE#555](https://github.com/ehb54/ultrascan-tickets/issues/555)]
* **US3**: Fixed an issue where changing the master password only re-encrypted the database password, failing to re-encrypt investigator passwords and breaking existing database connections. [[US3#385](https://github.com/ehb54/ultrascan3/pull/385)] / [[ISSUE#782](https://github.com/ehb54/ultrascan-tickets/issues/782)]
* **DB**: Fixed an authorization flaw in `get\_modelDescsIDs` that allowed unprivileged access to all models; regular users are now restricted to viewing only their own models, while administrators retain global access. [[DATABASE#25](https://github.com/ehb54/us3_sql/pull/25)] / [[ISSUE#688](https://github.com/ehb54/ultrascan-tickets/issues/688)]
* **DB**: Removed sticky authentication tied to the session; user authentication is now consistently verified by checking the password for every transaction. [[DATABASE#26](https://github.com/ehb54/us3_sql/pull/26)] / [[ISSUE#706](https://github.com/ehb54/ultrascan-tickets/issues/706)]
* **LIMS**: Added server-side permission checks to the queue viewer to prevent users from making unauthorized job deletions. [[LIMS#46](https://github.com/ehb54/us3lims_dbinst/pull/46)] / [[ISSUE#680](https://github.com/ehb54/ultrascan-tickets/issues/680)]
* **DB**: Added the `account_enabled` flag to the `people` table, added the `people_audit` table for user-account change tracking, and updated `check_user` and `check_user_email` so disabled LIMS accounts cannot authenticate. \[[DATABASE#31](https://github.com/ehb54/us3_sql/pull/31)] / \[[ISSUE#832](https://github.com/ehb54/ultrascan-tickets/issues/832)] / \[[ISSUE#831](https://github.com/ehb54/ultrascan-tickets/issues/831)]
* **LIMS**: Updated account activation and login checks so disabled accounts cannot be activated or logged in, added admin access to the User Audit Log, and improved database grant-repair handling when a database user is missing; GMP clients should validate disabled-account login denial after the LIMS and database updates are both installed. \[[LIMS#54](https://github.com/ehb54/us3lims_dbinst/pull/54)] / \[[NEWINST#16](https://github.com/ehb54/us3lims_newinst/pull/16)] / \[[ISSUE#836](https://github.com/ehb54/ultrascan-tickets/issues/836)]
### New Features
* **Documentation**: A completely overhauled documentation system for UltraScan - available as built-in help, as a printable PDF document, and an [indexed online version](https://resources.aucsolutions.com/UltraScanManual/).
* **LIMS**: Overhauled the Job Queue Viewer. Added a summary table, persistent state tracking via `sessionStorage`, and bulk deletion capabilities for datasets, run IDs, and analysis types. [[DBINST#46](https://github.com/ehb54/us3lims_dbinst/pull/46)] / [[ISSUE#734](https://github.com/ehb54/ultrascan-tickets/issues/734)] / [[ISSUE#80](https://github.com/ehb54/ultrascan-tickets/issues/80)]
* **GUI**: Added direct canvas click-to-exclude functionality for individual scans in `us_edit`. [[US3#388](https://github.com/ehb54/ultrascan3/pull/388)] / [[ISSUE#781](https://github.com/ehb54/ultrascan-tickets/issues/781)]
* **GUI**: Added the ability to edit multiple curves in a plot at the same time without changing the color, unless the user explicitly selected a new color. [[US3#388](https://github.com/ehb54/ultrascan3/pull/388)] / [[ISSUE#771](https://github.com/ehb54/ultrascan-tickets/issues/771)]
* **US3**: Added support for configuring and plotting a constant baseline offset within the ASTFEM Simulation parameters. [[US3#242](https://github.com/ehb54/ultrascan3/pull/242)] / [[US3#244](https://github.com/ehb54/ultrascan3/pull/244)] / [[ISSUE#528](https://github.com/ehb54/ultrascan-tickets/issues/528)]
* **US3 GMP**: Enable populating ReportItems from external *.gadistro.dat and *.sol_integ.stats files; overwriting and appending modes [[US3#353](https://github.com/ehb54/ultrascan3/pull/353)] / [[ISSUE#693](https://github.com/ehb54/ultrascan-tickets/issues/693)]
* **US3 GMP**: Added ability to Approve/Reject GMP Report during e-Signature process [[US3#342](https://github.com/ehb54/ultrascan3/pull/342)] / [[ISSUE#685](https://github.com/ehb54/ultrascan-tickets/issues/685)]

### Performance Updates
* **LIMS**: Replaced redundant row-by-row queries with batched SQL logic for job status information, drastically reducing load times for large job queues. [[DBINST#46](https://github.com/ehb54/us3lims_dbinst/pull/46)] / [[ISSUE#734](https://github.com/ehb54/ultrascan-tickets/issues/734)] / [[ISSUE#390](https://github.com/ehb54/ultrascan-tickets/issues/390)]

### Bugs fixed
* **US3**: Fixed a critical data loss bug in the ASTFEM Simulator where clicking "Cancel" during a save operation could recursively delete all subdirectories and files in the user's `imports` folder. [[US3#294](https://github.com/ehb54/ultrascan3/pull/294)] / [[ISSUE#603](https://github.com/ehb54/ultrascan-tickets/issues/603)]
* **US3**: Fixed an early return in the buffer saving process that prevented new buffer components, spectra, and local files from being saved properly to the database. [[US3#278](https://github.com/ehb54/ultrascan3/pull/278)] / [[ISSUE#579](https://github.com/ehb54/ultrascan-tickets/issues/579)]
* **US3 GMP**: Fixed a precision issue in `us\_xpn\_viewer` where generated timestates failed to cover the last scan of the final cell in multi-cell runs. [[US3#334](https://github.com/ehb54/ultrascan3/pull/334)] / [[ISSUE#673](https://github.com/ehb54/ultrascan-tickets/issues/673)]
* **Database**: Fixed a silent failure during new solution creation where the process failed to associate the solution with an analyte and buffer because it erroneously checked for an experiment ID of 1. [[DATABASE#32](https://github.com/ehb54/us3_sql/pull/32)] / [[ISSUE#852](https://github.com/ehb54/ultrascan-tickets/issues/852)]
* **LIMS**: Corrected missing colons on the Database Login Info page for consistent label formatting. [[LIMS#56](https://github.com/ehb54/us3lims_dbinst/pull/56)] / [[ISSUE#844](https://github.com/ehb54/ultrascan-tickets/issues/844)]
* **US3**: Fixed an issue in `us\_config` where users were continuously prompted with "The default database has been updated" messages even when no changes were made. [[US3#427](https://github.com/ehb54/ultrascan3/pull/427)] / [[ISSUE#854](https://github.com/ehb54/ultrascan-tickets/issues/854)]
* **US3**: Fixed plot axis scaling where clicking the zoom button inappropriately reset the axis to the wrong zoom level. [[US3#406](https://github.com/ehb54/ultrascan3/pull/406)] / [[ISSUE#810](https://github.com/ehb54/ultrascan-tickets/issues/810)]
* **US3**: Fixed an issue in the pseudo-3D combine module where changing the axis selection did not work properly. [[US3#413](https://github.com/ehb54/ultrascan3/pull/413)] / [[ISSUE#816](https://github.com/ehb54/ultrascan-tickets/issues/816)]
* **US3**: Standardized and updated Help button URLs across multiple GUI modules so they correctly direct users to the updated manual pages. [[US3#408](https://github.com/ehb54/ultrascan3/pull/408)] / [[ISSUE#803](https://github.com/ehb54/ultrascan-tickets/issues/803)]
* **US3**: Fixed a bug in the ASTFEM Simulator where selecting the band-forming centerpiece failed to correctly simulate the loaded model due to incorrect y-axis scaling logic. [[US3#399](https://github.com/ehb54/ultrascan3/pull/399)] / [[ISSUE#801](https://github.com/ehb54/ultrascan-tickets/issues/801)]
* **US3**: Enforced proper validation in `us\_solution\_gui` to prevent the creation of solutions without an assigned analyte. [[US3#397](https://github.com/ehb54/ultrascan3/pull/397)] / [[ISSUE#787](https://github.com/ehb54/ultrascan-tickets/issues/787)]
* **US3**: Fixed an issue in `us\_pseudo\_absorbance` where existing timestate metadata was unintentionally dropped during the data conversion process. [[US3#386](https://github.com/ehb54/ultrascan3/pull/386)] / [[ISSUE#783](https://github.com/ehb54/ultrascan-tickets/issues/783)]
* **US3**: Fixed the MWL 3D spectra viewer where toggling the "Reverse Y" checkbox caused the Y-axis to become visibly distorted. [[US3#391](https://github.com/ehb54/ultrascan3/pull/391)] / [[ISSUE#753](https://github.com/ehb54/ultrascan-tickets/issues/753)]
* **US3**: Fixed an issue in Windows release builds where executables would incorrectly open an unwanted background console window. [[US3#365](https://github.com/ehb54/ultrascan3/pull/365)] / [[ISSUE#738](https://github.com/ehb54/ultrascan-tickets/issues/738)]
* **US3**: Fixed an issue where the 2DSA module's Reset button failed to clear loaded datasets from the interface. [[US3#364](https://github.com/ehb54/ultrascan3/pull/364)] / [[ISSUE#690](https://github.com/ehb54/ultrascan-tickets/issues/690)]
* **US3**: Fixed an import failure for legacy Beckman Optima data archives caused by an incorrect map key lookup in the legacy converter. [[US3#338](https://github.com/ehb54/ultrascan3/pull/338)] / [[ISSUE#677](https://github.com/ehb54/ultrascan-tickets/issues/677)] / [[ISSUE#676](https://github.com/ehb54/ultrascan-tickets/issues/676)]
* **US3**: Fixed an issue in `us\_plot` configuration where changing the line color or width unintentionally added visible markers to curves. [[US3#310](https://github.com/ehb54/ultrascan3/pull/310)] / [[ISSUE#642](https://github.com/ehb54/ultrascan-tickets/issues/642)]
* **US3**: Fixed a bug where creating a protein analyte without entering a sequence incorrectly triggered a warning stating "calculated vbar is different from specified vbar". [[US3#392](https://github.com/ehb54/ultrascan3/pull/392)] / [[ISSUE#637](https://github.com/ehb54/ultrascan-tickets/issues/637)]
* **US3**: Fixed a statistical calculation error in `us\_ga\_init` where standard deviations and variances were unweighted, leading to incorrect confidence limits for multi-species distributions. [[US3#256](https://github.com/ehb54/ultrascan3/pull/256)] / [[ISSUE#542](https://github.com/ehb54/ultrascan-tickets/issues/542)]
* **US3**: Fixed a recurring crash in the `us\_edit` application when clicking 'Specify Top/Bottom' due to uninitialized UI elements. [[US3#241](https://github.com/ehb54/ultrascan3/pull/241)] / [[ISSUE#525](https://github.com/ehb54/ultrascan-tickets/issues/525)]
* **US3**: Fixed a null pointer vulnerability in `us\_data\_loader` that could occasionally cause application crashes when expanding items in the data tree widget. [[US3#279](https://github.com/ehb54/ultrascan3/pull/279)] / [[ISSUE#580](https://github.com/ehb54/ultrascan-tickets/issues/580)]
* **DB**: Do not block creation of new solutions caused by trying to associate it with the experiment [[SQL#32](https://github.com/ehb54/us3_sql/pull/32)] / [[ISSUE#852](https://github.com/ehb54/ultrascan-tickets/issues/852)]
* **US3 GMP**: Fixed GMP report generator producing empty individual and combined distribution plots; fixed integration limit display for molecular weight and diffusion coefficient to use correct units; scientific notation (e.g., 1.23e-5) is now accepted in the AProfile/Report integration limit fields. [[US3#292](https://github.com/ehb54/ultrascan3/pull/292)] / [[ISSUE#604](https://github.com/ehb54/ultrascan-tickets/issues/604)]
* **US3 GMP**: Fixed GMP report and audit trail incorrectly classifying manual meniscus and bottom position determination as automated when the "Fit Meniscus & Bottom" option was used; GMP clients should verify that the "5. ANALYSIS" section of existing reports correctly reflects the determination method used. [[US3#366](https://github.com/ehb54/ultrascan3/pull/366)] / [[ISSUE#736](https://github.com/ehb54/ultrascan-tickets/issues/736)]
* **US3 GMP**: Fixed the GMP analysis profile 2DSA configuration panel: removed the inapplicable "Varying Vbar" and "constant f/f0" settings from the 2DSA tab, and added input validation for all numeric fields in the General, 2DSA, and PCSA tabs to prevent out-of-range or non-numeric entries. [[US3#367](https://github.com/ehb54/ultrascan3/pull/367)] / [[ISSUE#718](https://github.com/ehb54/ultrascan-tickets/issues/718)]
* **US3 GMP**: Previous Panel button does not work [[US3#424](https://github.com/ehb54/ultrascan3/pull/424)] / [[ISSUE#855](https://github.com/ehb54/ultrascan-tickets/issues/855)]
* **US3 GMP**: Read only fields in GMP data acquisition remained read/write after loading data from disk [[US3#363](https://github.com/ehb54/ultrascan3/pull/361)] / [[ISSUE#727](https://github.com/ehb54/ultrascan-tickets/issues/727)]
* **US3 GMP**: Custom Grid loader in GMP autoflow failed to load CG grids without metadata [[US3#361](https://github.com/ehb54/ultrascan3/pull/363)] / [[ISSUE#726](https://github.com/ehb54/ultrascan-tickets/issues/726)]
* **US3 GMP**: Non-GMP report was generated when triples were excluded [[US3#356](https://github.com/ehb54/ultrascan3/pull/356)] / [[ISSUE#724](https://github.com/ehb54/ultrascan-tickets/issues/724)]
* **US3 GMP**: Wavelength selector did not accept any syntax given [[US3#351](https://github.com/ehb54/ultrascan3/pull/351)] / [[ISSUE#696](https://github.com/ehb54/ultrascan-tickets/issues/696)]
* **US3 GMP**: Correct invID is passed associated with the dataDisk to-be-reanalysed for download from DB: (1) during creation of a new run using data produced by different owner; (2) during re-attachment from different session/different user (which would require fresh download) [[US3#331](https://github.com/ehb54/ultrascan3/pull/331)] / [[ISSUE#669](https://github.com/ehb54/ultrascan-tickets/issues/669)] 
* **US3 GMP**: Fixed GMP Data Disk submission failing when a dataset contains only a single channel; phantom B-channel entries no longer appear in the Solutions tab for single-channel datasets. [[US3#316](https://github.com/ehb54/ultrascan3/pull/316)] / [[ISSUE#650](https://github.com/ehb54/ultrascan-tickets/issues/650)]
* **US3 GMP**: Rotor speed in R&D DA and GMP DA module could no longer be changed from default 45000 rpm [[US3#284](https://github.com/ehb54/ultrascan3/pull/284)] / [[ISSUE#592](https://github.com/ehb54/ultrascan-tickets/issues/592)]
* **US3 GMP**: ABDE-GMP: analysis & reporting stages did not follow APofile's settings on skipping channels [[US3#270](https://github.com/ehb54/ultrascan3/pull/270)] / [[ISSUE#574](https://github.com/ehb54/ultrascan-tickets/issues/574)]
* **US3 GMP**: Fixed erroneous wavelength-matching check that blocked loading of single-sedimentation (S-data) and single-channel RI data in the GMP Data Disk program when A and B channel wavelengths differ. [[US3#368](https://github.com/ehb54/ultrascan3/pull/368)] / [[ISSUE#742](https://github.com/ehb54/ultrascan-tickets/issues/742)]
* **US3 GMP**: Fixed the "Accept" button being incorrectly greyed out when a GMP-generated model was selected in the Model Viewer; GMP models can now be loaded and used in read-only mode (e.g., for ASTFEM simulation) without risk of modification. [[US3#414](https://github.com/ehb54/ultrascan3/pull/414)] / [[ISSUE#819](https://github.com/ehb54/ultrascan-tickets/issues/819)]
* **US3 GMP**: Fixed GMP analysis queue viewer not updating job status during Monte Carlo analysis; improved UI event processing for progress dialogs in FITMEN\_AUTO and View Overlay stages. [[US3#327](https://github.com/ehb54/ultrascan3/pull/327)] / [[ISSUE#657](https://github.com/ehb54/ultrascan-tickets/issues/657)]
* LIMS: Fixed database backups blocking concurrent access and causing UltraScan programs and HPC autoflow jobs to freeze or become unresponsive during backup operations; backups now use non-locking transaction options and uslims3\_global is now included in the backup set; GMP clients should verify that programs and autoflow jobs respond normally during scheduled backup windows after upgrading. [[DBUTILS#29](https://github.com/ehb54/us3lims_dbutils/pull/29)] / [[ISSUE#717](https://github.com/ehb54/ultrascan-tickets/issues/717)]
* **US3 GMP**: Additional check for the protocol internals equality before submitting GMP runs: caused issues at later stages like IMPORT and EDITING [[US3#409](https://github.com/ehb54/ultrascan3/pull/409)] / [[ISSUE#814](https://github.com/ehb54/ultrascan-tickets/issues/814)]
* **US3 GMP**: Fixed wavelength selector issues [[US3#372](https://github.com/ehb54/ultrascan3/pull/372)] / [[ISSUE#702](https://github.com/ehb54/ultrascan-tickets/issues/702)]
* **US3 GMP**: Fixed crash for rare cases when scan exclusions settings in the AProfile are either undefined, or set to every nth scan to be 0 [[US3#340](https://github.com/ehb54/ultrascan3/pull/340)] / [[ISSUE#683](https://github.com/ehb54/ultrascan-tickets/issues/683)]
* **US3 GMP** / **GUI** Update timestamp2UTC function to take care of time gaps due to time change [[US3_SQL#29](https://github.com/ehb54/us3_sql/pull/29)] / [[ISSUE#784](https://github.com/ehb54/ultrascan-tickets/issues/784)]
* **US3**: Fixed incorrect zoom stack initialization in US\_Plot so that plot zoom now correctly reflects actual plot axis values when zoom is enabled. [[US3#408](https://github.com/ehb54/ultrascan3/pull/408)] / [[ISSUE#803](https://github.com/ehb54/ultrascan-tickets/issues/803)]
* **US3 GMP**: Fixed the ABDE GMP module's Ranges and Upload steps so multi-wavelength (MWL) decomposition correctly recognizes all required analyte spectra, and improved the warning message shown when an extinction profile does not cover all wavelengths in Ranges; GMP clients running ABDE with multi-analyte MWL data should re-verify this workflow. \[[US3#396](https://github.com/ehb54/ultrascan3/pull/396)] / \[[ISSUE#791](https://github.com/ehb54/ultrascan-tickets/issues/791)]
* **US3 GMP**: Fixed GMP reports for Custom Grid (CG) analyses so individual and combined distribution plots use the CG model's own ranges instead of default ranges; GMP clients running CG-based GMP analyses should verify plot ranges in generated reports. \[[US3#322](https://github.com/ehb54/ultrascan3/pull/322)] / \[[ISSUE#651](https://github.com/ehb54/ultrascan-tickets/issues/651)]
* **US3 GMP**: Fixed the GMP report header so it displays the correct software build number instead of "unknown"; GMP clients should verify build numbers appear correctly in report headers for validation traceability. \[[US3#326](https://github.com/ehb54/ultrascan3/pull/326)] / \[[ISSUE#631](https://github.com/ehb54/ultrascan-tickets/issues/631)]


### Enhancements
* **US3**: Added an "Apply to all curves" button next to the line width parameter in plotting modules to ensure line widths can be updated across all curves without resetting their individual colors. [[US3#388](https://github.com/ehb54/ultrascan3/pull/388)] / [[ISSUE#771](https://github.com/ehb54/ultrascan-tickets/issues/771)]
* **US3**: Added an "Uncheck All Methods" toggle in the discrete distributions combine tool to make isolating single analysis types easier. [[US3#390](https://github.com/ehb54/ultrascan3/pull/390)] / [[ISSUE#769](https://github.com/ehb54/ultrascan-tickets/issues/769)]
* **US3**: Centralized and improved the "Bad Timestate" acceleration checks, resulting in more informative user warnings and reducing false positives during slow-running experiments with gear-shifting delays. [[US3#384](https://github.com/ehb54/ultrascan3/pull/384)] / [[ISSUE#692](https://github.com/ehb54/ultrascan-tickets/issues/692)] / [[US3#262](https://github.com/ehb54/ultrascan3/pull/262)] / [[ISSUE#551](https://github.com/ehb54/ultrascan-tickets/issues/551)]
* **US3**: Centralized the user-level synchronization check so users only have to enter their master password once per session instead of repeatedly when opening different programs. [[US3#297](https://github.com/ehb54/ultrascan3/pull/297)] / [[ISSUE#618](https://github.com/ehb54/ultrascan-tickets/issues/618)]
* **US3**: Added detailed explanations to the manual for several advanced configuration debug text phrases, clarifying their purpose and default values. [[US3#263](https://github.com/ehb54/ultrascan3/pull/263)] / [[ISSUE#550](https://github.com/ehb54/ultrascan-tickets/issues/550)]
* **US3 GMP**: Added display of single-channel replicate groups (replicate groups consisting of only one replicate, such as a reference channel) in the "Replicate Groups Averaging Results" section of GMP reports; these entries now appear without a standard deviation, consistent with behavior in earlier versions. [[US3#394](https://github.com/ehb54/ultrascan3/pull/394)] / [[ISSUE#785](https://github.com/ehb54/ultrascan-tickets/issues/785)]
* **GRIDCTL**: Added autoflow support for 2DSA-CG (Custom Grid) job submission in the grid-control submit daemon; both the updated GRIDCTL and LIMS components must be deployed together, and GMP clients using custom-grid analysis workflows should verify job submission and queue behavior after upgrading. [[GRIDCTL#18](https://github.com/ehb54/us3lims_gridctl/pull/18)] / [[LIMS#45](https://github.com/ehb54/us3lims_dbinst/pull/45)] / [[ISSUE#552](https://github.com/ehb54/ultrascan-tickets/issues/552)]
* **US3 GMP**: Ask user to confirm program closure to avoid unsaved data loss [[US3#341](https://github.com/ehb54/ultrascan3/pull/341)] / [[ISSUE#678](https://github.com/ehb54/ultrascan-tickets/issues/678)] 
* **US3 GMP**: Reusing R&D protocols in GMP in now possible [[US3#345](https://github.com/ehb54/ultrascan3/pull/341)] / [[ISSUE#686](https://github.com/ehb54/ultrascan-tickets/issues/686)] 
* **US3**: Updated the built-in help system with a new Sphinx-based manual, including new 2DSA module documentation and an Introduction/Getting Started section; help button links throughout the application have also been corrected to point to current documentation locations. [[US3#402](https://github.com/ehb54/ultrascan3/pull/402)] / [[US3#408](https://github.com/ehb54/ultrascan3/pull/408)] / [[ISSUE#737](https://github.com/ehb54/ultrascan-tickets/issues/737)] / [[ISSUE#776](https://github.com/ehb54/ultrascan-tickets/issues/776)] / [[ISSUE#803](https://github.com/ehb54/ultrascan-tickets/issues/803)]
* **US3**: Added support for a constant baseline offset in us\_astfem\_sim; users can now enter a positive or negative OD value in the simulation parameters to apply a uniform offset to simulated absorbance data. [[US3#244](https://github.com/ehb54/ultrascan3/pull/244)] / [[ISSUE#528](https://github.com/ehb54/ultrascan-tickets/issues/528)]
* **US3**: Added visible version, build number, date, and time information to the UltraScan desktop splash screen to support installed-version identification and validation evidence. \[[US3#287](https://github.com/ehb54/ultrascan3/pull/287)] / \[[ISSUE#534](https://github.com/ehb54/ultrascan-tickets/issues/534)] / \[[ISSUE#605](https://github.com/ehb54/ultrascan-tickets/issues/605)]
* **LIMS**: Updated the `data_security.php` page with clearer HTTPS, TLS certificate, and browser guidance for public and private LIMS environments. \[[LIMS#52](https://github.com/ehb54/us3lims_dbinst/pull/52)] / \[[ISSUE#795](https://github.com/ehb54/ultrascan-tickets/issues/795)]
* **US3**: Updated UltraScan desktop application icons for clearer platform presentation. \[[US3#337](https://github.com/ehb54/ultrascan3/pull/337)] / \[[US3#380](https://github.com/ehb54/ultrascan3/pull/380)] / \[[ISSUE#666](https://github.com/ehb54/ultrascan-tickets/issues/666)] / \[[ISSUE#773](https://github.com/ehb54/ultrascan-tickets/issues/773)]
* **US3**: Limited the `Δ` build-identification marker shown in the splash/About dialog to actual source-code changes (`.h`, `.cpp`, `.ui`, `.qrc` files), so it no longer appears for unrelated build-script or non-source differences in the working tree. \[[US3#448](https://github.com/ehb54/ultrascan3/pull/448)] / \[[ISSUE#909](https://github.com/ehb54/ultrascan-tickets/issues/909)]
* **LIMS**: Added a `--get-prior-ids` option to `uslims\_jobs.php` for retrieving prior completed job IDs from the command line, simplifying job-history lookups during cluster troubleshooting. \[[DBUTILS#18](https://github.com/ehb54/us3lims_dbutils/pull/18)] / \[[ISSUE#573](https://github.com/ehb54/ultrascan-tickets/issues/573)]
* **LIMS**: Added a configurable file-creation permission mode for `uslims\_daily\_backup.php` backups (previously fixed at `400`), allowing sites with restrictive CIFS/SMB mount behavior to adjust backup file permissions in `db\_config.php`. \[[DBUTILS#16](https://github.com/ehb54/us3lims_dbutils/pull/16)] / \[[ISSUE#514](https://github.com/ehb54/ultrascan-tickets/issues/514)]

### Deletions

* **LIMS**: Removed obsolete Google site-search code from LIMS because the existing search integration no longer worked reliably. \[[LIMS#50](https://github.com/ehb54/us3lims_dbinst/pull/50)] / \[[NEWINST#12](https://github.com/ehb54/us3lims_newinst/pull/12)] / \[[ISSUE#739](https://github.com/ehb54/ultrascan-tickets/issues/739)] / \[[ISSUE#740](https://github.com/ehb54/ultrascan-tickets/issues/740)] / \[[ISSUE#636](https://github.com/ehb54/ultrascan-tickets/issues/636)]
* **LIMS**: Removed obsolete `partners.php` and `search.php` pages and related navigation links from the LIMS interface. \[[LIMS#52](https://github.com/ehb54/us3lims_dbinst/pull/52)] / \[[ISSUE#795](https://github.com/ehb54/ultrascan-tickets/issues/795)]

## 2025-Q2 Release

### Critical Updates
 * MPI support library `mpich` upgraded from 4.1.1 to 4.2.3. This fixes an issue that can cause analysis jobs to incorrectly report `failed`. [[ISSUE#506](https://github.com/ehb54/ultrascan-tickets/issues/506)]
 
### Security Updates
 * Operating system update for latest patches
    * Operating system upgrade to RedHat 8.10 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.10_release_notes/index)
    * Oracle Linux 8.10 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.10/)

### New Features
 **GMP**: Report weight average values for s, f/f0, MW, and D for each integration range reported in the GMP report. Implemented in [US3#212](https://github.com/ehb54/ultrascan3/pull/212)

**GMP**: Pseudo-3D plot defaults in report settings are changed to only report s vs. f/f0 by default. Implemented in [US3#213](https://github.com/ehb54/ultrascan3/pull/213)

**GMP**: GMP data acquisition will now automatically default to disk import when Optima instruments are not available, or not configured in the LIMS database. GMP workflows using experimental data from disk can now be processed automatically in GMP mode. Implemented in [US3#228](https://github.com/ehb54/ultrascan3/pull/228)

**GUI**: Major overhaul for the Custom Grid GUI module. The latest version has a much improved plot layout, grid simulation, grid generation including for datasets with variable partial specific volumes. The program now supports importing previous custom grids and editing them. The GUI interface is much more user friendly now and more intuitive, and includes grids that support grid points on vertices and in the middle of the grid squares. Implemented in [US3#221](https://github.com/ehb54/ultrascan3/pull/221)

**GUI**: Spectral Analysis and CSV import filter programs now correctly deal wth *dsp files generated by Genesys 10S spectrophotometers, and present a suitableformat for CSV import and conversion. Implemented in [US3#224](https://github.com/ehb54/ultrascan3/pull/224), also in [ISSUE#490](https://github.com/ehb54/ultrascan-tickets/issues/490) and [ISSUE#489](https://github.com/ehb54/ultrascan-tickets/issues/489)

**GUI**: Simulation routine for modeling s, D and f from MW has been reworked to also offer buffer adjustments, and apparent and 20,W corrected hydrodynamic values. Implemented in [US3#223](https://github.com/ehb54/ultrascan3/pull/223)

**GUI**: Added a new feature to select either midpoints or start points of bins in the custom grid program [US3#221](https://github.com/ehb54/ultrascan3/pull/221).

### Bugs fixed
 **Finite Element Simulations**: Fixed memory allocation issue when simulating experimental data in the ASTFEM Simulator GUI [US3#216](https://github.com/ehb54/ultrascan3/pull/216). Described in [ISSUE#480](https://github.com/ehb54/ultrascan-tickets/issues/480)

**GMP**: Report formatting improvements to make sure graphs all fit on one page, including their legend. Implemented in [US3#215](https://github.com/ehb54/ultrascan3/pull/215)

* Sql table bufferlink wouldn't ensure uniqueness for bufferID bufferComponentID pairs. Implemented in [DB#16](https://github.com/ehb54/us3_sql/pull/16)

* Improved compatibility with Dash to Dock/Panel. Implemented in [Roles#10](https://github.com/KJSain/us3lims-roles/pull/10)

* Fixed the issue where the 3D plot window in the species fit program had a fixed size.[US3#227](https://github.com/ehb54/ultrascan3/pull/227)

* Fixed the issue where the Beckman tar.gz converter was unable to parse replicate experiments. [US3#204](https://github.com/ehb54/ultrascan3/pull/204)




## 2025-Q1 Release

### Critical Updates
 * In buffer management, clicking on a buffer or looking at buffer details does not list the components. This was an error introduced when the buffer tables were upgraded. A facility to restore this read-only information was created [DBINST#12](https://github.com/ehb54/us3lims_dbutils/pull/12) and will be run during the upgrade.

### Security Updates
 * Operating system update for latest patches
    * Operating system upgrade to RedHat 8.10 [release notes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/8.10_release_notes/index)
    * Oracle Linux 8.10 [release notes](https://docs.oracle.com/en/operating-systems/oracle-linux/8/relnotes8.10/)
 * **LIMS**: Updates to further prevent SQL injection [DBINST#26](https://github.com/ehb54/us3lims_dbinst/pull/26),[DBINST#27](https://github.com/ehb54/us3lims_dbinst/pull/27)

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
* **GUI**: Documentation updates would fail to build, this has been fixed. [US3#208](https://github.com/ehb54/ultrascan3/pull/208)
* **GUI**: Unneeded dependency removed [US3#210](https://github.com/ehb54/ultrascan3/pull/210) 
* **SOMO** : Trial make I(q) failed when `create average peaks` was previously selected. [SOMO#218](https://github.com/ehb54/ultrascan3/pull/218)

### Performance Updates
* **LIMS**: Retrieving RSS feeds from TACC User News can slow down LIMS job submission when the RSS endpoint is not available (typically in an isolated network). This has been addressed in [[DBINST#40](https://github.com/ehb54/us3lims_dbinst/pull/40)] 

### Enhancements
* **GUI**: The setup of a database connection was improved by striping whitespace, line break characters etc. from the user input, avoiding connection test failures caused by those [US3#181](https://github.com/ehb54/ultrascan3/pull/181)
* **GUI**: Package build for Ubuntu 24.04 binaries [[US3#209](https://github.com/ehb54/ultrascan3/pull/209)] 
* **UTIL**: Verbose description of database schema, function & procedure comparison results [DBUTILS#15](https://github.com/ehb54/us3lims_dbutils/pull/15).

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
 
