The easiest way to install the OpenVINO integration into Hugging Face Optimum is: `pip install optimum[openvino]`. This installs all the required dependencies, like Transformers, PyTorch, OpenVINO and ONNX, and also includes [NNCF](https://github.com/openvinotoolkit/nncf), Intel's Neural Network Compression Framework, which optimizes and compresses models for even faster inference with OpenVINO. Following this installation guide is only necessary if you run into issues with the simple `pip install` command. 

**NNCF is only required to compress models yourself.** If you want to do inference on FP32 models, or on INT8 models that have already been compressed, you can also run `pip install optimum-intel openvino` instead.

For **Stable Diffusion** inference, you also need to install diffusers. You can either install it manually, or change `[openvino]` to `[openvino, diffusers]`.

## System requirements

The OpenVINO integration is tested with Python 3.8-3.12 on Windows 10 and Ubuntu Linux. Examples have been tested with Python 3.8.

## Default install in virtual environment

Sometimes issues occur because of incompatible packages in an existing environment. A new environment prevents this issue. Creating and activating a virtual environment is a slightly different process on Linux/macOS and Windows. We show the commands to create and activate an environment `optimum_env` in the current directory. Make sure to always activate the virtual environment when you want to use the Optimum integration.

### Linux/macOS (including WSL on Windows)

> NOTE: The quotes around ``"optimum[openvino]"`` are necessary for some shells like zsh, and harmless on others.

```
python3 -m venv optimum_env
source optimum_env/bin/activate
pip install --upgrade pip
pip install "optimum[openvino]"
```

### Windows

For Windows, we recommend installing Python with an installer from https://www.python.org/downloads/windows/ (search for Windows installer). Check the box to add Python to your PATH, and to install `py`. At the end of the installer, there is an option to disable the PATH length limit. It is recommended to select this. The `py` tool allows you to easily select from multiple installed Python versions. For example, replace `python` in the first line of the code block below with `py -3.8` to use Python 3.8.

```
python -m venv optimum_env
optimum_env\Scripts\activate
python -m pip install --upgrade pip
pip install optimum[openvino]
```


## Source install in virtual environment

The Optimum integration is under active development and you may sometimes want to install the latest version from source. The easiest way to do that, is to create a virtual environment as described above, but replace the last line with the command given below. If you installed the Optimum integration before and already activated the virtual environment, you can also use this command to upgrade your existing installation to the newest version.

This command requires `git` to be installed. On Ubuntu/Debian Linux, run `apt install git`, on Windows download git from https://git-scm.com/downloads/win

```
python -m pip install "optimum-intel[openvino]"@git+https://github.com/huggingface/optimum-intel.git
```

## Using a different PyTorch version

Optimum has PyTorch as a dependency, and installs the latest version of PyTorch by default, which includes CUDA software. If you only work on CPU or Intel GPU, you can install the CPU version of PyTorch instead. Installing this before optimum will reduce download time and size on disk. Run the following command before installing `optimum[openvino]` in the instructions above. Pip will notice that PyTorch is already installed, and will not install the CUDA-enabled version. You can also use this to install an older PyTorch version, following instructions on https://pytorch.org/get-started/locally/

```
pip install torch torchvision --extra-index-url https://download.pytorch.org/whl/cpu
```

## Using Jupyter Notebooks

The easiest way to work with Jupyter and virtual environments, is to install Jupyter in the virtual environment. This ensures that the Jupyter installation can find all the installed packages. After following the steps in "Default install in virtual environment", install Jupyter Lab with `pip install jupyterlab` (or if you prefer the older interface: `pip install notebook`). Make sure to activate the virtual environment before starting Jupyter. If Jupyter asks for a kernel, select `Python 3` .
