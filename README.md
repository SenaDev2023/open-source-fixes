# open-source-fixes
 
Field notes from active open-source C/C++ contribution. OpenDDS · LibreOffice (VCL, Calc, Writer, Gerrit).
 
## Contributions
 
| Project | Bug/Issue ID | Work | Status |
|---|---|---|---|
| OpenDDS | [#5232](https://github.com/OpenDDS/OpenDDS/issues/5232) | [#5351](https://github.com/OpenDDS/OpenDDS/pull/5351): final 8 CDR extraction checks in `Manager::add(DActor)` / `pushImage`, completes UpdateManager. Per review, all 18 failure logs in the file moved from `Error` to `Warning` (recoverable, unreportable) | In review, CI running |
| OpenDDS | [#5232](https://github.com/OpenDDS/OpenDDS/issues/5232) | [#5339](https://github.com/OpenDDS/OpenDDS/pull/5339): validate-before-push at 6 `pushImage()` / SeqGuard sites | Merged, ships in 3.35.0 |
| OpenDDS | [#5232](https://github.com/OpenDDS/OpenDDS/issues/5232) | [#5275](https://github.com/OpenDDS/OpenDDS/pull/5275): first 4 CDR extraction checks in UpdateManager | Merged |
| LibreOffice | [tdf#98856](https://bugs.documentfoundation.org/show_bug.cgi?id=98856) | VCL fix · [Gerrit change](https://gerrit.libreoffice.org/c/core/+/201201) | Fixed in 26.8.0 |
 
UpdateManager progress: 18 of 18 unchecked `cdr >>` sites addressed (10 merged, 8 in review).
 
## In Flight
 
| Project | Work | Status |
|---|---|---|
| OpenDDS | #5351 review: move recoverable, unreportable deserialization failures from `Error` to `Warning` log level, per the dev guidelines | Pushed (72c32de), awaiting re-review |
| OpenDDS | #5232 status comment ("UpdateManager: 18/18") once #5351 merges | Queued |
| OpenDDS | Next core area after UpdateManager (transport/multicast or DCPS/RTPS/ICE) | Planning |
 
## Reference Docs
 
- [opendds-include-hierarchy.md](opendds-include-hierarchy.md): OpenDDS's include-ordering convention (most-local to most-system-level), per project dev guidelines
- [libreoffice_field_guide.pdf](libreoffice_field_guide.pdf): onboarding doc for C++ devs new to open-source contribution, built from 6 months of active patches
