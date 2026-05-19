##  Ask from Anchi the two zip files that contain PC supporting packages and a copy of git clone. These are too big for github.  I am still looking for a public home for them	

leginon-py3.venv-amd64.zip	
leginon-py3.v300.zip

## Big thanks to Cesar Mena for creating these.

1. copy the zip files to a directory (Leginon-install in this example)	
2. unzip the files	
3. unblock the folder extracted in Windows PowerShell	
    1. From Windows icon, find it under “W”	
    2. Do the following in Windows PowerShell at the two directories you extracted	
        1. cd .\Desktop\Leginon-install\leginon-py3\	
        2. dir -Recurse | Unblock-File	
4. You are now finished "installation required for all instruments" in [Installation on the Instrument Computers](https://emg.nysbc.org/projects/leginon/wiki/Installation_on_the_instrument_computers)	
5. Continue on configurations for individual instruments.	

## To run:	

1. navigate to .\Desktop\Leginon-install\leginon-py3\	
2. double click on start.bat to run main leginon program	
or double click on launcher.bat to run leginon client	

## How to use your own git clone in this setup	

1. Rename leginon-py3\ to leginon-py3-bak	
2. Use git tools to clone the branch you want to a subdirectory of .\Desktop\Leginon-install\ named as leginon-py3	
3. Copy all the bat files from leginon-py3-bak\ that set up environments for running to your clone.	

## Add dependencies that is in newer git checkout, for example, tifffile	

1. Find cmd.exe from Windows's Search and open that which will give you a prompt ">" to run command.	
2. > cd .\Desktop\Leginon-install\leginon-py3\	
3. > py3.bat	
4. python> exit()	

* step 3 and 4 gives a windows shell with the environment set up.  You can now use pip to install the python dependency you want.	
For example:	

1. > pip install tifffile	
 