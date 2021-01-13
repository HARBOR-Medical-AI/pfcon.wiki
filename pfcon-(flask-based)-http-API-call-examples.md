# pfcon (flask-based) http API call examples

## Submit plugin for execution

### Using [HTTPie](https://httpie.org/) REST API client:

Submit `fs` plugin for execution using any local zip file:

```bash
http -f POST http://localhost:5006/api/v1/ cmd_args='--saveinputmeta --saveoutputmeta --dir cube/uploads' cmd_path_flags='--dir' auid=cube number_of_workers=1 cpu_limit=1000 memory_limit=200 gpu_limit=0 image=fnndsc/pl-dircopy selfexec=dircopy.py selfpath=/usr/src/dircopy execshell=python3 type=fs data_file@/tmp/sbin/in/lolo.zip jid=chris-jid-1
```



