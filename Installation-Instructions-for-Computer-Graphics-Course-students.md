Installation
============

These are the instructions that should be followed to get you started with Elements, as we will use it in the context of a Computer Graphics (CG) course.

> ⚠️ We strongly recommend using [Anaconda](https://www.anaconda.com/products/individual) for your python environment, as well as 
> [Visual Studio Code](https://code.visualstudio.com) as your IDE.

OS requirements
------------------------------

The Elements framework has been tested on the following operating systems:

1. Windows 11
2. Max OS Monterey-Ventura
3. Ubuntu 22


Clone the repository
------------------------------

Clone the Elements repository from [HERE](https://github.com/papagiannakis/Elements)

<img width="800" alt="SCR-20230920-pccl-2" src="https://github.com/papagiannakis/Elements/assets/13041399/43729f32-67ff-468b-a446-945c4f4bdc91">

<img width="800" alt="SCR-20230920-pbsp-2" src="https://github.com/papagiannakis/Elements/assets/13041399/7c5a4bf4-d7d0-452a-b45f-7bb4dc94d115">

Checkout to the `feature/CG-course` branch:

<img width="200" alt="feature1" src="https://github.com/papagiannakis/Elements/assets/13041399/804d3cb4-cb8e-43a8-aac5-0e05a3f543f5">

<img width="400" alt="feature2" src="https://github.com/papagiannakis/Elements/assets/13041399/83a6f0ea-e40b-42a8-91eb-49aa370be43e">

<img width="200" alt="feature1" src="https://github.com/papagiannakis/Elements/assets/13041399/7826c6f6-4b63-450f-87e0-83943e6eb4f1">

Visual studio code preparation
--------------------------------

Download the python extension in your visual studio code

<img width="800" alt="pythonExtension" src="https://github.com/papagiannakis/Elements/assets/13041399/e353c983-d993-4e3b-bfaf-06c532646668">

Open the Elements folder with the visual studio code


Installing Anaconda for python environment handling
-------------------------------------------------------------

We suggest to download the Anaconda package management system to keep your system clean (optional step)

Download the proper [Anaconda python distribution](https://www.anaconda.com/download) based on your system.

For Windows users, make sure you add Anaconda to the PATH environmental variable.

<img width="368" alt="AnacondaPathVariable" src="https://github.com/papagiannakis/Elements/assets/17433900/ba6a0f3c-e05a-4865-85fb-af8f8eef8892">

Creating a new python 3.8 environment
--------------------------------------------

Open a new command prompt (Ctrl + Shift + \`) in visual studio code:

<img width="800" alt="cmd" src="https://github.com/papagiannakis/Elements/assets/13041399/4908124c-93ac-4da0-9a28-b4f197e9704f">

Create a new elements conda environment with the command:

    conda create -n elements python=3.8

This creates a new environment, named elements, with a python version 3.8, which is the proper version to run Elements.

You may now activate the environment by running:

    `conda activate elements`

> ⚠️ For linux users do the following, you need to setup the variable PYOPENGL_PLATFORM to x11:
>
>     1. In terminal, run `nano ~/.bashrc`
>     2. Add the command ‘export PYOPENGL_PLATFORM=x11’ at the end of the file.
>     3. Save and quit.
>     4. Run ‘source ~/.bashrc’ for the changes to take effect.

Select the python Interpreter
--------------------------------

> ⚠️ You need to select the proper python interpreter before running any example or test.

Click the python version button on the bottom right and select the elements environment we created.

<img width="800" alt="runExample" src="https://github.com/papagiannakis/Elements/assets/13041399/d7f804bd-3218-46e5-a745-18b13ccc3249">

If the elements interpreter is not shown, click refresh to update the list.

<img width="518" alt="image" src="https://github.com/papagiannakis/Elements/assets/17433900/2b3ea506-858f-4415-9b41-32388259f22c">

Installing Elements on your environment
------------------------------------------------

Install the needed packages to your elements environment with the following command:

    pip install -e .


<img width="800" alt="pipInstall" src="https://github.com/papagiannakis/Elements/assets/13041399/368e6ad6-3f17-4463-85db-2ad83e47fd12">

Your Elements project is now ready!

Run the unit Tests
--------------------------------

Runnin the included unit tests assures that your installation is proper and complete.

Click the unit test icon on the left side panel. You may run a test by clicking the run test button.

<img width="800" alt="unitTests" src="https://github.com/papagiannakis/Elements/assets/13041399/108dc9d9-d60e-4294-86b2-bd03d4e92a56">

Make sure that all the tests run properly.

If the unit tests are **not** visible like the image above do the following

1. Click View>Command Palette

2. From the menu that will appear click the option: **Python: Configure Tests**

<img width="800" alt="test1" src="https://github.com/papagiannakis/Elements/assets/13041399/e895963e-250e-40a0-8026-5c6b9e810958">

2. Click the option: **unittest Standard Python test framework**

<img width="800" alt="test2" src="https://github.com/papagiannakis/Elements/assets/13041399/78815d3e-4c3b-4127-a2bc-5e951a031a58">


3. Select the **Elements** option

<img width="800" alt="test3" src="https://github.com/papagiannakis/Elements/assets/13041399/c2d23173-ac08-49ca-ac59-0d23af5deb7c">

4. Select the **test_*.py** option

<img width="800" alt="test4" src="https://github.com/papagiannakis/Elements/assets/13041399/05c63184-06d4-42fb-aa40-1091e99db84e">

The unit tests will appear in the list on the left panel

Run the examples
--------------------------------

Now let's run some Elements examples.

Navigate, e.g., to the **Elements/examples/2.Intermediate** folder and click the **example_9_textures_with_lighting.py** example.

Then, press the F5 button to run the example

<img width="800" alt="rotatingCube" src="https://github.com/papagiannakis/Elements/assets/13041399/b75662eb-7452-4a50-807d-bff35dc72bf5">

The rotating cube should appear!

Contributing to the Elements project
---------------------------------------

In order to contribute to contribute to the Elements package: 

1. Fork the [develop branch](https://github.com/papagiannakis/Elements).
2. Clone your forked repo to your computer.
3. Install it in editable mode by running:

    `pip3 install -e .`

  at the directory where the `setup.py` file is located. 
  
4. Create a `feature branch` from the develop branch, and work on it. 
5. Push your feature branch to your github repo. 
6. Open a Pull Request to the [original develop branch](https://github.com/papagiannakis/Elements).