include $(TOPDIR)/rules.mk

PKG_NAME:=llvm-project
PKG_VERSION:=23.1.6
PKG_RELEASE:=2

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).src.tar.xz
PKG_SOURCE_URL:=https://github.com/llvm/llvm-project/releases/download/llvmorg-$(PKG_VERSION)
PKG_HASH:=d3b86ab29cfb4445a6652e5c2642ccc75e04e38084dde3701d323320f35a31da
PKG_CPE_ID:=cpe:/a:llvm:llvm

SPIRV_LLVM_TRANSLATOR_VERSION:=23.1.3
SPIRV_LLVM_TRANSLATOR_FILE:=SPIRV-LLVM-Translator-$(SPIRV_LLVM_TRANSLATOR_VERSION).tar.gz
SPIRV_LLVM_TRANSLATOR_URL:=https://codeload.github.com/KhronosGroup/SPIRV-LLVM-Translator/tar.gz/v$(SPIRV_LLVM_TRANSLATOR_VERSION)?
SPIRV_LLVM_TRANSLATOR_HASH:=9ed57de3f31c575c836bef8f05ce5dfa98a8d80e64d948a02aac83c2e124f842

# The libclc release mesa's CI pins, carrying the fixes rusticl relies on.
MESA_LIBCLC_VERSION:=22.1.8.3
MESA_LIBCLC_FILE:=mesa-libclc-$(MESA_LIBCLC_VERSION).tar.zst
MESA_LIBCLC_URL:=https://gitlab.freedesktop.org/karolherbst/mesa-libclc.git
MESA_LIBCLC_SOURCE_VERSION:=87f66007242ff10e9e84bf32be84f9057f6abc75
MESA_LIBCLC_HASH:=8fef24c7518e76575e177060afba0f696f6afbb6c0255b9396ee7cdecb1975bf

HOST_BUILD_DIR:=$(BUILD_DIR_HOST)/llvm-mesa/$(PKG_NAME)-$(PKG_VERSION).src
PKG_BUILD_DIR:=$(BUILD_DIR)/llvm-mesa/$(PKG_NAME)-$(PKG_VERSION).src

CMAKE_BINARY_SUBDIR:=build
CMAKE_SOURCE_SUBDIR:=llvm

HOST_BUILD_DEPENDS:=spirv-headers/host spirv-tools/host
PKG_BUILD_DEPENDS:=llvm/host spirv-headers spirv-tools

CMAKE_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/cmake.mk

define Download/spirv-llvm-translator
  FILE:=$(SPIRV_LLVM_TRANSLATOR_FILE)
  URL:=$(SPIRV_LLVM_TRANSLATOR_URL)
  HASH:=$(SPIRV_LLVM_TRANSLATOR_HASH)
endef

define Download/mesa-libclc
  FILE:=$(MESA_LIBCLC_FILE)
  PROTO:=git
  URL:=$(MESA_LIBCLC_URL)
  SOURCE_VERSION:=$(MESA_LIBCLC_SOURCE_VERSION)
  MIRROR_HASH:=$(MESA_LIBCLC_HASH)
  SUBDIR:=mesa-libclc-$(MESA_LIBCLC_VERSION)
endef

ifneq ($(HOST_OS),Linux)
  HOST_CFLAGS := $(filter-out -I$(STAGING_DIR_HOST)/include,$(HOST_CFLAGS))
  HOST_CXXFLAGS := $(filter-out -I$(STAGING_DIR_HOST)/include,$(HOST_CXXFLAGS))
endif

LLVM_MESA_PREFIX = llvm-mesa-$(PKG_VERSION).$(HOST_OS)-$(HOST_ARCH)

CMAKE_HOST_INSTALL_PREFIX = $(STAGING_DIR_HOST)/$(LLVM_MESA_PREFIX)

CMAKE_HOST_OPTIONS += \
	-DBUILD_SHARED_LIBS=OFF \
	-DCMAKE_SKIP_RPATH=OFF \
	-DCOMPILER_RT_BUILD_SANITIZERS=OFF \
	-DCOMPILER_RT_BUILD_XRAY=OFF \
	-DCOMPILER_RT_BUILD_LIBFUZZER=OFF \
	-DCOMPILER_RT_BUILD_PROFILE=OFF \
	-DCOMPILER_RT_BUILD_MEMPROF=OFF \
	-DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD= \
	-DLLVM_TARGETS_TO_BUILD= \
	-DLLVM_ENABLE_PROJECTS="clang" \
	-DLLVM_INCLUDE_BENCHMARKS=OFF \
	-DLLVM_INCLUDE_DOCS=OFF \
	-DLLVM_INCLUDE_EXAMPLES=OFF \
	-DLLVM_INCLUDE_TESTS=OFF \
	-DLLVM_ENABLE_ASSERTIONS=OFF \
	-DLLVM_ENABLE_BINDINGS=OFF \
	-DLLVM_ENABLE_IDE=OFF \
	-DLLVM_ENABLE_LIBEDIT=OFF \
	-DLLVM_ENABLE_LIBPFM=OFF \
	-DLLVM_ENABLE_LIBXML2=OFF \
	-DLLVM_ENABLE_OCAMLDOC=OFF \
	-DLLVM_ENABLE_TERMINFO=OFF \
	-DLLVM_ENABLE_Z3_SOLVER=OFF \
	-DLLVM_ENABLE_ZLIB=OFF \
	-DLLVM_ENABLE_ZSTD=OFF \
	-DLLVM_PARALLEL_LINK_JOBS=1 \
	-DLLVM_EXTERNAL_SPIRV_HEADERS_SOURCE_DIR=$(STAGING_DIR_HOSTPKG) \
	-DLLVM_SPIRV_INCLUDE_TESTS=OFF

LLVM_TARGET_TRIPLE:=$(subst muslgnueabi,musleabi,$(subst openwrt,unknown,$(REAL_GNU_TARGET_NAME)))

LLVM_TARGET_ARCH:=$(ARCH)
LLVM_TARGETS_TO_BUILD:=
LLVM_EXPERIMENTAL_TARGETS_TO_BUILD:=

ifeq ($(ARCH),i386)
  LLVM_TARGETS_TO_BUILD:=X86
else
ifeq ($(ARCH),i586)
  LLVM_TARGETS_TO_BUILD:=X86
else
ifeq ($(ARCH),i686)
  LLVM_TARGETS_TO_BUILD:=X86
else
TARGET_LDFLAGS += $(if $(CONFIG_HAS_ATOMIC64),,-latomic)

ifeq ($(ARCH),x86_64)
  LLVM_TARGETS_TO_BUILD:=X86
else
ifeq ($(ARCH),aarch64)
  LLVM_TARGETS_TO_BUILD:=AArch64
else
ifneq ($(findstring arm,$(ARCH)),)
  LLVM_TARGETS_TO_BUILD:=ARM
else
ifeq ($(ARCH),arc)
  LLVM_EXPERIMENTAL_TARGETS_TO_BUILD:=ARC
else
ifneq ($(findstring loongarch,$(ARCH)),)
  LLVM_TARGETS_TO_BUILD:=LoongArch
else
ifneq ($(findstring mips,$(ARCH)),)
  LLVM_TARGETS_TO_BUILD:=Mips
else
ifneq ($(findstring powerpc,$(ARCH)),)
  LLVM_TARGETS_TO_BUILD:=PowerPC
else
ifneq ($(findstring riscv,$(ARCH)),)
  LLVM_TARGETS_TO_BUILD:=RISCV
else
  LLVM_TARGETS_TO_BUILD:=$(LLVM_TARGET_ARCH)
endif
endif
endif
endif
endif
endif
endif
endif
endif
endif
endif

# always include GPU targets
LLVM_TARGETS_TO_BUILD+=AMDGPU
LLVM_TARGETS_TO_BUILD+=NVPTX

CMAKE_OPTIONS += \
	-DBUILD_SHARED_LIBS=OFF \
	-DCMAKE_CROSSCOMPILING=True \
	-DCMAKE_SKIP_RPATH=OFF \
	-DCOMPILER_RT_BUILD_SANITIZERS=OFF \
	-DCOMPILER_RT_BUILD_XRAY=OFF \
	-DCOMPILER_RT_BUILD_LIBFUZZER=OFF \
	-DCOMPILER_RT_BUILD_PROFILE=OFF \
	-DCOMPILER_RT_BUILD_MEMPROF=OFF \
	-DLLVM_TARGET_ARCH=$(LLVM_TARGET_ARCH) \
	-DLLVM_TARGETS_TO_BUILD="$(subst $(space),;,$(LLVM_TARGETS_TO_BUILD))" \
	-DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD="$(subst $(space),;,$(LLVM_EXPERIMENTAL_TARGETS_TO_BUILD))" \
	-DLLVM_DEFAULT_TARGET_TRIPLE=$(LLVM_TARGET_TRIPLE) \
	-DLLVM_HOST_TRIPLE=$(LLVM_TARGET_TRIPLE) \
	-DLLVM_NATIVE_TOOL_DIR="$(STAGING_DIR_HOST)/llvm-mesa/bin" \
	-DLLVM_ENABLE_PROJECTS="clang" \
	-DLLVM_INCLUDE_BENCHMARKS=OFF \
	-DLLVM_INCLUDE_DOCS=OFF \
	-DLLVM_INCLUDE_EXAMPLES=OFF \
	-DLLVM_INCLUDE_TESTS=OFF \
	-DLLVM_ENABLE_ASSERTIONS=OFF \
	-DLLVM_ENABLE_BINDINGS=OFF \
	-DLLVM_ENABLE_IDE=OFF \
	-DLLVM_ENABLE_LIBEDIT=OFF \
	-DLLVM_ENABLE_LIBPFM=OFF \
	-DLLVM_ENABLE_LIBXML2=OFF \
	-DLLVM_ENABLE_OCAMLDOC=OFF \
	-DLLVM_ENABLE_RTTI=ON \
	-DLLVM_ENABLE_TERMINFO=OFF \
	-DLLVM_ENABLE_Z3_SOLVER=OFF \
	-DLLVM_ENABLE_ZLIB=OFF \
	-DLLVM_ENABLE_ZSTD=OFF \
	-DLLVM_PARALLEL_LINK_JOBS=1 \
	-DLLVM_EXTERNAL_SPIRV_HEADERS_SOURCE_DIR=$(STAGING_DIR)/usr \
	-DLLVM_SPIRV_INCLUDE_TESTS=OFF

define Package/llvm
  SECTION:=devel
  CATEGORY:=Development
  TITLE:=LLVM
  URL:=https://llvm.org/
  DEPENDS:=@(!powerpc64&&!powerpc||BROKEN)
  BUILDONLY:=1
endef

define Package/llvm/description
The LLVM Project is a collection of modular and reusable compiler and toolchain technologies.
endef

define Package/libclang
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=LLVM Clang library
  URL:=https://llvm.org/
  DEPENDS:=@(!powerpc64&&!powerpc||BROKEN) $(ATOMIC64_DEPENDS) +libstdcpp
endef

define Package/libclang-cpp
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=LLVM Clang C++ library
  URL:=https://llvm.org/
  DEPENDS:=@(!powerpc64&&!powerpc||BROKEN) $(ATOMIC64_DEPENDS) +libstdcpp
endef

define Package/liblto
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=LLVM LTO library
  URL:=https://llvm.org/
  DEPENDS:=@(!powerpc64&&!powerpc||BROKEN) $(ATOMIC64_DEPENDS) +libstdcpp
endef

define Package/libremarks
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=LLVM diagnostic remarks library
  URL:=https://llvm.org/
  DEPENDS:=@(!powerpc64&&!powerpc||BROKEN) $(ATOMIC64_DEPENDS) +libstdcpp
endef

define Host/Prepare
	$(call Host/Prepare/Default)
	$(STAGING_DIR_HOST)/bin/libdeflate-gzip -dc $(DL_DIR)/$(SPIRV_LLVM_TRANSLATOR_FILE) | $(TAR) -C $(HOST_BUILD_DIR)/llvm/projects $(TAR_OPTIONS)
	mkdir -p $(HOST_BUILD_DIR)/mesa-libclc
	zstdcat $(DL_DIR)/$(MESA_LIBCLC_FILE) | \
		$(TAR) -C $(HOST_BUILD_DIR)/mesa-libclc $(TAR_OPTIONS) --strip-components=1
endef

define Host/Install/libclc
	cmake -S $(HOST_BUILD_DIR)/mesa-libclc -B $(HOST_BUILD_DIR)/build-mesa-libclc \
		--no-warn-unused-cli \
		-DCMAKE_GENERATOR=Ninja \
		-DCMAKE_BUILD_TYPE=Release \
		-DCMAKE_C_COMPILER="$(CMAKE_HOST_C_COMPILER)" \
		-DCMAKE_CXX_COMPILER="$(CMAKE_HOST_CXX_COMPILER)" \
		-DCMAKE_CLC_COMPILER=$(CMAKE_HOST_INSTALL_PREFIX)/bin/clang \
		-DCMAKE_AR=$(CMAKE_HOST_INSTALL_PREFIX)/bin/llvm-ar \
		-DCMAKE_RANLIB=$(CMAKE_HOST_INSTALL_PREFIX)/bin/llvm-ranlib \
		-DCMAKE_INSTALL_PREFIX=$(CMAKE_HOST_INSTALL_PREFIX) \
		-DLLVM_DIR=$(CMAKE_HOST_INSTALL_PREFIX)/lib/cmake/llvm \
		-DLIBCLC_TARGETS_TO_BUILD="spirv-mesa3d-;spirv64-mesa3d-"
	+$(NINJA) -C $(HOST_BUILD_DIR)/build-mesa-libclc install
endef

define Host/Install
	rm -rf $(STAGING_DIR_HOST)/llvm-mesa*
	$(Host/Install/Default)
	for file in \
		clang-diff clang-fuzzer-dictionary count FileCheck lli-child-target \
		llvm-isel-fuzzer llvm-jitlink-executor llvm-lit llvm-locstats llvm-min-tblgen \
		llvm-opt-fuzzer llvm-PerfectShuffle not obj2yaml prepare_builtins split-file \
		UnicodeNameMappingGenerator yaml2obj yaml-bench \
		; do \
		$(INSTALL_BIN) $(HOST_BUILD_DIR)/build/bin/$$$${file} $(CMAKE_HOST_INSTALL_PREFIX)/bin ; \
	done
	$(Host/Install/libclc)
	ln -s $(LLVM_MESA_PREFIX) $(STAGING_DIR_HOST)/llvm-mesa
	STRIP_KMOD= PATCHELF= STRIP=strip $(SCRIPT_DIR)/rstrip.sh $(STAGING_DIR_HOST)/llvm-mesa
	echo "$(PKG_VERSION)" > $(CMAKE_HOST_INSTALL_PREFIX)/.llvm-version
	$(INSTALL_DIR) $(STAGING_DIR_HOSTPKG)/lib/pkgconfig
	$(INSTALL_DATA) $(STAGING_DIR_HOST)/llvm-mesa/lib/pkgconfig/LLVMSPIRVLib.pc $(STAGING_DIR_HOSTPKG)/lib/pkgconfig
	$(INSTALL_DATA) $(STAGING_DIR_HOST)/llvm-mesa/lib/libLLVMSPIRVLib.a $(STAGING_DIR_HOSTPKG)/lib
endef

define Host/Uninstall
	rm -rf $(STAGING_DIR_HOST)/llvm-mesa*
	rm -f $(STAGING_DIR_HOSTPKG)/lib/pkgconfig/LLVMSPIRVLib.pc
endef

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	$(INSTALL_DIR) $(1)/usr/share $(1)/usr/lib/pkgconfig
	$(CP) $(STAGING_DIR_HOST)/llvm-mesa/share/mesa-clc $(1)/usr/share
	$(INSTALL_DATA) $(STAGING_DIR_HOST)/llvm-mesa/share/pkgconfig/mesa-libclc.pc \
		$(1)/usr/lib/pkgconfig
	$(SED) 's,^libexecdir=.*,prefix=/usr\nlibexecdir=$$$${prefix}/share/mesa-clc,' \
		$(1)/usr/lib/pkgconfig/mesa-libclc.pc
endef

define Build/Prepare
	$(call Build/Prepare/Default)
	$(STAGING_DIR_HOST)/bin/libdeflate-gzip -dc $(DL_DIR)/$(SPIRV_LLVM_TRANSLATOR_FILE) | $(TAR) -C $(PKG_BUILD_DIR)/llvm/projects $(TAR_OPTIONS)
endef

define Package/libclang/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libclang.so* $(1)/usr/lib
endef

define Package/libclang-cpp/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libclang-cpp.so* $(1)/usr/lib
endef

define Package/liblto/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libLTO.so* $(1)/usr/lib
endef

define Package/libremarks/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libRemarks.so* $(1)/usr/lib
endef

$(eval $(call Download,spirv-llvm-translator))
$(eval $(call Download,mesa-libclc))
$(eval $(call BuildPackage,llvm))
$(eval $(call BuildPackage,libclang))
$(eval $(call BuildPackage,libclang-cpp))
$(eval $(call BuildPackage,liblto))
$(eval $(call BuildPackage,libremarks))
$(eval $(call HostBuild))
