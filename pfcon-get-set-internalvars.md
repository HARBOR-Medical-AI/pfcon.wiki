# `pfcon` get/set internalvars

## Abstract

This page describes how to directly set/get internal variables in `pfcon`. These variables are typically settings such as host service names, IP addresses, etc.

## Preconditions

* A <tt>HOST_IP</tt> environment variable that denotes the IP of the host housing the service. In Linux, you can do:

```bash
export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
```

* Make sure that ``pfcon`` has been started (see [here](https://github.com/FNNDSC/pfcon/wiki/pfcon-startup) for more info)

```bash
pfcon --forever --httpResponse
```

## ``msg`` summary

The ``msg`` payload of the REST interaction with ``pfcon`` is:

```json
'{  "action": "internalctl",
    "meta": {
                "var":          "storeAddress",
                "get":          "value"
            }
}'
```

## ``get``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's get some data in the internal tree dictionary of the process

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/service",
                "get":      "value"
            }
}'
```

## ``set``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, we can set an entire dictionary of values

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/service/megaldon",
                "set":     {
                    "compute": {
                        "addr": "10.195.149.43",
                        "baseURLpath": "api/v1/cmd/",
                        "status": "undefined"
                    },
                    "data": {
                        "addr": "10.195.149.43",
                        "baseURLpath": "api/v1/cmd/",
                        "status": "undefined"
                    }

            }
}'
```


# return payload

_--30--_


