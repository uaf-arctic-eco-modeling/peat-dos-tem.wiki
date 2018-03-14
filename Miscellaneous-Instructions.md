1. In the VM:  
```$ sudo yum install gperftools.x86_64```
  
2. In the Makefile, add ```-lprofiler``` to LIBS. (and then build)
  
3. Set CPUPROFILE to a filename to save a profile to:  
```export $CPUPROFILE=[profile_filename]```
  
4. Run as normal.

5. Create image from profile (There are several options for file format. PDF is just simple)  
```$ pprof --pdf ./dvmdostem [profile_filename] > sensible_filename.pdf```