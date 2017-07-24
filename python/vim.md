#  Python-mode

[Python-mode](https://github.com/python-mode/python-mode) using pathogen install

## 代码折叠

```
zo: 打开光标位置的折叠代码；
zc: 折叠光标位置的代码；
zr: 将文件中所有折叠的代码打开；
zm: 将文件中所有打开的代码折叠；
zR: 作用和 zr 类似，但会打开子折叠（折叠中的折叠）；
zM: 作用和 zm 类似，但会关闭子折叠；
zi: 折叠与打开操作之间的切换命令；
```

# 函数列表

## exuberant-ctags

`sudo  apt-get  install  exuberant-ctags`

## Exuberant Ctags

`sudo apt-get install ctags`

```
"
" taglist
"
"let Tlist_Show_One_File=1    "只显示当前文件的tags
let Tlist_WinWidth=40        "设置taglist宽度
let Tlist_Exit_OnlyWindow=1  "tagList窗口是最后一个窗口，则退出Vim
let Tlist_Use_Right_Window=0 "在Vim窗口左侧显示taglist窗口
```

安装完成后 `:Tlist` 可以看到taglist窗口

## taglist

[taglist](http://vim-taglist.sourceforge.net/)
```
mkdir  -p ~/.vim/bundle/vim-taglist
cd ~/.vim/bundle/vim-taglist
```
在里面把下载的压缩包解压出来：
unzip taglist_42.zip  或者  taglist_46.zip
