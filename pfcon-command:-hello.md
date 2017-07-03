# `pfcon` command: ``hello``

## Abstract

This page describes the ``hello`` command to ``pfcon``. It is used to simply test if a ``pfcon`` service is running and responding to requests and talking to the remote backend services ``pman`` and ``pfioh``.

## Preconditions

* This page assumes that ``pfcon`` is listening on: ``172.17.0.2:5055``.
* Make sure that ``pfcon`` has been started (see [here](https://github.com/FNNDSC/pfcon/wiki/pfcon-startup) for more info)

```bash
pfcon --forever --httpResponse
```
* Make sure that the remote ``pman`` and ``pfioh`` services have been started.
* Make sure that the internal ``pfcon`` dictionary variable ``Gd_internalvar`` has a valid entry for the ``pman`` and ``pfioh`` services (beyond the scope of this current page).

## ``msg`` summary

The ``msg`` payload of the REST interaction with ``pfcon`` is:

```json
 {  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!",
                 "service":      "name/ip of machine hosting pman/pfioh"
         }
 } 
```
Pay particular attention to the ``service`` setting. More on this below.

## ``hello``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's say ``hello`` to ``pfcon``. It will in turn ask each of ``pfioh`` and ``pman`` ``hello`` and return the response.

```bash
./pfurl --verb POST --raw --http 10.17.24.163:5005/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "hello",
    "meta": {
                "askAbout":     "sysinfo",
                "echoBack":      "Hi there!",
                "service":       "megalodon"
            }
}'
```
Note the ``service`` setting in the ``pfurl`` JSON payload. This designates the internal ``pfcon`` configuration that describes the location/machine hosting the remote ``pman`` and ``pfioh`` services. 

#### Using the dockerized version of `pfurl`

To use the dockerized version of `pfurl`, and assuming a `pfcon` on the given IP:

##### Using the source repo 

If you have [cloned](https://github.com/FNNDSC/pfcon/wiki/clone) the source repo, you can ``cd`` to the root directory and execute the docker helper scripts in the ``docker-bin`` directory.

```bash
docker-bin/pfurl --verb POST --raw --http 172.17.0.2:5005/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
 '{  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!",
                 "service":      "megalodon"
         }
 }' --quiet --jsonpprintindent 4 
```

##### calling `docker` directly

```bash
docker run --name pfcon -v /home:/Users --rm -ti fnndsc/pfcon --verb POST \ 
           --raw --http 172.17.0.2:5005/api/v1/cmd \ 
           --httpResponseBodyParse --jsonwrapper 'payload' \ 
           --msg \
 '{  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!",
                 "service":      "megalodon"
         }
 }' --quiet --jsonpprintindent 4 
```

# return payload

The returned JSON string from the call:

```json
{
    "payloadsize": 90,
    "RESTverb": "POST",
    "action": "hello",
    "meta": {
        "askAbout": "sysinfo",
        "echoBack": "Hi there!"
    },
    "RESTheader": "POST /api/v1/cmd HTTP/1.1\r",
    "path": "/api/v1/cmd",
    "status": true,
    "receivedByServer": [
        "POST /api/v1/cmd HTTP/1.1\r",
        "Host: 172.17.0.2:5010\r",
        "User-Agent: PycURL/7.43.0 libcurl/7.47.0 GnuTLS/3.4.10 zlib/1.2.8 libidn/1.32 librtmp/2.3\r",
        "Accept: */*\r",
        "Content-type: application/vnd.collection+json\r",
        "Content-Length: 90\r",
        "\r",
        "{\"payload\": {\"action\": \"hello\", \"meta\": {\"askAbout\": \"sysinfo\", \"echoBack\": \"Hi there!\"}}}"
    ],
    "d_ret": {
        "sysinfo": {
            "memory": [
                67422126080,
                55895048192,
                17.1,
                10516230144,
                48169099264,
                14141243392,
                3601956864,
                808980480,
                7927816192,
                461950976
            ],
            "platform": "Linux-4.4.0-64-generic-x86_64-with-Ubuntu-16.04-xenial",
            "hostname": "ab570dec6043",
            "cpu_percent": 5.6,
            "loadavg": [
                1.37,
                1.11,
                0.99
            ],
            "uname": [
                "Linux",
                "ab570dec6043",
                "4.4.0-64-generic",
                "#85-Ubuntu SMP Mon Feb 20 11:50:30 UTC 2017",
                "x86_64",
                "x86_64"
            ],
            "version": "#85-Ubuntu SMP Mon Feb 20 11:50:30 UTC 2017",
            "system": "Linux",
            "cpucount": 24,
            "machine": "x86_64"
        }
    }
}
```
_--30--_


