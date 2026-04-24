# Checklist: Before submitting a 42 project

1. **Evaluation slots:** Are very likely available in the very near future?
2. **Normconformity:**
    * *Norminette* check passed.
    * *(\*) - items* of norm pdf checked:
        1. All **identifiers** (functions, types, variables, etc.) names should
           be *explicit*, or a *mnemonic*, should be readable in *English*,
           with *each word separated by an under-score*.
           This applies to macros, filenames and directories as well.
        2. The allowed elements of a **header file** are:
            * header inclusions (system or not),
            * declarations,
            * defines,
            * prototypes and
            * macros.
        3. Inclusion of **unused headers** is forbidden.
        4. The **42 header** must contain several informations up-to-date,
           includingthe *creator* with *login* and *student email*
           (@student.campus),
           the date of creation, the login and date of the last update.
           Each time the file is saved on disk, the information
           should be automatically updated.
        5. **Preprocessor constants** (or #define) you create must be used
           **only for literal and constant values**.
        6. All `#define` created to bypass the norm and/or obfuscate code are
           forbidden.
        7. You can use **macros** available in standard libraries, *only if those
           ones are allowed* in the scope of the given project.
        8. Your **comments** should be in *English*, and useful.
        9. A comment cannot justify the creation of a carryall or bad function.

3. **Header protection ok?**
    * In orignal headers?
    * Name addopted in `_bonus.h`?
4. **includes aus Makefile entfernt** ...
    * def_headers.mk --> Makefile
    * def_sources.mk --> Makefile
5. **42-Header** present and ok in ...
    * Makefile, makefile,
    * `*.h` files,
    * `*.c` files.
6. **helper functions** encapsulated as `static` when in the same file.
7. **Forbidden functions** checks
    `nm -s` resp. `nm -us` passed.
8. **No unccessary files** ensured, e.g.

        ```bash
        git ls-files
        git rm .gitignore
        git rm -fr tests
        git rm -fr makefile
        git rm -fr makefile_dir
        ```

9. **libft** is present a directory (not a symbolic link to a directory!).

10. **Makefiles:**
    1. *.Phony rule(s)* is /are correct.
    2. *targets built* correctly and no *unneccesary relinking* happens

        ```Makefile
        make 
        make
        make
        make re
        -------
        make all
        --------
        make bonus
        make bonus
        ----------
        make
        ----
        make <e.g. libft.a> 
        -------------------
        make clean
        make fclean
        ```

11. **memory leaks**, **unclosed filedescriptors**, ... are not present.
   The following actions were taken / checks were done:

    1. *Debug-built* using the below flags for both
        ***compiling*** and ***linking***  
        * `-g3 -fsanitize=address,undefined,leak`  
          (for all 42 projects)
        * `-g3 -fsamitize=threads,undefined,leak`  
          (additional *separate* debug built for those 42 projects where meaningfull,
           e.g. for philosophers)
    2. *valgrind* was used with the following flags or a suitable subset of them:

        * Output Settings:
          * `--error-limit=no`,
          * `--show-error-list=yes`,

        * Analysis scope: Also consider child processes
          * `--trace-children=yes`,

        * Analysis quality:
           * `--track-origins=yes`, (if this does not slow down speed too much),
           * `--read-var-info=yes`,

        * Memory Leaks treatment:
           * `--leak-check=full`,
           * `--show-leak-kinds=all`,
           * `--errors-for-leak-kinds=all`,

        * Filedescriptors:
           * `--track-fds=all`

        * In case of an available suppresion file:
           * `--suppressions=` followed by the suppresion file

        All those flags except the last one in one command:

        ```bash
        valgrind --error-limit=no --show-error-list=yes --trace-children=yes --track-origins=yes --read-var-info=yes --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --track-fds=all
        ```

        **Warning:** Do not use valgrind on binaries that were built using 
        fsanitize flags!

    3. *funcheck -acobs* was used (or a suitable subselection of flags),
      where the longer version of the flags are:
        * `--track-allocations`,
        * `--abort-as-crash`,
        * `--all-output`,
        * `--complete-backtrace`,
        * `--show-current-test`.
