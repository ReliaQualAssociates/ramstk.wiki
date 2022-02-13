When installing RAMSTK, there are number of auxiliary files (e.g., icons, configuration files, etc.) that need to be installed.  These files are installed under $PREFIX/share/RAMSTK.  To get everything installed in its proper location a Makefile is used.  If RAMSTK is installed from PyPi only the RAMSTK application will be installed.  While this is an acceptable approach when upgrading, it will not result in a working RAMSTK if this is the initial installation.

Because RAMSTK is considered beta software, the instructions below presume installation in a virtual env.

# Initial Installation of RAMSTK

To perform the initial installation of RAMSTK, you'll need to get a copy of the source code.  You can either download the source asset associated with the release you'd like to install:

    wget https://github.com/ReliaQualAssociates/ramstk/archive/refs/tags/v0.15.14.tar.gz
    tar -xf v0.15.14.tar.gz
    cd ramstk-0.15.14
    
The other option is to clone the RAMSTK repository:

    git clone https://github.com/ReliaQualAssociates/ramstk.git
    cd ramstk.git

Once you have the source code, create a virtual environment.  The following instructions use pyenv to manage multiple python versions and poetry to manage virtual environments.  Refer to the pyenv and poetry documentation for specifics.  

    pyenv install 3.8.7
    poetry use env ~/.pyenv/shims/python3.8
    poetry shell

Now install the RAMSTK dependencies.

    make depends

Finally, install RAMSTK itself.  The default installation prefix is /usr/local on Linux so the PREFIX variable must be set to install  into the virtual environment.

    make PREFIX=$VIRTUAL_ENV install

# Upgrade Installation of RAMSTK

Upgrading RAMSTK only requires the installation of the RAMSTK application unless the release notes indicate a need to update or add auxiliary files.  Thus, the update can be made using pip.

    pip install -U --prefix=$VIRTUAL_ENV ramstk

If you cloned the RAMSTK repository, you can upgrade RAMSTK to the latest version any time.

    git switch master
    git pull
    make PREFIX=$VIRTUAL_ENV install.dev

Using the `install` target instead of the `install.dev` target will cause the Site database server configuration file to be overwritten.  You would need to repopulate and save the Site database server credentials the next time you executed RAMSTK.