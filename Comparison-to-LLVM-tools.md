LLVM has re-implementations of some of the Apple cctools, this page should document all features present in Apple cctools but not the LLVM implementations.

All:
- Supports iPhoneOS 1.x binaries
- Supports PowerPC binaries (except ld64)

strip:
- Apple's strip CLI interface is different. LLVM strip only implements the GNU strip CLI interface 
- Supports Mac OS X 10.5 / iPhoneOS 3.0 and below dylibs

ld64:
- Supports i386, armv6, armv7, armv7s, armv7k, and various other 32-bit architectures
- Supports Mac OS X 10.7 / iOS 6 and below

vtool:
- LLVM does not have an implementation of vtool