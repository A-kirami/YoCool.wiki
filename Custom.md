##  自定义
——定义属于你自己的YoCool！

### CDN
**建议有能力的更换自己的CDN站点来加速静态资源**

将提供的静态资源包上传到源站，确保域名目录一致后

全局搜索``yocool.pcrlink.cn``，直接替换为自己的CDN加速域名即可

### 单公会
此项修改可以在主页上仅显示一个公会
> 打开**template**目录下的**user.html**
```HTML
<el-row>
    {% if not clan_groups -%}
    <el-tooltip effect="dark" placement="bottom">
        <div slot="content">你还没有加入公会<br />请在你的公会群内发送“加入公会”来加入一个公会</div>
        <el-button type="primary" disabled>无公会</el-button>
    </el-tooltip>
    {%- else -%}
    {% for group in clan_groups -%}
    <div style="width: 100%;">
    <a href="{{ url_for('yobot_clan', group_id=group['group_id']) }}">
        <el-button type="primary" style="width: 200px;">公会：{{ group['group_name'] }}</el-button>
    </a>
    </div>
    <br />
    {% endfor -%}
    {%- endif %}
</el-row>
```
> 将以上部分替换为以下内容即可
```HTML
<el-row>
    {% if user.clan_group_id is none -%}
    <el-tooltip effect="dark" placement="bottom">
        <div slot="content">你还没有选择默认公会<br />请在你的公会群里发送“加入公会”来设置默认公会</div>
        <el-button type="primary" disabled>无公会</el-button>
    </el-tooltip>
    {%- else -%}
    <a href="{{ url_for('yobot_clan', group_id=user.clan_group_id) }}">
        <el-button type="primary">我的公会</el-button>
    </a>
    {%- endif %}
</el-row>
```

### Logo
- 修改Logo图片
> 打开**static\yocool\css**目录下的**style.css**，找到``.logo``，将图片链接修改为自己的BotLogo或网页Logo图片地址
```CSS
.logo {
……
background: url("logo图片地址")
……
}
```
> 修改完成后，将每个页面的

    <link rel="stylesheet" href="https://yocool.pcrlink.cn/princessadventure/style.(版本号).css">

修改为

    <link rel="stylesheet" href="{{ url_for('yobot_static', filename='yocool/css/style.(版本号).css') }}">

- 修改logo的链接地址
> 打开**template\clan**目录下的html文件，将logo一行中的网页地址替换为自己的主页链接
```HTML
<div class="logo"><a class="url" href="你的主页地址"></a></div>
```

- 如果既没有logo也没有网页地址，可以直接删除这行代码
```HTML
<div class="logo"><a class="url" href="https://pcr.botlink.xyz/"></a></div>
```

### 配色
由于目前使用CDN，修改此项可能较为复杂，因此不在此提供修复方法

<s>此项修改可以变更大部分样式颜色</s>

<s>打开**static\yocool\css\colors**目录下的**scheme.css**，参照代码注释，修改调整为你喜欢的颜色</s>

### 侧边帮助
打开**static\yocool\html**目录下的**help.html**，参照以下格式修改
```HTML
<div class="body">
    <p><a target="_blank" href="这个问题的帮助链接">这里是问题</a></p>
</div>
```