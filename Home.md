Course assignment

If any questions, please contact me.(Wechat(recommended) or my mailbox(baotong@smail.nju.edu.cn))

Note1: You are highly recommended to connect to our campus network(vpn.nju.edu.cn) in advance when you install SAS.

Note2: 根据反馈，2.6中下载ccf时用ftp下载经常导致文件出错，推荐使用rsync。

Note3: 根据反馈，Ubuntu下常出现报错形如"error while loading shared libraries: libpng12.so.0", 遇此情形请安装libpng12,可以进行如下操作：

wget -q -0 /tmp/libpng12.deb http://mirrors.kernel.org/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1_amd64.deb && sudo dpkg -i /tmp/libpng12.deb && rm /tmp/libpng12.deb
安装完成后，删除cal文件夹并重新运行python程序。

System requirement

Linux(Debian, Ubuntu···) or mac OS X.

Software installation

1. Heasoft

Visit heasoft to explore by yourself; or read the following tutorial.

1.1 Download

Please visit here.

Download the source code(recommended) of your system in STEP 1. Do not choose the Pre-Compiled Binary type.

Choose "All" in STEP 2 and click "submit".

Be patient when downloading the compressed file.

After this, please open the link in STEP 3 (mac OS or Ubuntu) and install the Prerequisite packages. This STEP depends on your computer's environment.

1.2 Unpack to the installation directory

cd /usr/local  ##or any other directory you prefer
sudo tar zxvf /path/to/the/downloaded/file/heasoft-6.26src.tar.gz ##modify your directory and file name
1.3 Install

cd heasoft-6.17/BUILD_DIR
sudo ./configure
sudo make
sudo make install
This may take a long time, calm down and have a coke coffee.

1.4 Set environment

For users of C Shell variants (csh, tcsh):

    setenv HEADAS /path/to/your/installed/heasoft-6.26/(PLATFORM)
    source $HEADAS/headas-init.csh
For users of Bourne Shell (sh, ash, ksh, and bash):

    export HEADAS=/path/to/your/installed/heasoft-6.26/(PLATFORM)
    alias heainit=". $HEADAS/headas-init.sh"
where (PLATFORM) is a placeholder for the platform-specific string denoting your machine's architecture. You can always find your PLATFORM after the unpack step. There would be a sub-directory named as your PLATFORM.

For example, in my situation, there is a sub-directory called "x86_64-apple-darwin16.4.0" under the "heasoft-6.20".

Add the code above in your .cshrc or .zshrc or .bashrc file. Normally they should lie in your home directory.

Well, this step is very unfriendly to the rookie. Let me know if any questions. I would update the markdown blog according to your feedback.

1.5 Check

run heainit in your prompt. The shell must be set in advance.

2.SAS

Visit SAS to explore by yourself; or read the following tutorial.

2.1 Download

Download the .tgz files from here.

2.2 Unpack to the installation directory

sudo mkdir /usr/local/SAS
cd /usr/local/SAS
sudo tar zxf /path/to/the/downloaded/file/sas_18.0.0-Darwin-16.7.0-64.tgz
2.3 Run the installation file

./install.sh
2.4 Set environment

For users of C Shell variants (csh, tcsh):

   alias sasinit "source  /usr/local/SAS/xmmsas_20190531_1155/setsas.csh" ## the version need modification. 
For users of Bourne Shell (sh, ash, ksh, and bash):

   alias sasinit="source /usr/local/SAS/xmmsas_20190531_1155/setsas.sh" ## the version need modification.
2.5 Check

run "sasinit", note that "heainit" must be run in advance.

2.6 Download CCF(CURRENT CALIBRATION FILES)

Note: You must log in the campus network(vpn.nju.edu.cn) before connected to the ftp, otherwise the connection would be failed.

Before handling the real data, you need to download the CCF file to your computer.

Visit CCF for details.

Or you can refer to the following steps:

cd /usr/local/SAS
mkdir ccf
rsync -v -a --delete --delete-after --force --include='*.CCF' --exclude='*/' sasdev-xmm.esac.esa.int::XMM_VALID_CCF ./ccf/
ftp sasdev-xmm.esac.esa.int
Then log in as anonymous, i.e., input anonymous in the prompt after you access the ftp.

Enter your e-mail address as your password like your_user_name@valid_mail_address

When you see Login successful, the CCF files are ready to be downloaded.

cd /pub/ccf
cd ./valid_constituents
prompt off
mget *.CCF
After all the downloading is over, please set the environment parameter like:

setenv SAS_CCFPATH /usr/local/SAS/ccf
in your .cshrc file. (always in your home directory) or

export SAS_CCFPATH=/usr/local/SAS/ccf
in your .bashrc or .zshrc file.