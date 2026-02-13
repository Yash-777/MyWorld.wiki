#### Servlets


> `Servlet Container → Spring Container`

<table>
  <tr>
    <th>Servlet Container<br/><code>package javax.servlet;</code></th>
    <th>Spring Container<br/><code>package org.springframework.web.servlet;</code></th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
/* A servlet is a small Java program that runs within a Web server. Servlets
 * receive and respond to requests from Web clients, usually across HTTP, the
 * HyperText Transfer Protocol.
 *
 * This interface defines methods to initialize a servlet, to service requests,
 * and to remove a servlet from the server. These are known as life-cycle */
public interface Servlet {
<br/>
    /* Called by the servlet container to indicate to a servlet that the servlet
     * is being placed into service. */
    public void init(ServletConfig config) throws ServletException;
    public ServletConfig getServletConfig();
<br/>
    /* Called by the servlet container to allow the servlet to respond to a request. */
    public void service(ServletRequest req, ServletResponse res)
            throws ServletException, IOException;
<br/>         
    public String getServletInfo();
    public void destroy();
}
/**
 * A servlet configuration object used by a servlet container to pass
 * information to a servlet during initialization.
 */
public interface ServletConfig {
    public String getServletName();
    public ServletContext getServletContext();
    public String getInitParameter(String name);
    public Enumeration<String> getInitParameterNames();
}
<br/>
public abstract class GenericServlet implements Servlet, ServletConfig,
        java.io.Serializable { }
      </pre>
<code>package javax.servlet.http;</code>
      <pre lang="java">
public abstract class HttpServlet extends GenericServlet {
   // Called by the server (via the service method) toallow a servlet to handle a GET request. 
   protected void doGet(HttpServletRequest req, HttpServletResponse resp) 
      throws ServletException, IOException {
        String msg = lStrings.getString("http.method_get_not_supported");
        sendMethodNotAllowed(req, resp, msg);
    }
   //...
}
      </pre>
    </td>
    <td>
      <pre lang="java">
@SuppressWarnings("serial")
public abstract class HttpServletBean 
   extends HttpServlet implements EnvironmentCapable, EnvironmentAware {
<br/>
   /** Logger available to subclasses. */
   protected final Log logger = LogFactory.getLog(getClass());
}
<br/>
@SuppressWarnings("serial")
public abstract class FrameworkServlet 
   extends HttpServletBean implements ApplicationContextAware { }
<br/>
@SuppressWarnings("serial")
public class DispatcherServlet extends FrameworkServlet { }
      </pre>
    </td>
  </tr>
</table>



#### Java Filters
Filters are part of the Servlet container. They intercept the request before it reaches the Controller and the response before it goes back to the client.

<table>
  <tr>
    <th><code>Request Flow: Servlet Container → Spring Container</code></th>
    <th>Filter Chain<code>package org.springframework.web.servlet;</code></th>
  </tr>


  <tr>
   <td>
   <pre lang = "css">
HTTP Request: GET /api/test
         │
         ▼
┌─────────────────────── SERVLET CONTAINER ─────────────────────────────────────────┐
|    ┌────────────────────────────────────┐                                         |
|    │   Servlet Container (Tomcat)       │                                         |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐                                         |
|    │   Filter Chain Starts              │                                         |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐                                         |
|    │   CorsFilter.doFilter()            │  ← Can modify request/response          |
|    │   - Set CORS headers               │  ← Can block request                    |
|    │   - chain.doFilter()               │  ← Can log                              |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐ ┌────────────────────────────────────┐  |
|    │   AuthenticationFilter.doFilter()  │ │   LoggingFilter.doFilter()         │  |
|    │   - Validate JWT token             │ │   - Log request details            │  |
|    │   - Set SecurityContext            │ │   - chain.doFilter()               │  |
|    │   - chain.doFilter()               │ └────────────────────────────────────┘  |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ╔════════════════════════════════════╗                                         |
|    ║   DispatcherServlet                ║  ← ENTRY TO SPRING MVC                  |
|    ║   (Spring's Front Controller)      ║                                         |
|    ╚════════════════════════════════════╝                                         |
└───────────────────────────────────────────────────────────────────────────────────┘
                               ↓
┌─────────────────────── SPRING CONTAINER ──────────────────────────────────────────┐
|    ┌────────────────────────────────────┐                                         |
|    │   Handler Mapping                  │                                         |
|    │   - Find @Controller method        │                                         |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐                                         |
|    │   Interceptor.preHandle()          │  ← Spring-level interception            |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐                                         |
|    │   @RestController Method           │                                         |
|    │   public String test() {...}       │                                         |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐                                         |
|    │   Interceptor.postHandle()         │                                         |
|    └────────────────────────────────────┘                                         |
|         ↓                                                                         |
|    ┌────────────────────────────────────┐                                         |
|    │   Response Rendering               │                                         |
|    └────────────────────────────────────┘                                         |
└───────────────────────────────────────────────────────────────────────────────────┘
         ↓
    ╔════════════════════════════════════╗
    ║   Back through Filter Chain        ║
    ║   (in reverse order)               ║
    ╚════════════════════════════════════╝
         │
         ▼
    HTTP Response to Client
   </pre>
   </td>
   <td>
package javax.servlet;
<pre lang="java">
 /** A filter is an object that performs filtering tasks on either the request to a resource (a servlet or static
 * content), or on the response from a resource, or both.
 * 
 * Filters perform filtering in the <code>doFilter</code> method. Every Filter has access to a FilterConfig object from
 * which it can obtain its initialization parameters, a reference to the ServletContext which it can use, for example,
 * to load resources needed for filtering tasks.
 *
 * Examples that have been identified for this design are
 * 1) Authentication Filters 
 * 2) Logging and Auditing Filters 
 * 3) Image conversion Filters 
 * 4) Data compression Filters 
 * 5) Encryption Filters 
 * 6) Tokenizing Filters 
 * 7) Filters that trigger resource access events 
 * 8) XSL/T filters 
 * 9) Mime-type chain Filter
 * 
 * @since Servlet 2.3  */
public interface Filter {
   // Called once when filter is initialized
   default void init(FilterConfig filterConfig) throws ServletException {
   }
<br/>
   // Called for every request
   void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
         throws IOException, ServletException;
<br/>
   // Called once when filter is destroyed
   default void destroy() {
   }
}
</pre>
<br/>
<pre lang="java">
/** A filter configuration object used by a servlet container to pass information to a filter during initialization.
 * @since Servlet 2.3 */
public interface FilterConfig {
    String getFilterName();
    ServletContext getServletContext();
    String getInitParameter(String name);
    Enumeration<String> getInitParameterNames();
}
</pre>
<br/>
package org.springframework.web.filter;
<pre lang="java">
public abstract class GenericFilterBean implements Filter, BeanNameAware, EnvironmentAware,
      EnvironmentCapable, ServletContextAware, InitializingBean, DisposableBean {
<br/>
}
public abstract class OncePerRequestFilter extends GenericFilterBean {
   @Override
   public final void doFilter(ServletRequest request, ServletResponse response, FilterChain filterChain)
         throws ServletException, IOException {
<br/>
      if (!(request instanceof HttpServletRequest) || !(response instanceof HttpServletResponse)) {
         throw new ServletException("OncePerRequestFilter just supports HTTP requests");
      }
      HttpServletRequest httpRequest = (HttpServletRequest) request;
      HttpServletResponse httpResponse = (HttpServletResponse) response;
<br/>
      //...
   }
   // ...
}
</pre>
   </td>
  </tr>
</table>

---

<table>
  <tr>
    <th>Filter (Interface) - @since Servlet 2.3<br/>FilterConfig (Interface): FilterRegistrationBean (RECOMMENDED) - @since Servlet 2.3<br/>@interface WebFilter - @since Servlet 3.0 [<code>WARNING: @Autowired may not work reliably!</code>]</th>
    <th>OncePerRequestFilter (Abstract Class)</th>
  </tr>

  <tr>
    <td>
<b>Filter (Interface)</b>: The base Servlet API interface that all filters must implement.
<table>
  <tr>
    <th>Pros:</th>
    <th>Cons:</th>
  </tr>

  <tr>
    <td>
<ul>
<li>✅ Automatic Spring bean registration
<li>✅ Dependency injection works
<li>✅ No need for @ServletComponentScan
</ul>
    </td>
    <td>
      <pre lang="java">
<ul>
<li>❌ Applies to ALL URLs (/*) by default
<li>❌ Less control over URL patterns
<li>❌ No init parameters support
</ul>
      </pre>
    </td>
  </tr>
</table>
      <pre lang="java">
// Regular Filter - may execute MULTIPLE times
// With request forwarding:
// GET /api/user → forwards to /api/user/details
// Output: "Executed" (twice!)
@Component
public class RegularFilter implements Filter {
<br/>
    @Autowired
    private SomeService service;  // Can inject Spring beans
<br/>
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        System.out.println("Filter initialized");
        // Read init parameters, initialize resources
    }
<br/>
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, 
                         FilterChain chain) throws IOException, ServletException {
		System.out.println("Executed"); // May print multiple times!
<br/>
        // Pre-processing
        chain.doFilter(request, response); // Continue chain
        // Post-processing
    }
<br/>
    @Override
    public void destroy() {
        System.out.println("Filter destroyed");
        // Cleanup resources
    }
}
      </pre>
<hr/>
<b>FilterConfig (Interface)</b>: Configuration object passed to the filter during initialization. Provides access to:
<code>Filter name</code>, <code>Initialization parameters</code>, <code>ServletContext</code>
<table>
  <tr>
    <th>Pros:</th>
    <th>Cons:</th>
  </tr>

  <tr>
    <td>
<ul>
<li>✅ Full Spring integration
<li>✅ Complete control (URL patterns, order, init params)
<li>✅ Dependency injection works perfectly
<li>✅ Programmatic configuration
<li>✅ Can register multiple URL patterns easily
</ul>
    </td>
    <td>
      <pre lang="java">
<ul>
<li>❌ More verbose
<li>❌ Requires configuration class
</ul>
      </pre>
    </td>
  </tr>
</table>
<br/>Registering with Init Parameters:
	  <pre lang="java">
@Configuration
public class FilterConfiguration {
    @Bean
    public FilterRegistrationBean<RegularFilter> filterToRegister() {
        FilterRegistrationBean<RegularFilter> registrationBean = 
            new FilterRegistrationBean<>();
<br/>
        registrationBean.setFilter(new RegularFilter());
        registrationBean.addUrlPatterns("/*");
<br/>
        // Set init parameters (accessible via FilterConfig)
        registrationBean.addInitParameter("allowedOrigins", "http://localhost:3000,http://example.com");
        registrationBean.addInitParameter("maxRequestSize", "2097152");
<br/>
        return registrationBean;
    }
}
	  </pre>
<hr/>
@WebFilter + @ServletComponentScan
<table>
  <tr>
    <th>Pros:</th>
    <th>Cons:</th>
  </tr>

  <tr>
    <td>
<ul>
<li>✅ Fine-grained URL pattern control
<li>✅ Init parameters support
<li>✅ Standard Servlet 3.0+ approach
</ul>
    </td>
    <td>
      <pre lang="java">
<ul>
<li>❌ Requires <code>@ServletComponentScan</code>
<li>❌ Dependency injection may not work
<li>❌ Not fully integrated with Spring lifecycle
<li>❌ Can't control order easily
</ul>
      </pre>
    </td>
  </tr>
</table>
<pre lang="java">
// Enable scanning
@SpringBootApplication
@ServletComponentScan(basePackages = "com.example.filters")
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
// Filter
@WebFilter(urlPatterns = "/api/*")
public class WebFilterExample implements Filter {
<br/>
    // WARNING: @Autowired may not work reliably!
    // @Autowired private SomeService service;
<br/>
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, 
                         FilterChain chain) throws IOException, ServletException {
        System.out.println("@WebFilter executing");
        chain.doFilter(request, response);
    }
}
</pre>
    </td>
    <td>
Spring Framework class that guarantees filter execution only once per request, even with forwards and includes.
<ul> Guaranteed only single execution even on redirection of request.
<li>Request Logging Filter
<li>JWT Authentication Filter
<li>InboundIntegratonLog: Request/Response Body Caching Filter
</ul>
<pre lang="java">@Component
public class LoggingFilter extends OncePerRequestFilter {
 <br/>
    @Autowired
    private UserService userService;  // Dependency injection works!
<br/>
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                   HttpServletResponse response, 
                                   FilterChain filterChain) 
            throws ServletException, IOException {
<br/>
        System.out.println("Executed ONLY ONCE"); // Guaranteed single execution
<br/>
        // Pre-processing
        long startTime = System.currentTimeMillis();
<br/>
        filterChain.doFilter(request, response);
<br/>
        // Post-processing
        long duration = System.currentTimeMillis() - startTime;
        System.out.println("Request completed in " + duration + "ms");
    }
}
</pre>
<details><summary>CachingRequestFilter extends OncePerRequestFilter</summary>

<pre lang="java">
@Component
public class CachingRequestFilter extends OncePerRequestFilter {
<br/>
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                   HttpServletResponse response, 
                                   FilterChain filterChain) 
            throws ServletException, IOException {
<br/>
        // Wrap request to cache body (for multiple reads)
        CachedBodyHttpServletRequest cachedRequest = 
            new CachedBodyHttpServletRequest(request);
<br/>
        // Wrap response to capture output
        ContentCachingResponseWrapper cachedResponse = 
            new ContentCachingResponseWrapper(response);
<br/>
        try {
            filterChain.doFilter(cachedRequest, cachedResponse);
        } finally {
            // Log request body
            String requestBody = new String(cachedRequest.getCachedBody(), 
<br/>                            StandardCharsets.UTF_8);
            logger.debug("Request Body: {}", requestBody);
<br/>
            // Log response body
            byte[] responseContent = cachedResponse.getContentAsByteArray();
            String responseBody = new String(responseContent, StandardCharsets.UTF_8);
            logger.debug("Response Body: {}", responseBody);
<br/>   
            // Important: Copy content back to response
            cachedResponse.copyBodyToResponse();
        }
    }
}
// Custom wrapper to cache request body
class CachedBodyHttpServletRequest extends HttpServletRequestWrapper {
    private byte[] cachedBody;
<br/>
    public CachedBodyHttpServletRequest(HttpServletRequest request) 
            throws IOException {
        super(request);
        InputStream requestInputStream = request.getInputStream();
        this.cachedBody = StreamUtils.copyToByteArray(requestInputStream);
    }
    @Override
    public ServletInputStream getInputStream() {
        return new CachedBodyServletInputStream(this.cachedBody);
    }
    @Override
    public BufferedReader getReader() {
        ByteArrayInputStream byteArrayInputStream = 
            new ByteArrayInputStream(this.cachedBody);
        return new BufferedReader(
            new InputStreamReader(byteArrayInputStream));
    }
    public byte[] getCachedBody() {
        return cachedBody;
    }
}
</pre>

</details>
    </td>
  </tr>
</table>

----