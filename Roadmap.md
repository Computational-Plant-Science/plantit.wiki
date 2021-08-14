v0.0.23

- ~~workflow contributors list on usage page (#106)~~ [88969af](https://github.com/Computational-Plant-Science/plantit/commit/88969af5ea6b1a86e42af73ee25e04c2494658e5)
- ~~ability to add/remove MIAPPE <-> dataset links (#41)~~ [35323d9](https://github.com/Computational-Plant-Science/plantit/issues/41)
- fix inconsistent spacing in agent user auth menu (#189)

v0.0.24
- downsample PLY file previews (#109)
- data transfers channel for real-time UI updates (#188)
- transfer to CyVerse from task page as background task, accept request then update via channels/websockets
- store file previews on AWS S3 to preserve `portnoy` disk space

v0.0.25

- pinned datasets (#127)
- pinned workflows (#128)
- private workflow sharing (#144)
- editable workflow configuration (#70)
- editable agent configuration (#180)
- configurable read/write permissions for dataset sharing (#47)

v0.0.26

- experimental image annotations (#100)
- DUO-protected agents? (unclear if this is feasible yet)
- persist recent task configs to Redis to allow restarts even after logout/log back in (then re-enable restart)
- ...