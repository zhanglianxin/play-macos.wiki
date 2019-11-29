0. Package Manager (Homebrew)

   > Referer: https://brew.sh

   When you are done, ensure homebrew's environment is setup correctly.

   ```shell
   brew doctor

   # Warning: Homebrew's sbin was not found in your PATH but you have installed
   # formulae that put executables in /usr/local/sbin.
   # Consider setting the PATH for example like so
   #   echo 'export PATH="/usr/local/sbin:$PATH"' >> ~/.bash_profile
   ```

1. Useful CLIs

   ```shell
   brew install httpie nmap telnet tree wget parallel
   brew cask install android-platform-tools # adb, fastboot
   ```

2. Dev Env

   * ShadowsocksX-NG

      Get it from `brew cask` (`shadowsocksx-ng`) or GitHub repo ([shadowsocks/ShadowsocksX-NG](https://github.com/shadowsocks/ShadowsocksX-NG/releases)).

   * PHP (bundled 7.1.19)

   * Composer

   * Go

      ~~Binary distributions~~ (not recommended, because of cannot update automatically)

   * Java

   * Nginx

   * ~~MySQL~~ (MariaDB), MongoDB

   * Redis

   * Sourcetree

   * iTerm2

      ```shell
      brew tap caskroom/versions
      brew install php composer go nginx mariadb mongodb redis java8
      brew cask install sourcetree iterm2
      composer config -g repo.packagist composer https://packagist.phpcomposer.com

      # To enable PHP in Apache add the following to httpd.conf and restart Apache:
      #     LoadModule php7_module /usr/local/opt/php/lib/httpd/modules/libphp7.so
      # 
      #     <FilesMatch \.php$>
      #         SetHandler application/x-httpd-php
      #     </FilesMatch>
      # 
      # Finally, check DirectoryIndex includes index.php
      #     DirectoryIndex index.php index.html
      # 
      # The php.ini and php-fpm.ini file can be found in:
      #     /usr/local/etc/php/7.3/
      # 
      # To have launchd start php now and restart at login:
      #   brew services start php
      # Or, if you don't want/need a background service you can just run:
      #   php-fpm

      # To have launchd start mongodb now and restart at login:
      #   brew services start mongodb
      # Or, if you don't want/need a background service you can just run:
      #   mongod --config /usr/local/etc/mongod.conf
      ```

   * ProxyChains-NG

      ```shell
      brew install proxychains-ng
      mkdir $HOME/.proxychains
      cat > $HOME/.proxychains/proxychains.conf << EOF
      [ProxyList]
      socks5 127.0.0.1 1086
      EOF
      
      echo 'alias px="proxychains4 -q"' >> ~/.bash_profile && source ~/.bash_profile
      cp $(which curl) /usr/local/sbin/curl
      cp $(which ssh) /usr/local/sbin/ssh
      px curl cip.cc # test if works
      px http -b ifconfig.co
      ```

   * ~~fish shell~~ (not compatible enough)

      ```shell
      px brew install fish
      ln -s ~/.bash_profile ~/.config/fish/config.fish

      # You will need to add:
      #   /usr/local/bin/fish
      # to /etc/shells.
      # 
      # Then run:
      #   chsh -s /usr/local/bin/fish
      # to make fish your default shell.
      ```

3. Editors and IDEs

   * Sublime Text 3

      Crack it. (https://cynic.al/cracks.html)

      ```shell
      shasum -a 256 "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text"
      cp /Applications/Sublime\ Text.app/Contents/MacOS/Sublime\ Text "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text.bak"
      sudo codesign -f -s - "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text"
      vim /Applications/Sublime\ Text.app/Contents/MacOS/Sublime\ Text
      # `:%! xxd`, edit hexcode, `:%! xxd -r`, `:wq`
      shasum -a 256 "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text"
      # and then input the dummy licence, done
      ```

   * Typora

      ```shell
      brew cask install typora
      ```

   * PhpStorm, GoLand

     If u want a specific version, please goto the official website. About cracking, ask for Google.

   * Navicat

     Crack it.

     ```shell
     git clone -b mac git@github.com:DoubleLabyrinth/navicat-keygen.git --depth=1
     # and then follow the README.
     ```

   * Redis Desktop Manager

     Thanks for the repo ([onewe/RedisDesktopManager-Mac](https://github.com/onewe/RedisDesktopManager-Mac)).

     Others:
     * <https://blog.yowko.com/build-redis-desktop-manager-on-mac/>
     * ~~<https://www.kany.me/mac_redis_desktop_manager/>~~
     * <https://github.com/jjeejj/RedisDesktopManager-Release>

     About "*your security preferences allow installation of only apps from the app store*".

     > a. https://apple.stackexchange.com/questions/294013/how-to-allow-install-of-non-app-store-or-identified-developers-on-macos-sierra
     >
     > b. http://www.synergy.com/wordpress_650164087/faqs/if-you-get-the-following-error-trying-to-install-kg-under-os-10-8-your-security-preferences-allow-installation-of-only-apps-from-the-mac-app-store-and-identified-developers/
