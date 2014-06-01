To setup a cross-compilation environment is extremely easy.

### List the existing Golang releases:

> $ rodent install -l
> Available versions:
>  go1.3beta1
>  go1.3beta2
>  go1.2.2

### Install Go1.2.2 with freebsd_amd64 support

> $ rodent install -p freebsd_amd64 go1.2.2

This will setup your "standard platform" (if not already installed) + freebsd_amd64 

### Add freebsd_386 support

At this point, we have added cross-compile support for freebsd_amd64, so adding freebsd_386 is simple as:

> $ rodent install -p freebsd_386 go1.2.2

That is it!