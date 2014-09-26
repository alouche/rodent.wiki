To setup a cross-compilation environment is extremely easy.

```bash
#List the existing Golang releases:
rodent install -l

#Install Go1.2.2 with freebsd_amd64 support
rodent install -p freebsd_amd64 go1.2.2

# Add freebsd_386 support to the existing compiler with freebsd_amd64
rodent install -p freebsd_386 go1.2.2
```