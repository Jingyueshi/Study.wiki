# Welcome to the Study wiki!
一、使用selenium  webdriver对浏览器进行操作
***

 1、打开浏览器
2、打开网页
3、定位元素及操作
二、操作大概流程代码：
b=webdriver.Firefox()  #打开浏览器
 b.get(“http://www.baidu.com”) #打开一个网页URL
 ‘百度’ in b.title  # 检验打开的URL title含“百度”，判断title
 ‘baidu’ in b.current_url   # 检验打开的URL，判断URL