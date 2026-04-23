# General idea

A LiLF pipeline is composed by a series of steps. Each step has an input and an output directory where it reads and stores mesurement sets, images or other files. The pipeline can be composed of an arbitrary number of steps that are executed in the specified order.

# Available steps

### download
```
output: a directory containing MSs of a single beam of a single obs in the format code_-_SBxxx.MS
```
### setup
```
input: a directory containing MSs of a single beam of a single obs in the format code_-_SBxxx.MS
output: a directory containing MSs, possibly a data-bkp directory with untouched MSs
```
### cal
```
input: setup output
output: a directory with the calibrator h5parms, plots and ionospheric data
```
### timesplit

### combine

### ddparallel

### ddserial

### quality

### extract

### facetselfcal

# Parset example

Here we download 2 calibrator and the relative 2 targets, prepare them (`setup`), run the `calibrator` steps on the calibrators then the `timesplits` on the target observations and `combine` them before doing the `ddparallel` and `ddserial` steps. Finally one can optionally run a `quality` control, an `extract`ion and a `facetselfcal`.

```
steps = [dl1, dl2, dl3, dl4], [setup1, setup2, setup3, setup4], [cal1, cal2], 
[timesplit1, timesplit2], combine, ddparallel, ddserial, quality, [extract1, extract2], [facetselfcal1, facetselfcal2]

flags = 
keep_is =
min_freq = 30e6
max_freq = 70e6
fill_missing_edges = 

[dl1]
type = download
project =
obsid =
beam =
output = download/cal1

[dl2]
type = download
project =
obsid =
beam =
output = download/tgt1

[dl3]
type = download
project =
obsid =
beam =
output = download/cal2

[dl4]
type = download
project =
obsid =
beam =
output = download/tgt2

[setup1]
type = setup
input = download/cal1
output = download/cal1_setup

[setup2]
type = setup
input = download/tgt1
output = download/tgt1_setup

[setup3]
type = setup
input = download/cal2
output = download/cal2_setup

[setup4]
type = setup
input = download/tgt2
output = download/tgt2_setup

[cal1]
type = calibrator
input = download/cal1_setup
output = cal1_h5

[cal2]
type = calibrator
input = download/cal2_setup
output = cal2_h5

[timesplit1]
type = timesplit
input_h5 = cal1_calh5
input_mss = download/tgt1_setup
output = ts1

[timesplit2]
type = timesplit
input_h5 = cal2_calh5
input_mss = download/tgt2_setup
output = ts1

[combine]
type = combine
input = [ts1, ts2]
output = combined
remove_flagged = True

[ddparallel]
type = ddparallel
input = combined
output = combined_ddp

[ddserial]
type = ddserial
input = combined_ddp
output = combined_dds

[quality]
type = quality
input = combined_dds
output = qualitydata

[extract1]
type = extract
input = combined_dds
output = extract1

[extract2]
type = extract
input = combined_dds
output = extract2

[facetselfcal1]
type = facetselfcal
input = extract1
output = extract1_self

[facetselfcal2]
type = facetselfcal
input = extract2
output = extract2_self

```

### Glossary
* Pipeline: is the set of steps that can be arranged by the user
* Step: is una isolated step of the pipeline with a defined input/output
