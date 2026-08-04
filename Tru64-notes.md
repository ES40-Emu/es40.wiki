Eventually, Make-4.4.1 can be cajoled into building. 


Current package versions on my dev environment:

make-4.4.1  
gcc-4.7.4  

-------

Make 4.4.1 notes:

strtoll compile error, fix with (in src/config.h)

wherever #undef HAVE_STRTOLL is, comment it out (or whatever STRTOLL stuff is there) and do this:

#define have_STRTOLL 1
#define strtoll strtol

And make will compile