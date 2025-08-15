**Where and how to modify xbudget files**

The budgets used in `xbudget` are calculated via .yaml files in the `/conventions` folder-- found [here](https://github.com/hdrake/xbudget/tree/main/xbudget/conventions) on Github. 

Assuming that an environment containing `xwmt` has already been built, we can add .yaml files for new budgets by first navigating to the local directory where the `xbudget` package data is stored.

In the terminal, activate the environment (`wmt` in my case) and check for the `xbudget` path:
```
conda activate wmt
pip show xbudget
```
This should produce an output
```
Name: xbudget
Version: 0.4.0
Summary: Helper functions and meta-data conventions for wrangling finite-volume ocean model budgets
Home-page: https://github.com/hdrake/xbudget
Author:
Author-email: "Henri F. Drake" <hfdrake@uci.edu>
License:
Location: /home/wc/.conda/envs/wmt/lib/python3.13/site-packages
Requires: numpy, xarray, xgcm
Required-by: xwmt
```
where the location description tells us where to find a folder called `xbudgets`. 

Because of the way that `xbudget` was built, we don't need to download it in a developer mode in order to make changes. Rather, we can simply add new budget .yaml files that contain the calculations for the new budgets we need. In my case, I've added a budget called `MOM6-COBALT.yaml` which can be used for an oxygen WMT.

