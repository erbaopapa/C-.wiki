Namespace
inline
cout<<"   ";
cin>>
malloc -> new
free -> delete
类型转换：
reinterpret_cast<new_type>(expression) 把一个类型的指针转换成另一个类型
dynamic_cast<new_type>(expression)  'dynamic_cast'只用于对象的指针和引用。当用于多态类型时，它允许任意的隐式类型转换以及相反过程。不过，与static_cast不同，在后一种情况里（注：即隐式转换的相反过程），dynamic_cast会检查操作是否有效。也就是说，它会检查转换是否会返回一个被请求的有效的完整对象。检测在运行时进行。如果被转换的指针不是一个被请求的有效完整的对象指针，返回值为NULL.
static_cast<new_type>(expression) 允许执行任意的隐式转换和相反转换动作。（即使它是不允许隐式的）。应用到类的指针上，意思是说它允许子类类型的指针转换为父类类型的指针（这是一个有效的隐式转换），同时，也能够执行相反动作：转换父类为它的子类。
const_cast<new_type>(expression) const_cast 一般用于强制消除对象的常量性。它是唯一能做到这一点的 C++ 风格的强制转型。 

endl
