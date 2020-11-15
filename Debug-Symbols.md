Add to site.conf

```
INHIBIT_SYSROOT_STRIP_pn-enigma2_append = "1"
CFLAGS_pn-enigma2_append = " -ggdb "
CXXFLAGS_pn-enigma2_append = " -ggdb "
LDFLAGS_pn-enigma2_append = " -ggdb "
```