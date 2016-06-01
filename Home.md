//: Playground - noun: a place where people can play

import UIKit

class MyClsss
{
    var str: String
    required init(str: String) //required规则1： 修饰符只能用于修饰类初始化方法
    {
        self.str = str
    }
}

class MySubClass: MyClsss
{
    //required规则2：当子类含有异于父类的初始化方法时(初始化方法参数类型和数量异于父类)，子类必须要实现父类的required初始化方法，并且也要用required修饰符而不是override
    required init(str: String) {
        super.init(str: str)
    }
    
    init(i: Int)
    {
        super.init(str: String(i))
    }
}

//在实例化MySubClass时，其实是继承了它父类的MyClass的init()方法
var sub = MySubClass(i: 10)


//required规则3：当子类没有初始化方法时，可以不用实现父类的初始化方法

