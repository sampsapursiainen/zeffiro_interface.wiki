**Note:** Zeffiro Interface relies on Git for the installation procedure. Matlab versions prior to R2020b will need to install the Git command line program separately, but Matlab versions newer than that should package their own version of Git. See the Matlab documentation for instructions on installing Git on your machine, if you are using an older Matlab version ([docs]).

[docs]: https://se.mathworks.com/help/matlab/matlab_prog/set-up-git-source-control.html#mw_b5884d8b-7c3e-4c38-b055-28e39b604147

This page gives quick instructions on how to get started with Zeffiro Interface (ZI). To download the main development branch, one can use the following commands:  
```matlab
urlwrite('https://tinyurl.com/zeffiro','zeffiro_downloader.m');
zeffiro_downloader('folder_name','zeffiro_example’); 
```
Any other branch can be downloaded by specifying the branch name `BRANCHNAME` for the toolbox as follows: 
```matlab
zeffiro_downloader('folder_name','zeffiro_example','branch_name',BRANCHNAME); 
```
For more options, please refer to the help of zeffiro_downloader.m script. Other parts and toolboxes downloaded by zeffiro_downloader.m are listed in the zeffiro_setup.m script, which is run by the downloader and can be modified freely. Of MATLAB's toolboxes, at least Parallel Computing Toolbox and Statistics and Machine Learning Toolbox are used often by ZI. Installing those before first running the scripts will ensure that there will be no interruptions. Otherwise, MATLAB will request downloading those, when they are called by the scripts. Using MATLAB R2020b or later is recommendable.