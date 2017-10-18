Welcome to the raspap-webgui wiki!

This has been written to address some frequently encountered issues among users of RaspAP-WebGUI.

<h3>My custom rc.local/networking configuration/wpa configuration is gone!</h3>
Currently, RaspAP generates a few of it's own files so that it starts with a known configuration.
Your custom configurations haven't been lost however, they've been moved to the backups directory in /etc/raspap/backups.

Feel free to SSH in to restore those files to their rightful position, however, you may need to ensure that the RaspAP modifications are applied to your own custom configurations.



<h3>How Do I Remove RaspAP-WebGUI?</h3>
We have provided an uninstall script to remove RaspAP Web GUI cleanly, and also restore any backups of your configuration that were created when RaspAP Web GUI was installed.
The uninstall script is located in /var/www/html/installers/uninstall.sh