---
title: "About"
description: "Common analysis framework for the Future Circular Collider"
---

The FCCAnalyses framework is used for the majority of the FCC related
analyses, non definitive list of the analyses can be found at
[FCCee Physics Performance](https://hep-fcc.github.io/FCCeePhysicsPerformance/)
and
[FCChh Physics Performance](https://hep-fcc.github.io/FCCeePhysicsPerformance/)
websites.

The framework is designed around the
[ROOT RDataFrame](https://root.cern/doc/master/classROOT_1_1RDataFrame.html)
as its main event processing engine and the analysis input files contain
physics objects in the [EDM4hep](https://edm4hep.web.cern.ch/) format.

Using ROOT RDataframe provides the modern, high-level interface and
very quick processing time as it natively supports multi-threading.

## Quick Instructions

The FCCAnalyses is distributed as part of the
[Key4hep](https://key4hep.github.io/key4hep-doc/) stack, and
the analysis can be ready to run by issuing the following two commands:

```bash
source /cvmfs/sw.hsf.org/key4hep/setup.sh
fccanalysis run analysis_script.py
```

It is also possible to compile the FCCAnalyses framework locally, more
information is provided in the [Quick Start](/quick-start/) section.

## Getting help

- [FCC Software Forum | FCCAnalyses category](https://fccsw-forum.web.cern.ch/c/fccanalysis/9)
- [FCC Analysis Mattermost channel](https://mattermost.web.cern.ch/fccsw/channels/fcc-analysis)

## Documentation

- [FCC Tutorials](https://hep-fcc.github.io/fcc-tutorials/)
- [Examples](/examples/)
- [Manual pages](/man/)
- [Code Reference (Doxygen)](https://hep-fcc.github.io/FCCAnalyses/doc/latest/index.html)

## Other links

- [Benchmarks](https://hep-fcc.github.io/FCCAnalyses/dev/bench/index.html)
- [Repository](https://github.com/HEP-FCC/FCCAnalyses)
- [EventProducer](https://github.com/HEP-FCC/EventProducer)
- [FCC-config](https://github.com/HEP-FCC/FCC-config)
