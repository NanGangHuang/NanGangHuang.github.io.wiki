## Beautiful Soup

*  Beautiful Soup 安装
 
   在管理员shell下输入`pip install beautifulsoup4`安装

*  Beautiful Soup库解析器

   ![](https://nanganghuang.github.io/image/Snipaste_2019-03-24_21-17-51.png)

*  Beautiful Soup类的基本元素

   ![](https://nanganghuang.github.io/image/Snipaste_2019-03-24_21-20-38.png)

   ```py
   >>> import requests
   >>> r = requests.get("http://python123.io/ws/demo.html")
   >>> demo = r.text
   >>> from bs4 import BeautifulSoup
   >>> soup = BeautifulSoup(demo,"html.parser")
   >>> print(soup.prettify())
   >>> soup.title
   <title>This is a python demo page</title>

   >>> tag = soup.a
   >>> tag
   <a class="py1" href="http://www.icourse163.org/course/BIT-268001" id="link1">Basic Python</a>

   >>> from bs4 import BeautifulSoup
   >>> soup = BeautifulSoup(demo,"html.parser")
   >>> soup.a.name
   'a'
   >>> soup.a.parent.name
   'p'
   >>> soup.a.parent.parent.name
   'body'

   >>> tag = soup.a
   >>> tag.attrs
   {'href': 'http://www.icourse163.org/course/BIT-268001', 'class': ['py1'], 'id': 'link1'}
   >>> tag.attrs['class']
   ['py1']
   >>> type(tag.attrs)
   <class 'dict'>
   
   >>> soup.a
   <a class="py1" href="http://www.icourse163.org/course/BIT-268001" id="link1">Basic 
   Python</a>
   >>> soup.a.string
   'Basic Python'
   >>> soup.p
   <p class="title"><b>The demo python introduces several python courses.</b></p>
   >>> soup.p.string
   'The demo python introduces several python courses.'
   ```

*  标签树的下行遍历

   ![](https://nanganghuang.github.io/image/Snipaste_2019-03-24_22-10-16.png)
    