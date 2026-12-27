# Volvo Diag Pro v60.9.21 UI Fix 3 — maintenance update

## Fixed in this build

- Adjusted the Diag layout for smaller windows and display scaling.
- Moved long-running diagnostic actions off the main window so controls remain responsive.
- Improved P1/P2 VIN handling when a CEM has no electronic VIN, using the live ECM VIN when available and allowing technician entry where needed.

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

For a P1/P2 CEM without an electronic VIN, a technician-entered VIN is checked against paid access but cannot be electronically matched to that CEM. Enter the VIN of the vehicle being serviced.

## Verification

- Windows x86 build, Diag offline self-test, 28 Windows host test programs, installer extraction, and isolated installation checks passed.
- The owner reports testing the added commands. This release build did not perform a new live vehicle write test; coverage depends on the module and adapter.

Installer SHA-256: `f23085bc26608ca1af895d4d01184273f7a2b646f34417bc7a0ff8681ee0cf0d`

The matching GPLv3 Complete Corresponding Source is available to recipients without charge through Star Mobile Service support. Source ZIP SHA-256: `0e4901a57faa980b74a509df7df829fc48ad875516fc929d7015026fbefbc610`.
