<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/banner-dark.svg">
    <img alt="Abhishek Agarwal: compilers, cloud native, open source" src="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/banner-light.svg" width="100%">
  </picture>
</p>

I love working on compilers, mostly [p4c](https://github.com/p4lang/p4c), and I'm a member of [p4lang](https://github.com/p4lang) and [volcano-sh (CNCF)](https://github.com/volcano-sh). <br>
[118 pull requests merged](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aaeron-gh+repo%3Ap4lang%2Fp4c+repo%3Avolcano-sh%2Fkthena+repo%3Avolcano-sh%2Fvolcano+repo%3Athanos-io%2Fthanos+repo%3Ap4lang%2Fopen-p4studio+repo%3Ap4lang%2Fbehavioral-model&type=pullrequests) across CNCF and P4 projects, [all listed below](#merged-pull-requests).<br>
Solved 800+ DSA problems, [Codeforces](https://codeforces.com/profile/abhishek_agarwal) and an 🏅ICPC Asia West Regionalist’26.<br>
Founder's Office at PPR Capital.

Now building:

- [Partlore](https://github.com/aeron-playground/Partlore), an offline pinout app for Android
- [Opentrail](https://github.com/aeron-playground/Opentrail), an open-source social trading app on Solana ([docs](https://opentrail.mraeron.tech))
- [gh-watch](https://github.com/aeron-playground/gh-watch), GitHub repos and people at a glance, in the terminal and the [Omarchy](https://omarchy.org) bar ([site](https://aeron-playground.github.io/gh-watch/))
- [mraeron.tech](https://mraeron.tech), my portfolio, with an [Ubuntu desktop](https://mraeron.tech/desktop/) that runs in the browser ([code](https://github.com/aeron-gh/portfolio-un))

<p>
  <a href="https://mraeron.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-portfolio-dark.svg"><img alt="Portfolio" src="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-portfolio-light.svg"></picture></a>
  <a href="https://linkedin.com/in/aeron-li"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-linkedin-dark.svg"><img alt="LinkedIn" src="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-linkedin-light.svg"></picture></a>
  <a href="mailto:agab0323@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-email-dark.svg"><img alt="Email" src="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-email-light.svg"></picture></a>
  <a href="https://github.com/aeron-playground"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-playground-dark.svg"><img alt="Playground" src="https://raw.githubusercontent.com/aeron-gh/aeron-gh/main/assets/btn-playground-light.svg"></picture></a>
</p>

## Merged pull requests

<details>
<summary><b>p4lang/p4c</b>, the P4 compiler: 56</summary>

| Merged | Pull request | |
| --- | --- | --- |
| 2026-12-24 | [\[P4TC\] Put named arguments in parameter order](https://github.com/p4lang/p4c/pull/6229) | #6229 |
| 2026-12-24 | [\[P4Testgen\] Handle variable-offset slices](https://github.com/p4lang/p4c/pull/6203) | #6203 |
| 2026-12-24 | [Put named arguments in parameter order for eBPF and uBPF](https://github.com/p4lang/p4c/pull/6202) | #6202 |
| 2026-12-24 | [Format the original source in p4fmt](https://github.com/p4lang/p4c/pull/6103) | #6103 |
| 2026-12-22 | [\[P4TC\] Handle nine-byte and zero-width header fields](https://github.com/p4lang/p4c/pull/6227) | #6227 |
| 2026-12-21 | [Emit parser error codes in BMv2 PNA JSON](https://github.com/p4lang/p4c/pull/6199) | #6199 |
| 2026-12-17 | [Apply the ToP4 indent width to a caller's builder](https://github.com/p4lang/p4c/pull/6100) | #6100 |
| 2026-12-17 | [Fix the inverted -Werror check in bfas](https://github.com/p4lang/p4c/pull/6090) | #6090 |
| 2026-12-17 | [Emit parser error codes in BMv2 PSA JSON](https://github.com/p4lang/p4c/pull/6048) | #6048 |
| 2026-12-15 | [Fix two copy-paste defects in the tofino backend](https://github.com/p4lang/p4c/pull/6089) | #6089 |
| 2026-12-15 | [Make ToP4 indentation and alignment configurable](https://github.com/p4lang/p4c/pull/6060) | #6060 |
| 2026-12-10 | [Add a midend pass to remove dead setInvalid() calls on local headers](https://github.com/p4lang/p4c/pull/5874) | #5874 |
| 2026-12-09 | [Reject ternary/lpm/range match on error-typed table keys](https://github.com/p4lang/p4c/pull/5676) | #5676 |
| 2026-12-04 | [Reject preprocessor options in p4fmt](https://github.com/p4lang/p4c/pull/6038) | #6038 |
| 2026-12-04 | [Reject generic extern fields in structs, headers and unions](https://github.com/p4lang/p4c/pull/6037) | #6037 |
| 2026-11-20 | [ci: start label-gated workflows when the label is added](https://github.com/p4lang/p4c/pull/5991) | #5991 |
| 2026-11-15 | [Avoid null type crashes after a type error](https://github.com/p4lang/p4c/pull/5921) | #5921 |
| 2026-11-14 | [Report non-constant header stack sizes instead of crashing](https://github.com/p4lang/p4c/pull/5939) | #5939 |
| 2026-11-02 | [Handle for-in loops that run zero times](https://github.com/p4lang/p4c/pull/5916) | #5916 |
| 2026-10-18 | [Invalidate union siblings after an extract in FlattenHeaderUnion](https://github.com/p4lang/p4c/pull/5865) | #5865 |
| 2026-10-18 | [bmv2: run STF tests on pna\_nic](https://github.com/p4lang/p4c/pull/5849) | #5849 |
| 2026-10-17 | [bmv2: emit header stacks for PNA](https://github.com/p4lang/p4c/pull/5848) | #5848 |
| 2026-10-15 | [Pin Python 3.14 for uv sync in the macOS CI setup](https://github.com/p4lang/p4c/pull/5858) | #5858 |
| 2026-09-29 | [bmv2: error instead of crash when the HashAlgorithm is not an enum member](https://github.com/p4lang/p4c/pull/5751) | #5751 |
| 2026-09-28 | [Compare BMv2 error test output against reference files](https://github.com/p4lang/p4c/pull/5809) | #5809 |
| 2026-09-22 | [Compare non-IR variant alternatives with == in generated equiv()](https://github.com/p4lang/p4c/pull/5776) | #5776 |
| 2026-09-16 | [Prefix the tofino-only ctest names with tofino](https://github.com/p4lang/p4c/pull/5769) | #5769 |
| 2026-09-16 | [Compute 1/x^2 for the RSQR math unit table](https://github.com/p4lang/p4c/pull/5767) | #5767 |
| 2026-09-14 | [Run the tofino P4Testgen compile step through the p4c driver](https://github.com/p4lang/p4c/pull/5766) | #5766 |
| 2026-09-14 | [Fix three small problems in the tofino build](https://github.com/p4lang/p4c/pull/5763) | #5763 |
| 2026-09-13 | [Handle zero width slices](https://github.com/p4lang/p4c/pull/5745) | #5745 |
| 2026-09-12 | [Fix the metrics gtest paths for build dirs outside the source root](https://github.com/p4lang/p4c/pull/5757) | #5757 |
| 2026-09-10 | [Type add\_command and convert the assembler paths at the call site](https://github.com/p4lang/p4c/pull/5754) | #5754 |
| 2026-09-10 | [tofino: keep non-scratch parser match register slices](https://github.com/p4lang/p4c/pull/5753) | #5753 |
| 2026-09-03 | [Convert Path from find\_file to str in the driver](https://github.com/p4lang/p4c/pull/5750) | #5750 |
| 2026-09-01 | [Drop dead mirror\_copy\_to\_cpu\_ctrl translation](https://github.com/p4lang/p4c/pull/5743) | #5743 |
| 2026-08-22 | [Use checkedTo() where a cast was followed by CHECK\_NULL](https://github.com/p4lang/p4c/pull/5742) | #5742 |
| 2026-08-22 | [Accept Leq and Geq on the left of \|\| in the dpdk backend](https://github.com/p4lang/p4c/pull/5737) | #5737 |
| 2026-08-13 | [Fix boost::format argument mismatches in bf-p4c diagnostics](https://github.com/p4lang/p4c/pull/5732) | #5732 |
| 2026-08-11 | [Fix boost::format argument mismatches in core diagnostics](https://github.com/p4lang/p4c/pull/5731) | #5731 |
| 2026-08-03 | [Update dependency list in README](https://github.com/p4lang/p4c/pull/5727) | #5727 |
| 2026-08-02 | [Fix bmv2 scalar generation for error-typed metadata fields](https://github.com/p4lang/p4c/pull/5720) | #5720 |
| 2026-07-26 | [Fix broken documentation links](https://github.com/p4lang/p4c/pull/5712) | #5712 |
| 2026-07-19 | [Support push\_front/pop\_front on a header union stack](https://github.com/p4lang/p4c/pull/5707) | #5707 |
| 2026-07-18 | [Fix crash on non-constant header union stack index in a parser](https://github.com/p4lang/p4c/pull/5705) | #5705 |
| 2026-07-14 | [Install macOS brew dependencies without --ignore-dependencies](https://github.com/p4lang/p4c/pull/5699) | #5699 |
| 2026-07-14 | [Fix wrong boost::format placeholders in two midend BUG\_CHECK messages](https://github.com/p4lang/p4c/pull/5696) | #5696 |
| 2026-07-14 | [Disallow equality comparison on type-variable values](https://github.com/p4lang/p4c/pull/5695) | #5695 |
| 2026-07-14 | [Fix out-of-range boost::format placeholders in bf-p4c diagnostics](https://github.com/p4lang/p4c/pull/5693) | #5693 |
| 2026-07-08 | [Fix out-of-range boost::format placeholders in diagnostics](https://github.com/p4lang/p4c/pull/5690) | #5690 |
| 2026-07-05 | [Document generated test output files in the test guide](https://github.com/p4lang/p4c/pull/5683) | #5683 |
| 2026-07-05 | [Fix out-of-range format placeholder in p4fmt output file error](https://github.com/p4lang/p4c/pull/5682) | #5682 |
| 2026-07-05 | [Reject duplicate extern method and constructor declarations](https://github.com/p4lang/p4c/pull/5670) | #5670 |
| 2026-07-04 | [Fix typo in cast error message: presion -\> precision](https://github.com/p4lang/p4c/pull/5681) | #5681 |
| 2026-06-28 | [Allow explicit cast of an expression to its own type](https://github.com/p4lang/p4c/pull/5657) | #5657 |
| 2026-06-21 | [Reject duplicate match\_kind declarations](https://github.com/p4lang/p4c/pull/5656) | #5656 |

</details>

<details>
<summary><b>volcano-sh/kthena</b>, AI model serving on Kubernetes: 38</summary>

| Merged | Pull request | |
| --- | --- | --- |
| 2026-12-16 | [test(e2e): stop a hung webhook probe attempt after 5s](https://github.com/volcano-sh/kthena/pull/2437) | #2437 |
| 2026-12-16 | [router: list and cancel batches, and enforce their 24 hour window](https://github.com/volcano-sh/kthena/pull/2339) | #2339 |
| 2026-12-15 | [model-serving: make the eviction tracker TTL test deterministic](https://github.com/volcano-sh/kthena/pull/2398) | #2398 |
| 2026-12-08 | [router: add /v1/batches and run batches end to end](https://github.com/volcano-sh/kthena/pull/2154) | #2154 |
| 2026-12-04 | [docs: add the missing workerReplicas to ModelServing examples](https://github.com/volcano-sh/kthena/pull/2199) | #2199 |
| 2026-12-01 | [model-serving: return from Run when the caches never sync](https://github.com/volcano-sh/kthena/pull/2000) | #2000 |
| 2026-11-26 | [controller-manager: exit when the leader lease is lost](https://github.com/volcano-sh/kthena/pull/1999) | #1999 |
| 2026-11-23 | [router: add the batch files store and API](https://github.com/volcano-sh/kthena/pull/2030) | #2030 |
| 2026-11-11 | [docs: add the OpenAI-compatible batch API proposal](https://github.com/volcano-sh/kthena/pull/1812) | #1812 |
| 2026-11-03 | [docs: add a user guide for the prefix-cache plugin](https://github.com/volcano-sh/kthena/pull/1934) | #1934 |
| 2026-11-01 | [e2e: wait for the old router pods to go away after a restart](https://github.com/volcano-sh/kthena/pull/1939) | #1939 |
| 2026-10-12 | [router: make the session sticky memory store safe to close concurrently](https://github.com/volcano-sh/kthena/pull/1817) | #1817 |
| 2026-09-22 | [datastore: emit the Pod delete event when DeleteModelServer evicts a pod](https://github.com/volcano-sh/kthena/pull/1798) | #1798 |
| 2026-09-18 | [e2e: add a maxSurge rolling update test with partition](https://github.com/volcano-sh/kthena/pull/1780) | #1780 |
| 2026-09-15 | [docs: correct the Kubernetes prerequisite to 1.28](https://github.com/volcano-sh/kthena/pull/1777) | #1777 |
| 2026-09-14 | [router: report a closed queue instead of a client disconnect](https://github.com/volcano-sh/kthena/pull/1769) | #1769 |
| 2026-09-14 | [runtime: key counter rename rules by the parsed family name](https://github.com/volcano-sh/kthena/pull/1703) | #1703 |
| 2026-09-01 | [router: fail the modelroute test cleanly when the cache wait loses](https://github.com/volcano-sh/kthena/pull/1719) | #1719 |
| 2026-08-31 | [e2e: pin the llm-d inference sim image](https://github.com/volcano-sh/kthena/pull/1721) | #1721 |
| 2026-08-25 | [runtime: drop token ids and hash lists from kv cache logs](https://github.com/volcano-sh/kthena/pull/1572) | #1572 |
| 2026-08-21 | [helm: honor the controller manager webhook toggle](https://github.com/volcano-sh/kthena/pull/1662) | #1662 |
| 2026-08-21 | [cli: honor KUBECONFIG when loading the kubeconfig](https://github.com/volcano-sh/kthena/pull/1651) | #1651 |
| 2026-08-18 | [router: make the random score plugin safe for concurrent requests](https://github.com/volcano-sh/kthena/pull/1650) | #1650 |
| 2026-08-18 | [rbac: allow controller-manager to delete modelservers and modelroutes](https://github.com/volcano-sh/kthena/pull/1646) | #1646 |
| 2026-08-17 | [docs: fix the router ConfigMap example key and nesting](https://github.com/volcano-sh/kthena/pull/1621) | #1621 |
| 2026-08-14 | [docs: sync quick-start booster asset with the applied example](https://github.com/volcano-sh/kthena/pull/1598) | #1598 |
| 2026-08-14 | [docs: match the real event handler log line in kvcache troubleshooting](https://github.com/volcano-sh/kthena/pull/1597) | #1597 |
| 2026-08-14 | [docs: use the routable model name in inference examples](https://github.com/volcano-sh/kthena/pull/1586) | #1586 |
| 2026-08-13 | [router: fail conf test when an expected error is missing](https://github.com/volcano-sh/kthena/pull/1606) | #1606 |
| 2026-08-13 | [logging: clean up remaining error log messages](https://github.com/volcano-sh/kthena/pull/1590) | #1590 |
| 2026-08-12 | [runtime: name the mapping key TTL](https://github.com/volcano-sh/kthena/pull/1581) | #1581 |
| 2026-08-12 | [cli: fix template directory path in README](https://github.com/volcano-sh/kthena/pull/1575) | #1575 |
| 2026-08-10 | [cli: replace ModelInfer with ModelServing in README](https://github.com/volcano-sh/kthena/pull/1548) | #1548 |
| 2026-08-10 | [cleanup: remove unused extractPodNameFromIdentifier](https://github.com/volcano-sh/kthena/pull/1522) | #1522 |
| 2026-08-07 | [router: skip KV cache ownership written before a pod restart](https://github.com/volcano-sh/kthena/pull/1463) | #1463 |
| 2026-08-04 | [helm: document replicas values](https://github.com/volcano-sh/kthena/pull/1440) | #1440 |
| 2026-08-04 | [runtime: use Redis SCAN instead of KEYS](https://github.com/volcano-sh/kthena/pull/1431) | #1431 |
| 2026-07-31 | [helm: drop unused webhook values](https://github.com/volcano-sh/kthena/pull/1449) | #1449 |

</details>

<details>
<summary><b>volcano-sh/volcano</b>, batch scheduler for Kubernetes, CNCF: 10</summary>

| Merged | Pull request | |
| --- | --- | --- |
| 2026-10-22 | [fix(cronjob): prune Terminated jobs with the failed history limit](https://github.com/volcano-sh/volcano/pull/5679) | #5679 |
| 2026-09-14 | [fix(sharding): keep allocation-rate default range when arguments omitted](https://github.com/volcano-sh/volcano/pull/5743) | #5743 |
| 2026-07-23 | [fix(jobflow): settle the running state to Failed when a job is Terminated](https://github.com/volcano-sh/volcano/pull/5675) | #5675 |
| 2026-07-17 | [feat(cli): sort vcctl pod list output by namespace and name](https://github.com/volcano-sh/volcano/pull/5665) | #5665 |
| 2026-07-15 | [fix(cli): dedup vcctl pod list by namespace and name](https://github.com/volcano-sh/volcano/pull/5636) | #5636 |
| 2026-07-10 | [fix: remove duplicated words in vcctl and network-qos messages](https://github.com/volcano-sh/volcano/pull/5632) | #5632 |
| 2026-07-09 | [fix(webhook): separate CronJob validation errors with "; "](https://github.com/volcano-sh/volcano/pull/5610) | #5610 |
| 2026-07-09 | [fix(webhook): add separator between PodGroup validation errors](https://github.com/volcano-sh/volcano/pull/5487) | #5487 |
| 2026-07-08 | [fix(networkqos): correct wording and spacing in option flag descriptions](https://github.com/volcano-sh/volcano/pull/5593) | #5593 |
| 2026-07-06 | [fix(cli): correct flag descriptions in vcctl pod command](https://github.com/volcano-sh/volcano/pull/5538) | #5538 |

</details>

<details>
<summary><b>p4lang/behavioral-model</b>, BMv2, the P4 software switch: 9</summary>

| Merged | Pull request | |
| --- | --- | --- |
| 2026-12-25 | [Fix set\_toeplitz\_hash\_key crashing runtime\_CLI on wrong input](https://github.com/p4lang/behavioral-model/pull/1536) | #1536 |
| 2026-12-25 | [Fix mc\_dump printing the wrong ports for LAGs](https://github.com/p4lang/behavioral-model/pull/1534) | #1534 |
| 2026-12-17 | [Fix runtime\_CLI pvs\_add and pvs\_remove sending one byte too many](https://github.com/p4lang/behavioral-model/pull/1503) | #1503 |
| 2026-12-10 | [Find Boost in config mode with CMake 3.30 and newer](https://github.com/p4lang/behavioral-model/pull/1499) | #1499 |
| 2026-12-07 | [Find jsoncpp through pkg-config when its CMake target is missing](https://github.com/p4lang/behavioral-model/pull/1501) | #1501 |
| 2026-12-04 | [Use protobuf's package file so packet trace links with protobuf 22+](https://github.com/p4lang/behavioral-model/pull/1498) | #1498 |
| 2026-11-27 | [Check PrintToString result so packet trace builds with protobuf 34](https://github.com/p4lang/behavioral-model/pull/1491) | #1491 |
| 2026-11-20 | [Make test\_parse\_pna check its output and fail instead of hanging](https://github.com/p4lang/behavioral-model/pull/1490) | #1490 |
| 2026-11-14 | [Avoid crash on Hash get\_hash with max=0 in psa\_switch and pna\_nic](https://github.com/p4lang/behavioral-model/pull/1486) | #1486 |

</details>

<details>
<summary><b>thanos-io/thanos</b>, long-term storage for Prometheus, CNCF: 4</summary>

| Merged | Pull request | |
| --- | --- | --- |
| 2026-09-18 | [compactv2: propagate series set error in RelabelModifier](https://github.com/thanos-io/thanos/pull/8937) | #8937 |
| 2026-08-06 | [store: check series set error in TSDBStore.LabelValues](https://github.com/thanos-io/thanos/pull/8932) | #8932 |
| 2026-07-21 | [ui: serve static assets on Windows](https://github.com/thanos-io/thanos/pull/8900) | #8900 |
| 2026-07-19 | [e2eutil: return real error on postings walk failure](https://github.com/thanos-io/thanos/pull/8925) | #8925 |

</details>

<details>
<summary><b>p4lang/open-p4studio</b>, the P4 toolchain for Tofino: 1</summary>

| Merged | Pull request | |
| --- | --- | --- |
| 2026-09-12 | [Update P4C reference.](https://github.com/p4lang/open-p4studio/pull/138) | #138 |

</details>
