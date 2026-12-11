# Kamailio Available Targets

This document lists all available targets for Kamailio with CMake, providing a brief description of each.

Use `make target_name` to execute the desired target in the build folder. `cmake --build <build-dir> --target <target>` works as well.

"Selected" modules are those chosen by `MODULE_GROUP_NAME`, `INCLUDE_MODULES`, and `EXCLUDE_MODULES` at configure time.

## Build Targets

- **all**: Builds all components (core and modules) of Kamailio.
- **clean**: Cleans up the build directory by removing all generated files.
- **GenerateParser**: Generates the configuration parser source files from the configuration parser grammar files.
- **kamailio**: Builds the Kamailio core.
- **modules**: Builds all the selected modules.
  - **[module_name]**: Compile module with name `module_name`, ie `make acc` for `acc` module.

- **kamctl**: Builds the `kamctl` utility, which is used for managing Kamailio configurations. (even though kamctl does not require building, there are some config files that are generated during the build process)
- **kamdbctl**: Builds the `kamdbctl` utility, which is used for managing Kamailio databases. (even though kamdbctl does not require building, there are some config files that are generated during the build process)
- **kamcmd**: Builds the `kamcmd` utility.
- **dbschema**: Generates the database schema for the selected databases used by Kamailio that are enabled in the configuration (`db_*` modules). **Note**: This target is NOT included in the default `all` target. You need to run it separately. If you want to install the schema, make sure to build it first.
  - **dbschema_[db_name]**: Generates the schema for one database, e.g. `dbschema_db_mysql`, `dbschema_db_postgres`, `dbschema_db_text`, `dbschema_db_mongodb` and others. `db_name` is the folder name as found in src/modules.
  - **dbschema_[db_name]_clean**: Cleans the generated schema for one database.
- **dbschema_clean**: Cleans up the database schema for all databases used by Kamailio that are enabled in the configuration (`db_*` modules).

### Database documentation

- **dbschema_docbook_xml**: Generates the database DocBook chapters from `src/lib/srdb1/schema/kamailio-*.xml` and assembles them into `<build>/doc/databases/kamailio/tables.xml`. Equivalent to `make docbook-xml` in the old Makefiles. Requires `xsltproc`.
- **dbschema_docbook_html**: Renders the combined DocBook document into `<build>/doc/databases/kamailio/tables.html`. Depends on `dbschema_docbook_xml`. Requires `xsltproc`.

  _Note: these targets are only created when `xsltproc` is found at configure time, and they are not part of the default `all` target._

## Install Targets

- **install**: Installs the built components to the specified directory.
- **uninstall**: Uninstalls the previously installed components.

## Documentation Targets

  _The documentation targets require `xsltproc`, `docbook-xsl`, and `lynx` to be installed._

Doc targets always exist, even when `BUILD_DOC=OFF` (the default). Setting `-DBUILD_DOC=ON` adds **modules_docs** and **man** to the default `all` target.

Per module:

- **[module_name]_doc_text**: Generates the text documentation in the build directory.
- **[module_name]_doc_html**: Generates the HTML documentation in the build directory.
- **[module_name]_doc**: Generates both text and HTML for the module.
- **[module_name]_readme**: Generates the text documentation and copies it into `src/modules/<module>/README`. _Note: This will overwrite the existing README files._

Selected modules only:

- **modules_readme**: Text READMEs for selected modules. _Note: This will overwrite the existing README files in source tree._
- **modules_html**: HTML documentation for selected modules.
- **modules_docs**: Both text and HTML for selected modules. Added to `all` when `BUILD_DOC=ON`.

All modules with a `doc/<module>.xml`, including unselected modules that are not excluded:

- **all_modules_readme**: Text READMEs for all modules. _Note: This will overwrite the existing README files._
- **all_modules_html**: HTML documentation for all modules.
- **all_modules_docs**: Both text and HTML for all modules.

Man pages:

- **man**: Creates the manual pages for Kamailio core and utils. Added to `all` when `BUILD_DOC=ON`.
  - **kamctl_man**: Creates the manual page for the `kamctl` and `kamdbctl` utils.
  - **kamcmd_man**: Creates the manual page for the `kamcmd` util.

Other:

- **print-modules**: Prints the modules from selected group(s), included, and excluded modules.
