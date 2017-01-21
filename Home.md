Linux mint 使用環境調整

一、指令
	更新 #sudo apt-get update
	升級 #sudo apt-get upgrade
	自動刪除 #sudo apt-get autoremove
	自動清除 #sudo apt-get autoclean

二、慣用輸入法
	gcin #sudo apt-get install gcin
	更改預設輸入法

三、下載更新習慣的瀏覽器
	帳號登入並更新

四、安裝慣用編輯器
	Sublime text #sudo apt-get install sublie-text
	安裝工具包

五、安裝LAMP
<ol>
<li>安裝懶人包 #sudo apt-get install tasksel</li>
<li>快速安裝 #sudo tasksel install lamp-server</li>
<li>加裝mysql-cli #sudo apt-get install mysql-client</li>
<li>加裝php-curl #sudo apt-get install php5-curl</li>
<li>重新啟用 #sudo /etc/init.d/apache2 restart</li>
<li>啟用rewrite #sudo a2enmod rewrite</li>
<li>修改rewrite規則 #sudo gedit /etc/apache2/apache2.conf<br>
P.S. Mysql安裝後需新增最高權限使用者和最低權限使用者，並刪除root。<br>
ex asap/Vt6H2JRmVBJaZx4x(限test資料庫)</li>
</ol>

六、安裝git
	安裝 #sudo apt-get install git
	設定使用者帳號 #git config --global user.name “帳號”
設定使用者信箱 #git config --global user.email “信箱”
設定UI顯示顏色 #git config --global color.ui true
設定列表 #git config --list
複製 #git clone 網址

七、防火牆
	安裝 #sudo apt-get install ufw
	啟用 #sudo ufw enable
	更改預設值 #sudo ufw default deny
	開80port #sudo ufw allow 80(web)
開9000port #sudo ufw allow 9000(xdebug)

八、安裝not only sql
	redis #sudo apt-get install redis-server
	redis-server

九、安裝Xhprof效能監控
	編譯環境 #sudo apt-get install php5-dev
	繪圖套件 #sudo apt-get install graphviz
	下載 #wget https://github.com/facebook/xhprof/tarball/master -O xhprof.tar.gz
	解壓縮 #tar -xvf xhprof.tar.gz
	複製檔案 #cd 檔名 /extension
	安裝 
#phpize
		#./configure
		#make
		#sudo make install
	編輯ini #sudo gedit /etc/php5/apache2/php.ini
		[xhprof]
		extension=xhprof.so
		xhprof.output_dir=/var/log/xhprof
	建資料夾xhprof在/var/log 並chmod 777

十、安裝xdebug
	用瀏覽器打開xdebug.org/wizard.php
	轉貼phpinfo
	逐步完成指示
	編輯器安裝xdebug套件
	修改php.ini
		xdebug.remote_enable=1
		xdebug.remote_handler=dbgp
		xdebug.remote_host=127.0.0.1
		xdebug.remote_port=9000
		xdebug.remote_log=”/var/log/xdebug/xdebug.log”
	建資料夾裝xdebug在/var/log 並chmod 777

十一、其他工具
硬碟分割 #sudo apt-get install gparted	
掃描網路 #sudo apt-get install nmap wireshark aircrack-ng
	追蹤路徑 #sudo apt-get install traceroute

十二、亮度調整
	#sudo add-apt-repository ppa:noobslab/indicators
	#sudo apt-get update
	#sudo apt-get install indicator-brightness
	
	# sudo vim /usr/share/X11/xorg.conf.d/20-intel.conf
	Section "Device"
	    Identifier  "Intel Graphics"
	    Driver      "intel"
	    Option      "AccelMethod"     "sna"
	    Option      "Backlight"       "intel_backlight"
	    BusID       "PCI:0:2:0"
	EndSection


十三、compaser
	1.下載並執行 Installer
	#sudo curl -s https://getcomposer.org/installer | sudo php

	2. 變更檔案權限
上面的指令完成後，會產出一個名為 composer.phar 的檔案，而這個就是 Composer 的本體了，不過，需要將它變更為 「可執行」才能使用。
#sudo chmod a+x composer.phar

	3.更新
完成上面三個步驟後（嚴格來說，只有二個吧 ! 呵 ! )，Composer 的安裝就算完成了，之後，如果要更新的話，就可以用 Composer 自己來更新了。
#sudo composer.phar self-update

4. 使用
Composer 會在專案資料夾下搜尋一個叫做「composer.json」的檔案並依該檔案的設定來下載和安裝程式庫，所以，請參考這裡的說明來設定 composer.json 檔，然後，到專案資料夾下執行下面的指令，這樣，Composer 就會開始下載和安裝了哩 !
#composer.phar install

5.修改composer.json符合個人需求
需求除了原生CI3的MVC架構 將邏輯的部份獨立拉出來
psr-4
modes->repository
views->presenter
controllers->services
tightenco/collect
物件化 

{
    "description": "The CodeIgniter framework",
    "name": "codeigniter/framework",
    "type": "project",
    "homepage": "https://codeigniter.com",
    "license": "MIT",
    "support": {
        "forum": "http://forum.codeigniter.com/",
        "wiki": "https://github.com/bcit-ci/CodeIgniter/wiki",
        "irc": "irc://irc.freenode.net/codeigniter",
        "source": "https://github.com/bcit-ci/CodeIgniter"
    },
    "require": {
        "php": ">=5.2.4",
        "tightenco/collect": "@stable"
    },
    "suggest": {
        "paragonie/random_compat": "Provides better randomness in PHP 5.x"
    },
    "autoload": {
        "psr-4": {
            "Services\\": "application/services/",
            "Presenters\\": "application/presenters/",
            "Repositories\\": "application/repositories/"
        }
    }
}

#cd CI3
#composer.phar update

十四、upgrade php 5.5.9 to php 7.0
(1) install php 7
#sudo add-apt-repository ppa:ondrej/php
#sudo apt-get update
#sudo apt-get upgrade
#sudo apt-get install php7.0
#sudo apt-cache search php7-*
#sudo apt-get install libapache2-mod-php7.0 php7.0-mysql php7.0-curl php7.0-json

(2) http://askubuntu.com/questions/760907/upgrade-to-16-04-php7-not-working-in-browser
#cd /etc/apache2/mods-enabled
#ls -la

(2.1)  this is the proper way of disabling modules
#sudo a2dismod php5
#sudo a2enmod php

(2.2)  run this only if the above command didn't remove the php5 sym-links
#sudo rm php5.load
#sudo rm php5.conf

(2.3) this is the proper way of enabling modules
#sudo a2enmod php7.0

(2.4) run this only if the above command didn't create the php7.0 sym-links
#sudo ln -s php7.0.conf ../mods-available/php7.0.conf
#sudo ln -s php7.0.load ../mods-available/php7.0.load

(3) restart
#sudo service apache2 restart

十五、mcrypt
(1) install
	#sudo apt-get install php-mcrypt
(2) edit php.ini
#sudo gedit /etc/php/7.0/apache2/php.ini
	extension=mcrypt.so
(3) restart
#sudo service apache2 restart


