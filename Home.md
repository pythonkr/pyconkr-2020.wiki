Welcome to the pyconkr wiki!

## Required Package

mac 사용자들을 위한 설치법

```sh
# https://github.com/python-pillow/Pillow/issues/3438
$ brew install zlib
# https://medium.com/@mohammedhammoud/install-pillow-on-mac-os-x-de2d3d0b3975
$ brew install libjpeg
```


## Trouble Shooting

### zlib 관련 문제가 발생했을 때,

The headers or library files could not be found for zlib, a required dependency when compiling Pillow from source.

https://github.com/python-pillow/Pillow/issues/3438#issuecomment-543812237

**해결법**

```sh
$ export CPATH=`xcrun --show-sdk-path`/usr/include
```