[Home](https://github.com/NetFPGA/P4-NetFPGA-public/wiki)
------

FAQ
===

Question 1
----------
I see something like the following error when I try to start the CLI tool:

```
root@nf-server06:CLI$ ./P4_SWITCH_CLI.py 
WARNING: No route found for IPv6 destination :: (no default route?)
loading libsume..
loading libsume..
loading libcam..
Traceback (most recent call last):
  File "./P4_SWITCH_CLI.py", line 36, in <module>
    import p4_regs_api, p4_tables_api
  File "/root/si317/projects/P4-NetFPGA/contrib-projects/sume-sdnet-switch/projects/switch_calc/sw/CLI/p4_tables_api.py", line 60, in <module>
    libcam=cdll.LoadLibrary(os.path.expandvars('$P4_PROJECT_DIR/sw/CLI/libcam.so'))
  File "/usr/lib/python2.7/ctypes/__init__.py", line 443, in LoadLibrary
    return self._dlltype(name)
  File "/usr/lib/python2.7/ctypes/__init__.py", line 365, in __init__
    self._handle = _dlopen(self._name, mode)
OSError: libsumereg.so: cannot open shared object file: No such file or directory
```

**A:** The issue here is that your LD_LIBRARY_PATH environment variable does not include the `$SUME_SDNET/sw/sume` directory. First run `$ export LD_LIBRARY_PATH=${SUME_SDNET}/sw/sume:${LD_LIBRARY_PATH}` then try to start the CLI tool again.

Question 2
----------