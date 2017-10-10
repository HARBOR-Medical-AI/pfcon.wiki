# Workflow

## Abstract
This page presents a sample workflow, demonstrating JSON payload sent to ``pfcon`` and asynchronous status query, running on the Mass Open Cloud

## Preconditions

The companion services, ``pfioh`` and ``pman`` are assumed started on some (typically remote) host and assumed to be network accessible.

## Start
Start ``pfcon`` on localhost using

```
pfcon --forever --httpResponse
```

## Run a sample plugin/app 

Using ``pfurl``, a typical start message to ``pfcon`` could be constructed as follows:

```
pfurl --verb POST --raw --http 10.17.24.163:5005/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg '
        {   "action": "coordinate",

            "meta-store": {
                        "meta":         "meta-compute",
                        "key":          "jid"
            },

            "meta-data": {
                "remote": {
                        "key":          "%meta-store"
                },
                "localSource": {
                        "path":         "/neuro/users/rudolphpienaar/Pictures"
                },
                "localTarget": {
                        "path":         "/neuro/users/rudolphpienaar/tmp/Pictures"
                },
                "specialHandling": {
                        "op":           "dsplugin"
                },
                "transport": {
                    "mechanism":    "compress",
                    "compress": {
                        "encoding": "none",
                        "archive":  "zip",
                        "unpack":   true,
                        "cleanup":  true
                    }
                },
                "service":              "moc"
            },

            "meta-compute":  {
                "cmd":      "$execshell $selfpath/$selfexec --prefix test- --sleepLength 0 /share/incoming /share/outgoing",
                "auid":     "rudolphpienaar",
                "jid":      "simpledsapp-1",
                "projectName": "radiology",
                "threaded": true,
                "container":   {
                        "target": {
                            "image":            "fnndsc/pl-simpledsapp",
                            "cmdParse":         false
                        },
                        "manager": {
                            "image":            "adi95docker/openshiftmgr",
                            "app":              "openshiftmgr.py",
                            "env":  {
                                "meta-store":   "key",
                                "serviceType":  "docker",
                                "shareDir":     "%shareDir",
                                "serviceName":  "test2"
                            }
                        }
                },
                "service":              "moc"
            }
        }
'
```

## NB NB NB

After each workflow call, you need to manually remove the service from the swarm manager, as well as remove the shared directories on the remote server. Also remove the local target directory!

### On remote
```
sudo rm -fr /home/tmp/share/key-simpledsapp-1 ; dss testService ; dks
``` 

### On local
```
rm -fr /home/rudolph/tmp/Pictures
```
