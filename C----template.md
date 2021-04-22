### Template class definition need to be reside in the header file

   因为template本身不是class或者function，只是一个生成class或者function的申明，如果在另外一个file里面，就不能access到, more details in [thread](https://stackoverflow.com/a/495056)
```
template<typename T>
struct Foo
{
    T bar;
    void doSomething(T param) {/* do stuff using T */}
};
```

### Template class template constructor can not specify template argument, more details in [stackoverflow thread](https://stackoverflow.com/questions/13002368/template-constructor-in-a-class-template-how-to-explicitly-specify-template-ar)
```
template<class T> class TestTemplate {
public:
    //constructor 1
    template<class Y> TestTemplate(Y * p) {
        cout << "c1" << endl;
    }

    //constructor 2
    template<class Y, class D> TestTemplate(Y * p, D d) {
        cout << "c2" << endl;
    }

    template<class A, class B>
    void foo(A a, B b) {
        cout << "foo" << endl;
    }
};

int main() {
    TestTemplate<int> tp(new int());

    tp.foo<int*, string>(new int(), "hello");

    TestTemplate<int> tp2(new int(),2);
}
```
### instantiation和specialization的区别注意一下
```
// instantiation
A<int> a;

// specialization
template<class B>
class Foo {
};

template<>
class Foo<int> {
};


```
### Members of partial specializations are not related to the members of the primary template, they only need to be defined if used in the program
details see [cpp reference](https://en.cppreference.com/w/cpp/language/partial_specialization) $Members of partial specializations
找method的方法
1. 找到哪个 **class** template blueprint 符合要求
2. **所有**这个blueprint下定义的函数，找出来最符合的那个。
3. 详情参见 [stack overflow](https://stackoverflow.com/questions/65618108/c-explicit-specialization-can-not-access-primay-template-member-but-can-access)


### Partial specialization can have more template parameter than primary !!!
```
// primary template
template<class>   // only one parameter
struct is_function : std::false_type { };
 
// specialization for regular functions
template<class Ret, class... Args> // has 2 parameters
struct is_function<Ret(Args...)> : std::true_type {};
```

