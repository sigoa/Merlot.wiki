_you might have a  lot of breakage. if all is green, ure very lucky (might happen)_

* the sdk drive must not be mounted nodev or noexec or something

_deboostrap may work under /  but not across drives ! (say booted from USB then not poss to build ISO on hard drive SATA partition) so  do last 2 steps in a spacious copy on hd_

 bootstrap_complete_base

 blend_preinst

 iso_prepare_strap

 build_kernel_amd64

 iso_setup_isolinux

 iso_write_isolinux_cfg  

 blend_postinst

`### at this stage og the 9 step sequence you can edit files, such as ..../build-system/live-sdk/tmp/devuan-amd64-build/bootstrap/usr/local/lib/heads/heads-welcome  ,  which is the yad script which shows up first, e.g.  change resolution to 320 x 240 `


`# iso_squash_strap  # do later where there is 8 GB space`

`# iso_xorriso_build # do later on large hd`
