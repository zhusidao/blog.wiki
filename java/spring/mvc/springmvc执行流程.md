先来看看DispatcherServlet类图

![DispatcherServlet结构图](/Users/zhusidao/Documents/wiki/zhusidao.github.io.wiki/images/DispatcherServlet结构图.png)

> DispatcherServlet继承于HttpServlet
>
> FrameworkServlet中定义了所有的service、doGet、doPost、doPut、doDelete、doOptions、doTrace的相关方法

回顾下先前定义的servlet

```java
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
                      http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1"
         metadata-complete="true">

    <servlet>
        <servlet-name>dispatch</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>dispatch</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
</web-app>
```



接下来开始正式分析请求来之后的执行流程

FrameworkServlet#doGet

```java
@Override
protected final void doGet(HttpServletRequest request, HttpServletResponse response)
      throws ServletException, IOException {

   processRequest(request, response);
}
```

FrameworkServlet#processRequest

```java
protected final void processRequest(HttpServletRequest request, HttpServletResponse response)
      throws ServletException, IOException {

   long startTime = System.currentTimeMillis();
   Throwable failureCause = null;

   LocaleContext previousLocaleContext = LocaleContextHolder.getLocaleContext();
   LocaleContext localeContext = buildLocaleContext(request);

   RequestAttributes previousAttributes = RequestContextHolder.getRequestAttributes();
   ServletRequestAttributes requestAttributes = buildRequestAttributes(request, response, previousAttributes);

   WebAsyncManager asyncManager = WebAsyncUtils.getAsyncManager(request);
   asyncManager.registerCallableInterceptor(FrameworkServlet.class.getName(), new RequestBindingInterceptor());

   initContextHolders(request, localeContext, requestAttributes);

   try {
      doService(request, response);
   }
   catch (ServletException | IOException ex) {
      failureCause = ex;
      throw ex;
   }
   catch (Throwable ex) {
      failureCause = ex;
      throw new NestedServletException("Request processing failed", ex);
   }

   finally {
      resetContextHolders(request, previousLocaleContext, previousAttributes);
      if (requestAttributes != null) {
         requestAttributes.requestCompleted();
      }
      logResult(request, response, failureCause, asyncManager);
      publishRequestHandledEvent(request, response, startTime, failureCause);
   }
}
```

DispatcherServlet#doService

```java
@Override
protected void doService(HttpServletRequest request, HttpServletResponse response) throws Exception {
   logRequest(request);

   // Keep a snapshot of the request attributes in case of an include,
   // to be able to restore the original attributes after the include.
   // 如果包含，请保留请求属性的快照，
   // 以便在包含之后恢复原始属性。
   Map<String, Object> attributesSnapshot = null;
   if (WebUtils.isIncludeRequest(request)) {
      attributesSnapshot = new HashMap<>();
      Enumeration<?> attrNames = request.getAttributeNames();
      while (attrNames.hasMoreElements()) {
         String attrName = (String) attrNames.nextElement();
         if (this.cleanupAfterInclude || attrName.startsWith(DEFAULT_STRATEGIES_PREFIX)) {
            attributesSnapshot.put(attrName, request.getAttribute(attrName));
         }
      }
   }

   // Make framework objects available to handlers and view objects.
   // 设置一些请求的处理器
   request.setAttribute(WEB_APPLICATION_CONTEXT_ATTRIBUTE, getWebApplicationContext());
   request.setAttribute(LOCALE_RESOLVER_ATTRIBUTE, this.localeResolver);
   request.setAttribute(THEME_RESOLVER_ATTRIBUTE, this.themeResolver);
   request.setAttribute(THEME_SOURCE_ATTRIBUTE, getThemeSource());

   if (this.flashMapManager != null) {
      FlashMap inputFlashMap = this.flashMapManager.retrieveAndUpdate(request, response);
      if (inputFlashMap != null) {
         request.setAttribute(INPUT_FLASH_MAP_ATTRIBUTE, Collections.unmodifiableMap(inputFlashMap));
      }
      request.setAttribute(OUTPUT_FLASH_MAP_ATTRIBUTE, new FlashMap());
      request.setAttribute(FLASH_MAP_MANAGER_ATTRIBUTE, this.flashMapManager);
   }

   try {
      // 重点关注这个
      doDispatch(request, response);
   }
   finally {
      if (!WebAsyncUtils.getAsyncManager(request).isConcurrentHandlingStarted()) {
         // Restore the original attribute snapshot, in case of an include.
         if (attributesSnapshot != null) {
            restoreAttributesAfterInclude(request, attributesSnapshot);
         }
      }
   }
}
```

DispatcherServlet#doDispatch

```java
protected void doDispatch(HttpServletRequest request, HttpServletResponse response) throws Exception {
   HttpServletRequest processedRequest = request;
   HandlerExecutionChain mappedHandler = null;
   boolean multipartRequestParsed = false;

   WebAsyncManager asyncManager = WebAsyncUtils.getAsyncManager(request);

   try {
      ModelAndView mv = null;
      Exception dispatchException = null;

      try {
         // 文件上传解析，如果请求类型是multipart将通过MultipartResolver进行文件上传解析
         processedRequest = checkMultipart(request);
         multipartRequestParsed = (processedRequest != request);

         // Determine handler for the current request.
         // 确定当前请求的处理程序
         mappedHandler = getHandler(processedRequest);
         if (mappedHandler == null) {
            noHandlerFound(processedRequest, response);
            return;
         }

         // Determine handler adapter for the current request.
         // 如果处理程序支持，则处理最后修改的头文件
         HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());

         // Process last-modified header, if supported by the handler.
         String method = request.getMethod();
         boolean isGet = "GET".equals(method);
         if (isGet || "HEAD".equals(method)) {
            long lastModified = ha.getLastModified(request, mappedHandler.getHandler());
            if (new ServletWebRequest(request, response).checkNotModified(lastModified) && isGet) {
               return;
            }
         }

         if (!mappedHandler.applyPreHandle(processedRequest, response)) {
            return;
         }

         // Actually invoke the handler.
         mv = ha.handle(processedRequest, response, mappedHandler.getHandler());

         if (asyncManager.isConcurrentHandlingStarted()) {
            return;
         }

         applyDefaultViewName(processedRequest, mv);
         mappedHandler.applyPostHandle(processedRequest, response, mv);
      }
      catch (Exception ex) {
         dispatchException = ex;
      }
      catch (Throwable err) {
         // As of 4.3, we're processing Errors thrown from handler methods as well,
         // making them available for @ExceptionHandler methods and other scenarios.
         dispatchException = new NestedServletException("Handler dispatch failed", err);
      }
      processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException);
   }
   catch (Exception ex) {
      triggerAfterCompletion(processedRequest, response, mappedHandler, ex);
   }
   catch (Throwable err) {
      triggerAfterCompletion(processedRequest, response, mappedHandler,
            new NestedServletException("Handler processing failed", err));
   }
   finally {
      if (asyncManager.isConcurrentHandlingStarted()) {
         // Instead of postHandle and afterCompletion
         if (mappedHandler != null) {
            mappedHandler.applyAfterConcurrentHandlingStarted(processedRequest, response);
         }
      }
      else {
         // Clean up any resources used by a multipart request.
         if (multipartRequestParsed) {
            cleanupMultipart(processedRequest);
         }
      }
   }
}
```



#### 文上传demo

这里我们以StandardServletMultipartResolver这种方式为例（必须使用支持Servlet3.0的容器才可以），CommonsMultipartResolver这种方法这里不做讲解。

```java
public class MyWebApplicationInitializer implements WebApplicationInitializer {

    @Override
    public void onStartup(ServletContext container) {
        //初始化spring容器  以注解的方式
        AnnotationConfigWebApplicationContext ac = new AnnotationConfigWebApplicationContext();
        //将配置类注册进spring容器
        ac.register(MyWebAppInitializer.class);
        DispatcherServlet app = new DispatcherServlet(ac);
        String location = System.getProperty("user.dir") + "/file";
        //2M
        long maxFileSize = 2097152;
        //4M
        long maxRequestSize = 4194304;
        int fileSizeThreshold = 0;
        MultipartConfigElement multipartConfigElement = new MultipartConfigElement(location, maxFileSize, maxRequestSize, fileSizeThreshold);
        ServletRegistration.Dynamic registration = container.addServlet("app", app);
        //配置对multipart的支持
        registration.setMultipartConfig(multipartConfigElement);
        registration.setLoadOnStartup(1);
        registration.addMapping("/");
    }
}
```

创建一个StandardServletMultipartResolver做为bean

```java
    @Bean
    public MultipartResolver multipartResolver(){
        return new StandardServletMultipartResolver();
    }
```



**文件上传解析源码分析**

接着上文的doDispatch进行分析，调用checkMultipart进行文件上传解析。

DispatcherServlet#checkMultipart

```java
protected HttpServletRequest checkMultipart(HttpServletRequest request) throws MultipartException {
   // multipartResolver解析器不为空 && ContentType是以multipart/开头的
   if (this.multipartResolver != null && this.multipartResolver.isMultipart(request)) {
      // 请求类型是MultipartHttpServletRequest类型
      if (WebUtils.getNativeRequest(request, MultipartHttpServletRequest.class) != null) {
         if (request.getDispatcherType().equals(DispatcherType.REQUEST)) {
            logger.trace("Request already resolved to MultipartHttpServletRequest, e.g. by MultipartFilter");
         }
      }
      else if (hasMultipartException(request)) {
         logger.debug("Multipart resolution previously failed for current request - " +
               "skipping re-resolution for undisturbed error rendering");
      }
      else {
         try {
            return this.multipartResolver.resolveMultipart(request);
         }
         catch (MultipartException ex) {
            if (request.getAttribute(WebUtils.ERROR_EXCEPTION_ATTRIBUTE) != null) {
               logger.debug("Multipart resolution failed for error dispatch", ex);
               // Keep processing error dispatch with regular request handle below
            }
            else {
               throw ex;
            }
         }
      }
   }
   // If not returned before: return original request.
   return request;
}
```

StandardServletMultipartResolver#resolveMultipart

```java
@Override
public MultipartHttpServletRequest resolveMultipart(HttpServletRequest request) throws MultipartException {
   return new StandardMultipartHttpServletRequest(request, this.resolveLazily);
}
```

#StandardMultipartHttpServletRequest构造方法

```java
public StandardMultipartHttpServletRequest(HttpServletRequest request, boolean lazyParsing)
      throws MultipartException {
	 // 进行request赋值
   super(request);
   if (!lazyParsing) {
      parseRequest(request);
   }
}
```

StandardMultipartHttpServletRequest#parseRequest

```java
private void parseRequest(HttpServletRequest request) {
   try {
      // 调用servlet方法进行文件获取
      Collection<Part> parts = request.getParts();
      this.multipartParameterNames = new LinkedHashSet<>(parts.size());
      MultiValueMap<String, MultipartFile> files = new LinkedMultiValueMap<>(parts.size());
      for (Part part : parts) {
         // 获取文件头中的Content-Disposition属性
         String headerValue = part.getHeader(HttpHeaders.CONTENT_DISPOSITION);
         // 解析为ContentDisposition对象
         ContentDisposition disposition = ContentDisposition.parse(headerValue);
         // 获取文件名称
         String filename = disposition.getFilename();
         if (filename != null) {
            if (filename.startsWith("=?") && filename.endsWith("?=")) {
               filename = MimeDelegate.decode(filename);
            }
            files.add(part.getName(), new StandardMultipartFile(part, filename));
         }
         else {
            // 添加字段名称
            this.multipartParameterNames.add(part.getName());
         }
      }
      // 设置multipartFiles
      setMultipartFiles(files);
   }
   catch (Throwable ex) {
      handleParseFailure(ex);
   }
}
```



HandlerMapping处理

```java
@Nullable
protected HandlerExecutionChain getHandler(HttpServletRequest request) throws Exception {
   if (this.handlerMappings != null) {
      // handlerMappings含有三个HandlerMapping
      // BeanNameUrlHandlerMapping、RequestMappingHandlerMapping、RouterFunctionMapping
      for (HandlerMapping mapping : this.handlerMappings) {
         HandlerExecutionChain handler = mapping.getHandler(request);
         if (handler != null) {
            return handler;
         }
      }
   }
   return null;
}
```

> AbstractHandlerMapping继承关系如下
>
> ​    AbstractHandlerMapping(org.springframework.web.servlet.handler)
> ​      AbstractUrlHandlerMapping (org.springframework.web.servlet.handler)
> ​        AbstractDetectingUrlHandlerMapping (org.springframework.web.servlet.handler)
> ​          BeanNameUrlHandlerMapping (org.springframework.web.servlet.handler)
> ​        SimpleUrlHandlerMapping (org.springframework.web.servlet.handler)
> ​      AbstractHandlerMethodMapping (org.springframework.web.servlet.handler)
> ​        RequestMappingInfoHandlerMapping (org.springframework.web.servlet.mvc.method)
> ​          RequestMappingHandlerMapping (org.springframework.web.servlet.mvc.method.annotation)
> ​      RouterFunctionMapping (org.springframework.web.servlet.function.support)

AbstractHandlerMapping#getHandler

```java
@Override
@Nullable
public final HandlerExecutionChain getHandler(HttpServletRequest request) throws Exception {
   // 获取处理器
   Object handler = getHandlerInternal(request);
   // 获取默认处理器
   if (handler == null) {
      handler = getDefaultHandler();
   }
   if (handler == null) {
      return null;
   }
   // Bean name or resolved handler?
   if (handler instanceof String) {
      String handlerName = (String) handler;
      handler = obtainApplicationContext().getBean(handlerName);
   }

   HandlerExecutionChain executionChain = getHandlerExecutionChain(handler, request);

   if (logger.isTraceEnabled()) {
      logger.trace("Mapped to " + handler);
   }
   else if (logger.isDebugEnabled() && !request.getDispatcherType().equals(DispatcherType.ASYNC)) {
      logger.debug("Mapped to " + executionChain.getHandler());
   }

   if (hasCorsConfigurationSource(handler) || CorsUtils.isPreFlightRequest(request)) {
      CorsConfiguration config = (this.corsConfigurationSource != null ? this.corsConfigurationSource.getCorsConfiguration(request) : null);
      CorsConfiguration handlerConfig = getCorsConfiguration(handler, request);
      config = (config != null ? config.combine(handlerConfig) : handlerConfig);
      executionChain = getCorsHandlerExecutionChain(request, executionChain, config);
   }

   return executionChain;
}
```

AbstractUrlHandlerMapping#getHandlerInternal

```java
@Override
@Nullable
protected Object getHandlerInternal(HttpServletRequest request) throws Exception {
   // 获取匹配路径
   String lookupPath = getUrlPathHelper().getLookupPathForRequest(request);
   request.setAttribute(LOOKUP_PATH, lookupPath);
   // 
   Object handler = lookupHandler(lookupPath, request);
   if (handler == null) {
      // We need to care for the default handler directly, since we need to
      // expose the PATH_WITHIN_HANDLER_MAPPING_ATTRIBUTE for it as well.
      // 这里进行一次'/'的默认处理器构建
      Object rawHandler = null;
      if ("/".equals(lookupPath)) {
         rawHandler = getRootHandler();
      }
      if (rawHandler == null) {
         rawHandler = getDefaultHandler();
      }
      if (rawHandler != null) {
         // Bean name or resolved handler?
         if (rawHandler instanceof String) {
            String handlerName = (String) rawHandler;
            rawHandler = obtainApplicationContext().getBean(handlerName);
         }
         validateHandler(rawHandler, request);
         handler = buildPathExposingHandler(rawHandler, lookupPath, lookupPath, null);
      }
   }
   return handler;
}
```

> BeanNameUrlHandlerMapping调用父类的AbstractUrlHandlerMapping#getHandlerInternal

```java
public String getLookupPathForRequest(HttpServletRequest request) {
   // Always use full path within current servlet context?
   // 是否总是用全路径去匹配
   // 默认值为false
   if (this.alwaysUseFullPath) {
      return getPathWithinApplication(request);
   }
   // Else, use path within current servlet mapping if applicable
   String rest = getPathWithinServletMapping(request);
   if (!"".equals(rest)) {
      return rest;
   }
   else {
      return getPathWithinApplication(request);
   }
}
```

> alwaysUseFullPath = false的时候， 会移除servletPath的部分进行匹配

UrlPathHelper#getPathWithinServletMapping

```java
public String getPathWithinServletMapping(HttpServletRequest request) {
   // 获取uri中不包含contextPath的部分
   String pathWithinApp = getPathWithinApplication(request);
   // 获取servletPath
   String servletPath = getServletPath(request);
   // replace all "//" by "/"
   String sanitizedPathWithinApp = getSanitizedPath(pathWithinApp);
   String path;
	
   // If the app container sanitized the servletPath, check against the sanitized version
   /*
    * 若contextPath为"/test"
    * servletMappings为"/asd/*"
    * 请求为"http://localhost:8080/test/asd/abc"
    * 此时servletPath为"/asd"
    * 下面会进行截取
    */
   if (servletPath.contains(sanitizedPathWithinApp)) {
      path = getRemainingPath(sanitizedPathWithinApp, servletPath, false);
   }
   else {
      // 获得"/abc"
      path = getRemainingPath(pathWithinApp, servletPath, false);
   }

   if (path != null) {
      // Normal case: URI contains servlet path.
      return path;
   }
   else {
      // Special case: URI is different from servlet path.
      String pathInfo = request.getPathInfo();
      if (pathInfo != null) {
         // Use path info if available. Indicates index page within a servlet mapping?
         // e.g. with index page: URI="/", servletPath="/index.html"
         return pathInfo;
      }
      if (!this.urlDecode) {
         // No path info... (not mapped by prefix, nor by extension, nor "/*")
         // For the default servlet mapping (i.e. "/"), urlDecode=false can
         // cause issues since getServletPath() returns a decoded path.
         // If decoding pathWithinApp yields a match just use pathWithinApp.
         path = getRemainingPath(decodeInternal(request, pathWithinApp), servletPath, false);
         if (path != null) {
            return pathWithinApp;
         }
      }
      // Otherwise, use the full servlet path.
      return servletPath;
   }
}
```

UrlPathHelper#getPathWithinApplication

```java
public String getPathWithinApplication(HttpServletRequest request) {
    // 获取contextPath
		String contextPath = getContextPath(request);
    // 获取requestUri
		String requestUri = getRequestUri(request);
    // 获取requestUri中不包含contextPath的部分
    // contextPath -> /test  requestUri -> /test/abc
    // getRemainingPath(requestUri, contextPath, true); -> /abc
		String path = getRemainingPath(requestUri, contextPath, true);
		if (path != null) {
			// Normal case: URI contains context path.
			return (StringUtils.hasText(path) ? path : "/");
		}
		else {
			return requestUri;
		}
}
```

UrlPathHelper#getContextPath

```java
public String getContextPath(HttpServletRequest request) {
   // 获取contextPath
   String contextPath = (String) request.getAttribute(WebUtils.INCLUDE_CONTEXT_PATH_ATTRIBUTE);
   if (contextPath == null) {
      contextPath = request.getContextPath();
   }
   // contextPath为'/'
   if ("/".equals(contextPath)) {
      // Invalid case, but happens for includes on Jetty: silently adapt it.
      // 无效的情况，但发生在Jetty上的包含项：默默地适应它。
      contextPath = "";
   }
   return decodeRequestString(request, contextPath);
}
```

UrlPathHelper#decodeRequestString

```java
public String decodeRequestString(HttpServletRequest request, String source) {
   // 默认值为true
   if (this.urlDecode) {
      // 进行编码
      return decodeInternal(request, source);
   }
   return source;
}
```

UrlPathHelper#decodeInternal

```java
private String decodeInternal(HttpServletRequest request, String source) {
   String enc = determineEncoding(request);
   try {
      // 进行编码
      return UriUtils.decode(source, enc);
   }
   catch (UnsupportedCharsetException ex) {
      if (logger.isWarnEnabled()) {
         logger.warn("Could not decode request string [" + source + "] with encoding '" + enc +
               "': falling back to platform default encoding; exception message: " + ex.getMessage());
      }
      return URLDecoder.decode(source);
   }
}
```

UrlPathHelper#determineEncoding

```java
protected String determineEncoding(HttpServletRequest request) {
   // 从request中获取字符编码
   String enc = request.getCharacterEncoding();
   if (enc == null) {
      // 获取默认的编码"ISO-8859-1"
      enc = getDefaultEncoding();
   }
   return enc;
}
```

UrlPathHelper#getRequestUri

```java
public String getRequestUri(HttpServletRequest request) {
   // 获取uri
   String uri = (String) request.getAttribute(WebUtils.INCLUDE_REQUEST_URI_ATTRIBUTE);
   if (uri == null) {
      uri = request.getRequestURI();
   }
   // 编码并清理uri字符串
   return decodeAndCleanUriString(request, uri);
}
```

UrlPathHelper#decodeAndCleanUriString

```java
private String decodeAndCleanUriString(HttpServletRequest request, String uri) {
   // 移除
   uri = removeSemicolonContent(uri);
   // 进行编码
   uri = decodeRequestString(request, uri);
   // 替换所有"//"为"/"
   uri = getSanitizedPath(uri);
   return uri;
}
```

UrlPathHelper#decodeAndCleanUriString

```java
public String removeSemicolonContent(String requestUri) {
   // removeSemicolonContent默认为true
   // 移除所有';'后面的字符串 否则 移除";jsessionid="
   return (this.removeSemicolonContent ?
         removeSemicolonContentInternal(requestUri) : removeJsessionid(requestUri));
}
```

UrlPathHelper#removeSemicolonContentInternal

```java
/**
 * 移除所有';'后面的字符串
 * /ab;c;d -> /ab
 */
private String removeSemicolonContentInternal(String requestUri) {
   int semicolonIndex = requestUri.indexOf(';');
   while (semicolonIndex != -1) {
      int slashIndex = requestUri.indexOf('/', semicolonIndex);
      String start = requestUri.substring(0, semicolonIndex);
      requestUri = (slashIndex != -1) ? start + requestUri.substring(slashIndex) : start;
      semicolonIndex = requestUri.indexOf(';', semicolonIndex);
   }
   return requestUri;
}
```

UrlPathHelper#getRemainingPath

```java
/**
 * contextPath -> /test
 * requestUri -> /test/abc
 * getRemainingPath(requestUri, contextPath, true); -> /abc
 */
@Nullable
private String getRemainingPath(String requestUri, String mapping, boolean ignoreCase) {
   int index1 = 0;
   int index2 = 0;
   for (; (index1 < requestUri.length()) && (index2 < mapping.length()); index1++, index2++) {
      char c1 = requestUri.charAt(index1);
      char c2 = mapping.charAt(index2);
      if (c1 == ';') {
         index1 = requestUri.indexOf('/', index1);
         if (index1 == -1) {
            return null;
         }
         c1 = requestUri.charAt(index1);
      }
      if (c1 == c2 || (ignoreCase && (Character.toLowerCase(c1) == Character.toLowerCase(c2)))) {
         continue;
      }
      return null;
   }
   if (index2 != mapping.length()) {
      return null;
   }
   else if (index1 == requestUri.length()) {
      return "";
   }
   else if (requestUri.charAt(index1) == ';') {
      index1 = requestUri.indexOf('/', index1);
   }
   return (index1 != -1 ? requestUri.substring(index1) : "");
}
```

AbstractUrlHandlerMapping#lookupHandler

```java
@Nullable
protected Object lookupHandler(String urlPath, HttpServletRequest request) throws Exception {
   // Direct match?
   /*
    * handlerMap的值是如何设置的下文中会提到；
    * handlerMap中的属性是定义beanId的时候以'/'开头，例如@Controller("/abc")，
    * key则为"/abc", 若为单例，value为bean对象，否则为"/abc"
    */
   // 进行直接匹配
   Object handler = this.handlerMap.get(urlPath);
   if (handler != null) {
      // Bean name or resolved handler?
      if (handler instanceof String) {
         // 非单例bean此时就该获取bean实例
         String handlerName = (String) handler;
         handler = obtainApplicationContext().getBean(handlerName);
      }
      // 校验handler
      validateHandler(handler, request);
      return buildPathExposingHandler(handler, urlPath, urlPath, null);
   }

   // Pattern match?
   // 采用Ant风格进行正则匹配
   List<String> matchingPatterns = new ArrayList<>();
   for (String registeredPattern : this.handlerMap.keySet()) {
      if (getPathMatcher().match(registeredPattern, urlPath)) {
         // 能匹配上就添加到matchingPatterns
         matchingPatterns.add(registeredPattern);
      }
      else if (useTrailingSlashMatch()) {
         if (!registeredPattern.endsWith("/") && getPathMatcher().match(registeredPattern + "/", urlPath)) {
            matchingPatterns.add(registeredPattern + "/");
         }
      }
   }
	 // 获取匹配度最高的一个
   String bestMatch = null;
   Comparator<String> patternComparator = getPathMatcher().getPatternComparator(urlPath);
   if (!matchingPatterns.isEmpty()) {
      matchingPatterns.sort(patternComparator);
      if (logger.isTraceEnabled() && matchingPatterns.size() > 1) {
         logger.trace("Matching patterns " + matchingPatterns);
      }
      bestMatch = matchingPatterns.get(0);
   }
   if (bestMatch != null) {
      handler = this.handlerMap.get(bestMatch);
      if (handler == null) {
         if (bestMatch.endsWith("/")) {
            // 去除末尾的'/'
            handler = this.handlerMap.get(bestMatch.substring(0, bestMatch.length() - 1));
         }
         if (handler == null) {
            throw new IllegalStateException(
                  "Could not find handler for best pattern match [" + bestMatch + "]");
         }
      }
      // Bean name or resolved handler?
      if (handler instanceof String) {
         String handlerName = (String) handler;
         // 非单例子bean这里进行获取
         handler = obtainApplicationContext().getBean(handlerName);
      }
      validateHandler(handler, request);
      String pathWithinMapping = getPathMatcher().extractPathWithinPattern(bestMatch, urlPath);

      // There might be multiple 'best patterns', let's make sure we have the correct URI template variables
      // for all of them
      // 可能有多个“最佳模式”，请确保我们对所有这些模板都有正确的URI模板变量
      Map<String, String> uriTemplateVariables = new LinkedHashMap<>();
      for (String matchingPattern : matchingPatterns) {
         if (patternComparator.compare(bestMatch, matchingPattern) == 0) {
            Map<String, String> vars = getPathMatcher().extractUriTemplateVariables(matchingPattern, urlPath);
            Map<String, String> decodedVars = getUrlPathHelper().decodePathVariables(request, vars);
            uriTemplateVariables.putAll(decodedVars);
         }
      }
      if (logger.isTraceEnabled() && uriTemplateVariables.size() > 0) {
         logger.trace("URI variables " + uriTemplateVariables);
      }
      // 添加PathExposingHandlerInterceptor和UriTemplateVariablesHandlerInterceptor两个拦截器
      return buildPathExposingHandler(handler, bestMatch, pathWithinMapping, uriTemplateVariables);
   }

   // No handler found...
   return null;
}
```

> - 首先调用`lookupHandler`方法来获取`handler`。在`lookupHandler`方法中，先通过`URL`在`handlerMap`查找是否有合适的`handler`。
> - 如果没有获取到`handler`，遍历`handlerMap`利用正则匹配的方法，找到符合要求的`handlers`(有可能是多个)。
> - 正则匹配是采用`Ant`风格，将会通过排序筛选出一个匹配程度最高的`Handler`。
> - 最后调用`buildPathExposingHandler`方法构建一个`handler`,添加`PathExposingHandlerInterceptor`和`UriTemplateVariablesHandlerInterceptor`两个拦截器并返回。

BeanNameUrlHandlerMapping

```java
@Override
public final void setApplicationContext(@Nullable ApplicationContext context) throws BeansException {
   if (context == null && !isContextRequired()) {
      // Reset internal context state.
      this.applicationContext = null;
      this.messageSourceAccessor = null;
   }
   else if (this.applicationContext == null) {
      // Initialize with passed-in context.
      if (!requiredContextClass().isInstance(context)) {
         throw new ApplicationContextException(
               "Invalid application context: needs to be of type [" + requiredContextClass().getName() + "]");
      }
      this.applicationContext = context;
      this.messageSourceAccessor = new MessageSourceAccessor(context);
      initApplicationContext(context);
   }
   else {
      // Ignore reinitialization if same context passed in.
      if (this.applicationContext != context) {
         throw new ApplicationContextException(
               "Cannot reinitialize with different application context: current one is [" +
               this.applicationContext + "], passed-in one is [" + context + "]");
      }
   }
}
```

> BeanNameUrlHandlerMapping前面提到过，会被注册为bean，因为继承了ApplicationContextAware，所以会自动执行setApplicationContext方法（回顾之前的ioc流程）



```java
@Override
public void initApplicationContext() throws ApplicationContextException {
   super.initApplicationContext();
   detectHandlers();
}
```

AbstractDetectingUrlHandlerMapping#detectHandlers

```java
protected void detectHandlers() throws BeansException {
   ApplicationContext applicationContext = obtainApplicationContext();
   // 获取所有的bean
   String[] beanNames = (this.detectHandlersInAncestorContexts ?
         BeanFactoryUtils.beanNamesForTypeIncludingAncestors(applicationContext, Object.class) :
         applicationContext.getBeanNamesForType(Object.class));

   // Take any bean name that we can determine URLs for.
   // 遍历所有的bean
   for (String beanName : beanNames) {
      String[] urls = determineUrlsForHandler(beanName);
      if (!ObjectUtils.isEmpty(urls)) {
         // URL paths found: Let's consider it a handler.
         // key
         registerHandler(urls, beanName);
      }
   }

   if ((logger.isDebugEnabled() && !getHandlerMap().isEmpty()) || logger.isTraceEnabled()) {
      logger.debug("Detected " + getHandlerMap().size() + " mappings in " + formatMappingName());
   }
}
```

BeanNameUrlHandlerMapping#determineUrlsForHandler

```java
@Override
protected String[] determineUrlsForHandler(String beanName) {
   List<String> urls = new ArrayList<>();
   // bean名称以'/'开头
   if (beanName.startsWith("/")) {
      urls.add(beanName);
   }
   // 获取bean的相关别名，以'/'开头的添加到urls中并返回
   String[] aliases = obtainApplicationContext().getAliases(beanName);
   for (String alias : aliases) {
      if (alias.startsWith("/")) {
         urls.add(alias);
      }
   }
   return StringUtils.toStringArray(urls);
}
```

AbstractUrlHandlerMapping#registerHandler

```java
protected void registerHandler(String[] urlPaths, String beanName) throws BeansException, IllegalStateException {
   Assert.notNull(urlPaths, "URL path array must not be null");
   for (String urlPath : urlPaths) {
      registerHandler(urlPath, beanName);
   }
}
```

AbstractUrlHandlerMapping#registerHandler

```java
protected void registerHandler(String urlPath, Object handler) throws BeansException, IllegalStateException {
   Assert.notNull(urlPath, "URL path must not be null");
   Assert.notNull(handler, "Handler object must not be null");
   Object resolvedHandler = handler;

   // Eagerly resolve handler if referencing singleton via name.
   // this.lazyInitHandlers默认值为false
   if (!this.lazyInitHandlers && handler instanceof String) {
      String handlerName = (String) handler;
      ApplicationContext applicationContext = obtainApplicationContext();
      // 判断是否为该bean是否为单例
      if (applicationContext.isSingleton(handlerName)) {
         // 获取bean
         resolvedHandler = applicationContext.getBean(handlerName);
      }
   }
	 // 获取mappedHandler
   Object mappedHandler = this.handlerMap.get(urlPath);
   if (mappedHandler != null) {
      if (mappedHandler != resolvedHandler) {
         // mappedHandler不为空 && mappedHandler！= resolvedHandler（说明存在2个不同的'/${beanName}'）就会抛出异常
         throw new IllegalStateException(
               "Cannot map " + getHandlerDescription(handler) + " to URL path [" + urlPath +
               "]: There is already " + getHandlerDescription(mappedHandler) + " mapped.");
      }
   }
   else {
      if (urlPath.equals("/")) {
         // beanName为'/'设置rootHandler
         if (logger.isTraceEnabled()) {
            logger.trace("Root mapping to " + getHandlerDescription(handler));
         }
         setRootHandler(resolvedHandler);
      }
      else if (urlPath.equals("/*")) {
         if (logger.isTraceEnabled()) {
            logger.trace("Default mapping to " + getHandlerDescription(handler));
         }
         // beanName为'*'设置rootHandler
         setDefaultHandler(resolvedHandler);
      }
      else {
         // 正常设置
         this.handlerMap.put(urlPath, resolvedHandler);
         if (logger.isTraceEnabled()) {
            logger.trace("Mapped [" + urlPath + "] onto " + getHandlerDescription(handler));
         }
      }
   }
}
```

> key为以'/'开头的beanName， 单例时value为bean对象，非单例时value还是为字符串

AbstractHandlerMethodMapping#getHandlerInternal

```java
@Override
protected HandlerMethod getHandlerInternal(HttpServletRequest request) throws Exception {
   // 移除"org.springframework.web.servlet.HandlerMapping.producibleMediaTypes"的属性
   request.removeAttribute(PRODUCIBLE_MEDIA_TYPES_ATTRIBUTE);
   try {
      return super.getHandlerInternal(request);
   }
   finally {
      ProducesRequestCondition.clearMediaTypesAttribute(request);
   }
}
```

AbstractHandlerMethodMapping#getHandlerInternal

```java
@Override
protected HandlerMethod getHandlerInternal(HttpServletRequest request) throws Exception {
   // 获取匹配的路径
   String lookupPath = getUrlPathHelper().getLookupPathForRequest(request);
   // 设置"org.springframework.web.servlet.HandlerMapping.lookupPath"属性
   request.setAttribute(LOOKUP_PATH, lookupPath);
   // 获取读锁
   this.mappingRegistry.acquireReadLock();
   try {
      HandlerMethod handlerMethod = lookupHandlerMethod(lookupPath, request);
      return (handlerMethod != null ? handlerMethod.createWithResolvedBean() : null);
   }
   finally {
      this.mappingRegistry.releaseReadLock();
   }
}
```

AbstractHandlerMethodMapping#lookupHandlerMethod

```java
@Nullable
protected HandlerMethod lookupHandlerMethod(String lookupPath, HttpServletRequest request) throws Exception {
   List<Match> matches = new ArrayList<>();
   List<T> directPathMatches = this.mappingRegistry.getMappingsByUrl(lookupPath);
   if (directPathMatches != null) {
      addMatchingMappings(directPathMatches, matches, request);
   }
   if (matches.isEmpty()) {
      // No choice but to go through all mappings...
      addMatchingMappings(this.mappingRegistry.getMappings().keySet(), matches, request);
   }

   if (!matches.isEmpty()) {
      Match bestMatch = matches.get(0);
      if (matches.size() > 1) {
         Comparator<Match> comparator = new MatchComparator(getMappingComparator(request));
         matches.sort(comparator);
         bestMatch = matches.get(0);
         if (logger.isTraceEnabled()) {
            logger.trace(matches.size() + " matching mappings: " + matches);
         }
         if (CorsUtils.isPreFlightRequest(request)) {
            return PREFLIGHT_AMBIGUOUS_MATCH;
         }
         Match secondBestMatch = matches.get(1);
         if (comparator.compare(bestMatch, secondBestMatch) == 0) {
            Method m1 = bestMatch.handlerMethod.getMethod();
            Method m2 = secondBestMatch.handlerMethod.getMethod();
            String uri = request.getRequestURI();
            throw new IllegalStateException(
                  "Ambiguous handler methods mapped for '" + uri + "': {" + m1 + ", " + m2 + "}");
         }
      }
      request.setAttribute(BEST_MATCHING_HANDLER_ATTRIBUTE, bestMatch.handlerMethod);
      handleMatch(bestMatch.mapping, lookupPath, request);
      return bestMatch.handlerMethod;
   }
   else {
      return handleNoMatch(this.mappingRegistry.getMappings().keySet(), lookupPath, request);
   }
}
```