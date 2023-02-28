# Termux installation for Android 12+
As I can see, `:PackerInstall` falls down when trying to install **all** plugins from the config.  
It's because Google [limited amount of phantom processes on Android 12+](https://ivonblog.com/en-us/posts/fix-termux-signal9-error/#contents:1-the-causes-of-signal-9-error). 
But don't worry, you just should install plugins gradually:  
Open `plugins_install.lua` file and (**for example**) leave only 25-30 (**<32**) plugins and comment others, after that uncomment yet 25-30 and install them etc.  
As I can see, it's not recommended do install more than 32 plugins at the same time).  
# Termux installation for Android <12
I tested installation on my Android 11 and haven't seen any problems. 