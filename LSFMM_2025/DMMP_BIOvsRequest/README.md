<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright (C) 2026 John Meneghini <john.a.meneghini@gmail.com> All rights reserved. -->
# DMMP Performance Tests

DMMP currently supports two different kernel IO interfaces: the BIO
interface (struct bio) and the Request interface (struct request). By
default DMMP uses the Request interface and over the years much work has been
done test and improve the performance of the DMMP Request interface. DMMP can
also be manually configured to use the BIO interface. The DMMP BIO interface is
supported but little work has been done to test and improve its performance.
DMMP is currently the only upstream component which continues to use the
Request interfacefor submitting IO.

At the ALPSS 2024 conference last October we discussed the possibility of
deprecating and eventually removing support the Request interface as kernel
API. Such a change could impact DMMP so I was asked if Red Hat would be willing
to support the effort by measuring the performance of DMMP's BIO interface[3]
and comparing it to its Request based performance. Having such a comparative
performance analysis would be very helpful in determining what further changes
might be needed to move DMMP away from using the Request interface. This would
help with the overall effort to improve BIO interface performance and
eventually remove support for Request based IO as a kernel API.

Here are the preliminary test results and measurements from the Red Hat IO
Performance lab. Presented by John Meneghini <jmeneghi@redhat.com>

[https://people.redhat.com/~jmeneghi/LSFMM_2025/DMMP_BIOvsRequest](https://people.redhat.com/~jmeneghi/LSFMM_2025/DMMP_BIOvsRequest/)

