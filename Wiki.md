# 使用方法

## 获取工具

1. 下载该仓库 `git clone https://github.com/Qliangw/notion_sync_data.git`
2. 安装依赖环境 `pip install -r requirements.txt`
3. 复制`doc`文件下的`config.yaml.simple` 文件重命名为`config.yaml`

## 配置参数

根据`config.yaml`说明进行填写

### 浏览器参数

- user-agent建议填写

打开豆瓣，按f12 再按f5，根据图片中内容查找

<img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/user-agent.png" style="zoom: 50%;" />

### 豆瓣参数

   1. 豆瓣user_id的获取（cookie暂时没有用）
      登录豆瓣，点击个人主页，`douban.com/people/xxxx` 这个xxxx就是你的user_id

### notion参数

#### token

1. 打开notion的设置页面
2. 按照图片去获取

<img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/notion_token.png" style="zoom:50%;" />

<img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/get_token.png" style="zoom:50%;" />

#### notion的page_id获取【你要新建数据库的页面】

<img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/page_id.png" style="zoom:50%;" />

在该页面点击share -> invite 然后填入刚刚申请的token

![](https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/invite.png)

#### database_id(book movie music)

运行初始化后再填写

## 使用工具

### 查看帮助

运行命令 `python run.py -h`查看帮助文档

   <img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/help.png" style="zoom: 80%;" />

### 初始化notion数据库（仅第一次使用是需要）

1. 运行命令 `python run.py -f init` 初始化notion数据库

   <img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/init.png" style="zoom: 67%;" />

   ​	网页查看数据库

   <img src="https://raw.githubusercontent.com/Qliangw/notion_sync_data/main/img/notion_db.png" style="zoom: 50%;" />

2. 打开刚刚创建的数据库，复制数据库id到`config.yaml`对应位置


### 自动导入

运行命令 `python run.py -m book -s wish`

> 目前仅支持图书的 想看 、在看、 看过的导入

