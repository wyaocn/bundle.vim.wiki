本文参考自这边帖子: http://www.jianshu.com/p/3e0c242310d3

系统自带的vim有很多模块都没有安装(通过vim --version查看). 当有些插件依赖这些模块的时候,我们就需要自己重新编译安装vim.
因为我用的putty,所以没装图形界面相关的特性.

0.先把现有的vim卸载掉:  
sudo apt-get remove vim vim-runtime  vim-tiny vim-common vim-gui-common  
sudo apt-get purge vim vim-runtime  vim-tiny vim-common vim-gui-common  

1.首先从github上https://github.com/vim/vim.git 拉一份vim的源码下来,我拉的是https://github.com/vim/vim/archive/v7.4.2367.tar.gz 7.4.2367这个release,也就是7.4的最后一个版本.

2.然后安装各种编译要用到的库:  
sudo apt-get install \  
    build-essential \  
    libncurses5-dev \  
    python-dev \  
    python3-dev \  
    ruby-dev \  
    liblua5.3-dev \  
    libperl-dev \  
    libtcl8.6  

3.后面的编译需要依赖lua的源码和so路径,所以先要配置下,否则lua模块会安装不成功:  
sudo ln -s /usr/include/lua5.3 /usr/include/lua  
sudo ln /usr/lib/x86_64-linux-gnu/liblua5.3.so /usr/lib/x86_64-linux-gnu/liblua.so

4.写一份编译脚本,然后执行它,脚本如下:  
make clean  

./configure \  
    --with-features=huge \  
    --enable-multibyte \  
    --enable-cscope=yes \  
    --enable-perlinterp=yes \  
    --enable-rubyinterp=yes \  
    --enable-luainterp=yes \  
    --enable-pythoninterp=yes \  
    --enable-python3interp=yes \  
    --enable-tclinterp=yes \  
    --enable-sniff  

make && src/vim --version

5.根据上面的输出结果,查看自己需要用到的模块是否安装成功,成功则执行安装:  
sudo make install

以后如果有新的模块需求而现在的编译版本又没有,则可修改上面的编译脚本,然后重新编译安装.