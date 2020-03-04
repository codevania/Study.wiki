개발 환경 설정 내역

```batch
C:\Users\KTW-NEO>cd C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install utils
Collecting utils
  Downloading https://files.pythonhosted.org/packages/55/e6/c2d2b2703e7debc8b501caae0e6f7ead148fd0faa3c8131292a599930029/utils-1.0.1-py2.py3-none-any.whl
Installing collected packages: utils
Successfully installed utils-1.0.1
WARNING: You are using pip version 19.1.1, however version 20.0.2 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>python -m pip install --upgrade pip
Collecting pip
  Downloading https://files.pythonhosted.org/packages/54/0c/d01aa759fdc501a58f431eb594a17495f15b88da142ce14b5845662c13f3/pip-20.0.2-py2.py3-none-any.whl (1.4MB)
     |████████████████████████████████| 1.4MB 252kB/s
Installing collected packages: pip
  Found existing installation: pip 19.1.1
    Uninstalling pip-19.1.1:
      Successfully uninstalled pip-19.1.1
Successfully installed pip-20.0.2

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install algorithms
Collecting algorithms
  Downloading algorithms-0.1.3-py3-none-any.whl (132 kB)
     |████████████████████████████████| 132 kB 252 kB/s
Installing collected packages: algorithms
Successfully installed algorithms-0.1.3

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install plotly==4.5.2
Collecting plotly==4.5.2
  Downloading plotly-4.5.2-py2.py3-none-any.whl (7.1 MB)
     |████████████████████████████████| 7.1 MB 6.8 MB/s
Requirement already satisfied: six in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from plotly==4.5.2) (1.11.0)
Collecting retrying>=1.3.3
  Downloading retrying-1.3.3.tar.gz (10 kB)
Installing collected packages: retrying, plotly
    Running setup.py install for retrying ... done
Successfully installed plotly-4.5.2 retrying-1.3.3

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install pandas
Collecting pandas
  Downloading pandas-1.0.1-cp36-cp36m-win32.whl (7.5 MB)
     |████████████████████████████████| 7.5 MB 6.4 MB/s
Collecting numpy>=1.13.3
  Downloading numpy-1.18.1-cp36-cp36m-win32.whl (10.8 MB)
     |████████████████████████████████| 10.8 MB 6.4 MB/s
Collecting python-dateutil>=2.6.1
  Downloading python_dateutil-2.8.1-py2.py3-none-any.whl (227 kB)
     |████████████████████████████████| 227 kB ...
Collecting pytz>=2017.2
  Downloading pytz-2019.3-py2.py3-none-any.whl (509 kB)
     |████████████████████████████████| 509 kB 6.8 MB/s
Requirement already satisfied: six>=1.5 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from python-dateutil>=2.6.1->pandas) (1.11.0)
Installing collected packages: numpy, python-dateutil, pytz, pandas
Successfully installed numpy-1.18.1 pandas-1.0.1 python-dateutil-2.8.1 pytz-2019.3

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install peakutils
Collecting peakutils
  Downloading PeakUtils-1.3.3-py3-none-any.whl (7.7 kB)
Collecting scipy
  Downloading scipy-1.4.1-cp36-cp36m-win32.whl (27.7 MB)
     |████████████████████████████████| 27.7 MB 3.3 MB/s
Requirement already satisfied: numpy in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from peakutils) (1.18.1)
Installing collected packages: scipy, peakutils
Successfully installed peakutils-1.3.3 scipy-1.4.1

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install oct2py
Collecting oct2py
  Downloading oct2py-5.0.4-py2.py3-none-any.whl (42 kB)
     |████████████████████████████████| 42 kB 94 kB/s
Collecting octave-kernel>=0.31.0
  Downloading octave_kernel-0.31.0-py3-none-any.whl (34 kB)
Requirement already satisfied: numpy>=1.12 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from oct2py) (1.18.1)
Requirement already satisfied: scipy>=0.17 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from oct2py) (1.4.1)
Collecting ipykernel
  Downloading ipykernel-5.1.4-py3-none-any.whl (116 kB)
     |████████████████████████████████| 116 kB 598 kB/s
Collecting metakernel>=0.24.0
  Downloading metakernel-0.24.3-py2.py3-none-any.whl (208 kB)
     |████████████████████████████████| 208 kB 595 kB/s
Collecting jupyter-client>=4.3.0
  Downloading jupyter_client-6.0.0-py3-none-any.whl (104 kB)
     |████████████████████████████████| 104 kB 3.3 MB/s
Collecting ipython>=5.0.0
  Downloading ipython-7.12.0-py3-none-any.whl (777 kB)
     |████████████████████████████████| 777 kB 3.3 MB/s
Collecting tornado>=4.2
  Downloading tornado-6.0.3-cp36-cp36m-win32.whl (415 kB)
     |████████████████████████████████| 415 kB 6.4 MB/s
Collecting traitlets>=4.1.0
  Downloading traitlets-4.3.3-py2.py3-none-any.whl (75 kB)
     |████████████████████████████████| 75 kB 468 kB/s
Collecting portalocker
  Downloading portalocker-1.5.2-py2.py3-none-any.whl (14 kB)
Collecting ipyparallel
  Downloading ipyparallel-6.2.4-py2.py3-none-any.whl (198 kB)
     |████████████████████████████████| 198 kB 6.8 MB/s
Collecting pexpect>=4.2
  Downloading pexpect-4.8.0-py2.py3-none-any.whl (59 kB)
     |████████████████████████████████| 59 kB 792 kB/s
Collecting pyzmq>=13
  Downloading pyzmq-19.0.0.tar.gz (1.2 MB)
     |████████████████████████████████| 1.2 MB 6.4 MB/s
Requirement already satisfied: python-dateutil>=2.1 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from jupyter-client>=4.3.0->octave-kernel>=0.31.0->oct2py) (2.8.1)
Collecting jupyter-core>=4.6.0
  Downloading jupyter_core-4.6.3-py2.py3-none-any.whl (83 kB)
     |████████████████████████████████| 83 kB 253 kB/s
Collecting prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0
  Downloading prompt_toolkit-3.0.3-py3-none-any.whl (348 kB)
     |████████████████████████████████| 348 kB 6.4 MB/s
Collecting decorator
  Downloading decorator-4.4.1-py2.py3-none-any.whl (9.2 kB)
Collecting backcall
  Downloading backcall-0.1.0.tar.gz (9.7 kB)
Collecting pygments
  Downloading Pygments-2.5.2-py2.py3-none-any.whl (896 kB)
     |████████████████████████████████| 896 kB 6.4 MB/s
Collecting jedi>=0.10
  Downloading jedi-0.16.0-py2.py3-none-any.whl (1.1 MB)
     |████████████████████████████████| 1.1 MB 6.8 MB/s
Requirement already satisfied: colorama; sys_platform == "win32" in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=5.0.0->ipykernel->octave-kernel>=0.31.0->oct2py) (0.3.9)
Collecting pickleshare
  Downloading pickleshare-0.7.5-py2.py3-none-any.whl (6.9 kB)
Requirement already satisfied: setuptools>=18.5 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=5.0.0->ipykernel->octave-kernel>=0.31.0->oct2py) (28.8.0)
Requirement already satisfied: six in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from traitlets>=4.1.0->ipykernel->octave-kernel>=0.31.0->oct2py) (1.11.0)
Collecting ipython-genutils
  Downloading ipython_genutils-0.2.0-py2.py3-none-any.whl (26 kB)
Collecting pywin32!=226; platform_system == "Windows"
  Downloading pywin32-227-cp36-cp36m-win32.whl (8.3 MB)
     |████████████████████████████████| 8.3 MB 3.2 MB/s
Collecting ptyprocess>=0.5
  Downloading ptyprocess-0.6.0-py2.py3-none-any.whl (39 kB)
Collecting wcwidth
  Downloading wcwidth-0.1.8-py2.py3-none-any.whl (17 kB)
Collecting parso>=0.5.2
  Downloading parso-0.6.1-py2.py3-none-any.whl (97 kB)
     |████████████████████████████████| 97 kB 528 kB/s
Installing collected packages: pyzmq, tornado, decorator, ipython-genutils, traitlets, pywin32, jupyter-core, jupyter-client, wcwidth, prompt-toolkit, backcall, pygments, parso, jedi, pickleshare, ipython, ipykernel, portalocker, ipyparallel, ptyprocess, pexpect, metakernel, octave-kernel, oct2py
    Running setup.py install for pyzmq ... done
    Running setup.py install for backcall ... done
Successfully installed backcall-0.1.0 decorator-4.4.1 ipykernel-5.1.4 ipyparallel-6.2.4 ipython-7.12.0 ipython-genutils-0.2.0 jedi-0.16.0 jupyter-client-6.0.0 jupyter-core-4.6.3 metakernel-0.24.3 oct2py-5.0.4 octave-kernel-0.31.0 parso-0.6.1 pexpect-4.8.0 pickleshare-0.7.5 portalocker-1.5.2 prompt-toolkit-3.0.3 ptyprocess-0.6.0 pygments-2.5.2 pywin32-227 pyzmq-19.0.0 tornado-6.0.3 traitlets-4.3.3 wcwidth-0.1.8

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install psutil
Collecting psutil
  Downloading psutil-5.7.0-cp36-cp36m-win32.whl (231 kB)
     |████████████████████████████████| 231 kB 242 kB/s
Installing collected packages: psutil
Successfully installed psutil-5.7.0

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install jupyterlab==1.2 "ipywidgets>=7.5"
Collecting jupyterlab==1.2
  Downloading jupyterlab-1.2.0-py2.py3-none-any.whl (6.4 MB)
     |████████████████████████████████| 6.4 MB 6.4 MB/s
Collecting ipywidgets>=7.5
  Downloading ipywidgets-7.5.1-py2.py3-none-any.whl (121 kB)
     |████████████████████████████████| 121 kB ...
Collecting notebook>=4.3.1
  Downloading notebook-6.0.3-py3-none-any.whl (9.7 MB)
     |████████████████████████████████| 9.7 MB 786 kB/s
Collecting jinja2>=2.10
  Downloading Jinja2-2.11.1-py2.py3-none-any.whl (126 kB)
     |████████████████████████████████| 126 kB 6.8 MB/s
Collecting jupyterlab-server~=1.0.0
  Downloading jupyterlab_server-1.0.6-py3-none-any.whl (27 kB)
Requirement already satisfied: tornado!=6.0.0,!=6.0.1,!=6.0.2 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from jupyterlab==1.2) (6.0.3)
Requirement already satisfied: traitlets>=4.3.1 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipywidgets>=7.5) (4.3.3)
Collecting nbformat>=4.2.0
  Downloading nbformat-5.0.4-py3-none-any.whl (169 kB)
     |████████████████████████████████| 169 kB 6.4 MB/s
Requirement already satisfied: ipykernel>=4.5.1 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipywidgets>=7.5) (5.1.4)
Collecting widgetsnbextension~=3.5.0
  Downloading widgetsnbextension-3.5.1-py2.py3-none-any.whl (2.2 MB)
     |████████████████████████████████| 2.2 MB 6.8 MB/s
Requirement already satisfied: ipython>=4.0.0; python_version >= "3.3" in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipywidgets>=7.5) (7.12.0)
Requirement already satisfied: jupyter-client>=5.3.4 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from notebook>=4.3.1->jupyterlab==1.2) (6.0.0)
Requirement already satisfied: ipython-genutils in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from notebook>=4.3.1->jupyterlab==1.2) (0.2.0)
Collecting nbconvert
  Downloading nbconvert-5.6.1-py2.py3-none-any.whl (455 kB)
     |████████████████████████████████| 455 kB 6.4 MB/s
Collecting Send2Trash
  Downloading Send2Trash-1.5.0-py3-none-any.whl (12 kB)
Collecting terminado>=0.8.1
  Downloading terminado-0.8.3-py2.py3-none-any.whl (33 kB)
Collecting prometheus-client
  Downloading prometheus_client-0.7.1.tar.gz (38 kB)
Requirement already satisfied: pyzmq>=17 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from notebook>=4.3.1->jupyterlab==1.2) (19.0.0)
Requirement already satisfied: jupyter-core>=4.6.1 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from notebook>=4.3.1->jupyterlab==1.2) (4.6.3)
Collecting MarkupSafe>=0.23
  Downloading MarkupSafe-1.1.1-cp36-cp36m-win32.whl (15 kB)
Collecting json5
  Downloading json5-0.9.1-py2.py3-none-any.whl (27 kB)
Collecting jsonschema>=3.0.1
  Downloading jsonschema-3.2.0-py2.py3-none-any.whl (56 kB)
     |████████████████████████████████| 56 kB 562 kB/s
Requirement already satisfied: six in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from traitlets>=4.3.1->ipywidgets>=7.5) (1.11.0)
Requirement already satisfied: decorator in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from traitlets>=4.3.1->ipywidgets>=7.5) (4.4.1)
Requirement already satisfied: pygments in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (2.5.2)
Requirement already satisfied: prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (3.0.3)
Requirement already satisfied: pickleshare in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (0.7.5)
Requirement already satisfied: jedi>=0.10 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (0.16.0)
Requirement already satisfied: backcall in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (0.1.0)
Requirement already satisfied: colorama; sys_platform == "win32" in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (0.3.9)
Requirement already satisfied: setuptools>=18.5 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (28.8.0)
Requirement already satisfied: python-dateutil>=2.1 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from jupyter-client>=5.3.4->notebook>=4.3.1->jupyterlab==1.2) (2.8.1)
Collecting testpath
  Downloading testpath-0.4.4-py2.py3-none-any.whl (163 kB)
     |████████████████████████████████| 163 kB 6.4 MB/s
Collecting pandocfilters>=1.4.1
  Downloading pandocfilters-1.4.2.tar.gz (14 kB)
Collecting bleach
  Downloading bleach-3.1.1-py2.py3-none-any.whl (150 kB)
     |████████████████████████████████| 150 kB 6.8 MB/s
Collecting entrypoints>=0.2.2
  Downloading entrypoints-0.3-py2.py3-none-any.whl (11 kB)
Collecting mistune<2,>=0.8.1
  Downloading mistune-0.8.4-py2.py3-none-any.whl (16 kB)
Collecting defusedxml
  Downloading defusedxml-0.6.0-py2.py3-none-any.whl (23 kB)
Collecting pywinpty>=0.5; os_name == "nt"
  Downloading pywinpty-0.5.7-cp36-cp36m-win32.whl (1.3 MB)
     |████████████████████████████████| 1.3 MB ...
Requirement already satisfied: pywin32>=1.0; sys_platform == "win32" in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from jupyter-core>=4.6.1->notebook>=4.3.1->jupyterlab==1.2) (227)
Collecting importlib-metadata; python_version < "3.8"
  Downloading importlib_metadata-1.5.0-py2.py3-none-any.whl (30 kB)
Collecting pyrsistent>=0.14.0
  Downloading pyrsistent-0.15.7.tar.gz (107 kB)
     |████████████████████████████████| 107 kB 6.4 MB/s
Collecting attrs>=17.4.0
  Downloading attrs-19.3.0-py2.py3-none-any.whl (39 kB)
Requirement already satisfied: wcwidth in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0->ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (0.1.8)
Requirement already satisfied: parso>=0.5.2 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from jedi>=0.10->ipython>=4.0.0; python_version >= "3.3"->ipywidgets>=7.5) (0.6.1)
Collecting webencodings
  Downloading webencodings-0.5.1-py2.py3-none-any.whl (11 kB)
Collecting zipp>=0.5
  Downloading zipp-3.0.0-py3-none-any.whl (4.8 kB)
Installing collected packages: testpath, pandocfilters, webencodings, bleach, zipp, importlib-metadata, pyrsistent, attrs, jsonschema, nbformat, MarkupSafe, jinja2, entrypoints, mistune, defusedxml, nbconvert, Send2Trash, pywinpty, terminado, prometheus-client, notebook, json5, jupyterlab-server, jupyterlab, widgetsnbextension, ipywidgets
    Running setup.py install for pandocfilters ... done
    Running setup.py install for pyrsistent ... done
    Running setup.py install for prometheus-client ... done
Successfully installed MarkupSafe-1.1.1 Send2Trash-1.5.0 attrs-19.3.0 bleach-3.1.1 defusedxml-0.6.0 entrypoints-0.3 importlib-metadata-1.5.0 ipywidgets-7.5.1 jinja2-2.11.1 json5-0.9.1 jsonschema-3.2.0 jupyterlab-1.2.0 jupyterlab-server-1.0.6 mistune-0.8.4 nbconvert-5.6.1 nbformat-5.0.4 notebook-6.0.3 pandocfilters-1.4.2 prometheus-client-0.7.1 pyrsistent-0.15.7 pywinpty-0.5.7 terminado-0.8.3 testpath-0.4.4 webencodings-0.5.1 widgetsnbextension-3.5.1 zipp-3.0.0

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install orca
Collecting orca
  Downloading orca-1.5.3-py2.py3-none-any.whl (244 kB)
     |████████████████████████████████| 244 kB 226 kB/s
Requirement already satisfied: pandas>=0.15.0 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from orca) (1.0.1)
Collecting toolz>=0.8.1
  Downloading toolz-0.10.0.tar.gz (49 kB)
     |████████████████████████████████| 49 kB 969 kB/s
Collecting tables<3.7,>=3.1; python_version >= "3.6"
  Downloading tables-3.6.1-2-cp36-cp36m-win32.whl (2.8 MB)
     |████████████████████████████████| 2.8 MB 2.2 MB/s
Requirement already satisfied: pytz>=2017.2 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from pandas>=0.15.0->orca) (2019.3)
Requirement already satisfied: python-dateutil>=2.6.1 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from pandas>=0.15.0->orca) (2.8.1)
Requirement already satisfied: numpy>=1.13.3 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from pandas>=0.15.0->orca) (1.18.1)
Collecting numexpr>=2.6.2
  Downloading numexpr-2.7.1-cp36-none-win32.whl (91 kB)
     |████████████████████████████████| 91 kB 2.6 MB/s
Requirement already satisfied: six>=1.5 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from python-dateutil>=2.6.1->pandas>=0.15.0->orca) (1.11.0)
Installing collected packages: toolz, numexpr, tables, orca
    Running setup.py install for toolz ... done
Successfully installed numexpr-2.7.1 orca-1.5.3 tables-3.6.1 toolz-0.10.0

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>pip install plotly
Requirement already satisfied: plotly in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (4.5.2)
Requirement already satisfied: six in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from plotly) (1.11.0)
Requirement already satisfied: retrying>=1.3.3 in c:\users\ktw-neo\appdata\local\programs\python\python36-32\lib\site-packages (from plotly) (1.3.3)

C:\Users\KTW-NEO\AppData\Local\Programs\Python\utils-1.0.1>npm install -g electron@6.1.4 orca
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
npm WARN deprecated left-pad@1.3.0: use String.prototype.padStart()
C:\Users\KTW-NEO\AppData\Roaming\npm\electron -> C:\Users\KTW-NEO\AppData\Roaming\npm\node_modules\electron\cli.js
C:\Users\KTW-NEO\AppData\Roaming\npm\orca -> C:\Users\KTW-NEO\AppData\Roaming\npm\node_modules\orca\bin\orca.js

> electron@6.1.4 postinstall C:\Users\KTW-NEO\AppData\Roaming\npm\node_modules\electron
> node install.js

Downloading tmp-18064-1-SHASUMS256.txt-6.1.4
[============================================>] 100.0% of 5.15 kB (5.15 kB/s)
+ electron@6.1.4
+ orca@1.2.1
added 284 packages in 35.663s
```