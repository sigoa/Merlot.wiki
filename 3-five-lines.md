
cd ./build-system/live-sdk

zsh -f

source sdk 

load devuan amd64 heads 

build_iso_dist


##  will build your ISO: _latest devuan bin packages, cloned kernel, modified options etc._