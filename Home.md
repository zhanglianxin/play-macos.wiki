0. Package Manager (Homebrew)

   > Referer: https://brew.sh

   When you are done, ensure homebrew's environment is setup correctly.

   ```
   brew doctor

   Warning: Homebrew's sbin was not found in your PATH but you have installed
   formulae that put executables in /usr/local/sbin.
   Consider setting the PATH for example like so
     echo 'export PATH="/usr/local/sbin:$PATH"' >> ~/.bash_profile
   ```

1. Useful CLIs

   ```
   brew install nmap telnet tree wget 
   ```

2. Dev Env

   * PHP (bundled 7.1.19)

   * Composer

   * Go

      ~~Binary distributions~~ (not recommended, because of cannot update automatically)

   * Nginx

   * ~~MySQL~~ (MariaDB), MongoDB

   * Redis

   ```
   brew install php composer go nginx mariadb mongodb redis
   composer config -g repo.packagist composer https://packagist.phpcomposer.com
   ```
 
3. Editors and IDEs

   * Sublime Text 3

   Crack it. (https://cynic.al/cracks.html)

   ```
   shasum -a 256 "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text"
   cp /Applications/Sublime\ Text.app/Contents/MacOS/Sublime\ Text "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text.bak"
   sudo codesign -f -s - "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text"
   vim /Applications/Sublime\ Text.app/Contents/MacOS/Sublime\ Text
   # `:%! xxd`, edit hexcode, `:%! xxd -r`, `:wq`
   shasum -a 256 "/Applications/Sublime Text.app/Contents/MacOS/Sublime Text"
   # and then input the dummy licence, done
   ```

   * Typora

      ```
      brew cask install typora
      ```

   * PhpStorm, GoLand

     If want a specific version, please goto the official website. About cracking, ask for Google.

   * Navicat

     Crack it.

     ```
     git clone -b mac git@github.com:DoubleLabyrinth/navicat-keygen.git --depth=1
     # and then follow the README.
     ```

   * Redis Desktop Manager

     Thanks for the repo ([onewe/RedisDesktopManager-Mac](https://github.com/onewe/RedisDesktopManager-Mac)).
