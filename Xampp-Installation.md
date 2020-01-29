Install XAMPP
First, you should visit XAMPP download page and download XAMPP script. At the time writing this tutorial the latest XAMPP version is 7.3.0. You can visit their download page if the new version is available.
To download XAMPP run following command in the terminal:
sudo wget 
[xampp_download_here](https://downloadsapachefriends.global.ssl.fastly.net/7.3.0/xampp-linux-x64-7.3.0-0-installer.run?from_af=true)


Now make the downloaded file executable by setting permissions to file:

sudo chmod +x xampp-linux-x64-7.3.0-0-installer.run

After setting up the permission run the file using the following command.

sudo ./xampp-linux-x64-7.3.0-0-installer.run
You will get the following screen then click on next.


 
Uninstall XAMPP
To uninstall XAMPP first navigate to /opt/lampp directory.
cd /opt/lampp

Now start uninstallation process running following command:

./uninstall

Now you will be prompted to confirm uninstalling XAMPP. Click on Yes to uninstall XAMPP.
After completing the Uninstallation process run following command to remove /opt/lampp directory.

sudo rm -r /opt/lampp






start Xampp:

      $ sudo /opt/lampp/lampp start
 Stop Xampp:

      $ sudo /opt/lampp/lampp stop

