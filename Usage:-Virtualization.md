## VirtualBox

You need to enable 3D hardware acceleration in VirtualBox settings. VirtualBox is not support hardware cursors, so software cursor is used instead (which is a bit slow).

## QEMU/KVM

Currently, Ubuntu Sway Remix can not run in QEMU (see https://github.com/Ubuntu-Sway/Ubuntu-Sway-Remix/issues/3). It is possible to run Ubuntu Sway Remix in Virt Manager, with enabled OpenGL/VirtIO video driver (virgl)