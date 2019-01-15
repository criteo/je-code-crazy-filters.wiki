# Crazy Insta Filters

This program has been developed in the context of ["Aujourd'hui Je Code !"](http://labs.criteo.com/2018/01/aujourdhui-je-code-teaching-girls-code/), which was aimed at high school students and
organized in the Criteo Paris Office. In its current form, it is aimed at french teenagers, so the Readme is in French. You can find a translation of the most useful parts in english here.

## Setup

For Windows users, there is an installer (see below).

The program has been developed with Python 3.6 and requires a few additional libraries. For the most realistic experience, I advise installing the [Anaconda](https://www.anaconda.com/download/#download) Python distribution.
You can use one of the following IDE :

- [Mu](https://codewith.mu/), "a simple Python editor for beginner programmers",
- Spyder, which comes free with most Python distribution, such as Anaconda,
- [PyCharm](https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=windows&code=PCC), which has a free "community edition", a professional IDE with many useful features. PyCharm works on Windows, Linux and MacOS.


### Windows

#### The easy way

Download and install [crazy_filters_installer_win.exe](https://criteois-my.sharepoint.com/:u:/g/personal/am_tousch_criteo_com/EUsAcd_YBJBLqw6NlvufM_cBWB3csY57UwqXVhOJ4O4o5g?e=SdzrPJ). This installs a WinPython distribution with the necessary packages, and the Mu editor.

#### The hard way

Start "Anaconda command line", and run the following commands :

    $ python -m pip install --upgrade pip wheel setuptools
    $ conda install numpy=1.12.1 Pillow Cython
    $ python -m pip install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew
    $ python -m pip install opencv-python
    $ python -m pip install kivy.deps.gstreamer
    $ python -m pip install kivy.deps.angle
    $ python -m pip install kivy


### MacOS

You can install `Kivy` with `Homebrew` and `pip` like this. First install dependencies with `Homebrew`.

    $ brew install pkg-config sdl2 sdl2_image sdl2_ttf sdl2_mixer gstreamer

Then install `Cython` and `Kivy` using `pip` :

    $ pip install Cython==0.26.1
    $ pip install opencv-python
    $ pip install kivy

You may have to install the development version of `Kivy`, replace the second line by this one if you run into errors:

    $ pip install https://github.com/kivy/kivy/archive/master.zip


### Linux

It is recommended to create a virtual conda environment with the given requirements files :

    $ conda create -n jecode --file conda_reqs.txt
    $ pip install -r requirements.txt
    $ source activate jecode

And again, the development version of `Kivy` may allow fixing errors (eg if camera doesn't work).


### Troubleshooting

The camera may not work correctly with some recent versions of Opencv. If you have a blank square or a very, very slow moving image, you can try reverting back to `opencv-python 3.4.0.12` with `pip install opencv-python==3.4.0.12`. This version only works with Python 3.6 though, not Python 3.7.