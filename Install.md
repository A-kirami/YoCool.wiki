## 安装

### 要求

Yobot需为**插件版**或**源码版**，**便携版暂无法安装使用**
> [Yobot Windows 源码版安装](http://yobot.win/install/Windows-source/)

> [Yobot Linux 源码版安装](http://yobot.win/install/Linux-source/)

> [Yobot 插件版安装](http://yobot.win/install/nonebot-plugin/)

### 安装
> 安装前请先备份``yobot\src\client\public``文件夹中的全部文件，以防出现意外问题
1. 复制主题包中的**template**和**static**文件夹
2. 进入到``yobot\src\client\public``目录下
3. 将文件夹直接粘贴覆盖

### 使用
> 无需重启，每次安装更新时，PC端需要``Ctrl+F5``强制刷新缓存，移动端需要清除浏览器缓存

**特别注意！以下部分需要你手动修改**
1. [顶部logo与链接](https://github.com/A-kirami/YoCool/wiki/Custom#logo)
2. 如果你的Yobot版本在**V3.6.3或以上**，你需要打开``\template\user.html``
> 将``第89行``中的
```HTML
{% if user.clan_group_id is none -%}
```
修改为
```HTML
{% if not clan_groups -%}
```
> 将``第95、96、97行``中的
```HTML
<a href="{{ url_for('yobot_clan', group_id=user.clan_group_id) }}">
<el-button type="primary" style="margin: 1%;">我的公会</el-button>
</a>
```
修改为
```HTML
{% for group in clan_groups -%}
<a href="{{ url_for('yobot_clan', group_id=group['group_id']) }}">
<el-button type="primary">公会：{{ group['group_name'] }}</el-button>
</a>
{% endfor -%}
```
3. Yobot版本**3.6.4-rc2或以上**特别注意，你还需要打开``\template\user-info.html``
> 将``第85行``中的
```HTML
yobot_user_info_nickname
```
修改为
```HTML
yobot_user_info_api
```