# Installation
The following guide is for a Linux/Debian environment and will install python 3 version.

Update the system<br />
`$ sudo apt-get update`

**Install Python**<br />
``` bash
$ sudo apt-get -y install python3 python3-dev python3-pip
```

Check Python version<br />
``` bash
$ python3 --version
# Python 3.6.6
```

**Install [IPython](https://ipython.org)**<br />
``` bash
$ sudo apt-get -y install ipython3 ipython-notebook
```
And check PIP version
``` bash
$ pip3 --version
# pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)
```

Install [Jupyter](http://jupyter.org/)<br />
`$ sudo pip3 install jupyter`

Install [FuzzySet](https://pypi.org/project/fuzzyset/)<br />
`$ sudo pip3 install fuzzyset`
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