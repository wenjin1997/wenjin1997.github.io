---
layout:     post

title: "Detecting Negative News"
description: "My first internship project at Liangboyun."
author: "Jade Xie"
date:       2022-05-08
published: 2022-05-08
tags:
     - Java
     - Spring Boot
     - Servers

categories: [ Tech ]
URL: "2022/05/08/liangbo-negative-news/"
---
## The Assignment
My first project as an intern at Liangboyun was to identify negative news stories.

Internship objectives
1. Learn to parse and generate JSON.
2. Learn how to build a web service.
3. Learn to use public APIs.

The first step was to try an existing sentiment analysis API.
[http://www.pullword.com/baobian/](http://www.pullword.com/baobian/)

Call sample: Linux command line executed
```
curl -X POST 'http://baobianapi.pullword.com:9091/get.php' -d'十一月再见，十二月你好，2021年最后一个月总会有不期而遇的温暖，和生生不息的希望' –compressed
```

You can also use other APIs you know.

Step two: Learning the tools to deliver the services of the Internet

C-language players can do this by searching dogs for open-source tools.

Step three: Learning and understanding data sources
http://news.baidu.com/

Get a hot news story from the 100-degree front page, pick it up with a curl or wget command.


The fourth step is to call today’s news headlines to calculate the positive and negative assessment of API, extract the news titles and URLs of the negative results, and display them in json format through the web service tools available in the second step. The displays include a list of titles and URLs. Access is available on your own linux machine, and the public web server is open to URLs for inspection, and there is no Internet server screenshot.

## Scraping Baidu News
Open [100-do news.](http://news.baidu.com/), F12 to see page source and see `class=mod-tab-pane active` for hot news.
![baidu-news](/img/2022-05-08-liangbo-negative-news/baidunews.png)
News titles and links are obtained as follows:
```java
// 获取热点新闻HTML代码
Elements hotNews = doc.select("[class=mod-tab-pane active]").select("a");
// 获取新闻标题及链接
for (int i = 0; i < hotNews.size(); i++) {
     news.put(hotNews.get(i).text(), hotNews.get(i).attr("href"));
}
```
The complete logic of the program is to get a 100-degree HTML file and then get the corresponding title and link from `class`, where the `Elements` class achieves the `List<Element>` interface and is therefore ubiquitous, and to add the headers and links to the Hashi table that store the news over time.
```java
package com.jinjin.news.controller;

import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.select.Elements;

import java.io.IOException;
import java.util.HashMap;

/**
 * @author 文进
 * @version 1.0
 */
public class News {
    /**
     *
     * @param url 访问路径
     * @return
     */
    public Document getDocument (String url){
        try {
            //5000是设置连接超时时间，单位ms
            return Jsoup.connect(url).timeout(5000).get();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return null;
    }

    /**
     * @param url 访问网站的url
     * @return 返回热点新闻的标题和链接
     */
    public HashMap getNews (String url) {
        Document doc = getDocument(url);
        HashMap<String, String> news = new HashMap<>();
        // 获取热点新闻HTML代码
        Elements hotNews = doc.select("[class=mod-tab-pane active]").select("a");
        // 获取新闻标题及链接
        for (int i = 0; i < hotNews.size(); i++) {
            news.put(hotNews.get(i).text(), hotNews.get(i).attr("href"));
//            System.out.println(hotNews.get(i).text() + "   " + hotNews.get(i).attr("href"));
        }
        return news;
    }
}
```
References: [A simple example of Java crawling through web content](https://blog.csdn.net/sinat_35626559/article/details/78285007)

## Calling a Sentiment Analysis API
Emotional calculation of API link: http://www.pullword.com/baobian/

What we have to do is to use the POST method to request the above-mentioned link, and finally get a json result, extracting the emotional values, and save the negative emotional values corresponding to the headline of the news, and it is not difficult to get the URL of the negative news, since the previously accessed news is HashMap.

See [Java sends a request for GET or POST to the specified URL](https://blog.csdn.net/qq_34706514/article/details/82658380), we're using the UrlUtils Tool class, and we need to use this `public static String sendPost(String url, String param){}` method of sending POST requests with parameters.
```java
package com.jinjin.news.controller;

import com.sun.org.slf4j.internal.Logger;
import com.sun.org.slf4j.internal.LoggerFactory;

import java.io.*;
import java.net.URL;
import java.net.URLConnection;
import java.util.Iterator;
import java.util.List;
import java.util.Map;

/**
 * @author 文进
 * @version 1.0
 */
public class UrlUtils {
    private static final Logger log = LoggerFactory.getLogger(UrlUtils.class);

    /**
     * 向指定URL发送GET方法的请求
     *
     * @param url   发送请求的URL
     * @param param 请求参数，请求参数应该是 name1=value1&name2=value2 的形式。
     * @return URL 所代表远程资源的响应结果
     */
    public static String sendGet(String url, String param) {
        String result = "";
        BufferedReader in = null;
        try {
            String urlNameString = url + "?" + param;
            URL realUrl = new URL(urlNameString);
            // 打开和URL之间的连接
            URLConnection connection = realUrl.openConnection();
            // 设置通用的请求属性
            connection.setRequestProperty("accept", "*/*");
            connection.setRequestProperty("connection", "Keep-Alive");
            connection.setRequestProperty("user-agent",
                    "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1;SV1)");
            // 建立实际的连接
            connection.connect();
            // 获取所有响应头字段
            Map<String, List<String>> map = connection.getHeaderFields();
            // 遍历所有的响应头字段
//            for (String key : map.keySet()) {
//                System.out.println(key + "--->" + map.get(key));
//            }
            // 定义 BufferedReader输入流来读取URL的响应
            in = new BufferedReader(new InputStreamReader(
                    connection.getInputStream()));
            String line;
            while ((line = in.readLine()) != null) {
                result += line;
            }
        } catch (Exception e) {
            log.error("发送GET请求出现异常！" + e);
            e.printStackTrace();
        }
        // 使用finally块来关闭输入流
        finally {
            try {
                if (in != null) {
                    in.close();
                }
            } catch (Exception e2) {
                e2.printStackTrace();
            }
        }
        return result;
    }

    /**
     * 向指定 URL 发送POST方法的请求
     *
     * @param url      发送请求的 URL
     * @param paramMap 请求参数
     * @return 所代表远程资源的响应结果
     */
    public static String sendPost(String url, Map<String, ?> paramMap) {
        PrintWriter out = null;
        BufferedReader in = null;
        String result = "";
        String param = "";
        Iterator<String> it = paramMap.keySet().iterator();
        while (it.hasNext()) {
            String key = it.next();
            param += key + "=" + paramMap.get(key) + "&";
        }
        try {
            URL realUrl = new URL(url);
            // 打开和URL之间的连接
            URLConnection conn = realUrl.openConnection();
            // 设置通用的请求属性
            conn.setRequestProperty("accept", "*/*");
            conn.setRequestProperty("connection", "Keep-Alive");
            conn.setRequestProperty("Accept-Charset", "utf-8");
            conn.setRequestProperty("user-agent", "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1;SV1)");
            // 发送POST请求必须设置如下两行
            conn.setDoOutput(true);
            conn.setDoInput(true);
            // 获取URLConnection对象对应的输出流
            out = new PrintWriter(conn.getOutputStream());
            // 发送请求参数
            out.print(param);
            // flush输出流的缓冲
            out.flush();
            // 定义BufferedReader输入流来读取URL的响应
            in = new BufferedReader(new InputStreamReader(conn.getInputStream(), "UTF-8"));
            String line;
            while ((line = in.readLine()) != null) {
                result += line;
            }
        } catch (Exception e) {
            log.error(e.getMessage(), e);
        }
        //使用finally块来关闭输出流、输入流
        finally {
            try {
                if (out != null) {
                    out.close();
                }
                if (in != null) {
                    in.close();
                }
            } catch (IOException ex) {
                ex.printStackTrace();
            }
        }
        return result;
    }


    /**
     * 发送post请求 json格式
     *
     * @param url
     * @param param json字符串
     * @return
     */
    public static String sendPost(String url, String param) {
        PrintWriter out = null;
        BufferedReader in = null;
        StringBuilder result = new StringBuilder();
        try {
            URL realUrl = new URL(url);
//            // 忽略https功能，普通使用可以删除
//            if ("https".equalsIgnoreCase(realUrl.getProtocol())) {
//
//                SslUtils.ignoreSsl();
//            }
            // 打开和URL之间的连接
            URLConnection conn = realUrl.openConnection();
            // 设置通用的请求属性
            conn.setRequestProperty("accept", "*/*");
            conn.setRequestProperty("connection", "Keep-Alive");
            conn.setRequestProperty("Accept-Charset", "utf-8");
            conn.setRequestProperty("user-agent", "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1;SV1)");
            // 发送POST请求必须设置如下两行
            conn.setDoOutput(true);
            conn.setDoInput(true);
            // 获取URLConnection对象对应的输出流
            //out = new PrintWriter(conn.getOutputStream());
            out = new PrintWriter(new OutputStreamWriter(conn.getOutputStream(), "UTF-8"));
            // 发送请求参数
            out.print(param);
            // flush输出流的缓冲
            out.flush();
            // 定义BufferedReader输入流来读取URL的响应
            in = new BufferedReader(new InputStreamReader(conn.getInputStream(), "UTF-8"));
            String line;
            while ((line = in.readLine()) != null) {
                //result += line;
                result.append(line);
            }
        } catch (Exception e) {
            System.out.println("发送 POST 请求出现异常!" + e);
            e.printStackTrace();
        }
        //使用finally块来关闭输出流、输入流
        finally {
            try {
                if (out != null) {
                    out.close();
                }
                if (in != null) {
                    in.close();
                }
            } catch (IOException ex) {
                ex.printStackTrace();
            }
        }
        //log.info("url返回: " +result);
        return result.toString();
    }
}
```
## Creating a Spring Boot Project
Once I had tested each module, I needed to return JSON. [Returning and wrapping JSON responses in Spring Boot](https://juejin.cn/post/6873288147820609550) describes several approaches. I used the `@RestController` annotation and moved the modules into a Spring Boot project.

Creates Steps See [2020 Introduction MacOS Creates Spring Boot project using Intelj IDEA](https://blog.csdn.net/lxyoucan/article/details/111128415) for Spring Boot.

## Returning JSON
First, in order to facilitate the return of JSON data formats, we will first install `NegativeNews` into a class, with two main properties: the news title `title` and the corresponding `url`. The rest is common constructors and Get, Set methods.
```java
package com.jinjin.news.controller;

/**
 * @author 文进
 * @version 1.0
 */
public class NegativeNews {
    private String title;
    private String url;


    public NegativeNews(String title, String url) {
        this.title = title;
        this.url = url;
    }


    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getUrl() {
        return url;
    }

    public void setUrl(String url) {
        this.url = url;
    }
}
```
Returning JSON data formats can take a variety of forms, and here we return an `List<NegativeNews>` because of the number of news items to return.

By adding a note `@RequestMapping("/negativeNews")` to the JSON data format method before it is returned, the code will be executed when the page is requested, so we will climb the above-mentioned 100-degree news header, send POST requests to the Emotional API, get negative news, and combine it with the method.

```java
package com.jinjin.news.controller;

import com.sun.net.httpserver.HttpServer;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * @author 文进
 * @version 1.0
 */
@RestController
public class HttpServers {
    @RequestMapping("/negativeNews")
    public List<NegativeNews> returnJson( ) {
        // 获取百度新闻中热点新闻的标题和链接
        HashMap<String, String> news = new News().getNews("http://news.baidu.com/");
        // 负面新闻
        HashMap<String, String> negativeNews = new HashMap<>();

        // 通过新闻标题得到的情感值，将负面新闻添加到 negativeNews 中
        for (Map.Entry<String, String> entry : news.entrySet()) {
            // 得到情感API返回的结果，例如 data = {"result":0.739306}
            String data = UrlUtils.sendPost("http://baobianapi.pullword.com:9091/get.php", entry.getKey());
            // 提取结果中的分数值 data = {"result": score}
            String score = data.substring(10, data.length() - 1);
            // 将分数值 score 转换成double数值，方便找到负面情绪的新闻
            double emotion = Double.parseDouble(score);
            // 将负面新闻添加到 negativeNews 中
            if (emotion < -0.5) {
                negativeNews.put(entry.getKey(), entry.getValue());
            }
        }

        // 返回 JSON 数据格式
        List<NegativeNews> negativeNewsList = new ArrayList<>();
        for (Map.Entry<String, String> entry : negativeNews.entrySet()) {
            NegativeNews nNews = new NegativeNews(entry.getKey(), entry.getValue());
            negativeNewsList.add(nNews);
        }
        return negativeNewsList;
    }
}
```
## Deploying to a Server
There are two ways to deploy to a server. See:
 * [Spring Boot project deployed to servers](https://blog.csdn.net/qq_22638399/article/details/81506448)
 * [Two ways to deploy the SpringBoot project to servers](https://blog.csdn.net/CSDN2497242041/article/details/106911182)

### Packaging the Maven Project
We have chosen to wrap into jar bags, where there is a risk that some kind of error could not be found and where local jar bags need to be packed, See [The Maven project introduced the most detailed practice in the history of the local Jar bag](https://cloud.tencent.com/developer/article/1746822).

Address the following categories of cases not found:
```java
import com.sun.org.slf4j.internal.Logger;
import com.sun.org.slf4j.internal.LoggerFactory;
```
Following tracking, both of these are in category `rt.jar` and the introduction of local Jar packages was unsuccessful, resulting in See [Idea local maven packs. The package does not exist.](https://blog.csdn.net/qq_33666602/article/details/103438713) being solved and `rt.jar` being copied to `jdk/jre/lib/ext`.

Introduces `org.json`, from which you can obtain the corresponding version of the relying code and add it to the pom.xml configuration file.
```java
<dependency>
     <!-- jsoup HTML parser library @ http://jsoup.org/ -->
     <groupId>org.jsoup</groupId>
     <artifactId>jsoup</artifactId>
     <version>1.6.1</version>
</dependency>
```
After adding, press the refresh button in the maven, as follows:

![maven](/img/2022-05-08-liangbo-negative-news/maven.png)

When packed, local tests are conducted, the terminal enters the path where jar is located and runs the following codes:
```
java -jar 包名.jar
```
### Running on Linux
See  [Run Springboot projects on Linux](https://blog.csdn.net/CSDg166/article/details/109386959).

In order to keep the service provider running after closing the SSH connection, the following commands are executed:
```
nohup java -jar 包名.jar &
``` 
Kill running process, first look at:
```
ps aux|grep getCimiss-surf.jar
```
Then kill process:
```
kill -9 30768
```

MacOS view process for the corresponding port:
```
lsof -i tcp:端口号
```
Kill corresponding process:
```
kill -9 PID号
```
## Source Code and Public URL
So this whole process is over:)
* Code: [negativeNews](https://github.com/wenjin1997/liangbo-internship/tree/main/negativeNews)
* Internet address: [http://139.155.0.15/negativeNews](http://139.155.0.15/negativeNews)
* The Internet requests negative news screenshots:
![negativeNews](/img/2022-05-08-liangbo-negative-news/negativeNews.png)
