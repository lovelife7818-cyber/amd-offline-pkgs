# amd-offline-pkgs

Offline conda packages for the AMD Physical AI (Zindi) training-data generation,
hosted here because the ModelScope notebook instance cannot reach conda.anaconda.org.

## habitat-sim 0.3.3, headless + Bullet build

File: `habitat-sim-0.3.3-py3.9_headless_bullet_linux_acbe6f4922e68145e401e55c30f9dfea460a3f24.conda`
(202,887,973 bytes), split into 10 MiB parts `hs-bullet-part-00` … `hs-bullet-part-19`.

Reassemble and verify:

```
cat hs-bullet-part-* > habitat-sim-0.3.3-py3.9_headless_bullet_linux_acbe6f4922e68145e401e55c30f9dfea460a3f24.conda
sha256sum habitat-sim-0.3.3-py3.9_headless_bullet_linux_acbe6f4922e68145e401e55c30f9dfea460a3f24.conda
# expected: 9e36540385b6dd7749ecf0707513c68762eb0abe9455b2f2214bc4ac2030c596
```

Source: https://conda.anaconda.org/aihabitat/linux-64/ (official aihabitat channel).
Same pinned version 0.3.3 as the competition kit requires, Bullet-enabled build variant.
