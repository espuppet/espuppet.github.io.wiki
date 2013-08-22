# 类模板中的友元声明

* 普通非模板类或函数的友元声明

    friend void f();

* 类模板或函数模板的友元生命

    template <class T> friend void f();

* 只授予对类模板或函数模板的特定实例的访问权的友元模板

    friend void f<char*>();