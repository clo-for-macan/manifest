# PenguinOS for Macan and Macanc

Macan is the global OnePlus 15R. Macanc is the China OnePlus Ace 6T.

Initialize an empty Android source directory with the tested commit snapshot.

```sh
repo init -u https://github.com/clo-for-macan/manifest -b penguin-17 \
  -m penguin-17-lock.xml --git-lfs --depth=1
repo sync -c --no-tags
source build/envsetup.sh
```

Use `penguin-17.xml` to track the published branches and the original upstream
refs. The locked manifest records the checked-out upstream revisions used by
the port and the published port commits.

The manifests include the device ingredients before lunch. The optional
BuildBuddy client remains a local build tool. Git LFS is required for the
published vendor trees.
