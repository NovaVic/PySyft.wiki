Was getting serialization error if I use the latest Pytorch with PySyft.
So downgraded pytorch to 1.0
However if I do usual install of PySyft - it would pull pytorch 1.2 with which we shall get the serialization error again.

To fix this I cloned Pysyft git repo and modified the requirements.txt file there to downgrade PyTorch as well as torchvision. If we do not downgrade torchvision when we downgrade torch we shall see an error message that torchvision 0.3 would need a version of torch higher than 1.0.


Describing the whole process of setting up Pytorch, Pysyft and Jupyter notebook here.
Using conda.
However instead of using full conda using Miniconda.

My OS is Ubunutu 16.4 LTS
1)
mkdir thirdparty_sw 
cd thirdparty_sw

2) wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
3) chmod 755 Miniconda3-latest-Linux-x86_64.sh
4) ./Miniconda3-latest-Linux-x86_64.sh
press yes to various prompts

and do init of conda as shown in prompt. With that conda is added to ~/.bashrc

5) To activate the base conda virtual env run

source ~/.bashrc

6) Install pytorch and cudatool and torchvision  
conda install pytorch=1.0 torchvision cudatoolkit=9.0 -c pytorch

7) git clone Pysyft repo
8) cd to PySyft
9) open requirements.txt and 
   adjust the torch and torchvision lines to look like

torch==1.0   
torchvision==0.2.2   

Save the file

10) python setup.py install  (this will install pysyft)
11) conda install numpy
12) conda install jupyter notebook  


To run jupyter notebook

from command prompt you can type
jupyter notebook
