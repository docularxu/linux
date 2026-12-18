# SPDX-License-Identifier: GPL-2.0

CFLAGS += $(KHDR_INCLUDES)
CFLAGS += -I$(top_srcdir)/tools/include

# -fcf-protection needs zicfilp and zicfiss. Add them to the -march= the
# caller passed, if any, as GCC rejects an extension that is named twice.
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

# Passed after $(CFLAGS), where lib.mk appends USERCFLAGS: the last
# -march= wins.
# A -march= that names a CPU cannot be extended this way; the check below
# then fails and the test is skipped.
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
