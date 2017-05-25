# Sublime Text 3 插件配置 

- 首先需要安装 `Package Control`参照官方文档操作也非常简单， `Ctrl + ~`输入一下代码回车执行，安装成功后在 `Preferences` 可以在 `Package Settings` 看到 `Package Control` 选项说明安装成功,`Ctrl+Shift+P` 输入 `Install Package` 回车，等待一会出现列表，选择你要安装的插件

```python
import urllib.request,os,hashlib; h = 'df21e130d211cfc94d9b0905775a7c0f' + '1e3d39e33b79698005270310898eea76'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

- 下面是推荐我使用的一些插件

- [Terminal](https://packagecontrol.io/packages/Terminal) 配合iTerm2使用 可直接使用iTerm2打开你项目文件 
安装完以后在`Package Settings` -> `Terminal` -> `Setting Default`配置一下，然后在当前项目可以直接`Ctrl+Shift+P`输入`Terminal Open` 有相应快捷键提供使用

iTerm2 v3 on OS X
```
{
  "terminal": "iTerm2-v3.sh"
}
```

- [Git](https://packagecontrol.io/packages/Git) 配合 `Git` `Ctrl+Shift+P`输入 `git`即可使用. 注意需配置 `Git`
