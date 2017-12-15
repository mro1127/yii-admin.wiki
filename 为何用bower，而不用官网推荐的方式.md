官方推荐方式是：
安装 composer插件 "fxp/composer-asset-plugin:^1.4.1"
将bower包写进composer.json，这样在composer update时就可以安装bower依赖了
[官方文档](http://www.yiiframework.com/doc-2.0/guide-structure-assets.html#bower-npm-assets)
[中文文档（比较不全）](http://www.yiichina.com/doc/guide/2.0/structure-assets#bower-npm-assets)

但在安装admin-lte过程中，其中一个包就除了问题，alphashack/eve，报了这个包没有找到bower.json，
而bower安装正常，猜测是 "fxp/composer-asset-plugin:^1.4.1"有问题
而直接使用bower，也并不麻烦，只要安装了bower，前端资源包放在bower.json管理即可。
为了避免未知的麻烦，直接使用bower。