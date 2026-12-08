# SM-F731B — F731BXXS6FZC2

Galaxy Z Flip5 (`b5q`), Android 16, kernel
`5.15.178-android13-8-31998796-abF731BXXS6FZC2`.
This experimental profile is based on the GZF1 Flip5 profile in PR #358.
It must be built against that branch until the GZF1 changes are merged.

## Device result

On the exact firmware, the `SLIDE_SOURCE=tracefs` path reached configfs and
physical read/write, then root UMH. An independently checked root helper
returned UID 0. KernelSU v3.2.5 subsequently loaded as a module and `su -c id`
returned `uid=0(root)` with context `u:r:ksu:s0`; SELinux was `Enforcing`.
The Manager was installed and its install log returned success.

This is a per-boot result. The bootloader remained locked (`green` verified
boot), and the module disappeared on reboot. The KernelSU module was built
for the later GZF1 kernel (5.15.189) and its `vermagic` was adjusted for
FZC2 (5.15.178). One successful load establishes a usable proof of concept,
not full hook compatibility or sustained stability. Do not treat that module
as an exact-build release.

## Reproducibility and risk

The tested payload used a 70 ms coarse FOPS route delay, tracefs slide, one
exploit attempt, and no ashmem open after a failed writer return. Earlier
variants caused two kernel panics (`try_module_get` and
`rt_mutex_adjust_prio_chain`). Other attempts also failed cleanly. The race
has not been measured for repeated-run success, and the complete replay after
a reboot has not yet been tested.

Build with `make TARGET=b5q-F731BXXS6FZC2 all` using the Android NDK. The
target header is tied to this exact kernel image and build fingerprint; do
not use it on GZF1, GZG1, or another FZC2 variant without checking offsets.
The generated physical fingerprint is included but was not exercised on
device; the successful route used tracefs.

## Persistence

Late-loading KernelSU preserves root for the current boot only. On the tested
locked device, an ordinary modified boot image cannot be used for startup
integration under verified boot. Re-running the exploit after each boot is
the presently demonstrated path to regain root. A device-side or PC-side
automatic replay would still be a new exploit run and needs its own testing;
it would not make the kernel modification persist across reboot.

The device logs and binaries are deliberately excluded from this source
change. They can be supplied privately to maintainers for review after
removing device identifiers and runtime addresses.
