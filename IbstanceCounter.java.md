<pre>public class InstanceCounter {
    private static int numInstances=0;  //声明一个numInstances的私有类变量，用于存储对象数，初始化为0

    protected static int getCount(){
        return numInstances;   //创建了一个get方法用于取得类变量的值，该方法为保护状态，只有该类和其子类可调用，对其他类隐藏该方法
    }

    private static void addInstance(){
        numInstances++; //创建了一个私有的addInstance()方法，他将numInstance的值加1
    }

    InstanceCounter(){
        InstanceCounter.addInstance(); //创建了该类的构造函数，调用addInStance()
    }

    public static void main(String[] arguments){
        System.out.println("Starting with "+InstanceCounter.getCount()+" objects");
        for(int i=0;i<500;++i){
            new InstanceCounter();  //创建了500个InstanceCounter对象
        }
        System.out.println("Create "+InstanceCounter.getCount()+" objects");  //显示类变量numInstance的值
    }
}

