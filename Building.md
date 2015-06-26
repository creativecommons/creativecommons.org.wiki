Install dependencies.

    sudo apt-get install libz-dev python-librdf

Check out source.

    git clone https://github.com/creativecommons/creativecommons.org.git
    git submodule init
    git submodule update
    cd creativecommons.org/python_env/src
    git clone https://github.com/creativecommons/license.rdf
    git clone https://github.com/creativecommons/cc.license

Activate virtual environment.

    cd .. # To creativecommons.org/python_env
    virtualenv .
    source bin/activate

Install python libraries.

    curl https://bootstrap.pypa.io/ez_setup.py > /tmp/ez_setup.py
    bin/python /tmp/ez_setup.py

Follow these instructions from line 29 (for i in 'setuptools>=0.7'...):

https://github.com/creativecommons/creativecommons.org/blob/master/scripts/bootstrap_checkout.sh
