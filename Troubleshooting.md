## ERROR: Applying patch readline-dispatch-multikey.patch

Error caused because _readline-dispatch-multikey.patch_ is already merged into *readline* source code. It can be fixed by removing the patch in the _meta/recipes-core/readline/readline_6.3.bb_ recipe:

    diff --git a/meta/recipes-core/readline/readline_6.3.bb b/meta/recipes-core/readline/readline_6.3.bb
    index 03132db..2ae73ea 100644
    --- a/meta/recipes-core/readline/readline_6.3.bb
    +++ b/meta/recipes-core/readline/readline_6.3.bb
    @@ -1,7 +1,6 @@
     require readline.inc
     
    -SRC_URI_append = " file://readline63-003 \
    -                   file://readline-dispatch-multikey.patch"
    +SRC_URI_append = " file://readline63-003"
     
## ERROR: could not checkout branch standard/base

Error caused because git is considering especial character for colors in terminal as part of branch names. It can be fixed by ignore colors in git configuration file.

    git config --global color.branch never

## ERRORL fatal: repository 'http://git.eclipse.org/gitroot/paho/org.eclipse.paho.mqtt.c.git/' not found

Error is caused by missing repo, it can be solved by editing:
${POKYSRC}/meta-edison/recipes-connectivity/paho-mqtt/paho-mqtt_3.1.bb

SRC_URI = "git://github.com/eclipse/paho.mqtt.c.git;protocol=http \
           file://makefile.patch"

## ERROR: Compiling ncurses-native 5.9

Error caused because host is using gcc5 compiler, need to add CPP Flags by applying patch to Poky:

    git cherry-pick e118d98

## ERROR: Compiling gmp 5.1.1

Error caused because host is using gcc5 compiler, just update to version 6.0.0:

    git cherry-pick 64df4e4 1bec8d6 25bf76a

## ERROR: Compiling eglibc cross-localdef-native 2.19

Error caused because host is using gcc5 compiler, need to add C Flags by modifying _meta/recipes-core/eglibc/cross-localedef-native_2.19.bb_ recipe:

    diff --git a/meta/recipes-core/eglibc/cross-localedef-native_2.19.bb b/meta/recipes-core/eglibc/cross-localedef-native_2.19.bb
    index 3ce0e1d..e2d0960 100644
    --- a/meta/recipes-core/eglibc/cross-localedef-native_2.19.bb
    +++ b/meta/recipes-core/eglibc/cross-localedef-native_2.19.bb
    @@ -36,7 +36,7 @@ do_move_ports() {
     }
     
     EXTRA_OECONF = "--with-glibc=${WORKDIR}/eglibc-${PV}/libc"
    -CFLAGS += "-DNOT_IN_libc=1"
    +CFLAGS += "-DNOT_IN_libc=1 -fgnu89-inline"
     
     do_configure () {
            ${S}/configure ${EXTRA_OECONF}

## ERROR: Compiling binutils 2.24

Error caused because host is using gcc5 compiler, just apply the patch to fix:

    git cherry-pick 45d0819