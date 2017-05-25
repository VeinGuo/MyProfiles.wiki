安装以下：

- [Oh My Zsh](http://ohmyz.sh/)
- [Homebrew](https://brew.sh/)
---

- git

```shell
brew install git 
```

- install autojump

<del>brew install autojump</del>

```shell
用下面方法自己安装靠谱 brew不知 autojump.sh装哪里去 设置.zshrc不生效
git clone git://github.com/joelthelion/autojump.git

cd autojump
./install.py or ./uninstall.py

```
代码加入.zshrc：
```shell
[[ -s ~/.autojump/etc/profile.d/autojump.sh ]] && . ~/.autojump/etc/profile.d/autojump.sh
```

 `.zshrc` 配置(包括代理和 `autojump`等插件配置)
 
 ```zshrc
 # Path to your oh-my-zsh installation.
export ZSH=$HOME/.oh-my-zsh

# Set name of the theme to load.
# Look in ~/.oh-my-zsh/themes/
# Optionally, if you set this to "random", it'll load a random theme each
# time that oh-my-zsh is loaded.
ZSH_THEME="amuse"

# Uncomment the following line to use case-sensitive completion.
# CASE_SENSITIVE="true"

# Uncomment the following line to use hyphen-insensitive completion. Case
# sensitive completion must be off. _ and - will be interchangeable.
# HYPHEN_INSENSITIVE="true"

# Uncomment the following line to disable bi-weekly auto-update checks.
# DISABLE_AUTO_UPDATE="true"

# Uncomment the following line to change how often to auto-update (in days).
# export UPDATE_ZSH_DAYS=13

# Uncomment the following line to disable colors in ls.
# DISABLE_LS_COLORS="true"

# Uncomment the following line to disable auto-setting terminal title.
# DISABLE_AUTO_TITLE="true"

# Uncomment the following line to enable command auto-correction.
# ENABLE_CORRECTION="true"

# Uncomment the following line to display red dots whilst waiting for completion.
# COMPLETION_WAITING_DOTS="true"

# Uncomment the following line if you want to disable marking untracked files
# under VCS as dirty. This makes repository status check for large repositories
# much, much faster.
# DISABLE_UNTRACKED_FILES_DIRTY="true"

# Uncomment the following line if you want to change the command execution time
# stamp shown in the history command output.
# The optional three formats: "mm/dd/yyyy"|"dd.mm.yyyy"|"yyyy-mm-dd"
# HIST_STAMPS="mm/dd/yyyy"

# Would you like to use another custom folder than $ZSH/custom?
# ZSH_CUSTOM=/path/to/new-custom-folder

# Which plugins would you like to load? (plugins can be found in ~/.oh-my-zsh/plugins/*)
# Custom plugins may be added to ~/.oh-my-zsh/custom/plugins/
# Example format: plugins=(rails git textmate ruby lighthouse)
# Add wisely, as too many plugins slow down shell startup.
plugins=(git textmate ruby autojump osx mvn gradle)

# User configuration

[[ -s ~/.autojump/etc/profile.d/autojump.sh ]] && . ~/.autojump/etc/profile.d/autojump.sh

export PATH=$HOME/bin:/usr/local/bin:$PATH
# export MANPATH="/usr/local/man:$MANPATH"

#export http_proxy=http://127.0.0.1:1087;
#export https_proxy=http://127.0.0.1:1087;

source $ZSH/oh-my-zsh.sh

# You may need to manually set your language environment
# export LANG=en_US.UTF-8

# Preferred editor for local and remote sessions
# if [[ -n $SSH_CONNECTION ]]; then
#   export EDITOR='vim'
# else
#   export EDITOR='mvim'
# fi

# Compilation flags
# export ARCHFLAGS="-arch x86_64"

# ssh
# export SSH_KEY_PATH="~/.ssh/dsa_id"

# Set personal aliases, overriding those provided by oh-my-zsh libs,
# plugins, and themes. Aliases can be placed here, though oh-my-zsh
# users are encouraged to define aliases within the ZSH_CUSTOM folder.
# For a full list of active aliases, run `alias`.
#
# Example aliases
# alias zshconfig="mate ~/.zshrc"
# alias ohmyzsh="mate ~/.oh-my-zsh"

alias hp="http_proxy=http://127.0.0.1:1087”
gp=" --config http.proxy=127.0.0.1:1087”
alias subl=\''/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl'\'
 ```

- `iTerm2` 配色文件在`Repositories` `iTerm2_profiles` 文件夹中。

- `iTerm2` 快捷键
	- 光标控制
		- ctrl + a: 到行首
		- ctrl + e: 行末
		- ctrl + f/b: 前进后退，相当于左右方向键，但是显然比移开手按方向键更快
		- ctrl + p: 上一条命令，相当于方向键上
		- ctrl + r: 搜索命令历史，这个大家都应该很熟悉了
		- ctrl + d: 删除当前字符
		- ctrl + h: 删除之前的字符
		- ctrl + w: 删除光标前的单词
		- ctrl + k: 删除到文本末尾
		- ctrl + t: 交换光标处文本
		- ctrl + u: 删除一行
		- ⌘ + —/+/0: 调整字体大小
		- ⌘ + r:清屏，其实是滚到新的一屏，并没有清空。ctrl + l 也可以做到。
	- 窗口操作
		- 新建窗口：shift + command + d（横向）command + d（竖向）
		- 关闭窗口：shift + command + w
		- 前一个窗口：command + `
		- 后一个窗口：command + ~
		- 进入窗口 1,2,3：option + command + 编号
	- 标签页操作
		- 新建标签页: Command + T
		- 关闭标签页: Command + W
		- 前一个标签页: Command + 左方向键，Shift + Command + [
		- 后一个标签页: Command + 右方向键，Shitf + Command + ]
		- 进入标签页1，2，3…: Command + 标签页编号
		- Expose 标签页: Option + Command + E（将标签页打撒到全屏，并可以全局搜索所有的标签页）
	- 面板操作
		- 垂直分割: Command + D
		- 水平分割: Shift + Command + D
		- 前一个面板: Command + [
		- 后一个面板: Command + ]
		- 切换到上/下/左/右面板: Option + Command + 上下左右方向键

- 快捷键参考[小土刀 iTerm2 指南](http://wdxtub.com/2016/03/20/iterm2-guide/)
