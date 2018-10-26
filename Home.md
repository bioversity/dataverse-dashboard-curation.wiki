# Installation
The following guide is for a Linux/Debian environment.

Update the system<br />
`$ sudo apt-get update`

**Install Python**<br />
`$ sudo apt-get -y install python2.7 python-pip python-dev`<br />
`$ sudo apt-get install python3-pip`

Check Python version<br />
``` bash
$ python --version
# Python 2.7.15
$ python3 --version
# Python 3.6.6
```

**Install [IPython](https://ipython.org)**<br />
`$ sudo apt-get -y install ipython ipython-notebook`
`$ sudo apt-get -y install ipython3`

**Upgrade [PIP](https://pypi.org/project/pip/)**
`$ pip install --upgrade pip`
`$ pip3 install --upgrade pip --user`

And check PIP version
``` bash
$ pip --version
# pip 18.1 from /usr/local/lib/python2.7/dist-packages/pip (python 2.7)
```

Install [Jupyter](http://jupyter.org/)<br />
`$ sudo pip install jupyter`

Install [FuzzySet](https://pypi.org/project/fuzzyset/)<br />
`$ sudo pip install fuzzyset`

---

Clone this repository and go to the notebook dir.<br />
``` shell
$ git clone git@github.com:bioversity/dataverse-dashboard-curation.git
$ cd notebook
```

Now you can launch Jupyter Notebook:<br />
```$ jupyter notebook```

If everything goes well, you'll see an output like this:
![image](https://user-images.githubusercontent.com/746559/47434002-e36bcf00-d7a1-11e8-8164-b938c3c78995.png)

Open http://localhost:8888 and you are able to work with the notebook