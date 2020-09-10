# RequestMappingHandlerMapping

RequestMappingHandlerMapping继承了InitializingBean，所以在初始化之前会调用afterPropertiesSet

RequestMappingHandlerMapping#afterPropertiesSet

```java
@Override
@SuppressWarnings("deprecation")
public void afterPropertiesSet() {
   // 设置一些config属性
   this.config = new RequestMappingInfo.BuilderConfiguration();
   this.config.setUrlPathHelper(getUrlPathHelper());
   this.config.setPathMatcher(getPathMatcher());
   this.config.setSuffixPatternMatch(useSuffixPatternMatch());
   this.config.setTrailingSlashMatch(useTrailingSlashMatch());
   this.config.setRegisteredSuffixPatternMatch(useRegisteredSuffixPatternMatch());
   this.config.setContentNegotiationManager(getContentNegotiationManager());

   super.afterPropertiesSet();
}
```

AbstractHandlerMethodMapping#afterPropertiesSet

```java
@Override
public void afterPropertiesSet() {
   initHandlerMethods();
}
```

AbstractHandlerMethodMapping#initHandlerMethods

```java
protected void initHandlerMethods() {
   // 获取所有的bean
   for (String beanName : getCandidateBeanNames()) {
      if (!beanName.startsWith(SCOPED_TARGET_NAME_PREFIX)) {
         // 非"scopedTarget."开头进行处理
         processCandidateBean(beanName);
      }
   }
   //
   handlerMethodsInitialized(getHandlerMethods());
}
```

AbstractHandlerMethodMapping#processCandidateBean

```java
protected void processCandidateBean(String beanName) {
   Class<?> beanType = null;
   try {
      // 获取该类型
      beanType = obtainApplicationContext().getType(beanName);
   }
   catch (Throwable ex) {
      // An unresolvable bean type, probably from a lazy bean - let's ignore it.
      if (logger.isTraceEnabled()) {
         logger.trace("Could not resolve type for bean '" + beanName + "'", ex);
      }
   }
   // 该类上拥有@Controller或@RequestMapping注解
   if (beanType != null && isHandler(beanType)) {
      detectHandlerMethods(beanName);
   }
}
```

AbstractHandlerMethodMapping#detectHandlerMethods

```java
protected void detectHandlerMethods(Object handler) {
   // handler为String类型就去applicationContext中通过名称去取handlerType
   Class<?> handlerType = (handler instanceof String ?
         obtainApplicationContext().getType((String) handler) : handler.getClass());
	
   if (handlerType != null) {
      // 返回给定类的用户定义类：通常只是给定类，但对于CGLIB生成的子类，则返回原始类
      Class<?> userType = ClassUtils.getUserClass(handlerType);
      // 遍历所有方法（包括父类）
      Map<Method, T> methods = MethodIntrospector.selectMethods(userType,
            (MethodIntrospector.MetadataLookup<T>) method -> {
               try {
                  return getMappingForMethod(method, userType);
               }
               catch (Throwable ex) {
                  throw new IllegalStateException("Invalid mapping on handler class [" +
                        userType.getName() + "]: " + method, ex);
               }
            });
      if (logger.isTraceEnabled()) {
         logger.trace(formatMappings(userType, methods));
      }
      methods.forEach((method, mapping) -> {
         Method invocableMethod = AopUtils.selectInvocableMethod(method, userType);
         registerHandlerMethod(handler, invocableMethod, mapping);
      });
   }
}
```

RequestMappingHandlerMapping#getMappingForMethod

```java
@Override
@Nullable
protected RequestMappingInfo getMappingForMethod(Method method, Class<?> handlerType) {
   // 先用method构建一个RequestMappingInfo对象
   RequestMappingInfo info = createRequestMappingInfo(method);
   if (info != null) {
      // 用handlerType类构建一个RequestMappingInfo对象
      RequestMappingInfo typeInfo = createRequestMappingInfo(handlerType);
      if (typeInfo != null) {
         // 进行合并
         info = typeInfo.combine(info);
      }
      String prefix = getPathPrefix(handlerType);
      if (prefix != null) {
         info = RequestMappingInfo.paths(prefix).options(this.config).build().combine(info);
      }
   }
   return info;
}
```

RequestMappingHandlerMapping#createRequestMappingInfo

```java
@Nullable
private RequestMappingInfo createRequestMappingInfo(AnnotatedElement element) {
   // 获取方法上的RequestMapping，包括继承于@RequestMapping的注解也能获取到
   RequestMapping requestMapping = AnnotatedElementUtils.findMergedAnnotation(element, RequestMapping.class);
   // element此时为Method，所以此时condition=null
   RequestCondition<?> condition = (element instanceof Class ?
         getCustomTypeCondition((Class<?>) element) : getCustomMethodCondition((Method) element));
   //
   return (requestMapping != null ? createRequestMappingInfo(requestMapping, condition) : null);
}
```

RequestMappingHandlerMapping#createRequestMappingInfo

```java
protected RequestMappingInfo createRequestMappingInfo(
      RequestMapping requestMapping, @Nullable RequestCondition<?> customCondition) {
	 // 获取requestMapping属性到RequestMappingInfo.Builder对象中
   RequestMappingInfo.Builder builder = RequestMappingInfo
         .paths(resolveEmbeddedValuesInPatterns(requestMapping.path()))
         .methods(requestMapping.method())
         .params(requestMapping.params())
         .headers(requestMapping.headers())
         .consumes(requestMapping.consumes())
         .produces(requestMapping.produces())
         .mappingName(requestMapping.name());
   if (customCondition != null) {
      builder.customCondition(customCondition);
   }
   // 并创建一个RequestMappingInfo对象
   return builder.options(this.config).build();
}
```

RequestMappingHandlerMapping#resolveEmbeddedValuesInPatterns

```java
protected String[] resolveEmbeddedValuesInPatterns(String[] patterns) {
   if (this.embeddedValueResolver == null) {
      return patterns;
   }
   else {
      String[] resolvedPatterns = new String[patterns.length];
      for (int i = 0; i < patterns.length; i++) {
         // 调用EmbeddedValueResolver进行解析字符串
         resolvedPatterns[i] = this.embeddedValueResolver.resolveStringValue(patterns[i]);
      }
      return resolvedPatterns;
   }
}
```

RequestMappingInfo.DefaultBuilder#build

```java
@Override
@SuppressWarnings("deprecation")
public RequestMappingInfo build() {

   PatternsRequestCondition patternsCondition = ObjectUtils.isEmpty(this.paths) ? null :
         new PatternsRequestCondition(
               this.paths, this.options.getUrlPathHelper(), this.options.getPathMatcher(),
               this.options.useSuffixPatternMatch(), this.options.useTrailingSlashMatch(),
               this.options.getFileExtensions());

   ContentNegotiationManager manager = this.options.getContentNegotiationManager();
	 // 构造RequestMappingInfo对象
   return new RequestMappingInfo(this.mappingName, patternsCondition,
         ObjectUtils.isEmpty(this.methods) ?
               null : new RequestMethodsRequestCondition(this.methods),
         ObjectUtils.isEmpty(this.params) ?
               null : new ParamsRequestCondition(this.params),
         ObjectUtils.isEmpty(this.headers) ?
               null : new HeadersRequestCondition(this.headers),
         ObjectUtils.isEmpty(this.consumes) && !this.hasContentType ?
               null : new ConsumesRequestCondition(this.consumes, this.headers),
         ObjectUtils.isEmpty(this.produces) && !this.hasAccept ?
               null : new ProducesRequestCondition(this.produces, this.headers, manager),
         this.customCondition);
}
```

```java
@Override
public RequestMappingInfo combine(RequestMappingInfo other) {
   // 合并名称this.name + # + other.name
   String name = combineNames(other);
   // ??
   PatternsRequestCondition patterns = this.patternsCondition.combine(other.patternsCondition);
   // set.addAll(other.methodsCondition.methods);
   RequestMethodsRequestCondition methods = this.methodsCondition.combine(other.methodsCondition);
   // set.addAll(other.paramsCondition.expressions);
   ParamsRequestCondition params = this.paramsCondition.combine(other.paramsCondition);
   // set.addAll(other.headersCondition.expressions);
   HeadersRequestCondition headers = this.headersCondition.combine(other.headersCondition);
   // (!other.expressions.isEmpty() ? other : this);
   ConsumesRequestCondition consumes = this.consumesCondition.combine(other.consumesCondition);
   // (!other.expressions.isEmpty() ? other : this);
   ProducesRequestCondition produces = this.producesCondition.combine(other.producesCondition);
   // ???
   RequestConditionHolder custom = this.customConditionHolder.combine(other.customConditionHolder);
	 // 合并之后创建一个新的对象
   return new RequestMappingInfo(name, patterns,
         methods, params, headers, consumes, produces, custom.getCondition());
}
```