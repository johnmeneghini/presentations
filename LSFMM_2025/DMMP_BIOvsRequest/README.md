<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright (C) 2026 John Meneghini <john.a.meneghini@gmail.com> All rights reserved. -->
# Test Results

This repository contains the preliminary test results and measurements from the Red Hat IO Performance lab.

These tests were written and the results prepared by Samuel Petrovic <spetrovi@redhat.com>.

Samuel gets all of the credit for this work.

## To publish these results:

```
cd ..
rm DMMP_BIOvsRequest.tgz
tar --exclude="DMMP_BIOvsRequest/.git" --exclude="DMMP_BIOvsRequest/README.md" --exclude="DMMP_BIOvsRequest/notes.txt" -cvzf DMMP_BIOvsRequest.tgz DMMP_BIOvsRequest/
kinit jmeneghi@IPA.REDHAT.COM
scp DMMP_BIOvsRequest.tgz jmeneghi@people.redhat.com:public_html/LSFMM_2025
```

Then ssh to jmeneghi@people.redhat.com and untar the tarball.

