## 2022-Q3 updates

### Critical updates
 * If an administrator submitted analysis jobs as another user using a certain unusual sequence of steps, the models generated would have the wrong ownership (they would belong to the administrator instead of user) making them unusable. 

### Security Updates
 * Operating system update for latest patches
 * Oracle Linux systems - Conversion to RedHat kernel vs Oracle's UEK Kernel
   * due to ongoing bug with Oracle's UEK kernel  

### Bug Fixes
 * Repeated emails on timeouts
 * Queue viewer delete job logic redone

### New features
 * Configurable run and submit timeouts for analysis jobs
 * Support for Discrete Model GA Monte Carlo Parallel Threads 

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
 * An option added in the GMP Autoflow framework to mark run as 'failed' and restart from acquisition phase and proceed through all stages; helpful when run stuck/failed for any (stage-specific) reason; does not require creation of new protocol and restarting from scratch.  
