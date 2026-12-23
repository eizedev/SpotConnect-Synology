# Pull Request

## Summary

<!-- What does this change, and why? -->

## For users

<!-- What do they notice? What breaks, and what do they have to do? Delete if nothing. -->

## How it was tested

<!--
How did you verify this? If you tested on real hardware, say which model and
DSM/SRM version - platform behaviour in this project has repeatedly turned out
to differ from what seemed like a reasonable assumption, particularly between
DSM and SRM.
-->

## Checklist

- [ ] `cd src/dsm7 && make shellcheck` passes
- [ ] Package builds (`ARCH=<arch> make clean build`)
- [ ] `tests/validate_spk.sh` passes against the built package
- [ ] Tested on real hardware, or explicitly not (say which)
- [ ] `CHANGELOG.md` updated, if this changes behaviour users can notice
- [ ] Reviewed by someone who did not write it
