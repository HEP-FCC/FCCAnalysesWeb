---
title: "Quick Start"
description: "Quick Start with the FCCAnalyses Framework"
---

## Obtaining FCCAnalyses

### From the Key4hep stack

As mentioned on the main page, one can obtain already compiled,
ready to use, FCCAnalyses by sourcing the
[Key4hep](https://key4hep.github.io/key4hep-doc/) stack:

```bash
source /cvmfs/sw.hsf.org/key4hep/setup.sh
```

### From GitHub

If any adjustments are needed, one can compile it locally, first fork the
<a href="https://github.com/HEP-FCC/FCCAnalyses" target="_blank">project on GitHub</a> and after that run the
following commands:

```bash
git clone git@github.com:<your_github_handle>/FCCAnalyses.git
cd FCCAnalyses
git remote add upstream git@github.com:HEP-FCC/FCCAnalyses.git
git fetch upstream
source setup.sh
fccanalysis build -j 8
```

The `setup.sh` script can take command line options and
allows to select different Key4hep stacks. Use
`source setup.sh -h` to get the full list of the available
options:

```
USAGE: source setup.sh [-h, -l, -n, -p, -b]
       -h/--help           Show this help and exit
       -l/--latest         Setup the latest release of the Key4hep stack
       -n/--nightlies      Setup the latest nightlies version of the Key4hep stack
       -p/--pinned         Setup the pinned version of the Key4hep stack
       -b/--from-build     Setup the version of the Key4hep stack used for the latest local build

The setup script defaults to using the pinned stack. If the pinned stack is not set,
the latest stable release is used instead.
```

## Creating analysis script

The analysis creation involves writing a valid Python script, which
contains a mandatory class called `Analysis` with several
required methods. There can be several stages of the analysis and for
each stage a separate analysis script needs to be written.

The first required method of the `Analysis` class, the
`__init__()` method, initializes the analysis and controls its
behavior, there are several required attributes and many optional ones.
For the evolving list see the
[manual page: fccanalysis-script(7)](https://hep-fcc.github.io/FCCAnalyses/man/latest/fccanalysis-script.html).

Second required method creates and manipulates the dataframe itself.
It is called `analyzers()` and it is required to return the
last version of the dataframe.

The final required method, `output()` is required to return
list of columns which will be saved to the output ROOT file.

Together the skeleton of an analysis script looks similar to this:

```python
class Analysis():
    def __init__(self, cmdline_args):
        ...


    def analyzers(self, dframe):
        dframe2 = (
            dframe
            # define the muon collection
            .Define("muons",
                    "ReconstructedParticle::get(Muon0, ReconstructedParticles)")
            ...
        )
        return dframe2


    def output(self):
        return ["muons", "muon_mass"]
```

## Running the analysis

Running the analysis script can be done using `fccanalysis run`
command:

```bash
fccanalysis run analysis_script.py
```

To have read access to the FCC centrally produced physics datasets, one
needs to be subscribed to the following e-group (with owner approval)
`fcc-eos-access`. The information regarding the available
datasets can be found
<a href="https://fcc-physics-events.web.cern.ch/" target="_blank">here</a>.

## Demos

Sourcing of the Key4hep stack and running of the example analysis:

<script async
        data-rows=14
        id="asciicast-L8YePtAMCWSCZV8ueDTZWhpDN"
        src="https://asciinema.org/a/L8YePtAMCWSCZV8ueDTZWhpDN.js"></script>

Downloading of the FCCAnalyses from GitHub and building it locally:

<script async
        data-rows=14
        id="asciicast-KN170yd8EcsxrgqJU1c4AA9X6"
        src="https://asciinema.org/a/KN170yd8EcsxrgqJU1c4AA9X6.js"></script>
