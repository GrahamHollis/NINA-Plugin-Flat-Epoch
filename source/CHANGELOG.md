# Flat Epoch

## 1.1.0.0 2026-12-08
* Fixed: KeyNotFoundException on 'FILTER' when the epoch folder contains files without key labels in their names (platesolve_log.csv, desktop.ini, Thumbs.db, ...) - such files are no longer counted as captured combinations (GitHub issue #1)
* Fixed: NullReferenceException when a light combination names a filter that is not in the active profile's filter wheel - the combination is now skipped with a clear error naming the filter
* Fixed: NullReferenceException when no trained flat exposure exists for a combination's filter/binning - the combination is skipped with an error and a notification telling the user to train flats first (previously crashed on first run before any flats were trained)
* Fixed: epoch directory matching is now boundary-exact - "EPOCH_1" no longer matches "EPOCH_10" directories. Only reachable when the epoch counter is reset while older epoch folders remain under the LIGHT tree, but the mismatch would silently contaminate the current epoch's flats with combinations from later epochs
* Fixed: binning tokens rendered as "2x2" by NINA now parse correctly; previously the trained-flat lookup always used 1x1 for binned cameras
* Fixed: epoch no longer advances when every required combination was skipped; the flat panel is also left untouched in that case
* Fixed: IFP validation no longer requires a delimiter after a key_value token — patterns may now end with e.g. `BINNING_$$BINNING$$`, matching what the filename parser already accepts
* Flat panel cover now always restored (open/close handling moved to finally block)
* Epoch advance and progress reset restructured when no FLATs are required
* Shortened plugin description
* New validation: filter names containing '_' or '-' are rejected in Check Flat Epoch Configuration with guidance (such names break filename parsing - e.g. 'L-Pro' parses as 'L')

## 1.0.0.0 2024-05-28 (beta)
* Initial release
  - Epoch via IFP
  - Validation of IFP structure
  - Take Epoch Trained Flats instruction	
  - Progress indicators