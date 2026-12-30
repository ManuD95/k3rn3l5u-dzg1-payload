# K3rn3L5U KernelSU v3.2.5 payload for SM-S928B / S928BXXS6DZG1

Root My Galaxy Next payload source for the renamed K3rn3L5U manager
(`com.k3rn3l5u.manager`, signed v2-only with certificate SHA-256
`78fcf9e41b647efa9fbc33d0abe1e862b1ff1c91bc6cdd71d61343b5c88d352d`).

Add this payload source in Root My Galaxy Next:
**Settings -> Payload Management -> Payload Sources -> Add**
`ManuD95/k3rn3l5u-dzg1-payload`, branch `main`.

Then pick:
`Galaxy S24 Ultra (International) | DZG1 | KernelSU 3.2.5 (K3rn3L5U manager)`
(payload id `e3q-S928BXXS6DZG1-k3rn3l5u`).

Files:
- `kernelsu/android14-6.1_kernelsu-e3q-S928BXXS6DZG1-k3rn3l5u.ko`
  Standalone Samsung KDP/RKP/DEFEX-patched KernelSU v3.2.5 module built with:
  - `KSU_EXPECTED_SIZE=0x35c`
  - `KSU_EXPECTED_HASH=78fcf9e41b647efa9fbc33d0abe1e862b1ff1c91bc6cdd71d61343b5c88d352d`
  - `KSU_MANAGER_PACKAGE=com.k3rn3l5u.manager`
  - vermagic `6.1.145-android14-11-33419968-abS928BXXS6DZG1`
- `kernelsu/ksud-e3q-S928BXXS6DZG1-k3rn3l5u`
  aarch64 `ksud` with the module above embedded.
- `artifacts/e3q-S928BXXS6DZG1/cve-2026-43499-app-diag.so`
  Unmodified exploit half from `7AKMM/rmg-payloads-e3q-dzg1`.
- `support/targets-v3.json`
  Root My Galaxy Next payload feed.

Keep the custom `ksud` and custom `.ko` together; do not mix either with stock
Root My Galaxy payloads.
