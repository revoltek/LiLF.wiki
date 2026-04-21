# General idea

A LiLF pipeline is composed by a series of steps. Each step has an input and an output directory where it reads and stores mesurement sets, images or other files. The pipeline can be composed of an arbitrary number of steps that are executed in the specified order.

# Available steps

## cal

## timesplit

## combine

## ddparallel

## ddserial

## quality

## extract

## facetselfcal

# Parset example

```
steps = [cal, timeplit1, timesplit2, combine, ddparallel, ddserial, quality, extract, facetselfcal]
flags = 
keep_is =
min_freq = 30e6
max_freq = 70e6
filmissingedges = 

[download]
project =
obsid =
output = download/

[setup]
input = download/
output_tgt = base_tgt_{id}
output_cal = base_cal_{id}

[cal]
type = calibrator
input = base_cal_{id}
output = calh5_{id}

[timesplit]
type = timesplit
input_h5 = calh5_{id}
input_mss = base_tgt_{id}
output = ts_{id}_{coord}

[combine]
type = combine
input = ts_*_{coord}
output = combined_{coord}
remove_flagged = True
```

### Glossary
* Pipeline: is the set of steps that can be arranged by the user
* Step: is una isolated step of the pipeline with a defined input/output
