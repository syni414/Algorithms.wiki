Precondition: 前置条件，需要满足nanana才能执行这个function（nanana就是那个前置条件）
Postcondition: 后置条件 = 这个function是干嘛的。

`/** Computes the square root of a number.
@param x A real number >= 0.      这里是前置条件
@return The square root of x.     这里是后置条件
*/`

更安全的技术是让方法承担检查参数的责任。例如它的注释应该如下：

/** Computes the square root of a number.
@param x A real number.
@return The square root of x if x >= 0.
@throws ArithmeticException if x < 0.
*/
