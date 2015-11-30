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

