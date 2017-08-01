# Welcome to the Study wiki!
1. 1. 1. * 1. 1. 一、使用selenium  webdriver对浏览器进行操作
***

1. 1. 1. * 1. 1. 1、打开浏览器
1. 1. 1. * 1. 1. 2、打开网页
1. 1. 1. * 1. 1. 3、定位元素及操作
1. 1. 1. * 1. 1. 二、操作大概流程代码：
1. 1. 1. * 1. 1. b=webdriver.Firefox()  #打开浏览器
1. 1. 1. * 1. 1. b.get(“http://www.baidu.com”) #打开一个网页URL
1. 1. 1. * 1. 1. ‘百度’ in b.title  # 检验打开的URL title含“百度”，判断title
1. 1. 1. * 1. 1. ‘baidu’ in b.current_url   # 检验打开的URL，判断URL