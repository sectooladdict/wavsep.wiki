<b><u>Installation</u></b><br>
(*) Use a JRE/JDK that was installed using an offline installation (the online installation caused unknown bugs for some users).<br>
(1) Download & install Apache Tomcat 7.x <br>
(2) Download & install MySQL Community Server 5.5.x (Remember to enable remote root access if not in the same station as wavsep, and to choose a root password that you remember). <br>
(3) Copy the wavsep.war file into the tomcat webapps directory (Usually "C:\Program Files\Apache Software Foundation\Tomcat 6.0\webapps" - Windows 32/64 Installer) <br>
(4) Restart the application server <br>
(5) On WinXP, as long as you are using a high privileged user - you can skip this phase, on Win7, make sure you run the tomcat server with administrative privileges (right click on and execute),and on Ubuntu Linux, run the following commands: <br>
sudo mkdir /var/lib/tomcat7/db <br>
sudo chown [tomcat username]:[tomcat user group] /var/lib/tomcat7/db/ <br>
Example:<br>
sudo chown tomcat:tomcat /var/lib/tomcat7/db/ <br>
(6) Initiate the install script at: http://localhost:8080/wavsep/wavsep-install/install.jsp <br>
(7) Provide the database host, port and root credentials to the installation script, in additional to customized wavsep database user credentials. <br>
(8) Access the application at: http://localhost:8080/wavsep/ <br>

<b><u>Troubleshooting Installation Issues</u></b><br>
As of version v1.1.1, several installation related issues were fixed (encoding / other). To avoid installation issues, follow these guidelines:<br>
(@) Make sure the JRE/JDK was installed using an offline installer.<br>
(@) Make sure the tomcat server was installed after the offline JRE/JDK installation.<br>
(@) Make sure that the mysql server was installed with remote root connection enabled, and with a firewall rule exception (options in the mysql installer).<br>
(@)If previous versions of wavsep v1.1.0+ were installed, it's best to delete the "db" folder which was created after the previous installation under the tomcat root directory - prior to installing the new version (the installation should work even without this deletion, as long as sql-related pages were not accessed in the current tomcat execution).<br>
(@)If the previous derby database was not deleted prior to the installation for whatever reason, do not access any sql-related existing pages before accessing the schema installation page.<br>
(@)On windows 7+, it might be necessary to run the tomcat server with administrative permissions for the SQLi test cases installation to work properly.<br>