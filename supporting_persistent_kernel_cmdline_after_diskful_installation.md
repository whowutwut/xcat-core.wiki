<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

  - [](#)
  - [](#-1)
  - [](#-2)
- [bootloader config](#bootloader-config)
- [--append <args>](#--append-args)
- [--useLilo](#--uselilo)
- [--md5pass <crypted MD5 password for GRUB>](#--md5pass-crypted-md5-password-for-grub)
- [Use the following option to add additional boot parameters for the](#use-the-following-option-to-add-additional-boot-parameters-for-the)
- [installed system (if supported by the bootloader installer).](#installed-system-if-supported-by-the-bootloader-installer)
- [Note: options passed to the installer will be added automatically.](#note-options-passed-to-the-installer-will-be-added-automatically)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

=================================================================================

--------


-------------

For the “persistent kernel options”, the options should be specified with a prefix token “R::”, for example, to specify the redhat7 kernel option **net.ifnames=0** persistent, **R::net.ifnames=0** should be specified in the **addkcmdline** attribute.

------------------



~~~~

Kickstart:

#
# bootloader config
# --append <args>
# --useLilo
# --md5pass <crypted MD5 password for GRUB>
#
bootloader --append="KERNEL OPTIONS "

~~~~


~~~~

Autoyast:
   <bootloader>
      <write_bootloader config:type="boolean">true</write_bootloader>
      <activate config:type="boolean">true</activate>
      <kernel_parameters>KERNEL OPTIONS</kernel_parameters>
      <lba_support config:type="boolean">false</lba_support>
      <linear config:type="boolean">false</linear>
      <location>mbr</location>
    </bootloader> 

~~~~


~~~~

Preseed:

# Use the following option to add additional boot parameters for the
# installed system (if supported by the bootloader installer).
# Note: options passed to the installer will be added automatically.
d-i debian-installer/add-kernel-opts KERNEL OPTIONS

~~~~