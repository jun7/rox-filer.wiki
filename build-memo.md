```
//for clang
export CC=/usr/bin/clang

export CFLAGS="-march=native -Wno-pointer-sign -Wno-unused-result -O2 -pipe -fstack-protector --param=ssp-buffer-size=4 -D_FORTIFY_SOURCE=2"
export LDFLAGS="-Wl,-O1,--sort-common,--as-needed,-z,relro"

~/Apps/rox/My_rox-filer/ROX-Filer/AppRun --scan-build


//for debug
export CFLAGS="-g -march=native -O2 -pipe -fstack-protector --param=ssp-buffer-size=4 -D_FORTIFY_SOURCE=2"
~/Apps/rox/My_rox-filer/ROX-Filer/AppRun --debug


//migration
CFLAGS+="-DGDK_DISABLE_DEPRECATED -DGTK_DISABLE_DEPRECATED"


export G_DEBUG=fatal-warnings

export PATH="/usr/lib/ccache/bin/:$PATH"

export CFLAGS="-march=native -Wno-cpp -Wno-unused-result -Wno-maybe-uninitialized -O2 -pipe -fstack-protector --param=ssp-buffer-size=4 -D_FORTIFY_SOURCE=2"
export LDFLAGS="-Wl,-O1,--sort-common,--as-needed,-z,relro"

time ~/Apps/rox/My_rox-filer/ROX-Filer/AppRun --compile LIBS="-ldl -lm" > /dev/null && ~/Apps/rox/My_rox-filer/ROX-Filer/AppRun --new ~/l 


```