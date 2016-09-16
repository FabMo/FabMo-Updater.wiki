## Update Concepts

The updater has a number of design goals, and might be better labeled the "FabMo Agent" - in addition to essential software update functions, it also manages network interfaces, performs system maintenance tasks, loads firmware and collates and reports various software version identifiers.

### Update Concepts

The mechanics of an actual update should be as follows:

 * Updates should be able to be conducted with or without a network connection
 * Updates should be able to be initiated by the user, or happen automatically
 * Automatic updates should require user consent
 * Updates should be checked for consistency when applied (Some kind of MD5 sum or hash)
 * System functions affected by an update should be inaccessible while the update is conducted
 * Updates should not perturb user configuration values if they don't have to
 * Updates may perturb user configuration values if a compatibility-breaking change is introduced
 * Updater should be able to update itself
 * A failed update should result in a restoration to the previous factory state (or the most recently updated state?)
 * Update packages should not be generic scripts that can perform any function (constrained function to actual updates only)