## Check if you already have Homebrew
Ref: https://canvas.cmu.edu/courses/10815/pages/installing-homebrew

If you get the following message, Homebrew is not installed.<br>

**$ brew <br>**
**-bash: brew: command not found <br>**
**$<br>**

If you get the following message, Homebrew is installed. 

**$ brew <br>**
**Example usage:<br>**
**brew search [TEXT|/REGEX/]<br>**
**brew info [FORMULA...]<br>**
**brew install FORMULA...<br>**
**brew update<br>**
**brew upgrade [FORMULA...]<br>**
**brew uninstall FORMULA...<br>**
**brew list [FORMULA...]<br>**
**...<br>**
**...<br>**
**Further help:<br>**
  **brew commands<br>**
  **brew help [COMMAND]<br>**
  **man brew<br>**
  **https://docs.brew.sh<br>**
**$<br>**

## Installing Homebrew

To install Homebrew, run the following command. If you do not have Xcode installed, you may get a prompt to press RETURN to install Xcode command-line tools. Press RETURN to let the system install the tools. 

**$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"<br>**
**==> This script will install:<br>**
**/usr/local/bin/brew<br>**
**/usr/local/share/doc/homebrew<br>**
**/usr/local/share/man/man1/brew.1<br>**
**/usr/local/share/zsh/site-functions/_brew<br>**
**/usr/local/etc/bash_completion.d/brew<br>**
**/usr/local/Homebrew<br>**
**==> The following new directories will be created:<br>**
**/usr/local/bin<br>**
**/usr/local/etc<br>**
**...<br>**
**...<br>**

**/usr/local/Caskroom<br>**
**/usr/local/Homebrew<br>**
**/usr/local/Frameworks<br>**
**==> The Xcode Command Line Tools will be installed.<br>**

**Press RETURN to continue or any other key to abort<br>**
**==> /usr/bin/sudo /bin/mkdir -p /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks<br>**
**Password:<br>**
**==> /usr/bin/sudo /bin/chmod g+rwx /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks<br>**
**==> /usr/bin/sudo /bin/chmod 755 /usr/local/share/zsh /usr/local/share/zsh/site-functions<br>**
**==> /usr/bin/sudo /usr/sbin/chown app /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks<br>**
**==> /usr/bin/sudo /usr/bin/chgrp admin /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks<br>**
**...<br>**
**...<br>**

**Resolving deltas: 100% (51/51), done.<br>**
**Tapped 2 commands and 4816 formulae (5,068 files, 12.5MB).<br>**
**Already up-to-date.<br>**
**==> Installation successful!<br>**

**==> Homebrew has enabled anonymous aggregate formulae and cask analytics.<br>**
**Read the analytics documentation (and how to opt-out) here:<br>**
**https://docs.brew.sh/Analytics<br>**

**==> Homebrew is run entirely by unpaid volunteers. Please consider donating:<br>**
**https://github.com/Homebrew/brew#donations<br>**
**==> Next steps:<br>**
**- Run `brew help` to get started<br>**
**- Further documentation:<br>**
**https://docs.brew.sh <br>**
**$**