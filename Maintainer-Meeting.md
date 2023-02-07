This is a scratchpad for issues discussed or to be discussed in the regular maintainer meetings aiming to keep a better overview and track progress.

## 🔥 Hot Issues
* Apple Silicon [#602](https://github.com/PostgresApp/PostgresApp/issues/602)
  * Are there yet possibilities for virtualisation of macOS?: [SimpleVM](https://github.com/KhaosT/SimpleVM)? [Parallels Desktop](https://my.parallels.com/desktop/)? [UTM](https://getutm.app/)? seems not yet. Parallels will likely be the first.
    * makes cross compilation again more interesting. Will try to use multiple external SSDs till then.
  * 🔥 GUI App as Universal Binary, PostgreSQL (et al) built for single arch with arm/x86 prefixes. Does this require increasing the min. OS version?
    * this is the plan for PostgreSQL 13. _Done_: Postgres, PostGIS - _Open_: GUI, plV8
    * reevaluate Universal Binaries for pg14 
  * Update to Python 3.9 necessary? yes, for arm64. Shall we update x86_64 as well? 
  * 🔥 Which Bundle for Download? _How do we call these? Bundles, Versions, Editions, Releases?_
    * pg{9.6, 10, 11, 12, 13} x86_64, pg13 arm64
    * pg13 x86_64, arm64
    * pg12 x86_64
    * pg11 x86_64
    * pg10 x86_64 (new)
    * pg9.6 x86_64 (new)
  * Release and [Deprecation](https://www.postgresql.org/support/versioning/) Policy:
     * We build and maintain (no major library updates or min. OS changes) all supported versions with latest GUI (while possible w/o OS update) as individual single version bundles and one bundle with all supported versions
     * Once deprecated, we keep the last single version bundle of that version w/o further updates
     * 🔥 This requires that we one-off release the missing single versions, unfortunately with increased OS requirements: 9.5.25, 9.4.26 
     * If min. OS needs to be increased, we keep the last all-version bundle (like 9.5, 9.6, 10 for macOS 10.10)
     * Remove PostgresApp 1 (Legacy) downloads from Homepage
     * 🔥 Sparkle Feeds: 
       * one per supported Bundle
       * Deprecated single-version bundle or updated min. OS: just add a message pointing to the documentation
       * Multi-Version Bundle: include note on not (longer) included deprecated versions and documentation link
       * merge existing multi version feeds in one new feed 'multiversion' w/o the versions in the name
     * Discussion: Warn on use of soon to be deprecated versions: No real benefit, as users of that versions likely will rarely update and skip multiple versions. See ne GUI message `ServerStatus.DeprecatedBinaries` instead.
     * How to deal with beta version? _Simple_: only single version bundle with own sparkle feed. _More Useful_: integration in multi version bundle but unclear update paths. _Idea_: Use a separate `Postgres beta.App` for this to allow it to coexist.
  * PostgreSQL on-disk data structure should likely be incompatible (arch-dependent): Document upgrade path, detect specific error on startup and report in GUI. Early tests suggest that's not the case - how can we be sure?
* Crash on macOS 11 with endpoint_security SystemExtenstions and `EINTR` [#610](https://github.com/PostgresApp/PostgresApp/issues/610), [#616](https://github.com/PostgresApp/PostgresApp/issues/616), [#620]( https://github.com/PostgresApp/PostgresApp/issues/620)
  * We have reports mentioning `Bitdefender AV`, `Avira`, `AVG Antivirus`, `Sophos Endpoint`
  * Build a minimal environment to reproduce issue (VM?) - environment with Avast on M1 macOS 11.2 available and showing the error occasionally 
  * Build minimal workload to reliably trigger issue - still trying to get a small, reliable, self contained test case
  * 🔥 PoC Patch developed, beta version built and published. First feedback positive but still unclear if caused by unrelated factors (OS / Security Software updates). Log message not yet reported, one user is claiming not use a endpoint_security SystemExtenstion
  * Publish our patch on `-hackers` ref: [Bugs1](https://www.postgresql.org/message-id/flat/16827-7606aeb21d38c228%40postgresql.org), [Bugs2](https://www.postgresql.org/message-id/flat/16832-943d33fd58eb26e4%40postgresql.org)
* 🔥 Next [quarterly release](https://www.postgresql.org/developer/roadmap/) is scheduled for 2021-05-13 - issues related to this flagged with `🔥`
* Define policy which libraries receive minor updates during the live cycle of a PG version & per lib. what are minor updates. Also include Python dependency.

## Documentation
* General overhaul:
  * Getting Started
    * Which database shall I use
    * PostgreSQL Versions [Link](), PostgesApp Bundles, PostgresApp Versions
    * Updates: PostgresApp, Postgres minor, Postgres major, Sparkle, remember to `ALTER EXTENSION name UPDATE;`
    * Major version Upgrade strategies: `pg_dumpall`, `pg_upgrade`, which PostgresApp bundle to use, when to switch, adoption of `latest` symlink, `ALTER EXTENSION name UPDATE;`, `SELECT PostGIS_Extensions_Upgrade();` if PostGIS crosses the 3.0 border
    * Terminology: Cluster vs. Server
    * Run and manage multiple versions, ports, sidebar, autostart.
  * Error messages
    * 🔥 No / Deprecated Binaries (and their redirections - likely via HTTP meta header)
  * Backup
    * Is Timemachine a reliable backup? Can I try to restore from a Timemachine backup? Exclude
    * How to get a reliable backup (`pg_dumpall`, `pg_basebackup`)
    * Create a Server with existing Data Directory
  * Extensions
    * What extensions are bundles, how to use / activate / use them (CLI, `shared_preload_libraries`, `CREATE EXTENSION`)
    * SQL-Examples for various extensions (the automated QA-Script could benefit from that, too)
    * Build your own, (Link to) repository of 'cookbooks', [`pgxn`](https://github.com/PostgresApp/PostgresApp/issues/167) and [`pgxnclient`](https://github.com/pgxn/pgxnclient)
    * Python
* Include Links to official PostgreSQL documentation where applicable
* ~Mention crashing issue with macOS 11~
* Document BSD issues with unicode collations, describe how to use ICU collations (TB)
* Build a repository (in Wiki?) of known working cookbooks on how to build not-included extensions. Many are already contained in GitHub issues.

## App (GUI)
* 🔥 Auto-Expand sidebar [#574](https://github.com/PostgresApp/PostgresApp/issues/574#issuecomment-631113763)
* 🔥 Split a new `ServerStatus.DeprecatedBinaries` from `ServerStatus.NoBinaries`. Both with a link to documentation (stable URL with redirection). Detection via new build setting e.g. `DEPRECATED_PG_VERSIONS`
* 🔥 Hide `-arm` binaries in 'create server' dropdown on x86_64 systems
* Application Icon: Unfortunately, the vector sources are missing. We should have a Big Sur like application icon. Likely just placing the current one on a  rectangular background.
* Improve behaviour when shutting down OS [#598](https://github.com/PostgresApp/PostgresApp/issues/598)
* Handle startup errors due to lock file [#573](https://github.com/PostgresApp/PostgresApp/issues/573)
* Provide a self-contained version that allows relocation (`@loader_path` / `@rpath`) and JIT but without possibility to link or build extensions against it. **+** No more issues with broken code-signing. **+** No more "move me to `/Application`". **-** Even more 'editions'. **-** Would this be useful for many users?
* Switch to `--lc-collate=C` in initdb [#216](https://github.com/PostgresApp/PostgresApp/issues/216#issuecomment-318069686)
* Show editable `initdb` command line when opt-clicking the `Initialize` button in UI?
* In 'Server Settings' Popup add a checkbox to [exclude from TimeMachine](https://developer.apple.com/documentation/coreservices/backup_core)?
* Support assisted major version upgrades? Similar to [Debian](https://salsa.debian.org/postgresql/postgresql-common/-/blob/master/pg_upgradecluster)

## Building / Extensions
* Python 3 [#551](https://github.com/PostgresApp/PostgresApp/issues/551) 
  * Is the approach to build against python.org the best one?
  * Work on linking against Python stable ABI upstream (Upstream is [discussing](https://www.postgresql.org/message-id/flat/20211031184548.g4sxfe47n2kyi55r%40alap3.anarazel.de) dropping Python 2 support altogether)
  * Check how this does work with python virtual environments (venv)
  * Document the stuff
* `libedit` vs. `libreadline` [#144](https://github.com/PostgresApp/PostgresApp/issues/144). Licences issues, check if macOS still provides `bash` and thus the broken wrapper, fix makefile, deal with (document) conversion of history files etc. (TB has more info)
* `psql` paging misbehaviour [#607](https://github.com/PostgresApp/PostgresApp/issues/607)
* Create an overview which extensions are supported on cloud providers, review how we compare with this, maybe include more or refer to extension building documentation / repository [#504](https://github.com/PostgresApp/PostgresApp/issues/504)
* Include `boost` dependent extensions [`postgis_sfcgal`](https://github.com/PostgresApp/PostgresApp/issues/529) and [`pgrouting`](https://github.com/PostgresApp/PostgresApp/issues/288)
* Implement a QA / Test script
  * `select version();`, some `--version` calls
  * code signing
  * run all executables
  * check for being self-contained: here we include all executables, test if they use a shared lib in the homebrew and macports directories and output the details on the failed ones
```bash
find /Applications/Postgres.app/Contents/Versions/$VERSION \
	-type f -perm -u+x \
	-exec sh -c 'otool -L "$0" | grep --silent -e "/local" -e "/opt"' {} \; \
	-exec otool -L {} \;
```
  * check for architecture (universal in this case): here we include `*.a` files and all executables that are not shellscripts and not `*.la` files, test for architectures and output the details on the failed ones 
```bash
find /Applications/Postgres.app/Contents/Versions/$VERSION \
	\( -name "*.a" \
	-or -type f -perm -u+x \! -name "*.la" \! -exec sh -c 'test "$(head -c2 "$0")" == "#!"' {} \; \
	\) \! -exec lipo {} -verify_arch arm64 x86_64 \; \
	-exec lipo {} -info \;
```
  * some simple tests using extensions, mainly procedural languages
    * PL/V8: `BEGIN; CREATE EXTENSION plv8; DO $$ plv8.elog(WARNING, 'plv8.version = ' + plv8.version); $$ LANGUAGE plv8; ROLLBACK;`
  * `gdalinfo --formats`, `ogrinfo --formats`
* Support pkg-config builds against PostgresApp [#552](https://github.com/PostgresApp/PostgresApp/issues/552)
* Exclude HTML-Documentation when building PostgreSQL. This saves ~15MB per version. Further it _may_ reduce the build dependencies (till 9.6, changed 10 and 11), but we still need to build the man-pages etc.
* Is there a way to install extensions outside application package? e.g. using GUC `dynamic_library_path`? -> Likely not, as PGXS defines `MODULEDIR` (et al) as subdirectory of `$PREFIX`
* Are we fine with the '[unsupported](https://www.postgresql.org/docs/current/installation-platform-notes.html#INSTALLATION-NOTES-MACOS)' use of isysroot / PG_SYSROOT? (Updates to sysroot detection [4823621db](https://git.postgresql.org/gitweb/?p=postgresql.git;a=commit;h=4823621db), [9d23c15a0](https://git.postgresql.org/gitweb/?p=postgresql.git;a=commit;h=9d23c15a0), [50bebc1ae](https://git.postgresql.org/gitweb/?p=postgresql.git;a=commit;h=50bebc1ae), support for [older SDKs](https://commitfest.postgresql.org/33/2971/) )

## Organisational
* Go through open issues, comment and close
* Process / decide on open pull requests, esp. regarding documentation and links to GUI Tools
* Should we define Issue Templates on GitHub?
* Cleanup of branches. Put a tag on unused branches and delete them.
* [Trademark Policy](https://www.postgresql.org/about/policies/trademarks/)
* Owners of postgresql.app (connection refused), postgres.app (forward to <https://postgresapp.com>) unknown
* Sponsoring: think about [Github Sponsors](https://github.com/sponsors) [#602](https://github.com/PostgresApp/PostgresApp/issues/602#issuecomment-808339311)
* Ensure >=2 People have access to signing / sparkle certificates and Github account
* Put some Download stats (from GitHub API) on the Homepage? ([API](https://api.github.com/repos/PostgresApp/PostgresApp/releases), [Docs]( https://docs.github.com/en/rest/reference/repos#releases))
* Are the slow downloads still an issue? [#349](https://github.com/PostgresApp/PostgresApp/issues/349)
* Mention PostgresApp Licences in the Application ("All rights reserved." in about), check if we need to mention more licences of bundled libraries on the webpage / in GitHub / in the Application

## Future Stuff
### Notes for pg14:
* [`--with-lz4`](https://github.com/lz4/lz4/releases/latest)
* revisit collation topic
* revisit JIT topic
* Version Updates: (as of 2021-05-03)
  * PROJ: 8? postgis not ready as of 3.1.2
  * switch from deprecated DATUMGRID 1.8 to PROJ-DATA - possible size issue?
  * json-c 0.15
  * protobuf: 3.15.x
  * libtiff 4.3.x
  * ICU 69.x
  * plv8: 3.0.x
* revisit GDAL drivers: [raster](https://gdal.org/drivers/raster/index.html) [vector](https://gdal.org/drivers/vector/index.html) and #212, #201
* [Extension Bugs](https://wiki.postgresql.org/wiki/PostgreSQL_14_Extension_Bugs)
* [compatibility for older macOS](https://commitfest.postgresql.org/33/2971/) [committed](https://git.postgresql.org/gitweb/?p=postgresql.git;a=commit;h=f014b1b9bb8eda4e82c1805969dbae2b07b7d54d)

### python2 removal
* macOS 12.3 removes python 2, so the pythonu extension of PostgreSQL <= 12 will no longer work -> Documentation. macOS 12.0.1 till 12.2.1 may display a GUI warning if they detect the dependency: https://blog.kandji.io/apple-removing-python-2.7-what-admins-need-to-know-and-do

### pl/Perl version conflict

### Apple curl updates 2023-01
```
curl
Available for: macOS Big Sur
Impact: Multiple issues in curl
Description: Multiple issues were addressed by updating to curl
version 7.85.0.
CVE-2022-35252


curl
Available for: macOS Monterey
Impact: Multiple issues in curl
Description: Multiple issues were addressed by updating to curl
version 7.86.0.
CVE-2022-42915
CVE-2022-42916
CVE-2022-32221
CVE-2022-35260
```

### pl/TCL
* 41a2b56ae80bd13bc4cb09c48c6f873fd4382e05 may allow to include this again