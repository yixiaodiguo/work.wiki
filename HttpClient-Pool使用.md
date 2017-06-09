1. maven依赖
> ````````<dependency>````````
> 	````````<artifactId>httpclient</artifactId>````````
> 	````````<groupId>org.apache.httpcomponents</groupId>````````
> 	````````<version>4.5.2</version>````````
> ````````</dependency>````````
> ````````<dependency>````````
> 	````````<groupId>org.apache.httpcomponents</groupId>````````
> 	````````<artifactId>httpcore</artifactId>````````
> 	````````<version>4.4.6</version>````````
> ````````</dependency>````````

2.代码实现
@Component
public class ToutTiaoHttpConnectionManager {

    @Autowired
    private ZKParamConfig zKParamConfig;
    
    PoolingHttpClientConnectionManager cm = null;
    
    @PostConstruct
    public void init() {
        int poolSize = 200;
        int perRouteSize = 200;
        Registry<ConnectionSocketFactory> socketFactoryRegistry = RegistryBuilder.<ConnectionSocketFactory> create()
                .register("http", new PlainConnectionSocketFactory()).build();
        cm = new PoolingHttpClientConnectionManager(socketFactoryRegistry);
        cm.setMaxTotal(poolSize);
        cm.setDefaultMaxPerRoute(perRouteSize);
        String timeout = 100;
        SocketConfig socketConfig = SocketConfig.custom().setSoReuseAddress(true)
                .setSoKeepAlive(true).setSoTimeout(Integer.valueOf(timeout)).build();
        cm.setDefaultSocketConfig(socketConfig);
    }

    public CloseableHttpClient getHttpClient() {
        int timeout = 100;
        RequestConfig requestConfig = RequestConfig.custom().setConnectionRequestTimeout(timeout)  
                .setConnectTimeout(timeout).setSocketTimeout(timeout).build();
        CloseableHttpClient httpClient = HttpClients.custom().setConnectionManager(cm).setDefaultRequestConfig(requestConfig).disableAutomaticRetries().build();
        Lg.info(ToutTiaoHttpConnectionManager.class, "HttpConnectionManagerForPredict http client pool : " + cm.getTotalStats().toString());
        return httpClient;
    }
}