## Content

## Prerequisites
1. Python 3.12
2. Open Babel
3. PostgreSQL

## Open Babel
Open Babel is used to convert different chemical file extensions. Need to add this into the backend so that the files are consistent. Using Open Babel all incoming structure files are converted to xyz before run on psi4 or stored in bucket storage (S3).

There are two parts to installing Open Babel:
- Installing the appropriate binaries on the executing machine.
- Installing the python library using pip (after setting up virtual environment below)

The dependency, building and installation guidance can be found on [Open Babel](https://openbabel.org/index.html) website. Depending on the operating system you are running, the binaries may be available as a package. This is true of most mainstream linux distributions as well as Microsoft Windows. If that is not the case, consult the link above, specifically the “Compiling Open Babel” section, however, this is not a process that is easy or necessary in most cases.

- [Windows](https://openbabel.org/docs/Installation/install.html#windows)
- [Linux: Ubuntu, OpenSUSE and Fedora](https://openbabel.org/docs/Installation/install.html#linux)
- [Others: compile Open Babel yourself](https://openbabel.org/docs/Installation/install.html#compiling-open-babel).

## Install PostgreSQL
The dependency, building and installation guidance can be found on [PostgreSQL](https://www.postgresql.org/) website.

[PostgreSQL download page](https://www.postgresql.org/download/)

[PgAdmin](https://www.pgadmin.org/) (PostgreSQL official gui) (optional, but recommended)

[PgAdmin download page](https://www.pgadmin.org/download/)

Create a database based on sql file [datamodel.sql](https://github.com/UBCC3/UI/blob/main/datamodel.sql) in UI repo
```shell
psql --username=<db_user_name> <databasename> < /path/to/datamodel.sql
```

## Set Up Python Virtual Environment
> The specific versions stated in the requirements file can cause packages to be re-compiled if the current versions are more uptodate. This is turn may force series of packages to be installed in the operating system in order to supply the needed libraries and header files for such compilations. To avoid this, replace all instances of == with >= in requirements.txt to allow the latest versions of the packages to be installed instead. The code should work fine with the updated packages. Only if there is a problem does one need to revert to the older version specified in the requirements file.

1. Create virtual environment: `python3 -m venv env`
2. Activate the environment: `source env/bin/activate`
3. Update pip: `pip install -U pip`
4. Install package: `pip install  --no-cache-dir -r requirements.txt`
5. Install Open Babel python library: `pip install openbabel-wheel` （if module is missing)
5. Start the server at the top-level directory for the API code: `uvicorn app.main:app --reload`
6.To deactivate the environment: `deactivate`