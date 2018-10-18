****Welcome to the How2JBCA wiki!****

**1) Enter volcan firewall **

![](/home/ngizani/Pictures/volcan.png)


**2) ssh connection from your local machine to volcan **

[ngizani@localhost ~]$  ssh ng2016@volcan.jb.man.ac.uk
 ng2016@volcan.jb.man.ac.uk's password:                               

                        ----------

The following assumes you already have vnc session :1 running on fermi. 

Once the ssh connection from your local machine to volcan is established then you should be able to 


**3) open a tunnel on a terminal locally**

[ngizani@localhost ~]$ 
ssh -L 5901:fermi.jb.man.ac.uk:5901 ng2016@volcan.jb.man.ac.uk ng2016@volcan.jb.man.ac.uk's 
password: 


**4) open a vncviewer on your local machine**

this will open the vnc session on fermi

[ngizani@localhost ~]$ vncviewer localhost:1 

opens a vnc window with password


**5) On Fermi xterm**

ng@fermi ~ > ssh -X hecate
ng@hecate's password: 


Data on fermi in /local/scratch/ng

Data on hecate in /local3/scratch/ng
                                                                          						------

# **VNC commands**

**(A) View vnc sessions running**

$ vncserver -list

**B) Kill a vnc session**

$ vncserver -kill :30 (for example, or 1, or … just number)

**(C) If fermi gets rebooted I'll need to ssh on again and start a new session with **

$ vncserver :1 -geometry  1700x1000

The ":1" says to start session :1 if it's available, if it's already in use you'll get a vnc session with the next available session number. This is reported by the vnc command when the session starts. 

If :1 is not included in the command, i.e. if only 

vncserver -geometry  1700x1000

then vnc command gives a number, which I use in 59##


(D) To see what vnc sessions you are currently running on fermi, for example, 

ps -ef | grep -i vnc | grep -i ng2016






