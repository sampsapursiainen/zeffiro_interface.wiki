**Note:** Zeffiro Interface (ZI) relies on Git for the installation procedure. Matlab versions prior to R2020b will need to install the Git command line program separately, but Matlab versions newer than that should package their own version of Git. See the Matlab documentation for instructions on installing Git on your machine, if you are using an older Matlab version ([docs]).

[docs]: https://se.mathworks.com/help/matlab/matlab_prog/set-up-git-source-control.html#mw_b5884d8b-7c3e-4c38-b055-28e39b604147

The simplest way to download and install ZI is to run the following command on the MATLAB command line:
```matlab
! git clone --recurse-submodules -b <wanted branch> --depth 1 https://github.com/sampsapursiainen/zeffiro_interface.git <local folder>
```
This will download the specified `<wanted branch>` (e.g. `main_development_branch`) of ZI into the `<local folder>` on your computer. The switch `--recurse-submodules` can be left out, if one only wishes to use the core functionality of ZI. It is some of the plugins that rely on the external packages given in the `.gitmodules` file in the project root. The flag `--depth 1` can also be omitted, if one does not mind waiting for the entire development history of ZI to be downloaded onto the local machine.

Another way of downloading ZI is to first download the installation function `zeffiro_downloader.m` via Matlab, and then invoke it with the keyword arguments that it provides:  
```matlab
urlwrite('https://tinyurl.com/zeffiro','zeffiro_downloader.m');
zeffiro_downloader(<kwargs>);
```
where `<kwargs>` are given as pairs of keys and values `"key", value`. Type
```matlab
help zeffiro_downloader
%or
doc zefiro_downloader
```
To find out the possible keyword arguments. Another option is to read the script file in a text editor of your choice.

Other parts and toolboxes downloaded by zeffiro_downloader.m are listed in the `zeffiro_setup.m` function, which is run by the downloader and can be modified freely. Of MATLAB's toolboxes, at least Parallel Computing Toolbox and Statistics and Machine Learning Toolbox are used often by ZI. Installing those before first running the scripts will ensure that there will be no interruptions. Otherwise, MATLAB will request downloading those, when they are called by the scripts. Using MATLAB R2020b or later is recommendable.