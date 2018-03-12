## Getting Started
Currently the kernel is not ported to any hardware. There are some porting code in the source for ARM Raspberry pi but not complete. I have ported the kernel to work on a 32-bit x86 simulator which runs on a x86 or x86_64 bit machine. The x86 simulator runs the Rose kernel threads as if running on a actual bare metal hardware(where the rose scheduler handles the application threads). As the priority is to stabilize the kernel the x86 simulator environment gives greater flexibility in debugging kernel using gdb.

### Prerequisites for running the rose kernel in the x86 simulator mode
Any Ubuntu, Debain, Fedora or any other Linux flavor should be able to build the kernel. I personally use Debain machine. If you are running on x86_64 please install libc 32-bit (/lib32/libc.so.6). Below are the library dependencies for the rose kernel to be built. `rosex86` is the Rose kernel binary which has the application threads as well the x86 simulator.
```
$ ldd rosex86
	linux-gate.so.1 (0xf77b3000)
	libc.so.6 => /lib32/libc.so.6 (0xf75fc000)
	/lib/ld-linux.so.2 (0xf77b6000)
```


### Folder structure
```
apps/          - The actual application using the kernel APIs
arch/          - Arch specific code
kernel/        - Rose kernel files
kernel/include - Rose kernel include files
drivers/       - All device drivers
include/       - Common include files
lib/           - Common C library routines
scripts/       - Build scripts
testapps/      - Kernel test applications
utils/         - Utilties for test or debugging
out/           - obj files for the build
```

### Building the rose kernel in the x86 simulator mode
```
git clone https://github.com/arulbose/rose.git
cd rose
make -f scripts/Makefile.x86 
```
thats it. It builds a executable named `rosex86` which has the kernel, applications and x86 simualtor port built-in.

To run

```
./rosex86
*************************************************************** 
*********** ROSE Real Time operating system experiment v0_x ***** 
***************************************************************
< The below are the application thread prints >
```
In the x86 simulator mode fake interruts are sent to the kernel interrupt management service using Linux signals. To run the Rose kernel, 'rosex86' process should be fed with clock ticks. There are 2 clock tick binaries in rose/utils/system_clk_100ms(100 ms ticks) and rose/utils/system_clk_10ms(10ms ticks). Please copy the tick executable to rose/ folder and run in a different terminal after executing 'rosex86'

```
cd rose
cp utils/system_clk_100ms .
./system_clk_100ms
```
## Running the tests
All application files should be in rose/apps folder. There is a reference application named main.c in rose/apps folder. The apps/rose_defines.h file has the kernel configuration for the application tasks. You can write you own application files with a different kernel configuration. Make sure to add the application file names in to makefile scripts/Makefile.x86. The other test reference applications c files are present in rose/testapps.
