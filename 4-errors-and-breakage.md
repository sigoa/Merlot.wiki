_you might have a  lot of breakage. if all is green, ure very lucky (might happen)_

_deboostrap may work under /  but not across drives ! (say booted from USB then not poss to build ISO on hard drive SATA partition) so  do last 2 steps in a spacious copy on hd_

 bootstrap_complete_base

 blend_preinst

 iso_prepare_strap

 build_kernel_amd64

 iso_setup_isolinux

 iso_write_isolinux_cfg  ok

 blend_postinst

`# iso_squash_strap  # do later where there is 8 GB space`

`# iso_xorriso_build # do later on large hd`
