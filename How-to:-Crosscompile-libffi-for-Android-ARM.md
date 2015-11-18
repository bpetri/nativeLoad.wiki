Libffi does compile for ARM but doesn't work out of the box for Android. The closures will not work for Android out of the box.
To solve this problem I've found the following solution:

run the autogen.sh  
run the ./configure script  
add the following two lines to fficonfig.h  
1. #define FFI_MMAP_EXEC_WRIT 1  
2. #define FFI_MMAP_EXEC_SELINUX 0  
  
make && make install  

My crosscompile script used on fedora and ubuntu: 
> //Variables to toolchain and compilers  
//Toolchain made with the make-standalone-toolchain.sh from Android ndk with the following arguments  
//android-ndk-r10e/build/tools/make-standalone-toolchain.sh --verbose --platform=$PLATFORM --install-dir=/PATHTOTOOLCHAIN --arch=arm --toolchain=arm-linux-androideabi-4.9 --system=linux-x86_64
export PATH=/PATHTOTOOLCHAIN/bin:$PATH  
export CC=arm-linux-androideabi-gcc  
export CXX=arm-linux-androideabi-g++  
// libffi  
if [ ! -d "libffi" ]; then  
  git clone https://github.com/atgreen/libffi.git  
  cd libffi  
  git checkout v3.2.1  
  cd ..  
fi  
cd libffi  
./autogen.sh  
mkdir -p build-android  
cd build-android  
../configure --prefix=$rootdir/compiled/$cpu_arch/libffi --host=arm-linux-androideabi --disable-shared   --enable-static  
echo "#define FFI_MMAP_EXEC_WRIT 1" >> fficonfig.h  
echo "#define FFI_MMAP_EXEC_SELINUX 0" >> fficonfig.h  
make && make install  
cd $libdir` 
