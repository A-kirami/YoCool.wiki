##  自定义
——定义属于你自己的YoCool！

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
> 或者直接替换**static\yocool\images\logo.png**，图片尺寸和文件名需保持不变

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
打开**static\yocool\css\colors**目录下的**scheme.css**，参照代码注释，修改调整为你喜欢的颜色