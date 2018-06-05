# Hello, Brent lab users!

## HTCF cluster access
First thing first is to connect to **WUSM-secure** wifi. 

If you want to work through network/campus access, you need to use VPN. Download the [Cisco AnyConnect](https://software.cisco.com/download/home/283000185) app and install. In the app, type in `msvpn.wusm.wustl.edu` for connecting address, and use `accounts\<your_wustl_id>` and `<your_wustl_password>` for authentication.

Now let's log in. In your terminal, type in
```
ssh <your_wustl_id>@htcf.wustl.edu
```
And type in `<your_wustl_password>` for the password prompt.

Once you are logged in, execute the following to get yourself a computation node with 8G of memory. You may change the memory quota for heavy computation.
```
srun --mem=8G --cpus-per-task=1 -J interactive -p interactive --pty /bin/bash -l
```


## HTCF file system
There are **3 spaces** in HTCF cluster: 
1. Your home directory `$HOME` or `/home/<your_wustl_id>/`: This would be the place to install local libraries and packages, e.g. R Bioconductor packages, and Python modules.
2. Scratch space `/scratch/mblab/<your_wustl_id>/`: To create your directory, if not exists, do the following to create one for yourself! Your scratch directory will be your daily working space. You have 2TB of storage quota to dump all your project code and data. 
```
mkdir -p /scratch/mblab/<your_wustl_id>/
```
3. Long term storage `/lts/mblab/Crypto/`: This is the data backup for all Brent lab users. Also create your own directory if not exists. 

#### Notes on the file system:
1. Clean up policy of scratch space. Make sure to read the [cleaning policy](https://htcf.wustl.edu/docs/policies/#scratch-data-cleaning).
2. Use scratch as your primary storage instead of home directory.
