# Introduction

Servlet Template Engine provides support for building mail envelope and content directly within a JSP page. This might be of use if you have a servlet-based web application utilizing JSP pages but don't want to introduce or learn another templating library.

# Requirements

* Servlet API: [2.5, 3.1]
* JSP API: [2.1,)

# Limitations

In order to get Servlet API work outside of the `HttpServletRequest` a dummy implementation of it is passed to the dispatcher alongside with a noop implementation of `HttpServletResponse` (that just directs the output to `/dev/null`). Both of the stubs implements enough functionality to get Malle tags, JSTL and Spring tags work.

# Getting started

## Add to project

For Maven:

```xml
<dependency>
    <groupId>net.emphased.malle</groupId>
    <artifactId>malle-servlet</artifactId>
    <version>0.1.0</version>
</dependency>
```

## Configure

First the template engine must be added to the `MailSystem` in a usual way. With JavaMail it would look like this:

```java
MailSystem mailSystem = new Javamail()
        .withTemplateEngine(new ServletTemplateEngine().withServletContext(servletContext));
```

Inside a Spring MVC environment it's just a matter of creating a bean like this:

```xml
<bean id="mailSystem" class="net.emphased.malle.javamail.Javamail">
    <property name="templateEngine">
        <bean class="net.emphased.malle.template.servlet.ServletTemplateEngine"/>
    </property>
    <property name="properties">
        <map>
            <entry key="mail.smtp.host" value="..."/>
            <entry key="mail.smtp.port" value="..."/>
            ...
        </map>
    </property>
</bean>
```

`ServletTemplateEngine` bean will get the `ServletContext` instance automatically injected.

## Simple example

```java
mailSystem.mail()
          .template("/WEB-INF/mail/example.jsp",
                    "name", "Bob",
                    "address", "bob@example.com")
          .send();
```

Where `/WEB-INF/mail/example.jsp` has the following content:

```jsp
<%@ page pageEncoding="UTF-8" session="false" %>
<%@ taglib prefix="m" uri="http://emphased.net/malle" %>

<m:from>
    Alice <alice@example.com>
</m:from>
<m:to address="${address}" personal="${name}"/>

<m:subject value="A mail for Bob!"/>

<m:html>
    <h1>Hello, Bob!</h1>
    <p>How's your foo bar?</p>
</m:html>
```