# Volvo Diag Pro v60.9.21 UI Fix 3

## Added

- Built-in key, remote, and module sync command templates across the supported architecture modes.
- Expanded diagnostic module catalog and read-only identity checks.
- Vehicle-matched VIDA script import remains available.

## Fixed

- Corrected the submitted build's undefined write-operation method.
- Reset simulator state between special-function checks and corrected the expected wrong-PIN result in the offline self-test.

## Unchanged

- P1, P2, and P3 PIN search code and bundled ESP firmware match the regular Volvo Suite v60.9.21 release.
- The existing $5 single-VIN and $50 72-hour access checks remain. The installer is delivered only after V200 sign-in and paid-access verification on the [Volvo Diag Pro download page](https://downloads.carkeyecu.com/volvo-diag.html).
- Key, remote, and module sync write templates remain in the build.

## Verification

- Windows x86 build, Diag offline self-test, 28 Windows host test programs, installer extraction, and isolated installation checks passed.
- The owner reports testing the added commands. This release build did not perform a new live vehicle write test; coverage depends on the module and adapter.

Installer SHA-256: `ee9011c19c8ef592cf255e0691e5b59c15273ee69c7d41f32a16da1da89df958`

The matching GPLv3 Complete Corresponding Source is freely available in the [UI Fix 3 source release](https://github.com/kaissymarji/star-mobile-downloads/releases/tag/volvodiag-pro-v60.9.21-kvm-uifix3). Source ZIP SHA-256: `d983344dd8f8895c345d7043713ebe414923cc7ec63dce5a0d794423cdbaaa8f`.
