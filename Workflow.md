# Workflow

## Abstract
This page presents a sample workflow, demonstrating JSON payload sent to ``pfcon`` and asynchronous status query.

## Preconditions

The companion services, ``pfioh`` and ``pman`` are assumed started on some (typically remote) host and assumed to be network accessible.

## Start
Start ``pfcon`` on localhost using

```
pfcon --forever --httpResponse
```

## Run a sample plugin/app 

