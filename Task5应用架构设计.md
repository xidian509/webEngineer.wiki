###采用B/S结构
   我们使用MVC模式，视图方面由jsp页面表示，在浏览器中显示，逻辑控制器使用Struts2框架，通过Action进行处理，逻辑和业务都封装在java类中，模型使用JavaBean；后台服务器我们使用Tomcat服务器。当浏览器发送请求给服务器时，请求Struts2框架，进行验证，以及通过拦截器进行处理，最后交给Action进行业务处理，将结果返回给浏览器，进行功能的展示。
下面是ＭＶＣ模式图：
[MVC](https://github.com/xidian509/webEngineer/blob/add/task5/MVC.jpg)
下面是Struts2结构图：
[Struts2](https://github.com/xidian509/webEngineer/blob/add/task5/Struts2.png)
