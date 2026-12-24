include $(TOPDIR)/rules.mk

PKG_NAME:=mesa
PKG_VERSION:=26.3.1
PKG_RELEASE:=7

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-vendor.tar.zst
PKG_SOURCE_URL:=@OPENWRT
PKG_SOURCE_PROTO:=meson-vendor-wraps
PKG_VENDOR_FILE:=$(PKG_NAME)-$(PKG_VERSION).tar.xz
PKG_VENDOR_URL:=https://archive.mesa3d.org/
PKG_VENDOR_HASH:=4e4e438eac7b840a9383988cbb7c08dad8041da544b9319fc26d319fa7348961
PKG_VENDOR_WRAPS:=*-rs
PKG_HASH:=b9dd1698609cea943554030b5111c3fa5c06d884092f134d6dca8f17863096e6

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=BSD-3-Clause

PKG_INSTALL:=1

MESA_PYTHON_BUILD_DEPENDS:=python3/host python-mako/host python-packaging/host \
			   python-pycparser/host python-yaml/host

PKG_BUILD_DEPENDS:=$(MESA_PYTHON_BUILD_DEPENDS) glslang/host libglvnd libva vulkan-headers \
		   MESA_TARGET_LLVM:llvm MESA_USE_LLVM:mesa/host MESA_RUST:libstd-rust \
		   PACKAGE_libvulkan-virtio:venus-protocol

HOST_BUILD_DEPENDS:=$(MESA_PYTHON_BUILD_DEPENDS) spirv-tools/host MESA_USE_LLVM:llvm

PKG_CONFIG_DEPENDS:= \
	CONFIG_MESA_RUST \
	CONFIG_PACKAGE_libmesa-amd \
	CONFIG_PACKAGE_libmesa-intel \
	CONFIG_PACKAGE_libmesa-tegra \
	CONFIG_PACKAGE_libmesa-etnaviv \
	CONFIG_PACKAGE_libmesa-broadcom \
	CONFIG_PACKAGE_libmesa-nouveau \
	CONFIG_PACKAGE_libmesa-lima \
	CONFIG_PACKAGE_libmesa-panfrost \
	CONFIG_PACKAGE_libmesa-virgl \
	CONFIG_PACKAGE_libmesa-zink \
	CONFIG_PACKAGE_libmesa-softpipe \
	CONFIG_PACKAGE_libmesa-llvmpipe \
	CONFIG_PACKAGE_libvulkan-broadcom \
	CONFIG_PACKAGE_libvulkan-imagination \
	CONFIG_PACKAGE_libvulkan-intel \
	CONFIG_PACKAGE_libvulkan-intel-hasvk \
	CONFIG_PACKAGE_libvulkan-lvp \
	CONFIG_PACKAGE_libvulkan-nouveau \
	CONFIG_PACKAGE_libvulkan-panfrost \
	CONFIG_PACKAGE_libvulkan-radeon \
	CONFIG_PACKAGE_libvulkan-virtio \
	CONFIG_PACKAGE_libteflon-rocket \
	CONFIG_PACKAGE_libteflon-etnaviv \
	CONFIG_PACKAGE_librusticl-amd \
	CONFIG_PACKAGE_librusticl-intel \
	CONFIG_PACKAGE_librusticl-nouveau \
	CONFIG_PACKAGE_librusticl-tegra \
	CONFIG_PACKAGE_librusticl-panfrost \
	CONFIG_PACKAGE_librusticl-broadcom \
	CONFIG_PACKAGE_librusticl-llvmpipe \
	CONFIG_PACKAGE_librusticl-zink

TARGET_CPPFLAGS+=-Wno-format -Wno-format-security

MESON_USE_STAGING_PYTHON:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(TOPDIR)/feeds/packages/lang/python/python3-host.mk
include $(INCLUDE_DIR)/meson.mk
# after meson.mk, so that only MESA_RUST adds the Rust build dependencies
include $(INCLUDE_DIR)/rust-values.mk

PKG_CONFIG_DEPENDS += $(if $(CONFIG_MESA_RUST),$(RUST_PKG_CONFIG_DEPENDS))

MESON_HOST_VARS += PYTHONPATH="$(HOST_PYTHON3PATH)"
MESON_VARS += PYTHONPATH="$(HOST_PYTHON3PATH)"

TARGET_LDFLAGS += -Wl,--gc-sections,--as-needed

define Package/mesa/Default
  SECTION:=libs
  CATEGORY:=Libraries
  SUBMENU:=Video
  DEPENDS:=$(ATOMIC64_DEPENDS)
  TITLE:=Mesa3D
  URL:=https://www.mesa3d.org
endef

define Package/mesa3d
$(call Package/mesa/Default)
  HIDDEN:=1
endef

define Package/mesa3d/config
config HAVE_MESA
	bool
	default y

config MESA_USE_LLVM
	bool "Use LLVM to build MESA"
	depends on aarch64||arm||i386||i686||loongarch64||mips||mipsel||mips64||mips64el||riscv64||x86_64
	default y
	help
	  Build the host LLVM used by mesa_clc and the shader precompilers
	  that intel, panfrost and most libvulkan-* drivers need. LLVM is
	  cross-built and linked into a variant only where it is used at
	  run time: intel (i915), llvmpipe, libvulkan-lvp, the librusticl-*
	  OpenCL drivers and, on x86, amd (r300 on IGPs). When disabled, no
	  LLVM is built at all and only the variants without any LLVM use
	  are available.

config MESA_TARGET_LLVM
	bool
	depends on MESA_USE_LLVM
	default y if PACKAGE_libmesa-intel || PACKAGE_libmesa-llvmpipe || PACKAGE_libvulkan-lvp
	default y if PACKAGE_libmesa-amd && (i386 || i686 || x86_64)
	default y if PACKAGE_librusticl-amd || PACKAGE_librusticl-intel
	default y if PACKAGE_librusticl-nouveau || PACKAGE_librusticl-tegra
	default y if PACKAGE_librusticl-panfrost || PACKAGE_librusticl-broadcom
	default y if PACKAGE_librusticl-llvmpipe || PACKAGE_librusticl-zink

config MESA_RUST
	bool "Build the Rust components of MESA"
	depends on USE_RUST_TOOLCHAIN && MESA_USE_LLVM && HAS_ATOMIC64
	select BUILD_BINDGEN
	select USE_CBINDGEN
	default y if BUILDBOT || USE_LLVM_HOST || USE_LLVM_PREBUILT
	help
	  Build NVK (libvulkan-nouveau), the rusticl OpenCL drivers
	  (librusticl-*) and the Kraid shader compiler of panfrost, which
	  PAN_USE_KRAID enables. They need bindgen, which needs libclang:
	  without a host or prebuilt LLVM toolchain, LLVM is built from
	  source for it.
endef

# Every variant builds these files identically, so any of them packs them.
# The libmesa-* packages select them.
define Package/mesa/Common
$(call Package/mesa/Default)
  VARIANT:=*
endef

define Package/libgbm
$(call Package/mesa/Common)
  DEPENDS+=+libdrm +libexpat
  TITLE+= Generic Buffer Management library
endef

define Package/libgbm/description
  libgbm allocates buffers for the DRM devices and loads the GBM backend
  of the driver from /usr/lib/gbm.
endef

define Package/libmesa-common
$(call Package/mesa/Common)
  TITLE+= common files
endef

define Package/libmesa-common/description
  The default application workarounds and options of the Mesa drivers.
endef

define Package/libmesa
$(call Package/mesa/Common)
  DEPENDS+=+libglvnd +libgbm
  TITLE+= EGL, OpenGL ES and GBM libraries
endef

define Package/libmesa/description
  Selects libglvnd and libgbm, the libraries GL applications link. The
  drivers come in the libmesa-* packages.
endef

# libglvnd asks the EGL vendors in the order of their file names, 50 being
# the one mesa installs, and an alternative goes to the highest priority:
# hardware drivers first, then zink, then the software rasterisers.
MESA_EGL_ORDER_HW:=50
MESA_EGL_ORDER_ZINK:=60
MESA_EGL_ORDER_SW:=70
MESA_ALT_PRIO_HW:=300
MESA_ALT_PRIO_ZINK:=200
MESA_ALT_PRIO_SW:=100

# libgbm falls back to dri_gbm.so for the DRM drivers without a backend of
# their own, display controllers rendered for by a GPU (kmsro) among them.
# GBM_BACKEND=dri_<vendor> picks any installed vendor.
# $(1): vendor, $(2): priority
define MesaAlternatives
$(2):/usr/lib/gbm/dri_gbm.so:/usr/lib/gbm/dri_$(1)_gbm.so
endef

define Package/libmesa/Default
$(call Package/mesa/Default)
  DEPENDS+=+libstdcpp +zlib +libdrm +libsensors +libwayland +libzstd \
           +wayland-protocols +libglvnd +libgbm +libmesa-common
  TITLE+= OpenGL and friends
endef


define Package/libmesa-amd
$(call Package/libmesa/Default,$(1))
  TITLE+= (AMD)
  DEPENDS+=accel-support +libdrm-amdgpu +libelf \
	   @(MESA_USE_LLVM||!(i386||i686||x86_64))
  VARIANT:=amd
  ALTERNATIVES:=$(call MesaAlternatives,amd,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-amd/description
  A collection of drivers for AMD Radeon dedicated GPUs.

  AMD R300

  The R300 driver supports AMD's Radeon R300 GPU series.

  AMD R600

  The R600 driver supports AMD's Radeon HD 2000 GPU series. It's
  officially supported by AMD.

  AMD RadeonSI

  The RadeonSI OpenGL driver supports AMD's Southern Island GPUs and
  later. It's officially supported by AMD.
endef

define Package/libmesa-intel
$(call Package/libmesa/Default,$(1))
  DEPENDS+=accel-support +libdrm-intel @(i386||i686||x86_64) @MESA_USE_LLVM
  TITLE+= (Intel)
  VARIANT:=intel
  ALTERNATIVES:=$(call MesaAlternatives,intel,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-intel/description
  A collection of drivers for GPUs embedded in Intel's CPUs.

  Intel Iris

  The Iris driver supports Intel's Gen 8 hardware and later. It's
  officially supported by Intel and is their next-generation Linux OpenGL
  driver.

  Intel Crocus

  The Crocus driver supports Intel's Gen 7 hardware and earlier. It's
  based on Iris and the former i965 driver, but is not officially
  supported or endorsed by Intel.

  Intel i915

  The i915 driver supports older Intel i915 and i945 chipsets.
endef


define Package/libmesa-tegra
$(call Package/libmesa/Default,$(1))
  DEPENDS+=accel-support +libdrm-tegra @(aarch64||arm)
  TITLE+= (NVIDIA Tegra)
  VARIANT:=tegra
  ALTERNATIVES:=$(call MesaAlternatives,tegra,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-tegra/description
  The Nouveau driver built for GPUs embedded in the Tegra SoC family. It's
  a reverse-engineered, community-developed driver, and is not endorsed by
  NVIDIA.
endef


define Package/libmesa-etnaviv
$(call Package/libmesa/Default,$(1))
  DEPENDS+=accel-support @(aarch64||arm||mips||mips64||mipsel||mips64el||riscv64)
  TITLE+= (Vivante)
  VARIANT:=etnaviv
  ALTERNATIVES:=$(call MesaAlternatives,etnaviv,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-etnaviv/description
  The Etnaviv driver supports the Vivante GCxxx series of embedded GPUs.
  It's a reverse-engineered, community-developed driver, and is not
  endorsed by Vivante.
endef


define Package/libmesa-nouveau
$(call Package/libmesa/Default,$(1))
  DEPENDS+=accel-support +libdrm-nouveau
  TITLE+= (NVIDIA)
  VARIANT:=nouveau
  ALTERNATIVES:=$(call MesaAlternatives,nouveau,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-nouveau/description
  The Nouveau drivers supports a large set of NVIDIA chips, ranging from
  NV04 found in the Riva TNT card to NVF0 found in the GeForce GTX 780.
  It's a reverse-engineered, community-developed driver, and is not
  endorsed by NVIDIA.
endef


define Package/libmesa-broadcom
$(call Package/libmesa/Default,$(1))
  TITLE+= (Broadcom)
  VARIANT:=broadcom
  DEPENDS+=accel-support +libarchive @(aarch64||arm) @HAS_FPU
  ALTERNATIVES:=$(call MesaAlternatives,broadcom,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-broadcom/description
  Mesa’s VC4 graphics driver supports multiple implementations of
  Broadcom's VideoCore IV GPU. It is notably used in the Raspberry Pi 0
  through Raspberry Pi 3 hardware.
  Along with GLES 2.0, the Mesa driver also exposes OpenGL 2.1, which is
  mostly correct but with a few caveats.

  Mesa’s V3D graphics driver stack includes a conformant GLES3.1 driver
  called V3D, notably used on the Raspberry Pi 4 and Raspberry Pi 5.

  This package contains both, VC4 and V3D drivers and covers all
  RaspberryPi boards.
endef


define Package/libmesa-lima
$(call Package/libmesa/Default,$(1))
  TITLE+= (ARM Mali Utgard)
  VARIANT:=lima
  DEPENDS+=accel-support @(aarch64||arm)
  ALTERNATIVES:=$(call MesaAlternatives,lima,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-lima/description
  Lima is an open source graphics driver which supports Mali Utgard
  (Mali-4xx) embedded GPUs from ARM. It's a reverse-engineered,
  community-developed driver, and is not endorsed by ARM. Lima was
  upstreamed in Mesa 19.1 and Linux kernel 5.2.

  Product         Architecture    Status
  Mali-400        Utgard          Supported
  Mali-450        Utgard          Supported
  Mali-470        Utgard          Unsupported

  Newer Mali chips based on the Midgard/Bifrost architectures (Mali T or G
  series) are handled by the Panfrost driver, not Lima.
endef


define Package/libmesa-panfrost
$(call Package/libmesa/Default,$(1))
  TITLE+= (ARM Mali Midgard and later)
  VARIANT:=panfrost
  DEPENDS+=accel-support @(aarch64||arm) @MESA_USE_LLVM
  ALTERNATIVES:=$(call MesaAlternatives,panfrost,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-panfrost/description
  The Panfrost driver stack includes an OpenGL ES implementation for Arm
  Mali GPUs based on the Midgard, Bifrost and Valhall microarchitectures.
  It is conformant on Mali-G52, Mali-G57 and Mali-G610, but non-conformant
  on other GPUs. The following hardware is currently supported:

  Models                          Architecture    OpenGL ES       OpenGL
  T600, T620, T720                Midgard (v4)    2.0             2.1
  T760, T820, T830 T860, T880     Midgard (v5)    3.1             3.1
  G72                             Bifrost (v6)    3.1             3.1
  G31, G51, G52, G76              Bifrost (v7)    3.1             3.1
  G57                             Valhall (v9)    3.1             3.1
  G310, G610                      Valhall (v10)   3.1             3.1

  Other Midgard and Bifrost chips (e.g. G71) are not yet supported.
endef


define Package/libmesa-virgl
$(call Package/libmesa/Default,$(1))
  TITLE+= (VirtIO GL)
  VARIANT:=virgl
  DEPENDS+=accel-support
  ALTERNATIVES:=$(call MesaAlternatives,virgl,$(MESA_ALT_PRIO_HW))
endef

define Package/libmesa-virgl/description
  VirGL is a virtual 3D GPU for use inside QEMU virtual machines, that
  allows the guest operating system to use the capabilities of the host
  GPU to accelerate 3D rendering. The plan is to have a guest GPU that is
  fully independent of the host GPU.
endef


define Package/libmesa-zink
$(call Package/libmesa/Default,$(1))
  TITLE+= (Zink GL via Vulkan)
  VARIANT:=vulkan
  DEPENDS+=accel-support
  ALTERNATIVES:=$(call MesaAlternatives,zink,$(MESA_ALT_PRIO_ZINK))
endef

define Package/libmesa-zink/description
  The Zink driver is a Gallium driver that emits Vulkan API calls instead
  of targeting a specific GPU architecture. This can be used to get full
  desktop OpenGL support on devices that only support Vulkan.
endef


define Package/libmesa-softpipe
$(call Package/libmesa/Default,$(1))
  TITLE+= (Softpipe)
  VARIANT:=softpipe
  DEFAULT_VARIANT:=1
  ALTERNATIVES:=$(call MesaAlternatives,softpipe,$(MESA_ALT_PRIO_SW))
endef

define Package/libmesa-softpipe/description
  The Softpipe driver is a reference software rasterizer; it's slow but
  accurate. It's mostly useful for testing, and on systems that lack
  support for LLVM.
endef

define Package/libmesa-llvmpipe
$(call Package/libmesa/Default,$(1))
  TITLE+= (LLVMpipe)
  DEPENDS+=@MESA_USE_LLVM
  VARIANT:=llvmpipe
  ALTERNATIVES:=$(call MesaAlternatives,llvmpipe,$(MESA_ALT_PRIO_SW))
endef

define Package/libmesa-llvmpipe/description
  The Gallium LLVMpipe driver is a software rasterizer that uses LLVM to
  do runtime code generation. Shaders, point/line/triangle rasterization
  and vertex processing are implemented with LLVM IR which is translated
  to native CPU machine code. Also, the driver is multithreaded to take
  advantage of multiple CPU cores (up to 32 at this time). It's the
  fastest software rasterizer for Mesa.
endef


define Package/libvulkan-broadcom
$(call Package/mesa/Default)
  DEPENDS+=accel-support +libdisplay-info +libdrm +libexpat +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib \
	   @(arm||aarch64) @HAS_FPU
  TITLE+= Broadcom Vulkan driver
  VARIANT:=vulkan
endef

define Package/libvulkan-broadcom/description
  V3DV Vulkan graphics driver, notably used on the Raspberry Pi 4 and
  Raspberry Pi 5.
endef

define Package/libvulkan-imagination
$(call Package/mesa/Default)
  DEPENDS+=accel-support +libatomic +libdisplay-info +libdrm +libexpat +libmesa-common +libstdcpp +libudev +libwayland +libzstd \
	   +zlib @(aarch64||arm||mips||mips64||mipsel||mips64el||riscv64)
  TITLE+= Imagination PowerVR driver (EXPERIMENTAL)
  VARIANT:=vulkan
endef

define Package/libvulkan-imagination/description
  PowerVR is a Vulkan driver for Imagination Technologies PowerVR GPUs,
  starting with those based on the Rogue architecture.

  The driver is not yet fully conformant so it requires exporting
  PVR_I_WANT_A_BROKEN_VULKAN_DRIVER=1 to the environment before running
  any Vulkan content.

  The following hardware is currently in active development:

  Product         Series          B.V.N.C         Vulkan  Conformant
  GX6250          Series 6XT      4.40.2.51       1.0     No
  AXE-1-16M       A-Series        33.15.11.3      1.0     No
  BXS-4-64        B-Series        36.53.104.796   1.0     No
endef

define Package/libvulkan-intel
$(call Package/mesa/Default)
  DEPENDS+=accel-support +libdisplay-info +libdrm-intel +libexpat +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib \
	   @(i386||i686||x86_64) @MESA_USE_LLVM
  TITLE+= Intel Gen9+ Vulkan driver
  VARIANT:=vulkan
endef

define Package/libvulkan-intel/description
  Intel ANV for Skylake "Gen9" and newer graphics. It's officially
  supported by Intel and is their official Vulkan driver for Linux.
endef

define Package/libvulkan-intel-hasvk
$(call Package/mesa/Default)
  DEPENDS+=accel-support +libdisplay-info +libdrm-intel +libexpat +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib \
	   @(i386||i686||x86_64) @MESA_USE_LLVM
  TITLE+= Intel Gen7/Gen8 Vulkan driver
  VARIANT:=vulkan
endef

define Package/libvulkan-intel-hasvk/description
  The ANV vulkan driver supports Intel's Gen 7/8 hardware. It's officially
  supported by Intel and is their official Vulkan driver for Linux.
endef

define Package/libvulkan-lvp
$(call Package/mesa/Default)
  DEPENDS+=+libatomic +libdisplay-info +libdrm +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib @MESA_USE_LLVM
  TITLE+= LLVM JIT CPU rendering Vulkan driver
  VARIANT:=llvmpipe
endef

define Package/libvulkan-lvp/description
  The Vulkan LLVMpipe driver is a software rasterizer that uses LLVM to do
  runtime code generation.
endef

define Package/libvulkan-nouveau
$(call Package/mesa/Default)
  TITLE+= nouveau Vulkan driver for nVidia GPUs
  DEPENDS+=accel-support +libdisplay-info +libdrm +libelf +libexpat +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib \
	   @MESA_RUST $(RUST_ARCH_DEPENDS)
  VARIANT:=vulkan
endef

define Package/libvulkan-nouveau/description
  NVK is a Vulkan driver for NVIDIA GPUs.

  NVK currently supports Turing (RTX 20XX and GTX 16XX) and later GPUs.
  Eventually, we plan to support as far back as Kepler (GeForce 600 and
  700 series) GPUs but anything pre-Turing is currently disabled by
  default.
endef

define Package/libvulkan-panfrost
$(call Package/mesa/Default)
  DEPENDS+=accel-support +libdisplay-info +libdrm +libexpat +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib \
	   @(arm||aarch64) @MESA_USE_LLVM
  TITLE+= ARM Mali Midgard/Bifrost/Valhall Vulkan driver
  VARIANT:=vulkan
endef

define Package/libvulkan-panfrost/description
  The PanVk driver is an Open Source Vulkan driver for ARM Mali Midgard
  and Bifrost GPUs.
endef

define Package/libvulkan-radeon
$(call Package/mesa/Default)
  TITLE+= AMD Radeon Vulkan driver
  DEPENDS+=accel-support +libdisplay-info +libdrm-amdgpu +libelf +libexpat +libmesa-common +libstdcpp +libudev +libwayland \
	   +libzstd +zlib @MESA_USE_LLVM
  VARIANT:=vulkan
endef

define Package/libvulkan-radeon/description
  RADV is a Vulkan driver for AMD GCN/RDNA GPUs.
endef

define Package/libvulkan-virtio
$(call Package/mesa/Default)
  TITLE+= virtio-gpu Vulkan driver (venus)
  DEPENDS+=accel-support +libdisplay-info +libdrm +libmesa-common +libstdcpp +libudev +libwayland +libzstd +zlib \
	   @(aarch64||loongarch64||riscv64||x86_64)
  VARIANT:=vulkan
endef

define Package/libvulkan-virtio/description
  Venus is a Vulkan driver for virtio-gpu, used inside virtual machines
  to forward Vulkan API calls to a Vulkan-capable GPU on the host via
  the virtio-gpu transport.
endef

define Package/libteflon-rocket
$(call Package/mesa/Default)
  TITLE+= TFLite delegate for Rockchip RKNPU (rocket)
  DEPENDS+=+libdrm +libexpat @aarch64
  VARIANT:=teflon-rocket
endef

define Package/libteflon-rocket/description
  Mesa's "teflon" TensorFlow Lite delegate, built with the Rockchip
  RKNPU (rocket) backend. Provides hardware-accelerated TFLite
  inference on Rockchip RK3566 / RK3568 / RK3588(s) NPUs.
  The delegate is /usr/lib/libmesa-rocket/libteflon.so.
endef

define Package/libteflon-etnaviv
$(call Package/mesa/Default)
  TITLE+= TFLite delegate for VeriSilicon NPU (etnaviv)
  DEPENDS+=+libdrm +libexpat +libzstd +zlib @aarch64
  VARIANT:=etnaviv
endef

define Package/libteflon-etnaviv/description
  Mesa's "teflon" TensorFlow Lite delegate, built with the etnaviv
  backend for VeriSilicon VIP9000-class NPUs (e.g. NXP i.MX 8M Plus,
  i.MX 95). The delegate is /usr/lib/libmesa-etnaviv/libteflon.so.
endef

define Package/mesa-va/Default
$(call Package/mesa/Default)
  TITLE+= VA-API driver
endef

define Package/mesa-va-r600
$(call Package/mesa-va/Default)
  TITLE+= (AMD R600 to Northern Islands)
  DEPENDS+=+libmesa-amd
  VARIANT:=amd
endef

define Package/mesa-va-radeonsi
$(call Package/mesa-va/Default)
  TITLE+= (AMD Southern Islands and later)
  DEPENDS+=+libmesa-amd
  VARIANT:=amd
endef

define Package/mesa-va-nouveau
$(call Package/mesa-va/Default)
  TITLE+= (NVIDIA)
  DEPENDS+=+libmesa-nouveau
  VARIANT:=nouveau
endef

define Package/mesa-va-virtio-gpu
$(call Package/mesa-va/Default)
  TITLE+= (VirtIO GPU)
  DEPENDS+=+libmesa-virgl
  VARIANT:=virgl
endef

define Package/librusticl/Default
$(call Package/mesa/Default)
  DEPENDS+=+libstdcpp +libdrm +libexpat +libzstd +zlib +opencl-icd-loader \
	   +libmesa-common @MESA_RUST $(RUST_ARCH_DEPENDS)
  TITLE+= rusticl OpenCL
endef

define Package/librusticl/Default/description
  Rusticl is an OpenCL implementation on top of the Gallium drivers of
  Mesa. It is registered with the OpenCL ICD loader.
endef

define Package/librusticl-amd
$(call Package/librusticl/Default,$(1))
  TITLE+= (AMD)
  DEPENDS+=accel-support +libdrm-amdgpu +libelf
  VARIANT:=amd
endef

define Package/librusticl-amd/description
  $(call Package/librusticl/Default/description)

  This build contains the RadeonSI and R600 drivers. They are enabled with
  RUSTICL_ENABLE=radeonsi or RUSTICL_ENABLE=r600.
endef

define Package/librusticl-intel
$(call Package/librusticl/Default,$(1))
  TITLE+= (Intel)
  DEPENDS+=accel-support @(i386||i686||x86_64)
  VARIANT:=intel
endef

define Package/librusticl-intel/description
  $(call Package/librusticl/Default/description)

  This build contains the Iris driver. It is enabled with
  RUSTICL_ENABLE=iris.
endef

define Package/librusticl-nouveau
$(call Package/librusticl/Default,$(1))
  TITLE+= (NVIDIA)
  DEPENDS+=accel-support
  VARIANT:=nouveau
endef

define Package/librusticl-nouveau/description
  $(call Package/librusticl/Default/description)

  This build contains the Nouveau driver. It is enabled with
  RUSTICL_ENABLE=nouveau.
endef

define Package/librusticl-tegra
$(call Package/librusticl/Default,$(1))
  TITLE+= (NVIDIA Tegra)
  DEPENDS+=accel-support @(aarch64||arm)
  VARIANT:=tegra
endef

define Package/librusticl-tegra/description
  $(call Package/librusticl/Default/description)

  This build contains the Nouveau driver for the GPUs of the Tegra SoC
  family. It is enabled with RUSTICL_ENABLE=nouveau.
endef

define Package/librusticl-panfrost
$(call Package/librusticl/Default,$(1))
  TITLE+= (ARM Mali Midgard and later)
  DEPENDS+=accel-support @(aarch64||arm)
  VARIANT:=panfrost
endef

define Package/librusticl-panfrost/description
  $(call Package/librusticl/Default/description)

  This build contains the Panfrost driver, which is enabled by default.
endef

define Package/librusticl-broadcom
$(call Package/librusticl/Default,$(1))
  TITLE+= (Broadcom)
  DEPENDS+=accel-support @(aarch64||arm) @HAS_FPU
  VARIANT:=broadcom
endef

define Package/librusticl-broadcom/description
  $(call Package/librusticl/Default/description)

  This build contains the V3D driver of the Raspberry Pi 4 and 5. It is
  enabled with RUSTICL_ENABLE=v3d.
endef

define Package/librusticl-llvmpipe
$(call Package/librusticl/Default,$(1))
  TITLE+= (LLVMpipe)
  VARIANT:=llvmpipe
endef

define Package/librusticl-llvmpipe/description
  $(call Package/librusticl/Default/description)

  This build contains the LLVMpipe software rasterizer, which runs OpenCL
  kernels on the CPU. It is enabled with RUSTICL_ENABLE=llvmpipe.
endef

define Package/librusticl-zink
$(call Package/librusticl/Default,$(1))
  TITLE+= (Zink via Vulkan)
  DEPENDS+=accel-support +vulkan-loader
  VARIANT:=vulkan
endef

define Package/librusticl-zink/description
  $(call Package/librusticl/Default/description)

  This build contains the Zink driver, which runs OpenCL on top of a
  Vulkan driver. It is enabled with RUSTICL_ENABLE=zink.
endef

ifneq ($(CONFIG_PACKAGE_libvulkan-broadcom),)
  VULKAN_DRIVERS+=broadcom
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-imagination),)
  VULKAN_DRIVERS+=imagination
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-intel),)
  VULKAN_DRIVERS+=intel
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-intel-hasvk),)
  VULKAN_DRIVERS+=intel_hasvk
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-nouveau),)
  VULKAN_DRIVERS+=nouveau
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-panfrost),)
  VULKAN_DRIVERS+=panfrost
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-radeon),)
  VULKAN_DRIVERS+=amd
endif

ifneq ($(CONFIG_PACKAGE_libvulkan-virtio),)
  VULKAN_DRIVERS+=virtio
endif

MESON_HOST_ARGS += \
	-Dplatforms= \
	-Dglx=disabled \
	-Degl=disabled \
	-Dgbm=disabled \
	-Dgles1=disabled \
	-Dgles2=disabled \
	-Dglvnd=disabled \
	-Dopengl=false \
	-Dandroid-stub=false \
	-Dlibunwind=disabled \
	-Dvalgrind=disabled \
	-Dgallium-drivers= \
	-Dvulkan-drivers= \
	-Dshared-llvm=disabled \
	-Ddraw-use-llvm=false \
	-Dintel-elk=true

ifneq ($(CONFIG_MESA_USE_LLVM),)
MESON_HOST_ARGS += \
	-Dtools=nir,imagination,panfrost \
	-Dllvm=enabled \
	-Dmesa-clc=enabled \
	-Dprecomp-compiler=enabled \
	-Dstatic-libclc=all \
	-Dinstall-mesa-clc=true \
	-Dinstall-precomp-compiler=true
else
MESON_HOST_ARGS += \
	-Dtools=nir \
	-Dllvm=disabled \
	-Dmesa-clc=disabled \
	-Dprecomp-compiler=disabled
endif

MESA_LLVM_VARIANTS:=intel llvmpipe $(if $(filter i386 i686 x86_64,$(ARCH)),amd)
MESA_VARIANT_LLVM:=$(if $(CONFIG_MESA_USE_LLVM),$(filter $(MESA_LLVM_VARIANTS),$(BUILD_VARIANT)))

MESA_RUSTICL_VARIANTS:= \
	$(if $(CONFIG_PACKAGE_librusticl-amd),amd) \
	$(if $(CONFIG_PACKAGE_librusticl-intel),intel) \
	$(if $(CONFIG_PACKAGE_librusticl-nouveau),nouveau) \
	$(if $(CONFIG_PACKAGE_librusticl-tegra),tegra) \
	$(if $(CONFIG_PACKAGE_librusticl-panfrost),panfrost) \
	$(if $(CONFIG_PACKAGE_librusticl-broadcom),broadcom) \
	$(if $(CONFIG_PACKAGE_librusticl-llvmpipe),llvmpipe) \
	$(if $(CONFIG_PACKAGE_librusticl-zink),vulkan)
MESA_VARIANT_RUSTICL:=$(filter $(MESA_RUSTICL_VARIANTS),$(BUILD_VARIANT))
MESA_VARIANT_TARGET_LLVM:=$(MESA_VARIANT_LLVM)$(MESA_VARIANT_RUSTICL)

MESA_VENDOR:=$(patsubst teflon-%,%,$(subst vulkan,zink,$(BUILD_VARIANT)))
MESA_LIBDIR:=/usr/lib/libmesa-$(MESA_VENDOR)
MESA_VENDOR_CLASS:=$(if $(filter llvmpipe softpipe,$(MESA_VENDOR)),SW,$(if $(filter zink,$(MESA_VENDOR)),ZINK,HW))

# The GBM backend of the vendor under the names of the DRM drivers that
# only this vendor renders for.
MESA_GBM_DRM_NAMES_amd:=amdgpu radeon
MESA_GBM_DRM_NAMES_intel:=i915 xe
MESA_GBM_DRM_NAMES_tegra:=tegra
MESA_GBM_DRM_NAMES_nouveau:=nouveau
MESA_GBM_DRM_NAMES_etnaviv:=etnaviv
MESA_GBM_DRM_NAMES_broadcom:=v3d vc4
MESA_GBM_DRM_NAMES_lima:=lima
MESA_GBM_DRM_NAMES_panfrost:=panfrost panthor
MESA_GBM_DRM_NAMES_virgl:=virtio_gpu

MESON_ARGS += \
	-Dplatforms=wayland \
	-Dglx=disabled \
	-Degl=enabled \
	-Dgbm=enabled \
	-Dgles1=enabled \
	-Dgles2=enabled \
	-Dglvnd=enabled \
	-Dglvnd-vendor-name=mesa_$(MESA_VENDOR) \
	-Dopengl=true \
	-Dandroid-stub=false \
	-Dlibunwind=disabled \
	-Dvalgrind=disabled \
	-Dtools= \
	-Dllvm=$(if $(MESA_VARIANT_TARGET_LLVM),en,dis)abled \
	-Dshared-llvm=disabled \
	-Ddraw-use-llvm=$(if $(MESA_VARIANT_LLVM),true,false) \
	-Dgallium-rusticl=$(if $(MESA_VARIANT_RUSTICL),true,false) \
	-Dpanfrost-rust=$(if $(CONFIG_MESA_RUST),true,false) \
	-Dmesa-clc=$(if $(CONFIG_MESA_USE_LLVM),system,auto) \
	-Dprecomp-compiler=system \
	-Dlegacy-wayland=bind-wayland-display

ifeq ($(BUILD_VARIANT),amd)
MESON_ARGS += \
	-Dgallium-drivers=r300,r600,radeonsi
endif

ifeq ($(BUILD_VARIANT),intel)
MESON_ARGS += \
	-Dgallium-drivers=crocus,i915,iris \
	-Dintel-rt=$(if $(CONFIG_TARGET_x86_64),en,dis)abled
endif

ifeq ($(BUILD_VARIANT),tegra)
MESON_ARGS += \
	-Dgallium-drivers=tegra,nouveau \
	-Dgallium-va=disabled
endif

ifeq ($(BUILD_VARIANT),etnaviv)
MESON_ARGS += \
	-Dgallium-drivers=etnaviv \
	-Dteflon=$(if $(CONFIG_PACKAGE_libteflon-etnaviv),true,false)
endif

ifeq ($(BUILD_VARIANT),broadcom)
MESON_ARGS += \
	-Dgallium-drivers=vc4,v3d
endif

ifeq ($(BUILD_VARIANT),nouveau)
MESON_ARGS += \
	-Dgallium-drivers=nouveau
endif

ifeq ($(BUILD_VARIANT),lima)
MESON_ARGS += \
	-Dgallium-drivers=lima
endif

ifeq ($(BUILD_VARIANT),panfrost)
MESON_ARGS += \
	-Dgallium-drivers=panfrost
endif

ifeq ($(BUILD_VARIANT),virgl)
MESON_ARGS += \
	-Dgallium-drivers=virgl
endif

ifeq ($(BUILD_VARIANT),llvmpipe)
MESON_ARGS += \
	-Dgallium-drivers=llvmpipe
endif

ifeq ($(BUILD_VARIANT),softpipe)
MESON_ARGS += \
	-Dgallium-drivers=softpipe
endif

# rocket drives only the NPU, so this variant builds nothing but teflon.
ifeq ($(BUILD_VARIANT),teflon-rocket)
MESON_ARGS += \
	-Dgallium-drivers=rocket \
	-Dteflon=true \
	-Dopengl=false \
	-Degl=disabled \
	-Dgles1=disabled \
	-Dgles2=disabled \
	-Dglvnd=disabled \
	-Dgallium-va=disabled
endif

ifeq ($(BUILD_VARIANT),vulkan)
MESON_ARGS += \
	-Dgallium-drivers=zink \
	-Dvulkan-drivers=$(subst $(space),$(comma),$(strip $(VULKAN_DRIVERS)))
else ifeq ($(BUILD_VARIANT),llvmpipe)
MESON_ARGS += \
	-Dvulkan-drivers=$(if $(CONFIG_PACKAGE_libvulkan-lvp),swrast)
else
MESON_ARGS += \
	-Dvulkan-drivers=
endif

ifneq ($(MESA_VARIANT_RUSTICL),)
MESON_ARGS += -Dstatic-libclc=all
endif

ifneq ($(CONFIG_BUILD_PATENTED),)
MESON_ARGS += -Dvideo-codecs=all
else
MESON_ARGS += -Dvideo-codecs=all_free
endif

TARGET_CFLAGS += -I$(MESON_BUILD_DIR)/src/broadcom/

ifneq ($(CONFIG_MESA_USE_LLVM),)
define Host/Configure/LLVMMesa
	$(INSTALL_DIR) $(HOST_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR_HOST)/llvm-mesa/bin $(HOST_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR_HOST)/llvm-mesa/include $(HOST_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR_HOST)/llvm-mesa/lib $(HOST_BUILD_DIR)/subprojects/llvm
	$(CP) ./llvm-meson.build.in $(HOST_BUILD_DIR)/subprojects/llvm/meson.build
	LLVM_BUILDDIR=$(lastword $(wildcard $(BUILD_DIR_HOST)/llvm-mesa/llvm-project-*)) ; LLVM_VER=$$$${LLVM_BUILDDIR##*llvm-project-} ; LLVM_VER=$$$${LLVM_VER%%.src} ;\
	$(SED) "s%@LLVM_VERSION@%$$$${LLVM_VER}%" $(HOST_BUILD_DIR)/subprojects/llvm/meson.build
	LLVM_LIBS=$$$$( next_comma='' ; for lib in $(STAGING_DIR_HOST)/llvm-mesa/lib/*.a; do \
		lib=$$$${lib##*/lib} ; \
		lib=$$$${lib##*/} ; \
		lib=$$$${lib%%.a} ; \
		echo -n "$$$${next_comma}'$$$${lib}'" ; \
		next_comma=', ' ; \
	done ) ; $(SED) "s%@LLVM_LIBS@%$$$${LLVM_LIBS}%" $(HOST_BUILD_DIR)/subprojects/llvm/meson.build
	$(INSTALL_DATA) \
		$(STAGING_DIR_HOST)/llvm-mesa/lib/clang/*/include/opencl-c.h \
		$(STAGING_DIR_HOST)/llvm-mesa/lib/clang/*/include/opencl-c-base.h \
		$(HOST_BUILD_DIR)/src/compiler/clc
endef
else
define Host/Configure/LLVMMesa
endef
endif

define Host/Configure
	$(call Host/Configure/LLVMMesa)
	$(call Host/Configure/Meson)
endef


ifneq ($(MESA_VARIANT_TARGET_LLVM),)
define Build/Configure/LLVMMesa
	$(INSTALL_DIR) $(PKG_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR)/usr/bin $(PKG_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR)/usr/include $(PKG_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR)/usr/lib $(PKG_BUILD_DIR)/subprojects/llvm
	$(LN) $(STAGING_DIR)/usr/share $(PKG_BUILD_DIR)/subprojects/llvm
	$(CP) ./llvm-meson.build.in $(PKG_BUILD_DIR)/subprojects/llvm/meson.build
	LLVM_BUILDDIR=$(wildcard $(BUILD_DIR)/llvm-mesa/llvm-project-*) ; LLVM_VER=$$$${LLVM_BUILDDIR##*llvm-project-} ; LLVM_VER=$$$${LLVM_VER%%.src} ;\
	$(SED) "s%@LLVM_VERSION@%$$$${LLVM_VER}%" $(PKG_BUILD_DIR)/subprojects/llvm/meson.build
	LLVM_LIBS=$$$$( next_comma='' ; for lib in $(STAGING_DIR)/usr/lib/libclang*.a $(STAGING_DIR)/usr/lib/libLLVM*.a; do \
		lib=$$$${lib##*/lib} ; \
		lib=$$$${lib##*/} ; \
		lib=$$$${lib%%.a} ; \
		echo -n "$$$${next_comma}'$$$${lib}'" ; \
		next_comma=', ' ; \
	done ) ; $(SED) "s%@LLVM_LIBS@%$$$${LLVM_LIBS}%" $(PKG_BUILD_DIR)/subprojects/llvm/meson.build
	$(INSTALL_DATA) \
		$(STAGING_DIR)/usr/lib/clang/*/include/opencl-c.h \
		$(STAGING_DIR)/usr/lib/clang/*/include/opencl-c-base.h \
		$(PKG_BUILD_DIR)/src/compiler/clc
endef
else
define Build/Configure/LLVMMesa
endef
endif


define Build/Configure
	$(call Build/Configure/LLVMMesa)
	$(call Build/Configure/Meson)
endef

# The driver options of the Vulkan drivers, from src/util/meson.build.
MESA_DRIRC_libvulkan-radeon:=00-radv-defaults.conf 01-radv-performance.conf
MESA_DRIRC_libvulkan-broadcom:=00-v3dv-defaults.conf
MESA_DRIRC_libvulkan-imagination:=00-pvr-defaults.conf
MESA_DRIRC_libvulkan-intel:=00-anv-defaults.conf
MESA_DRIRC_libvulkan-intel-hasvk:=00-hasvk-defaults.conf
MESA_DRIRC_libvulkan-lvp:=00-lavapipe-defaults.conf
MESA_DRIRC_libvulkan-nouveau:=00-nvk-defaults.conf
MESA_DRIRC_libvulkan-panfrost:=00-panvk-defaults.conf
MESA_DRIRC_libvulkan-virtio:=00-venus-defaults.conf
MESA_DRIRC_COMMON:=00-mesa-defaults.conf
MESA_DRIRC_VULKAN:=$(MESA_DRIRC_libvulkan-radeon) $(MESA_DRIRC_libvulkan-broadcom) $(MESA_DRIRC_libvulkan-imagination) $(MESA_DRIRC_libvulkan-intel) $(MESA_DRIRC_libvulkan-intel-hasvk) $(MESA_DRIRC_libvulkan-lvp) $(MESA_DRIRC_libvulkan-nouveau) $(MESA_DRIRC_libvulkan-panfrost) $(MESA_DRIRC_libvulkan-virtio)

define Mesa/InstallDrirc
	$(if $(strip $(2)), \
		$(INSTALL_DIR) $(1)/usr/share/drirc.d; \
		$(INSTALL_DATA) $(addprefix $(PKG_INSTALL_DIR)/usr/share/drirc.d/,$(2)) \
			$(1)/usr/share/drirc.d)
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libgbm.so* $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/*.pc $(1)/usr/lib/pkgconfig
endef

define Package/libgbm/install
	$(INSTALL_DIR) $(1)/usr/lib/gbm
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libgbm.so.* $(1)/usr/lib
endef

define Package/libmesa-common/install
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_COMMON))
endef

define Package/libmesa/install
	true
endef

define Package/libmesa/Default/install
	$(INSTALL_DIR) $(1)$(MESA_LIBDIR)/gbm $(1)/usr/lib/gbm $(1)/usr/share/glvnd/egl_vendor.d
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libgallium-*_mesa_$(MESA_VENDOR).so $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libEGL_mesa_$(MESA_VENDOR).so.* $(1)$(MESA_LIBDIR)
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/gbm/dri_gbm.so $(1)$(MESA_LIBDIR)/gbm
	$(INSTALL_DATA) \
		$(PKG_INSTALL_DIR)/usr/share/glvnd/egl_vendor.d/50_mesa_$(MESA_VENDOR).json \
		$(1)/usr/share/glvnd/egl_vendor.d/$(MESA_EGL_ORDER_$(MESA_VENDOR_CLASS))_mesa_$(MESA_VENDOR).json
	$(SED) 's,"libEGL_,"$(MESA_LIBDIR)/libEGL_,' \
		$(1)/usr/share/glvnd/egl_vendor.d/$(MESA_EGL_ORDER_$(MESA_VENDOR_CLASS))_mesa_$(MESA_VENDOR).json
	for conf in $(PKG_INSTALL_DIR)/usr/share/drirc.d/*; do \
		case " $(MESA_DRIRC_COMMON) $(MESA_DRIRC_VULKAN) " in \
			*" $$$${conf##*/} "*) continue ;; \
		esac; \
		$(INSTALL_DIR) $(1)/usr/share/drirc.d; \
		$(INSTALL_DATA) "$$$$conf" $(1)/usr/share/drirc.d; \
	done
	$(LN) ../libmesa-$(MESA_VENDOR)/gbm/dri_gbm.so $(1)/usr/lib/gbm/dri_$(MESA_VENDOR)_gbm.so
	$(foreach name,$(MESA_GBM_DRM_NAMES_$(MESA_VENDOR)), \
		$(LN) dri_$(MESA_VENDOR)_gbm.so $(1)/usr/lib/gbm/$(name)_gbm.so;)
endef

# $(1): destination, $(2): VA driver name
define Mesa/InstallVa
	$(INSTALL_DIR) $(1)/usr/lib/dri
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/dri/$(2)_drv_video.so $(1)/usr/lib/dri
endef

Package/mesa-va-r600/install = $(call Mesa/InstallVa,$(1),r600)
Package/mesa-va-radeonsi/install = $(call Mesa/InstallVa,$(1),radeonsi)
Package/mesa-va-nouveau/install = $(call Mesa/InstallVa,$(1),nouveau)
Package/mesa-va-virtio-gpu/install = $(call Mesa/InstallVa,$(1),virtio_gpu)

define Package/libvulkan-radeon/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_radeon.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/radeon_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-radeon))
endef

define Package/libvulkan-broadcom/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_broadcom.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/broadcom_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-broadcom))
endef

define Package/libvulkan-imagination/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_powervr_mesa.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/powervr_mesa_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-imagination))
endef

define Package/libvulkan-intel/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_intel.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/intel_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-intel))
endef

define Package/libvulkan-intel-hasvk/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_intel_hasvk.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/intel_hasvk_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-intel-hasvk))
endef

define Package/libvulkan-lvp/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_lvp.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/lvp_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-lvp))
endef

define Package/libvulkan-nouveau/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_nouveau.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/nouveau_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-nouveau))
endef

define Package/libvulkan-panfrost/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_panfrost.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/panfrost_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-panfrost))
endef

define Package/libvulkan-virtio/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libvulkan_virtio.so $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/share/vulkan/icd.d
	$(CP) $(PKG_INSTALL_DIR)/usr/share/vulkan/icd.d/virtio_icd.*.json $(1)/usr/share/vulkan/icd.d
	$(call Mesa/InstallDrirc,$(1),$(MESA_DRIRC_libvulkan-virtio))
endef

define Package/libteflon/install
	$(INSTALL_DIR) $(1)$(MESA_LIBDIR)
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libteflon.so $(1)$(MESA_LIBDIR)
endef

define Package/librusticl/install
	$(INSTALL_DIR) $(1)$(MESA_LIBDIR) $(1)/etc/OpenCL/vendors
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libRusticlOpenCL.so.* $(1)$(MESA_LIBDIR)
	sed 's,^,$(MESA_LIBDIR)/,' $(PKG_INSTALL_DIR)/etc/OpenCL/vendors/rusticl.icd \
		> $(1)/etc/OpenCL/vendors/rusticl_$(MESA_VENDOR).icd
endef

Package/librusticl-amd/install = $(Package/librusticl/install)
Package/librusticl-intel/install = $(Package/librusticl/install)
Package/librusticl-nouveau/install = $(Package/librusticl/install)
Package/librusticl-tegra/install = $(Package/librusticl/install)
Package/librusticl-panfrost/install = $(Package/librusticl/install)
Package/librusticl-broadcom/install = $(Package/librusticl/install)
Package/librusticl-llvmpipe/install = $(Package/librusticl/install)
Package/librusticl-zink/install = $(Package/librusticl/install)

Package/libteflon-rocket/install = $(Package/libteflon/install)
Package/libteflon-etnaviv/install = $(Package/libteflon/install)

Package/libmesa-intel/install = $(Package/libmesa/Default/install)
Package/libmesa-amd/install = $(Package/libmesa/Default/install)
Package/libmesa-tegra/install = $(Package/libmesa/Default/install)
Package/libmesa-etnaviv/install = $(Package/libmesa/Default/install)
Package/libmesa-broadcom/install = $(Package/libmesa/Default/install)
Package/libmesa-lima/install = $(Package/libmesa/Default/install)
Package/libmesa-panfrost/install = $(Package/libmesa/Default/install)
Package/libmesa-nouveau/install = $(Package/libmesa/Default/install)
Package/libmesa-virgl/install = $(Package/libmesa/Default/install)
Package/libmesa-zink/install = $(Package/libmesa/Default/install)
Package/libmesa-softpipe/install = $(Package/libmesa/Default/install)
Package/libmesa-llvmpipe/install = $(Package/libmesa/Default/install)

$(eval $(call BuildPackage,mesa3d))
$(eval $(call BuildPackage,libgbm))
$(eval $(call BuildPackage,libmesa-common))
$(eval $(call BuildPackage,libmesa))
$(eval $(call BuildPackage,mesa-va-r600))
$(eval $(call BuildPackage,mesa-va-radeonsi))
$(eval $(call BuildPackage,mesa-va-nouveau))
$(eval $(call BuildPackage,mesa-va-virtio-gpu))
$(eval $(call BuildPackage,libmesa-amd))
$(eval $(call BuildPackage,libmesa-intel))
$(eval $(call BuildPackage,libmesa-tegra))
$(eval $(call BuildPackage,libmesa-etnaviv))
$(eval $(call BuildPackage,libmesa-broadcom))
$(eval $(call BuildPackage,libmesa-nouveau))
$(eval $(call BuildPackage,libmesa-lima))
$(eval $(call BuildPackage,libmesa-panfrost))
$(eval $(call BuildPackage,libmesa-virgl))
$(eval $(call BuildPackage,libmesa-zink))
$(eval $(call BuildPackage,libmesa-llvmpipe))
$(eval $(call BuildPackage,libmesa-softpipe))
$(eval $(call BuildPackage,libvulkan-broadcom))
$(eval $(call BuildPackage,libvulkan-imagination))
$(eval $(call BuildPackage,libvulkan-intel))
$(eval $(call BuildPackage,libvulkan-intel-hasvk))
$(eval $(call BuildPackage,libvulkan-lvp))
$(eval $(call BuildPackage,libvulkan-nouveau))
$(eval $(call BuildPackage,libvulkan-panfrost))
$(eval $(call BuildPackage,libvulkan-radeon))
$(eval $(call BuildPackage,libvulkan-virtio))
$(eval $(call BuildPackage,libteflon-rocket))
$(eval $(call BuildPackage,libteflon-etnaviv))
$(eval $(call BuildPackage,librusticl-amd))
$(eval $(call BuildPackage,librusticl-intel))
$(eval $(call BuildPackage,librusticl-nouveau))
$(eval $(call BuildPackage,librusticl-tegra))
$(eval $(call BuildPackage,librusticl-panfrost))
$(eval $(call BuildPackage,librusticl-broadcom))
$(eval $(call BuildPackage,librusticl-llvmpipe))
$(eval $(call BuildPackage,librusticl-zink))
$(eval $(call HostBuild))
