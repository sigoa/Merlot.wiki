
cd ./build-system/live-sdk

zsh -f

source sdk 

load devuan amd64 heads 

build_iso_dist


##  will build your ISO: _latest devuan bin packages, cloned kernel, modified options etc._

instead of _build_iso_dist_ produce the final ISO in smaller steps more granular, where you can possibly leave out time-consuming steps, see the [remaster sequence](https://github.com/sigoa/Merlot/wiki/4-remaster-sequence)