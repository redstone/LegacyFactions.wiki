# Multilingual Script Support 
我们已经完成了中文Wiki的翻译，如果你是中国用户，可以在这里查看：[点击这里](http://www.mcbbs.net/thread-725532-1-1.html).

---

Translation by: [mcmaxcn](https://github.com/mcmaxcn)

只要是Java Unicode支持的字符,LegacyFaction都可以支持,你可以在这个网站里找到一个完整的值的列表：

https://docs.oracle.com/javase/8/docs/api/java/lang/Character.UnicodeScript.html

打开你的config.json文件,找到enabledScriptSupport这一段.LegacyFactions默认已经添加了一些变量:

```json
  "enabledScriptSupport": {
    "BALINESE": false,
    "KHMER": false,
    "ARABIC": false,
    "HAN": false
  },
```

如果要允许巴黎语字符,你需要把默认的值false改成true.再举个例子,如果要允许阿拉伯字符有需要把默认的值false改成true,就像这样：

```json
  "enabledScriptSupport": {
    "BALINESE": false,
    "KHMER": false,
    "ARABIC": true,
    "HAN": false
  },
```

如果你想要的脚本类型没有列出来,很简单,只要把”BALINESE”换成你想要的脚本类型.举个例子,如果你想用希腊语：

```json
  "enabledScriptSupport": {
    "GREEK": true,
    "KHMER": false,
    "ARABIC": false,
    "HAN": false
  },
```

改好了之后你可以输入这个指令重新载入设置

```
/f reload
```
