# GitOps Reconcile Journal · 2026-11

## 2026-11-08T19:39:20+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:42515038625:1 -->

Latest completed Action: success at 2026-11-08T19:33:08Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/42515038625. Inspection: https://github.com/re8ch/service-backend/actions/runs/42516097185.
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-tenant-runtime-ai-operations sha256:54ea61b32954afc9e045ec8f33024432000da16f064620d95bf13f47aeb3027d healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `5a326859769eb522df22732af5048e6315ede43d`
- Source run: `42515038625` (attempt 1)
- Dedupe key: `re8ch/service-backend:42515038625:1`

## 2026-11-08T19:40:33+00:00 · re8ch/identity-gitops

<!-- reconcile:re8ch/identity-gitops:42501701080:1 -->

Latest completed Action: success at 2026-11-08T17:10:22Z; release evidence: Healthy. Evidence: https://github.com/re8ch/identity-gitops/actions/runs/42501701080. Inspection: https://github.com/re8ch/service-backend/actions/runs/42516097185.
- identity-access-domain-re8ch-ledger sha256:07f4c6c26d46b6b8df6763022919bcf73adc873cd8afaf8e63ff1e4b76262493 applied health=healthy
- identity-access-domain-supabase-identity sha256:8f7984bee7bc7009649b8fbf8bf2bb3f45d209064f7af3a327654bc3b83033ba applied health=healthy
- identity-access-domain-tenant-infrastructure sha256:32ed8e81e362ad31da5ec90675e50a360d952a3c962601696ef0ec3397da5767 applied health=healthy
- identity-access-domain-supabase-pg-re8ch sha256:b5266a08df7f17a9ab780dc6b98eb862953a7fa2175e65c6bab09424042b7603 applied health=healthy
- identity-access-domain-opensandbox-system sha256:aaba9549c0ae8fa9a05320a46b60f950ee0431134359c1c58c0a324ee9952e0b applied health=healthy
- identity-access-domain-re8ch-secretary sha256:d10e741a3ac09f5636eb614d6456d5b280ca68687dc2932a67ba4ef920228d41 applied health=healthy
- identity-access-domain-payments sha256:2f8dabe287afea49a2ab4927f6dd7d84a1a240931cee612be5b8196301022d24 applied health=healthy
- identity-access-domain-auth sha256:8cd7eec00f517ce0324bf81b1a9b85e802359c3fc24fbf697d8149aee1b6c624 applied health=healthy

- Source: `re8ch/identity-gitops`
- State: `Healthy`
- Action: `Reconcile`
- Revision: `3483f1219ee1f21c4ec47ba1037c67ee8d69b25d`
- Source run: `42501701080` (attempt 1)
- Dedupe key: `re8ch/identity-gitops:42501701080:1`

## 2026-11-08T20:23:03+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:7b479ff0-d962-11f1-8493-a028a370c747:42131164155 -->

Latest completed Action: success at 2026-11-05T23:48:33Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/42131164155. Inspection: https://github.com/re8ch/service-backend/actions/runs/42519772341.
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 aligned health=receipt readback
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 aligned health=receipt readback
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 aligned health=receipt readback
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 aligned health=receipt readback
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 aligned health=receipt readback
- main-tenant-runtime-ai-operations sha256:54ea61b32954afc9e045ec8f33024432000da16f064620d95bf13f47aeb3027d aligned health=receipt readback
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 aligned health=receipt readback
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 aligned health=receipt readback
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb aligned health=receipt readback
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 aligned health=receipt readback
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed aligned health=receipt readback
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 aligned health=receipt readback
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a aligned health=receipt readback

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `f4dface2b8c49350271588ca6dcbb6b8f6c85ab0`
- Source run: `42131164155` (attempt 1)
- Dedupe key: `re8ch/service-backend:7b479ff0-d962-11f1-8493-a028a370c747:42131164155`
- Release: `435781500`
- Kubernetes receipt: `gitops-events/release-7b479ff0-d962-11f1-8493-a028a370c747`

## 2026-11-09T10:27:01+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:42583098495:1 -->

Latest completed Action: failure at 2026-11-09T08:06:18Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/42583098495. Inspection: https://github.com/re8ch/service-backend/actions/runs/42600936653.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `27f02d243616568268a4aaa2a0f0e6daf7e747d5`
- Source run: `42583098495` (attempt 1)
- Dedupe key: `re8ch/service-backend:42583098495:1`

## 2026-11-09T21:02:31+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:42695798197:1 -->

Latest completed Action: failure at 2026-11-09T20:46:29Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/42695798197. Inspection: https://github.com/re8ch/service-backend/actions/runs/42698643164.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `ca0ef4f7e83f9b015d62b3453a196aa3d52a82bd`
- Source run: `42695798197` (attempt 1)
- Dedupe key: `re8ch/service-backend:42695798197:1`

## 2026-11-10T11:43:09+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:42794126147:1 -->

Latest completed Action: success at 2026-11-10T10:01:16Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/42794126147. Inspection: https://github.com/re8ch/service-backend/actions/runs/42809710898.
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:19c6230d6d88fd638135d26de26b6ed508a720f84e088095266b40cde42d5146 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `5e604b38208ce82a896725e588e237e19712386d`
- Source run: `42794126147` (attempt 1)
- Dedupe key: `re8ch/service-backend:42794126147:1`

## 2026-11-10T18:55:18+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:42831268350:1 -->

Latest completed Action: cancelled at 2026-11-10T14:15:01Z; release evidence: Unknown. Evidence: https://github.com/re8ch/service-backend/actions/runs/42831268350. Inspection: https://github.com/re8ch/service-backend/actions/runs/42880002621.
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-tenant-runtime-ai-operations sha256:19c6230d6d88fd638135d26de26b6ed508a720f84e088095266b40cde42d5146 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=unknown
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `aaeff6624242b49a695f2e5eed8ea52637723856`
- Source run: `42831268350` (attempt 1)
- Dedupe key: `re8ch/service-backend:42831268350:1`

## 2026-11-11T14:08:33+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:42982019748:1 -->

Latest completed Action: success at 2026-11-11T07:58:10Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/42982019748. Inspection: https://github.com/re8ch/service-backend/actions/runs/43035575048.
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:19c6230d6d88fd638135d26de26b6ed508a720f84e088095266b40cde42d5146 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `e727e7984b98b95affa06a15ac4622adaa0f4122`
- Source run: `42982019748` (attempt 1)
- Dedupe key: `re8ch/service-backend:42982019748:1`

## 2026-11-12T10:15:30+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43182561645:1 -->

Latest completed Action: success at 2026-11-12T08:32:09Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/43182561645. Inspection: https://github.com/re8ch/service-backend/actions/runs/43198683446.
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:19c6230d6d88fd638135d26de26b6ed508a720f84e088095266b40cde42d5146 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `cd9d401445610fbf7ec19117d97f2ad5b6a89ee9`
- Source run: `43182561645` (attempt 1)
- Dedupe key: `re8ch/service-backend:43182561645:1`

## 2026-11-13T12:41:13+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43390319426:1 -->

Latest completed Action: failure at 2026-11-13T08:11:55Z; release evidence: Failed. Evidence: https://github.com/re8ch/service-backend/actions/runs/43390319426. Inspection: https://github.com/re8ch/service-backend/actions/runs/43427231031.
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:19c6230d6d88fd638135d26de26b6ed508a720f84e088095266b40cde42d5146 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 failed health=unknown
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `6cb774928fc4c6314ee4fd4c4574221e1b497f22`
- Source run: `43390319426` (attempt 1)
- Dedupe key: `re8ch/service-backend:43390319426:1`

## 2026-11-14T14:29:31+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43572002776:1 -->

Latest completed Action: failure at 2026-11-14T07:47:19Z; release evidence: Failed. Evidence: https://github.com/re8ch/service-backend/actions/runs/43572002776. Inspection: https://github.com/re8ch/service-backend/actions/runs/43605101081.
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 failed health=unknown
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `75d649a7e6e837422d59531c00aaa65653db9da6`
- Source run: `43572002776` (attempt 1)
- Dedupe key: `re8ch/service-backend:43572002776:1`

## 2026-11-15T10:43:10+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43691992117:1 -->

Latest completed Action: failure at 2026-11-15T08:01:55Z; release evidence: Failed. Evidence: https://github.com/re8ch/service-backend/actions/runs/43691992117. Inspection: https://github.com/re8ch/service-backend/actions/runs/43705408714.
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 failed health=unknown
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `e241c43076b2922978a2f67fea17ffc1dd39bf86`
- Source run: `43691992117` (attempt 1)
- Dedupe key: `re8ch/service-backend:43691992117:1`

## 2026-11-15T22:03:39+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43691992117:2 -->

Latest completed Action: failure at 2026-11-15T20:47:12Z; release evidence: Failed. Evidence: https://github.com/re8ch/service-backend/actions/runs/43691992117. Inspection: https://github.com/re8ch/service-backend/actions/runs/43767082504.
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 failed health=unknown

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `e241c43076b2922978a2f67fea17ffc1dd39bf86`
- Source run: `43691992117` (attempt 2)
- Dedupe key: `re8ch/service-backend:43691992117:2`

## 2026-11-16T09:31:26+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43828018165:1 -->

Latest completed Action: failure at 2026-11-16T08:17:02Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/43828018165. Inspection: https://github.com/re8ch/service-backend/actions/runs/43840479948.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `e77aff396f7bf0d93717f3db34bece27f9f3c21e`
- Source run: `43828018165` (attempt 1)
- Dedupe key: `re8ch/service-backend:43828018165:1`

## 2026-11-16T19:49:45+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:43871652101:1 -->

Latest completed Action: success at 2026-11-16T13:19:49Z; release evidence: Degraded. Evidence: https://github.com/re8ch/service-backend/actions/runs/43871652101. Inspection: https://github.com/re8ch/service-backend/actions/runs/43943350155.
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 degraded health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `fe3937928f26d772483005fad4bff4bd9643596f`
- Source run: `43871652101` (attempt 1)
- Dedupe key: `re8ch/service-backend:43871652101:1`

## 2026-11-17T11:15:18+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:44054048670:1 -->

Latest completed Action: failure at 2026-11-17T09:30:41Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/44054048670. Inspection: https://github.com/re8ch/service-backend/actions/runs/44072315374.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `67f351ad9380ad3304ed2dc96e9dc940684d6507`
- Source run: `44054048670` (attempt 1)
- Dedupe key: `re8ch/service-backend:44054048670:1`

## 2026-11-18T10:40:35+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:44268376360:1 -->

Latest completed Action: success at 2026-11-18T08:52:13Z; release evidence: Degraded. Evidence: https://github.com/re8ch/service-backend/actions/runs/44268376360. Inspection: https://github.com/re8ch/service-backend/actions/runs/44287584491.
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 degraded health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `67f351ad9380ad3304ed2dc96e9dc940684d6507`
- Source run: `44268376360` (attempt 1)
- Dedupe key: `re8ch/service-backend:44268376360:1`

## 2026-11-19T18:12:24+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:44491153526:1 -->

Latest completed Action: failure at 2026-11-19T09:12:58Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/44491153526. Inspection: https://github.com/re8ch/service-backend/actions/runs/44585275193.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `f6c0fb93cfc83f7542c42d30b62ea4b000c57e06`
- Source run: `44491153526` (attempt 1)
- Dedupe key: `re8ch/service-backend:44491153526:1`

## 2026-11-20T16:32:03+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:44704067339:1 -->

Latest completed Action: success at 2026-11-20T08:58:31Z; release evidence: Degraded. Evidence: https://github.com/re8ch/service-backend/actions/runs/44704067339. Inspection: https://github.com/re8ch/service-backend/actions/runs/44774269992.
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:b76a4942d48941254477ddd30b935e40393d1d07fbd4ec77f8c8dfe1a04cd887 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-headlamp sha256:a9aa6774ef4403811a7b6a477881e45fbd2d62f76a60d89cfced153d7a053120 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 degraded health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `7a65a15d126a0063191267a21dc6c3f7d389c835`
- Source run: `44704067339` (attempt 1)
- Dedupe key: `re8ch/service-backend:44704067339:1`

## 2026-11-21T11:45:38+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:44884370560:1 -->

Latest completed Action: failure at 2026-11-21T08:42:48Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/44884370560. Inspection: https://github.com/re8ch/service-backend/actions/runs/44900607477.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `8fdcb9df8bc191881057d6b70ba1281575816a4f`
- Source run: `44884370560` (attempt 1)
- Dedupe key: `re8ch/service-backend:44884370560:1`

## 2026-11-22T11:57:23+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:45001011124:1 -->

Latest completed Action: success at 2026-11-22T08:21:29Z; release evidence: Degraded. Evidence: https://github.com/re8ch/service-backend/actions/runs/45001011124. Inspection: https://github.com/re8ch/service-backend/actions/runs/45019790855.
- main-operations-ui-cluster-bootstrap sha256:f35bbc132a4a8acf42d8a17c8be10f6403ae9d53a9d0f5ef0e6b257b768040cc healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-headlamp sha256:dccbe650e54d5874a3e9fdc8fca360d9519da80af4e677647541b9742b951957 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:4ab94b0a998ffdd319b5bccd390a37923ce94c345500f01bf5f4884b52ae7f91 degraded health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `42fdbb14285b646b34ef677e59769136cae19bf9`
- Source run: `45001011124` (attempt 1)
- Dedupe key: `re8ch/service-backend:45001011124:1`

## 2026-11-23T20:23:03+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:45144607938:1 -->

Latest completed Action: success at 2026-11-23T09:30:51Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/45144607938. Inspection: https://github.com/re8ch/service-backend/actions/runs/45258738636.
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:f35bbc132a4a8acf42d8a17c8be10f6403ae9d53a9d0f5ef0e6b257b768040cc healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-operations-ui-headlamp sha256:d80ee0a364137dae19fac15254ce1dfffa9dbc94a50ad9bce5e6cc44eff4909a healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-tenant-runtime-ai-operations sha256:ae4a1434e067c895179287a68e1b0cd6cde241032a422d019d0aaa508caf09f0 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `e443b5c72b74a53e15c2403d440beb518bd2ec74`
- Source run: `45144607938` (attempt 1)
- Dedupe key: `re8ch/service-backend:45144607938:1`

## 2026-11-24T15:46:06+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:45380082888:1 -->

Latest completed Action: failure at 2026-11-24T11:34:09Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/45380082888. Inspection: https://github.com/re8ch/service-backend/actions/runs/45429266893.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `5e0fc0840ff67f65c02075cc32fd33678d0f99bf`
- Source run: `45380082888` (attempt 1)
- Dedupe key: `re8ch/service-backend:45380082888:1`

## 2026-11-25T19:10:15+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:45589733176:1 -->

Latest completed Action: failure at 2026-11-25T10:15:30Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/45589733176. Inspection: https://github.com/re8ch/service-backend/actions/runs/45682480984.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `27d240d106b487157006ca2548c67590d0ee6894`
- Source run: `45589733176` (attempt 1)
- Dedupe key: `re8ch/service-backend:45589733176:1`

## 2026-11-26T11:09:39+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:45793561493:1 -->

Latest completed Action: success at 2026-11-26T09:54:55Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/45793561493. Inspection: https://github.com/re8ch/service-backend/actions/runs/45807968259.
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:f35bbc132a4a8acf42d8a17c8be10f6403ae9d53a9d0f5ef0e6b257b768040cc healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-operations-ui-headlamp sha256:d80ee0a364137dae19fac15254ce1dfffa9dbc94a50ad9bce5e6cc44eff4909a healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-tenant-runtime-ai-operations sha256:0dacd6d80cb675c969dcdf00642afc6fd5d5516e1ae15fef20779f897571312a healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `c8a5c3b56e6f7a180fb17dcb92b6f0c3379f0813`
- Source run: `45793561493` (attempt 1)
- Dedupe key: `re8ch/service-backend:45793561493:1`

## 2026-11-27T12:03:57+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:45975991271:1 -->

Latest completed Action: success at 2026-11-27T10:00:55Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/45975991271. Inspection: https://github.com/re8ch/service-backend/actions/runs/45995494804.
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-headlamp sha256:d80ee0a364137dae19fac15254ce1dfffa9dbc94a50ad9bce5e6cc44eff4909a healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:f35bbc132a4a8acf42d8a17c8be10f6403ae9d53a9d0f5ef0e6b257b768040cc healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-tenant-runtime-ai-operations sha256:f45bf4f3978fe1ee168dd221c87e6429624513d438ed97eb5e8d635e4b1a5257 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `0c24d5972cebb7c3e742559913dacebff0b6a36e`
- Source run: `45975991271` (attempt 1)
- Dedupe key: `re8ch/service-backend:45975991271:1`

## 2026-11-28T12:17:48+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:46128144833:1 -->

Latest completed Action: success at 2026-11-28T09:15:30Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/46128144833. Inspection: https://github.com/re8ch/service-backend/actions/runs/46143922523.
- main-operations-ui-cluster-bootstrap sha256:f35bbc132a4a8acf42d8a17c8be10f6403ae9d53a9d0f5ef0e6b257b768040cc healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-operations-ui-headlamp sha256:d80ee0a364137dae19fac15254ce1dfffa9dbc94a50ad9bce5e6cc44eff4909a healthy health=healthy
- main-tenant-runtime-ai-operations sha256:f45bf4f3978fe1ee168dd221c87e6429624513d438ed97eb5e8d635e4b1a5257 healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `b4fcd3e7edfafd86127e930a66e5029abeadc912`
- Source run: `46128144833` (attempt 1)
- Dedupe key: `re8ch/service-backend:46128144833:1`

## 2026-11-29T09:27:02+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:46244459926:1 -->

Latest completed Action: success at 2026-11-29T09:09:09Z; release evidence: Healthy. Evidence: https://github.com/re8ch/service-backend/actions/runs/46244459926. Inspection: https://github.com/re8ch/service-backend/actions/runs/46247445301.
- main-operations-ui-kube-system sha256:23d6332dae80197e55c87f068dc337f2b29dd1e978e152c7650042a8750f3110 healthy health=healthy
- main-data-storage-cluster-bootstrap sha256:753327a3e7ba369003a37958c545321ba83a9fd1e4f7cfb9e21e5fd7266578bb healthy health=healthy
- main-tenant-runtime-ai-operations sha256:f45bf4f3978fe1ee168dd221c87e6429624513d438ed97eb5e8d635e4b1a5257 healthy health=healthy
- main-operations-ui-cluster-bootstrap sha256:f35bbc132a4a8acf42d8a17c8be10f6403ae9d53a9d0f5ef0e6b257b768040cc healthy health=healthy
- main-data-storage-cloud-disk sha256:167c204f03928f4eefa72aa8837350692521cef0c0945d2ea84ed04d667d0589 healthy health=healthy
- main-tenant-runtime-scheduler-system sha256:ae1663709e4010bc119287f7d666d04bc3e5db263577c1c88e63e9302f4a8887 healthy health=healthy
- main-operations-ui-studio-toolkit sha256:574598f7574e1df9e47dabbafa4db56b42341d04216cb34b8065fba0738f7a2a healthy health=healthy
- main-tenant-runtime-platform-bootstrap-admission sha256:82d58714c879e0f7d8e7fbd91cfd62752ac359a7f54cf17cebc0afc5d2a92e0b healthy health=healthy
- main-data-storage-pigsty-external sha256:2e91fca300ec00510b4f7d6e78a8c496951495709e1f3a5d06a2d82dee630735 healthy health=healthy
- main-data-storage-ops sha256:f6f588dfd010742cf2894c5443011719d237556cad2342a4a98452555e553d12 healthy health=healthy
- main-commerce-billing-cluster-bootstrap sha256:ddf477c4211ce120f7381f3b6a0a6dcf379f6ceda1275074292bf88f652d98a6 healthy health=healthy
- main-operations-ui-headlamp sha256:d80ee0a364137dae19fac15254ce1dfffa9dbc94a50ad9bce5e6cc44eff4909a healthy health=healthy
- main-tenant-runtime-cluster-bootstrap sha256:5a89c3f69fbc470c121ff135b326a5c7b7ff9354c843c83c5a37928572e041d8 healthy health=healthy
- main-tenant-runtime-scheduling-system sha256:63277ff9f03318a40d60ee5816b123f001f31e7ec3bb62dd4c4e85c4bf55f2ed healthy health=healthy

- Source: `re8ch/service-backend`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `a5efb4d3f9f59a0155a54b3b4faabd6f81766a55`
- Source run: `46244459926` (attempt 1)
- Dedupe key: `re8ch/service-backend:46244459926:1`

## 2026-11-30T22:26:04+00:00 · re8ch/service-backend

<!-- reconcile:re8ch/service-backend:46394976884:1 -->

Latest completed Action: failure at 2026-11-30T10:13:15Z; release readback unavailable. Evidence: https://github.com/re8ch/service-backend/actions/runs/46394976884. Inspection: https://github.com/re8ch/service-backend/actions/runs/46527003706.

- Source: `re8ch/service-backend`
- State: `Failed`
- Action: `Observe Only`
- Revision: `06b5a196c65984cd53e13dc64380bb8415aedd19`
- Source run: `46394976884` (attempt 1)
- Dedupe key: `re8ch/service-backend:46394976884:1`

