由于环境、网络不稳定，测试脚本不够健壮，导致测试结果不稳定。Testng可通过设置@Test invocationCount属性，该属性用于设置脚本的运行次数。此方法主要用于测试线程安全、并发。一般情况下我们只需要将失败的用例再次执行。因此，可以考虑Testng的retry监听。

步骤：实现监听器、添加监听器；

1、实现IRetryAnalyzer接口监听器；

IRetryAnalyzer的retry方法中，可编写具体的重试逻辑。返回true则方法还需要重新测试；false则跳过；

public class BnmsRetryListener implements IRetryAnalyzer {
    private int MAX_RETRY;
    int count=1;
    
    @Override
    public boolean retry(ITestResult result) {
        //获取testng.xml文件的MaxReties参数;
        String maxReties=(result.getTestContext().getSuite().getParameter("MaxReties"));
        if (maxReties ==null || maxReties.equals("")){
            MAX_RETRY=0;
        }else
        MAX_RETRY= Integer.parseInt(maxReties);

        if (count<MAX_RETRY){
            result.setAttribute("Retry",count);
            System.out.println("执行次数:"+count+";"+result.getMethod());
            count++;
            return true;
        }
        return false;
    }
}
2、添加IRetryAnalyzer到测试用例（两种方法）

2.1、@Test标记中添加监听：

此方法比较灵活，但是方法较多时则比较麻烦；

@Test(retryAnalyzer=BnmsRetryListener.class)
    public void test1(){
        int r= (int) (Math.random()*10);
        if(r>5)
            Assert.assertTrue(false);
        else
            Assert.assertTrue(true);
    }
2.2、通过IAnnotationTransformer接口：

此方法比较方便，统一添加；

2.2.1 接口实现，重写transform方法。在方法中动态设置RertyAnalyzer监听器；

public class BnmsAnnotationTransformer implements IAnnotationTransformer {
    @Override
    public void transform(ITestAnnotation annotation, Class testClass, Constructor testConstructor, Method testMethod) {
        IRetryAnalyzer analyzer=annotation.getRetryAnalyzer();
        if (analyzer==null){
            annotation.setRetryAnalyzer(BnmsRetryListener.class);
        }
    }
}
2.2.2 注册监听器(testng.xml)

<suite name="测试套件">
    <parameter name="MaxReties" value="10" ></parameter>
    <listeners>
        <listener class-name="com.code.testng.annotation.BnmsAnnotationTransformer" />
    </listeners>
问题

1、依赖问题存在： 比如test02依赖test01,若test01第一次执行失败，test02就不再执行。