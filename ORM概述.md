**********ORM**********

对象关系映射（Object Relation Mapping）是一种程序技术。
用于实体面向对象编程语言里不同类型系统的数据之间的转换。从效果看，它其实是创建了一个可在编程语言中使用的“虚拟对象数据库”。

面向对象是从软件工程基本原则（耦合 聚合 封装）的基础上发展起来的；而关系数据库是从数学理论发展来的。两套理论存在显著的区别，为了解决这个不匹配的现象，对象关系映射技术应运而生。

简单的说，ORM相当于中继数据。具体到产品上，例如ADO.Net Entity Framework,DLink中的[Table]属性就是中继数据。

******************************C#根据反射和特性实现ORM映射实例分析********************************

关于反射：

什么是反射？ 反射就是在运行中动态获取对象信息的方法。比如，运行时获得对象有哪些属性、发法、委托等。

反射的作用？ 能够在实现运行时，动态调用对象的方法，以及动态设置、获取属性值等。

反射的示例

using System;
using System.Reflection;

namespace ORM_ControlDemo
{
    class MyStudent_Reflection
    {
        private string sName;
        public string SName
        {
            get { return sName; }
            set { sName = value; }
        }
        private int sAge;
        public int SAge
        {
            get { return sAge; }
            set { sAge = value; }
        }
    }

    class Test_Attribute
    {
        [STAThread]  //若想指定一个工程为启动窗口时，只需定义一个main（），并赋予main（）这个属性 即可。
        static void Main(string[] args)
        {
            MyStudent_Reflection stu = new MyStudent_Reflection();
            stu.SName = "蔡珊珊";
            stu.SAge = 22;
            PropertyInfo[] pros = stu.GetType().GetProperties(); //获得所有属性
            foreach (PropertyInfo pro in pros)
            {
                Console.WriteLine(pro.Name + "1:" + pro.GetValue(stu, null)); //显示所有属性值
            }
            //更改Age属性值
            stu.GetType().GetProperty("SAge").SetValue(stu, 23, null);

            foreach (PropertyInfo pro in pros)
            {
                Console.WriteLine(pro.Name + "2:" + pro.GetValue(stu, null)); //再次显示所有属性值
            }
        }
    }
}

输出

  sName1：蔡珊珊

  sAge1：22

  sName2：蔡珊珊

  sAge2：23
     

关于特性：

什么是Attribute？

它是对运行时的对象或对象的属性、方法、委托等进行描述的类。

Attribute的作用？

用于在进行时，描述你的代码或影响你的程序的行为。

注意：

Attribute既然是类，那么它的定义跟定义类一样。

唯一不同的是，它必须继承System.Attribute命名空间。

特性的示例：

using System;

namespace ORM_ControlDemo
{
    class DataFieldAttribute:Attribute
    {

        public DataFieldAttribute(string fieldName,string fieldType)
        {
            this._fieldName = fieldName;
            this._fieldAge = FieldAge;
        }
        private string _fieldName;
        public string FieldName
        {
            get { return _fieldName; }
            set { _fieldName = value; }
        }
        private string _fieldAge;
        public string FieldAge
        {
            get { return _fieldAge; }
            set { _fieldAge = value; }
        }
    }
}

通过自定义Attribute，使用特性与数据库字段一一对应，对student类的name和age属性都加上Attribute的描述，用来指定它们对应的数据库字段名和类型。

代码更改如下：

public class MyStudent
{
    private string _name;
    //使用“特性”描述对应的数据库字段名、类型
    [DataFieldAttribute("SName", "varchar")]
    public string Name
    {
      get { return _name; }
      set { _name = value; }
    }
    private int _age;
    [DataFieldAttribute("SAge", "int")]
    public int Age
    {
      get { return _age; }
      set { _age = value; }
    }
}

关于ORM映射规则的定义

给实体类添加DataFieldAttribute的描述，其实就是增加了O/R的映射规则。

下面我们就通过反射的方法实现：在运行时动态获取O/R Mapping的映射关系：

    static void Main(string[] args)
        {
            MyStudent_Attribute stu1 = new MyStudent_Attribute();
            stu1.Name = "刘德华";
            stu1.Age = 40;
            //通过反射的方法来动态获取此映射规则
            PropertyInfo[] infos = stu1.GetType().GetProperties();
            object[] objs_fieldAttr = null;
            foreach (PropertyInfo info in infos)
            {
                // GetCustomAttributes: 
                // 返回实体对象中每个属性对应的“特性”信息（数据库字段名、类型）
                objs_fieldAttr = info.GetCustomAttributes(
                           typeof(DataFieldAttribute), false);
                if (objs_fieldAttr != null)
                {
                    Console.Write("实体类的属性名：" + info.Name);
                    Console.Write(" -> 数据库字段名：");
                    Console.WriteLine(((DataFieldAttribute)objs_fieldAttr[0]).FieldName);
                }
            }
        }

输出：

实体类的属性名：Name-》数据库字段名：SName

实体类的属性名：Age-》数据库字段名：SAge
                            
接下来的工作就是：怎么根据这种方法动态的从对象中获取映射原则，然后动态构造Insert、update、Delete等SQL语句。这就是实现自己ORM的原理。

这里的代码仅仅是举例，而要真正的实现一个ORM，我们需要考虑的还很多，比如：

1.实体类具体对应哪张数据库表？

2.数据库中的PK和FK（如果有的话）应该怎么表示？

完整代码如下：


using System;
using System.Reflection;

namespace ORM_ControlDemo
{
    public class MyStudent
    {
        private string _name;
        //使用“特性”描述对应的数据库字段名、类型
        [DataFieldAttribute("SName", "varchar")]
        public string Name
        {
            get { return _name; }
            set { _name = value; }
        }
        private int _age;
        [DataFieldAttribute("SAge", "int")]
        public int Age
        {
            get { return _age; }
            set { _age = value; }
        }
    }
    //描述数据库字段的 Attribute
    public class DataFieldAttribute : Attribute
    {
        public DataFieldAttribute(string fieldName, string fieldType)
        {
            this._fieldName = fieldName;
            this._fieldType = fieldType;
        }
        // 数据库字段名
        private string _fieldName;
        public string FieldName
        {
            get { return _fieldName; }
            set { _fieldName = value; }
        }
        // 数据库字段类型
        private string _fieldType;
        public string FieldType
        {
            get { return _fieldType; }
            set { _fieldType = value; }
        }
    }
    class Test_Attribute
    {
        [STAThread]
        static void Main(string[] args)
        {
            MyStudent stu1 = new MyStudent();
            stu1.Name = "刘德华";
            stu1.Age = 40;
            // 获得所有属性
            PropertyInfo[] pros = stu1.GetType().GetProperties();
            // 显示所有属性值
            foreach (PropertyInfo pro in pros)
                Console.WriteLine(pro.Name + ":" + pro.GetValue(stu1, null));
            //更改stu1对象的SAge值
            stu1.GetType().GetProperty("Age").SetValue(stu1, 30, null);
            // 显示所有属性值
            foreach (PropertyInfo pro in pros)
                Console.WriteLine(pro.Name + ":" + pro.GetValue(stu1, null));

            //通过反射的方法来动态获取此映射规则
            PropertyInfo[] infos = stu1.GetType().GetProperties();
            object[] objs_fieldAttr = null;
            foreach (PropertyInfo info in infos)
            {
                // GetCustomAttributes: 
                // 返回实体中每个属性对应的“特性”信息（数据库字段名、类型）
                objs_fieldAttr = info.GetCustomAttributes(
                        typeof(DataFieldAttribute), false);
                if (objs_fieldAttr != null)
                {
                    Console.Write("实体类的属性名：" + info.Name);
                    Console.Write(" -> 数据库字段名：");
                    Console.WriteLine(((DataFieldAttribute)objs_fieldAttr[0]).FieldName);
                }
            }
        }
    }
}

输出：

Name：刘德华

Age：40

Name：刘德华

Age：30

实体类的属性名：Name-》数据库字段名：SName

实体类的属性名：Age-》数据库字段名：SAage

至此，结束。

至此，算是对ORM的概念有点印象了。

