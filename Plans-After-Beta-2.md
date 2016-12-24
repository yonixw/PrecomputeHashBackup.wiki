# Top Issues found with beta 2 [f01e252](https://github.com/yonixw/PrecomputeHashBackup/commit/f01e2526c6a55ddf93bc97780547f52c1c557ed4)
## (1) Skips has no handling
For now we add new step (3.5) that will try to upload skipped files from last process and from recent upload step (3).
If failed\skipped again, will wait for next backup process.

## (2) Duplicates in PushBullets notes
Still trying to figure out who is in fault, me or the service. Tried some more enforcment to stop timers and background workers as soon as possible.

## Sync to OneDrive
OneDrive need write access to the folder that you are trying to sync. (My guess is to host local db in every folder). Still Open Issue for now. We will handle it after beta 3.