
cd ./build-system/live-sdk

zsh -f

source sdk 

load devuan amd64 heads 

build_iso_dist


##  will build your ISO ; but the prompt 

will not actually boot then    :-( 

kernel + intrd missing from iso