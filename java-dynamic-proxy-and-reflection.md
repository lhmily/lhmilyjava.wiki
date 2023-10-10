# Table of Contents
1. [动态代理的概念](#动态代理的概念)
2. [反射的概念](#反射的概念)
3. [重新理解动态代理和反射的关系](#重新理解动态代理和反射的关系)
4. [JDK动态代理的实现](#JDK动态代理的实现)
5. [Cglib的动态代理](#Cglib的动态代理)
6. [Spring的AOP](#Spring的AOP)
7. [参考文献](#参考文献)
8. [JDK动态代理demo](#JDK动态代理demo)

# 动态代理的概念

顾名思义，代理是对目标类进行代理，因此会有一个代理类，动态则说明是区别于目标类是在编译器确定的，代理类是在运行时由JDK动态根据目标类来生成的。

这里需要注意的是，是动态生成了代理类，每个类的数据在jvm中都是使用Class来存储，也就是Class对象。为了区别一般的类的对象，前者在这里被称为Class对象，后者被称为类的实例。

动态代理的底层技术使用的是java 反射


# 反射的概念

我们可以很形象地理解光的反射，但单单java反射这个词汇就很难顾名思义。因此，需要从其英文reflection来理解。reflection在英文处理指光的反射外，还有“深入思考，反省”之意。例如，思考和反省“我来自于哪里”。

对应到java反射，运行时获取上面提到的Class对象的信息，并按需使用。相比反射，用c++里面的run-time type identification RTTI “运行时类型识别”会更好地顾名思义。


# 重新理解动态代理和反射的关系

经过上面的解释，应该很好理解二者的关系了：JDK使用反射来实现动态代理。因为需要在运行时动态生成代理类，那肯定需要在运行时获取目标类的类信息，这就是反射。


# 带着问题去思考

JDK动态代理为什么不能直接代理类，而非要要求目标类实现了某个接口？


# JDK动态代理的实现

动态代理有两个重点，一个是运行时动态生成的代理类要和目标类拥有同样的函数，二是能够回调客户的回调函数，因为是代理，意思就是你总得有一个地方可以添加自己的逻辑，这就需要回调函数了。JDK是这么实现的：
1. 拥有相同的函数：代理类和目标类implements interface
	1. Q：为什么不是extends？
2. 回调函数：创建代理类时需要传递一个InvocationHandler，【NOTE】Invocation中文意思是调用，InvocationHandler就顾名思义了。JDK定义InvocationHandler时，做得比较通用化，全部都会触发invoke()的回调

至于为什么不是extends，网上主要有三种说辞
1. 设计者的设计思路：面向接口编程，更加具有扩展性。可以直接代理多个类
2. java语言的限制性
	1. java单继承特性限制：因为代理类需要保存InvocationHandler，所以JDK使用externds Proxy来实现这一点。因为java只能是单继承的，所以不能再继承目标类了。
	2. final的类无法extends：如果目标类是final的，将无法进行代理。例如Integer类

上述的说法都有一定道理，个人觉得更多是设计者的设计思路导致的，但个人觉得还有另外一点考虑，在回调函数中采用组合设计思路来使用目标类，而不是继承。组合的设计模式会更加灵活。

# Cglib的动态代理
非要实现一个接口吗？这不是限制了客户的灵活性吗？是的，你可以基于java instrumentation来修改目标来的字节码呀，也被称为代码打桩。这种方式有点不讲武德。而cglib就是干这个事的。具体在这里就不展开了。

# Spring的AOP
经过上面的分析，就可以很好理解Spring的AOP是怎么做动态代理了
1. JDK动态代理：Spring AOP的默认方式， 每当目标对象实现一个接口时，就会使用JDK动态代理；
2. CGLIB代理：如果目标对象没有实现接口，则可以使用CGLIB代理。

# 参考文献
1. [头铁的哥们自己尝试使用继承而非接口来重写一遍JDK动态代理，But failure](1)<br>
2. [JDK动态代理底层源码学习](2)

[1]:https://blog.csdn.net/qq_34173920/article/details/105504407
[2]:https://mp.weixin.qq.com/s/bgCciZ7c8h480kZljX7dYg

# JDK动态代理demo
以下代码是JDK动态代理的一个demo，通过一个代理类代理两个接口TargetInterface和TargetInterface2。
``` java
public class MyProxy {
    public static void main(String[] args) throws NoSuchMethodException, InvocationTargetException, InstantiationException, IllegalAccessException, InterruptedException {


        /**
         * 定义回调函数
         */
        InvocationHandler callback = (proxy, method, args1) -> {
            System.out.println("before");
            Object ret = null;

            if (Arrays.stream(TargetInterface.class.getMethods()).anyMatch(x -> x.getName().equals(method.getName()))) {
                // TargetInterface
                TargetImp targetImp = new TargetImp();
                ret = method.invoke(targetImp, args1);
            } else if (Arrays.stream(TargetInterface2.class.getMethods()).anyMatch(x -> x.getName().equals(method.getName()))) {
                // TargetInterface2
                TargetImp2 targetImp2 = new TargetImp2();
                ret = method.invoke(targetImp2, args1);
            }
            System.out.println("after");
            return ret;
        };

        /**
         * 指定需要代理的接口，接口是多个，使用数组
         */
        Class[] interfaces = new Class[]{TargetInterface.class, TargetInterface2.class};

        /**
         * 生成代理类
         */
        TargetInterface proxyTarget = (TargetInterface) Proxy.newProxyInstance(
                TargetInterface.class.getClassLoader(),
                interfaces,
                callback
        );
        System.out.println("======================");
        /**
         * 调用接口的api
         */
        proxyTarget.process();
        System.out.println("======================");

        /**
         * 调用接口2的api
         */
        ((TargetInterface2) proxyTarget).process2();
        System.out.println("======================");
    }
}



public interface TargetInterface {
    public int process();
}

public class TargetImp implements TargetInterface{

    public int process() {
        System.out.println("process");
        return 1;
    }
}

public interface TargetInterface2 {
    public  int process2();
}

public class TargetImp2 implements TargetInterface2{
    @Override
    public int process2() {
        System.out.println("process2");
        return 2;
    }
}
