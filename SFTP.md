## Installation
1. SFTP Installation
Unlike normal FTP, there's no need to install additional packages in order to use SFTP. We just require the prebuild SSHd package that got already installed during installation on the server. Therefore, just check to confirm if you already have the required SSH package. Below are the steps:

rpm -qa|grep ssh
The output should be similar to this:

[root@localhost ~]# rpm -qa|grep ssh
libssh2-1.4.3-10.el7_2.1.x86_64
openssh-7.4p1-13.el7_4.x86_64
openssh-server-7.4p1-13.el7_4.x86_64
openssh-clients-7.4p1-13.el7_4.x86_64
That's all, now we'll go on how to make the SFTP configuration.

2. SFTP Configuration
Once all prerequisites of installation are done, we'll step over to configuration phase. For best practice, we need to create a group and user so that we can manage all user that shall get SFTP access. But first, let's create an additional folder called data. Below are the steps:

mkdir -p /data/sftp
chmod 701 /data


Basically what I'm trying to do with the above step is to get a separate folder as main directory for the SFTP access. All user directories for the SFTP users will be subdirectories of this data folder.

Let's create a group for the SFTP user, below are the steps:

groupadd sftpusers
Then create a user 'howtoforge' and assign it to the SFTPUSERS group. Below are the steps:

useradd -g sftpusers -d /upload -s /sbin/nologin mysftpuser
passwd mysftpuser






## Accessing  data from SFTP
Please enter on any unix terminal : sftp mysftpuser@130.235.47.37


sftp credential to download  data will be available for next 5 days. Please download data within given time period


Instruction to download files
After login, you will end up here
sftp>

Get multiple files on a local system.
sftp>get -r /data/mysftpuser/upload/RD-1803/