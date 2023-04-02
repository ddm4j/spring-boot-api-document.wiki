# spring-boot-api-document

spring-boot-api-document 是一个基本Springboot 开发的一个接口文档管理工具，清晰的向前端开发人员展示数据结构和数据标准，并具有后端数据校验功能。

# 技术要求
## 应用场景
1. **Springboot 项目，前后端分离项目**
2. **SpringCloud 项目，前后端分离项目**
3. **SpringCloudAlibaba 项目，前后端分离项目**

# 核心功能
 1. Api 接口文档管理
 2. 后端数据校验

## 环境需求
 1. **springboot** : 2.x
 2. **jdk**:1.8

## 相关依赖
```xml
<!-- 注：都是 springboot 相关，采用与 springboot 版本依赖即可。 -->
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-configuration-processor</artifactId>
</dependency>
	<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```
# 开始使用
## 1. 在 pom.xml 中添加，然后添加相关依赖
```xml
<dependency>
	<groupId>com.github.ddm4j</groupId>
	<artifactId>spring-boot-api-document</artifactId>
	<version>2.7.0</version>
</dependency>
```
## 2. 配置 api-document 配置，及配置详细
```yaml
api-document:
	# 接口文档配置
	document:
		enable: true
		# 必须指向 controller 的具体package路径
		path: com.xxx.xxx.controller
		name: 你的项目名称
		version: 你的项目版本
		describe: 你的项目描述
		# 接口文档配置配置，可选
		login:
			enable: true # 是否需要登录
			account: 登录账号
			password: 登录密码
		# 给接口文档统一加上 请求头，展示给前端，对于不需要展示的可以在对应的 controller 或 method 上使用 @ApiHeaderCancel，此处添加的 不会进行数据校验。
		header: # 可选
			token:  # 请求头参数名称
				describe: 请求头参数描述，可选
				required: 是否必须，true 或 false ，可选 默认 false
				type: 请求头参数 数据类型，可选
				regexp: 请求头参数，所采用的正则表达式，可选
				max: 最大，可选
				min: 最小，可选
			token2: # 添加第二个，多个时，可一直往下添加
				describe: 测试
				type: string
	# 配置@ApiResponseCode 注解通用配置
	response-code:
		# 默认字段
		field: code
		# 状态码列表，支持 * 号进行匹配，只能用于前面或后面，如：a*.*B 
		codes:
			- SUCCESS
			- ERROR
	# 数据校验配置
	check:
		enable: true  # 开启数据校验
		all: true # 是否全部校验，false 时，校验发现一个不通过，立即停止校验，true 时，会校验所有规则
		# 使用 java.util.Date ，做为接收参数并采用自定义正则校验时，对其使用的 格式化格式。可选
		date-format: yyyy-MM-dd HH:mm:ss # 可选， 默认： yyyy-MM-dd HH:mm:ss
		# 正则校验规则，该工具自带部分正则表达式，命名与自带相同时，则覆盖工具自带。
		regexps: # 可选
			key名称: 正则表达式，使用示例（@ApiParam中）： regexp="${key}"
			# 示例： key: type, 表达式： [0123]
			type: '[0123]'  # 只能是 0123，中的一个
		# 配置错误消息
		messages:  # 可选，使用示例（@ApiParam中）： message = "key" 或 message="${key}"
			key名称：
				required: 校验为空时的消息
				regexp: 正则校验不通过的消息
				min: 数据低过限制，不通过的消息
				max: 数据超过限制，不通过的消息
			default: #这个是自带的，重写可覆盖。
				required: 不能为空
				regexp: 非法数据
				min: 低于限制
				max: 超过限制
```
## 3. 配置静态资源
> 下面以实现  WebMvcConfigurer 为例
```javascript		
@Configuration
public class StaticConfig implements WebMvcConfigurer{
	// 静态资源放行
	public void addResourceHandlers(ResourceHandlerRegistry registry) {
		registry.addResourceHandler("/static/**").addResourceLocations("classpath:/static/");
		registry.addResourceHandler("/**").addResourceLocations("classpath:/META-INF/resources/");
	}
}
```
## 4. 设置不拦截请求
> 如果有开启拦截器等之类的接口拦截，请放行，下面以拦截器为例： /ddm4j/**
```javascript
@Configuration
public class StaticConfig implements WebMvcConfigurer{
	// 静态资源放行
	public void addResourceHandlers(ResourceHandlerRegistry registry) {
		registry.addResourceHandler("/static/**").addResourceLocations("classpath:/static/");
		registry.addResourceHandler("/**").addResourceLocations("classpath:/META-INF/resources/");
	}
	@Override
	public void addInterceptors(InterceptorRegistry registry) {
		// 自定义拦截器，添加拦截路径和排除拦截路径
		registry.addInterceptor(appInterceptor)// 添加拦截器
				.addPathPatterns("/**")// 添加拦截路径
				.excludePathPatterns("/ddm4j/**");// 不拦截
	}
}
```		
## 5. 添加接口
```java
@RestController // 必须有 @ResultControll 或 @ Controller , 才会处理
@RequestMapping("/test")
// controller 描述
@ApiController(value = "Controller名称", author = "作者", describe = "描述", version = "版本")
public class TestController {
	@RequestMapping("/testFile")
	// 接口描述
	@ApiMethod(value = "文件上传测试接口", author = "DDM", describe = "文件测试", version = "V1.0")
	// 上传参数校验及描述：会覆盖 bean 里面的 ApiField 注解
	@ApiParam(field = "fileName", required = true, name= "文件名")
	@ApiParam(field = "file2", required = true, name= "文件2")
	// 取请求头 token ,不在文档上显示
	@ApiHeaderCancel("test_header")
	// 返回值描述, 可选
	@ApiResponseParam(field="code",describe="状态码: 1000 代表成功",required=true)
        @ApiResponseParam(field="message",describe="错误消息",required=true)
	public ResultBase testFile(@ApiMark List<TestParam2> param, @ApiMark MultipartFile file2) {
		System.out.println("通过");
		return ResultUtil.getBase();
	}
}

```
### bean 示例
```java
// 返回值
public class ResultBase {
	@ApiField("我是code")
	private StatusCode code; // 状态码
	@ApiField("我是错误消息详情")
	private Object message; // 消息
	// 省略 getter setter
}
// 传参1
public class TestParam2 {
	@ApiField("我是 TestParam2 的 fileName")
	private String fileName;
	@ApiField("我是 param3")
	private TestParam3 param3;
	// 省略 getter setter
}
// 传参 嵌套的 bean
public class TestParam3 {
	@ApiField("我是 TestParam3 的 name")
	private String name;
}
```
## 6. 配置校验处理： 实现 ApiParamCheckFailHandler
```java
@Component
@Configuration
public class ApiParamCheckFallHandler implements ApiParamCheckFailHandler {

    /**
     * 处理接口校验失败方法
     * @param infoList 异常信息
     * @return null 表示忽略，继续向下执行，反之为拦截，不执行
     */
    public Object checkApiParamFail(List<ApiCheckInfo> infoList) {
        ResultBase base = new ResultBase();
        ResultCode code;
        switch (infoList.get(0).getError()) {
            case EMPTY:
                code = ResultCode.PARAM_NULL;
                break;
            case REGEXP:
                code = ResultCode.PARAM_ERROR;
                break;
            case MIN:
                code = ResultCode.PARAM_ERROR;
                break;
            case MAX:
                code = ResultCode.PARAM_ERROR;
                break;
            default:
                code = ResultCode.PARAM_ERROR;
                break;
        }
        base.setCode(code);
        String name = infoList.get(0).getName();
        if (StringUtil.isEmpty(name)) {
            name = "参数[" + infoList.get(0).getField() + "]";
        }

        base.setMessage("参数校验制作通过 handler 处理："+ name + infoList.get(0).getMessage());

        return base;
    }
}
```

```java
//  校验异常详情 bean 说明
// 	ApiCheckInfo 详细说明 ==========================
public class ApiCheckInfo {
	private String message; // 错误消息，来配置错误信息或自带错误消息
	private String field;// 校验不通过的字段
	private String name;// 字段名称
	private ApiCheckError error;// 错误类型
        private ApiParam apiParam;// 校验出错的注解，可以直接获取出错的配置
	// getter setter ...
}
// ApiCheckError 枚举 ==========================
public enum ApiCheckError {
	/*
	 * 系统错误，数据为空，正则校验，低于限制，超过限制
	 */
	ERROR,EMPTY,REGEXP,MIN,MAX;
}
```
## 7.使用
```
7.1 启动项目
	直接启动项目
7.2 打开接口文档
	浏览器： http://localhost:项目端口号/配置的前缀（不配置，可忽略）/ddm4j/document.html
7.3 校验测试
	使用接口测试工具进行测试：推荐 postman
```
# 接口文档页面说明
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200703214057980.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM3NjkyOTg5,size_16,color_FFFFFF,t_70)


**页面说明：**
```javascript
1. 项目名称：来自配置文件， api-document.document.name
2. 项目版本和描述：来自配置文件，api-document.document.version 和 api-document.document.describe
3. 接口搜索框：可直接搜索路径或名称
4. 接口列表：父为 controller, 展开为 具体接口列表。
5. Controller 描述：来自 Controller 上的 @ApiController 注解。
6. 接口详情：包括访问路径，接口描述，描述来自 接口上的 @ApiMethod 注解。
7. 接口需要的请求头数据：来自配置文件配置的统一请求头和接口上的参数（添加了 @RequestHeader 注解的参数）。
8. 数据类型：form-data 表单上传，json 代表要用 json 上传（添加了 @RequestBody 注解）。
9. 请求参数详情：最多嵌套4层，超出不显示，数据来自bean 里面的 @ApiField 和 接口上的 @ApiParam(....) 注解，优先 @ApiParam。
10.返回数据结构类型：Array,Object,Array<Object>
11.返回数据详情： 最多嵌套4层，超出不显示，数据来自bean 里面的 @ApiField 和 接口上的 @ApiResponse 注解,优先 @ApiResopnse。
```
# 注解列表与使用说明
```javascript
1. Controller 类上注解
	1.1. @ApiController ：Controller 描述
		value/name: 名称
		author: 作者
		describe: 描述
		version: 版本
	1.2. @ApiHeaderCancel ：该 Controller 下的接口，都不显示配置文件上的 请求头配置。
		value:  String 数组，为空代表隐藏所有，放对就的 请求头 key，则只隐藏对应的 请求头。
        1.3. @ApiResonseCode : 控制整个Controller 下的所有接口返回的状态码,也支持放在接口上。
                field：状态码的字段，为空时，使用配置文件中的默认字段
                codes: 用于标识状态码，会加入配置中文件中的 codes，为空时，则只有配置文件中的 codes，支持 * 号进行匹配，只能用于前面或后面，如：a*或*B;示例说明使用英文:隔开，如：SUCCESS:操作成功
                cancel：用于排除配置文件中配置的 codes,支持 * 号进行匹配，只能用于前面或后面，如：a*或*B 
                hide: 控制 codes 标识的这些，是隐藏还是只显示这些。
2. bean 里面字段的注解：
	2.1 @ApiField ：描述该字段
		value/name: 描述
		hide: 是否隐藏该字段，不展示，可选，默认 false;
        2.2 @ApiEnum : 用于描述Enum类型字段
                show: 用于显示到文档上的实际字段名
                describe：用于显示文档上的示例说明的实际字段名
3. 接口上注解
	3.1 @ApiMethod ：接口描述，可选
		value/name ：接口名称
		describe ：接口描述
		author ： 作者
		version ：接口版本
	3.2 @ApiParam ：传参描述和校验规则，需要校验时，必须。
		field ：字段名，必须，多层嵌套时，用 . 分割
		required ：是否必须上传，可选，默认为 false。
		regexp ：正则校验，可选，为空时，不进行正则校验，可以直接写正则表达式，使用配置文件中配置的表达式或自带的，使用 ${key}。
		min ：最低限制，可选，Number 数据类型时，校验值，String 类型时，校验长度。
		max ：最大限制，可选，Number 数据类型时，校验值，String 类型时，校验长度。
		name：字段名称，可选，与 @ApiField 冲突时，文档显示，@ApiParam 的描述。
		message ：错误消息选择，可选，默认 default，使用配置文件上配置的错误消息，可直接输入 key 或 ${key}。
		注：非基本数据类型，不支持 min,max,regexp 校验，只支持 required 校验，date 类型支持 regexp 校验。
	3.3 @ApiParamIgnore ：批量隐藏传参，不显示到文档，可选
		value:  String 数组，设置需要隐藏参数，多层嵌套，使用英文 . 连接，支持 * 号进行匹配，只能用于前面或后面，如：a*.*B 
		3.3.1 不设置值：隐藏所有参数，只保留被 @ApiParam 标识的参数。
		3.3.2 设置值：只隐藏被设置的参数。
	3.4 @ApiResponse ：返回值描述，可选
		field : 字段名，必须。
		required ：是否是必须返回，默认 false
		describe ：描述，可选
	3.5 @ApiResonseIgnore ：批量隐藏返回值，不显示到文档，可选
		value:  String 数组，设置需要隐藏返回值字段，支持 * 号进行匹配，只能用于前面或后面，如：a*.*B 
        3.6 @ApiResonseCode : 控制接口返回的状态码,也支持放在 Controller 上。
                field：状态码的字段，为空时，使用配置文件中的默认字段
                codes: 用于标识状态码，会加入配置中文件中的 codes，为空时，则只有配置文件中的 codes，支持 * 号进行匹配，只能用于前面或后面，如：a*或*B;示例说明使用英文:隔开，如：SUCCESS:操作成功
                cancel：用于排除配置文件中配置的 codes,支持 * 号进行匹配，只能用于前面或后面，如：a*或*B 
                hide: 控制 codes 标识的这些，是隐藏还是只显示这些。
4. 通用注解
	4.1 ApiIgnore ：忽略扫描配置，可选
		4.1.1 放在Controller上，忽略该Controller，不显示到文档上，但校验正常。
		4.1.2 放在接口上，忽略该接口，不显示到文档上，但校验正常。
		4.1.3 放在接口的参数上，忽略该参数，不显示到文档上，且不进行校验。
		4.1.4 放在bean的字段上，忽略该字段，不显示到文档上，与 @ApiField 注解，设置 hide 为 true 的效果一样，不显示校验。
```
# bean 支持说明
```java
注： MyBean 指的是自已定义的 bean。
1. 集合支持
	List<String>
	List<MyBean>
	Set<MyBean>
	注: 不支持 Map 类型
2. 数组支持
	String[]
	MyBean[]
3. 泛型支持
	public class MyBean<T>{
		private T t1;
		private T[] tArray;
		private List<T> listT;
		private Set<T> setT;
		private MyBean2<MyBean3> bean2AndBean3;// 内嵌泛型
		// 省略 getter setter
	}
	public class MyBean2<T>{
		private String bean2Name;
		private T myT;
		// 省略 getter setter
	}
	public class MyBean3{
		private String bean3Name;
		// 省略 getter setter
	}
	//使用示例：返回值 为泛型，传参使用泛型（小提示：如止复杂，传参 请在加 @RequestBody 注解，采用 json 传参）
	@ApiParams({ .... })
	public MyBean<MyBean3> testMethod(@RequestBody @ApiMark MyBean<MyBean2<MyBean3>> param){
		// ...
	}
	//注： 使用泛型时，必须指定类型，不能为空或Object，不能使用 Map，JSONObject。
4. date 类型数据支持
	注：不推荐使用 Date 类型接收日期数据，推荐使用 String 类型接收。
	使用正则校验时，会先格式化为 String 才校验，需要注意以下事项
	> 采用自带正则时，会自动采用 对应的格式化，
		${date} ：日期，格式： yyyy-MM-dd
		${date_M}  ：年月，格式： yyyy-MM
		${date_Md} ：月日，格式： MM-dd
		${time} ：时间，格式： HH:mm:ss
		${time_Hm} ：时分，格式： HH:mm
		${time_ms} ：分秒，格式： mm:ss
		${dateTime} ：日期时间，格式： yyyy-MM-dd HH:mm:ss
		${dateTime_H} ：日期+时，格式： yyyy-MM-dd HH
		${dateTime_Hm} ：日期+时分，格式： yyyy-MM-dd HH:mm
	> 采用自定义正则时，会采用配置文件格式：api-document.check.date-format
		默认为，日期时间格式： yyyy-MM-dd HH:mm:ss
5. Enum 支持说明
       在 enum 中添加属性字段，则必须添加对就的 getter 方法，否则无法扫描,增加的属性字段，会显示到 示例说明吧，可使用 @ApiEnum 来精确控制显示对应的数据。
       示：
          pbulic enum TestEnum{
             SUCCESS(1000,"操作成功"),FINAL(1001,"操作失败"),ERROR(1002,"系统异常");
             private int value;// 值
             private String desc;// 描述
             // 构造方法
             private TestEnum(int value,String desc){
                this.value = value;
                this.desc = desc;
             }
             // getter 方法，必须，否不能扫描。
             public int getValue(){return value;}
             public String getDesc(){return desc;}
          }
```
# 请求头设置与说明
## 配置文件上设置
 在配置文件上设置： api-document.document.header
 ```
 header:
      请求头参数名:
        describe: 参数描述
        max: 参数最大值
        min: 参数最小值
        type: 数据类型
        required: 是否必填，默认 false
        regexp: 采用的正则表达试
 ```
> 注：此处配置的，不支持校验，可以自己使用 拦截器，过虑器等方式实现
## 接口上添加 @RequestHeader 注解
```java
@ApiParam(field = "token", required = true, regexp = "[ABC]{3}", describe = "token1")
@ApiParam(field = "myToken", required = true, regexp = "[123]{3}", describe = "token2")
public ResultBase test2(@RequestHeader String token, @RequestHeader("myToken") String token2) {}
```
@ReuestHeader 说明：不设置值，则使用的参数名,用于获取请求头上值。
```
  注：这里添加的可以通过添加 @ApiParam 进行校验，如果设置@ReuestHeader 设置了值，则必须使用 设置了的值。
      在2.2.2 及以下版本中，不支持在 @ReuestHeader 设置值，否则无法校验，以在 2.2.3 版本中修复。
```
## 冲突说明
```
 冲突时，采用接口上的请求头。
 隐藏忽略时，只能忽略配置上的配置的请求头。
```
# 自带正则校验
```
 注：使用时 ${正则名称} ，配置相同名称的正则时，可覆盖。
 电子邮件
 email : ^\\w+([-+.]\\w+)*@\\w+([-.]\\w+)*\\.\\w+([-.]\\w+)*$
 大陆手机号
 phone ：^(13[0-9]|17[0-9]|14[5|7]|15[0|1|2|3|5|6|7|8|9]|18[0|1|2|3|5|6|7|8|9])\\d{8}$
 固定电话
 telephone ：^(\\(\\d{3,4}-)|\\d{3.4}-)?\\d{7,8}$
 日期类型：
  date ：日期，格式： yyyy-MM-dd，正则：^[0-9]{4}-(0?[0-9]|1[0-2])-(0?[0-9]|[12][0-9]|3[01])$
  date_M  ：年月，格式： yyyy-MM，正则：^[0-9]{4}-(0?[0-9]|1[0-2])$
  date_Md ：月日，格式： MM-dd，正则：^(0?[0-9]|1[0-2])-(0?[0-9]|[12][0-9]|3[01])$
  time ：时间，格式： HH:mm:ss，正则：^(0?[0-9]|1[0-9]|2[0-3]):(0?[0-9]|[1-5][0-9]):(0?[0-9]|[1-5][0-9])$
  time_Hm ：时分，格式： HH:mm，正则：^(0?[0-9]|1[0-9]|2[0-3]):(0?[0-9]|[1-5][0-9])$
  time_ms ：分秒，格式： mm:ss，正则：^(0?[0-9]|[1-5][0-9]):(0?[0-9]|[1-5][0-9])$
  dateTime ：日期时间，格式： yyyy-MM-dd HH:mm:ss，正则：^[0-9]{4}-(0?[0-9]|1[0-2])-(0?[0-9]|[12][0-9]|3[01]) (0?[0-9]|1[0-9]|2[0-3]):(0?[0-9]|[1-5][0-9]):(0?[0-9]|[1-5][0-9])$
  dateTime_H ：日期+时，格式： yyyy-MM-dd HH，正则：^[0-9]{4}-(0?[0-9]|1[0-2])-(0?[0-9]|[12][0-9]|3[01]) (0?[0-9]|1[0-9]|2[0-3]):(0?[0-9]|[1-5][0-9])$
  dateTime_Hm ：日期+时分，格式： yyyy-MM-dd HH:mm，正则：^[0-9]{4}-(0?[0-9]|1[0-2])-(0?[0-9]|[12][0-9]|3[01]) (0?[0-9]|[1-5][0-9])$
```
