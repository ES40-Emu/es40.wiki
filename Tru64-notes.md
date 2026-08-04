Eventually, Make-4.4.1 can be cajoled into building. 


Current package versions on my dev environment:

make-4.4.1  
gcc-4.7.4  
readline-8.3  
bash-3.2.57  
automake-1.18  
autoconf-2.73  
bzip2-latest  
gettext-1.0  
tar-1.26  
texinfo-4.0  
gawk-3.0.1  
autogen-5.18.7  
libiconv-1.8  

I've been building everything with --prefix=/usr/local and /usr/local in my path, as well as a few other odds and ends such as my profile....  

Profile entry as follows:  

```
# begin customs
LD_LIBRARY_PATH=/usr/local/lib
export LD_LIBRARY_PATH

LOCAL_PREFIX=/usr/local

PATH="$LOCAL_PREFIX/bin:$LOCAL_PREFIX/sbin:$PATH"
PKG_CONFIG_PATH="$LOCAL_PREFIX/lib/pkgconfig:$LOCAL_PREFIX/share/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
ACLOCAL_PATH="$LOCAL_PREFIX/share/aclocal${ACLOCAL_PATH:+:$ACLOCAL_PATH}"
INFOPATH="$LOCAL_PREFIX/share/info:$LOCAL_PREFIX/info${INFOPATH:+:$INFOPATH}"

export LOCAL_PREFIX PATH PKG_CONFIG_PATH ACLOCAL_PATH INFOPATH

C_INCLUDE_PATH="/usr/local/include${C_INCLUDE_PATH:+:$C_INCLUDE_PATH}"
CPLUS_INCLUDE_PATH="/usr/local/include${CPLUS_INCLUDE_PATH:+:$CPLUS_INCLUDE_PATH}"

export C_INCLUDE_PATH CPLUS_INCLUDE_PATH
#end customs
```

-------

Make 4.4.1 notes:

strtoll compile error, fix with (in src/config.h)

wherever #undef HAVE_STRTOLL is, comment it out (or whatever STRTOLL stuff is there) and do this:

#define have_STRTOLL 1
#define strtoll strtol

And make will compile