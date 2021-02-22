### Step 1: Install Python

Install python from [python.org](https://www.python.org/downloads/)

Make sure you add Python to PATH

<img src="https://github.com/nimdaus/LocalActivityGenerator/raw/main/doc_asset/python.png" width="250" height="180" alt="python">


### Step 2: Get Files Ready

Download repo as .zip

<img src="https://github.com/nimdaus/LocalActivityGenerator/raw/main/doc_asset/zip.png" width="280" height="220" alt="zip">


* Move zip to its permanent home

* Unpack zip

* Unpack 7zip in Binary Folder (MSG me for password)

### Step 3: Prep Python

* [Download PIP](https://bootstrap.pypa.io/get-pip.py)

* Open an `Elevated Powershell` prompt and `cd` to `Download DIR`

* Execute `python get-pip.py`

* `cd` into unpacked `.zip` directory from **Step 2**

* Execute `python -m pip install -r requirements.txt`

### Step 4: RUN!

* Execute `python -i local.py`



***




### Step X: WTF is an `elevated powershell`

* Hit `Win + R` and type either `powershell` __or__ `cmd` and hit `enter`

* Magic! You've got a prompt open with admin rights :cool:


### Why are you reading this?

* Enable diskperf because it's useful sometimes

> From an elevated prompt execute `diskperf -Y`