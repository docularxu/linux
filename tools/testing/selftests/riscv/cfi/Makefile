# SPDX-License-Identifier: GPL-2.0

CFLAGS += $(KHDR_INCLUDES)
CFLAGS += -I$(top_srcdir)/tools/include

# cfitests needs zicfilp/zicfiss, but both are optional in the RVA23
# profile, so a -march= coming in via USERCFLAGS - which lib.mk appends to
# CFLAGS below - would silently drop them and leave -fcf-protection
# without the extensions it depends on.  Rather than overriding the
# requested ISA, inherit it and add only the extensions that are missing.
cfi_march := $(patsubst -march=%,%,$(lastword \
	$(filter -march=%,$(CFLAGS) $(USERCFLAGS))))
cfi_march := $(or $(cfi_march),rv64gc)

cfi_exts := $(subst _, ,$(cfi_march))

ifeq ($(filter zicfilp%,$(cfi_exts)),)
cfi_march := $(cfi_march)_zicfilp
endif

ifeq ($(filter zicfiss%,$(cfi_exts)),)
cfi_march := $(cfi_march)_zicfiss
endif

# Appended after $(CFLAGS) on the command line below so that the ISA
# computed above takes precedence over the one from USERCFLAGS.  An ISA
# that cannot be extended this way (-march=native, a CPU name, ...) makes
# the toolchain probe fail, which skips the test rather than breaking the
# build.
CFI_CFLAGS := -march=$(cfi_march) -fcf-protection=full

# Check for zicfi* extensions needs cross compiler
# which is not set until lib.mk is included
ifeq ($(LLVM)$(CC),cc)
CC := $(CROSS_COMPILE)gcc
endif


ifeq ($(shell $(CC) $(CFLAGS) $(USERCFLAGS) $(CFI_CFLAGS) -nostdlib -xc /dev/null -o /dev/null > /dev/null 2>&1; echo $$?),0)
TEST_GEN_PROGS := cfitests

$(OUTPUT)/cfitests: cfitests.c shadowstack.c
	$(CC) -o $@ $(CFLAGS) $(CFI_CFLAGS) $(LDFLAGS) $^
else

$(shell echo "Toolchain doesn't support CFI, skipping CFI kselftest." >&2)
endif

include ../../lib.mk
