# pfcon http API call examples

## Create a zip file in your local filesystem

```bash
mkdir -p /tmp/in
cd /tmp/in
echo "Test file" > test.txt
zip test.zip test.txt
```

## Submit plugin for execution

WARNING: THESE EXAMPLES ARE OUT OF DATE.

Please help contribute: update usage to support the change introduced in
https://github.com/FNNDSC/pfcon/commit/49f545f179098982b547235194971e3be56390ef

### Using [HTTPie](https://httpie.org/) REST API client:

Submit `fs` plugin for execution using any local zip file:

```bash
http -f POST http://localhost:30006/api/v1/ cmd_args='--saveinputmeta --saveoutputmeta --dir cube/uploads' cmd_path_flags='--dir' auid=cube number_of_workers=1 cpu_limit=1000 memory_limit=200 gpu_limit=0 image=fnndsc/pl-simplefsapp selfexec=simplefsapp selfpath=/usr/local/bin execshell=python3 type=fs data_file@/tmp/in/test.zip jid=chris-jid-1
```

Submit `ds` plugin for execution using any local zip file:

```bash
http -f POST http://localhost:30006/api/v1/ cmd_args='--saveinputmeta --saveoutputmeta --prefix lolo' auid=cube number_of_workers=1 cpu_limit=1000 memory_limit=200 gpu_limit=0 image=fnndsc/pl-simpledsapp selfexec=simpledsapp selfpath=/usr/local/bin execshell=python3 type=ds data_file@/tmp/in/test.zip jid=chris-jid-2
```

### Using curl:

Submit `fs` plugin for execution using any local zip file:

```bash
curl -F cmd_args='--saveinputmeta --saveoutputmeta --dir cube/uploads' -F cmd_path_flags='--dir' -F auid=cube -F number_of_workers=1 -F cpu_limit=1000 -F memory_limit=200 -F gpu_limit=0 -F image=fnndsc/pl-simplefsapp -F selfexec=simplefsapp -F selfpath=/usr/local/bin -F execshell=python3 -F type=fs -F data_file=@/tmp/in/test.zip -F jid=chris-jid-1 http://localhost:30006/api/v1/
```

Submit `ds` plugin for execution using any local zip file:

```bash
curl -F cmd_args='--saveinputmeta --saveoutputmeta --prefix lolo' -F auid=cube -F number_of_workers=1 -F cpu_limit=1000 -F memory_limit=200 -F gpu_limit=0 -F image=fnndsc/pl-simpledsapp -F selfexec=simpledsapp -F selfpath=/usr/local/bin -F execshell=python3 -F type=ds -F data_file=@/tmp/in/test.zip -F jid=chris-jid-2 http://localhost:30006/api/v1/
```

### Arguments of type `path` or `unextpath`

If a plugin's `cmd_args` string contains flags with arguments of type `path` or `unextpath` then those flags should be included in the optional `cmd_path_flags` string (as in the `fs` plugin example above). This string represents a comma separated list of flags. This way `pfcon` server will know that it has to substitute the local path specified by the flag by an actual path in the cloud.


## Check on a plugin execution status

### Using [HTTPie](https://httpie.org/) REST API client:

```bash
http http://localhost:30006/api/v1/chris-jid-2/
```

### Using curl:

```bash
curl http://localhost:30006/api/v1/chris-jid-2/
```


## Download the output files of a previously submitted plugin that has already finished

### Using [HTTPie](https://httpie.org/) REST API client:

```bash
http --download http://localhost:30006/api/v1/chris-jid-2/file/
```

### Using curl:

```bash
curl http://localhost:30006/api/v1/chris-jid-2/file/ --output file.zip
```


## Delete a previously submitted plugin from the remote environment

### Using [HTTPie](https://httpie.org/) REST API client:

```bash
http delete http://localhost:30006/api/v1/chris-jid-2/
```

### Using curl:

```bash
curl -x "DELETE" http://localhost:30006/api/v1/chris-jid-2/
```