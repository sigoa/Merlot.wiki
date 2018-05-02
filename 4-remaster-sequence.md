**produce your ISO in 9 easy  z-shell calls :**

bootstrap_complete_base   # sudo

blend_preinst

iso_prepare_strap

build_kernel_amd64  # 1 Gigabyte git clone , su , **_this business involves downloading 1+ Gigabyte via git_**

iso_setup_isolinux


iso_write_isolinux_cfg

blend_postinst  ## e.g. g-tomb tool and TorBrowserBundle , root-fs-overlay
## rename  ..... build-system/live-sdk/blends/devuan-live/rootfs-overlay for manual run 

**at this stage of the 9 step sequence you can edit files, such as** _..../build-system/live-sdk/tmp/devuan-amd64-build/bootstrap/usr/local/lib/heads/heads-welcome_ **, which is the yad script which users see as the very first dialogue from where they can log into an X session. Maybe have a different root & user password autoset, set up multiple screens with XRANDR etc.** _possibly do the following 2 final steps in a different partition, say for space reasons:_

iso_squash_strap 

iso_xorriso_build 

