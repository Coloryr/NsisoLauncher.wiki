# NsisoLauncher(Color_yr edit)
## 这里是非官方版本NsisoLauncher启动器wiki

## 自定义部分：
### 自定义背景
1.首先在启动器的自定义设置，打开你想要的对应功能。  
2.在config文件夹下面，放置文件（无须重命名）  
例如bg.JPG，music.MP3，video.MP4
### 自定义图标
在Config文件夹下面放入`icon.ico`文件即可
### 服务器资源自动更新
1.首先准备一台http服务器  
2.下载NsisoLauncher_updata（群里有）  
3.安排好文件夹，打开NsisoLauncher_updata  
4.填写好相应的信息，服务器根目录例如`http://www.xxxxxxx.com/server/xxxx`  
5.点击`选择资源`，找到你要同步的文件夹  
6.点击`刷新资源`  
7.点击`生成json`，并放在你的http里面  
8.在启动器的`检测更新文件`填写对应的json地址，例如`http://www.xxxxxxx.com/xxxx.json`  
（注意：确保你的整个资源文件都在你的http服务器上面，并且可以访问下载）