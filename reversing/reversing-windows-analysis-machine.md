# Windows analysis machine
## Tools
- Strings: https://docs.microsoft.com/en-us/sysinternals/downloads/strings
- PeID: http://www.softpedia.com/get/Programming/Packers-Crypters-Protectors/PEiD-updated.shtml
- Dependency Walker: http://www.dependencywalker.com/
- PEview: http://wjradburn.com/software/
- Resource Hacker: http://www.angusj.com/resourcehacker/

## Packers
### UPX
Download from https://upx.github.io/. To unpack a binary:
```
upx.exe -o output_file -d packed_file
```