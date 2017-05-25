- `Git` 配置
- 直接 `Homebrew` 安装

```shell
brew install git
```
- 配置一下 `~/.gitconfig`
用户and邮箱
```shell
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```
- `ssh` 省去使用 `HTTPS` 需要输入账号密码验证的麻烦
查看是否生成过

```shell
$ ls -al ~/.ssh
```

木有的话就要生成一个新的

```shell
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

```shell
$ cd ~/.ssh
```
里面就有`id_rsa`私钥文件,是服务器确定你身份的唯一凭证,公钥的名字是id_rsa.pub.

`GitHub`就给他复制`id_rsa.pub`到`add sshkey`

# 参考 [GitHub Help](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
