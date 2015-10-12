## Crosscompile demonstrator & Celix for ARM with Docker

1. Install [Docker](http://docs.docker.com/mac/started/)
2. Copy the docker files you need from below this article
3. Make a directory on your file system where celix & demonstrator will be located
4. Clone demonstrator git clone https://github.com/INAETICS/demonstrator.git
5. Checkout to the android branch git checkout android
6. Clone Apache Celix  git clone https://github.com/apache/celix.git
7. Place the setup docker file anywhere you want on the file system (Don't put it in the folder containing celix & demonstrator)
8. Build the setup -> docker build -t setup - < Dockerfile (Make sure you are in the folder where the dockerfile is and name it Dockerfile!)
9. Place the Build Dockerfile in the directory containing Celix and Demonstrator
10. Build it -> docker build -t builder . (Have to be inside the directory)
11. Run it -> docker run --name build builder
12. Copy the files from the builder to local file system -> docker cp build:/demonstrator/demonstrator <PathWhereToSave> && docker cp build:/build/output/celix <PathWhereToSave> 

## Dockerfiles:
[ARM v5 ](https://github.com/bpetri/nativeLoad/blob/master/Dockerfiles/Dockerfile.arm)  
[ARM v7 ](https://github.com/bpetri/nativeLoad/blob/master/Dockerfiles/Dockerfile.armv7a)  
[ARM v8a ](https://github.com/bpetri/nativeLoad/blob/master/Dockerfiles/Dockerfile.armv8a)  
[Build ](https://github.com/bpetri/nativeLoad/blob/master/Dockerfiles/Dockerfile.build)  

## Checking ARM version of a File
### ARM v5 & ARM v8a (Aarch64)
`file foo.so`
  
Output:  
  
> foo.so: ELF 32-bit LSB shared object, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /system/bin/linker, not stripped

  OR   

> foo.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
  
### ARM v7
`readelf -a -W <File> | grep Tag`
  
Output example  
  
> Tag        Type                         Name/Value  
  Tag_CPU_name: "ARM v7"  
  Tag_CPU_arch: v7  
  Tag_CPU_arch_profile: Application  
  Tag_ARM_ISA_use: Yes  
  Tag_THUMB_ISA_use: Thumb-2  
  Tag_FP_arch: VFPv3-D16  
  Tag_ABI_PCS_wchar_t: 4  
  Tag_ABI_FP_denormal: Needed  
  Tag_ABI_FP_exceptions: Needed  
  Tag_ABI_FP_number_model: IEEE 754  
  Tag_ABI_align_needed: 8-byte  
  Tag_ABI_enum_size: int  
  Tag_ABI_HardFP_use: SP and DP  
  Tag_ABI_optimization_goals: Aggressive Speed  
  Tag_CPU_unaligned_access: v6  